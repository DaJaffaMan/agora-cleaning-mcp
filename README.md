# Agora UK Home Cleaning — Gemini CLI Extension & Public MCP Manifest (`v1.4.1`)

[![Agora Home Cleaning Marketplace MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace/badges/score.svg)](https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace)

Official **Gemini CLI Extension** and public **Model Context Protocol (MCP)** configuration for [**Agora**](https://agora.cleaning/), a UK residential cleaning marketplace operated by **Ethereal Technologies Ltd**.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://api.agora.cleaning/mcp`
- **Official MCP Registry**: `cleaning.agora/agora-marketplace`
- **Glama Connector**: `https://glama.ai/mcp/connectors/cleaning.agora/agora-marketplace`
- **AI Discovery & Docs**: `https://agora.cleaning/ask-ai/` | `https://agora.cleaning/llms.txt`

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/DaJaffaMan/agora-cleaning-mcp
```

Public cleaner search, GBP quotes, and checkout link generation work immediately with **no login required**. To manage existing customer bookings or cleaner schedules via OAuth 2.1 PKCE, run `/mcp auth agora-cleaning` inside Gemini CLI.

## Example Prompts

- *"Find me cleaners in London"*
- *"Compare available cleaners in SW1A for next Monday morning"*
- *"Estimate a Deep Clean quote for a 2-bedroom, 1-bathroom flat in Bristol"*
- *"How much does an independent cleaner take home on Agora with EARN3MO?"*

## Marketplace Highlights

- **UK-Wide Location Resolution**: Accepts UK cities, towns, boroughs, or postcodes (`"London"`, `"Bristol"`, `"Clapham"`, `"SW1A"`, `"BS8 1QU"`).
- **£0 Customer Booking Fee**: Transparent `£` GBP pricing set directly by independent cleaners, with booking payments protected with Stripe and covered by the Spotless Guarantee (up to 100% of what the customer paid for the clean).
- **Optional Verification Badges**: Displays optional per-profile ID, public liability insurance, and DBS badges when held.

## Legal & Support

- **Website**: https://agora.cleaning/
- **Privacy Policy**: https://agora.cleaning/legal/privacy/
- **Terms of Service**: https://agora.cleaning/legal/terms/
- **Support**: support@agora.cleaning
