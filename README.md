# Vocab

A web reimplementation of [ch-jensen/Vocab](https://github.com/ch-jensen/Vocab),
Christian Canu Højgaard's spaced-repetition trainer for Biblical **Hebrew,
Aramaic & Greek** vocabulary. Words are pulled just-in-time from a word API; the
spaced-repetition logic, scoring, and gloss customisation run in the browser.

## Layout

| Path        | What                                                                       |
| ----------- | -------------------------------------------------------------------------- |
| `web/`      | The app — Vite + React + TypeScript SPA. **Start here** (`web/README.md`).  |
| `example/`  | Upstream original Python/Jupyter app, kept locally as reference (git-ignored). |

## Quick start

```bash
cd web
pnpm install
cp .env.example .env      # set VITE_API_URL to the word service
pnpm dev                  # http://localhost:5173
```

## Deploy (Netlify)

`netlify.toml` at the repo root configures everything — just connect the repo in
Netlify and deploy. It sets:

- **Base directory:** `web`  ·  **Build command:** `pnpm build`  ·  **Publish:** `web/dist`
- **Node:** 20  ·  **pnpm:** auto (from `packageManager` in `web/package.json`)
- **`VITE_API_URL`** baked in (override in *Site settings → Environment variables*)

If you wire it up through the Netlify UI instead of the toml, use those same
values (in the UI the publish directory is entered relative to the repo root, so
`web/dist`).

The API at `shoresh.up.qombi.com` sends `Access-Control-Allow-Origin: *`, so the
deployed site calls it directly — no proxy needed.

## Credits & licence

Algorithm and concept: Christian Canu Højgaard (ch-jensen/Vocab).

Word data comes from the shoresh word API of
[bcv-commons/geza](https://github.com/bcv-commons/geza) (`shoresh/words_macula.py`),
which is built on MACULA. Per geza's README, the deployed service has read no
non-commercial data since 2026-10-10. Sources:

- **MACULA Hebrew** ([Clear-Bible/macula-hebrew](https://github.com/Clear-Bible/macula-hebrew)), CC BY 4.0:
  Biblica, Inc. / Clear Bible; Westminster Hebrew Syntax © Groves Center (CC BY 4.0);
  OpenScriptures Hebrew Bible morphology (CC BY 4.0); Westminster Leningrad Codex text (public domain).
- **MACULA Greek** ([Clear-Bible/macula-greek](https://github.com/Clear-Bible/macula-greek)), CC BY 4.0:
  Clear Bible (Nestle 1904 text: public domain).
- English glosses also draw on BibleOL lexeme glosses (MIT, © 2015 Ezer IT Consulting) and the
  STEPBible Translators Brief lexicons TBESH/TBESG (CC BY 4.0, Tyndale House, STEPBible.org).

The full, current source list for each route is served by the API itself:
`GET /licenses?path=/words`. Keep these attributions intact.
