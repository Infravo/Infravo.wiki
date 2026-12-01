# Funktionsumfang

[English](Features) · **Deutsch**

| Bereich | Inhalt |
| --- | --- |
| Inventar | Geräte mit Gerätetypen (u. a. IoT), Zuständigen, Anhängen, Zusatzfeldern, Importen (CSV/XLSX) und CSV-Export; Übergabeprotokolle als druckfertiges PDF mit Upload des unterschriebenen Scans; Abgleich mit Microsoft Intune inklusive Compliance-Auswertung und PowerShell-Remediation; Software direkt im Reiter „Software“ eines Geräts hinzufügen |
| Software und Lizenzen | Software aus Intune (mit Filter für Patches, Treiber und Sprachpakete) oder manuell; Lizenzen mit Anzahl, Packungsgröße, Stückpreis, Laufzeit und verschlüsseltem Schlüssel; benötigte Plätze je Software; Abgleich mit den installierten Geräten (Unter- und Überlizenzierung); Verknüpfung mit externen Dienstleistern |
| Schwachstellen | BSI-Sicherheitsmeldungen (CERT-Bund WID) alle 15 Minuten und ein CVE-Katalog aus NVD und CIRCL (täglich) mit Ausnutzungsdaten (CISA KEV, FIRST EPSS), abgeglichen mit der installierten Software; dringende Treffer erzeugen eine Aufgabe mit Frist und eine E-Mail an die IT-Rolle. Details: [Schwachstellen](Schwachstellen-de) |
| Kalender | Alle offenen Fristen aus Aufgaben, Verträgen, Geräten, Lizenzen, Dokumenten, Beschaffung, Ausgaben, KEV und AD-Konten sowie eigene Termine in Monats- und Listenansicht; persönliches Abo für Outlook (ICS). Details: [Kalender](Kalender-de) |
| Verträge und Finanzen | Verträge (auch Hardwarelizenzen) mit Zahlungsplänen, Kosten und Abrechnungsintervall sowie Kündigungsfristen; Jahresbudgets, Budgetpositionen, Ist- und erwartete Ausgaben, Lieferanten |
| Beschaffung | Anträge mit Leitungsfreigabe, SAP-Anbindung, automatische Geräteanlage |
| Rechnungseingang | Postfach (Microsoft 365) und Upload, lokale Texterkennung (OCR), optional lokales Sprachmodell, Prüfung, Zuordnungsregeln und Dokumentenfreigaben |
| Support | Mitarbeiter-Portal (`/support`) mit Tickets, Anhängen, betroffener Software, Hardware-Genehmigung und Artikelvorschlägen aus Outline (Wissensdatenbank); Ticketbearbeitung für die IT |
| Aufgaben | Kanban-Board mit Checklisten, Verknüpfungen und Wiederholung (täglich bis jährlich); Ein- und Austritte aus anpassbaren Vorlagen (beim Austritt mit Geräten und lizenzierter Software der Person) |
| Netzwerk | Subnetze mit VLAN, Port, Interface und IP-Adresszuweisung; IP-Adressen mit Vergabebereichen, mit einem Gerät verknüpft oder mit eigenem Hostname und eigener Funktion; Import von Subnetz- und IP-Listen (XLSX/CSV) mit Spaltenzuordnung |
| Verzeichnis | Mitarbeiter-Abgleich mit dem Active Directory, automatische Ein- und Austrittsaufgaben: [Active Directory](Active-Directory-de) |
| Automatisierung | Workflow-Baukasten (Packstub Flow) mit Triggern für Datum, Zeitplan und Webhook, Workflow-Läufen und Geheimnissen; PowerShell-Skripte über Intune |
| Verwaltung | Benutzer, Rollen und Rechte (Shield), Abteilungen, Jobtitel, externe Dienstleister, Zusatzfelder, Betriebsdateien, Änderungsprotokoll, Einstellungen im Panel |
| Anmeldung und Sicherheit | Lokale Konten mit Passwörtern ab 12 Zeichen und optionaler Authenticator-App (mit Wiederherstellungscodes), Entra-SSO, Sicherheits-Header, revisionssicheres Audit-Log mit SIEM-Weiterleitung: [Anmeldung und Sicherheit](Anmeldung-und-Sicherheit-de), [Audit-Log und SIEM](Audit-Log-und-SIEM-de) |
| API und MCP | REST-API (`/api/v1`, OpenAPI) und MCP-Server (`/mcp`) mit persönlichen Tokens: [API und MCP-Server](API-und-MCP-Server-de) |
| E-Mail | Alle Benachrichtigungen im Branding (Logo, Akzentfarbe), Outlook-tauglich (Tabellenlayout, VML-Schaltflächen, eingebettetes Logo); Texte, Signatur (HTML) und Fußzeile unter Einstellungen → E-Mail und E-Mail-Vorlagen mit Vorschau und Test-E-Mail |
| Sprachen | Englisch (Standard) und Deutsch; Standardsprache unter Einstellungen, eigene Sprache im Profil, E-Mails in der Sprache des Empfängers: [Sprachen](Sprachen-de) |
| Betrieb | Installation, Sicherung, Updates aus CLI und Oberfläche, Update-Kanäle, Offline-Bundles und ein Demo-Modus für Testsysteme |

Zeiten werden in UTC gespeichert und in der Oberfläche in Ortszeit (Europe/Berlin) angezeigt; „heute“ richtet sich nach dem Ortskalender.

## Rollen

`super_admin` und `panel_user` sind die Basisrollen. Die Rolle `it` (angelegt mit `php artisan db:seed --class=SoftwarePermissionsSeeder`, abgeglichen mit `infravo:sync-it-role`) darf Software verwalten sowie Geräte und Verträge lesen und erhält die Benachrichtigungen zu Schwachstellen und Fristen. Weitere Rollen gibt es für Support, Beschaffung und Dokumentenfreigaben. Rechte auf eigene Kalendertermine erhalten automatisch alle Rollen, die die entsprechenden Rechte auf Aufgaben haben.

## Geplante Aufgaben

| Befehl | Zeitpunkt | Zweck |
| --- | --- | --- |
| `advisories:sync` | alle 15 Minuten | BSI-Meldungen laden und mit der Software abgleichen |
| `vulnerabilities:sync` | täglich 6:15 Uhr | CVEs aus NVD und CIRCL laden, KEV und EPSS ergänzen, mit der Software abgleichen |
| `SyncIntuneDevices` / `SyncIntuneSoftware` | je nach Intervall / alle 5 Minuten | Geräte und installierte Software aus Intune |
| `SyncDirectory` | je nach Intervall (Prüfung alle 5 Minuten) | Mitarbeiter aus dem Active Directory |
| `SyncProcurementFromSap` | werktags 6–20 Uhr, alle 30 Minuten | Beschaffungsstatus aus SAP |
| `deadlines:remind` | werktags 7:30 Uhr | Garantie-, Support- und Kündigungsfristen an die IT-Rolle melden |
| `documents:remind` | stündlich 8–18 Uhr | Erinnerungen an offene Dokumentenfreigaben |
| `procurement:remind` | werktags 8:15 Uhr | Erinnerungen an offene Beschaffungsfreigaben |
| `contracts:sync-charges` | stündlich | Zahlungspläne und erwartete Ausgaben |
| `invoices:sync-mailbox` | alle 5 Minuten | Rechnungspostfach abrufen |
| `entra:sync-photos` | täglich 2:45 Uhr | Profilbilder aus Entra ID (wenn aktiviert) |
| `audit:forward` | jede Minute | Audit-Log an das SIEM senden (wenn aktiviert) |
| `audit:verify` | täglich 3:30 Uhr | Hash-Kette des Audit-Logs prüfen |
| `queue:prune-failed` | täglich | Fehlgeschlagene Jobs älter als 30 Tage entfernen |

Die Einstellungen für Intune, Software-Sync, Schwachstellenprüfung, CVE-Import, Fristen-Erinnerungen und Kalender-Abo liegen unter **Einstellungen** im Panel.
