# Agora UK Home Cleaning — Gemini CLI Extension & Public MCP Hub (`v1.4.1`)

[![Agora Home Cleaning Marketplace MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace/badges/score.svg)](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace)

Official **Gemini CLI Extension**, **Claude Plugin**, and public **Model Context Protocol (MCP)** configuration for [**Agora**](https://agora.cleaning/), a UK residential cleaning marketplace operated by **Ethereal Technologies Ltd** (Company No. `11274880`).

## Live MCP Endpoints, Registries & Discovery Sources

| Resource | URL / Identifier |
| :--- | :--- |
| **Remote MCP Server (Streamable HTTP)** | `https://api.agora.cleaning/mcp` |
| **Official MCP Registry (`v1.4.1`)** | [`cleaning.agora/agora-marketplace`](https://registry.modelcontextprotocol.io/v0/servers?search=cleaning.agora%2Fagora-marketplace) |
| **Glama MCP Connector (Verified)** | [`glama.ai/mcp/connectors/cleaning.agora/agora-marketplace`](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace) |
| **MCP Discovery Manifest (`/.well-known/mcp.json`)** | https://api.agora.cleaning/.well-known/mcp.json |
| **OpenAPI 3.1 Tool Schema** | https://api.agora.cleaning/mcp/openapi.json |
| **Zero-Auth Public UK Cleaner Directory** | https://api.agora.cleaning/mcp/public/cleaners?city=London |
| **OAuth 2.1 Protected Resource Metadata** | https://api.agora.cleaning/.well-known/oauth-protected-resource |
| **OAuth 2.1 Authorization Server Metadata** | https://api.agora.cleaning/.well-known/oauth-authorization-server |
| **AI Search & Prompt Guide (`/ask-ai/`)** | https://agora.cleaning/ask-ai/ |
| **LLM Context Files (`llms.txt`)** | https://agora.cleaning/llms.txt · https://agora.cleaning/llms-full.txt |

---

## Quick Install Across AI Clients

### 1. Google Gemini CLI
```bash
gemini extensions install https://github.com/DaJaffaMan/agora-cleaning-mcp
```
Public cleaner search, `£` GBP quotes, and Stripe checkout links work immediately with **no login required**. Run `/mcp auth agora-cleaning` inside Gemini CLI when you want to manage bookings or cleaner schedules via OAuth 2.1 PKCE.

### 2. Claude (Web, Desktop & Claude Code)
- **Web / Desktop**: Open **Settings → Connectors → Add custom connector** and add `https://api.agora.cleaning/mcp` *(anonymous search works out of the box, or connect via OAuth 2.1)*.
- **Claude Code / CLI**:
  ```bash
  claude mcp add --transport http agora-cleaning https://api.agora.cleaning/mcp
  ```

### 3. Cursor, VS Code & Streamable HTTP Clients
Add Agora to your MCP config (`mcp.json`):
```json
{
  "mcpServers": {
    "agora-cleaning": {
      "type": "http",
      "url": "https://api.agora.cleaning/mcp"
    }
  }
}
```

### 4. Web Apps & ChatGPT / OpenAPI Actions
- **Marketplace Search & Booking**: https://search.agora.cleaning/
- **OpenAPI 3.1 Action Import**: `https://api.agora.cleaning/mcp/openapi.json`

---

## Example Prompts

- *"Find me cleaners in London"*
- *"Compare available cleaners in SW1A for next Monday morning"*
- *"Estimate a Deep Clean quote for a 2-bedroom, 1-bathroom flat in Bristol"*
- *"How much does an independent cleaner take home on Agora with EARN3MO?"*

## Marketplace Highlights

- **UK-Wide Location Resolution**: Accepts UK cities, towns, boroughs, or postcodes (`"London"`, `"Bristol"`, `"Clapham"`, `"SW1A"`, `"BS8 1QU"`).
- **£0 Customer Booking Fee**: Transparent `£` GBP pricing set directly by independent cleaners, with booking payments protected with Stripe and covered by the 48-hour domestic / 72-hour end-of-tenancy Spotless Guarantee (up to 100% of what the customer paid for the clean).
- **Optional Verification Badges**: Displays optional per-profile ID, public liability insurance, and DBS badges when held.

## Legal & Support

- **Website**: https://agora.cleaning/
- **Help Centre**: https://agora.cleaning/help/
- **Privacy Policy**: https://agora.cleaning/legal/privacy/
- **Terms of Service**: https://agora.cleaning/legal/terms/
- **Support**: support@agora.cleaning
