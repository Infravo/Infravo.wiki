# Local development

**English** · [Deutsch](Lokale-Entwicklung-de)

Requirements and workflows for development on your own machine. For running on a server, see [Installation](Installation).

## Local start

Requirements: Docker with Compose, and PHP 8.4 or newer plus Composer for the initial bootstrap. Node is included in the Sail container.

```sh
cd infravo
composer run setup
```

The command installs the locked package versions, creates a missing `.env`, generates missing local keys, starts the containers, migrates MySQL, initializes roles and permissions and builds the frontend assets. Existing keys and data are kept. No user is created.

The panel uses the path `/infravo`.

Start the environment afterwards with `composer run dev` or `docker compose up -d`. Sign in at [http://localhost:8000/infravo/login](http://localhost:8000/infravo/login).

| Service | Role |
| --- | --- |
| `laravel.test` | PHP 8.5 / Laravel, web access only via `127.0.0.1:8000` |
| `mysql` | MySQL 9.7, application database `infravo`, separate test database `testing` |
| `redis` | Redis 8.12 with authentication and a persistent volume; cache, sessions and queue |
| `queue` | Redis worker with three attempts and a 90-second timeout |
| `scheduler` | Laravel scheduler; removes failed jobs older than 30 days every day |

MySQL and Redis publish no host ports. Data lives in the Compose volumes. `composer run stop` stops the services and keeps the data. The Compose file is `compose.yaml`; Laravel Sail provides the PHP runtime and the CLI helpers.

## Migrations and first administrator

```sh
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail artisan infravo:create-admin
```

The admin command asks for a name, an e-mail address and a password of at least twelve characters. Password and confirmation are entered hidden. Passwords are hashed; an existing account is never turned into an administrator automatically. The seeder only creates the roles `super_admin` and `panel_user` and the panel permissions.

New users get no role automatically. Only explicitly assigned roles `super_admin` or `panel_user` grant access to the panel. `panel_user` can only use the dashboard at first; role management and change logs need further permissions, which the super admin manages in the Shield panel. Public registration is disabled.

Missing local MySQL/Redis keys can be generated with `php artisan infravo:configure-local`. Existing keys are kept; `.env` is not versioned and gets permissions `0600`.

## Translations

Interface texts are written in English in the code and wrapped in `__()`; the German translations live in `lang/de.json`. Details: [Languages](Languages#translating). Log messages, console output, API and MCP texts and audit log entries are English only.

## Integrated plugins

- [Filament Shield](https://filamentphp.com/plugins/bezhansalleh-shield): roles and permissions based on Spatie Permission, with registered policies and strict Filament authorization.
- [ActivityLog](https://filamentphp.com/plugins/rmsramos-activitylog): readable change logs. Changes to user profiles, roles, permission assignments and SSO links are logged. Passwords and tokens are excluded; restore actions are hidden.
- [Filament Socialite](https://filamentphp.com/plugins/dododedodonl-socialite): extensible OAuth sign-in, prepared for Microsoft Entra ID via [SocialiteProviders Microsoft](https://socialiteproviders.com/Microsoft/).

## Development and checks

```sh
composer test
composer run test:mysql
# Also checks Redis and the queue worker that is actually running:
docker compose exec -T -e INFRAVO_INFRASTRUCTURE_TESTS=1 laravel.test php artisan test --filter=InfrastructureTest
./vendor/bin/sail artisan schedule:list
docker compose ps
```

Standard tests use only in-memory SQLite; the required memory limit (2 GB) is set in `phpunit.xml`. The MySQL test run uses only the database `testing`. The infrastructure test creates a temporary cache entry and queue job and removes its cache entry again.

For frontend changes: `./vendor/bin/sail npm run build`. Optionally `./vendor/bin/sail npm run dev -- --host 0.0.0.0` for Vite; port 5173 is bound locally only. After changes to worker code, run `./vendor/bin/sail artisan queue:restart`.

Installed package versions are in `composer.lock` and `package-lock.json`. The current state uses PHP 8.5, Laravel 13.44.1, Filament 5.12.0, Livewire 4.4.10, PHPUnit 13.4.8, Shield 4.3.1, ActivityLog 4.1.1, Filament Socialite 3.3.0 and the Microsoft provider 4.10.0; in the containers MySQL 9.7, Redis 8.12 and Node 26.
