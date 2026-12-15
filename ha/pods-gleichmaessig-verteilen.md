# Pods wirklich gleichmaessig auf Nodes verteilen

![6 Pods gleichmaessig auf 3 Nodes](/images/pods-verteilen.svg)

Ersetze `<tlnN>` durch deinen User (z.B. `tln1`).

## Schritt 1: Vorbereitung

```
mkdir -p ~/manifests/verteilung
cd ~/manifests/verteilung
kubectl create namespace verteilung-<tlnN>
```

## Schritt 2: Deployment mit Verteil-Regel

```
# vi 01-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 6
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        matchLabelKeys:
        - pod-template-hash
        labelSelector:
          matchLabels:
            app: web
      containers:
      - name: nginx
        image: nginx:1.27
```

| Zeile | Bedeutung |
|-------|-----------|
| `maxSkew: 1` | Die Nodes duerfen sich um hoechstens 1 Pod unterscheiden |
| `topologyKey: kubernetes.io/hostname` | Gezaehlt wird pro Node |
| `whenUnsatisfiable: DoNotSchedule` | Die Regel ist verbindlich, nicht nur ein Wunsch |
| `matchLabelKeys` | Auch nach einem Update bleibt es gleichmaessig |
| `labelSelector` | Diese Pods werden gezaehlt |

> **Hinweis: Warum `matchLabelKeys`?**
> Bei einem Update laufen alte und neue Pods gleichzeitig.
> Ohne diese Zeile zaehlt der Scheduler beide zusammen: Ein Node mit vielen alten Pods wirkt voll,
> die neuen Pods weichen aus. Sind die alten Pods weg, kann dieser Node leer sein (z.B. 3 / 3 / 0).
> Mit der Zeile zaehlt er nur die Pods der neuen Version.

```
kubectl apply -f . -n verteilung-<tlnN>
kubectl rollout status deploy/web -n verteilung-<tlnN>
kubectl get pods -n verteilung-<tlnN> -o wide
```

**Erwartet:** In der Spalte `NODE` hat jeder der 3 Nodes genau 2 Pods.

## Aufraeumen

```
kubectl delete namespace verteilung-<tlnN>
```
