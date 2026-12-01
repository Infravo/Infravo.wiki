# Employee sync with Active Directory

**English** · [Deutsch](Active-Directory-de)

Under **Settings → SSO → Active Directory**, an on-premises Active Directory is connected via LDAP/LDAPS (host, base DN, service account with read access; the directory is never changed). With "Sync employees", a scheduled job (configurable interval, checked every five minutes) reads the user accounts page by page and stores them as the list **Management → Employees (AD)**. The list is read-only and needs the permissions `ViewAny:DirectoryUser` / `View:DirectoryUser` (the IT role gets them via `infravo:sync-it-role`).

- The first run only records the starting point and creates no tasks.
- After that, a new account (at most 14 days old) creates an onboarding task, and a disabled account an offboarding task with the assigned devices and a return protocol, each from the first template of the kind "Onboarding" or "Offboarding". The automatic tasks can be turned off; you can start them manually from the list.
- Devices are found via the assigned user account or via "Assigned to" (name, UPN, e-mail); the Infravo user account is linked via the e-mail address.
- Safeguard: if the directory returns no accounts or more than half of the known ones are missing, the sync aborts.

Manually: `./vendor/bin/sail artisan directory:sync`. The sync has not been tested against a real Active Directory yet; the parser and the flow are tested with a test source.
