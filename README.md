# WatShop Studio — Landing page

Single-page static site for `studio.watshop.in`. Pure HTML + CSS, no build step.

```
landing-page/
├── README.md
├── index.html      ← the whole page (one file)
└── assets/
    ├── logo.svg
    ├── mark-3d.svg
    ├── wordmark-light.svg
    ├── favicon.svg + favicon-32.png + favicon-192.png
    ├── apple-touch-icon.png
    └── og-image.png
```

## Preview locally

Just open `index.html` in any browser, or run a quick local server:

```bash
cd landing-page
npx serve .                 # uses port 3000 by default
# or
python -m http.server 8000
```

## What's on the page

- Sticky nav with brand lockup and a permanent **Buy ₹999** CTA
- Hero with the 3D mark, headline, two CTAs (Buy + Download)
- 9 feature cards
- "Three steps" section (dark, on Forest Ink)
- Pricing card — single tier, ₹999, 1 PC, 5-year lifetime
- 7-question FAQ on Linen background
- Final CTA
- Dark footer with WhatsApp + email links
- Floating WhatsApp button (bottom-right) opens `wa.me/919911645410` with a pre-filled message

## Brand tokens used

All colors hard-coded as CSS custom properties in `:root`:

```
--forest        #0F1F1A      Forest Ink — primary background, type
--green         #34C77B      Signal Green — accent, CTAs
--green-bright  #5DE89B      hover state
--green-deep    #2BAE69      kicker text, links
--linen         #F4F1EA      FAQ section background
--page          #FBFAF7      default page background
--slate         #5A6B66      secondary text
--whatsapp      #25D366      floating bubble
```

Fonts loaded via Google Fonts CDN — Inter (400/500/600/700/800/900) + JetBrains Mono.

## Deploy options for `studio.watshop.in`

### Option 1 — Cloudflare Pages (recommended, free, instant)

1. Push this `landing-page/` folder to a new GitHub repo (or commit it under your existing watshop-studio repo on a separate branch).
2. <https://dash.cloudflare.com> → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Pick the repo. Build settings:
   - Build command: *(leave empty — pure HTML)*
   - Build output directory: `/` (or `landing-page` if it's a sub-folder)
4. Deploy. Cloudflare gives you a `*.pages.dev` URL.
5. **Custom Domains** → **Set up custom domain** → enter `studio.watshop.in` → Cloudflare adds the DNS automatically (since `watshop.in` is on Cloudflare).
6. Done — HTTPS is automatic.

### Option 2 — Netlify

1. <https://app.netlify.com> → **Add new site** → **Deploy manually** → drag the entire `landing-page/` folder onto the page.
2. **Domain settings** → **Add custom domain** → `studio.watshop.in`. Netlify shows a CNAME target.
3. In your DNS, add a CNAME record `studio` → `<the-target>.netlify.app`.
4. Wait for SSL to provision (~5 min).

### Option 3 — Vercel

Same flow as Netlify. Either drag-and-drop the folder, or `vercel deploy` from CLI inside this folder.

### Option 4 — GitHub Pages (free, slightly fiddlier)

1. Push to a repo (e.g. `watshop-landing`) with this folder at the root.
2. Repo → **Settings → Pages** → source = `main` branch, root.
3. **Custom domain** → `studio.watshop.in`. Add a CNAME record in DNS.
4. Wait for SSL.

### Option 5 — Manual upload to anywhere

Any web host that serves static files works (cPanel, Hostinger, A2, etc.). Just upload the contents of `landing-page/` (including the `assets/` subfolder) to your `public_html/studio` or wherever the subdomain is rooted.

## Things you might want to edit

| Want to change | File / location |
|---|---|
| Buy URL | `index.html`, search for `ott24x7.com/screen-recorder` (3 spots) |
| WhatsApp number | `index.html`, search for `919911645410` (3 spots: nav, FAQ, fab, footer) |
| Pricing | `index.html`, search for `999` (page title, hero, pricing card, footer CTA) |
| Feature copy | `index.html`, the `.features-grid` block — 9 `.feature` cards |
| FAQ entries | `index.html`, the `.faq` block — `<details>` elements |
| Hero headline | `index.html`, `<h1>` inside `.hero-text` |
| Brand colors | `index.html`, the `:root { ... }` block at the top of the `<style>` |
| OG share image | `assets/og-image.png` (currently the WatShop app icon, 1024x1024) |

## Customer flow this page expects

1. Visitor lands on `studio.watshop.in`.
2. Reads features, scrolls to pricing.
3. Clicks **Buy ₹999** → opens `https://ott24x7.com/screen-recorder-by-watshop-lifetime-1-pc/` in a new tab.
4. Pays on your other platform.
5. You generate a license key in your admin panel (`https://studiokey.watshop.in/admin`) and send it on WhatsApp.
6. Customer downloads the installer from the GitHub Release link in the nav.
7. Activates on their PC.

The page intentionally doesn't try to handle payment itself — that's done by your existing ott24x7 funnel.
