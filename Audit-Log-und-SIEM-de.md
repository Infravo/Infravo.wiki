# Audit-Log (ISO 27001 / NIS2)

[English](Audit-Log-and-SIEM) · **Deutsch**

Unter **Einstellungen → Protokolle → Audit-Log** (Berechtigungen `ViewAny`, `View`, `Export`, `Verify` auf `AuditLog`; standardmäßig nur Super-Admins) liegt ein revisionssicheres Protokoll, getrennt vom veränderlichen „Änderungsprotokoll“. Es erfasst Anmeldungen, Fehlversuche und Sperren, Rollen- und Rechteänderungen, jede Datenänderung (aus dem Änderungsprotokoll übernommen, Zugangsdaten werden unkenntlich gemacht), Änderungen an den Einstellungen (nur Feldnamen), CSV-Exporte, Verzeichnis-Abgleiche sowie das Ansehen, Exportieren und Prüfen des Audit-Logs selbst. Audit-Einträge werden unabhängig von der Oberflächensprache immer englisch geschrieben.

Schutz in vier Schichten:

1. **Eigenes Schema und Benutzer.** Produktiv schreibt die Anwendung über die Verbindung `mysql_audit` in das Schema `infravo_audit` mit einem Benutzer, der nur `INSERT` und `SELECT` besitzt. Der normale Datenbankbenutzer der Anwendung hat dort keinen Zugriff. Ohne `AUDIT_DB_CONNECTION` (Tests, einfache Installationen) liegt die Tabelle in der Hauptdatenbank und nur Schicht 2 bis 4 schützen sie.
2. **Trigger** `BEFORE UPDATE` und `BEFORE DELETE` lehnen jede Änderung ab.
3. **Hash-Kette.** Jeder Eintrag trägt eine fortlaufende Nummer und einen HMAC-SHA256 über seinen Inhalt und den Hash des Vorgängers. Der Schlüssel `AUDIT_HMAC_KEY` steht in `.env`, nicht in der Datenbank. `audit:verify` (täglich 03:30 und in der Oberfläche unter „Integrität prüfen“) findet geänderte, fehlende und umgestellte Einträge.
4. **SIEM-Kopie** (siehe unten) als unabhängiger Beleg.

Einrichtung der Datenbank (einmalig, nach `migrate`; `infravo:configure-local` erzeugt das Passwort und den Schlüssel):

```sh
docker compose exec -T laravel.test php artisan audit:provision | docker compose exec -T mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD"'
```

Grenzen: Wer das MySQL-Root-Konto besitzt, kann Trigger und Rechte ändern. Die Hash-Kette macht das nachweisbar, verhindert es aber nicht; das Löschen der jüngsten Einträge erkennt nur der Vergleich mit der SIEM-Kopie. Für Produktion deshalb Root-Zugriff getrennt verwalten und das SIEM aktivieren. Einträge werden nie gelöscht; die Aufbewahrungsdauer (üblich 1 bis 3 Jahre, nach Vorgabe der ISMS-Richtlinie) legt fest, wann ältere Zeiträume archiviert werden.

## Weiterleitung an Wazuh

**Einstellungen → Anbindungen → SIEM (Wazuh)**: Server, Port, Protokoll (UDP, TCP oder TLS) und Format. Jeder Eintrag wird als Syslog-Zeile mit JSON übertragen (Anwendung `infravo`, Facility `local0`). Der Fortschritt wird erst nach erfolgreichem Senden gespeichert; bei einem Ausfall wird ab dem letzten bestätigten Eintrag nachgesendet (mindestens einmal, Duplikate erkennt man an `seq` und `hash`). Der Scheduler prüft jede Minute; manuell: `php artisan audit:forward`.

Beim Wazuh-Manager in `ossec.conf` den Syslog-Empfang freigeben (nur UDP oder TCP; für TLS einen rsyslog davorschalten):

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>tcp</protocol>
  <allowed-ips>IP-DES-INFRAVO-SERVERS</allowed-ips>
</remote>
```

Beispielregeln für `/var/ossec/etc/rules/infravo_rules.xml` (die Felder `event`, `severity`, `actor.email` und `srcip` liefert der JSON-Decoder):

```xml
<group name="infravo,">
  <rule id="100100" level="3">
    <decoded_as>json</decoded_as>
    <field name="app">infravo</field>
    <description>Infravo Audit: $(description)</description>
  </rule>
  <rule id="100101" level="8">
    <if_sid>100100</if_sid>
    <field name="severity">warning</field>
    <description>Infravo Audit Warnung: $(event)</description>
  </rule>
  <rule id="100102" level="12">
    <if_sid>100100</if_sid>
    <field name="event">audit.integrity_failed</field>
    <description>Infravo Audit-Log: Integritätsverletzung erkannt</description>
  </rule>
</group>
```

Die Regeln und die reale Übertragung an einen Wazuh-Manager sind ohne Zugriff auf Ihre Instanz noch nicht geprüft; Format, Zustellung und Wiederaufnahme nach einem Ausfall werden mit einem lokalen Testempfänger getestet.
