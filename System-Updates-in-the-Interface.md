# System updates in the interface

**English** · [Deutsch](System-Updates-in-der-Oberflaeche-de)

Under **Settings → System updates**, authorized users see the installed version (with PHP version), the latest available version with its change list, the last backup and the progress of the running job. From there they can check for updates, create a backup, update, and roll back to the previous version after an update. The page reloads as soon as Infravo is reachable again after the restart.

- **Permissions:** `View:SystemUpdates` (see the page) and `Update:SystemUpdates` (start jobs); super admins have both. Updating asks for your own password; rolling back also requires typing the confirmation word shown in the dialog. Users who only sign in via SSO have no password and just confirm.
- **Updater container:** the application itself has no access to Docker. It drops jobs as small files in a shared folder (`run/requests`), and the `updater` container runs them with the same CLI (check, update [optionally to a version], back up, roll back). It validates every job strictly (fixed list of actions, version format, no older than 15 minutes), has no network port, runs read-only and, like the CLI, checks checksums, optionally the signature, and image digests. The application can only read the status folder.
- **Security trade-off:** the updater gets the Docker socket, which equals root access to the server. If you do not want that, install with `--no-updater` or remove it with `infravo updater disable` and keep updating with `infravo update`. A compromised application can only trigger actions from the fixed list, and only for releases that match the checksums and digests of the release manifest.
- **Setting it up later:** `infravo updater enable` | `status` | `disable`.
- **Check interval:** the updater checks for new versions every six hours. On servers without internet access, turn this off with `INFRAVO_UPDATE_CHECK=0` in `.env`.
- **Encrypted backups:** if the passphrase file (`backup schedule --passphrase-file`) is outside `/opt/infravo`, the updater cannot read it; keep it below the installation folder.
- **Newer CLI required:** if a release requires a newer CLI than the running updater, the updater briefly starts a container with the target version's updater image (digest checked) and runs the update there.
