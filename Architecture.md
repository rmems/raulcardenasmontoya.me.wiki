# Architecture

Written from the code at `main` @ `63ce98c`. The authoritative design records live in the repo: `docs/architecture/browser-runtime.md` (ADR-0001) and `docs/architecture/native-evidence.md` (ADR-0002).

## Shape of the site

- **Astro, static output.** `astro.config.mjs` sets `site: 'https://shipoftheseus.dev'` and `output: 'static'`. Every page renders useful static HTML first; interactive surfaces are progressive-enhancement islands loaded from `<script>` blocks (no framework hydration).
- **Three.js + WebGL** is the only renderer (`three` is the only runtime dependency, loaded lazily by `src/runtime/topology-renderer.ts`). WebGPU is not used.
- **One Rust crate, two browser packages.** `crates/neuromorphic-adapter` (edition 2024, `rust-version` 1.98.1, `cdylib` + `rlib`) is compiled to `wasm32-unknown-unknown` and bound with `wasm-bindgen` 0.2.126. The generated packages are committed under `public/wasm/`.

| Area | Code |
| --- | --- |
| Pages / layout / components / styles | `src/pages/`, `src/layouts/BaseLayout.astro`, `src/components/`, `src/styles/` |
| Site data | `src/data/site.ts`, `src/data/projects.ts`, `src/data/labs.ts` |
| Live demo runtime | `src/runtime/` |
| Native evidence ingest | `src/native-evidence/` |
| Protocol viewer | `src/protocol/` |
| Rust/WASM adapter | `crates/neuromorphic-adapter/src/{lib,encoder,kinetic,nir,protocol}.rs` |
| Build/verify scripts | `scripts/*.mjs` |
| Tests | `test/*.test.mjs` (Node), `crates/neuromorphic-adapter/tests/*.rs` (Rust) |

## The adapter is an adapter

The crate composes pinned upstream crates and must not reimplement them (`Cargo.toml`):

| Concern | Upstream crate (pin) |
| --- | --- |
| Feature extraction from pointer telemetry | `kinetic-signals` (git `rmems/kinetic-signals` @ `e829a0d`) |
| Sensory → spike encoding (delta / temporal / rate) | `axon-encoder` (git `Limen-Neural/axon-encoder` @ `a562767`, features `serde`, `wasm-js`) |
| LIF neuron dynamics | `neuromod =0.7.0` (feature `wasm-js`) |
| Topology, routing, delays, topology digest | `synaptic-wiring =0.3.0` |
| Wire version / recorded envelopes | `corpus-ipc =0.1.0` (`default-features = false`; no `zmq`, no `server`) |
| NIR graph model (labs only) | `nir-rs =0.4.5` (`serde` only, never `hdf5`) |

### `WasmAdapter` contract

`WasmAdapter.init(seed, config)` accepts exactly `[3]`, `[4]`, `[4, mode]`, `[5]`, or `[5, mode]` and rejects anything else (`src/lib.rs`):

- `[3]` — legacy delta-only contract (seed-9 golden `tests/fixtures/seed9-trace.json`).
- `[4]` / `[4, mode]` — selectable `axon-encoder` mode: `0 = delta`, `1 = temporal` (default), `2 = rate`. Modes `3` (population) and `4` (predictive) are recognized but rejected.
- `[5]` / `[5, mode]` — the interactive pipeline: each `input` is one `[x, y, pressure]` packet; `src/kinetic.rs` extracts 16 clamped `[0, 1]` features with `kinetic-signals` and hands them to the selected encoder. Snapshots also expose `encoder_features`. Golden: `tests/fixtures/kinetic-seed9-trace.json`.

`input(sequence, Float32Array)` needs finite samples and a strictly increasing `bigint` sequence; `step()` advances one fixed logical tick with a caller-seeded RNG and returns a snapshot of copied typed arrays (membrane potentials, spike neurons, the canonical topology projection with CSR `topology_outgoing_edge_offsets`, `topology_digest`, `protocol_wire_version`, encoder diagnostics); `dispose()` makes later calls fail closed. Every `u64` crosses the boundary as `bigint`.

The homepage demo (worker and main-thread paths) uses contract 5 with the default mode.

## Live demo pipeline (homepage)

`src/components/NeuromorphicDemo.astro` renders the static diagram and status, then `enhanceNeuromorphicDemos` (`src/runtime/enhance-demo.ts`) wires the seams from `src/runtime/live-seams.ts`:

```mermaid
flowchart LR
  P["Pointer / touch events<br/>(kinetic-telemetry.ts)"] -->|"[x, y, pressure] per tick"| S
  D["Scripted telemetry<br/>(demo-stimulus.ts)<br/>after 60 idle ticks"] --> S
  S["wasm-session.ts<br/>setInterval(DEMO_TICK_MS)"] -->|"init / input / step"| W["neuromorphic-worker.ts<br/>(or main-thread fallback)"]
  W --> A["WasmAdapter (default package)<br/>contract 5"]
  subgraph A2["crates/neuromorphic-adapter"]
    direction LR
    K["kinetic-signals<br/>16 features"] --> E["axon-encoder<br/>delta / temporal / rate"] --> M["synaptic-wiring<br/>mesh.propagate"] --> N["neuromod LIF<br/>step_with_rng"]
  end
  A --> K
  N -->|"snapshot (transferred typed arrays)"| C["simulation-channel.ts"]
  C --> R["topology-renderer.ts<br/>Three.js / WebGL"]
  C --> X["spike-events.ts<br/>mapSpikesThroughTopology → ring buffer"]
  X -->|"edge pulses"| R
```

- **Spike propagation** (`src/runtime/spike-events.ts`): each spike at neuron `n` becomes one event per canonical outgoing edge (`offsets[n]..offsets[n+1]`) in a fixed-capacity ring (default 512); one delay tick is one adapter step. The renderer draws these as pulses travelling along edges; reduced motion turns pulses off.
- **Fallbacks** (`src/runtime/demo-runtime.ts`, ADR-0001 "Browser and fallback policy"): reduced motion shows the static view plus a "Play animation" control; no WebGL or a WASM failure keeps the static representation and reports a reason code; a worker failure before init retries once on the main-thread adapter path. There is no JavaScript simulation substitute.
- **Execution-origin labels** (`src/components/ExecutionOrigin.astro`): `LIVE · Rust/WASM` only once the adapter-backed runtime is running; otherwise `STATIC · diagram` / `UNAVAILABLE · Rust/WASM`.
- **Dev inspection:** under `astro dev`, `globalThis.__neuromorphicTelemetry.latest()` / `.trace()` expose the active source, encoder, features, and a replayable recording.

## Browser build profiles

`scripts/wasm-profiles.mjs` defines two profiles of the same crate:

| Profile | Cargo features | Output | Loaded by |
| --- | --- | --- | --- |
| `default` | none | `public/wasm/neuromorphic-adapter/` | homepage demo (`src/runtime/wasm-session.ts`) |
| `labs` | `nir`, `protocol` | `public/wasm/neuromorphic-adapter-labs/` | `/labs/nir/` (`src/runtime/nir-inspection.ts`) and `/protocol/` (`src/protocol/provenance.ts`) |

`scripts/build-neuromorphic-web.mjs` builds every profile into its own cargo target dir (`target/`, `target/labs/`); `--check` rebuilds into a temp dir and fails on drift. `scripts/verify-browser-dependencies.mjs` enforces, per profile, that no native transport/IPC/HDF5/`-sys`/C-toolchain crate enters the wasm32 graph, that `nir-rs` is present only in `labs`, and that the `default` build enables no labs feature and has no direct `nir-rs`/`serde`/`serde_json`/`sha2` dependency.

## Labs: NIR network inspection (`/labs/nir/`)

Listed in `src/data/labs.ts`. `src/nir.rs` (feature `nir`) exports `WasmNirInspection`, which parses a versioned `shipoftheseus.nir-graph` envelope with `nir-rs` and returns a read-only projection. The page renders the committed projection (`src/data/nir/lif-readout-example.v1.inspection.json`) as a static SVG plus parameter tables, and enhancement loads the labs package. The bundled graph `public/nir/lif-readout-example.v1.json` (input → affine → LIF → linear → LI → output) is a **hand-authored example** with illustrative constants — structure only, nothing is simulated. Origin label: `IMPORTED · NIR structure`. Both files are generated by `tests/nir_example.rs`.

## Recorded `corpus-ipc` protocol viewer (`/protocol/`)

Linked from `/evidence/`. `src/protocol.rs` (feature `protocol`) exposes `inspectProtocolFixture(bytes, sha256, variant)`: 64 KiB pre-parse limit, SHA-256 over the exact bytes against the out-of-band `manifest.json`, `WireEnvelope::<IpcMessage>::decode_json`, `Validate::validate()`, and a declared-vs-decoded kind check — each failure maps to a stable reason code. Fixtures in `public/protocol/fixtures/v1/` (one `Stimuli`, one `Spikes`, one `EligibilityTraces` envelope) are **derived** from a deterministic replay of the contract-5 golden, not captured; `tests/protocol_fixtures.rs` generates and drift-checks them. The page renders bytes, digests, and provenance at build time; enhancement adds the decoded view. Origin label: `RECORDED · corpus-ipc wire v1`.

## Native evidence (`/evidence/`)

`src/native-evidence/` (parse, load, catalog, view) ingests `src/content/native-evidence/**/*.json` at build time as `shipoftheseus.native-evidence` schema version 1, fail-closed (invalid JSON, missing provenance, unsupported version, synthetic records, catalog limits, symlinks → build failure). The catalog is empty today, which is the intended state until a measured capture exists. CUDA/FPGA code never enters the browser bundle. Origin label: `RECORDED · CUDA/FPGA`.

## CI and quality

`.github/workflows/quality.yml` (**Quality**, on pull requests, pushes to `main`, and manual dispatch):

1. `validate` — Rust 1.98.1 + `wasm32-unknown-unknown`, Node 22.12.0, locked adapter fmt/clippy/test/wasm32 check, browser dependency policy, `wasm-bindgen-cli 0.2.126`, stable Chrome, `npm ci --ignore-scripts`, then `npm run validate`.
2. `coverage report and uploads` — after a green `validate` (same-repo PRs and pushes only): `cargo llvm-cov` → `coverage/rust.lcov`, `npm run test:coverage` → `coverage/lcov.info`, artifact `coverage-lcov`, then Codecov and Qlty uploads (token or OIDC).

Also in the repo: `.coderabbit.yaml`, `.qlty/qlty.toml`, `.github/codecov.yml`, `.sonarcloud.properties` (`sonar.exclusions=public/wasm/**`), `.c8rc.json`, `.cursor/environment.json`, and `.agents/setup` (orb bootstrap script).
