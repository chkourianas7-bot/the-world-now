# The World Now

Live world headlines from public feeds, built and refreshed entirely on GitHub. No servers, API keys,
accounts or third-party proxies.

```
 every ~5 min            GitHub Actions                       GitHub Pages
┌──────────────┐  go run ./fetcher  ┌───────────┐  deploy-pages  ┌──────────────────┐
│ workflow run │ ─────────────────▶ │ feed.json │ ─────────────▶ │ index.html + JS  │
└──────────────┘  public feeds only └───────────┘                │ reads feed.json  │
                                                                  └────────┬─────────┘
                                                       polls version.json │
                                                                          ▼
                                                                   static site
```

## How it works

- **`fetcher/`** — a small Go program (standard library only, Go 1.22+) that runs on GitHub's servers
  and pulls three kinds of public sources:
  - RSS/Atom feeds from news outlets, government, defense and disaster sites.
  - Public Telegram channels, read from their no-login web preview (`t.me/s/<channel>`).
  - Public Bluesky accounts, read through the public API (`public.api.bsky.app`) with no account.
  - YouTube channel feeds (`youtube.com/feeds/videos.xml`).
  - Market moves from Yahoo Finance's public chart endpoint.

  It keeps items under 48 hours, removes duplicates and syndicated copies, tags countries, detects
  breaking stories and writes `feed.json` plus smaller slices for the page. `-carry` reads the
  previously deployed feed so older headlines stay until they are 48 hours old.

- **`index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`** — a static page with no
  build step: installable PWA, offline cache, light/dark themes, keyboard shortcuts.

- **`.github/workflows/update.yml`** — fetches every source, builds the site and deploys it to GitHub
  Pages on every push to `main`, on a 5-minute schedule and on demand. Only `main` deploys.
  The `heartbeat` job commits a tiny file when the repo has been quiet for 45 days so GitHub does not
  pause scheduled workflows after 60 days of inactivity.

- **`.github/workflows/freshness.yml`** — hourly check that the live `feed.json` is under 30 minutes
  old. If it is not, the run fails and GitHub emails you.

## Features

- **Near me** — news in rings: your country, its neighbourhood, its region, then the rest of the world.
  The country comes from the device time zone (no permission prompt) and can be changed in the menu.
- **Top stories now / Breaking** — the most-reported stories of the last 6 hours, scored by number of
  different sources, freshness and outlet tier. A story is marked BREAKING when 3+ established outlets
  report it within 3 hours and the latest report is under 90 minutes old.
- **Grouped or flat layout**, Comfortable / Compact density, time range (6h / 12h / 24h / 48h).
- **Languages** — English, العربية or both. Arabic feeds and Google News Arabic are included.
- **Search links** — optional X, YouTube, Google News, Bing News, Yandex Video and Bilibili searches
  with keywords chosen automatically (or edited as chips) for each headline.
- **Ratings** — 👍 / 👎 per source, stored only in your browser. 👍 makes a source lead its stories,
  👎 hides it. Sources → Your ratings lists and undoes them.
- **Source status** — every source with ● working / ○ quiet / ✕ failing, plus a junk filter and source
  tiers (wire, established, lesser-known, social).
- **Alerts** — in-page browser notifications and optional background checks for installed apps
  (Periodic Background Sync, Chromium only).
- **No tracking** — the page talks only to its own origin; ratings and settings live in `localStorage`.

## Data files

| File | What |
|---|---|
| `feed.json` | 48 hours of headlines (up to 6,500) |
| `feed-start.json` | the last 6 hours, shown first on opening |
| `feed-24h.json` | the last 24 hours, loaded right behind them |
| `*-new.json` | the last ~75 minutes of each feed, for quick refresh |
| `version.json` | each file's build time (~100 bytes), polled by the page |
| `near.json` / `near-*.json` | Google News per country for the Near me view |
| `ar.json` / `ar-*.json` | Arabic headlines |
| `markets.json` | market quotes shown next to business headlines |
| `breaking.json` | stories breaking now, for the installed app's background check |

The page polls `version.json` and fetches nothing else unless a build is new; then it fetches only the
small `*-new.json` files and merges them. Full files load on opening, on Refresh now, once an hour, and
when 48 hours or Arabic is switched on.

## Run locally

```bash
go run ./fetcher -out feed.json    # needs Go 1.22+
python -m http.server 8000         # then open http://localhost:8000
```

To also generate the slices the page uses:

```bash
go run ./fetcher -sources sources.json -out feed.json \
  -out24 feed-24h.json -outstart feed-start.json -outnew feed-new.json -breaking breaking.json
```

## Deploy your own copy

1. Push this folder to your own GitHub repository (public).
2. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Run **Actions → Update news & deploy → Run workflow** once. After that, pushes to `main` and the
   5-minute schedule deploy automatically.
4. The workflow derives the Pages URL itself (`https://<owner>.github.io/<repo>`). If you use a custom
   domain or another host, set a repository variable **`SITE_URL`** (Settings → Secrets and variables →
   Actions → Variables) to your public base URL so carry-forward can read the previous deploy. Also
   update the `og:image` / preview URLs in `index.html` if you want rich link previews.
5. Optional backup timer: GitHub's built-in schedule can be late or skipped. You can have an external
   cron service (for example cron-job.org) call the `workflow_dispatch` API every 5 minutes with a
   fine-grained GitHub token limited to this repo with **Actions: read and write**. Not required.

## Editing sources

Edit `sources.json` and push. Every entry has a `name` and a `category`
(`top`, `world`, `mideast`, `osint`, `defense`, `biz`, `tech`, `hazard`, `science`), plus one of:

```jsonc
{ "name": "BBC", "category": "world", "url": "https://feeds.bbci.co.uk/news/world/rss.xml" }
{ "name": "WarMonitors", "category": "osint", "type": "telegram", "channel": "warmonitors" }
{ "name": "Reuters", "category": "top", "type": "bluesky", "handle": "reuters.com" }
{ "name": "CNN", "category": "world", "type": "youtube", "channel": "UCupvZG-5ko_eiXAupbDfxWw" }
```

`country` (optional) is the outlet's home country, used for headlines that name no place.
Only use public sources that need no sign-up. Some sites block GitHub's servers, so check the run log
or the Sources panel (`s`) after adding one.

`sources-near.json` holds Google News per-country searches (each fetched every 30 minutes) and
`sources-ar.json` the Arabic sources; both use the same format.

## When feeds fail

- On the site, Sources (`s`) lists every source with its status and error.
- If fewer than `min_ok_sources` sources work, the fetcher fails the run instead of publishing an empty
  page. The last good version stays live and GitHub emails you about the failed workflow.
- A source failing for over 24 hours is only retried every 6 hours and comes back on its own.

## License

MIT. See `LICENSE` for the full text and original copyright notice. Headlines and links belong to their
respective publishers; this project only aggregates public feeds.
