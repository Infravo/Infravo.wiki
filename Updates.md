# Updates

**English** · [Deutsch](Updates-de)

```sh
infravo update check          # Is a newer version available? (exit code 10 = yes)
infravo update                # Update to the latest version
infravo update --version 1.4.2 --passphrase-file /root/.infravo-backup-key
infravo rollback              # Go back to the version before the last update
```

An update replaces the container images; new PHP versions and security updates of the base images are therefore part of a normal release. How `infravo update` works:

1. **Check:** the release (`release.json`, `compose.yaml`) is downloaded and checked against the checksums. If `cosign` is installed, the checksum signature is verified as well (`INFRAVO_REQUIRE_SIGNATURE=1` makes it mandatory). A release can require a minimum version for a direct update and a newer CLI; the CLI then updates itself.
2. **Pre-checks:** all services must be healthy and at least 5 GB of disk space free. If a release changes the MySQL version, the CLI requires explicit confirmation with `--allow-db-upgrade`.
3. **Pull while running:** the new images are pulled while Infravo keeps running. Their digest must match the one in the release.
4. **Maintenance mode and backup:** Infravo goes into maintenance mode, then a backup is created (`…-pre-update-<old>-to-<new>`) as the basis for a rollback.
5. **Switch:** migrations run with the new image, then the services restart. A health check tests `/up`, the sign-in page, the audit log hash chain, the queue worker and the scheduler.
6. **Automatic rollback:** if a migration, the start or the health check fails, the CLI restores the old version and the backup, because migrations cannot be reversed. The outcome is recorded as `update.completed` or `update.rolled_back` in the audit log.

`infravo rollback` goes back manually after a successful update; all changes since the update are lost. The state of the last update is in `update.state`, the result of the last check in `update-status.json` (for the interface). With `--no-backup` no backup is made, and an automatic rollback is then not possible.

**For maintainers:** `docker/release.meta` controls `min_upgrade_from`, `requires_cli` and `breaking` in the manifest. When the format of `.env` or the Compose file changes, increase `CLI_TEMPLATE` in `infravo`; new `.env` keys are added by a function `env_step_<n>` in the CLI. Database migrations must be written so that a failed run can safely be repeated (the rollback restores the backup).
