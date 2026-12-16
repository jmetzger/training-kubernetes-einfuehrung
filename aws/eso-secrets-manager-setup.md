# External Secrets Operator (ESO) mit AWS Secrets Manager + KMS einrichten

## Hintergrund

Secrets liegen zentral in **AWS Secrets Manager** (dort automatisch durch **AWS KMS**
verschlüsselt). Der **External Secrets Operator (ESO)**
läuft als Controller im Cluster, holt sich die aktuellen Werte über eine eng begrenzte
IAM-Rolle und legt daraus ein ganz normales Kubernetes-`Secret` an.

![Setup-Ablauf ESO + AWS Secrets Manager](img/04-eso-setup-ablauf.svg)

Die im Git-Manifest sichtbaren Ressourcen (`SecretStore`, `ExternalSecret`) enthalten
**nie** den Secret-Wert selbst — nur den Namen/ARN des AWS-Secrets.

---

## 1. AWS-Seite (einmalig, i.d.R. vom Cluster-Admin)

**Policy** = was darf gelesen werden, **Rolle** = wer darf das.

> **ℹ️ Was ist IRSA?** *IAM Roles for Service Accounts*: Ein Kubernetes-ServiceAccount bekommt
> eine AWS-IAM-Rolle, ohne dass ein Access Key im Cluster liegt. Der Cluster stellt dem
> ServiceAccount ein kurzlebiges, signiertes Token (JWT) aus. AWS STS prüft es über den in IAM
> hinterlegten OIDC-Provider des Clusters und gibt dafür temporäre Credentials für die Rolle zurück.

### 1.1 Secret anlegen

```
aws secretsmanager create-secret \
  --name prod/db-credentials \
  --secret-string '{"username":"app","password":"s3cr3t"}'
```

### 1.2 IAM Policy: nur dieses eine Secret

AWS hängt an die ARN 6 Zufallszeichen an, deshalb das `-*` am Ende.

```
# vi 01-eso-iam-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["secretsmanager:GetSecretValue"],
      "Resource": "arn:aws:secretsmanager:eu-central-1:123456789012:secret:prod/db-credentials-*"
    }
  ]
}
```

```
aws iam create-policy \
  --policy-name eso-prod-db-credentials \
  --policy-document file://01-eso-iam-policy.json
```

### 1.3 IAM-Rolle für IRSA

> **ℹ️ Wozu der OIDC-Provider?** Damit kann AWS prüfen, ob ein Token wirklich aus diesem Cluster
> stammt. Der Cluster signiert das ServiceAccount-Token mit seinem privaten Schlüssel und
> veröffentlicht die öffentlichen Schlüssel unter seiner Issuer-URL. In IAM steht: "Tokens von
> dieser URL akzeptieren". Rechte vergibt der Provider keine, das tun Trust Policy und IAM-Policy.

Einmalig pro Cluster eintragen:

```
eksctl utils associate-iam-oidc-provider \
  --cluster my-cluster --region eu-central-1 --approve
```

Die `Condition` legt fest, **welcher** ServiceAccount die Rolle nutzen darf. Namespace und
Name müssen zu Schritt 2.2 passen.

```
# vi 02-eso-trust-policy.json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE1234"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE1234:sub": "system:serviceaccount:external-secrets:eso-aws-sa"
        }
      }
    }
  ]
}
```

```
aws iam create-role \
  --role-name eso-prod-db-credentials \
  --assume-role-policy-document file://02-eso-trust-policy.json

aws iam attach-role-policy \
  --role-name eso-prod-db-credentials \
  --policy-arn arn:aws:iam::123456789012:policy/eso-prod-db-credentials
```

Eine Rolle gilt pro ServiceAccount, nicht pro Pod. Eigene Rollen je Team zeigt
[Abschnitt 4](#4-mehrere-namespaces-jedes-team-sieht-nur-seine-secrets).

---

## 2. Kubernetes-Seite

### 2.1 External Secrets Operator per Helm installieren

```
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

helm install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace \
  --wait
```

Das installiert den Operator **und** die CRDs `SecretStore`, `ClusterSecretStore` und
`ExternalSecret` (`apiVersion: external-secrets.io/v1`).

### 2.2 ServiceAccount mit IRSA-Annotation

```
# vi 03-eso-serviceaccount.yml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-aws-sa
  namespace: external-secrets
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/eso-prod-db-credentials
```

```
kubectl apply -f 03-eso-serviceaccount.yml
```

### 2.3 SecretStore — Verbindung zu AWS Secrets Manager

```
# vi 04-eso-secretstore.yml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: aws-secretsmanager
  namespace: external-secrets
spec:
  provider:
    aws:
      service: SecretsManager
      region: eu-central-1
      auth:
        jwt:
          serviceAccountRef:
            name: eso-aws-sa
```

```
kubectl apply -f 04-eso-secretstore.yml
kubectl get secretstore -n external-secrets
```

### 2.4 ExternalSecret — welches Secret, wie oft, wohin

```
# vi 05-eso-externalsecret.yml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: external-secrets
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: DB_USERNAME
      remoteRef:
        key: prod/db-credentials
        property: username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod/db-credentials
        property: password
```

```
kubectl apply -f 05-eso-externalsecret.yml
kubectl get externalsecret -n external-secrets
kubectl get secret db-credentials -n external-secrets -o yaml
```

### Was passiert dabei genau? (Laufzeit-Ablauf)

Der `kubectl apply` oben stößt im Hintergrund mehrere Schritte an, bis das
Kubernetes-`Secret` tatsächlich existiert:

![Ablauf ExternalSecret bis Kubernetes Secret](img/06-externalsecret-laufzeit-ablauf.svg)

Kurz gesagt: ESO merkt sich nichts dauerhaft selbst — bei jedem `refreshInterval`
holt es sich den Wert frisch aus AWS und gleicht das Kubernetes-`Secret` ab.

---

## 3. Im Pod nutzen (env / envFrom)

Ab hier ist es ein ganz normales Kubernetes-`Secret` — die Wege aus der
[Credentials-Übersicht](/kubernetes/secrets/credentials-overview.md) gelten unverändert:

```
# vi 06-eso-demo-pod.yml
apiVersion: v1
kind: Pod
metadata:
  name: eso-demo
  namespace: external-secrets
spec:
  containers:
  - name: demo
    image: nginx
    envFrom:
    - secretRef:
        name: db-credentials
```

```
kubectl apply -f 06-eso-demo-pod.yml
kubectl exec eso-demo -n external-secrets -- env | grep DB_
```

---

## 4. Mehrere Namespaces: jedes Team sieht nur seine Secrets

Ziel: `team-a` darf nur `team-a/*` lesen, `team-b` nur `team-b/*`. Dafür bekommt jeder
Namespace eine eigene IAM-Rolle, einen eigenen ServiceAccount und einen eigenen `SecretStore`.
ESO selbst läuft nur einmal (Schritt 2.1).

![ESO: Trennung pro Team über SecretStore und IAM-Policy](img/04-eso-trennung-namespace.svg)

### 4.1 AWS-Seite: Secret, Policy und Rolle je Team

`ACCOUNT` und `OIDC` an die eigene Umgebung anpassen (OIDC ohne `https://`).

```bash
ACCOUNT=123456789012
REGION=eu-central-1
OIDC=oidc.eks.eu-central-1.amazonaws.com/id/EXAMPLE1234

for TEAM in team-a team-b; do
  aws secretsmanager create-secret --region $REGION \
    --name $TEAM/db --secret-string "{\"password\":\"geheim-$TEAM\"}"

  cat > policy-$TEAM.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
    "Resource": "arn:aws:secretsmanager:$REGION:$ACCOUNT:secret:$TEAM/*"
  }]
}
EOF

  cat > trust-$TEAM.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::$ACCOUNT:oidc-provider/$OIDC" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": { "StringEquals": {
      "$OIDC:sub": "system:serviceaccount:$TEAM:eso-sa",
      "$OIDC:aud": "sts.amazonaws.com"
    }}
  }]
}
EOF

  aws iam create-policy --policy-name eso-$TEAM --policy-document file://policy-$TEAM.json
  aws iam create-role --role-name eso-$TEAM --assume-role-policy-document file://trust-$TEAM.json
  aws iam attach-role-policy --role-name eso-$TEAM \
    --policy-arn arn:aws:iam::$ACCOUNT:policy/eso-$TEAM
done
```

### 4.2 Kubernetes-Seite: Namespace, ServiceAccount, SecretStore, ExternalSecret

```bash
for TEAM in team-a team-b; do
  cat > eso-$TEAM.yml <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: $TEAM
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-sa
  namespace: $TEAM
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::$ACCOUNT:role/eso-$TEAM
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: aws-secretsmanager
  namespace: $TEAM
spec:
  provider:
    aws:
      service: SecretsManager
      region: $REGION
      auth:
        jwt:
          serviceAccountRef:
            name: eso-sa
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db
  namespace: $TEAM
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secretsmanager
    kind: SecretStore
  target:
    name: db
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: $TEAM/db
        property: password
EOF
  kubectl apply -f eso-$TEAM.yml
done

kubectl get externalsecret -A
```

### 4.3 Gegenprobe: team-a greift nach dem Secret von team-b

```bash
kubectl -n team-a patch externalsecret db --type=json \
  -p '[{"op":"replace","path":"/spec/data/0/remoteRef/key","value":"team-b/db"}]'
kubectl -n team-a describe externalsecret db
```

In den Events steht ein `AccessDeniedException`: Die Rolle `eso-team-a` darf `team-b/*` nicht lesen.

### 4.4 Worauf achten?

- Ein `SecretStore` kann nur einen ServiceAccount aus dem **eigenen** Namespace verwenden.
- Der ESO-Controller selbst bekommt **keine** IAM-Rolle. Sonst könnte ein `SecretStore` ohne
  `auth`-Block dessen Rechte mitnutzen.
- Kein `ClusterSecretStore` mit weiten Rechten daneben, er hebt die Trennung auf.
- **Ohne IRSA** (Cluster außerhalb von AWS): je Team ein IAM-User mit der Policy von oben, dessen
  Access Key als Secret im Team-Namespace liegt und im `SecretStore` über `auth.secretRef`
  referenziert wird. Wer in dem Namespace Secrets lesen darf, sieht dann auch den Key.

### 4.5 Aufräumen

```bash
for TEAM in team-a team-b; do
  kubectl delete namespace $TEAM
  aws iam detach-role-policy --role-name eso-$TEAM --policy-arn arn:aws:iam::$ACCOUNT:policy/eso-$TEAM
  aws iam delete-role --role-name eso-$TEAM
  aws iam delete-policy --policy-arn arn:aws:iam::$ACCOUNT:policy/eso-$TEAM
  aws secretsmanager delete-secret --region $REGION --secret-id $TEAM/db --force-delete-without-recovery
done
```

---

## Aufräumen

```
kubectl delete namespace external-secrets
aws iam detach-role-policy --role-name eso-prod-db-credentials --policy-arn arn:aws:iam::123456789012:policy/eso-prod-db-credentials
aws iam delete-role --role-name eso-prod-db-credentials
aws iam delete-policy --policy-arn arn:aws:iam::123456789012:policy/eso-prod-db-credentials
aws secretsmanager delete-secret --secret-id prod/db-credentials --force-delete-without-recovery
```

## Kurz zusammengefasst

| Ressource | apiVersion / Tool | Zweck |
|---|---|---|
| Helm Chart `external-secrets/external-secrets` | Helm Repo `https://charts.external-secrets.io` | Installiert Operator + CRDs |
| `ServiceAccount` mit `eks.amazonaws.com/role-arn` | Kubernetes | IRSA-Bindung an IAM-Rolle |
| `SecretStore` | `external-secrets.io/v1` | Verbindung zu AWS Secrets Manager |
| `ExternalSecret` | `external-secrets.io/v1` | Welches AWS-Secret → welches K8s-Secret |
