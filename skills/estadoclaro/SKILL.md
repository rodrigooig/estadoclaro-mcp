---
name: estadoclaro
description: Query public Chilean asset and interest declarations (Ley 20.880 / InfoProbidad), Mercado Público (ChileCompra) procurement cross-references, and Servel campaign filings via the public EstadoClaro MCP server or Markdown endpoints. Use when researching Chilean public officials, municipal reports (345 comunas), declared companies selling to the state, or weekly transparency updates.
---

# EstadoClaro — Chilean Public Transparency & Civic Data

Use this skill whenever the user asks about Chilean public officials' asset and interest declarations (**Ley 20.880**, InfoProbidad), net wealth in CLP/UF, declared companies with **Mercado Público (ChileCompra)** purchase orders, **Servel** electoral campaign records, or municipal transparency profiles across Chile's 345 comunas.

## Data Access

### 1. Preferred: Hosted MCP Server (OAuth 2.1 with free EstadoClaro account)
Endpoint (Streamable HTTP): `https://mcp.estadoclaro.cl/mcp` (standard MCP OAuth 2.1 with RFC 9728 discovery and Dynamic Client Registration via `https://estadoclaro.cl/oauth/consent`).

Available read-only tools:
- `buscar_autoridades(query, limit?)` — Search current officials, former officials, and other Ley 20.880 declarants by name, office, institution, or comuna. Returns canonical `slug` values.
- `ficha_autoridad(slug)` — Full civic dossier: net wealth (CLP & UF), historical evolution, declared real estate/vehicles/financial assets/liabilities, companies (direct and nested), Mercado Público purchase orders, Servel campaigns, and InfoProbidad links.
- `listar_autoridades(office?, include_former?, sort?, limit?, offset?)` — Curated directory across 8 offices: `ALCALDE`, `CONCEJAL`, `DIPUTADO`, `SENADOR`, `CONSEJERO REGIONAL`, `GOBERNADOR REGIONAL`, `MINISTRO`, `SUBSECRETARIO`. Sort by `wealth`, `name`, or `recent`.
- `informe_comunal(comuna_slug)` — Deterministic report for any of Chile's 345 comunas using ASCII slugs without accents (e.g. `nunoa`, `santiago`, `valdivia`, `punta-arenas`, `las-condes`).
- `novedades_semanales(view?, office?, week?)` — Weekly highlights, filings, wealth changes, and state purchase orders (`view`: `highlights`, `all`, `changes`, `assumption`, `cessation`, `requested`, `order`; `week`: `YYYY-MM-DD` from `2026-09-21`).
- `metodologia_y_fuentes()` — Current artifact cutoff date, versioned glossary, CC BY 4.0 license, and legal/methodological scope.

Available MCP resources:
- `estadoclaro://llms.txt` — Structured site index and coverage summary.
- `estadoclaro://comunas` — JSON catalog of all 345 comuna slugs.
- `estadoclaro://metodologia` — Official glossary definitions and caveats.

### 2. Fallback: Markdown Endpoints (if MCP is not connected)
Every public page on EstadoClaro also serves clean Markdown via `Accept: text/markdown` or `.md` suffix:
- Index: `https://estadoclaro.cl/llms.txt`
- Official dossier: `https://estadoclaro.cl/autoridades/<slug>.md`
- Municipal report: `https://estadoclaro.cl/informes/<comuna-slug>.md`
- Weekly feed: `https://estadoclaro.cl/novedades.md`
- Methodology: `https://estadoclaro.cl/metodologia.md`

## Standard Research Workflow

1. **Resolve identity first**: Call `buscar_autoridades` before `ficha_autoridad`; never guess a `slug`.
2. **Verify comuna slugs**: If a comuna name has spaces or accents (e.g. Ñuñoa → `nunoa`, Viña del Mar → `vina-del-mar`), confirm against `estadoclaro://comunas` if needed.
3. **Check cutoff & definitions**: Call `metodologia_y_fuentes` when quoting net wealth, UF deflation, or comparing periods so the exact artifact date and glossary version are cited.
4. **Respect rate limits**: The hosted endpoint allows 60 POST requests/minute per authenticated account and caches responses at the edge. Prefer targeted lookups over broad loops.

## Mandatory Reporting Guardrails

When presenting any data from EstadoClaro:
1. **Cite sources**: Include both the canonical `https://estadoclaro.cl/...` link and the primary source link (InfoProbidad, Mercado Público, or Servel) returned by the tool.
2. **State self-declaration caveat**: Always note that asset and interest data are declared by the filer under Ley 20.880 and are **not audited** by EstadoClaro. Real estate amounts reflect fiscal valuation (*avalúo fiscal*), typically below market value.
3. **Facts only, never verdicts**: A match between a declared company and a Mercado Público purchase order or a Servel campaign filing documents a public-registry fact. Never state or imply illegality, corruption, or a legal conflict of interest.
4. **Descriptive phrasing**: Say «dejó de declarar» rather than «vendió», and «variación declarada» rather than assuming undeclared transactions.
5. **License attribution**: Underlying InfoProbidad data are licensed under CC BY 4.0 — Consejo para la Transparencia y Contraloría General de la República.
