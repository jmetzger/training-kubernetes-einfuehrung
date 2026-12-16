# AWS Secrets Store CSI Provider mit AWS Secrets Manager + KMS einrichten

## Hintergrund

Der **Secrets Store CSI Driver** mit dem **AWS Secrets and Configuration Provider (ASCP)**
hängt Secrets aus AWS Secrets Manager als **Dateien** in den Pod. Dabei zählt die IAM-Rolle am
ServiceAccount des App-Pods, AWS entscheidet also pro Pod, was gelesen werden darf.

![CSI Driver mit ASCP](img/05-csi-driver-ascp.svg)

> **ℹ️ Was ist IRSA?** *IAM Roles for Service Accounts*: Ein Kubernetes-ServiceAccount bekommt
> eine AWS-IAM-Rolle, ohne dass ein Access Key im Cluster liegt. Der Cluster stellt dem
> ServiceAccount ein kurzlebiges, signiertes Token (JWT) aus. AWS STS prüft es über den in IAM
> hinterlegten OIDC-Provider des Clusters und gibt dafür temporäre Credentials für die Rolle zurück.

Voraussetzungen: ein **EKS-Cluster** (ab 1.17, EC2-Nodes), `aws`, `eksctl`, `kubectl`, `helm`.
Auf anderen Clustern (z.B. DOKS) ist dieser Weg nicht vorgesehen.

Im Beispiel: Cluster `my-cluster`, Region `eu-central-1`, Account `111122223333`. Bitte anpassen.

---

## 1. AWS-Seite

### 1.1 Secret anlegen

```
aws secretsmanager create-secret \
  --region eu-central-1 \
  --name team-a/db \
  --secret-string '{"username":"app","password":"s3cr3t"}'
```

### 1.2 OIDC-Provider des Clusters in IAM eintragen (einmalig)

> **ℹ️ Wozu der OIDC-Provider?** Damit kann AWS prüfen, ob ein Token wirklich aus diesem Cluster
> stammt. Der Cluster signiert das ServiceAccount-Token mit seinem privaten Schlüssel und
> veröffentlicht die öffentlichen Schlüssel unter seiner Issuer-URL. In IAM steht: "Tokens von
> dieser URL akzeptieren". Rechte vergibt der Provider keine, das tun Trust Policy und IAM-Policy.

```
eksctl utils associate-iam-oidc-provider \
  --cluster my-cluster --region eu-central-1 --approve

# ID des Providers für die Trust Policy
aws eks describe-cluster --name my-cluster --region eu-central-1 \
  --query "cluster.identity.oidc.issuer" --output text
```

### 1.3 IAM Policy

```
# vi 01-csi-iam-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
      "Resource": "arn:aws:secretsmanager:eu-central-1:111122223333:secret:team-a/db-*"
    }
  ]
}
```

```
aws iam create-policy \
  --policy-name team-a-secrets \
  --policy-document file://01-csi-iam-policy.json
```

### 1.4 IAM-Rolle für genau diesen ServiceAccount

`EXAMPLE1234` durch die ID aus 1.2 ersetzen.

```
# vi 02-csi-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE1234"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE1234:sub": "system:serviceaccount:team-a:app-sa",
          "oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE1234:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

```
aws iam create-role \
  --role-name team-a-secrets \
  --assume-role-policy-document file://02-csi-trust-policy.json

aws iam attach-role-policy \
  --role-name team-a-secrets \
  --policy-arn arn:aws:iam::111122223333:policy/team-a-secrets
```

---

## 2. Kubernetes-Seite

### 2.1 CSI Driver + AWS Provider installieren

Das Chart bringt den Secrets Store CSI Driver als Abhängigkeit mit.

```
helm repo add aws-secrets-manager https://aws.github.io/secrets-store-csi-driver-provider-aws
helm repo update

helm install -n kube-system secrets-provider-aws \
  aws-secrets-manager/secrets-store-csi-driver-provider-aws

kubectl get pods -n kube-system | grep secrets
```

### 2.2 Namespace und ServiceAccount

```
kubectl create namespace team-a
```

```
# vi 03-csi-serviceaccount.yml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: team-a
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/team-a-secrets
```

```
kubectl apply -f 03-csi-serviceaccount.yml
```

### 2.3 SecretProviderClass — welches Secret, als welche Datei

```
# vi 04-csi-secretproviderclass.yml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: team-a-db
  namespace: team-a
spec:
  provider: aws
  parameters:
    region: eu-central-1
    objects: |
      - objectName: "team-a/db"
        objectType: "secretsmanager"
        objectAlias: "db"
```

```
kubectl apply -f 04-csi-secretproviderclass.yml
```

### 2.4 Pod mit CSI-Volume

```
# vi 05-csi-demo-pod.yml
apiVersion: v1
kind: Pod
metadata:
  name: csi-demo
  namespace: team-a
spec:
  serviceAccountName: app-sa
  containers:
    - name: demo
      image: nginx:1.27
      volumeMounts:
        - name: secrets
          mountPath: /mnt/secrets
          readOnly: true
  volumes:
    - name: secrets
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: team-a-db
```

```
kubectl apply -f 05-csi-demo-pod.yml
kubectl wait -n team-a --for=condition=Ready pod/csi-demo
kubectl exec -n team-a csi-demo -- cat /mnt/secrets/db
```

Startet der Pod nicht, steht die Ursache in den Events:

```
kubectl describe pod -n team-a csi-demo
```

### 2.5 Gegenprobe: ohne Rolle kein Secret

```
sed -e 's/name: csi-demo/name: csi-demo-ohne-rolle/' \
    -e '/serviceAccountName/d' 05-csi-demo-pod.yml | kubectl apply -f -
kubectl describe pod -n team-a csi-demo-ohne-rolle
```

Der Pod nutzt den ServiceAccount `default`, der keine Rolle hat. Das Volume wird nicht
gemountet, der Pod bleibt in `ContainerCreating`.

---

## Aufräumen

```
kubectl delete namespace team-a
helm uninstall -n kube-system secrets-provider-aws
aws iam detach-role-policy --role-name team-a-secrets --policy-arn arn:aws:iam::111122223333:policy/team-a-secrets
aws iam delete-role --role-name team-a-secrets
aws iam delete-policy --policy-arn arn:aws:iam::111122223333:policy/team-a-secrets
aws secretsmanager delete-secret --region eu-central-1 --secret-id team-a/db --force-delete-without-recovery
```

## Kurz zusammengefasst

| Ressource | Zweck |
|---|---|
| Helm Chart `secrets-store-csi-driver-provider-aws` | Installiert CSI Driver + AWS Provider |
| `ServiceAccount` mit `eks.amazonaws.com/role-arn` | Bindet die IAM-Rolle an den App-Pod |
| `SecretProviderClass` | Welches AWS-Secret → welche Datei |
| CSI-Volume im Pod | Holt das Secret beim Start des Pods |
