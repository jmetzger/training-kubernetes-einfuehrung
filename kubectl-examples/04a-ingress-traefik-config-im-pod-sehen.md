# Traefik: Konfiguration im Pod ansehen (Pod-IPs als Backend)

## Hintergrund

Traefik hat keine Konfigurationsdatei, in der die Ingress-Regeln stehen. Der Kubernetes-Provider
liest Ingress, Service und EndpointSlice aus der API und baut daraus **dynamisch** die Routing-Tabelle
im Speicher. Als Backend traegt Traefik **direkt die Pod-IPs** ein (nicht die ClusterIP des Services).

Diese Uebung ergaenzt `04-ingress-traefik-with-hostnames-deployment.md`. Vorausgesetzt sind
`apple-app`, `banana-app`, die beiden Services und das Ingress `example-ingress` aus dieser Uebung.

```
Ingress -> Router        (Host/Path-Regel)
Service -> Service       (Backend-Gruppe)
Pods    -> Server        (eine Pod-IP:Port pro Eintrag)
```

## Schritt 1: Pod-IPs der Anwendung notieren

```
kubectl get pods -o wide
kubectl get endpointslices
```

```
# Notiere dir die IPs von apple-app und banana-app (Spalte IP)
```

## Schritt 2: Traefik-Pod finden

```
kubectl -n ingress get pods
```

```
# Name des Pods in eine Variable
TPOD=$(kubectl -n ingress get pods -o name | grep traefik | head -1)
echo $TPOD
```

## Schritt 3: Startparameter ansehen (das ist die "statische" Config)

```
kubectl -n ingress describe $TPOD | grep -A 25 "Args:"
```

```
# Hier siehst du z.B.:
# --providers.kubernetesingress
# --providers.kubernetescrd
# --entryPoints.web.address=:8000/tcp
# --entryPoints.traefik.address=:8080/tcp
# --api.dashboard=true
```

Hier steht **nicht**, welche Pods Backend sind. Das ist die dynamische Konfiguration.

## Schritt 4: Dynamische Konfiguration ueber die API im Pod abfragen

Traefik stellt seine aktuelle Konfiguration ueber die API auf dem Entrypoint `traefik` (Port 8080) bereit.

Variante A: direkt im Pod (Traefik-Image ist Alpine-basiert und hat `wget`)

```
kubectl -n ingress exec $TPOD -- wget -qO- http://localhost:8080/api/http/services
```

Variante B: per Port-Forward vom Client aus

```
# Terminal 1
kubectl -n ingress port-forward $TPOD 8080:8080
```

```
# Terminal 2
curl -s http://localhost:8080/api/http/services
```

## Schritt 5: Nur unsere Services und deren Server (= Pod-IPs) anzeigen

```
# mit jq (falls installiert)
kubectl -n ingress exec $TPOD -- wget -qO- http://localhost:8080/api/http/services \
  | jq '.[] | select(.name | test("apple|banana")) | {name, serverStatus}'
```

```
# ohne jq
kubectl -n ingress exec $TPOD -- wget -qO- http://localhost:8080/api/http/services | grep -o '"http://[0-9.]*:[0-9]*"'
```

```
# Erwartet (Beispiel, deine IPs sehen anders aus):
# "name": "<namespace>-apple-service-80@kubernetes"
# "serverStatus": { "http://10.244.1.23:5678": "UP" }
#
# -> Das sind die Pod-IPs aus Schritt 1, mit targetPort 5678 (nicht Port 80 des Service)
```

## Schritt 6: Router ansehen (Host/Path-Regeln aus dem Ingress)

```
kubectl -n ingress exec $TPOD -- wget -qO- http://localhost:8080/api/http/routers | grep -o '"rule":"[^"]*"'
```

```
# Erwartet z.B.:
# "rule":"Host(`<euername>.appv2.do.t3isp.de`) && PathPrefix(`/apple`)"
# "rule":"Host(`<euername>.appv2.do.t3isp.de`) && Path(`/banana`)"
```

## Schritt 7: Beweis, dass die Konfiguration dynamisch folgt

```
# Terminal 1: Server-Liste beobachten
watch -n 1 "kubectl -n ingress exec $TPOD -- wget -qO- http://localhost:8080/api/http/services | grep -o 'http://[0-9.]*:5678'"
```

```
# Terminal 2: apple auf 3 Replicas skalieren
kubectl scale deployment apple-app --replicas=3
kubectl get pods -o wide
```

```
# In Terminal 1 erscheinen die neuen Pod-IPs nach wenigen Sekunden.
# Wieder runter:
kubectl scale deployment apple-app --replicas=1
```

```
# Einen Pod loeschen -> Deployment erzeugt neuen Pod mit NEUER IP,
# Traefik tauscht den Eintrag automatisch aus
kubectl delete pod -l app=banana
kubectl get pods -o wide
```

## Schritt 8: Dashboard (optional)

```
kubectl -n ingress port-forward $TPOD 8080:8080
# Browser: http://localhost:8080/dashboard/   (Slash am Ende nicht vergessen)
# HTTP -> Services -> <namespace>-apple-service-80@kubernetes -> Servers
```

## Zusammenfassung

| Frage | Antwort |
|-------|---------|
| Wo steht die Ingress-Konfiguration? | Nicht in einer Datei, sondern im Speicher von Traefik |
| Wie sehe ich sie? | API auf Port 8080 im Traefik-Pod (`/api/http/routers`, `/api/http/services`) |
| Was steht als Backend drin? | Pod-IP:targetPort (aus dem EndpointSlice), nicht die ClusterIP |
| Was passiert bei Pod-Neustart? | Traefik uebernimmt die neue Pod-IP automatisch |

## Hinweis

Die API (Port 8080) ist nur im Cluster erreichbar. Nicht per Ingress oder `api.insecure` ins Internet stellen.
