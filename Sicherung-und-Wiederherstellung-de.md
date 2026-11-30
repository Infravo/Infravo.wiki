# Sicherung und Wiederherstellung

[English](Backup-and-Restore) · **Deutsch**

```sh
infravo backup --passphrase-file /root/.infravo-backup-key   # verschlüsselte Sicherung nach /opt/infravo/backups
infravo backup schedule --daily 02:30 --keep 14 --passphrase-file /root/.infravo-backup-key
infravo backup verify latest --deep --passphrase-file /root/.infravo-backup-key
infravo restore latest --passphrase-file /root/.infravo-backup-key
```

Eine Sicherung ist eine einzelne Datei `infravo-<Version>-<Zeitstempel>.tar.gz[.enc]` mit Prüfsummen-Datei. Sie enthält die Datenbank, das **Audit-Log** (eigenes Schema), alle Dateien (Anhänge, Branding, Profilbilder), die Konfiguration (`.env`, Compose-Dateien, Caddyfile, Zertifikate, bei Caddy mit ACME auch die Zertifikatsdaten) und ein Manifest. Redis (Sitzungen, Cache, wartende Jobs) wird nicht gesichert.

- **Verschlüsselung:** Mit `--passphrase-file` (oder der Umgebungsvariable `INFRAVO_BACKUP_PASSPHRASE`) wird AES-256 mit PBKDF2 verwendet. Weil die `.env` alle Geheimnisse enthält (auch den `APP_KEY`, ohne den verschlüsselte Einstellungen unlesbar sind), sollten Sicherungen immer verschlüsselt werden und die Passphrase **getrennt vom Server** aufbewahrt werden. Ohne Passphrase wird gewarnt; `--no-env` lässt die `.env` weg (dann ist keine Wiederherstellung auf einem neuen Server möglich).
- **Konsistenz:** Der Datenbank-Auszug ist ein konsistenter Schnappschuss (`--single-transaction`). Mit `--maintenance` ist die Anwendung während der Sicherung im Wartungsmodus, sodass auch die Dateien exakt zum Auszug passen.
- **Zeitplan:** `backup schedule` richtet einen systemd-Timer (oder `/etc/cron.d/infravo-backup`) ein, behält mit `--keep` die letzten N Sicherungen und kann mit `--post-hook 'rsync -a "$INFRAVO_BACKUP_FILE" backup@nas:/srv/infravo/'` jede neue Sicherung an einen anderen Ort kopieren. Eine Sicherung auf demselben Server schützt nicht vor dessen Verlust; kopieren Sie sie extern. `infravo doctor` warnt, wenn die letzte Sicherung älter als zwei Tage ist.
- **Prüfen:** `backup verify` kontrolliert Prüfsummen, Entschlüsselung und Archiv; mit `--deep` wird die Sicherung zur Probe in eine Wegwerf-Datenbank eingespielt und die Hash-Kette des Audit-Logs geprüft. Das ist der Nachweis, dass eine Sicherung wiederherstellbar ist (ISO 27001 A.8.13).
- **Wiederherstellen:** `restore` legt zuerst eine Sicherheitskopie des aktuellen Stands an und spielt die Sicherung testweise in ein temporäres Schema ein; erst wenn das gelingt, werden Datenbank, Audit-Log und Dateien ersetzt, sonst bleiben die aktuellen Daten unverändert. Eine Sicherung einer neueren Version als der installierten wird abgelehnt; bei einer älteren laufen die Migrationen automatisch. Auf einem **neuen, leeren Server** genügt `infravo restore <Datei>` (CLI vorher mit `install.sh` laden, ohne `infravo install`): Konfiguration, Zertifikate, Daten und Dateien werden aus der Sicherung übernommen.
- **Audit-Log:** Sicherung, Wiederherstellung und Fehlschläge werden als `backup.*` und `restore.*` im Audit-Log (und damit im SIEM) vermerkt. Nach einer Wiederherstellung fehlen die Audit-Einträge seit dem Sicherungszeitpunkt in der Datenbank; die SIEM-Kopie enthält sie weiterhin.
