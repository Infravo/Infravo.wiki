# Installation on your own server

**English** · [Deutsch](Installation-de)

Infravo runs as a Docker Compose stack (application, queue worker, scheduler, MySQL, Redis, OCR). Requirements: a Linux server with Docker 24 or newer including Compose v2, at least 4 GB RAM and 10 GB free disk space, and `sudo` access.

```sh
curl -fsSL https://get.infravo.de | sudo sh
```

The installer downloads the command-line tool `infravo`, checks its checksum and starts the setup. The setup asks for the domain and whether a Caddy server should be installed or your own reverse proxy is used. It generates all secrets (`/opt/infravo/.env`, permissions 600), sets up the database and the tamper-proof audit log, and creates the first administrator. Without questions:

```sh
curl -fsSL https://get.infravo.de | sudo sh -s -- --domain infravo.example.com --proxy caddy --tls acme --yes
```

During setup you choose who handles HTTPS:

| `--proxy` | Use |
|---|---|
| `caddy` | A Caddy server is installed and uses ports 80 and 443. Depending on `--tls`, the certificate comes from your own CA (`files`, PEM files with `--cert` and `--key`), from Caddy's internal CA (`internal`), from Let's Encrypt (`acme`) or from your own ACME server such as step-ca (`acme-custom` with `--acme-url`, optionally `--acme-root`). |
| `external` | No Caddy. Infravo only serves HTTP (default `127.0.0.1:8080`, change with `--bind` and `--http-port`); your own reverse proxy (nginx, Traefik, HAProxy, …) terminates TLS, forwards to this address and sets `Host`, `X-Forwarded-Proto` and `X-Forwarded-For`. Pass the public address with `--public-url`. |

Example for an internal network with your own CA (PEM with intermediate certificates, unencrypted key):

```sh
sudo infravo install --proxy caddy --tls files --cert fullchain.pem --key key.pem --domain infravo.example.internal
```

The certificate is checked during installation (pair, expiry, name). Install a new certificate from your CA without downtime with `infravo tls install --cert … --key …`; `infravo doctor` warns 14 days before expiry.

More options: `--http-port`, `--https-port`, `--bind`, `--version X.Y.Z`, `--with-llm` (local language model for invoice recognition, needs about 6 GB RAM) and `--no-admin`.

The interface starts in English. Change the default language under **Settings → General → Language**; every user can choose their own language in the profile: [Languages](Languages).

## Demo mode

For test and demo systems, `infravo demo` fills the installation with sample data (suppliers, devices, software, contracts, budgets, subnets, tasks) and creates the user **Admin** with the password **Admin**. The command asks you to type `DEMO` to confirm (or pass `--yes`). Locally, the equivalent is `php artisan infravo:demo`.

**Never run it on a production system:** the account "Admin" has a known password and full permissions.
