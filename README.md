# Blincs MCP server

Remote [MCP](https://modelcontextprotocol.io) server of [Blincs](https://blincs.it), the sales assistant for selling to Italian companies. It lets Claude, ChatGPT, Cursor and other MCP clients search 3.5M+ Italian companies, read company profiles and financials, manage prospect lists and find open public funding calls (bandi).

- **Endpoint:** `https://blincs.it/api/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 (sign in to Blincs and allow access). Discovery: `https://blincs.it/.well-known/oauth-protected-resource`
- **Language of the data:** Italian
- **Setup guide:** https://blincs.it/assistenti-ai

This repository holds no server code: the server is hosted by Blincs. It contains the registry metadata ([`server.json`](server.json)) and this guide.

## Connect

**Claude Code**

```bash
claude mcp add --transport http blincs https://blincs.it/api/mcp
```

Then run `/mcp` and sign in.

**Claude (claude.ai or desktop app):** Settings › Connectors › Add custom connector, URL `https://blincs.it/api/mcp`.

**ChatGPT:** Settings › Apps & Connectors › Advanced, turn on developer mode, then add a connector with URL `https://blincs.it/api/mcp`.

**Cursor and other clients:**

```json
{
  "mcpServers": {
    "blincs": { "url": "https://blincs.it/api/mcp" }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `searchCompanies` | Search Italian companies by ATECO sector, location, revenue and employees |
| `getCompanyProfile` | Company profile: registry data and financials |
| `suggerisciAteco` | Suggest ATECO codes for a business description |
| `suggerisciLuogo` | Suggest a municipality or province |
| `getLists` / `createList` / `getListCompanies` | Read and create prospect lists |
| `addCompaniesToList` / `aggiungiRicercaALista` | Add companies, or a whole search, to a list |
| `aggiornaAziendaInLista` | Update a company's pipeline stage and notes |
| `attivitaDaFare` | Sales activities to do |
| `profiliIcp` | Ideal customer profiles |
| `saldoCrediti` | Credit balance |
| `cercaBandiCompatibili` | Open funding calls that fit a company |
| `schedaBando` / `documentiBando` / `testoDocumentoBando` | Details and documents of a funding call |
| `salvaBando` / `praticheInScadenza` / `aggiornaPratica` | Track funding call applications |
| `profiloAziendaBandi` / `aggiornaProfiloAziendaBandi` / `datiProfiloMancanti` | The company profile used for funding calls |
| `documentiAzienda` / `linkDocumenti` | Company documents and download links |

Tools that change data (lists, pipeline, applications, profile) are marked as write tools in their MCP annotations.

## Pricing

Blincs has a free trial that starts when you sign up. See https://blincs.it.
