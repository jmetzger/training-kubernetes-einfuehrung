# Headlamp installieren (Basic Auth ueber Traefik, TLS mit Let's Encrypt)

## Hintergrund

Headlamp ist eine Web-Oberflaeche fuer Kubernetes. In dieser Anleitung:

| Baustein | Aufgabe |
|----------|---------|
| Ingress (Traefik) | Zugriff von aussen |
| Middleware basicAuth | Benutzer und Passwort |
| cert-manager | Zertifikat von Let's Encrypt |
| ServiceAccount mit view | Headlamp darf nur lesen |
| NetworkPolicy | Nur Traefik erreicht Headlamp |

Headlamp meldet sich selbst mit seinem ServiceAccount an (`unsafeUseServiceAccountToken`).
Ein zusaetzliches Token-Login geht nicht zusammen mit Basic Auth:
Beide verwenden den Header `Authorization`.

**Wichtig:** Wer das Passwort kennt, hat die Rechte des ServiceAccounts.
Deshalb nur `view` vergeben. Secrets sind damit nicht lesbar.

Headlamp sendet im Browser teils Anfragen ohne die Basic-Auth-Daten, dann erscheint
der Passwortdialog immer wieder. Deshalb setzt Traefik nach der ersten Anmeldung ein Cookie
(12 Stunden). Anfragen mit diesem Cookie laufen ueber eine eigene IngressRoute ohne Basic Auth.
Der Cookie-Wert `GATEWERT` wird beim Anwenden zufaellig erzeugt. Ein neues Passwort macht
alte Cookies nicht ungueltig, dafuer Schritt 8 mit neuem Wert wiederholen.

![Zugriff auf Headlamp: Basic Auth beim ersten Aufruf, danach Cookie](img/headlamp-zugriff.svg)

## Voraussetzungen

  * Traefik laeuft im Namespace `ingress` und hat eine oeffentliche IP
  * Die CNI setzt NetworkPolicies durch (bei DOKS: Cilium)
  * `kubectl`, `helm`, `htpasswd` (Paket apache2-utils)
  * Ein DNS-Name, z.B. `headlamp.<deine-domain>` (in allen Dateien anpassen)

## Schritt 1: DNS-Eintrag anlegen

```
kubectl -n ingress get svc traefik
doctl compute domain records create <deine-domain> --record-type A --record-name headlamp --record-data <EXTERNAL-IP> --record-ttl 300
```

## Schritt 2: Traefik-CRDs installieren

Traefik wurde hier mit `--skip-crds` installiert, weil sich die Gateway-API-CRDs
von DOKS mit denen aus dem Traefik-Chart nicht vertragen.
Deshalb installieren wir **nur** die CRDs der Gruppe `traefik.io`.
Die Version muss zur Traefik-Version passen (hier v3.8).

```
kubectl apply --server-side -f https://raw.githubusercontent.com/traefik/traefik/v3.8/docs/content/reference/dynamic-configuration/kubernetes-crd-definition-v1.yml
kubectl -n ingress rollout restart deployment traefik
kubectl -n ingress rollout status deployment traefik
```

```
kubectl get crd | grep traefik.io
```

Bei spaeteren `helm upgrade` von Traefik weiterhin `--skip-crds` angeben.
Der Provider `kubernetescrd` muss aktiv sein (Standard im Chart).

## Schritt 3: cert-manager installieren

```
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm upgrade --install cert-manager jetstack/cert-manager -n cert-manager --create-namespace --set crds.enabled=true --wait
```

## Schritt 4: Vorbereitung

```
cd
mkdir -p manifests
cd manifests
mkdir headlamp
cd headlamp
```

## Schritt 5: Headlamp mit Helm installieren

```
# vi values.yml
# Headlamp meldet sich selbst mit seinem ServiceAccount an.
# "unsafe", weil jeder, der Headlamp erreicht, dessen Rechte hat:
# deshalb nur view, Basic Auth davor und NetworkPolicy.
config:
  unsafeUseServiceAccountToken: true
clusterRoleBinding:
  create: true
  clusterRoleName: view
```

```
helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
helm repo update
helm upgrade --install headlamp headlamp/headlamp --version 0.46.0 -n headlamp --create-namespace -f values.yml --wait
```

## Schritt 6: Benutzer und Passwort als Secret

Das Secret darf **genau einen** Eintrag haben (`users`), sonst liefert Traefik 404.
`htpasswd` fragt das Passwort ab.

```
htpasswd -cB users training
kubectl -n headlamp create secret generic basicauth --from-file=users
rm users
```

## Schritt 7: Manifeste anlegen

```
# vi 01-rbac.yml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: headlamp-extra-view
rules:
- apiGroups: [""]
  resources: ["nodes","persistentvolumes"]
  verbs: ["get","list","watch"]
- apiGroups: ["storage.k8s.io"]
  resources: ["storageclasses"]
  verbs: ["get","list","watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: headlamp-extra-view
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: headlamp-extra-view
subjects:
- kind: ServiceAccount
  name: headlamp
  namespace: headlamp
```

```
# vi 02-middleware.yml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: basicauth
spec:
  basicAuth:
    secret: basicauth
    realm: Training
    # Authorization-Header nicht an Headlamp weiterreichen
    removeHeader: true
```

```
# vi 03-clusterissuer.yml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-account
    solvers:
    - http01:
        ingress:
          ingressClassName: traefik
```

```
# vi 04-ingress.yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: headlamp
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    # Format: <namespace>-<name>@kubernetescrd
    traefik.ingress.kubernetes.io/router.middlewares: headlamp-basicauth@kubernetescrd,headlamp-gate-cookie@kubernetescrd
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
spec:
  ingressClassName: traefik
  tls:
  - hosts: [headlamp.<deine-domain>]
    secretName: headlamp-tls
  rules:
  - host: headlamp.<deine-domain>
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: headlamp
            port:
              number: 80
```

```
# vi 05-networkpolicy.yml
# Nur Traefik darf Headlamp erreichen, sonst umgehen Pods im Cluster die Basic Auth
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: headlamp-nur-traefik
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: headlamp
  policyTypes: [Ingress]
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress
    ports:
    - port: 4466
```

```
# vi 06-cookie.yml
# Nach erfolgreicher Basic Auth: Cookie setzen
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: gate-cookie
spec:
  headers:
    customResponseHeaders:
      Set-Cookie: "hl_gate=GATEWERT; Path=/; Max-Age=43200; Secure; HttpOnly; SameSite=Strict"
---
# Authorization-Header des Browsers nicht an Headlamp weiterreichen
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: strip-authorization
spec:
  headers:
    customRequestHeaders:
      Authorization: ""
---
# Mit gueltigem Cookie: ohne Basic Auth durchlassen
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: headlamp-cookie
spec:
  entryPoints: [websecure]
  routes:
  - kind: Rule
    match: Host(`headlamp.<deine-domain>`) && HeaderRegexp(`Cookie`, `(^|; )hl_gate=GATEWERT(;|$)`)
    priority: 1000
    middlewares:
    - name: strip-authorization
    services:
    - name: headlamp
      port: 80
  tls:
    secretName: headlamp-tls
```

## Schritt 8: Anwenden

```
kubectl -n headlamp apply -f 01-rbac.yml -f 02-middleware.yml -f 03-clusterissuer.yml -f 04-ingress.yml -f 05-networkpolicy.yml
sed "s/GATEWERT/$(openssl rand -hex 24)/g" 06-cookie.yml | kubectl -n headlamp apply -f -
kubectl -n headlamp get certificate
```

Warten, bis das Zertifikat `READY True` ist.

## Schritt 9: Testen

Ohne Passwort: 401

```
curl -s -o /dev/null -w "%{http_code}\n" https://headlamp.<deine-domain>/
```

Mit Passwort: 200 (curl fragt das Passwort ab)

```
curl -s -o /dev/null -w "%{http_code}\n" -u training https://headlamp.<deine-domain>/
```

Danach im Browser oeffnen: https://headlamp.<deine-domain>

## Fehlersuche

| Symptom | Ursache |
|---------|---------|
| 404 | Middleware nicht geladen: `kubectl -n ingress logs deployment/traefik` |
| Dialog erscheint immer wieder | Passwort falsch, `06-cookie.yml` fehlt oder `unsafeUseServiceAccountToken` fehlt |
| Zertifikat nicht READY | `kubectl -n headlamp describe challenge`, DNS pruefen |
| "no permissions" bei einzelnen Ansichten | Rolle `view` darf das nicht (gewollt) |

## Aufraeumen

```
helm uninstall headlamp -n headlamp
kubectl delete clusterrolebinding headlamp-extra-view
kubectl delete clusterrole headlamp-extra-view
kubectl delete clusterissuer letsencrypt-prod
kubectl delete namespace headlamp
```

DNS-Eintrag entfernen:

```
doctl compute domain records list <deine-domain> | grep headlamp
doctl compute domain records delete <deine-domain> <ID>
```

cert-manager und die Traefik-CRDs nur entfernen, wenn sie sonst niemand nutzt.
