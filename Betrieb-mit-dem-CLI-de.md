# Betrieb mit dem CLI

[English](Operating-with-the-CLI) · **Deutsch**

| Befehl | Zweck |
|---|---|
| `infravo status` | Version, Adresse und Zustand aller Dienste |
| `infravo doctor` | Prüft Docker, Dateirechte, Speicher, Dienste, Audit-Log und Erreichbarkeit |
| `infravo logs [dienst]` | Protokolle der Dienste |
| `infravo start`, `stop`, `restart [dienst]` | Dienste steuern |
| `infravo admin create` | Weiteren Administrator anlegen |
| `infravo demo [--yes]` | Demo-Modus für Test- und Vorführsysteme, siehe [Installation](Installation-de#demo-modus) |
| `infravo tls status`, `tls install --cert … --key …` | Zertifikat anzeigen bzw. erneuern (nur mit Caddy) |
| `infravo backup`, `backup list`, `backup verify`, `backup schedule`, `restore` | [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung-de) |
| `infravo update check`, `update`, `rollback`, `self-update` | Updates, Rücksetzen und CLI-Aktualisierung: [Updates](Updates-de) |
| `infravo channel [stable\|beta]`, `bundle create` | Update-Kanal und Offline-Bundles: [Update-Kanäle und Offline-Betrieb](Update-Kanaele-und-Offline-Betrieb-de) |
| `infravo updater enable`, `status`, `disable` | Updates aus der Oberfläche: [System-Updates in der Oberfläche](System-Updates-in-der-Oberflaeche-de) |
| `infravo artisan <befehl>` | Artisan-Befehle in der Anwendung, z. B. `audit:verify` |
| `infravo shell [dienst]`, `exec <dienst> <befehl>` | Shell bzw. Befehl im Container |
| `infravo uninstall [--purge]` | Container entfernen; mit `--purge` auch alle Daten |

CLI und Installer sind nur auf Englisch.

Alles liegt in `/opt/infravo` (änderbar mit `INFRAVO_HOME`): `compose.yaml` (wird bei Updates ersetzt), `compose.override.yaml` (veröffentlichte Ports), `.env` (Geheimnisse und Einstellungen) und optional `compose.custom.yaml` für eigene Anpassungen. Die Daten liegen in Docker-Volumes (`mysql`, `redis`, `storage`, Zertifikate).

Die Anwendung läuft als PHP-FPM-Image (`docker/Dockerfile`, Ziel `app`: Rollen `fpm`, `queue`, `scheduler`) hinter einem nginx-Image (Ziel `web`, nur HTTP) und ohne Root-Rechte (Benutzer `www-data`, abgelegte Linux-Capabilities, keine neuen Privilegien). Releases entstehen durch einen Git-Tag `vX.Y.Z`: Die Pipeline (`.github/workflows/release.yml`) baut Multi-Arch-Images (amd64, arm64), prüft sie mit Trivy, erzeugt SBOM und Herkunftsnachweis, signiert sie mit cosign und veröffentlicht CLI, `compose.yaml`, `install.sh` und signierte Prüfsummen. Updates lassen sich auch in der Oberfläche auslösen ([System-Updates in der Oberfläche](System-Updates-in-der-Oberflaeche-de)).
