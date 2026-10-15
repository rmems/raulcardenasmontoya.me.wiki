![banner](images/banner.jpg)

# shipoftheseus.dev — Wiki

Personal website for **shipoftheseus.dev**: a static Astro + TypeScript portfolio for AI/ML systems engineering (`package.json` name `shipoftheseus-dev`, version `0.1.0`). It ships live, deterministic Rust/WASM neuromorphic demos backed by the in-repo crate `crates/neuromorphic-adapter`. The site is local-only until explicitly approved for deployment, and the repo has no deployment workflow (see `README.md` in the main repo).

## Pages

- [[Getting-Started]] — local dev quickstart: requirements, dev server, scripts, full validation and coverage setup, where content lives.
- [[Architecture]] — routes, the Rust/WASM adapter and its contracts, the two browser build profiles, the live demo pipeline, Labs (NIR), the `/protocol/` viewer, native evidence, and CI.

## Routes at a glance

`src/pages/`: `/` (homepage live demo), `/work/`, `/projects/`, `/evidence/`, `/labs/`, `/labs/nir/`, `/protocol/`, `/about/`, `/notes/` (+ `/notes/<slug>/`), `/resume/`, `/contact/`, and `404`. Header navigation comes from `src/data/site.ts`: Work, Evidence, Labs, About, Notes, Résumé (only when `resumePath` is set; it is `null` today), Contact.

_Last refreshed against `main` @ `63ce98c` (2026-10-10)._
