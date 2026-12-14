# Pods wirklich gleichmaessig auf Nodes verteilen

![Ohne Regel, mit Regel, nach Scale-down](/images/pods-verteilen.svg)

## Hintergrund

Kubernetes verteilt Pods *meistens* gut, garantiert es aber nicht.
Mit `topologySpreadConstraints` machst du daraus eine feste Regel.

Die Uebung geht von 3 Worker-Nodes aus. Ersetze ueberall `<tlnN>` durch deinen User (z.B. `tln1`).

## Schritt 1: Ohne Regel

```
mkdir -p ~/manifests/verteilung
cd ~/manifests/verteilung
kubectl create namespace verteilung-<tlnN>
kubectl get nodes
```

Suche dir **einen** Node aus der Liste aus (am besten nicht alle denselben) und setze seinen Namen
ueberall fuer `<node-a>` ein.

Wir sagen dem Scheduler, dass er diesen Node *bevorzugen* soll. So wird sichtbar, was ohne Regel passieren kann.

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
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: kubernetes.io/hostname
                operator: In
                values:
                - <node-a>
      containers:
      - name: nginx
        image: nginx:1.27
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
```

```
kubectl apply -f . -n verteilung-<tlnN>
kubectl rollout status deploy/web -n verteilung-<tlnN>
kubectl get pods -n verteilung-<tlnN> -o wide
```

**Erwartet:** Alle 6 Pods laufen auf `<node-a>` (Spalte `NODE`). Faellt dieser Node aus, ist alles weg.

## Schritt 2: Mit Regel

Ergaenze den Block `topologySpreadConstraints`. Er steht auf derselben Ebene wie `containers`.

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
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: kubernetes.io/hostname
                operator: In
                values:
                - <node-a>
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        nodeTaintsPolicy: Honor
        matchLabelKeys:
        - pod-template-hash
        labelSelector:
          matchLabels:
            app: web
      containers:
      - name: nginx
        image: nginx:1.27
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
```

| Zeile | Bedeutung |
|-------|-----------|
| `maxSkew: 1` | Zwischen vollstem und leerstem Node darf der Unterschied hoechstens 1 sein |
| `topologyKey: kubernetes.io/hostname` | Gezaehlt wird pro Node |
| `whenUnsatisfiable: DoNotSchedule` | Lieber bleibt ein Pod `Pending` (mit `ScheduleAnyway` waere es nur ein Wunsch) |
| `nodeTaintsPolicy: Honor` | Gesperrte Nodes (Taint) zaehlen nicht mit |
| `matchLabelKeys` | Beim Update zaehlen nur die neuen Pods |
| `labelSelector` | Diese Pods werden gezaehlt |

```
kubectl apply -f . -n verteilung-<tlnN>
kubectl rollout status deploy/web -n verteilung-<tlnN>
kubectl get pods -n verteilung-<tlnN> -o wide
```

**Erwartet:** 2 Pods pro Node, obwohl `<node-a>` weiterhin bevorzugt wird.

## Schritt 3: Das Problem beim Scale-down

Die Regel gilt **nur beim Starten** eines Pods. Beim Herunterskalieren wird sie nicht beachtet.

Damit es sicher schief wird, markieren wir die Pods auf `<node-a>` als "zuerst loeschen":

```
kubectl annotate pods -n verteilung-<tlnN> -l app=web --field-selector spec.nodeName=<node-a> controller.kubernetes.io/pod-deletion-cost=-100
kubectl scale deploy web -n verteilung-<tlnN> --replicas=4
kubectl rollout status deploy/web -n verteilung-<tlnN>
kubectl get pods -n verteilung-<tlnN> -o wide
```

**Erwartet:** Je 2 Pods auf zwei Nodes, keiner auf `<node-a>`. Kubernetes korrigiert das nicht von selbst.
(Falls noch Pods mit `Terminating` angezeigt werden: kurz warten und nochmal schauen.)

### Loesung

Starte die Pods neu. Dabei wird die Regel wieder angewendet:

```
kubectl rollout restart deploy/web -n verteilung-<tlnN>
kubectl rollout status deploy/web -n verteilung-<tlnN>
kubectl get pods -n verteilung-<tlnN> -o wide
```

**Erwartet:** 2, 1 und 1 Pod. Dasselbe hilft, wenn ein neuer Node dazukommt.

Merke dir fuer den Alltag, immer beides zusammen auszufuehren:

```
kubectl scale deploy web -n verteilung-<tlnN> --replicas=3
kubectl rollout restart deploy/web -n verteilung-<tlnN>
kubectl rollout status deploy/web -n verteilung-<tlnN>
kubectl get pods -n verteilung-<tlnN> -o wide
```

**Erwartet:** 1 Pod pro Node.

## Aufraeumen

```
kubectl delete namespace verteilung-<tlnN>
```
