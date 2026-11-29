# Infravo

**English** · [Deutsch](Home-de)

![Infravo dashboard](https://raw.githubusercontent.com/Infravo/Infravo/main/.github/screenshot.png)

IT operations application for the IT department, built with Laravel 13 and Filament 5. There are two panels: `/infravo` for IT and `/support` as a portal for employees. The interface is available in English (default) and German: [Languages](Languages).

Install on a Linux server with Docker:

```sh
curl -fsSL https://get.infravo.de | sudo sh
```

## Contents

**Getting started**
- [Features](Features): areas, roles and scheduled tasks
- [Installation](Installation): installer, proxy, certificates and demo mode
- [Languages](Languages): default language, personal language and translations

**Features**
- [Calendar](Calendar): deadlines, own events and a subscription for Outlook
- [Vulnerabilities](Vulnerabilities): BSI advisories and CVE catalog
- [API and MCP server](API-and-MCP-Server): REST API, OpenAPI and AI clients

**Operations**
- [Operating with the CLI](Operating-with-the-CLI)
- [Backup and restore](Backup-and-Restore)
- [Updates](Updates)
- [System updates in the interface](System-Updates-in-the-Interface)
- [Update channels and offline operation](Update-Channels-and-Offline-Operation)

**Integrations and security**
- [Sign-in and security](Sign-in-and-Security): passwords, authenticator app, headers
- [Microsoft Entra ID](Microsoft-Entra-ID)
- [Active Directory](Active-Directory)
- [Audit log and SIEM](Audit-Log-and-SIEM)

**Development**
- [Local development](Local-Development)
- [Release process](Release-Process)
