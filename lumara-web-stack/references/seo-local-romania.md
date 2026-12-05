# Local SEO (Romania)

Local SEO (every full site).


Most local businesses live from people nearby searching on Google Maps. This matters more than any effect.

- **JSON-LD** in the layout with the most specific schema.org type: `Restaurant`, `CafeOrCoffeeShop`, `Bakery`, `Dentist`, `MedicalClinic`, `BeautySalon`, `AutoDealer`, `AutoRepair`, `HealthAndBeautyBusiness`, fallback `LocalBusiness`. Include name, `PostalAddress` (streetAddress, addressLocality, postalCode, addressCountry "RO"), telephone in `+40` format, `openingHoursSpecification`, `geo`, url, image, `priceRange`, `sameAs` (Facebook, Instagram, TikTok, Google Maps link). Restaurants also get `servesCuisine`, `menu`, `acceptsReservations`. FAQ sections get `FAQPage`.
- **NAP identical everywhere**: name, address and phone spelled the same in the footer, contact page, JSON-LD and Google Business Profile.
- **Titles**: `{Serviciu} în {Cartier/Oraș} | {Nume}`, max ~60 characters. Meta description 140-160 characters with the neighborhood and one concrete detail.
- **One page per main service** on bigger sites (`/implanturi-dentare`, `/revizie-auto`). That is what ranks for "service auto + neighbourhood", not one long page.
- **Menus, price lists and services as real HTML text**, never only as a PDF or image.
- **Reviews**: a "Lasă-ne o recenzie" button linking to the client's Google review link. Show real Google reviews only, never invented ones.
- **Before delivery**: pass Google Rich Results Test, add the site to Google Search Console (client as owner), submit the sitemap, put the website URL on the Google Business Profile.
- **Rebuilding an existing site**: list the old URLs and add 301 redirects (`_redirects`, `vercel.json` or Astro `redirects`), otherwise the client loses existing Google rankings.
