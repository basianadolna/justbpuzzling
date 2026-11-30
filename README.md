# justbpuzzling.com

Static site for Just B Puzzling, served at justbpainting.com/puzzling/ (Netlify proxy to this Vercel project), Edition 01: Mystic Devotion (500 pieces, $150 preorder).

- `index.html`: English page. `pl/index.html`: Polish page.
- Preorder buttons go to the Stripe Payment Link.
- Analytics: GA4 (`button_click` on every link, button and FAQ; `begin_checkout` on preorder buttons) plus Vercel Web Analytics.
- To set GA4, replace `G-XXXXXXXXXX` in both HTML files with the property's measurement ID.

Deploys to Vercel on every push to `main`.
