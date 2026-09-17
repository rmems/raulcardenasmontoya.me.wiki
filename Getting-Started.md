# Getting Started

How to run the portfolio locally. Everything below is taken from the repo's `README.md` and `package.json`.

## Requirements

- Node.js `^20.19.0` or `>=22.12.0` (per `engines` in `package.json`).

## Dev server

```bash
npm install
npm run dev
```

Open the local URL Astro prints (normally `http://localhost:4321`).

## Useful scripts

- `npm run dev` — start the Astro dev server
- `npm run build` — production build (`output: 'static'`, site `https://shipoftheseus.dev` per `astro.config.mjs`)
- `npm run preview` — preview the production build
- `npm run lint` — eslint
- `npm run typecheck` — `astro check`
- `npm run test` — `node --test test/**/*.test.mjs`
- `npm run validate` — full validation: tests, lint, typecheck, build, locked Rust/WASM adapter checks (`validate:rust`), and the WASM adapter/browser smoke checks

## Full validation prerequisites

`npm run validate` needs more than Node. Per the README:

1. Install Rust **1.98.1** with the `wasm32-unknown-unknown` target.
2. Install **wasm-bindgen-cli 0.2.126**.
3. Have a local Chrome or Chromium executable available.
4. Supply absolute executable paths for the browser smoke check:

```bash
WASM_BINDGEN_BIN="$(command -v wasm-bindgen)" BROWSER_BIN="$(command -v google-chrome)" npm run validate
```

Pull requests provision these dependencies and run the same command in CI (`.github/workflows/quality.yml`); no deployment workflow is included.

## Editing content

- Site identity, social URL placeholders, email placeholder, résumé path: `src/data/site.ts`
- Project cards and work-page briefs: `src/data/projects.ts`
- Markdown notes: `src/content/notes/`
- Publishing checklist: `CONTENT.md` (e.g. set a public contact email, place résumé at `public/resume.pdf`)
- Architecture docs: `docs/architecture/browser-runtime.md`, `docs/architecture/native-evidence.md`
- Rust/WASM adapter crate: `crates/neuromorphic-adapter`

## Deployment (only when explicitly approved)

Cloudflare Pages with build command `npm run build`, build output directory `dist`, and Node.js 20.19+ or 22.12+. Point only `shipoftheseus.dev` (and optionally `www.shipoftheseus.dev`) at the Pages project. Do **not** touch `hooks.shipoftheseus.dev` — it is a separately active GitHub-webhook Cloudflare Tunnel endpoint, out of scope for this site. No domain or deployment configuration is committed; those are explicit release actions.

## TBD

- Nothing unresolved here — this page mirrors `README.md` and `package.json` as of the 2026-09-16 checkout. If the README changes, update this page to match.
