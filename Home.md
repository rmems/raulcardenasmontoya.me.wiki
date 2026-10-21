![banner](images/banner.jpg)

# raulcardenasmontoya.dev — Wiki

Personal website for **raulcardenasmontoya.dev** (repo `rmems/raulcardenasmontoya.dev`, formerly `shipoftheseus.dev`): a static Astro + TypeScript portfolio for AI/ML systems engineering (`package.json` name `shipoftheseus-dev`, version `0.1.0`). It ships live, deterministic Rust/WASM neuromorphic demos backed by the in-repo crate `crates/neuromorphic-adapter`. It deploys to GitHub Pages at `raulcardenasmontoya.dev` from `main` through the **Deploy** workflow (`.github/workflows/deploy.yml`, #63), and `astro.config.mjs` sets `site` to that canonical domain (#65). See [Getting Started: deployment](Getting-Started#deployment-github-pages).

## Pages

- [[Getting-Started]] — local dev quickstart: requirements, dev server, scripts, full validation and coverage setup, where content lives.
- [[Architecture]] — routes, the Rust/WASM adapter and its contracts, the two browser build profiles, the homepage hero, the live demo pipeline with its telemetry panel and adaptive quality, Labs (NIR and reward-modulated learning), the `/protocol/` viewer, native evidence, and CI.

## Routes at a glance

`src/pages/`: `/` (homepage, with the live demo as its hero), `/work/`, `/projects/`, `/evidence/`, `/labs/`, `/labs/nir/`, `/labs/plasticity/`, `/protocol/`, `/about/`, `/notes/` (+ `/notes/<slug>/`), `/resume/`, `/contact/`, and `404`. Header navigation comes from `src/data/site.ts`: Work, Evidence, Labs, About, Notes, Résumé (only when `resumePath` is set; it is `null` today), Contact.

## What changed on 2026-10-21

- **GitHub Pages deployment** (#63, `b264565`, RM-2264). New `.github/workflows/deploy.yml` validates, builds, and publishes `dist` to GitHub Pages on pushes to `main`; `public/CNAME` pins `raulcardenasmontoya.dev`. See [Getting Started: deployment](Getting-Started#deployment-github-pages).
- **Canonical domain is `raulcardenasmontoya.dev`** (#65, `4f86fad`, RM-2265). `astro.config.mjs` `site` changed from `https://shipoftheseus.dev`, so canonical tags and `og:url` use the new domain; a test asserts it.

## What changed on 2026-10-16

- **Live demo moved into the homepage hero** (#51, RM-1649). The page opens on a static SVG drawing of the same topology the Rust/WASM runtime then animates, with a pinned crate trail and a new headless-Chrome layout check in `npm run validate`. #52 fixed pointer tracking for queued packets. See [Architecture: homepage hero](Architecture#homepage-hero-51).
- **New lab, `/labs/plasticity/`** (#50, RM-1654). A live Rust/WASM reward-modulated learning session: `limbic-critic` maps Reward/Penalty clicks to neuromodulators and `plasticity-lab` steps a two-neuron `neuromod` network with reward-modulated STDP. See [Architecture: reward-modulated learning](Architecture#labs-reward-modulated-learning-labsplasticity).
- **Performance budgets and adaptive quality** (#49, RM-1646). `docs/architecture/performance-budgets.md` sets simulation and rendering budgets, and `src/runtime/adaptive-quality.ts` lowers presentation work (never the simulation) under frame-time pressure. The homepage demo also has a closed-by-default live telemetry panel. See [Architecture: live telemetry panel](Architecture#live-telemetry-panel) and [Architecture: performance budgets](Architecture#performance-budgets-and-adaptive-quality).

_Last refreshed by Wiki Keeper (Grok Bot) against `main` @ `4f86fad` (2026-10-21)._
