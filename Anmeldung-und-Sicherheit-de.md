# Anmeldung und Sicherheit

[English](Sign-in-and-Security) · **Deutsch**

## Konten und Rollen

- Öffentliche Registrierung ist abgeschaltet. Konten legen Administratoren an (im Panel oder mit `infravo admin create`).
- Neue Benutzer erhalten keine Rolle automatisch; nur ausdrücklich vergebene Rollen `super_admin` oder `panel_user` erlauben den Zugang zum Panel `/infravo`.
- Ein bestehendes Konto wird nie automatisch zum Administrator.

## Passwörter

Überall gilt dieselbe Regel: mindestens 12 Zeichen, im Profil, in der Benutzerverwaltung und in den Konsolenbefehlen (`infravo:create-admin`, Passwort ändern). Passwörter werden gehasht gespeichert.

## Authenticator-App (Zwei-Faktor-Anmeldung)

- Jeder Benutzer mit lokalem Konto kann im Profil eine Authenticator-App (TOTP, z. B. Microsoft Authenticator) einrichten, in beiden Panels (`/infravo` und `/support`).
- Bei der Einrichtung entstehen Wiederherstellungscodes für den Fall, dass das Telefon verloren geht. Bewahren Sie sie getrennt auf.
- Administratoren können die App für ein anderes Konto auf dessen Bearbeitungsseite zurücksetzen; das wird im Audit-Log festgehalten.
- Bei Anmeldung über Entra ID gilt die Mehrfaktor-Richtlinie des Tenants.

## Single Sign-on

Anmeldung mit Microsoft Entra ID über OpenID Connect, ohne automatische Kontoanlage: [Microsoft Entra ID](Microsoft-Entra-ID-de).

## Weitere Schutzmaßnahmen

- **Sicherheits-Header:** Infravo verbietet das Einbetten in fremde Seiten (`X-Frame-Options: SAMEORIGIN`) und sendet bei HTTPS `Strict-Transport-Security` (ein Jahr).
- **Audit-Log:** Anmeldungen, Fehlversuche, Sperren, Rechteänderungen und jede Datenänderung landen manipulationssicher im Audit-Log, optional mit Kopie im SIEM: [Audit-Log und SIEM](Audit-Log-und-SIEM-de).
- **Geheimnisse:** Zugangsdaten in den Einstellungen (z. B. Intune, Postfach, NVD-API-Key) werden verschlüsselt gespeichert und nach dem Speichern nicht mehr angezeigt; Lizenzschlüssel liegen ebenfalls verschlüsselt in der Datenbank.
- **Tokens:** API-Tokens und Kalender-Abo-Links werden nur einmal angezeigt und nur als Hash gespeichert: [API und MCP-Server](API-und-MCP-Server-de), [Kalender](Kalender-de).
- **Container:** Die Anwendung läuft ohne Root-Rechte und ohne Zugriff auf Docker: [Betrieb mit dem CLI](Betrieb-mit-dem-CLI-de).
