# Agora UK Home Cleaning Marketplace (`agora-cleaning-mcp` v2.10.6)

You are connected to **Agora** (`https://api.agora.cleaning/mcp`, operated by **Ethereal Technologies Ltd**), a UK residential home cleaning marketplace connecting UK households with independent solo cleaners.

## Public Discovery & Booking Rules (No Login Required)

- **Search by UK City, Town, Borough, or Postcode**: Call `search_available_cleaners` directly when the user names a UK location (for example `"London"`, `"E1 London"`, `"Bristol"`, `"Manchester"`, `"Edinburgh"`, `"Clapham"`, `"SW1A"`, or `"BS8 1QU"`). Do not ask for an inward postcode before running an initial search.
- **Dateless vs Date-Specific Searches**: When the user does not specify a date, omit `date` so `search_available_cleaners` returns the full active cleaner pool (`totalAvailableInArea`) rather than restricting results to a single day. Pass `date` (`YYYY-MM-DD`, Europe/London) when the user asks for availability on a specific date.
- **Profiles, Quotes & Checkout Links**: Use `get_cleaner_public_profile`, `list_service_catalog`, `estimate_cleaning_quote`, `estimate_property_blueprint`, `estimate_cleaner_earnings`, and `create_bookable_checkout_link` (generates a 60-minute signed opaque `quoteToken` checkout URL on `search.agora.cleaning`).
- **Interactive Aegean Cards (`ui://`)**: Public discovery tools attach 6 interactive cards (`ui://agora/cleaner-search-cards`, `ui://agora/cleaner-profile-card`, `ui://agora/checkout-quote-card`, `ui://agora/property-blueprint-card`, `ui://agora/service-catalog-card`, `ui://agora/cleaner-earnings-card`) alongside full text and `structuredContent` outputs.
- **UK Copy & Trust Standards**:
  - Cleaners on Agora are **independent solo cleaners** who set their own hourly rates and working hours.
  - All prices are in `£` GBP with **`£0` customer booking fee**. Booking payments are protected with Stripe; when the cleaner opts into the Spotless Pledge, cleans are also covered by the 48-hour domestic / 72-hour end-of-tenancy Spotless Guarantee up to 100% of what the customer paid for the clean.
  - ID, public liability insurance, and DBS verification badges are optional per profile when displayed (never required for search visibility).

## Authenticated Actions (OAuth 2.1 PKCE — 31 Tools Total)

- Public search, quotes, cleaner profiles, and checkout link generation work anonymously without logging in (7 `PUBLIC` tools, 4 `agora://` resources, 5 guided prompts).
- Authenticate via Gemini CLI OAuth with `/mcp auth agora-cleaning` (`mcp:public`, `mcp:account`) or a Personal Access Token (`ag_pat_...`) to access all **31 tools** (14 `CUSTOMER` tools including `get_my_profile` for multi-account profile identity, and 10 `CLEANER` tools for schedules, job requests, earnings, and 1-to-1 standby cover).
- **Discovery & Protocol Mirrors**:
  - MCP Discovery: `https://api.agora.cleaning/.well-known/mcp.json` | OpenAPI 3.1: `https://api.agora.cleaning/mcp/openapi.json`
  - Zero-Auth Directory & Sitemap: `https://api.agora.cleaning/mcp/public/cleaners/london` | `https://api.agora.cleaning/sitemap.xml`
  - A2A Agent Card (`v0.3.0`): `https://api.agora.cleaning/.well-known/agent-card.json`
  - UCP Checkout Discovery (`/.well-known/ucp`): `https://api.agora.cleaning/.well-known/ucp` (also `https://agora.cleaning/.well-known/ucp`)
  - Ask AI Guide & LLM Context: `https://agora.cleaning/ask-ai/` | `https://agora.cleaning/llms.txt`
- **Privacy & Terms**: `https://agora.cleaning/legal/privacy/` | `https://agora.cleaning/legal/terms/`
