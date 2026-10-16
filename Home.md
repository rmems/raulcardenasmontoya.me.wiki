![banner](images/banner.jpg)

# shipoftheseus.dev — Wiki

Personal website for **shipoftheseus.dev**: a static Astro + TypeScript portfolio for AI/ML systems engineering (`package.json` name `shipoftheseus-dev`, version `0.1.0`). It ships live, deterministic Rust/WASM neuromorphic demos backed by the in-repo crate `crates/neuromorphic-adapter`. The site is local-only until explicitly approved for deployment, and the repo has no deployment workflow (see `README.md` in the main repo).

## Pages

- [[Getting-Started]] — local dev quickstart: requirements, dev server, scripts, full validation and coverage setup, where content lives.
- [[Architecture]] — routes, the Rust/WASM adapter and its contracts, the two browser build profiles, the live demo pipeline with its telemetry panel and adaptive quality, Labs (NIR and reward-modulated learning), the `/protocol/` viewer, native evidence, and CI.

## Routes at a glance

`src/pages/`: `/` (homepage live demo), `/work/`, `/projects/`, `/evidence/`, `/labs/`, `/labs/nir/`, `/labs/plasticity/`, `/protocol/`, `/about/`, `/notes/` (+ `/notes/<slug>/`), `/resume/`, `/contact/`, and `404`. Header navigation comes from `src/data/site.ts`: Work, Evidence, Labs, About, Notes, Résumé (only when `resumePath` is set; it is `null` today), Contact.

## What changed on 2026-10-16

- **New lab, `/labs/plasticity/`** (#50, RM-1654). A live Rust/WASM reward-modulated learning session: `limbic-critic` maps Reward/Penalty clicks to neuromodulators and `plasticity-lab` steps a two-neuron `neuromod` network with reward-modulated STDP. See [Architecture: reward-modulated learning](Architecture#labs-reward-modulated-learning-labsplasticity).
- **Performance budgets and adaptive quality** (#49, RM-1646). `docs/architecture/performance-budgets.md` sets simulation and rendering budgets, and `src/runtime/adaptive-quality.ts` lowers presentation work (never the simulation) under frame-time pressure. The homepage demo also has a closed-by-default live telemetry panel. See [Architecture: live telemetry panel](Architecture#live-telemetry-panel) and [Architecture: performance budgets](Architecture#performance-budgets-and-adaptive-quality).

_Last refreshed by Wiki Keeper (Grok Bot) against `main` @ `5662668` (2026-10-16)._
