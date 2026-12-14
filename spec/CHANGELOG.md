# Changelog

All notable changes to the Future Jobs in the AI Age workspace. The app version is in `package.json` and reported by `/healthz`.

## 0.6.0 · 📄 Export PDF on every page

- **📄 Export PDF (MASTER_SPEC §5.1):** a button in the top bar of every page opens the print dialog → Save as PDF. A light, ink-friendly print theme; menus, the side menu, the readiness strip, 💬 dock, 🔔 bell and fixed overlays are hidden; scroll panes (the `/questions` columns) print in full; the file is named `<page> · <date>`. Cmd/Ctrl+P gives the same result.

## 0.5.0 · 😀 Emojis page and a five-category 💸 Cost ledger

- **😀 Emojis (`/emojis`, `/api/emojis`, MASTER_SPEC §16.2):** new ✍️ Plan & Script page after 🎨 Design: an emoji dictionary (one concept = one emoji, autosaved, click to copy, markdown), every emoji used in the animation plan, script and menu, and a consistency check (one emoji many words, one word many emojis, dictionary mismatches, shared menu emojis, on-screen strings without an emoji).
- **💸 Cost rebuilt (`/cost`, `/api/cost`, MASTER_SPEC §18.1):** 📣 ad cost (live from `/ads`), ⏳ time cost (hours × rate), 🎨 AI generation cost, 🤖 AI usage cost (subscriptions: price × months × share) and 🏗️ infrastructure cost, with KPI cards, a share bar, estimate vs actual, GBP→USD and a markdown export. Replaces the static ledger left over from the template.

## 0.4.0 · 🔎 Research menu, left side menu and ❔ Questions

- **🔎 Research top menu:** Research, ❔ Questions, Framework, Competitor and Script inspiration moved out of ✍️ Plan & Script into their own group.
- **Left side menu on every page:** the same groups as a collapsible vertical menu (☰ or `\`, per-group folding, remembered in the browser, open by default on wide screens). The 💬 dock and the bell toast sit beside it; the focus view and print hide it.
- **❔ Questions (`/questions`, `/api/questions`, MASTER_SPEC §16.1):** three columns: ask questions about the current script (starters generated from it, open/answered/parked, 🤖 AI prompt, markdown) · infographics (timeline, pace vs 150 wpm, words, question heat strip, honesty tags, research numbers linked to scenes) · the script itself with ❔ Ask per scene.
- Fix: `/api/retro` learnings without an id got the id `undefined`.

## 0.3.0 · 📣 YouTube ads, ad runbook and 🔁 Retro

- **Ported from claude-duet `8738a5f`…`df256ff` (kit v0.67–v0.69.2):** `/ads` (plan, estimate, setup steps, spend guard, results), the shared 📣 readiness card (`public/assets/ads-status.js`, `/api/ads/status`, `/api/ads/prereqs`) on `/ads` and `/prerequisites`, the 🚀 launch log (`public/data/ads-launch.json`), wide currency clamps and `spec/ads/GOOGLE_PASSKEYS.md`. Seeded for this video: campaign `future-jobs-ai-age · min-spend`, £3.90 GBP cap (≈$5), 6 days, career/AI keywords, new in-feed copy; video link `[CONFIRM]` until published.
- **📘 Ad runbook (`spec/ads/RUNBOOK.md`, page `/ads-runbook`):** Phase 0 make the ad (asset, thumbnail, copy, AI label, honesty) → 1 before you start → 2 build in Google Ads through Claude in Chrome → 3 while it runs → 4 after the end date → retro, with the first launch's lessons (GBP account, link from the channel side, create segments first). Every step has a launch-day tick.
- **🔁 Retro (`/retro`, `/api/retro`, MASTER_SPEC §6.3):** performance vs the Why goals (50× multiple, paid vs organic retention, ad cost per view, community), 11 guided questions, tagged learnings, verdict, markdown + AI-analysis prompt.
- 🚀 Publish menu: YouTube Ads · Ad runbook · Retro. Workflow publish stage: `ads` and `retro` tasks.

## 0.2.2 · Focus totals and page links

- Focus view ends with words, expected length (150 wpm, with 170/130 range), planned runtime and longest scene, plus the 💻 local and 🌐 Fly.io links.
- Every page footer shows the 🌐 Fly.io link to the same page (`nav.js` `.foot-link`).

## 0.2.1 · Focus view documented in the spec

- `spec/MASTER_SPEC.md` §20 (new): the `/script?view=focus` pattern: content, look, isolation filter that keeps feedback.js, select-to-annotate opt-in, Kokoro read, keys, done check, reuse. Feature-index row and §5 menu line added.
- `spec/REUSABLE_PATTERNS.md` §4 and the skill's step 7 mention the focus view.

## 0.1.x · Script focus view

- `/script?view=focus`: black-and-white script only (latest version, scene headings + voiceover, optional on-screen text, print, Esc to exit), linked from the editor toolbar and the screenplay view.
- Headings forced to pure black; highlight-to-annotate and the 💬 dock kept (the focus filter whitelists `duetFb*`, `#focus` opts in with `data-feedback`, scenes tag `data-fb-section`).

## 0.2.0 · Kokoro read buttons in the focus view

- `/script?view=focus` gets a 🔊 Read button per scene and 🔊 Read all / ⏹ Stop in the top bar (local Kokoro through `KokoroCtl`). The scene being read is outlined and scrolled into view; buttons are hidden when printing.

## 0.1.0 · Created from the video kit (kit v0.66.0)

- Workspace generated with `node spec/templates/templates.mjs new`.
