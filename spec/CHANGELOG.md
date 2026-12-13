# Changelog

All notable changes to the Future Jobs in the AI Age workspace. The app version is in `package.json` and reported by `/healthz`.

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
