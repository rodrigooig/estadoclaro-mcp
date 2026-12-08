# EstadoClaro MCP Server & Agent Skill

[![EstadoClaro MCP connector on Glama](https://glama.ai/mcp/connectors/io.github.rodrigooig/estadoclaro-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.rodrigooig/estadoclaro-mcp)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.rodrigooig%2Festadoclaro--mcp-0757D2)](https://registry.modelcontextprotocol.io/v0/servers?search=estadoclaro)
[![skills.sh](https://img.shields.io/badge/skills.sh-estadoclaro-041F38)](https://www.skills.sh/rodrigooig/estadoclaro-mcp/estadoclaro)

Public, read-only **Model Context Protocol (MCP)** server and **Agent Skill** for **[EstadoClaro](https://estadoclaro.cl)** — Chile's independent public transparency platform.

Query structured, verifiable data from Chilean asset and interest declarations (**Ley 20.880 / InfoProbidad**), cross-referenced with **Mercado Público (ChileCompra)** purchase orders and **Servel** electoral campaign filings — directly from **Claude, ChatGPT, Gemini CLI, Cursor, VS Code, Codex**, or any MCP-compatible client.

- **Public MCP endpoint (Streamable HTTP):** `https://mcp.estadoclaro.cl/mcp`
- **Authentication:** OAuth 2.1 (PKCE + Dynamic Client Registration) with a free [EstadoClaro](https://estadoclaro.cl) account — 1-click sign-in on Claude, ChatGPT, Cursor, Claude Code, and Gemini CLI
- **Data coverage:** 18,900+ Ley 20.880 declarants, 8 curated public offices, 345 municipal reports (*Informes Comunales*), weekly transparency feed
- **Underlying data license:** CC BY 4.0 — Consejo para la Transparencia y Contraloría General de la República

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http estadoclaro https://mcp.estadoclaro.cl/mcp
```

### Claude.ai / Claude Desktop / ChatGPT
Add as a custom remote MCP connector with URL:
```text
https://mcp.estadoclaro.cl/mcp
```
Authentication: **OAuth 2.1** — your client automatically discovers `/.well-known/oauth-protected-resource`, registers dynamically, and opens `https://estadoclaro.cl/oauth/consent` to sign in with your free EstadoClaro account.

### Gemini CLI
Install as a Gemini CLI extension (bundles the remote MCP + context instructions):
```bash
gemini extensions install https://github.com/rodrigooig/estadoclaro-mcp
```
Or add the MCP server directly:
```bash
gemini mcp add --transport http estadoclaro https://mcp.estadoclaro.cl/mcp
```

### Cursor, VS Code, Windsurf, and MCP JSON clients
Add to your `mcp.json` / `.mcp.json`:
```json
{
  "mcpServers": {
    "estadoclaro": {
      "type": "http",
      "url": "https://mcp.estadoclaro.cl/mcp"
    }
  }
}
```

### Agent Skill (`skills.sh`)
Install the companion `SKILL.md` workflow and citation guardrails for Claude Code, Cursor, Codex, and compatible agents:
```bash
npx skills add rodrigooig/estadoclaro-mcp
```

---

## Available Tools (Read-Only)

All 6 tools carry `readOnlyHint: true`, `idempotentHint: true`, and `openWorldHint: false`.

| Tool | Description | Key Parameters |
|---|---|---|
| `buscar_autoridades` | Search current officials, former officials, and other Ley 20.880 declarants by name, office, institution, or comuna. Returns canonical slugs. | `query` (required), `limit` (1–20) |
| `ficha_autoridad` | Full civic dossier: declared net wealth (CLP & UF), historical evolution, real estate/vehicles/financial assets, direct & nested companies, Mercado Público orders, Servel campaigns, and InfoProbidad source links. | `slug` (required) |
| `listar_autoridades` | Browse the curated directory across 8 offices (`ALCALDE`, `CONCEJAL`, `DIPUTADO`, `SENADOR`, `CONSEJERO REGIONAL`, `GOBERNADOR REGIONAL`, `MINISTRO`, `SUBSECRETARIO`). | `office`, `include_former`, `sort` (`wealth` \| `name` \| `recent`), `limit` (1–50), `offset` |
| `informe_comunal` | Deterministic municipal report for any of Chile's 345 comunas (mayor, councilors, district/regional lawmakers, declared companies with state sales, municipal campaigns). | `comuna_slug` (required, ASCII e.g. `nunoa`, `valdivia`, `punta-arenas`) |
| `novedades_semanales` | Weekly transparency feed: significant wealth changes, new declarations (assumptions, cessations, updates), and Mercado Público purchase orders to declared companies. | `view` (`highlights` \| `all` \| `changes` \| `assumption` \| `cessation` \| `requested` \| `order`), `office`, `week` (`YYYY-MM-DD`, from `2026-09-21`) |
| `metodologia_y_fuentes` | Artifact cutoff date, versioned glossary definitions (net wealth, UF deflation, variation), CC BY 4.0 license, and legal caveats. | *(none)* |

### Available Resources

| Resource URI | Format | Description |
|---|---|---|
| `estadoclaro://llms.txt` | `text/markdown` | Structured project index, coverage, and canonical routes |
| `estadoclaro://comunas` | `application/json` | Catalog of all 345 Chilean comuna slugs |
| `estadoclaro://metodologia` | `application/json` | Versioned glossary definitions, cutoff date, and notices |

---

## Example Prompts

- *"Busca a las autoridades vigentes de Ñuñoa y muéstrame su informe comunal con enlace a InfoProbidad."*
- *"Lista los 10 diputados con mayor patrimonio neto declarado y explica cómo define patrimonio neto EstadoClaro."*
- *"¿Qué novedades semanales relevantes hubo esta semana en compras públicas a sociedades declaradas por alcaldes?"*

---

## Verification & Limits

Verify the live endpoint and OAuth 2.1 discovery metadata at any time:
```bash
curl -s https://mcp.estadoclaro.cl/health
curl -s https://mcp.estadoclaro.cl/.well-known/oauth-protected-resource
```

- **Authentication:** OAuth 2.1 (RFC 9728 + Dynamic Client Registration) via EstadoClaro's Supabase Auth OAuth Server; read-only MCP tokens cannot modify your EstadoClaro account or read web portal conversations.
- **Rate limit:** 60 POST requests/minute per authenticated account (`429` with `Retry-After: 60`).
- **Batch size:** Up to 10 JSON-RPC messages per request.
- **Transport:** Streamable HTTP (`POST /mcp` or `POST /`; `GET /mcp` returns `405` as no server-push SSE stream is opened).
- **Edge caching:** Deterministic read routes are cached at the Cloudflare edge (6 h on detail lookups, 1 h on search and weekly feed).

---

## Editorial Notice & Data Sources

All asset and interest figures are **self-declared by each public official under Ley 20.880** and are **not audited** by EstadoClaro. Real estate values reflect fiscal valuation (*avalúo fiscal*), not market price. Cross-references with Mercado Público (ChileCompra) or Servel document public-registry facts and **never constitute a legal verdict** of irregularity or conflict of interest.

- Website: https://estadoclaro.cl
- Methodology: https://estadoclaro.cl/metodologia
- Privacy Policy: https://estadoclaro.cl/privacidad
- Terms of Service: https://estadoclaro.cl/terminos
- Contact: hola@estadoclaro.cl

## License

Configuration files, documentation, and skill instructions in this repository are released under the [MIT License](LICENSE). Underlying public declaration datasets from InfoProbidad are licensed under **CC BY 4.0** (Consejo para la Transparencia y Contraloría General de la República).
