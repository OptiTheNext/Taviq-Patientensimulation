# Releases erstellen

Releases werden vollständig über den Workflow `.github/workflows/build.yml`
gebaut. Auslöser ist der Push eines Versions-Tags (`v1.2.3` bzw. `V1.2.3`;
das Tag muss mit `v`/`V` gefolgt von einer Ziffer beginnen).

> [!IMPORTANT]
> Releases **nicht** über die GitHub-Oberfläche (*Draft a new release*)
> anlegen. Wird dort ein Release mit neuem Tag veröffentlicht, startet der
> Workflow zwar, bricht aber ab, weil das Release bereits veröffentlicht ist;
> es werden dann keine Build-Artefakte angehängt.

## Ablauf

1. Sicherstellen, dass `main` den gewünschten Stand enthält und die Tests
   erfolgreich sind.
2. Versions-Tag erstellen und pushen:

   ```bash
   git switch main
   git pull --ff-only
   git tag -a v1.2.3 -m "TAVIQ v1.2.3"
   git push origin v1.2.3
   ```

3. Den Workflow-Lauf unter **Actions** abwarten. Er
   - führt die Tests aus und baut Windows- und macOS-Artefakte,
   - legt ein **Draft-Release** mit `TAVIQ.exe`,
     `TAVIQ-Apple-Silicon-arm64.zip`, `TAVIQ-Intel-x86_64.zip` und
     `SHA256SUMS.txt` an,
   - ergänzt die VirusTotal-Links in den Release-Notes
     (siehe [VIRUSTOTAL.md](VIRUSTOTAL.md)).
4. Unter **Releases** das Draft öffnen, Dateien, Release-Notes und
   VirusTotal-Ergebnisse prüfen und anschließend auf **Publish release**
   klicken.

Schlägt ein Lauf fehl, kann er für das Draft erneut gestartet werden
(*Re-run jobs*); vorhandene Dateien werden dabei ersetzt. Ein bereits
veröffentlichtes Release wird vom Workflow nie überschrieben.

## Downloads prüfen

Nutzerinnen und Nutzer können heruntergeladene Dateien mit der beim Release
angehängten `SHA256SUMS.txt` prüfen. Beide Dateien in denselben Ordner legen
und dort ausführen:

```bash
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing

# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

Unter Windows (PowerShell) die Prüfsumme anzeigen und mit dem Eintrag in
`SHA256SUMS.txt` vergleichen:

```powershell
Get-FileHash .\TAVIQ.exe -Algorithm SHA256
```

Für jede heruntergeladene Datei muss `OK` (bzw. ein identischer Hashwert)
erscheinen.
