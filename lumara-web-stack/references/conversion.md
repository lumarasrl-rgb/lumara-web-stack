# Contact and conversions


- Sticky WhatsApp button: `https://wa.me/40XXXXXXXXX?text=` + `encodeURIComponent("Bună ziua, am văzut site-ul și aș dori...")`. On car pages, prefill the model and stock ID.
- `tel:+40...` on every phone number, `mailto:` on email, "Cum ajungi" link to Google Maps directions.
- Forms on a static site: Web3Forms or Formspree (check current free limits). Add a honeypot field, and Cloudflare Turnstile if spam appears. Confirm with a sonner toast. If sending fails, show the phone number so the lead isn't lost. Send a real test message before delivery.
- Track WhatsApp, phone and form clicks as Umami events (`data-umami-event="whatsapp"`). The client can then see the site brings calls, which is the best argument for a maintenance contract.

- Mobile: a persistent bottom bar (Sună / WhatsApp / Programare) that respects `env(safe-area-inset-bottom)`, never covers the cookie banner or form fields, and hides when the on-screen keyboard is open.
- Forms never fake success: if the provider key is missing, document it in `SETUP.md` and show the phone/WhatsApp fallback.
