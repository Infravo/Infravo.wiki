# Updates

[English](Updates) · **Deutsch**

```sh
infravo update check          # Ist eine neuere Version verfügbar? (Exit-Code 10 = ja)
infravo update                # Auf die neueste Version aktualisieren
infravo update --version 1.4.2 --passphrase-file /root/.infravo-backup-key
infravo rollback              # Auf die Version vor dem letzten Update zurücksetzen
```

Ein Update ersetzt die Container-Images; deshalb gehören auch neue PHP-Versionen und Sicherheitsupdates der Basis-Images zu einem normalen Release. Ablauf von `infravo update`:

1. **Prüfen:** Das Release (`release.json`, `compose.yaml`) wird geladen und gegen die Prüfsummen geprüft. Ist `cosign` installiert, wird zusätzlich die Signatur der Prüfsummen geprüft (`INFRAVO_REQUIRE_SIGNATURE=1` macht sie zur Pflicht). Das Release kann eine Mindestversion für das direkte Update und ein neueres CLI verlangen; das CLI aktualisiert sich dann selbst.
2. **Vorprüfung:** Alle Dienste müssen gesund sein, mindestens 5 GB Speicher frei. Ändert ein Release die MySQL-Version, verlangt das CLI die ausdrückliche Bestätigung mit `--allow-db-upgrade`.
3. **Laden im laufenden Betrieb:** Die neuen Images werden geladen, während Infravo weiterläuft. Ihr Digest muss dem aus dem Release entsprechen.
4. **Wartungsmodus und Sicherung:** Infravo geht in den Wartungsmodus, danach entsteht eine Sicherung (`…-pre-update-<alt>-to-<neu>`), die Grundlage für den Rollback.
5. **Umschalten:** Migrationen laufen mit dem neuen Image, dann starten die Dienste neu. Ein Gesundheitstest prüft `/up`, die Anmeldeseite, die Hash-Kette des Audit-Logs sowie Queue-Worker und Scheduler.
6. **Automatischer Rollback:** Scheitert Migration, Start oder Gesundheitstest, stellt das CLI die alte Version samt Sicherung wieder her, denn Migrationen sind nicht umkehrbar. Der Vorgang steht als `update.completed` bzw. `update.rolled_back` im Audit-Log.

`infravo rollback` setzt nach einem erfolgreichen Update manuell zurück; alle Änderungen seit dem Update gehen dabei verloren. Der Zustand des letzten Updates steht in `update.state`, das Ergebnis der letzten Prüfung in `update-status.json` (für die Oberfläche). Mit `--no-backup` entfällt die Sicherung, ein automatischer Rollback ist dann nicht möglich.

**Für Maintainer:** `docker/release.meta` steuert `min_upgrade_from`, `requires_cli` und `breaking` im Manifest. `infravo` wird bei Änderungen am Format von `.env` oder Compose-Datei mit `CLI_TEMPLATE` erhöht; neue `.env`-Schlüssel ergänzt eine Funktion `env_step_<n>` im CLI. Datenbank-Migrationen müssen so geschrieben sein, dass ein fehlgeschlagener Lauf gefahrlos wiederholbar ist (der Rollback stellt die Sicherung wieder her).
