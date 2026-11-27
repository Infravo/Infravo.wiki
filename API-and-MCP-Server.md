# API and MCP server

**English** · [Deutsch](API-und-MCP-Server-de)

Scripts and AI clients (Claude Code, Cursor, …) access Infravo with the **permissions of the token owner**. The API is off by default.

1. An administrator enables it under **Settings → API & MCP**.
2. Every user with access to the Infravo panel creates a token in the user menu under **API tokens** (name, validity, abilities `Read`, `Create and update`, `Delete`). The token is shown only once; each user can have at most 10 tokens.
3. Requests send the header `Authorization: Bearer <token>`. The limit is 60 requests per minute per token.

```bash
curl -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" "https://infravo.example/api/v1/assets?filter[status]=in_use&sort=-updated_at"
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"name":"Example Ltd"}' https://infravo.example/api/v1/suppliers
```

- **Resources:** `GET /api/v1/resources` lists what your token may read and change, with fields and filters; the OpenAPI description is at `/api/v1/openapi.json`.
- **Lists:** `filter[field]=value`, `q=` (search), `sort=-field`, `per_page` (up to 100), `page`. Amounts come as `*_cents` and `*_eur`; write cents.
- **Writing:** devices, suppliers, contracts, software and licenses, subnets and IP addresses (with device), tickets and their messages, tasks, budgets and other master data can be created, changed and deleted. Validation and delete protection match the interface (errors as `422`). Approval and booking flows (procurement, document approvals, invoice inbox, handovers), the audit log and users are read-only.
- **Not included:** settings, secrets, roles, workflows, and Windows product and license keys.
- **Audit:** changes appear in the change log with the channel `api` or `mcp` and the token name; creating and revoking tokens is recorded in the audit log.
- **Language:** field names, OpenAPI and tool descriptions are English; validation messages follow the token owner's language ([Languages](Languages)).

**MCP server:** `list_resources`, `search_records`, `get_record`, `create_record`, `update_record`, `delete_record` plus `license_balance` (under/over-licensing) and `next_free_ip`. Writing tools only appear with a matching token.

```bash
# Remote (HTTP)
claude mcp add --transport http infravo https://infravo.example/mcp --header "Authorization: Bearer $TOKEN"
# Local (stdio), in the project folder or container
INFRAVO_API_TOKEN=... php artisan mcp:start infravo
```
