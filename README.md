# Health Panel — Personal Health Hub

A single-file, no-build website with five tools:

- **Calorie calculator** — BMR (Mifflin-St Jeor) × activity level → daily target + macros, with plain-language descriptions for each activity level
- **Diet plan creator** — generates a macro-matched day of meals from a curated whole-food database; auto-fills from the calculator or takes your own numbers
- **Training plan creator** — generates a balanced weekly split from goal, days per week, and available equipment (gym or bodyweight/home)
- **Supplement finder** — tag/free-text matching against a 28-supplement database (dosage, timing, and interaction warnings), all run in the browser
- **Health news** — a curated, filterable digest of recent supplement/nutrition/biohacking coverage

Everything lives in `index.html`. No build step, no dependencies to install, no server. This is the **static-only** version: it runs entirely in the visitor's browser, works for unlimited visitors, and costs nothing to host. (There's no live AI matching or live news search in this build — see *Adding AI later* at the bottom if you want that. The diet and training plan creators show a note about a future paid tier with more variety and progression — that's a placeholder for later, no payment processing is built yet.)

## Run it locally

Just double-click `index.html`, or open it directly in a browser. That's it.

## Deploy it — Option 1: GitHub Pages (simplest)

1. Create a free account at [github.com](https://github.com) if you don't have one.
2. Click **New repository** → give it a name (e.g. `verdant`) → **Create repository**.
3. On the repo page, click **Add file → Upload files**, drag in `index.html` (and this README), then **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to "Deploy from a branch", branch **main**, folder **/ (root)** → **Save**.
5. Wait about a minute, then refresh — GitHub shows your live URL at the top of that page (`https://<your-username>.github.io/<repo-name>/`).

Every time you want to update the site, upload a new `index.html` to the same repo (or push via git) — it redeploys automatically.

## Deploy it — Option 2: Cloudflare Pages (unlimited bandwidth, fastest globally)

1. Create a free account at [dash.cloudflare.com](https://dash.cloudflare.com).
2. Go to **Workers & Pages → Create → Pages**.
3. Either **Connect to Git** (link the GitHub repo above so every push auto-deploys) or **Upload assets** to drag `index.html` in directly — no GitHub required for this path.
4. Framework preset: **None**. Build command: leave blank. Output directory: `/`.
5. Click **Deploy** — you'll get a live `*.pages.dev` URL within seconds.

Both options support adding your own custom domain for free later, from that same settings screen.

## Updating the content

The supplement database and the news digest are both plain JavaScript arrays near the top of the `<script>` tag in `index.html` — ask Claude to add supplements, adjust dosages, or refresh the news items with current studies, then re-upload/push the file to redeploy.

## Adding AI later

If you ever want the AI-personalized supplement matching and live news search back for every visitor (not just you, inside Claude.ai), that needs one small addition: a serverless function that holds a real Anthropic API key server-side and the page calls instead of calling `api.anthropic.com` directly. Cloudflare Pages (Option 2 above) can host that function in the same free project when you're ready — just ask Claude to build it and wire it in.
