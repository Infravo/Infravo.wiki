# Infravo

IT-Operations-Anwendung für die IT-Abteilung mit Laravel 13, Filament 5 und deutscher Oberfläche. Es gibt zwei Panels: `/infravo` für die IT und `/support` als Portal für Mitarbeitende.

Installation auf einem Linux-Server mit Docker:

```sh
curl -fsSL https://get.infravo.de | sudo sh
```

## Inhalt

**Einstieg**
- [Funktionsumfang](Funktionsumfang): Bereiche, Rollen und geplante Aufgaben
- [Installation](Installation): Installer, Proxy, Zertifikate und Demo-Modus

**Funktionen**
- [Kalender](Kalender): Fristen, eigene Termine und Abo für Outlook
- [Schwachstellen](Schwachstellen): BSI-Meldungen und CVE-Katalog
- [API und MCP-Server](API-und-MCP-Server): REST-API, OpenAPI und KI-Clients

**Betrieb**
- [Betrieb mit dem CLI](Betrieb-mit-dem-CLI)
- [Sicherung und Wiederherstellung](Sicherung-und-Wiederherstellung)
- [Updates](Updates)
- [System-Updates in der Oberfläche](System-Updates-in-der-Oberflaeche)
- [Update-Kanäle und Offline-Betrieb](Update-Kanaele-und-Offline-Betrieb)

**Anbindungen und Sicherheit**
- [Anmeldung und Sicherheit](Anmeldung-und-Sicherheit): Passwörter, Authenticator-App, Header
- [Microsoft Entra ID](Microsoft-Entra-ID)
- [Active Directory](Active-Directory)
- [Audit-Log und SIEM](Audit-Log-und-SIEM)

**Entwicklung**
- [Lokale Entwicklung](Lokale-Entwicklung)
- [Release-Prozess](Release-Prozess)
