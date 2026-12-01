# Mitarbeiter-Abgleich mit dem Active Directory

[English](Active-Directory) · **Deutsch**

Unter **Einstellungen → SSO → Active Directory** wird ein On-Premises-Active-Directory per LDAP/LDAPS angebunden (Host, Basis-DN, Dienstkonto mit Leserechten; das Verzeichnis wird nie verändert). Mit „Mitarbeiter abgleichen“ liest ein geplanter Job (Intervall einstellbar, Prüfung alle fünf Minuten) die Benutzerkonten seitenweise aus und legt sie als Liste **Verwaltung → Mitarbeiter (AD)** ab. Die Liste ist nur lesbar und braucht die Berechtigungen `ViewAny:DirectoryUser` / `View:DirectoryUser` (die IT-Rolle erhält sie über `infravo:sync-it-role`).

- Der erste Lauf erfasst nur die Ausgangslage und legt keine Aufgaben an.
- Danach erzeugt ein neues Konto (höchstens 14 Tage alt) eine Eintritts-Aufgabe, ein deaktiviertes Konto eine Austritts-Aufgabe mit den zugeordneten Geräten und einem Rückgabeprotokoll – jeweils aus der ersten Vorlage der Art „Eintritt“ bzw. „Austritt“. Die automatischen Aufgaben lassen sich abschalten; manuell startet man sie in der Liste.
- Geräte werden über das zugewiesene Benutzerkonto oder über „Zugewiesen an“ (Name, UPN, E-Mail) gefunden; das Benutzerkonto in Infravo wird über die E-Mail-Adresse verknüpft.
- Schutz: Liefert das Verzeichnis keine Konten oder fehlen mehr als die Hälfte der bekannten, bricht der Abgleich ab.

Manuell: `./vendor/bin/sail artisan directory:sync`. Der Abgleich ist gegen ein echtes Active Directory noch nicht geprüft; Parser und Ablauf werden mit einer Testquelle getestet.
