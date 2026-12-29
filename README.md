# Blincs MCP server

Remote [MCP](https://modelcontextprotocol.io) server of [Blincs](https://blincs.it): company intelligence and prospecting for the Italian market. It lets Claude, ChatGPT, Cursor, VS Code and other MCP clients search about 3.5 million Italian companies by ATECO sector, location, size and revenue, read company profiles, work with ideal customer profiles (ICP) and prospect lists, and find the public funding calls (bandi) that fit a company's profile.

| | |
|---|---|
| **Endpoint** | `https://blincs.it/api/mcp` |
| **Transport** | Streamable HTTP (stateless, `POST` only) |
| **Authentication** | OAuth 2.1 with a Blincs account, or a personal MCP key |
| **Data language** | Italian |
| **Setup guide** | https://blincs.it/assistenti-ai |

This repository holds no server code: the server is hosted and operated by Blincs. It contains the listing metadata for MCP directories ([`server.json`](server.json) for the Official MCP Registry, [`lhm.plugin.json`](lhm.plugin.json) for LobeHub) and this guide.

## Features

- **Company search**: filter Italian companies by ATECO code, region, province, municipality, employees, revenue, activity status, VAT number or name; sort by revenue, profit or employees; page through results without repeating filters.
- **Company profiles**: business-register data and the latest financial figures, plus the premium data the user has already unlocked in Blincs.
- **Helpers for exact filters**: suggest ATECO codes from a description of an activity, and the exact name of a municipality or province.
- **Ideal customer profiles**: read the ICPs saved in Blincs.
- **Prospect lists and pipeline**: create lists, add companies one by one or a whole search, update pipeline stage, notes and next action, see the sales activities due today.
- **Funding calls (bandi)**: list the open calls that fit the user's company, already assessed against its profile; read a call's assessment, documents and the extracted text of each document; save calls and track applications.
- **Company profile for calls**: read and update the company data used to assess eligibility and fill in applications, see which data is missing, list the company documents (visura, DURC, financial statements...) and get short-lived download links.

## Authentication

You need a Blincs account with an active plan or the free 14-day trial, which starts when you sign up at https://blincs.it.

- **OAuth (recommended)**: add the endpoint to your client; it opens Blincs, you sign in and press *Allow*. The server advertises its OAuth metadata (RFC 9728) in the `WWW-Authenticate` header of the `401` response: authorization code with PKCE (S256), dynamic client registration, scope `mcp`.
- **MCP key**: create a key in Blincs under *Impostazioni › Server MCP* and send it as `Authorization: Bearer <key>`.

The tools run as the signed-in user, on that user's data. Requests are rate-limited to 100 per minute per user.

**Credits.** Blincs uses credits to unlock premium company data. Over MCP, no tool spends credits: `getCompanyProfile` returns the premium data already unlocked and says what a locked item costs, and unlocking happens only in the Blincs app. `saldoCrediti` shows the balance.

## Quick start

**Claude Code**

```bash
claude mcp add --transport http blincs https://blincs.it/api/mcp
```

Then run `/mcp` and sign in.

**Claude (claude.ai and desktop app)**: [add Blincs from the Claude directory](https://claude.ai/plugins/id/plugin_01QSiCvDaAK3LnvT1CugnqtW), or by hand: Settings › Connectors › Add custom connector, URL `https://blincs.it/api/mcp`.

**ChatGPT**: [add Blincs from the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b1fca61b2108191bc23dd5a806e2287), or by hand: Settings › Apps & Connectors › Advanced, turn on developer mode, then add a connector with URL `https://blincs.it/api/mcp`.

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "blincs": { "url": "https://blincs.it/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "blincs": { "type": "http", "url": "https://blincs.it/api/mcp" }
  }
}
```

## Example prompts

- "Find IT companies in Lombardy with more than 50 employees and add the top 20 by revenue to a new list called *Lombardy IT*."
- "Trova i ristoranti a Milano con fatturato sopra 1 milione e dimmi quali sono le prime 10 per utile."
- "Quali bandi aperti sono compatibili con la mia azienda e scadono entro 30 giorni?"
- "Which companies in my lists have a follow-up due today? Mark Rossi S.r.l. as *in trattativa* with a note."

## Tools

25 tools, as returned by `tools/list`. Tool descriptions and results are in Italian. "Write" tools change the user's data in Blincs and are marked `readOnlyHint: false` in their MCP annotations; those that overwrite an existing value are also marked `destructiveHint: true`. No tool deletes anything.

### Companies

| Tool | Type | What it does |
|---|---|---|
| `searchCompanies` | read | Search Italian companies by ATECO code, location (municipality, province, region), employees, revenue, status, VAT number or name. Returns a search ID to page or re-sort without repeating filters. |
| `getCompanyProfile` | read | Company profile by ID, VAT number or name: business-register data, latest financial figures and the premium data already unlocked. Spends no credits. |
| `suggerisciAteco` | read | Suggest ATECO codes for a sector or activity. |
| `suggerisciLuogo` | read | Find the exact municipality or province name for the location filters. |
| `profiliIcp` | read | List the ideal customer profiles saved by the user, with their main criteria. |
| `saldoCrediti` | read | Credit balance, plan allowance, renewal, this month's usage, recent unlocks and the cost of each premium data type. |

### Lists and pipeline

| Tool | Type | What it does |
|---|---|---|
| `getLists` | read | List the user's prospect lists. |
| `createList` | write | Create a new list. |
| `getListCompanies` | read | Companies in a list, with pipeline stage, note and next action. |
| `addCompaniesToList` | write | Add specific companies to a list. |
| `aggiungiRicercaALista` | write | Add the companies of a previous search, or its top N by a criterion, to a list. |
| `aggiornaAziendaInLista` | write, overwrites | Update a company's pipeline stage, note and/or next-action date. |
| `attivitaDaFare` | read | Sales activities due: companies whose next action is overdue or due today and still open. |

### Funding calls (bandi)

| Tool | Type | What it does |
|---|---|---|
| `cercaBandiCompatibili` | read | Public funding calls compatible with the user's company, already assessed on its profile: eligible first, then to be checked. Filters by status, deadline, level and theme. |
| `schedaBando` | read | A call's assessment on the company profile (requirements met, to check, exclusions), procedure, notices, dates, documents and links. |
| `documentiBando` | read | All documents of a call (notice, forms, annexes, FAQ, rankings) with public link, format and readable text length, plus the full description. |
| `testoDocumentoBando` | read | Extracted text of a call document, up to 20,000 characters per call, with an offset to continue. |
| `salvaBando` | write | Save a call to the company's applications. |
| `praticheInScadenza` | read | The company's applications, soonest deadlines first. |
| `aggiornaPratica` | write, overwrites | Update an application's status and/or notes. |

### Company profile and documents for calls

| Tool | Type | What it does |
|---|---|---|
| `profiloAziendaBandi` | read | Company data used for calls and applications (legal name, VAT number, legal representative, PEC, legal form, address, ATECO, employees, revenue...). |
| `aggiornaProfiloAziendaBandi` | write, overwrites | Update that company data, only the fields passed. |
| `datiProfiloMancanti` | read | Profile data still missing that is needed to assess eligibility. |
| `documentiAzienda` | read | Company documents uploaded for calls (visura, DURC, financial statements, articles...): dates, expiry and missing standard types. Never returns files. |
| `linkDocumenti` | read | Signed download links for the company documents (up to 20), valid for 15 minutes, no login needed. |

## Links

- Blincs: https://blincs.it
- Setup guide: https://blincs.it/assistenti-ai
- Babel Peak: https://babelpeak.com
- ChatGPT plugin: https://chatgpt.com/plugins/plugin_asdk_app_6b1fca61b2108191bc23dd5a806e2287
- Claude connector: https://claude.ai/plugins/id/plugin_01QSiCvDaAK3LnvT1CugnqtW
- Official MCP Registry: `it.blincs/blincs`

## Support

marketing@babelpeak.com

## License

This repository contains only documentation and directory metadata. The Blincs service and its data are proprietary and governed by the Blincs terms of service: https://blincs.it/termini-condizioni.
