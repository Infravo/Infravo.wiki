# Update-Kanäle und Offline-Betrieb

[English](Update-Channels-and-Offline-Operation) · **Deutsch**

- **Kanäle:** `stable` (Standard) liefert nur fertige Releases, `beta` zusätzlich Vorabversionen. Anzeigen und wechseln mit `infravo channel [stable|beta]`, bei der Installation mit `--channel beta`. Der Kanal steht auch auf der Seite System-Updates. Ein Wechsel zurück auf `stable` führt nie zu einem Downgrade.
- **Offline-Bundles:** Auf einem Rechner mit Internet und Docker erzeugt `infravo bundle create --version X.Y.Z` (optional `--only-infravo` ohne MySQL, Redis und Caddy, `--with-llm`) eine Datei `infravo-bundle-X.Y.Z.tar` mit CLI, Release-Dateien und allen Images. Die Images werden dabei gegen die Digests des Release-Manifests geprüft und ihre IDs im Bundle festgehalten. Auf dem Zielserver ohne Internet: das CLI aus dem Bundle entnehmen (`tar -xOf infravo-bundle-X.Y.Z.tar ./infravo > infravo`), dann `infravo install --bundle infravo-bundle-X.Y.Z.tar` bzw. `infravo update --bundle infravo-bundle-X.Y.Z.tar`. Übermitteln Sie die `.sha256`-Datei getrennt vom Bundle und prüfen Sie sie vor dem Einspielen. Updates per Bundle laufen auf dem Server mit dem CLI, nicht über die Oberfläche.
- **Release-Prozess für Maintainer:** siehe [Release-Prozess](Release-Prozess-de).
