# Helm - Warum ? 

## Basis 

```
Ein Paket für alle Komponenten
Einfaches Installieren, Updaten und deinstallieren
Konfigurations-Values-Files übergeben zum Konfigurieren
Feststehende Struktur
Versionierung (jedes Chart hat ein Version)
In meinem Kubernetes-Cluster kann ich sehen, welche Version des Charts/der Charts installiert wurde
Ein Chart für viele Kunden und für viele Umgebungen (Chart und passe das mit Konfigurationswerten an)
```

## Logik in templates 

```
Helm verwendet templates, in den PLatzhalter drin sind
Daraus am Ende bei ausführung helm install manifeste, die an den kube-api-server geschickt werden
Ich habe die Möglichkeit in diese Platzhalter Logik einzubauen (z.B. wenn diese Konfig-Wert "soundso" ist, dann mache xy )
```
