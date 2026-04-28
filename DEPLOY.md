# Deploy guide — `studio.watshop.in`

Two paths. **Cloudflare Pages is faster, free, and built for this**. Railway works too if you prefer one dashboard for everything.

| | Cloudflare Pages | Railway |
|---|---|---|
| Cost | Free forever (unlimited static hosting) | ~₹400/month idle compute |
| Speed | Global CDN edge cache | Single region (US-west by default) |
| Setup time | 2 min | 5 min |
| HTTPS / cert | Automatic | Automatic |
| Custom domain | One click | One click + DNS edit |
| Best for | This (static HTML site) | Apps that run a server |

---

## Path A — Cloudflare Pages (recommended, 2 min)

1. Open <https://dash.cloudflare.com> → sign in.
2. Sidebar → **Workers & Pages** → **Create** → tab **Pages** → **Connect to Git**.
3. First time? Click **Connect GitHub** → install the Cloudflare Pages app on your `ott24x7-oss` account → grant access to **`watshop-studio-landing`** (or all repos).
4. Back on Cloudflare, search for **`watshop-studio-landing`** → **Begin setup**.
5. Build settings:
   - Production branch: `main`
   - Build command: *(leave empty — pure static HTML)*
   - Build output directory: `/`
6. Click **Save and Deploy**. Cloudflare builds and gives you a `*.pages.dev` URL in ~30 seconds.
7. Custom domain:
   - Inside the project → **Custom domains** → **Set up custom domain**
   - Enter `studio.watshop.in`
   - Cloudflare adds the DNS automatically (since `watshop.in` is on Cloudflare DNS)
   - Wait ~1 minute for SSL provisioning
   - Done

Every push to `main` auto-deploys. Done.

---

## Path B — Railway (5 min)

The repo already has `package.json` and `railway.json` configured to serve the static files via the `serve` npm package on whatever port Railway assigns.

### B.1 Create the project

1. Open <https://railway.com/dashboard>.
2. Click **+ New Project** → **Deploy from GitHub Repo**.
3. If asked, authorize Railway's GitHub app for the `ott24x7-oss` account → grant access to `watshop-studio-landing`.
4. Search for **`watshop-studio-landing`** → click it.
5. Railway starts building. Nixpacks detects Node, runs `npm install`, runs `npm start` (which runs `serve`).
6. Wait for the green check (~1 minute).

### B.2 Generate a domain

1. Click the service tile → **Settings** tab → **Networking** section → **Public Networking** → **Generate Domain**.
2. You get something like `watshop-studio-landing-production.up.railway.app`. Open it in a browser to confirm the page renders.

### B.3 Connect `studio.watshop.in`

1. Same **Settings → Networking** section → **Custom Domain** → **+ Custom Domain**.
2. Enter `studio.watshop.in` → Railway shows you a CNAME target like `xxx.up.railway.app`.
3. Open <https://dash.cloudflare.com> → DNS for `watshop.in` → **+ Add record**:
   - Type: `CNAME`
   - Name: `studio`
   - Target: the value Railway gave you
   - Proxy status: **DNS only** (gray cloud) — let Railway handle TLS
   - TTL: Auto
4. Save. Wait 1-3 minutes. Railway's UI will show *Ready* with HTTPS.

### B.4 Verify

Open https://studio.watshop.in/ — landing page should render with a 🔒 padlock.

If it shows "Connection not private", the cert is still being provisioned by Railway. Wait 5-15 min. If still failing, the Cloudflare proxy is on (orange cloud) — switch to gray cloud temporarily so Let's Encrypt validation succeeds.

---

## How updates work

Either deploy path: just push to `main`.

```bash
cd landing-page
# edit index.html, change a price, fix a typo, whatever
git add index.html
git commit -m "Update copy"
git push
```

- **Cloudflare Pages** → live in 30-60 seconds.
- **Railway** → rebuild + redeploy in ~1 minute.

---

## Troubleshooting

### "Application failed to respond" on Railway

Logs will show `serve: command not found` — means `npm install` didn't run. Check Railway logs (service → Deployments → click failed deploy). Usually fixed by a redeploy.

### Page renders but images are broken

Open browser DevTools → Network tab → reload. The 404 line will tell you which path is wrong. Most likely the path in `index.html` starts with `/assets/...` but you've deployed to a sub-path. Either:
- Redeploy at the root of the domain (recommended), or
- Change all `assets/` references in `index.html` to relative `./assets/` paths

### Custom domain shows "DNS_PROBE_FINISHED_NXDOMAIN"

DNS hasn't propagated yet. Check at <https://dnschecker.org/#CNAME/studio.watshop.in>. Wait 5–15 minutes.

### Custom domain shows TLS warning

Let's Encrypt hasn't issued the cert yet (Railway / Cloudflare both auto-issue). Wait 5–15 min. If on Cloudflare and proxied (orange cloud), turn off the proxy temporarily.

---

## Local preview

```bash
cd landing-page
npx serve .
# open http://localhost:3000
```

Or just double-click `index.html` — the page renders fine off `file://` for visual review (the WhatsApp link and external links still work).
