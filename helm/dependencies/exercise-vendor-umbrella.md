# Abhaengigkeit in einem Hersteller-Chart ersetzen

## Hintergrund

Ein Hersteller liefert ein Umbrella-Chart (ein Chart mit weiteren Charts als Abhaengigkeiten).
Du willst seine Datenbank durch eine eigene Version ersetzen, sein Chart aber nicht dauerhaft aendern.

![Ueberblick](../images/umbrella-abhaengigkeit-ersetzen.svg)

| Was willst du aendern? | Weg |
|------------------------|-----|
| Konfiguration | Values |
| Zusaetzliche Objekte | eigene Templates im Wrapper-Chart |
| Abhaengigkeit ersetzen, mit `condition` | abschalten und eigene eintragen |
| Abhaengigkeit ersetzen, ohne `condition` | Schalter in einer Kopie nachruesten (diese Uebung) |
| Feld, das kein Value ist | Post-Renderer |

Die Charts hier sind nachgebaut und enthalten nur ConfigMaps. Die "Datenbank" ist also keine echte.

## Schritt 1: Vorbereitung

```
mkdir -p ~/manifests/umbrella
cd ~/manifests/umbrella
```

yq (von mikefarah) installieren, falls `yq --version` nichts findet

```
# download-yq
mkdir -p ~/bin
curl -fsSL -o ~/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
chmod +x ~/bin/yq
export PATH="$HOME/bin:$PATH"
yq --version
```

## Schritt 2: Die "externe" Datenbank in zwei Versionen

```
for v in alt:1.0.0 neu:2.0.0
do
  dir=extern/postgresql-${v%:*}
  mkdir -p $dir/templates
  printf 'apiVersion: v2\nname: postgresql\nversion: %s\n' ${v#*:} > $dir/Chart.yaml
  cat > $dir/templates/cm.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-postgresql
data:
  chartVersion: {{ .Chart.Version | quote }}
EOF
done
```

## Schritt 3: Das Hersteller-Chart (ohne Schalter)

```
mkdir -p hersteller/vendor-umbrella/templates

cat > hersteller/vendor-umbrella/Chart.yaml <<'EOF'
apiVersion: v2
name: vendor-umbrella
version: 1.2.3
dependencies:
  - name: postgresql
    version: 1.0.0
    repository: file://../../extern/postgresql-alt
EOF

cat > hersteller/vendor-umbrella/templates/app.yaml <<'EOF'
{{- define "vendor.text" -}}vom Hersteller{{- end }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-app
data:
  text: {{ include "vendor.text" . | quote }}
  dbHost: "{{ .Release.Name }}-postgresql"
EOF

helm dependency update hersteller/vendor-umbrella
```

Laesst sich die Datenbank abschalten? Nein, ohne `condition` wird der Value ignoriert

```
helm template app hersteller/vendor-umbrella --set postgresql.enabled=false
```

## Schritt 4: Dein Wrapper-Chart

```
mkdir -p mein-chart

cat > mein-chart/Chart.yaml <<'EOF'
apiVersion: v2
name: mein-chart
version: 0.1.0
dependencies:
  - name: vendor-umbrella
    version: 1.2.3
    repository: file://../build/vendor-umbrella
  - name: postgresql
    version: 2.0.0
    repository: file://../extern/postgresql-neu
EOF

cat > mein-chart/values.yaml <<'EOF'
vendor-umbrella:
  postgresql:
    enabled: false
EOF
```

## Schritt 5: Schalter in einer Kopie nachruesten

```
cat > build.sh <<'EOF'
#!/bin/bash
set -euo pipefail
cd "$(dirname "$0")"
rm -rf build mein-chart/charts mein-chart/Chart.lock
mkdir build
# beim echten Chart: helm pull oci://<registry>/vendor-umbrella --version 1.2.3 --untar -d build
cp -r hersteller/vendor-umbrella build/

chart=build/vendor-umbrella/Chart.yaml
yq -e '.dependencies[] | select(.name == "postgresql")' "$chart" >/dev/null
yq -i '(.dependencies[] | select(.name == "postgresql") | .condition) = "postgresql.enabled"' "$chart"

helm dependency update mein-chart
EOF

bash build.sh
cat build/vendor-umbrella/Chart.yaml
```

```
# Nur noch die neue Datenbank (chartVersion 2.0.0)
helm template app mein-chart
```

## Schritt 6: Ausrollen

```
helm upgrade --install app mein-chart -n umbrella-<dein-name> --create-namespace
kubectl get configmaps -n umbrella-<dein-name>
kubectl get configmap app-postgresql -n umbrella-<dein-name> -o yaml
```

## Schritt 7: Kann ich Objekte des Herstellers ueberschreiben?

Benannte Templates (`define`) ja: Das oberste Chart gewinnt

```
mkdir -p mein-chart/templates

cat > mein-chart/templates/_helpers.tpl <<'EOF'
{{- define "vendor.text" -}}von mir{{- end }}
EOF

helm template app mein-chart | grep text:
```

Ganze Objekte nein: Gleiche Art und gleicher Name werden doppelt gerendert

```
cat > mein-chart/templates/doppelt.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-app
data:
  text: "doppelt"
EOF

# Doppelte Objekte finden
helm template app mein-chart | yq -N 'select(. != null) | .kind + "/" + .metadata.name' | sort | uniq -d
```

Was macht Helm damit? Ausprobieren und das Ergebnis ansehen

```
# darf-fehlschlagen
helm install doppelt mein-chart -n umbrella-<dein-name>
helm upgrade app mein-chart -n umbrella-<dein-name>
kubectl get configmap app-app -n umbrella-<dein-name> -o jsonpath='{.data}'
echo
```

Beobachtet mit Helm 4.3.3: `install` und `upgrade` laufen **ohne Fehler** durch. Nach dem `upgrade`
stand in `app-app` der Text `doppelt`, der Stand des Herstellers war ueberschrieben, ohne Warnung.

Verlasse dich nicht darauf, welches Objekt gewinnt: Jedes Objekt darf nur einmal vorkommen.

## Aufraeumen

```
kubectl delete namespace umbrella-<dein-name>
```
