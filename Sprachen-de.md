# Sprachen

[English](Languages) · **Deutsch**

Die Oberfläche gibt es auf **Englisch** (Standard) und **Deutsch**.

- **Standardsprache:** legen Administratoren unter **Einstellungen → Allgemein → Sprache** fest. Sie gilt für alle, die keine eigene Sprache gewählt haben, für E-Mails an Empfänger ohne Auswahl und für Hintergrundjobs. Bei einer neuen Installation bestimmt `APP_LOCALE` in der `.env` den Startwert (`en`).
- **Eigene Sprache:** Jeder Benutzer wählt seine Sprache im Profil (Benutzermenü → **Profil → Sprache**), in beiden Panels. „Standard“ folgt der Einstellung oben.
- **E-Mails** gehen in der Sprache des Empfängers hinaus. Die Texte der E-Mail-Vorlagen lassen sich unter **Einstellungen → E-Mail-Vorlagen** je Sprache anpassen.
- **Datum und Beträge** folgen der Sprache: Englisch `27 Nov 2026` und `€1,234.56`, Deutsch `27.11.2026` und `1.234,56 €`.
- **API und MCP:** Validierungsmeldungen folgen der Sprache des Token-Inhabers. Feldnamen, OpenAPI- und Tool-Beschreibungen sind englisch.
- **Nur Englisch:** das Server-CLI (`infravo`), der Installer, Protokollmeldungen und die Einträge im [Audit-Log](Audit-Log-und-SIEM-de). Audit-Einträge sind Teil einer Hash-Kette und werden immer englisch geschrieben; ältere deutsche Einträge bleiben unverändert.

## Übersetzen

Oberflächentexte stehen im Code auf Englisch in `__()`. Die deutschen Übersetzungen liegen in `lang/de.json`:

```json
{
    "Devices": "Geräte",
    "Cancel by :date": "Kündigen bis :date"
}
```

Platzhalter wie `:date` müssen in beiden Texten vorkommen. Der Test `TranslationsTest` schlägt fehl, wenn ein Text in `app/` oder `resources/views` keine deutsche Übersetzung hat oder `lang/de.json` unbenutzte Einträge enthält. Filament, die Laravel-Validierung und die Plugins bringen eigene Übersetzungen mit.
