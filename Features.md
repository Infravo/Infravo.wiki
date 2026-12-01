# Features

**English** · [Deutsch](Funktionsumfang-de)

| Area | Content |
| --- | --- |
| Inventory | Devices with device types (including IoT), owners, attachments, custom fields, imports (CSV/XLSX) and CSV export; handover protocols as print-ready PDFs with upload of the signed scan; sync with Microsoft Intune including compliance evaluation and PowerShell remediation; add software directly in a device's "Software" tab |
| Software and licenses | Software from Intune (with a filter for patches, drivers and language packs) or entered manually; licenses with quantity, pack size, unit price, term and encrypted key; required seats per software; comparison with the installed devices (under- and over-licensing); links to external service providers |
| Vulnerabilities | BSI security advisories (CERT-Bund WID) every 15 minutes and a CVE catalog from NVD and CIRCL (daily) with exploitation data (CISA KEV, FIRST EPSS), matched against the installed software; urgent matches create a task with a due date and an e-mail to the IT role. Details: [Vulnerabilities](Vulnerabilities) |
| Calendar | All open deadlines from tasks, contracts, devices, licenses, documents, procurement, expenses, KEV and AD accounts plus own events in month and list view; personal subscription for Outlook (ICS). Details: [Calendar](Calendar) |
| Contracts and finance | Contracts (including hardware licenses) with payment schedules, costs, billing interval and notice periods; annual budgets, budget lines, actual and expected expenses, suppliers |
| Procurement | Requests with manager approval, SAP integration, automatic device creation |
| Invoice inbox | Mailbox (Microsoft 365) and upload, local text recognition (OCR), optional local language model, review, routing rules and document approvals |
| Support | Employee portal (`/support`) with tickets, attachments, affected software, hardware approval and article suggestions from Outline (knowledge base); ticket handling for IT |
| Tasks | Kanban board with checklists, links and recurrence (daily to yearly); onboarding and offboarding from customizable templates (offboarding includes the person's devices and licensed software) |
| Network | Subnets with VLAN, port, interface and IP assignment; IP addresses with allocation ranges, linked to a device or with their own hostname and function; import of subnet and IP lists (XLSX/CSV) with column mapping |
| Directory | Employee sync with Active Directory, automatic onboarding and offboarding tasks: [Active Directory](Active-Directory) |
| Automation | Workflow builder (Packstub Flow) with date, schedule and webhook triggers, workflow runs and secrets; PowerShell scripts via Intune |
| Management | Users, roles and permissions (Shield), departments, job titles, external service providers, custom fields, operating files, change log, settings in the panel |
| Sign-in and security | Local accounts with passwords of at least 12 characters and an optional authenticator app (with recovery codes), Entra SSO, security headers, tamper-proof audit log with SIEM forwarding: [Sign-in and security](Sign-in-and-Security), [Audit log and SIEM](Audit-Log-and-SIEM) |
| API and MCP | REST API (`/api/v1`, OpenAPI) and MCP server (`/mcp`) with personal tokens: [API and MCP server](API-and-MCP-Server) |
| E-mail | All notifications use your branding (logo, accent color) and work in Outlook (table layout, VML buttons, embedded logo); texts, signature (HTML) and footer under Settings → E-mail and E-mail templates, with preview and test e-mail |
| Languages | English (default) and German; default language under Settings, personal language in the profile, e-mails in the recipient's language: [Languages](Languages) |
| Operations | Installation, backups, updates from the CLI and the interface, update channels, offline bundles and a demo mode for test systems |

Times are stored in UTC and shown in local time (Europe/Berlin) in the interface; "today" follows the local calendar.

## Roles

`super_admin` and `panel_user` are the base roles. The role `it` (created with `php artisan db:seed --class=SoftwarePermissionsSeeder`, kept in sync with `infravo:sync-it-role`) may manage software and read devices and contracts, and receives the notifications about vulnerabilities and deadlines. Further roles exist for support, procurement and document approvals. Every role with the matching permissions on tasks automatically gets the same permissions on own calendar events.

## Scheduled tasks

| Command | When | Purpose |
| --- | --- | --- |
| `advisories:sync` | every 15 minutes | Load BSI advisories and match them against the software |
| `vulnerabilities:sync` | daily at 06:15 | Load CVEs from NVD and CIRCL, add KEV and EPSS, match against the software |
| `SyncIntuneDevices` / `SyncIntuneSoftware` | per interval / every 5 minutes | Devices and installed software from Intune |
| `SyncDirectory` | per interval (checked every 5 minutes) | Employees from Active Directory |
| `SyncProcurementFromSap` | weekdays 06:00–20:00, every 30 minutes | Procurement status from SAP |
| `deadlines:remind` | weekdays at 07:30 | Report warranty, support and notice deadlines to the IT role |
| `documents:remind` | hourly 08:00–18:00 | Reminders about open document approvals |
| `procurement:remind` | weekdays at 08:15 | Reminders about open procurement approvals |
| `contracts:sync-charges` | hourly | Payment schedules and expected expenses |
| `invoices:sync-mailbox` | every 5 minutes | Fetch the invoice mailbox |
| `entra:sync-photos` | daily at 02:45 | Profile pictures from Entra ID (if enabled) |
| `audit:forward` | every minute | Send the audit log to the SIEM (if enabled) |
| `audit:verify` | daily at 03:30 | Check the audit log hash chain |
| `queue:prune-failed` | daily | Remove failed jobs older than 30 days |

The settings for Intune, software sync, vulnerability checks, CVE import, deadline reminders and calendar subscription are under **Settings** in the panel.
