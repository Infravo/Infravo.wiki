# Update channels and offline operation

**English** · [Deutsch](Update-Kanaele-und-Offline-Betrieb-de)

- **Channels:** `stable` (default) only gets finished releases, `beta` also pre-releases. Show and switch with `infravo channel [stable|beta]`, or during installation with `--channel beta`. The channel is also shown on the System updates page. Switching back to `stable` never downgrades.
- **Offline bundles:** on a machine with internet and Docker, `infravo bundle create --version X.Y.Z` (optionally `--only-infravo` without MySQL, Redis and Caddy, and `--with-llm`) creates a file `infravo-bundle-X.Y.Z.tar` with the CLI, release files and all images. The images are checked against the digests of the release manifest and their IDs are recorded in the bundle. On the target server without internet: extract the CLI from the bundle (`tar -xOf infravo-bundle-X.Y.Z.tar ./infravo > infravo`), then run `infravo install --bundle infravo-bundle-X.Y.Z.tar` or `infravo update --bundle infravo-bundle-X.Y.Z.tar`. Transfer the `.sha256` file separately from the bundle and check it before importing. Bundle updates run on the server with the CLI, not from the interface.
- **Release process for maintainers:** see [Release process](Release-Process).
