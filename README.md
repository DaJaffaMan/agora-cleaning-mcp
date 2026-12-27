# Agora UK Home Cleaning — Gemini CLI Extension & Public MCP Hub (`v2.10.0`)

[![Agora Home Cleaning Marketplace MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace/badges/score.svg)](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace)

Official **Gemini CLI Extension**, **Claude Plugin**, and public **Model Context Protocol (MCP)** configuration for [**Agora**](https://agora.cleaning/), a UK residential solo-cleaner marketplace operated by **Ethereal Technologies Ltd** (Company No. `11274880`).

Exposes **31 scoped MCP tools** (7 `PUBLIC`, 14 `CUSTOMER` including `get_my_profile`, 10 `CLEANER`), **4 `agora://` resources**, **5 guided prompts**, and **6 public `ui://` Aegean cards**.

## Live MCP Endpoints, Registries & Discovery Sources

| Resource | URL / Identifier |
| :--- | :--- |
| **Remote MCP Server (Streamable HTTP)** | `https://api.agora.cleaning/mcp` |
| **Official MCP Registry (`v2.10.0`)** | [`cleaning.agora/agora-marketplace`](https://registry.modelcontextprotocol.io/v0/servers?search=cleaning.agora%2Fagora-marketplace) |
| **Glama MCP Connector (Verified)** | [`glama.ai/mcp/connectors/cleaning.agora/agora-marketplace`](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace) |
| **MCP Discovery Manifest (`/.well-known/mcp.json`)** | https://api.agora.cleaning/.well-known/mcp.json |
| **A2A Agent Card (`v0.3.0`)** | https://api.agora.cleaning/.well-known/agent-card.json |
| **UCP Discovery Profile (`/.well-known/ucp`)** | https://api.agora.cleaning/.well-known/ucp |
| **OpenAPI 3.1 Tool Schema** | https://api.agora.cleaning/mcp/openapi.json |
| **Zero-Auth Public UK Cleaner Directory** | https://api.agora.cleaning/mcp/public/cleaners/london · https://api.agora.cleaning/mcp/public/cleaners/e1 |
| **Public Cleaner Directory Sitemap** | https://api.agora.cleaning/sitemap.xml |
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
Public cleaner search, `£` GBP quotes, and Stripe checkout links work immediately with **no login required**. Run `/mcp auth agora-cleaning` inside Gemini CLI to manage bookings or cleaner schedules via OAuth 2.1 PKCE.

### 2. Claude (Web, Desktop & Claude Code)
- **Web / Desktop**: Open **Settings -> Connectors -> Add custom connector** and add `https://api.agora.cleaning/mcp` *(anonymous search works out of the box, or connect via OAuth 2.1)*.
- **Claude Code / CLI**:
  ```bash
  claude mcp add --transport http agora-cleaning https://api.agora.cleaning/mcp
  ```
- **Plugin Bundle**: This repository also ships `.claude-plugin/plugin.json`, `.mcp.json`, and `skills/agora-cleaning/SKILL.md`.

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

### 4. Google Antigravity (AGY)
Connect via Streamable HTTP MCP (`https://api.agora.cleaning/mcp`) with OAuth 2.1 PKCE (`mcp:public`, `mcp:account`) or `Bearer ${AGORA_PAT}`, or discover capabilities via A2A `https://api.agora.cleaning/.well-known/agent-card.json`.

### 5. OpenClaw & ClawHub
Configure OpenClaw with Streamable HTTP MCP at `https://api.agora.cleaning/mcp` (public postcode search works anonymously; set `AGORA_PAT` from `https://search.agora.cleaning/profile/sessions/` for headless WhatsApp, Telegram, or Discord customer/cleaner actions).

### 6. ChatGPT / OpenAI Actions & Web Apps
- **Marketplace Search & Booking**: https://search.agora.cleaning/
- **OpenAPI 3.1 Action Import**: `https://api.agora.cleaning/mcp/openapi.json`
- **Native MCP Connector & UCP**: `https://api.agora.cleaning/mcp` · `https://api.agora.cleaning/.well-known/ucp`

---

## Example Prompts

- *"Find me cleaners in London"*
- *"Compare available cleaners in E1 for next Monday morning"*
- *"Estimate a Deep Clean quote for a 2-bedroom, 1-bathroom flat in Bristol"*
- *"How much does an independent cleaner take home on Agora with EARN3MO?"*

## Marketplace Highlights

- **UK-Wide Location Resolution**: Accepts UK cities, towns, boroughs, or postcodes (`"London"`, `"Bristol"`, `"Clapham"`, `"SW1A"`, `"BS8 1QU"`).
- **£0 Customer Booking Fee**: Transparent `£` GBP pricing set directly by independent solo cleaners, with booking payments protected with Stripe and the 48-hour domestic / 72-hour end-of-tenancy Spotless Guarantee (up to 100% of what the customer paid for the clean) applying when the cleaner opts into the Spotless Pledge.
- **Optional Verification Badges**: Displays optional per-profile ID, public liability insurance, and DBS badges when held (never required for search visibility).

## Legal & Support

- **Website**: https://agora.cleaning/
- **Help Centre**: https://agora.cleaning/help/
- **Privacy Policy**: https://agora.cleaning/legal/privacy/
- **Terms of Service**: https://agora.cleaning/legal/terms/
- **Support**: support@agora.cleaning
