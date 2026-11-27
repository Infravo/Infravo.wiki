# Languages

**English** · [Deutsch](Sprachen-de)

The interface is available in **English** (default) and **German**.

- **Default language:** administrators set it under **Settings → General → Language**. It applies to everyone who has not chosen a language, to e-mails to recipients without a choice, and to background jobs. On a new installation, `APP_LOCALE` in `.env` sets the starting value (`en`).
- **Personal language:** every user picks their own language in the profile (user menu → **Profile → Language**), in both panels. "Default" follows the setting above.
- **E-mails** are sent in the recipient's language. The texts of the e-mail templates can be adjusted per language under **Settings → E-mail templates**.
- **Dates and amounts** follow the language: English `27 Nov 2026` and `€1,234.56`, German `27.11.2026` and `1.234,56 €`.
- **API and MCP:** validation messages follow the token owner's language. Field names, OpenAPI and tool descriptions are English.
- **English only:** the server CLI (`infravo`), the installer, log messages and the entries of the [audit log](Audit-Log-and-SIEM). Audit entries are part of a hash chain and are always written in English; older German entries stay as they are.

## Translating

Interface texts are written in English in the code and wrapped in `__()`. The German translations live in `lang/de.json`:

```json
{
    "Devices": "Geräte",
    "Cancel by :date": "Kündigen bis :date"
}
```

Placeholders like `:date` must appear in both texts. The test `TranslationsTest` fails if a text in `app/` or `resources/views` has no German translation or if `lang/de.json` contains unused entries. Filament, Laravel validation and the plugins bring their own translations.
