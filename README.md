[🇧🇷 Português](README.pt-BR.md)

# GalaxyOS

<img src="logo.svg" width="72" alt="GalaxyOS logo">

Prototype and project base for a **Roku channel** that works as its own entertainment environment — launcher, games, web hub and connect — starting from the home screen.

This repo brings together the four pieces of the plan:

1. **`prototype/`** — the web test version of the Home (v0.3), navigable with arrow keys like a real remote, bilingual PT/EN, static (plain HTML/CSS/JS, no build). It also serves the **channel feed** (`prototype/feeds/modules.json`).
2. **`roku/`** — **Phase 1: the real channel** in BrightScript + SceneGraph (Home Deep Space, Hub v0 feed with **automatic content updates**, PT/EN, rungs 1 and 3 verified).
3. **`skills/`** — the author's 4 skills (projects · design · security · theskill/craftsmanship) **adapted to the Roku area**, which now guide the channel's development.
4. **`docs/` + `brain/`** — research verified against Roku's official sources and the project's memory (ADR decisions, device-info, tasks).

![GalaxyOS Home — Deep Space](docs/screenshots/home-en.png)

![GalaxyOS Home — light theme](docs/screenshots/home-light.png)

![Settings](docs/screenshots/settings.png)

---

## The prototype (v0.3 — Home only)

Dark **"Deep Space"** look — default **Nebula** wallpaper (moving nebulae + ~210 twinkling canvas stars + an occasional shooting star), **Aurora** and **Clean** variants, and the **light minimal theme in Google TV style** (v0.1) preserved — all under **Settings → Appearance** · fixed **1920×1080** stage with a TV bezel · **focus = cursor** (arrows navigate, Enter = OK, Backspace/Esc = Back) · live clock with locale date · **compact network card** (name + status; signal/IP/latency in a submenu opened with OK) · 8 shortcuts · 4 modules (Games, Web Hub and Connect as "Coming soon"; Settings functional) · **Settings in a side drawer** (slides in from the right, Home stays visible; closes with ✕, Back or a click outside) · **on-screen remote** (clickable D-pad, for testing on the phone) · language, theme and wallpaper persisted in `localStorage` · `prefers-reduced-motion` respected (fixed stars, no shooting star).

### Try it now

- **🚀 Live on GitHub Pages**: **https://lucasgabrieldevgg.github.io/galaxyos/**
- **Repo**: https://github.com/lucasgabrieldevgg/galaxyos
- **Straight from disk**: open `prototype/index.html` in any browser.
- **Serving it** (recommended, fonts via Google Fonts): `cd prototype && python3 -m http.server 8901` → `http://localhost:8901`.

### Deploy

The included workflow (`.github/workflows/pages.yml`) publishes the `prototype/` folder to **GitHub Pages** automatically:

1. Create a repo (e.g. `galaxyos`) and push this folder's contents.
2. On GitHub: **Settings → Pages → Source: GitHub Actions**.
3. On every push to `main`, the prototype goes live at `https://YOUR-USER.github.io/galaxyos/`.

**Vercel** (an equally free alternative): import the repo, set **Root Directory = `prototype`** — done, no build. The **Hobby** plan was verified on 2026-10-24 on the official pricing page: **$0/month** for personal/non-commercial use, **100 GB of traffic/month**, 1M requests, custom domain supported. GitHub Pages remains the default for needing no configuration at all; note for the future: a **persistent WebSocket (Connect) does not run** on Vercel's serverless — in that phase, evaluate Render/Railway/Fly or a VPS.

---

## Phase 1 — the Roku channel (new)

The **BrightScript + SceneGraph channel** that recreates the Deep Space Home on the TV, with the last few days of research applied (art sizes measured from the official sample, FHD safe zones, the `onKeyEvent` protocol, Task + `roUrlTransfer` off the render thread):

- **Deep Space Home**: nebula wallpaper (same palette as the prototype), greeting by time of day, clock (24h PT / 12h EN), network card, **rail of 4 modules** with a cyan focus ring + scale, detail panel and hintbar — everything ≥ 24px and inside the action-safe area.
- **Hub v0 feed with automatic updates**: the channel fetches `feeds/modules.json` from Pages, **validates everything** (id whitelist, size limits, types — fail-closed) and falls back to an embedded **offline fallback** if the network fails. **It updates itself**: it re-checks the feed every 15 min while the channel is open (or press **OK in Settings** to force it) — if `meta.version` went up, it re-renders the rail and shows a "Content updated" toast, **without reinstalling anything** (ADR-0006: content is OTA; code changes with `npm run deploy`, in place; in the future Store, Roku distributes it automatically).
- **PT/EN language** switched with the `*` (options) key and persisted in the TV registry.
- **Verification**: rung 1 (`bsc` compiles with zero errors) and rung 3-lite (feed contract: 29/29 hostile fixtures, including the meta) — **rung 4/5 (smoke test on the AOC 43S5155) is the next step**, full guide in `docs/fase1-tv.md`.

```bash
cd roku
npm install          # brighterscript 0.73.8 + roku-deploy 3.18.4 (pinned)
npm run compile      # bsc — zero errors
npm test             # feed contract (29 fixtures + published JSON)
cd src && zip -r ../galaxyos-channel.zip manifest source components images   # sideload zip
```

To generate the sideload zip (v0.2, with the content updater), run the `zip` command above — the file is not versioned in the repo.

---

## The Roku-adapted skills

| Original skill | Roku version | What actually changed |
|---|---|---|
| `projects` | `skills/roku-projects` | Intake with Roku questions (sideload vs Store, device tier, 512 MB); boring default stack (BrightScript + SceneGraph + BrighterScript); **smoke test on the real TV** (compile → sideload → open → clean logs on `telnet :8085`); `brain/device-info.md` as hardware memory; certification gate |
| `design` | `skills/roku-design` | Contract for **10-foot UI**: focus is the cursor, minimum 24px at 1080p, TV bans (hover, dense grids, monitor contrast, overscan), TV macrostructure families, 7-axis gates recalibrated and the **sofa test** as the final assertion |
| `security` | `skills/roku-security` | Trust triangle (channel–Hub–companion); top 10 of the ecosystem (Hub as open proxy/SSRF, weak pairing, secrets in the extractable package, feed as hostile input); hard rule: **the channel never emits ECP** (Static Analysis blocks publication) |
| `theskill/craftsmanship` | `skills/roku-craft` | Verification ladder instead of pure TDD (compile → unit → feed contract → smoke on TV → adversarial sofa session); BrightScript slop taxonomy (observer rot, thread abuse, focus after async...); SceneGraph review checklist and memory budget |

To use them as skills in an agent (Claude Code, GLM, Cursor): copy each `skills/roku-*` folder into your host's skills directory. They also work as a written convention for the repo — the gates and contracts hold even when read directly.

---

## Research verified (docs/research-roku.md)

What the research in official sources has already locked in as decisions:

- **RSG 2.0 (TypeScript, MIT) is real** — public beta **2026-10-29**, but RSG 2.0 apps cannot go to the Store yet. Decision: start in BrightScript + SceneGraph and evaluate the beta in 5 days before any bet.
- **Publishing is free** (free dev account); certification requires testing on multiple devices, non-deprecated APIs and Store assets.
- **ECP changed**: apps **cannot emit ECP** from inside the channel (automatic publication block) → the phone-as-remote for Connect will go through the **Hub** (WebSocket + pairing), never through internal ECP.
- No WebView in the SDK → **Web Hub via adapters** (JSON → native UI), the Netflix/Twitch model.
- Closed package → Games with **games as data** (JSON manifests interpreted by a generic engine).

## Roadmap

- **Phase 1** — ✅ scaffold of the channel (Home, Hub v0 feed, PT/EN) · ✅ OTA content updater (channel v0.2, ADR-0006) · ⬜ smoke test on the TV: **`docs/fase1-tv.md`**.
- **Phase 2** — GalaxyOS Hub: minimal API (Vercel) + Games module (virtualized RowList, games as data).
- **Phase 3** — Web Hub: JSON adapters → native UI.
- **Phase 4** — Connect: pairing through the Hub (WebSocket — dedicated host), **Linux Mint XFCE** companion (systemd + headless Chromium).
- **2026-10-29** — evaluate the **RSG 2.0** beta (queue #1 of the research).

## Structure

```
galaxyos/
├── .github/workflows/pages.yml   # deploys the prototype + feeds to GitHub Pages
├── prototype/                    # web test version (no build) + feeds/
│   ├── index.html
│   ├── css/style.css
│   ├── js/app.js
│   └── feeds/modules.json        # channel feed (Hub v0)
├── roku/                         # Phase 1 — the real channel
│   ├── src/
│   │   ├── manifest              # ui_resolutions=fhd, official art
│   │   ├── source/               # Main.brs · config.brs · feed-validate.brs
│   │   ├── components/           # HomeScene · ModuleTile · FeedTask
│   │   └── images/               # nebula, splash screens and posters (measured specs)
│   ├── tests/feed-contract.js    # feed contract (hostile fixtures)
│   ├── package.json · bsconfig.json
├── brain/                        # memory: context · device-info · tasks · decisions/
├── skills/                       # roku-projects · roku-design · roku-security · roku-craft
└── docs/
    ├── research-roku.md          # verified facts + queue (now with §8 Phase 1)
    ├── research/fase1-notes.md   # collection notes (axes + ledger)
    ├── fase1-tv.md               # sideload and smoke-test guide on the AOC 43S5155
    └── screenshots/              # validated states of the prototype
```
