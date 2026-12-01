# System-Updates in der Oberfläche

[English](System-Updates-in-the-Interface) · **Deutsch**

Unter **Einstellungen → System-Updates** sehen Berechtigte die installierte Version (mit PHP-Version), die neueste verfügbare Version samt Änderungsliste, die letzte Sicherung und den Fortschritt des laufenden Auftrags. Sie können dort auf Updates prüfen, eine Sicherung erstellen, aktualisieren und nach einem Update auf die Vorversion zurücksetzen. Die Seite lädt sich neu, sobald Infravo nach dem Neustart wieder erreichbar ist.

- **Berechtigungen:** `View:SystemUpdates` (Seite sehen) und `Update:SystemUpdates` (Aufträge erteilen); Super-Admins haben beides. Aktualisieren verlangt das eigene Passwort, Zurücksetzen zusätzlich die Eingabe des im Dialog angezeigten Bestätigungsworts. Benutzer, die sich nur per SSO anmelden, haben kein Passwort und bestätigen nur.
- **Updater-Container:** Die Anwendung selbst hat keinen Zugriff auf Docker. Aufträge legt sie als kleine Dateien in einem gemeinsamen Ordner ab (`run/requests`), und der Container `updater` führt sie mit demselben CLI aus (`prüfen`, `aktualisieren` [optional mit Version], `sichern`, `zurücksetzen`). Er validiert jeden Auftrag streng (feste Aktionsliste, Versionsformat, nicht älter als 15 Minuten), hat keinen Netzwerkport, läuft schreibgeschützt und prüft wie das CLI Prüfsummen, optional Signatur und Image-Digests. Die Anwendung sieht nur den Status-Ordner lesend.
- **Sicherheitsabwägung:** Der Updater bekommt den Docker-Socket, und der entspricht Root-Rechten auf dem Server. Wer das nicht möchte, installiert mit `--no-updater` oder entfernt ihn mit `infravo updater disable` und aktualisiert weiter mit `infravo update`. Eine kompromittierte Anwendung kann nur Aktionen aus der festen Liste auslösen, und nur auf Releases, die mit den Prüfsummen und Digests des Release-Manifests übereinstimmen.
- **Einrichtung nachträglich:** `infravo updater enable` | `status` | `disable`.
- **Prüfhäufigkeit:** Der Updater prüft alle sechs Stunden auf neue Versionen. Auf Servern ohne Internetzugang mit `INFRAVO_UPDATE_CHECK=0` in der `.env` abschalten.
- **Verschlüsselte Sicherungen:** Liegt die Passphrase-Datei (`backup schedule --passphrase-file`) außerhalb von `/opt/infravo`, kann der Updater sie nicht lesen; legen Sie sie unterhalb des Installationsordners ab.
- **Neueres CLI nötig:** Verlangt ein Release ein neueres CLI als der laufende Updater, startet der Updater für dieses Update kurzzeitig einen Container mit dem Updater-Image der Zielversion (Digest geprüft) und führt es darin aus.
