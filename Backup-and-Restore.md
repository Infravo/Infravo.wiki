# Backup and restore

**English** · [Deutsch](Sicherung-und-Wiederherstellung-de)

```sh
infravo backup --passphrase-file /root/.infravo-backup-key   # encrypted backup to /opt/infravo/backups
infravo backup schedule --daily 02:30 --keep 14 --passphrase-file /root/.infravo-backup-key
infravo backup verify latest --deep --passphrase-file /root/.infravo-backup-key
infravo restore latest --passphrase-file /root/.infravo-backup-key
```

A backup is a single file `infravo-<version>-<timestamp>.tar.gz[.enc]` with a checksum file. It contains the database, the **audit log** (separate schema), all files (attachments, branding, profile pictures), the configuration (`.env`, Compose files, Caddyfile, certificates, and with Caddy and ACME also the certificate data) and a manifest. Redis (sessions, cache, queued jobs) is not backed up.

- **Encryption:** as soon as a passphrase is configured, every backup is encrypted with AES-256 and PBKDF2: scheduled ones, those started in the interface, the backup before an update and the safety copy before a restore. Set it once in `.env`, either as `INFRAVO_BACKUP_PASSPHRASE=…` or, stricter, as `INFRAVO_BACKUP_PASSPHRASE_FILE=/opt/infravo/backup.pass` (a file below the installation folder with mode 600; unlike `.env`, the application containers never see it). `--passphrase-file` and the environment variable of the same name still work for single commands. Because `.env` holds all secrets (including `APP_KEY`, without which encrypted settings cannot be read), always encrypt backups and keep a copy of the passphrase **away from the server**: without it, a backup cannot be restored on a new server. Without a passphrase the CLI warns; `--no-env` leaves `.env` out (then the backup cannot be restored on a new server either).
- **Consistency:** the database dump is a consistent snapshot (`--single-transaction`). With `--maintenance` the application is in maintenance mode during the backup, so the files match the dump exactly.
- **Schedule:** `backup schedule` sets up a systemd timer (or `/etc/cron.d/infravo-backup`), keeps the last N backups with `--keep` and can copy each new backup elsewhere with `--post-hook 'rsync -a "$INFRAVO_BACKUP_FILE" backup@nas:/srv/infravo/'`. A backup on the same server does not protect against losing that server; copy it off the server. `infravo doctor` warns when the last backup is older than two days.
- **Verify:** `backup verify` checks checksums, decryption and the archive; with `--deep` the backup is restored into a throwaway database as a test and the audit log hash chain is checked. That is the proof that a backup can be restored (ISO 27001 A.8.13).
- **Restore:** `restore` first makes a safety copy of the current state and imports the backup into a temporary schema as a test; only when that succeeds are the database, audit log and files replaced, otherwise the current data stays untouched. A backup from a newer version than the installed one is refused; for an older one the migrations run automatically. On a **new, empty server**, `infravo restore <file>` is enough (download the CLI with `install.sh` first, without `infravo install`): configuration, certificates, data and files are taken from the backup.
- **Audit log:** backups, restores and failures are recorded as `backup.*` and `restore.*` in the audit log (and therefore in the SIEM). After a restore, the audit entries since the backup time are missing from the database; the SIEM copy still has them.
