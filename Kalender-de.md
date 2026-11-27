# Kalender

[English](Calendar) · **Deutsch**

Der Menüpunkt **Kalender** (direkt unter dem Dashboard) zeigt alle offenen Fristen aus Infravo zusammen mit eigenen Terminen. Jeder sieht nur die Bereiche, die er auch sonst lesen darf; ohne Leserecht auf mindestens einen Bereich ist die Seite gesperrt.

## Ansichten

- **Monat:** Raster von Montag bis Sonntag über sechs Wochen. Pro Tag erscheinen höchstens drei Einträge, danach „+n weitere“; ein Klick darauf öffnet die Listenansicht für diesen Tag. Heute ist markiert, überfällige Fristen sind rot, mehrtägige Termine stehen an jedem ihrer Tage.
- **Liste:** sechs Wochen ab dem gewählten Tag, nach Tagen gruppiert, mit Art, Titel, Zusatz (z. B. Lieferant oder Gerät) und Uhrzeit.
- **Steuerung:** zurück, weiter, „Heute“, Umschalten zwischen Monat und Liste sowie ein Filter nach Bereichen mit Legende. Ansicht, Datum und Filter stehen in der Adresse, sodass sich ein Stand als Link weitergeben lässt.
- Ein Klick auf einen Eintrag öffnet den zugehörigen Datensatz.

## Was im Kalender steht

| Bereich | Einträge |
| --- | --- |
| Termine | Eigene Termine (siehe unten) |
| Aufgaben | Fälligkeit offener Aufgaben |
| Verträge | Kündigungsfrist (aktive Verträge) und Vertragsende (aktive und gekündigte) |
| Geräte | Ende von Garantie und Support (außer ausgemusterte Geräte) |
| Software | Ablauf von Lizenzen; KEV-Fristen (CISA) von CVEs mit offenen Treffern |
| Dokumente | Zahlungsziel und Skonto bei Rechnungen, Prüftermin, Gültigkeit von Angeboten (nur offene Freigaben) |
| Beschaffung | Benötigt-bis-Datum offener Anträge; Antragsteller sehen nur ihre eigenen |
| Ausgaben | Fälligkeit erwarteter, noch nicht bezahlter Ausgaben |
| Verzeichnis | Ablauf von AD-Konten (in Ortszeit umgerechnet) |

Erledigte, stornierte, beendete oder ausgemusterte Vorgänge erscheinen nicht.

## Eigene Termine

Termine haben Titel, Kategorie (Wartung, Audit, Schulung, Termin, Sonstiges), Beginn und optional Ende, optional Uhrzeiten (ohne Uhrzeit gilt der Termin als ganztägig), Ort, Beschreibung und optional ein Gerät.

- **Anlegen:** „Termin anlegen“ in der Kopfzeile oder ein Klick auf einen Tag im Monat (das Datum ist dann vorbelegt).
- **Bearbeiten:** Klick auf den Termin öffnet ein Fenster zum Bearbeiten; „Details“ führt zur Detailseite mit Änderungsverlauf.
- **Verwalten:** „Termine verwalten“ zeigt alle Termine als Tabelle.
- **Rechte:** `ViewAny`, `View`, `Create`, `Update`, `Delete` auf `CalendarEvent`. Beim Update bekommen alle Rollen, die das jeweilige Recht auf Aufgaben haben, das gleiche Recht auf Termine.

## Abo in Outlook (ICS)

Unter **Abonnieren → Abo-Link erzeugen** entsteht ein persönlicher Link, der nur einmal angezeigt wird. In Outlook fügen Sie ihn unter *Kalender hinzufügen → Aus dem Internet abonnieren* ein (andere Kalender-Apps, die ICS-Abos unterstützen, funktionieren genauso).

- Der Abo-Kalender enthält dieselben Einträge, die Sie im Kalender sehen, von 90 Tagen in der Vergangenheit bis 365 Tage in der Zukunft. Beschreibungen eigener Termine werden nicht übertragen.
- Der Link wirkt ohne Anmeldung. Behandeln Sie ihn wie ein Passwort. Ein neuer Link macht den alten ungültig, **Abo-Link widerrufen** schaltet ihn ab. Infravo speichert nur einen Hash des Links; das Erzeugen steht im Audit-Log.
- Der Link funktioniert nicht mehr, sobald das Abo abgeschaltet ist oder der Benutzer keinen Zugang zum Panel mehr hat.
- Administratoren schalten die Funktion unter **Einstellungen → Allgemein → Kalender-Abo für Outlook erlauben** ab und an (Standard: an).
- Outlook aktualisiert abonnierte Kalender in eigenen Abständen, meist alle paar Stunden.
