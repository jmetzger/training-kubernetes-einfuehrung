# AWS Secrets Manager + KMS an Kubernetes anbinden

Wenn die Secrets bereits in AWS Secrets Manager liegen (dort per KMS verschlüsselt),
ist der gängige Weg der **External Secrets Operator (ESO)**: er läuft im Cluster, holt
sich über eine eng begrenzte IAM-Rolle (IRSA) periodisch den aktuellen Wert aus Secrets
Manager und legt daraus ein ganz normales Kubernetes-`Secret` an — das dann wie jedes andere Secret per
`env`/`envFrom`/Volume genutzt wird ([Überblick](/kubernetes/secrets/credentials-overview.md)).

![AWS Secrets Manager + KMS via External Secrets Operator](img/03-aws-secrets-manager-eso.svg)

**Warum ESO die bevorzugte Wahl ist:**

| Kriterium | External Secrets Operator (ESO) | AWS Secrets Store CSI Driver |
|---|---|---|
| Verbreitung / Doku | Sehr weit verbreitet, viele Backends (nicht nur AWS) | AWS-spezifisch, weniger verbreitet |
| GitOps-fähig | Ja — Manifest referenziert nur die ARN | Ja — ähnliches Prinzip |
| Erzeugt natives `Secret`-Objekt | Ja → funktioniert mit `env`/`envFrom` | Optional (Sync-Feature), Standard ist reiner Volume-Mount |
| Ohne persistentes `Secret`-Objekt | Nein, per Design | Ja — etwas kleinere Angriffsfläche |

Für die meisten Fälle (v.a. wenn ENV-Variablen gebraucht werden) ist ESO der pragmatischste
Weg. Nur wenn bewusst **kein** Kubernetes-`Secret`-Objekt im Cluster persistiert werden soll,
lohnt sich der CSI Driver.

## Wer darf was lesen?

**Bei ESO** authentifiziert sich nicht der App-Pod bei AWS, sondern ESO selbst. Der Pod bindet
nur das fertige Kubernetes-`Secret` ein. Die Trennung muss deshalb so aufgebaut werden:

| Ebene | Was sie begrenzt |
|---|---|
| Namespace | Ein Pod kann nur Secrets aus seinem eigenen Namespace einbinden |
| RBAC / Admission Policy | Wer im Namespace Pods anlegen darf, kommt an **alle** Secrets darin |
| `SecretStore` pro Namespace | Jedes Team nutzt eine eigene AWS-Identität |
| IAM-Policy | Diese Identität darf nur z.B. `team-a/*` lesen |

![ESO: Trennung pro Team über SecretStore und IAM-Policy](img/04-eso-trennung-namespace.svg)

Ein gemeinsamer `ClusterSecretStore` mit weiten Rechten trennt nichts: Wer ein `ExternalSecret`
anlegen darf, kann alles anfordern, was die Identität hinter dem Store lesen darf.

IRSA gibt es auf EKS ohne Zusatzaufwand. Außerhalb von AWS nutzt man in der Regel statische
Access Keys, die als Kubernetes-`Secret` im Cluster liegen.

**Beim CSI Driver** (AWS Secrets and Configuration Provider, ASCP) zählt die Identität des
App-Pods: Sein ServiceAccount wird per IRSA oder EKS Pod Identity einer IAM-Rolle zugeordnet.
So entscheidet AWS pro Pod, was gelesen werden darf. ASCP setzt laut AWS EKS voraus.

![CSI Driver mit ASCP: AWS entscheidet pro Pod](img/05-csi-driver-ascp.svg)

## Schritt für Schritt

- [External Secrets Operator (ESO) einrichten](/aws/eso-secrets-manager-setup.md)
- [AWS CSI Provider einrichten](/aws/csi-secrets-manager-setup.md)
