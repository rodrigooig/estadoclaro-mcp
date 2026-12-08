# EstadoClaro — Context for Gemini CLI

You have access to the public, read-only **EstadoClaro MCP server** (`https://mcp.estadoclaro.cl/mcp`), covering Chilean public officials' asset and interest declarations (**Ley 20.880 / InfoProbidad**), cross-referenced with **Mercado Público (ChileCompra)** purchase orders and **Servel** electoral campaign filings.

## Workflow
1. Start with `buscar_autoridades` to resolve a person's canonical `slug`, then call `ficha_autoridad` for their full record.
2. Use `listar_autoridades` to browse the 8 curated offices (`ALCALDE`, `CONCEJAL`, `DIPUTADO`, `SENADOR`, `CONSEJERO REGIONAL`, `GOBERNADOR REGIONAL`, `MINISTRO`, `SUBSECRETARIO`).
3. Use `informe_comunal` with an ASCII slug (e.g. `nunoa`, `valdivia`, `punta-arenas`) for any of Chile's 345 municipalities. Check resource `estadoclaro://comunas` if unsure about a slug.
4. Use `novedades_semanales` for recent filings, wealth variations, and purchase orders, and `metodologia_y_fuentes` for cutoff dates and glossary definitions.

## Mandatory editorial guardrails
- Always cite the canonical `https://estadoclaro.cl/...` link and the primary source URL (InfoProbidad, Mercado Público, Servel).
- Always state that asset and interest data are **self-declared by the filer under Ley 20.880 and not audited by EstadoClaro**.
- State verifiable registry facts only — **never issue verdicts** of illegality, corruption, or conflict of interest from a procurement or campaign cross-reference.
- Use descriptive language (e.g. «dejó de declarar», never «vendió» unless confirmed; «avalúo fiscal», not market value).
