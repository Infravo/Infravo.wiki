# Lokale Entwicklung

[English](Local-Development) · **Deutsch**

Voraussetzungen und Abläufe für die Entwicklung auf dem eigenen Rechner. Für den Betrieb auf einem Server siehe [Installation](Installation-de).

## Lokaler Start

Voraussetzungen: Docker mit Compose sowie für das initiale Bootstrap PHP ab 8.4 und Composer. Node ist im Sail-Container enthalten.

```sh
cd infravo
composer run setup
```

Der Befehl installiert die gesperrten Paketversionen, legt eine fehlende `.env` an, erzeugt fehlende lokale Schlüssel, startet die Container, migriert MySQL, initialisiert Rollen/Berechtigungen und baut die Frontend-Assets. Bestehende Schlüssel und Daten bleiben erhalten. Es wird kein Benutzer angelegt.

Das Panel verwendet den Pfad `/infravo`.

Die bereits eingerichtete Umgebung lässt sich anschließend mit `composer run dev` oder `docker compose up -d` starten. Anmelden unter [http://localhost:8000/infravo/login](http://localhost:8000/infravo/login).

| Dienst | Aufgabe |
| --- | --- |
| `laravel.test` | PHP 8.5 / Laravel, Webzugriff nur über `127.0.0.1:8000` |
| `mysql` | MySQL 9.7, Anwendungsdatenbank `infravo`, separate Testdatenbank `testing` |
| `redis` | Redis 8.12 mit Authentifizierung und persistentem Volume; Cache, Sessions und Queue |
| `queue` | Redis-Worker mit drei Versuchen und 90 Sekunden Timeout |
| `scheduler` | Laravel-Scheduler; entfernt täglich fehlgeschlagene Jobs älter als 30 Tage |


MySQL und Redis veröffentlichen keine Host-Ports. Daten liegen in den Compose-Volumes. `composer run stop` stoppt die Dienste und erhält diese Daten. Die Compose-Datei ist `compose.yaml`; Laravel Sail stellt die PHP-Laufzeit und die CLI-Helfer bereit.

## Migrationen und erster Administrator

```sh
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail artisan infravo:create-admin
```

Der Admin-Befehl fragt Name, E-Mail-Adresse und ein Passwort ab mindestens zwölf Zeichen ab. Passwort und Bestätigung werden verdeckt eingegeben. Passwörter werden gehasht; ein bestehendes Konto wird nicht automatisch zum Administrator gemacht. Der Seeder legt ausschließlich die Rollen `super_admin`, `panel_user` und die Panel-Berechtigungen an.

Neue Benutzer erhalten keine Rolle automatisch. Nur ausdrücklich vergebene Rollen `super_admin` oder `panel_user` erlauben den Panel-Zugang. `panel_user` darf zunächst das Dashboard nutzen; Rollenverwaltung und Änderungsprotokolle erfordern zusätzliche Berechtigungen. Der Super-Administrator kann diese im Shield-Panel verwalten. Öffentliche Registrierung ist deaktiviert.


Fehlende lokale MySQL-/Redis-Schlüssel können mit `php artisan infravo:configure-local` erzeugt werden. Vorhandene Schlüssel bleiben erhalten; `.env` wird nicht versioniert und erhält Dateirechte `0600`.

## Übersetzungen

Oberflächentexte stehen im Code auf Englisch in `__()`; die deutschen Übersetzungen liegen in `lang/de.json`. Details: [Sprachen](Sprachen-de#übersetzen). Protokollmeldungen, Konsolenausgaben, API- und MCP-Texte sowie Audit-Einträge sind nur englisch.

## Integrierte Plugins

- [Filament Shield](https://filamentphp.com/plugins/bezhansalleh-shield): Rollen und Berechtigungen auf Basis von Spatie Permission, mit registrierten Policies und strikter Filament-Autorisierung.
- [ActivityLog](https://filamentphp.com/plugins/rmsramos-activitylog): lesbare Änderungsprotokolle. Benutzerprofil-, Rollen-, Rechtezuweisungs- und SSO-Verknüpfungsänderungen werden protokolliert. Passwörter und Tokens werden ausgeschlossen; Wiederherstellungsaktionen sind verborgen.
- [Filament Socialite](https://filamentphp.com/plugins/dododedodonl-socialite): erweiterbare OAuth-Anmeldung, vorbereitet für Microsoft Entra ID über [SocialiteProviders Microsoft](https://socialiteproviders.com/Microsoft/).

## Entwicklung und Prüfungen

```sh
composer test
composer run test:mysql
# Prüft zusätzlich Redis und den tatsächlich laufenden Queue-Worker:
docker compose exec -T -e INFRAVO_INFRASTRUCTURE_TESTS=1 laravel.test php artisan test --filter=InfrastructureTest
./vendor/bin/sail artisan schedule:list
docker compose ps
```

Standardtests verwenden ausschließlich SQLite im Arbeitsspeicher; das benötigte Speicherlimit (2 GB) ist in `phpunit.xml` gesetzt. Der MySQL-Testlauf verwendet ausschließlich die Datenbank `testing`. Der Infrastrukturtest erstellt einen temporären Cache-Eintrag und Queue-Job und räumt seinen Cache-Eintrag wieder auf.

Für Frontend-Änderungen: `./vendor/bin/sail npm run build`. Optional `./vendor/bin/sail npm run dev -- --host 0.0.0.0` für Vite; Port 5173 ist nur lokal gebunden. Nach Änderungen am Worker-Code `./vendor/bin/sail artisan queue:restart` ausführen.

Installierte Paketversionen stehen in `composer.lock` und `package-lock.json`. Der aktuelle Stand verwendet PHP 8.5, Laravel 13.44.1, Filament 5.12.0, Livewire 4.4.10, PHPUnit 13.4.8, Shield 4.3.1, ActivityLog 4.1.1, Filament Socialite 3.3.0 und den Microsoft-Provider 4.10.0; in den Containern MySQL 9.7, Redis 8.12 und Node 26.
