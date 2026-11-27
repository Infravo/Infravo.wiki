# Installation auf einem eigenen Server

[English](Installation) · **Deutsch**

Infravo läuft als Docker-Compose-Stack (Anwendung, Queue-Worker, Scheduler, MySQL, Redis, OCR). Voraussetzungen: Linux-Server mit Docker 24 oder neuer samt Compose v2, mindestens 4 GB RAM und 10 GB freier Speicher, Zugriff mit `sudo`.

```sh
curl -fsSL https://get.infravo.de | sudo sh
```

Der Installer lädt das Kommandozeilenprogramm `infravo`, prüft dessen Prüfsumme und startet die Einrichtung. Sie fragt nach der Domain und danach, ob ein Caddy-Server mitinstalliert werden soll oder ein eigener Reverse Proxy zum Einsatz kommt, erzeugt alle Geheimnisse (`/opt/infravo/.env`, Rechte 600), richtet Datenbank und das revisionssichere Audit-Log ein und legt den ersten Administrator an. Ohne Rückfragen:

```sh
curl -fsSL https://get.infravo.de | sudo sh -s -- --domain infravo.firma.de --proxy caddy --tls acme --yes
```

Bei der Einrichtung wählen Sie, wer HTTPS übernimmt:

| `--proxy` | Verwendung |
|---|---|
| `caddy` | Ein Caddy-Server wird mitinstalliert und belegt Port 80 und 443. Das Zertifikat kommt je nach `--tls` aus Ihrer eigenen CA (`files`, PEM-Dateien mit `--cert` und `--key`), aus Caddys interner CA (`internal`), von Let's Encrypt (`acme`) oder von einem eigenen ACME-Server wie step-ca (`acme-custom` mit `--acme-url`, optional `--acme-root`). |
| `external` | Kein Caddy. Infravo bietet nur HTTP an (Standard `127.0.0.1:8080`, änderbar mit `--bind` und `--http-port`); Ihr eigener Reverse Proxy (nginx, Traefik, HAProxy, …) terminiert TLS, leitet an diese Adresse weiter und setzt `Host`, `X-Forwarded-Proto` und `X-Forwarded-For`. Die öffentliche Adresse geben Sie mit `--public-url` an. |

Beispiel für ein internes Netz mit eigener CA (PEM mit Zwischenzertifikaten, Schlüssel unverschlüsselt):

```sh
sudo infravo install --proxy caddy --tls files --cert fullchain.pem --key key.pem --domain infravo.firma.intern
```

Das Zertifikat wird beim Installieren geprüft (Paar, Ablauf, Name). Ein neues Zertifikat aus Ihrer CA spielen Sie ohne Ausfall ein mit `infravo tls install --cert … --key …`; `infravo doctor` warnt 14 Tage vor Ablauf.

Weitere Optionen: `--http-port`, `--https-port`, `--bind`, `--version X.Y.Z`, `--with-llm` (lokales Sprachmodell für die Rechnungserkennung, braucht etwa 6 GB RAM) und `--no-admin`.

Die Oberfläche startet auf Englisch. Die Standardsprache ändern Sie unter **Einstellungen → Allgemein → Sprache**; jeder Benutzer kann im Profil seine eigene Sprache wählen: [Sprachen](Sprachen-de).

## Demo-Modus

Für Test- und Vorführsysteme füllt `infravo demo` die Installation mit Beispieldaten (Lieferanten, Geräte, Software, Verträge, Budgets, Subnetze, Aufgaben) und legt den Benutzer **Admin** mit dem Passwort **Admin** an. Der Befehl verlangt zur Bestätigung die Eingabe `DEMO` (oder `--yes`). Lokal entspricht das `php artisan infravo:demo`.

**Niemals auf einem produktiven System ausführen:** Das Konto „Admin“ hat ein bekanntes Passwort und volle Rechte.
