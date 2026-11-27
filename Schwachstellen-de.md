# Schwachstellen

[English](Vulnerabilities) · **Deutsch**

Infravo gleicht zwei Quellen mit der installierten Software ab und zeigt die Treffer gemeinsam unter **Software → Schwachstellen** und im Dashboard-Widget.

## BSI-Sicherheitsmeldungen

- `advisories:sync` lädt alle 15 Minuten die Meldungen des CERT-Bund (WID) und verknüpft sie per Fuzzy-Abgleich der Produktnamen mit der Software.
- Die Meldungen werden um Ausnutzungsdaten ergänzt: aktiv ausgenutzt laut CISA KEV und Ausnutzungswahrscheinlichkeit nach FIRST EPSS.
- **Dringend** ist ein Treffer mit Einstufung „hoch“ oder „kritisch“, mit KEV-Eintrag oder mit EPSS ab 0,5.

## CVE-Katalog

Unter **Software → CVE-Katalog** stehen die CVEs mit CVSS-Wert, KEV- und Ransomware-Kennzeichen und EPSS. Reiter: Alle, Aktiv ausgenutzt, Betrifft uns, Kritisch. Die Detailseite zeigt die KEV-Maßnahme und -Frist, die betroffenen Versionen und die Treffer. Der Katalog ist nur lesbar, auch über API und MCP.

- **Import:** `vulnerabilities:sync` läuft täglich um 6:15 Uhr. Der erste Lauf lädt die letzten 120 Tage und alle CVEs aus dem KEV-Katalog, spätere Läufe nur Änderungen seit dem letzten Stand. CIRCL ergänzt Hersteller und Produkt, wenn die NVD eine CVE noch nicht ausgewertet hat; EPSS ergänzt die Ausnutzungswahrscheinlichkeit.
- **Aufbewahrung:** CVEs älter als ein Jahr werden entfernt, außer sie sind ausgenutzt oder haben Treffer.
- **Abgleich:** über Hersteller und Produkt (strenger als bei den BSI-Namen) und, wo die Versionsangaben es erlauben, gegen die installierten Versionen. Treffer, die schon eine BSI-Meldung abdeckt, werden übersprungen.
- **Unklare Version:** Lässt sich nicht feststellen, ob die installierte Version betroffen ist, entsteht ein Treffer nur bei dringenden CVEs (KEV, CVSS ab 9,0 oder EPSS ab 0,5). Offene Treffer mit unklarer Version ohne Aufgabe verschwinden wieder, sobald die CVE nicht mehr dringend ist.
- **Einstellungen:** **Einstellungen → Software** mit „CVEs aus NVD und CIRCL laden“ und einem optionalen NVD-API-Key (kostenlos über nvd.nist.gov; ohne Key ist der Abruf langsamer). Der Key wird verschlüsselt gespeichert.

## Aufgaben und Benachrichtigungen

Dringende Treffer aus beiden Quellen erzeugen eine Aufgabe „Schwachstelle prüfen“ mit den betroffenen Geräten und eine E-Mail an die IT-Rolle. Aktiv ausgenutzte oder kritische Treffer bekommen Priorität „dringend“ und drei Tage Frist, die übrigen Priorität „hoch“ und 14 Tage. Das gilt auch für alte CVEs, die neu in den KEV-Katalog aufgenommen werden. Die automatischen Aufgaben lassen sich in den Einstellungen abschalten. KEV-Fristen erscheinen außerdem im [Kalender](Kalender-de).
