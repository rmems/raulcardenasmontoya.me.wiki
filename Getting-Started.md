# Getting Started

How to run the portfolio locally. Everything below is taken from the repo's `README.md`, `AGENTS.md`, `package.json`, and `.github/workflows/quality.yml` at `main` @ `300a53a` (toolchain updated for #62 @ `5c241df`; CI job layout updated for #70 @ `8e343f3`).

## Requirements

- Node.js `^20.19.0` or `>=22.12.0` (per `engines` in `package.json`). CI uses **22.12.0**.
- For the full gate (below): Rust **1.99.0** with the `wasm32-unknown-unknown` target plus `rustfmt` and `clippy` (pinned in `crates/neuromorphic-adapter/rust-toolchain.toml`), `wasm-bindgen-cli` **0.2.126**, and a local Chrome/Chromium.

## Dev server

```bash
npm ci          # or npm install; the lockfile is committed
npm run dev
```

Open the local URL Astro prints (normally `http://localhost:4321`).

## Useful scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Astro dev server |
| `npm run build` | production build (`output: 'static'`, site `https://raulcardenasmontoya.me` per `astro.config.mjs`, plus `sitemap-index.xml` from `@astrojs/sitemap`) |
| `npm run preview` | preview the production build |
| `npm run lint` | `eslint .` |
| `npm run typecheck` | `astro check` |
| `npm test` | `node --test test/**/*.test.mjs` |
| `npm run test:coverage` | the same tests under `c8` |
| `npm run test:coverage:rust` | `cargo +1.99.0 llvm-cov --all-targets --all-features --locked` on the adapter → `coverage/rust.lcov` |
| `npm run coverage` | Rust coverage, then Node coverage (output in `coverage/`) |
| `npm run validate:rust` | `cargo +1.99.0` fmt check, clippy (`-D warnings`), test, and `wasm32-unknown-unknown` check — clippy/test/check run twice, default features and `--all-features` — then `scripts/verify-browser-dependencies.mjs` |
| `npm run test:wasm-adapter` | `scripts/verify-neuromorphic-wasm.mjs` (Node WASM smoke against the golden traces) |
| `npm run test:wasm-browser` | `scripts/verify-neuromorphic-browser.mjs` (headless Chrome smoke) |
| `npm run build:wasm-web` | rebuild **both** committed browser packages (`default` and `labs` profiles from `scripts/wasm-profiles.mjs`) |
| `npm run build:brand` | regenerate `public/favicon.svg`, `public/favicon-32.png`, `public/apple-touch-icon.png`, and the social card from `src/brand/mark-source.mjs` (#111) |
| `npm run test:wasm-web-pkg` | rebuild both profiles into a temp dir and fail on drift (`build-neuromorphic-web.mjs --check`) |
| `npm run perf:stages` | release build of the adapter's `stage_bench` example: native per-stage and synthetic-scaling timings (manual, machine-dependent, never in CI) |
| `npm run perf:boundary` | `scripts/perf/measure-node.mjs`: WASM to JS snapshot-transfer timing in Node against the committed package; `--contract` selects 6 (default, the live contract) or 5 to compare, and the report includes bytes per snapshot (#100) (manual) |
| `npm run perf:browser` | `scripts/perf/measure-browser.mjs`: live-page, boundary, and render-stress measurements in Chrome (manual) |
| `npm run test:layout` | `scripts/verify-layout.mjs`: serves `dist/` and loads every built page in headless Chrome at 320–1024 px with 100% and 200% text; fails on horizontal scroll or if the homepage requests the labs WASM package (needs a build and `BROWSER_BIN`) |
| `npm run validate` | full gate: `test`, `lint`, `typecheck`, `build`, `validate:rust`, `test:wasm-adapter`, `test:wasm-web-pkg`, `test:wasm-browser`, `test:layout` |

## Full validation

```bash
WASM_BINDGEN_BIN="$(command -v wasm-bindgen)" BROWSER_BIN="$(command -v google-chrome)" npm run validate
```

Both variables must be absolute executable paths. Install the bindgen CLI with `cargo install wasm-bindgen-cli --version 0.2.126 --locked`.

Pull requests and pushes to `main` run the **Quality** workflow (`.github/workflows/quality.yml`), which provisions the same toolchain and runs `npm run validate`, with a `coverage report and uploads` job (Codecov + Qlty; see `docs/coverage-and-quality.md`) running in parallel on same-repo refs since #70 (`8e343f3`). In Quality, `wasm-bindgen` 0.2.126 now comes prebuilt from `taiki-e/install-action`; the Deploy workflow still uses `cargo install`. Pushes to `main` also run the **Deploy** workflow (see below).

## Regenerating generated assets

Never hand-edit these; the drift checks fail if they don't match the generators.

- Browser WASM packages (`public/wasm/neuromorphic-adapter/`, `public/wasm/neuromorphic-adapter-labs/`): `WASM_BINDGEN_BIN="$(command -v wasm-bindgen)" npm run build:wasm-web`.
- Golden replay traces, NIR example, protocol fixtures, and the `/labs/plasticity/` scripted session (`src/data/plasticity/scripted-session.v1.json`, from `tests/plasticity_session.rs`): the `cargo test … -- --ignored --exact` commands listed in `crates/neuromorphic-adapter/README.md` (see [[Architecture]]).

## Editing content

- Site identity (title **AI Engineer**), profile links (GitHub, LinkedIn, Hugging Face, X, crates.io; #82 dropped Cursor, Instagram, and Threads), public `email`, and `resumePath` (`/resume.pdf`): `src/data/site.ts` (#66)
- Brand mark, favicons, Apple touch icon, and social card: edit `src/brand/mark-source.mjs` (the only source of the mark) and run `npm run build:brand`; never hand-edit the exports, because `npm test` fails on drift (#111)
- `/work/` briefs: `src/data/projects.ts` (`/projects/` redirects to `/work/` since #82)
- Labs index entries: `src/data/labs.ts`
- Markdown notes: `src/content/notes/` (collection defined in `src/content.config.ts`; `draft` defaults to true, and three notes have been published since #98)
- `/artifacts/` data: rerun `node scripts/build-hf-snapshot.mjs` to refresh the Hugging Face snapshot (set `SKIP_HF_FETCH=1` to build from the snapshot offline), and add upstream PRs to `src/data/artifacts/upstream-prs.json` only after re-verifying they are merged (#86)
- Recorded CUDA/FPGA evidence: `src/content/native-evidence/` (currently empty apart from its README)
- Publishing notes and domain policy: `CONTENT.md`
- Architecture docs: `docs/architecture/browser-runtime.md` (ADR-0001), `docs/architecture/native-evidence.md` (ADR-0002), `docs/architecture/performance-budgets.md` (budgets, measurements, and how to reproduce them), `docs/coverage-and-quality.md`
- Agent guidance: `AGENTS.md`

## Deployment (GitHub Pages)

Since #63 (`b264565`, RM-2264), `.github/workflows/deploy.yml` runs on every push to `main` (and on manual dispatch, which deploys only from `main`). Its `build` job provisions the same toolchain as Quality (Rust 1.99.0 with `wasm32-unknown-unknown`, Node 22.12.0, `wasm-bindgen-cli` 0.2.126 via `cargo install`, stable Chrome), runs `npm ci --ignore-scripts`, `npm run validate`, and `npm run build`, then uploads `dist` with `actions/upload-pages-artifact`. The `deploy` job publishes it with `actions/deploy-pages` (`pages: write`, `id-token: write`, `github-pages` environment; concurrency group `pages`). `npm run build` alone needs only Node 20.19+ or 22.12+, because the browser WASM packages are committed under `public/wasm/`.

`public/CNAME` contains `raulcardenasmontoya.me`, and since #69 (`8cbf420`) `astro.config.mjs` sets `site: 'https://raulcardenasmontoya.me'` (#65 had briefly used the unregistered `.dev`). One-time repository settings (from `README.md`): Settings → Pages → Source **GitHub Actions**; Custom domain `raulcardenasmontoya.me` (saving it there is required, since `public/CNAME` alone does not set it for Actions publishing); turn on **Enforce HTTPS** once DNS resolves and the certificate is issued.

Per `CONTENT.md`, the registrar and DNS are Namecheap; `shipoftheseus.dev` stays on Cloudflare and may 301 to the new domain from the apex and `www` only. Do **not** touch `hooks.shipoftheseus.dev`: it is the active GitHub-webhook Cloudflare Tunnel endpoint and is out of scope for this site.
