# Funktionsumfang

| Bereich | Inhalt |
| --- | --- |
| Inventar | Geräte mit Gerätetypen, Zuständigen, Anhängen, Importen (CSV/XLSX) und CSV-Export; Übergabeprotokolle als druckfertiges PDF mit Upload des unterschriebenen Scans; Abgleich mit Microsoft Intune inklusive Compliance-Auswertung und PowerShell-Remediation |
| Software und Schwachstellen | Software aus Intune (mit Filter für Patches, Treiber und Sprachpakete) oder manuell; Lizenzen mit Plätzen, Laufzeit und verschlüsseltem Schlüssel werden mit den installierten Geräten abgeglichen (Unter- und Überlizenzierung); BSI-Sicherheitsmeldungen (CERT-Bund WID) werden alle 15 Minuten per Fuzzy-Abgleich mit der Software verknüpft und um Ausnutzungsdaten ergänzt (CISA KEV, FIRST EPSS); dringende Treffer erzeugen eine Aufgabe mit Frist und eine E-Mail an die IT-Rolle |
| Verträge und Finanzen | Verträge mit Zahlungsplänen und Kündigungsfristen, Jahresbudgets, Budgetpositionen, Ist-Ausgaben, Lieferanten |
| Beschaffung | Anträge mit Leitungsfreigabe, SAP-Anbindung, automatische Geräteanlage |
| Rechnungseingang | Postfach (Microsoft 365) und Upload, lokale Texterkennung (OCR), Prüfung, Zuordnung und Dokumentenfreigaben |
| Support | Mitarbeiter-Portal mit Tickets, Anhängen, Hardware-Genehmigung und Artikelvorschlägen aus Outline (Wissensdatenbank); Ticketbearbeitung für die IT |
| Aufgaben | Kanban-Board mit Checklisten, Verknüpfungen und Wiederholung (täglich bis jährlich); Ein- und Austritte aus anpassbaren Vorlagen (beim Austritt mit Geräten und lizenzierter Software der Person) |
| Netzwerk | Subnetze und IP-Adressen mit Vergabebereichen |
| Automatisierung | Workflow-Baukasten (Packstub Flow) mit Triggern für Datum, Zeitplan und Webhook; PowerShell über Intune |
| Verwaltung | Rollen und Rechte (Shield), Änderungsprotokoll, Entra-SSO, Einstellungen im Panel |
| E-Mail | Alle Benachrichtigungen im Branding (Logo, Akzentfarbe), Outlook-tauglich (Tabellenlayout, VML-Schaltflächen, eingebettetes Logo); Texte, Signatur (HTML) und Fußzeile unter Einstellungen → E-Mail und E-Mail-Vorlagen mit Vorschau und Test-E-Mail |

## Rollen

`super_admin` und `panel_user` sind die Basisrollen. Die Rolle `it` (angelegt mit `php artisan db:seed --class=SoftwarePermissionsSeeder`) darf Software verwalten sowie Geräte und Verträge lesen und erhält die Benachrichtigungen zu Schwachstellen und Fristen. Weitere Rollen gibt es für Support, Beschaffung und Dokumentenfreigaben.

## Geplante Aufgaben

| Befehl | Zeitpunkt | Zweck |
| --- | --- | --- |
| `advisories:sync` | alle 15 Minuten | BSI-Meldungen laden und mit der Software abgleichen |
| `SyncIntuneDevices` / `SyncIntuneSoftware` | je nach Intervall / alle 5 Minuten | Geräte und installierte Software aus Intune |
| `deadlines:remind` | werktags 7:30 Uhr | Garantie-, Support- und Kündigungsfristen an die IT-Rolle melden |
| `documents:remind`, `procurement:remind` | werktags | Erinnerungen an offene Freigaben |
| `contracts:sync-charges` | stündlich | Zahlungspläne und erwartete Ausgaben |
| `invoices:sync-mailbox` | alle 5 Minuten | Rechnungspostfach abrufen |

Die Einstellungen für Intune, Software-Sync, Schwachstellenprüfung und Fristen-Erinnerungen liegen unter **Einstellungen** im Panel.
