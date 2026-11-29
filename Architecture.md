# Architecture

Written from the code at `main` @ `300a53a` (updated 2026-10-16 for #49, #50, the homepage hero #51, and the pointer fix #52; toolchain facts updated 2026-10-21 for #62 @ `5c241df`; deploy, domain, and metadata updated 2026-10-21 through #69 @ `8cbf420`; hero, navigation, and repo rename updated 2026-10-21 through `501bc6f`; `/artifacts/` added 2026-10-21 for #86 @ `652537d`; fonts, dark scheme, lab previews, notes, and contract-6 wording updated 2026-10-25 through #102 @ `5cabd5f`; brand mark, icons, and JSON-LD image updated 2026-10-25 for #111 @ `77037fd`). The authoritative design records live in the repo: `docs/architecture/browser-runtime.md` (ADR-0001), `docs/architecture/native-evidence.md` (ADR-0002), and `docs/architecture/performance-budgets.md`.

## Shape of the site

- **Astro, static output.** `astro.config.mjs` sets `site: 'https://raulcardenasmontoya.me'` (canonical domain since #69, `8cbf420`) and `integrations: [sitemap()]` (#64) and `output: 'static'`. Every page renders useful static HTML first; interactive surfaces are progressive-enhancement islands loaded from `<script>` blocks (no framework hydration).
- **Three.js + WebGL** is the only renderer (`three` is the only runtime dependency, loaded lazily by `src/runtime/topology-renderer.ts`). WebGPU is not used.
- **One Rust crate, two browser packages.** `crates/neuromorphic-adapter` (edition 2024, `rust-version` 1.99.0, `cdylib` + `rlib`) is compiled to `wasm32-unknown-unknown` and bound with `wasm-bindgen` 0.2.126. The generated packages are committed under `public/wasm/`.

| Area | Code |
| --- | --- |
| Pages / layout / components / styles | `src/pages/`, `src/layouts/BaseLayout.astro`, `src/components/`, `src/styles/` |
| Site data | `src/data/site.ts`, `src/data/projects.ts`, `src/data/labs.ts` |
| Live demo runtime | `src/runtime/` |
| Published artifacts (`/artifacts/`) | `src/artifacts/`, `src/data/artifacts/`, `scripts/build-hf-snapshot.mjs` |
| Native evidence ingest | `src/native-evidence/` |
| Protocol viewer | `src/protocol/` |
| Rust/WASM adapter | `crates/neuromorphic-adapter/src/{lib,encoder,kinetic,nir,protocol,plasticity}.rs` |
| Build/verify scripts | `scripts/*.mjs` |
| Manual performance harnesses (not in CI) | `scripts/perf/*.mjs`, `crates/neuromorphic-adapter/examples/stage_bench.rs` |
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
| Reward to neuromodulator mapping (labs only) | `limbic-critic =0.3.0` |
| Training-step orchestration and frozen evaluation (labs only) | `plasticity-lab` (git `Limen-Neural/plasticity-lab` @ `c80fac2`, features `critic`, `wasm-js`). Pinned by revision because crates.io 0.2.1 still requires `neuromod ^0.6` |

### `WasmAdapter` contract

`WasmAdapter.init(seed, config)` accepts exactly `[3]`, `[4]`, `[4, mode]`, `[5]`, `[5, mode]`, `[6]`, or `[6, mode]` and rejects anything else (`src/lib.rs`):

- `[3]` — legacy delta-only contract (seed-9 golden `tests/fixtures/seed9-trace.json`).
- `[4]` / `[4, mode]` — selectable `axon-encoder` mode: `0 = delta`, `1 = temporal` (default), `2 = rate`. Modes `3` (population) and `4` (predictive) are recognized but rejected.
- `[5]` / `[5, mode]` — the interactive pipeline: each `input` is one `[x, y, pressure]` packet; `src/kinetic.rs` extracts 16 clamped `[0, 1]` features with `kinetic-signals` and hands them to the selected encoder. Snapshots also expose `encoder_features`. Golden: `tests/fixtures/kinetic-seed9-trace.json`.
- `[6]` / `[6, mode]` — contract 5 with the topology projection sent once ([#100](https://github.com/rmems/raulcardenasmontoya.me/pull/100), `a1d73ea`). `WasmAdapter.topology()` returns a `WasmTopology` handle with the same `topology_*` getters a snapshot has; on contract 6 `state()` leaves the twelve topology arrays empty and keeps `topology_digest`. Input, encoding, dynamics, and exported neuron state are byte-identical to contract 5: `tests/trace_fixture.rs` replays the contract-5 golden under contract 6 and `tests/adapter_contract.rs` compares the two contracts step by step. The projection is 2,056 of a contract-5 snapshot's 2,184 to 2,248 bytes (91%); a contract-6 per-step snapshot carries 128 to 192 bytes (`docs/architecture/performance-budgets.md`).

`input(sequence, Float32Array)` needs finite samples and a strictly increasing `bigint` sequence; `step()` advances one fixed logical tick with a caller-seeded RNG and returns a snapshot of copied typed arrays (membrane potentials, spike neurons, the canonical topology projection with CSR `topology_outgoing_edge_offsets`, `topology_digest`, `protocol_wire_version`, encoder diagnostics); `dispose()` makes later calls fail closed. Every `u64` crosses the boundary as `bigint`.

The homepage demo (worker and main-thread paths) uses contract 6 since [#100](https://github.com/rmems/raulcardenasmontoya.me/pull/100) (`LIVE_ADAPTER_OPTIONS` in `src/runtime/wasm-session.ts`); traces record `[6, mode]`. `initNeuromorphicAdapter` (`src/runtime/neuromorphic-adapter.ts`) reads the topology once at init, runs the structural, identity, and ordering checks that contracts 3 to 5 run per snapshot, keeps JS-owned copies, requires every snapshot to carry empty topology arrays and the same digest, and hands snapshots out with the shared arrays attached, so consumers still see one `NeuromorphicState` shape. The worker's `ready` reply carries the topology once; each step then transfers three buffers instead of fifteen and the main thread re-attaches its copy with `attachTopology`, which refuses a snapshot whose digest differs. Contracts 3 to 5 remain for their goldens.

**Live encoder switch** ([#99](https://github.com/rmems/raulcardenasmontoya.me/pull/99), `2afb785`). The hero caption has a three-way `axon-encoder` radio group (delta, temporal, rate) in `NeuromorphicDemo.astro`. `DemoRuntime.setEncoderMode` (`src/runtime/demo-runtime.ts`) stores the choice: before a session exists the next init uses it; while a WASM session exists it is disposed and a new one starts with the same seed and `[contract, mode]` on the same worker or main-thread path. The renderer keeps its geometry (same topology digest), the spike-event buffer restarts on the step reset, each session records its own trace with its own config, and quick changes coalesce to the latest mode. A choice made during the first init is applied once that session exists, and a pause, hidden tab, or scroll-away during a restart is reconciled when the replacement arrives instead of failing closed (`test/encoder-switch.test.mjs`).

## Live demo pipeline (homepage)

`src/components/NeuromorphicDemo.astro` renders the static diagram, status, and the closed telemetry panel (`DemoTelemetry.astro`), then `enhanceNeuromorphicDemos` (`src/runtime/enhance-demo.ts`) wires the seams from `src/runtime/live-seams.ts`:

```mermaid
flowchart LR
  P["Pointer / touch events<br/>(kinetic-telemetry.ts)"] -->|"[x, y, pressure] per tick"| S
  D["Scripted telemetry<br/>(demo-stimulus.ts)<br/>after 60 idle ticks"] --> S
  S["wasm-session.ts<br/>setInterval(DEMO_TICK_MS)"] -->|"init / input / step"| W["neuromorphic-worker.ts<br/>(or main-thread fallback)"]
  W --> A["WasmAdapter (default package)<br/>contract 6"]
  subgraph A2["crates/neuromorphic-adapter"]
    direction LR
    K["kinetic-signals<br/>16 features"] --> E["axon-encoder<br/>delta / temporal / rate"] --> M["synaptic-wiring<br/>mesh.propagate"] --> N["neuromod LIF<br/>step_with_rng"]
  end
  A --> K
  N -->|"snapshot (3 transferred buffers;<br/>topology sent once at ready)"| C["simulation-channel.ts"]
  C --> R["topology-renderer.ts<br/>Three.js / WebGL"]
  C --> X["spike-events.ts<br/>mapSpikesThroughTopology → ring buffer"]
  X -->|"edge pulses"| R
```

- **Spike propagation** (`src/runtime/spike-events.ts`): each spike at neuron `n` becomes one event per canonical outgoing edge (`offsets[n]..offsets[n+1]`) in a fixed-capacity ring (`DEFAULT_SPIKE_EVENT_CAPACITY` 2,048 since [#114](https://github.com/rmems/raulcardenasmontoya.me/pull/114); it was 512); one delay tick is one adapter step. The renderer draws these as pulses travelling along edges; reduced motion turns pulses off.
- **Display clock** ([#114](https://github.com/rmems/raulcardenasmontoya.me/pull/114), `86ad1f3`). Only the drawing is slowed: each pulse's travel is drawn at `PULSE_DISPLAY_SPEED` = 0.25 of simulation speed, anchored at the event's real emission, so one step of travel takes `PULSE_DISPLAY_STEP_MS` = 200 ms and the tail (`PULSE_TAIL_STEPS` = 1.5) lands 300 ms later. `pulseDisplayDurationMs(d)` gives the on-screen life: 500 ms for a 1-step edge and 1,100 ms for a 4-step edge. Emissions are not delayed, so the drawn arrival trails the simulated one by at most 12 steps on the longest live edge (`LIVE_MAX_DELAY_STEPS` = 4) and the view cannot drift; spikes, flashes, node state, and the 50 ms tick stay real-time. `DEFAULT_SPIKE_EVENT_RETAIN_STEPS` is derived as `ceil((4 + 1.5) / 0.25 − 4)` = 18. `docs/architecture/browser-runtime.md` ("Display clock and bounded lag") states the bound.
- **Afterglow** (`src/runtime/topology-layout.ts`, #114). `afterglowDecay` is exponential and counts as gone below `AFTERGLOW_FLOOR` = 2%. A spike flash lasts `SPIKE_FLASH_SECONDS` = 0.8 s (it was a linear 0.3 s), and a target neuron gets a landing glow when a drawn pulse's head arrives (`LANDING_GLOW_SECONDS` 0.3 s, `LANDING_GLOW_MIX` 0.6). Glows are recomputed each frame from in-flight pulses into one preallocated `Float32Array`, so they are off whenever pulses are.
- **Caption** (`NeuromorphicDemo.astro`, #114). The live caption reads "… simulating in this browser at 20 Hz · pulses shown at 1/4 speed", built from `DEMO_TICK_MS` and `PULSE_DISPLAY_SPEED`; under reduced motion a `live-still` variant ends "pulses off", chosen by a `data-motion` attribute that `applyDemoView` sets.
- **Fallbacks** (`src/runtime/demo-runtime.ts`, ADR-0001 "Browser and fallback policy"): reduced motion shows the static view plus a "Play animation" control; no WebGL or a WASM failure keeps the static representation and reports a reason code; a worker failure before init retries once on the main-thread adapter path. There is no JavaScript simulation substitute.
- **Execution-origin labels** (`src/components/ExecutionOrigin.astro`): `LIVE · Rust/WASM` only once the adapter-backed runtime is running; otherwise `STATIC · diagram` / `UNAVAILABLE · Rust/WASM`.
- **Dev inspection:** under `astro dev`, `globalThis.__neuromorphicTelemetry.latest()` / `.trace()` expose the active source, encoder, features, and a replayable recording.

### Live telemetry panel

Landed on `main` in squash commit `f3f9f63` (#49); the repo tracks it as GitHub #9 / RM-1652. A collapsible `<details>` panel under the demo, closed by default, shows a spike raster, a neuron inspector, and the active input and encoder state. Its code (`src/runtime/demo-telemetry.ts` for logic, `src/runtime/telemetry-view.ts` for DOM) loads only when a reader first opens it; `src/runtime/telemetry-entry.ts` is the small always-loaded registry and lazy binder. It only reads what the runtime already exports: `live-seams.ts` registers each island's `live-wasm` spike buffer, a read-only channel, and the input source, and nothing is computed for display. A selected neuron shows its `NeuronId`, membrane potential, spikes, and its real canonical edges with weights, delays, and polarity; the runtime exports no threshold or neuron parameters, so none are shown. Since [#102](https://github.com/rmems/raulcardenasmontoya.me/pull/102) the panel's note says contract 6 routes the spikes, matching the live session. Sampling fills a fixed ring (`DEFAULT_RASTER_STEPS` = 120 steps) and DOM flushes are throttled to 4 Hz by default (1 Hz under reduced motion). A closed panel holds no subscription, timer, or observer. Under `astro dev`, `globalThis.__neuromorphicTelemetryPanel` exposes `inspect()`, `setCadenceHz(hz)`, and `setEnabled(enabled)`.

### Performance budgets and adaptive quality

Landed in `f3f9f63` (#49, GitHub #10 / RM-1646). `docs/architecture/performance-budgets.md` lists simulation budgets S1-S9 and rendering budgets R1-R10, the measured numbers with their machine and browser context (recorded 2026-10-09 on one desktop), a buffer audit, and the commands to reproduce them. Low-end devices, other browsers, and GPU time are listed there as not measured.

`src/runtime/adaptive-quality.ts` keeps one controller per island, created in `live-seams.ts` and handed only to the renderer seam. It judges 1 s windows of frame intervals and draw time and steps between four levels with hysteresis:

| Level | DPR cap | Pulses drawn | Frame cap | Telemetry ceiling |
| --- | --- | --- | --- | --- |
| 0 full | 2 | all buffered | none | every step (20 Hz) |
| 1 balanced | 1.5 | 256 | none | 10 Hz |
| 2 reduced | 1 | 96 | 30 fps | 2 Hz |
| 3 minimal | 1 | 0 | 20 fps | 1 Hz |

It is presentation only. The 50 ms tick, input packets, WASM session, and spike-event buffer never adapt, and `test/performance-semantics.test.mjs` checks that snapshots and spike batches stay byte-identical under synthetic pressure and that no simulation module imports `adaptive-quality`. The same PR made the bridge read each wasm-bindgen getter once per snapshot and free the `WasmState` handle immediately; exported values are unchanged. Opt-in timing: `globalThis.__neuromorphicPerf` (`src/runtime/perf-probe.ts`) exists under `astro dev` or with `?neuromorphic-perf`.

## Homepage hero (#51)

Landed in `9249bc6` (#51, GitHub #13 / RM-1649). The live demo island is now the homepage hero. `src/pages/index.astro` keeps the copy (headline, introduction, calls to action) and passes it through the slots of `src/components/NeuromorphicDemo.astro`, which renders the island root, the mesh on a square plate beside the copy (`<figure class="hero-mesh" data-demo-viewport>`), and, below the first screen, a short explanation and the telemetry panel. The runtime underneath was unchanged at #51: contract 5 (contract 6 since #100), the worker path, the `live-wasm` spike-event buffer, and adaptive quality. Layout lives in `src/styles/hero.css` (copy beside the plate on desktop, stacked at 900 px and 680 px; text never sits over the mesh).

Since #82 (`e1559e9`), the hero copy is written from résumé facts: the eyebrow names Raul Cardenas Montoya, AI Engineer, the headline is about infrastructure for agentic systems, synthetic data, and model evaluation, the call-to-action buttons go to the résumé PDF, email, GitHub, and `/work/`, and `NeuromorphicDemo.astro` adds a plain-language `demo-caption` under the mesh. Since #96 (`48dc8d5`) the hero caps its heading, top-aligns its columns, and ends with a `hero-stats` row of three proof points (published Rust crates linked to crates.io, Hugging Face datasets linked to Hugging Face, merged upstream pull requests linked to `/artifacts/#upstream`), each showing its "as of" or "verified" date. Every number comes from `loadSiteCounts()` in `src/artifacts/counts.ts`, never from typed copy (see [Published artifacts](#published-artifacts-artifacts)).

- **Static first, same network.** At build time the island draws the audited browser topology as plain SVG. `src/runtime/topology-layout.ts` holds the rules the three.js renderer also uses (ring layout, `CAMERA_EXTENT`, `NODE_SIZE_PX` 10 px node markers, edge colours), so the first live frame lands on the drawing it replaces. Since `179a0f8` (2026-10-23) edges take their polarity colour from the light palette in `src/styles/global.css` (`--accent` indigo `#4f46e5` excitatory, `--secondary` teal `#0ea5a4` inhibitory) and fade toward `--line` by weight (`edgeStrength` keeps 0.15 for a zero weight up to 1 for the strongest edge, `EDGE_OPACITY` 0.4). In the live renderer (`src/runtime/topology-renderer.ts`) nodes are round sprites, a spiking neuron flashes `--spike` coral `#f43f5e` and fades over `SPIKE_FLASH_SECONDS` 0.3 s, its outgoing edges brighten toward `--spike` (`EDGE_FIRE_MIX` 0.85), and node colours ease between 20 Hz snapshots. That easing is presentation only; the simulation and its snapshots are unchanged. `SITE_TOPOLOGY_PALETTE` mirrors the CSS tokens for the build-time drawing, and `test/hero-live-mesh.test.mjs` keeps them in sync. Since [#97](https://github.com/rmems/raulcardenasmontoya.me/pull/97) the drawing carries a second edge set from `SITE_TOPOLOGY_PALETTE_DARK` (the tokens of the `prefers-color-scheme: dark` block) and `hero.css` shows the set for the current scheme; the live renderer reads the tokens when it starts, so a scheme change while the view is live keeps the old colours until the renderer next starts. No WASM runs at build time and the drawing has no membrane state or spikes. `test/hero-live-mesh.test.mjs` checks the drawing against the committed homepage package and `THREE.Color`.
- **Viewport gating.** `enhance-demo.ts` now observes the island's `[data-demo-viewport]` targets (the mesh figure and the telemetry panel) instead of the whole island, and runs while either is on screen; islands without targets fall back to the root. `test/offscreen-pause.test.mjs` covers it.
- **Provenance and crate trail.** The plate caption carries the execution-origin label. A crate trail `kinetic-signals → axon-encoder → neuromod → synaptic-wiring` links each layer to its pinned source: `kinetic-signals` 0.5.0 and `axon-encoder` 0.4.0 by git revision, `neuromod` 0.7.0 and `synaptic-wiring` 0.3.0 on crates.io. The pins live in `src/data/live-runtime.ts`, and `npm test` fails when they drift from `crates/neuromorphic-adapter/Cargo.toml` / `Cargo.lock`.
- **Input.** Pointer and touch over the plate use the same `createPointerTelemetry(surface)` path. #52 (`300a53a`, RM-1644) fixed `kinetic-telemetry.ts` so a promoted queued packet carries its pointer id with it; before, a late touch cancel could drop a queued mouse packet and the mouse leaving was ignored.
- **Layout check.** `scripts/verify-layout.mjs` (`npm run test:layout`, now the last step of `npm run validate`) loads every built page in headless Chrome at 320, 360, 375, 768, and 1024 px, at 100% and 200% text, in the site fonts and in a wide monospace fallback, and fails on any horizontal scroll. It also fails if the homepage requests `/wasm/neuromorphic-adapter-labs/`.

`docs/architecture/performance-budgets.md` section 10 records the hero re-measure (one desktop, headless Chrome, 2026-10-09): first live frame 120.3 ms after navigation start, and a 235,253-byte brotli live-demo payload with the panel closed (241,781 opened), both inside budgets R10 and R9.

## Browser build profiles

`scripts/wasm-profiles.mjs` defines two profiles of the same crate:

| Profile | Cargo features | Output | Loaded by |
| --- | --- | --- | --- |
| `default` | none | `public/wasm/neuromorphic-adapter/` | homepage demo (`src/runtime/wasm-session.ts`) |
| `labs` | `nir`, `protocol`, `plasticity` | `public/wasm/neuromorphic-adapter-labs/` | `/labs/nir/` (`src/runtime/nir-inspection.ts`), `/protocol/` (`src/protocol/provenance.ts`), and `/labs/plasticity/` (`src/runtime/plasticity-lab.ts`) |

`scripts/build-neuromorphic-web.mjs` builds every profile into its own cargo target dir (`target/`, `target/labs/`); `--check` rebuilds into a temp dir and fails on drift. `scripts/verify-browser-dependencies.mjs` enforces, per profile, that no native transport/IPC/HDF5/`-sys`/C-toolchain crate enters the wasm32 graph, that `nir-rs`, `plasticity-lab`, and `limbic-critic` are present only in `labs`, that `plasticity-lab` enables no features beyond `critic` and `wasm-js`, and that the `default` build enables no labs feature and has no direct `nir-rs`/`serde`/`serde_json`/`sha2`/`plasticity-lab`/`limbic-critic` dependency.

**Release profile (#99).** The crate had no `[profile.release]` until [#99](https://github.com/rmems/raulcardenasmontoya.me/pull/99); it now sets `opt-level = 2`, `lto = "fat"`, `codegen-units = 1` (`crates/neuromorphic-adapter/Cargo.toml`). The size matrix in `performance-budgets.md` section 11 found that `"s"` and `"z"` make the homepage package larger and `panic = "abort"` changes nothing on `wasm32-unknown-unknown`. Measured there, the homepage `.wasm` drops from 68,253 to 64,522 B gzip and the labs `.wasm` from 265,992 to 248,638 B gzip; both committed packages were regenerated.

## Labs: NIR network inspection (`/labs/nir/`)

Listed in `src/data/labs.ts`. `src/nir.rs` (feature `nir`) exports `WasmNirInspection`, which parses a versioned `shipoftheseus.nir-graph` envelope with `nir-rs` and returns a read-only projection. The page renders the committed projection (`src/data/nir/lif-readout-example.v1.inspection.json`) as a static SVG plus parameter tables, and enhancement loads the labs package. The bundled graph `public/nir/lif-readout-example.v1.json` (input → affine → LIF → linear → LI → output) is a **hand-authored example** with illustrative constants — structure only, nothing is simulated. Origin label: `IMPORTED · NIR structure`. Both files are generated by `tests/nir_example.rs`.

## Labs: reward-modulated learning (`/labs/plasticity/`)

Landed in `5662668` (#50, GitHub #17 / RM-1654) and listed in `src/data/labs.ts`. `crates/neuromorphic-adapter/src/plasticity.rs` (feature `plasticity`, labs package only) exports `WasmPlasticityLab` with `create(seed)`, `step(stimulus, event)`, `newEpisode()`, `probe()`, and typed-array getters. The homepage never loads this package.

```mermaid
flowchart LR
  B["Reward / Penalty button<br/>(one-slot queue, plasticity-lab.ts)"] --> O["LabObservation<br/>(limbic_critic::Environment)"]
  O --> C["limbic-critic<br/>SimpleCritic::try_assess"]
  C -->|"ModulatorVector"| BR["plasticity-lab<br/>bridge::to_neuromodulators"]
  BR -->|"NeuroModulators"| T["PlasticityTrainer::<br/>train_step_with_modulators_and_rng"]
  S["Pattern A (ch 0-1) or B (ch 2-3)<br/>amplitude 0.8"] --> T
  T --> N["neuromod SpikingNetwork::step_with_rng<br/>2 LIF, 4 channels: traces, R-STDP, L1 renormalization"]
  N --> V["Static-first view: weights, traces,<br/>spike raster, modulator history"]
  N -.->|"copy + reset"| P["probe: run_eval_with_rng<br/>(frozen, separate seed)"]
```

- **Network.** `SpikingNetwork::with_dimensions(2, 0, 4)`: two LIF neurons, four input channels. Constants in `plasticity.rs`: initial weight 0.5 (2.0 L1 budget / 4), threshold 0.12, `tau_eligibility` 100, `reward_lr` 8, training amplitude 0.8, probe amplitude 0.15. The repo says these are hand-picked for a visible demo, not tuned.
- **What learns.** A reward reports objective +1; a penalty reports objective -1 and stress 1. `SimpleCritic` turns a positive objective into dopamine and stress into norepinephrine. `neuromod` converts eligibility traces into weight changes only when dopamine is positive, so a penalty withholds reinforcement and never weakens a synapse. Both neurons start identical and get the same input, so the lab shows credit assigned to input channels, not competition between neurons.
- **Not used.** `TDCritic`, `plasticity-lab`'s scalar `RewardMapping` and `run_session*` batch APIs, an encoder, `synaptic-wiring`, or checkpointing. `limbic-critic` here is a reward-shaping map, not an actor-critic.
- **Determinism.** A session is a pure function of its `u64` seed and ordered inputs. The golden `src/data/plasticity/scripted-session.v1.json` (seed 17, four six-step episodes) is generated by `tests/plasticity_session.rs` (`required-features = ["plasticity"]`), replayed under Node by `test/plasticity-lab.test.mjs`, and replayed in the browser by "Run scripted session", which sets `data-plasticity-golden="match"` only if every value is identical. `.gitattributes` keeps it LF.
- **Static first.** Without JavaScript or WASM the page renders the golden session at build time. Run steps at 4 Hz (1 Hz under reduced motion), never auto-starts, pauses off-screen or in a hidden tab, and frees the WASM session on `pagehide` / `astro:before-swap`. Origin label: `LIVE · Rust/WASM` once the labs package loads, `UNAVAILABLE · Rust/WASM` otherwise.
- **Size.** Per `browser-runtime.md`, adding `plasticity` grew the labs `.wasm` from 966,603 B to 984,118 B (+17,515 B; +7,611 B gzip).
- **Rust 1.99.0 rebuild (#62, RM-2057).** Both committed `.wasm` files were rebuilt with Rust 1.99.0; per `browser-runtime.md` the `default` `.wasm` is 187,612 B (66,923 B gzip) and the `labs` `.wasm` is 982,555 B (264,878 B gzip), 1,704 B and 1,563 B smaller than the 1.98.1 builds. The `.js` and `.d.ts` glue is byte-identical. The committed NIR example and plasticity golden keep their original `cargo +1.98.1 …` regenerate strings, because those strings are part of the compared bytes; new regenerations use `cargo +1.99.0`.

## Recorded `corpus-ipc` protocol viewer (`/protocol/`)

Linked from `/evidence/`. `src/protocol.rs` (feature `protocol`) exposes `inspectProtocolFixture(bytes, sha256, variant)`: 64 KiB pre-parse limit, SHA-256 over the exact bytes against the out-of-band `manifest.json`, `WireEnvelope::<IpcMessage>::decode_json`, `Validate::validate()`, and a declared-vs-decoded kind check — each failure maps to a stable reason code. Fixtures in `public/protocol/fixtures/v1/` (one `Stimuli`, one `Spikes`, one `EligibilityTraces` envelope) are **derived** from a deterministic replay of the contract-5 golden, not captured; `tests/protocol_fixtures.rs` generates and drift-checks them. The page renders bytes, digests, and provenance at build time; enhancement adds the decoded view. Origin label: `RECORDED · corpus-ipc wire v1`.

## Metadata, sitemap, and social card

`src/layouts/BaseLayout.astro` builds every page head from `src/data/site.ts` (#66, `78388a0`). Titles are name-first (`Raul Cardenas Montoya — AI Engineer · <page>`), the meta, Open Graph, and Twitter descriptions are prefixed with the name and title when a page's description doesn't already start with the name, and a schema.org `Person` JSON-LD block carries `name`, `jobTitle`, `url`, `image` (`/assets/raul-cardenas-montoya-512.jpg`, since #111), `description`, `sameAs` (every link in `site.social`), and `email` when set. The head links `/favicon.svg`, a 32 px `/favicon-32.png` fallback, and `/apple-touch-icon.png` (#111). Canonical and `og:url` come from `Astro.site`.

`@astrojs/sitemap` writes `sitemap-index.xml` at build time, and `public/robots.txt` points to it (#64, `59e3be0`). `og:image` is `public/assets/social-card.png` (1200x630), which `node scripts/build-social-card.mjs` regenerates from `public/assets/raul-cardenas-montoya.jpg` over `scripts/assets/social-card-backdrop.png`, with the brand mark composited on the photo's top-right edge since #111. `test/site-contract.test.mjs` asserts the sitemap wiring, the robots line, the card dimensions, and the domain.

**Brand mark** ([#111](https://github.com/rmems/raulcardenasmontoya.me/pull/111), `77037fd`). The mark is a LIF membrane trace drawn in a 64x64 viewBox (baseline y=48, dashed threshold y=29, spike peak y=10). `src/brand/mark-source.mjs` is its only source: `markShapes` and `markSvg` build the SVG, `MARK_LIGHT` and `MARK_DARK` hold the palettes (the same values as the light and dark tokens in `global.css`), `renderFavicon` emits the tile version with a `prefers-color-scheme` style embedded, and `renderRasterSource` gives a single-palette SVG for rasters (threshold line only at 96 px and up). `src/brand/render.mjs` rasterises with the `sharp` that astro installs (`BRAND_RASTERS`: `favicon-32.png` 32 px, `apple-touch-icon.png` 180 px; no palette quantisation, so renders are byte-stable). The header's `Monogram.astro` renders `markShapes` inline with `var(--ink)`, `var(--paper)`, and `var(--spike)`, so it follows the colour scheme without a second asset. `npm run build:brand` regenerates every export, and `test/brand.test.mjs` checks the SVG and PNG exports against fresh renders, the palettes against the tokens, that the header, icon links, JSON-LD image, and social card all use the one source, and that the line version draws no tile.

```mermaid
flowchart LR
  src["src/brand/mark-source.mjs"] --> mono["Monogram.astro (header, inline SVG)"]
  src --> render["src/brand/render.mjs"]
  render --> bb["scripts/build-brand.mjs"]
  src --> bb
  bb --> fav["public/favicon.svg"]
  bb --> f32["public/favicon-32.png"]
  bb --> ati["public/apple-touch-icon.png"]
  src --> sc["scripts/build-social-card.mjs"]
  sc --> card["public/assets/social-card.png"]
  test["test/brand.test.mjs"] -. drift check .-> fav
  test -. drift check .-> f32
  test -. drift check .-> ati
```

## Published artifacts (`/artifacts/`)

Added in #86 (`652537d`, RM-2269); crates section, dataset collections, and site-wide counts added in [#96](https://github.com/rmems/raulcardenasmontoya.me/pull/96) (`48dc8d5`). `src/pages/artifacts.astro` has three sections (published crates, Hugging Face `#datasets`, upstream contributions `#upstream`), and `CONTENT.md` keeps the publishing rules.

```mermaid
flowchart LR
  B["astro build"] --> L["loadHfArtifacts()<br/>src/artifacts/hf.ts"]
  L -->|"SKIP_HF_FETCH unset"| F["fetchHfSnapshot()<br/>hf-source.mjs<br/>public HF API, no token"]
  F -->|"ok"| T["toArtifacts(…, 'live')"]
  F -->|"any failure"| S["hf-snapshot.json<br/>(committed, dated)"]
  L -->|"SKIP_HF_FETCH=1"| S
  S --> T2["toArtifacts(…, 'snapshot', reason)"]
  T --> P["artifacts.astro"]
  T2 --> P
  U["upstream-prs.json"] --> P
  B --> LC["loadCrates()<br/>src/artifacts/crates.ts"]
  LC -->|"SKIP_CRATES_FETCH unset"| FC["fetchCratesSnapshot()<br/>crates-source.mjs<br/>crates.io user_id 390342"]
  FC -->|"any failure"| CS["crates-snapshot.json<br/>(committed, dated)"]
  LC -->|"SKIP_CRATES_FETCH=1"| CS
  FC -->|"ok"| P
  CS --> P
  LC --> C["loadSiteCounts()<br/>src/artifacts/counts.ts"]
  L --> C
  U --> C
  C --> H["home, About, Work, Résumé<br/>stat row, briefs, meta"]
```

- **Published crates** (#96). `fetchCratesSnapshot` (`src/artifacts/crates-source.mjs`) reads `https://crates.io/api/v1/crates?user_id=390342&per_page=50` with a site `User-Agent` (crates.io crawler policy), keeps name, version, description, downloads, recent downloads, update date, and repository/documentation/homepage links, stamps `asOf` with the date in `America/Chicago` (since [#115](https://github.com/rmems/raulcardenasmontoya.me/pull/115); it used the UTC date, so an evening Central deploy on the UTC runner showed the next day), and throws on any failure or a paginated list so the page falls back to `src/data/artifacts/crates-snapshot.json` as a whole. `CRATE_GROUPS` sets the display groups: Model tooling (`engram-parser`), Interchange (`nir-rs`, `corpus-ipc`), SNN core (`neuromod`, `axon-encoder`, `synaptic-wiring`, `limbic-critic`, `plasticity-lab`, `kinetic-signals`), Hardware and I/O (`silicon-bridge`, `myelin-accelerator`); any other crate lands under "Other". `CRATE_STATUS_NOTES` adds the `silicon-bridge` note that the Vivado timing gate reports `synthesis_ok` as a hard-coded value for now (linked to [silicon-bridge#104](https://github.com/rmems/silicon-bridge/issues/104)). Download totals include CI and mirror traffic, and the page says so. The committed snapshot is dated 2026-10-25 with 11 crates. `test/crates.test.mjs` covers this module.
- **Hugging Face datasets and models.** `fetchHfSnapshot` (`src/artifacts/hf-source.mjs`, owner `rmems`) also stamps `asOf` in `America/Chicago` (#115), lists datasets and models through `https://huggingface.co/api/...?author=rmems&limit=1000`, then reads each repo's file list and, for datasets, the card's `README.md`, eight at a time. Any failure throws, so the page falls back to the committed snapshot as a whole instead of mixing live and stale rows; a paginated listing is refused rather than silently truncated, and a dataset with no card counts as having no status. The page says which source it used and, for the snapshot, whether the fetch was skipped or the API was unreachable. `node scripts/build-hf-snapshot.mjs` refreshes the snapshot (written atomically through a `.tmp` file). Since #96 it also reads the owner's collections (`/api/collections?owner=rmems`, each fetched in full), and `groupByCollection` lists each dataset once under the newest collection that holds it; datasets in no collection appear under "Not in a collection".
- **Status labels come only from the card text.** `classifyCardStatus` looks for research-only, personal research, raw/uncurated, and not-training-data wording and maps it through `STATUS_LABELS`; nothing is inferred from anywhere else. `listableRepos` drops repos with only card/attribute files (`README.md`, `.gitattributes`, `.gitignore`) and anything in `EXCLUDED_DATASETS` (today `rmems/agent-honest-stop-episodes`, card only).
- **Upstream contributions.** `src/data/artifacts/upstream-prs.json` (`verifiedAt` 2026-10-21) lists five PRs the GitHub API reports as merged, with additions, deletions, and changed files: three in `Halloweedev/usagepal` (#67, #56, #48) and two in `griffinwork40/agent-afk` (#1242, #1019). Package registrations (JuliaRegistries/General) are never listed as contributions.
- **Site-wide counts** (#96). `loadSiteCounts()` in `src/artifacts/counts.ts` returns crate, dataset, "Synthetic data factory" collection, and merged-PR counts with their dates; `fillCounts` fills `{{crates}}`, `{{datasets}}`, `{{factoryDatasets}}`, `{{factoryCollections}}`, `{{cratesAsOf}}`, and `{{datasetsAsOf}}` tokens in `src/data/projects.ts` briefs and leaves unknown tokens as written. `test/site-contract.test.mjs` scans every template, component, layout, data file, and note for a count in digits (and the briefs for one in words).
- **Nav and tests.** `src/data/site.ts` adds an always-visible Artifacts entry between Labs and About. `test/artifacts.test.mjs` covers the classifier, the listing filter, the snapshot fallback, and the PR data.

## Fonts, colour schemes, and lab previews (#97)

Landed in [#97](https://github.com/rmems/raulcardenasmontoya.me/pull/97) (`808c4d8`).

- **Self-hosted fonts.** `public/fonts/` holds Latin-subset woff2 files with their SIL OFL 1.1 licence texts: Inter variable upright and italic (400 to 800) and Newsreader italic variable for the heading accent. `src/styles/global.css` declares them with `font-display: swap` and a Latin `unicode-range`. `BaseLayout.astro` preloads `/fonts/inter-latin.woff2` on every page and `/fonts/newsreader-italic-latin.woff2` only when a page passes `preloadSerif` (today `index.astro` and `work.astro`). `test/site-contract.test.mjs` fails if any source file references `fonts.googleapis.com` or `fonts.gstatic.com`.
- **Label floor.** The contract test enforces no `font-size` below 0.72 rem in any stylesheet, except the phone navigation at 0.68 rem.
- **Dark scheme.** `@media (prefers-color-scheme: dark)` in `global.css` re-points every token, adds `--code-bg`, and sets `color-scheme: dark`; `BaseLayout.astro` emits two `theme-color` metas (`#f7f8fa` light, `#0f1218` dark). The WebGL renderer, telemetry raster, and plasticity canvases read the tokens at start. `SITE_TOPOLOGY_PALETTE_DARK` in `src/runtime/topology-layout.ts` is accent `#8b85ff`, secondary `#2dd4bf`, spike `#fb7185`, muted `#9aa3b2`, line `#2a3140`, and `test/hero-live-mesh.test.mjs` checks both palettes.
- **Cards and inner headings.** Cards use `--surface` (hover `--paper-deep`), chip text uses `--muted`, and `.page-intro.compact h1` is smaller with tighter padding on the inner pages.
- **Lab previews.** `LabEntry` in `src/data/labs.ts` gains an optional `preview` (`'nir-diagram'` or `'plasticity-network'`). `/labs/` renders `NirDiagramPreview.astro` (the committed nir-rs projection) and `PlasticityNetworkPreview.astro` (4 input channels, 2 LIF neurons, and 8 synapses whose widths come from the golden session's final weights) at build time with no script.

## Notes (`/notes/`)

The collection is defined in `src/content.config.ts` and lives in `src/content/notes/`; `draft` defaults to true, and `draft: false` publishes a note and puts Notes in the header nav (decided at build time in `SiteHeader.astro`). [#98](https://github.com/rmems/raulcardenasmontoya.me/pull/98) (`76bf0ad`) published the first three, each dated 2026-10-25:

| Note | What it covers |
| --- | --- |
| `static-first-same-network.md` | The hero's build-time SVG of the audited 16-neuron, 64-synapse topology and what happens without JavaScript, with reduced motion, and without WebGL or WebAssembly. |
| `one-golden-trace-three-runtimes.md` | The seed-9 golden trace replayed in `cargo test`, in Node through wasm-bindgen, and in headless Chrome. |
| `an-adapter-not-another-simulator.md` | The ADR-0001 rule that the adapter composes upstream crates instead of reimplementing them, and what exact pins and the wasm32 audit cost and buy. |

`CONTENT.md` says a note may only state what the architecture docs, tests, or measurements in the repo show. `.note-body` heading and list styles live in `global.css`.

## Native evidence (`/evidence/`)

`src/native-evidence/` (parse, load, catalog, view) ingests `src/content/native-evidence/**/*.json` at build time as `shipoftheseus.native-evidence` schema version 1, fail-closed (invalid JSON, missing provenance, unsupported version, synthetic records, catalog limits, symlinks → build failure). The catalog is empty today, which is the intended state until a measured capture exists. CUDA/FPGA code never enters the browser bundle. Origin label: `RECORDED · CUDA/FPGA`.

## CI and quality

`.github/workflows/quality.yml` (**Quality**, on pull requests, pushes to `main`, and manual dispatch):

1. `validate` — Rust 1.99.0 + `wasm32-unknown-unknown`, Node 22.12.0, locked adapter fmt/clippy/test/wasm32 check, browser dependency policy, prebuilt `wasm-bindgen` 0.2.126 via the pinned `taiki-e/install-action` (#70, `8e343f3`, RM-2278; it was `cargo install wasm-bindgen-cli` before), stable Chrome, `npm ci --ignore-scripts`, then `npm run validate`.
2. `coverage report and uploads` — runs in parallel with `validate` and no longer waits for it (#70), on same-repo PRs and pushes only: `cargo llvm-cov --all-targets --all-features --locked` → `coverage/rust.lcov`, `npm run test:coverage` → `coverage/lcov.info`, artifact `coverage-lcov`, then Codecov and Qlty uploads (token or OIDC). Uploads can therefore exist for a commit whose `validate` failed; `docs/coverage-and-quality.md` says to treat a red `validate` as the merge blocker.

`.github/workflows/deploy.yml` (**Deploy**, #63 `b264565`, on pushes to `main` and manual dispatch; deploys only from `main`): the `build` job repeats the Quality toolchain and `npm run validate`, runs `npm run build`, and uploads `dist` as the Pages artifact; the `deploy` job publishes it with `actions/deploy-pages` to the `github-pages` environment. `public/CNAME` pins `raulcardenasmontoya.me`.

```mermaid
flowchart LR
  push["push to main"] --> build["build: npm ci, npm run validate, npm run build"]
  build --> artifact["upload-pages-artifact (dist)"]
  artifact --> deploy["deploy: actions/deploy-pages"]
  deploy --> site["GitHub Pages: raulcardenasmontoya.me"]
```

Also in the repo: `.coderabbit.yaml`, `.qlty/qlty.toml`, `.github/codecov.yml`, `.sonarcloud.properties` (`sonar.exclusions=public/wasm/**`), `.c8rc.json`, `.cursor/environment.json`, and `.agents/setup` (orb bootstrap script).

## Live hero telemetry and restart state

The homepage hero readout derives its values from WASM simulation snapshots. The renderer consumes the snapshot stream; it does not advance the simulation. The runtime resets readout state when it detects a new run, such as an encoder or generation change, so a restarted run does not inherit the previous counters. Project listings now refer to the `peira` repository by its current name.

[src/runtime/live-seams.ts](https://github.com/rmems/raulcardenasmontoya.me/blob/8bb5ebdfae5553e41c3df339bc78062a7f9de1d5/src/runtime/live-seams.ts) | [src/components/NeuromorphicDemo.astro](https://github.com/rmems/raulcardenasmontoya.me/blob/8bb5ebdfae5553e41c3df339bc78062a7f9de1d5/src/components/NeuromorphicDemo.astro) | [src/data/projects.ts](https://github.com/rmems/raulcardenasmontoya.me/blob/8bb5ebdfae5553e41c3df339bc78062a7f9de1d5/src/data/projects.ts)
