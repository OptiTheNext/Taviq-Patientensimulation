# VirusTotal-Prüfung für Releases

Der Release-Workflow (`.github/workflows/build.yml`) prüft erzeugte
Release-Artefakte (`TAVIQ.exe`, `TAVIQ-Apple-Silicon-arm64.zip`,
`TAVIQ-Intel-x86_64.zip`) automatisch über die GitHub Action
[`crazy-max/ghaction-virustotal`](https://github.com/crazy-max/ghaction-virustotal)
(`v5.1.0`, per Commit-SHA gepinnt).

## Einrichtung des Secrets

1. In den Repository-Einstellungen unter **Settings → Secrets and variables → Actions**
   ein neues Repository-Secret mit dem Namen `VT_API_KEY` anlegen.
2. Als Wert einen gültigen VirusTotal-API-Schlüssel eintragen.
   Der Schlüssel wird ausschließlich über `secrets.VT_API_KEY` an die Action
   übergeben und niemals im Code oder in Logs ausgegeben.

Fehlt `VT_API_KEY` (z. B. in einem Fork oder vor der Einrichtung), überspringt
der Workflow den VirusTotal-Upload mit einer Warnung; die SHA-256-Prüfsummen
werden trotzdem in der Workflow-Zusammenfassung und als `SHA256SUMS.txt` beim
Release bereitgestellt.

## Ablauf im Release-Workflow

- **Auslöser:** Läuft automatisch beim Push eines Versions-Tags (z. B. `v1.2.3`;
  Schritt-für-Schritt-Anleitung in [RELEASE.md](RELEASE.md)).
  `publish-release` legt dafür zuerst ein **Draft-Release** mit den drei
  Build-Artefakten und `SHA256SUMS.txt` an; anschließend ergänzt
  `scan-virustotal` die VirusTotal-Links direkt im Draft. Erst nach eigener
  Prüfung wird das Release in GitHub veröffentlicht.
  Bei manuellen Läufen (`workflow_dispatch`) ist die Prüfung standardmäßig
  deaktiviert und kann über `scan_virustotal` bewusst aktiviert werden
  (kostenlose VirusTotal-Uploads sind öffentlich einseh- und herunterladbar).
- **Rate-Limit & bestehende Berichte:** Die Action nutzt `request_rate: 4`
  (passend zum kostenlosen Limit von 4 Anfragen/Minute) und
  `reuse_existing_report: true`, damit bereits bekannte Dateien anhand ihrer
  SHA-256-Prüfsumme nicht erneut hochgeladen werden müssen.
- **Ausgabe:** VirusTotal-Links erscheinen in der Workflow-Zusammenfassung
  (`summary: true`) und bei Tag-Releases automatisch in den Release-Notes des
  Drafts (`update_release_body: true`). Zusätzlich hängt `publish-release` eine
  `SHA256SUMS.txt` als Release-Asset an.
- **Reihenfolge:** `scan-virustotal` läuft bei Tag-Releases nach
  `publish-release` (über `release_id`), sodass die Dateien und die
  VirusTotal-Ergebnisse bereits vor dem Veröffentlichen im Draft bereitstehen.

## Umgang mit Fehlalarmen (False Positives)

Bei PyInstaller-Einzeldateien (`TAVIQ.exe`) melden einzelne Virenscanner
erfahrungsgemäß gelegentlich Fehlalarme:

- `ghaction-virustotal` lädt die Dateien hoch und verlinkt die Berichte,
  ohne das Release allein wegen einzelner Fehlalarme abzubrechen.
- Bei auffälligen Treffern sollten alle betroffenen Scanner-Namen im
  verlinkten VirusTotal-Bericht geprüft, das Artefakt lokal über
  `SHA256SUMS.txt` verifiziert (siehe
  [RELEASE.md – Downloads prüfen](RELEASE.md#downloads-prüfen)) und Sicherheitsmeldungen gemäß
  [`SECURITY.md`](../SECURITY.md) behandelt werden.
