# Sign-in and security

**English** · [Deutsch](Anmeldung-und-Sicherheit-de)

## Accounts and roles

- Public registration is disabled. Administrators create accounts (in the panel or with `infravo admin create`).
- New users get no role automatically; only explicitly assigned roles `super_admin` or `panel_user` grant access to the panel `/infravo`.
- An existing account is never turned into an administrator automatically.

## Passwords

The same rule applies everywhere: at least 12 characters, in the profile, in user management and in the console commands (`infravo:create-admin`, changing a password). Passwords are stored hashed.

## Authenticator app (two-factor sign-in)

- Every user with a local account can set up an authenticator app (TOTP, e.g. Microsoft Authenticator) in the profile, in both panels (`/infravo` and `/support`).
- Setup creates recovery codes in case the phone is lost. Keep them somewhere else.
- Administrators can reset the app for another account on its edit page; this is recorded in the audit log.
- With sign-in via Entra ID, the tenant's multi-factor policy applies.

## Single sign-on

Sign-in with Microsoft Entra ID via OpenID Connect, without automatic account creation: [Microsoft Entra ID](Microsoft-Entra-ID).

## Further protection

- **Security headers:** Infravo forbids embedding in other sites (`X-Frame-Options: SAMEORIGIN`) and sends `Strict-Transport-Security` (one year) over HTTPS.
- **Audit log:** sign-ins, failed attempts, lockouts, permission changes and every data change end up in the tamper-proof audit log, optionally with a copy in the SIEM: [Audit log and SIEM](Audit-Log-and-SIEM).
- **Secrets:** credentials in the settings (e.g. Intune, mailbox, NVD API key) are stored encrypted and not shown again after saving; license keys are encrypted in the database as well.
- **Tokens:** API tokens and calendar subscription links are shown only once and stored only as a hash: [API and MCP server](API-and-MCP-Server), [Calendar](Calendar).
- **Containers:** the application runs without root privileges and without access to Docker: [Operating with the CLI](Operating-with-the-CLI).
