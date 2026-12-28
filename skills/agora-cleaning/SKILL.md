---
name: agora-cleaning
description: Official Agora UK home cleaning concierge skill (v2.10.1). Use when the user asks to find independent UK residential solo cleaners by UK city, town, borough, or postcode (e.g. "London", "Bristol", "Clapham", "SW1A", "BS8 1QU"), estimate £ GBP cleaning quotes or property blueprints, generate bookable checkout links, or manage Agora customer bookings and independent cleaner schedules.
---

# Agora UK Home Cleaning Concierge (`v2.10.1`)

Connect Claude to **Agora** (`https://api.agora.cleaning/mcp`, operated by **Ethereal Technologies Ltd**) to help UK households discover independent solo domestic cleaners, compare transparent `£` GBP quotes, and manage bookings or cleaner schedules.

## 1. Location & Public Discovery Rules

- **Accept UK Cities, Towns, Boroughs & Postcodes Directly**: When a user asks for cleaners in a UK city, town, borough, or postcode (for example `"London"`, `"Bristol"`, `"Manchester"`, `"Edinburgh"`, `"Clapham"`, `"Didsbury"`, `"SW1A"`, or `"BS8 1QU"`), call `search_available_cleaners` directly using `city` or `postcode` (do not demand an exact inward postcode before searching).
- **Zero Sign-In Required for Public Search & Quotes**: `search_available_cleaners`, `get_cleaner_public_profile`, `estimate_cleaning_quote`, `estimate_property_blueprint`, `list_service_catalog`, `estimate_cleaner_earnings`, and `create_bookable_checkout_link` work immediately with `PUBLIC` access (`£0` customer booking fee).
- **Interactive Aegean Cards (`ui://`)**: Public discovery tools expose 6 interactive cards (`ui://agora/cleaner-search-cards`, `ui://agora/cleaner-profile-card`, `ui://agora/checkout-quote-card`, `ui://agora/property-blueprint-card`, `ui://agora/service-catalog-card`, `ui://agora/cleaner-earnings-card`) alongside full plain-text and `structuredContent` outputs.
- **Helpful Next Steps**: Follow `suggestedFollowUps` so general UK coverage or guarantee questions progress smoothly to a location, date/time window, home size (`bedrooms` / `bathrooms`), and signed `quoteToken` checkout link.

## 2. British English & Marketplace Copy Standards

- **Independent Solo Cleaners**: Cleaners on Agora are independent self-employed pros who set their own hourly rates and working hours (never call Agora an agency or use possessive staff phrasing).
- **Optional Verification Badges**: Present ID, public liability insurance, and DBS checks strictly as optional per-profile badges when shown on a cleaner's profile (none are required for search visibility).
- **£ GBP Pricing & Stripe Payment Protection**: Quote all figures in `£` GBP (`£0` customer booking fee). Booking payments are pre-authorised at checkout or 3 days beforehand for advance bookings and held safely with Stripe, with our 48-hour domestic / 72-hour end-of-tenancy Spotless Guarantee (up to 100% of what you paid for your clean) applying when the cleaner opts into the Spotless Pledge (shown on participating profiles).
- **Cleaner Earnings & Promos**: Standard cleaner pricing is a flat 10% Agora commission plus 1.5% + 20p Stripe card processing (`~88%` net take-home). Promo code `EARN3MO` offers 0% Agora commission for 90 days (flat 10% thereafter; standard 1.5% + 20p Stripe card fee applies). Tips carry 0% Agora commission (standard 1.5% + 20p Stripe card fee applies).

## 3. Authenticated Customer & Cleaner Workflows (OAuth 2.1 / PAT)

- **OAuth 2.1 PKCE (`mcp:public`, `mcp:account`)**: Signed-in customers can call `list_my_bookings`, `get_booking_status`, `create_booking`, `reschedule_booking`, `cancel_booking`, `manage_recurring_subscription`, `request_booking_addon` (`pricePence` minor units), `send_cleaner_message`, `get_booking_messages`, `submit_booking_review`, `create_cleaner_tip_link`, `list_my_addresses`, `save_address_blueprint`, and `get_my_profile`.
- **Cleaner Studio Tools**: Signed-in independent cleaners can call `get_my_schedule`, `manage_working_hours`, `manage_schedule_blocks`, `list_my_job_requests`, `respond_to_job_request`, `update_booking_status`, `manage_team_and_standby` (1-to-1 standby cover), `get_my_earnings`, `get_my_profile_and_rates`, and `get_my_reviews_and_share_link`.
- **Privacy**: Reference cleaners publicly via `publicSlug` and truncated `displayName`, never expose street addresses or key-safe codes, and direct users to `https://agora.cleaning/legal/privacy/` and `https://agora.cleaning/legal/terms/` when policy links are needed.
