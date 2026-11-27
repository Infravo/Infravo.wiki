# API und MCP-Server

[English](API-and-MCP-Server) · **Deutsch**

Skripte und KI-Clients (Claude Code, Cursor …) greifen mit den **Rechten des Token-Inhabers** auf Infravo zu. Die API ist standardmäßig aus.

1. Ein Administrator aktiviert sie unter **Einstellungen → API & MCP**.
2. Jeder Benutzer mit Zugang zum Infravo-Panel legt im Benutzermenü unter **API-Tokens** ein Token an (Name, Gültigkeit, Berechtigungen `Lesen`, `Anlegen und ändern`, `Löschen`). Das Token wird nur einmal angezeigt; es sind höchstens 10 Tokens pro Benutzer möglich.
3. Anfragen senden den Header `Authorization: Bearer <Token>`. Es gilt ein Limit von 60 Anfragen pro Minute und Token.

```bash
curl -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" "https://infravo.example/api/v1/assets?filter[status]=in_use&sort=-updated_at"
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"name":"Beispiel GmbH"}' https://infravo.example/api/v1/suppliers
```

- **Ressourcen:** `GET /api/v1/resources` listet, was Ihr Token lesen und ändern darf, samt Feldern und Filtern; die OpenAPI-Beschreibung steht unter `/api/v1/openapi.json`.
- **Liste:** `filter[feld]=wert`, `q=` (Suche), `sort=-feld`, `per_page` (bis 100), `page`. Beträge kommen als `*_cents` und `*_eur`; geschrieben werden Cent.
- **Schreiben:** Geräte, Lieferanten, Verträge, Software und Lizenzen, Subnetze und IP-Adressen (mit Gerät), Tickets samt Nachrichten, Aufgaben, Budgets und weitere Stammdaten lassen sich anlegen, ändern und löschen. Validierung und Löschschutz entsprechen der Oberfläche (Fehler als `422`). Freigabe- und Buchungsabläufe (Beschaffung, Dokumentenfreigaben, Rechnungseingang, Übergaben), Audit-Log und Benutzer sind nur lesbar.
- **Nicht enthalten:** Einstellungen, Geheimnisse, Rollen, Workflows sowie Windows-Produkt- und Lizenzschlüssel.
- **Audit:** Änderungen erscheinen im Änderungsprotokoll mit dem Kanal `api` bzw. `mcp` und dem Token-Namen; Erzeugen und Widerrufen von Tokens steht im Audit-Log.
- **Sprache:** Feldnamen, OpenAPI- und Tool-Beschreibungen sind englisch; Validierungsmeldungen folgen der Sprache des Token-Inhabers ([Sprachen](Sprachen-de)).

**MCP-Server:** `list_resources`, `search_records`, `get_record`, `create_record`, `update_record`, `delete_record` sowie `license_balance` (Unter-/Überlizenzierung) und `next_free_ip`. Schreibende Tools erscheinen nur mit entsprechendem Token.

```bash
# Remote (HTTP)
claude mcp add --transport http infravo https://infravo.example/mcp --header "Authorization: Bearer $TOKEN"
# Lokal (stdio), im Projektordner bzw. Container
INFRAVO_API_TOKEN=... php artisan mcp:start infravo
```

