# Operating with the CLI

**English** · [Deutsch](Betrieb-mit-dem-CLI-de)

| Command | Purpose |
|---|---|
| `infravo status` | Version, address and state of all services |
| `infravo doctor` | Checks Docker, file permissions, disk space, services, audit log and reachability |
| `infravo logs [service]` | Service logs |
| `infravo start`, `stop`, `restart [service]` | Control the services |
| `infravo admin create` | Create another administrator |
| `infravo demo [--yes]` | Demo mode for test and demo systems, see [Installation](Installation#demo-mode) |
| `infravo tls status`, `tls install --cert … --key …` | Show or renew the certificate (Caddy only) |
| `infravo backup`, `backup list`, `backup verify`, `backup schedule`, `restore` | [Backup and restore](Backup-and-Restore) |
| `infravo update check`, `update`, `rollback`, `self-update` | Updates, rollback and CLI self-update: [Updates](Updates) |
| `infravo channel [stable\|beta]`, `bundle create` | Update channel and offline bundles: [Update channels and offline operation](Update-Channels-and-Offline-Operation) |
| `infravo updater enable`, `status`, `disable` | Updates from the interface: [System updates in the interface](System-Updates-in-the-Interface) |
| `infravo artisan <command>` | Artisan commands in the application, e.g. `audit:verify` |
| `infravo shell [service]`, `exec <service> <command>` | Shell or command in a container |
| `infravo uninstall [--purge]` | Remove the containers; with `--purge` also all data |

The CLI and the installer are English only.

Everything lives in `/opt/infravo` (change with `INFRAVO_HOME`): `compose.yaml` (replaced on updates), `compose.override.yaml` (published ports), `.env` (secrets and settings) and optionally `compose.custom.yaml` for your own adjustments. The data lives in Docker volumes (`mysql`, `redis`, `storage`, certificates).

The application runs as a PHP-FPM image (`docker/Dockerfile`, target `app`: roles `fpm`, `queue`, `scheduler`) behind an nginx image (target `web`, HTTP only) and without root privileges (user `www-data`, dropped Linux capabilities, no new privileges). Releases are created by a Git tag `vX.Y.Z`: the pipeline (`.github/workflows/release.yml`) builds multi-arch images (amd64, arm64), scans them with Trivy, generates SBOM and provenance, signs them with cosign and publishes the CLI, `compose.yaml`, `install.sh` and signed checksums. Updates can also be started from the interface ([System updates in the interface](System-Updates-in-the-Interface)).
