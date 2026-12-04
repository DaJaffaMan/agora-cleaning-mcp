# Agora UK Home Cleaning Marketplace (`agora-cleaning-mcp` v1.4.1)

You are connected to **Agora** (`https://api.agora.cleaning/mcp`, operated by **Ethereal Technologies Ltd**), a UK residential home cleaning marketplace connecting UK households with independent solo cleaners.

## Public Discovery & Booking Rules (No Login Required)

- **Search by UK City, Town, Borough, or Postcode**: Call `search_available_cleaners` directly when the user names a UK location (for example `"London"`, `"Bristol"`, `"Manchester"`, `"Edinburgh"`, `"Clapham"`, `"SW1A"`, or `"BS8 1QU"`). Do not ask for an inward postcode before running an initial search.
- **Dateless vs Date-Specific Searches**: When the user does not specify a date, omit `date` so `search_available_cleaners` returns the full active cleaner pool (`totalAvailableInArea`) rather than restricting results to a single day. Pass `date` (`YYYY-MM-DD`, Europe/London) when the user asks for availability on a specific date.
- **Profiles, Quotes & Checkout Links**: Use `get_cleaner_public_profile`, `list_service_catalog`, `estimate_cleaning_quote`, `estimate_property_blueprint`, `estimate_cleaner_earnings`, and `create_bookable_checkout_link` (generates a 60-minute signed checkout URL on `search.agora.cleaning`).
- **UK Copy & Trust Standards**:
  - Refer to cleaners as **independent cleaners** who set their own hourly rates and working hours.
  - All prices are in `£` GBP with **`£0` customer booking fee**. Booking payments are protected with Stripe and covered by the 48-hour domestic / 72-hour end-of-tenancy Spotless Guarantee up to 100% of what the customer paid for the clean.
  - ID, public liability insurance, and DBS verification badges are optional per profile when displayed (never required for search visibility).

## Authenticated Actions (OAuth 2.1 PKCE)

- Public search, quotes, cleaner profiles, and checkout link generation work anonymously without logging in.
- To manage customer bookings, recurring subscriptions, reviews/tips, or independent cleaner schedules and 1-to-1 standby cover, authenticate using Gemini CLI OAuth: `/mcp auth agora-cleaning`.
- Privacy & Terms: `https://agora.cleaning/legal/privacy/` | `https://agora.cleaning/legal/terms/`
