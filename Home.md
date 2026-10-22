![banner](images/banner.jpg)

# raulcardenasmontoya.me — Wiki

Personal website for **raulcardenasmontoya.me** (repo `rmems/raulcardenasmontoya.me`, renamed on 2026-10-21 from `raulcardenasmontoya.dev`, which was itself formerly `shipoftheseus.dev`): a static Astro + TypeScript portfolio for AI/ML systems engineering (`package.json` name `raulcardenasmontoya.me`, version `0.1.0`, since `501bc6f`). It ships live, deterministic Rust/WASM neuromorphic demos backed by the in-repo crate `crates/neuromorphic-adapter`. It deploys to GitHub Pages at `raulcardenasmontoya.me` from `main` through the **Deploy** workflow (`.github/workflows/deploy.yml`, #63), and `astro.config.mjs` sets `site` to that canonical domain (#69). See [Getting Started: deployment](Getting-Started#deployment-github-pages).

## Pages

- [[Getting-Started]] — local dev quickstart: requirements, dev server, scripts, full validation and coverage setup, where content lives.
- [[Architecture]] — routes, the Rust/WASM adapter and its contracts, the two browser build profiles, the homepage hero, the live demo pipeline with its telemetry panel and adaptive quality, Labs (NIR and reward-modulated learning), the `/protocol/` viewer, native evidence, and CI.

## Routes at a glance

`src/pages/`: `/` (homepage, with the live demo as its hero), `/work/`, `/evidence/`, `/labs/`, `/labs/nir/`, `/labs/plasticity/`, `/protocol/`, `/about/`, `/notes/` (+ `/notes/<slug>/`), `/resume/`, `/contact/`, and `404`. `/projects/` was folded into `/work/` and now redirects there through `astro.config.mjs` `redirects` (#82, `e1559e9`). Header navigation comes from `src/data/site.ts`: Work, Evidence, Labs, About, Notes, Résumé (links straight to `/resume.pdf`), Contact. Since #82, `SiteHeader.astro` hides Evidence until the native-evidence catalog has a published artifact and Notes until there's a non-draft note; both pages still build and stay in the sitemap.

## What changed on 2026-10-21

- **Repo renamed to `rmems/raulcardenasmontoya.me`** (`501bc6f`). README title, `package.json` name and `repository` URL, AGENTS.md, `.cursor/environment.json`, `.coderabbit.yaml`, `.agents/setup`, and the coverage doc now use the new slug. The domain, CNAME, and Deploy workflow are unchanged.
- **Homepage leads with Raul Cardenas Montoya** (#82, `e1559e9`). `site.name` is now `Raul Cardenas Montoya` (it was `Ship of Theseus`), so the header brand and footer show the name; the header's right-hand link is Email instead of GitHub, and the footer links email, GitHub, and the résumé PDF. The hero is rewritten from résumé facts, with buttons for the résumé PDF, email, GitHub, and selected work, and the demo gets a plain caption. Evidence and Notes are hidden from the nav until they have published entries, and `/projects/` redirects to `/work/`.
- **First-person About and per-page meta descriptions** (#83, `8fddac8`). `/about/` is rewritten in first person, and `/`, `/about/`, `/contact/`, and `/resume/` get their own descriptions; `test/site-contract.test.mjs` checks them.
- **GitHub Pages deployment** (#63, `b264565`, RM-2264). New `.github/workflows/deploy.yml` validates, builds, and publishes `dist` to GitHub Pages on pushes to `main`; `public/CNAME` pins the custom domain. See [Getting Started: deployment](Getting-Started#deployment-github-pages).
- **Canonical domain is `raulcardenasmontoya.me`** (#69, `8cbf420`, RM-2264). #65 (`4f86fad`) had first moved `site` from `https://shipoftheseus.dev` to `.dev`, but `.dev` is unregistered, so #69 switched `public/CNAME`, `astro.config.mjs` `site`, the robots.txt `Sitemap:` line, the social card, the docs, and the contract test to `.me`. The repository name is unchanged.
- **Sitemap and social card** (#64, `59e3be0`, RM-2270). `@astrojs/sitemap` is now an integration, `public/robots.txt` has a `Sitemap: https://raulcardenasmontoya.me/sitemap-index.xml` line, and `scripts/build-social-card.mjs` regenerates the 1200x630 `public/assets/social-card.png`. See [Architecture: metadata](Architecture#metadata-sitemap-and-social-card).
- **Repo URLs and CI layout** (#84 `82fa326`, #70 `8e343f3`, RM-2278). #84 pointed `PORTFOLIO_REPOSITORY_URL` and the Codecov link at the repo (then `rmems/raulcardenasmontoya.dev`; `501bc6f` moved them to `rmems/raulcardenasmontoya.me`), and rewrote AGENTS.md to say the site deploys to GitHub Pages and that `src/data/site.ts` holds the public identity. #70 made the Quality `coverage report and uploads` job run in parallel with `validate` and installs a prebuilt `wasm-bindgen`. See [Architecture: CI and quality](Architecture#ci-and-quality).
- **Identity and contact** (#66, `78388a0`, RM-2266). `src/data/site.ts` now sets title **AI Engineer**, a public `email`, `resumePath: '/resume.pdf'` (with `public/resume.pdf` checked in), and X and crates.io profile links shown on `/contact/` (#82 later dropped the Cursor, Instagram, and Threads links and updated the LinkedIn URL). Page titles are name-first, and `BaseLayout.astro` emits a schema.org `Person` JSON-LD block.

## What changed on 2026-10-16

- **Live demo moved into the homepage hero** (#51, RM-1649). The page opens on a static SVG drawing of the same topology the Rust/WASM runtime then animates, with a pinned crate trail and a new headless-Chrome layout check in `npm run validate`. #52 fixed pointer tracking for queued packets. See [Architecture: homepage hero](Architecture#homepage-hero-51).
- **New lab, `/labs/plasticity/`** (#50, RM-1654). A live Rust/WASM reward-modulated learning session: `limbic-critic` maps Reward/Penalty clicks to neuromodulators and `plasticity-lab` steps a two-neuron `neuromod` network with reward-modulated STDP. See [Architecture: reward-modulated learning](Architecture#labs-reward-modulated-learning-labsplasticity).
- **Performance budgets and adaptive quality** (#49, RM-1646). `docs/architecture/performance-budgets.md` sets simulation and rendering budgets, and `src/runtime/adaptive-quality.ts` lowers presentation work (never the simulation) under frame-time pressure. The homepage demo also has a closed-by-default live telemetry panel. See [Architecture: live telemetry panel](Architecture#live-telemetry-panel) and [Architecture: performance budgets](Architecture#performance-budgets-and-adaptive-quality).

_Last refreshed by Wiki Keeper (Grok Bot) against `main` @ `501bc6f` (2026-10-21)._
