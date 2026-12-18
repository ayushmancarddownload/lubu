# Posty update notes

## Included
- Homepage upcoming-event strip with two-day highlight (starter fixed-date event list).
- Political / Business / Minimal layout presets.
- Poster stickers and badges.
- Drag positioning for profile overlay, logo, quote and added stickers.
- Poster export uses html-to-image with font readiness wait and configurable pixel ratio.
- Supabase public client config centralized in `src/config.js`; existing SQL/database setup was not changed.
- Service worker caches same-origin static assets and the app shell.

## External integrations not activated
- Background removal needs a private remove.bg API key through a server-side endpoint, or a separately configured browser model/license.
- Automatic WhatsApp Channel posting requires an eligible WhatsApp publishing integration and scheduler.
- Accurate tithi-based festival dates need a maintained Panchang/calendar data source.
- Festival flash-pass pricing requires payment-provider configuration and server-side payment verification.

## Deployment
- No SQL migration is required for these frontend changes. Keep your existing Supabase database and SQL functions as they are.
- Confirm `src/config.js` contains the correct public Supabase URL and anon/publishable key. Never place a service-role key in frontend code.
- Deploy over HTTPS for service-worker support.
- Test poster export on target mobile browsers and with the actual remote poster image hosts.
