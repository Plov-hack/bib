# Hi, this is Plov.

**An offline AI buddy that lives next to your Mac cursor — powered by a distilled on-device model.**

It reads your screen natively through macOS Accessibility (`AXUIElement`), thinks locally on Apple Silicon Metal GPU in **~220–350 ms/step**, speaks with zero-latency local voice, and guides or acts on your desktop with **Wi-Fi completely off**.

Modeled cleanly after [HeyClicky](https://github.com/farzaa/clicky)'s floating macOS companion pattern (MIT), built from scratch for **Big Berlin Hack 2026** with an upgraded Apple-grade SwiftUI HUD and a 100% local Distil Labs SLM stack.

> **Scope focus:** macOS Desktop first. Offline iPhone P2P remote (`MultipeerConnectivity`) is deferred to Phase 2 / stretch once the desktop loop and demo are rock-solid.
>
> **Audited Build Strategy ([`docs/VERIFIER_AUDIT.md`](docs/VERIFIER_AUDIT.md)):** **Option B-Gated — "Chess-First Modular Plov Buddy."** Commit 100% of Hours 0–10 to shipping **Cartridge #1: Plov Chess** (offline Stockfish 19 + Distil Labs tactical coach + Liquid Glass & `libraries.dev/beam` Border Beam overlay, tied to Big Berlin Hack's 16:00 Chess Tournament) at 10/10 polish. Enforce a hard **Sun 02:00 gate**: only if Chess MVP + Distil Eval #1 are green, activate **Cartridge #2: Live Mac Companion** (`AXUIElement` desktop actions + Crimson Border Beam Vonage 2FA freeze).
>
> **Open Team Workflow ([`docs/TEAM_WORKFLOW.md`](docs/TEAM_WORKFLOW.md)):** All 5 team members and their coding agents are free to build any creative skill plugin (`skills/*.json`), UI upgrade (`buddy-ui/`), macOS shell feature (`app/`), or backend capability (`engine/`). No Distil training is started yet while we validate the live offline Desktop preview.

---

## Why Plov?

- **100% Offline, ~10x Faster than Cloud Computer Use:** Cloud GUI agents stream screenshots over the internet and take 2–5 seconds per click. Plov captures cross-app & browser Accessibility trees via [`vercel-labs/agent-desktop`](https://github.com/vercel-labs/agent-desktop) (with automatic native Swift `plov-ax` fallback) in milliseconds and runs a Distil Labs fine-tuned **4B** model (`Qwen3.5-4B` / `Qwen3-4B-Instruct-2507`, with cached `0.8B` fallback) locally on Apple Silicon Metal.
- **Ultra-Clean Apple-Grade UI (`libraries.dev/beam` + Liquid Glass):** A borderless, non-activating `NSPanel` menu bar companion (`LSUIElement=true`) paired with sleek animated [`BorderBeamKit`](https://libraries.dev/beam) (MIT) state edges around the controlled window / target `AXFrame` (Cobalt-Indigo for Distil, Amber for Base A/B, Crimson for 2FA safety freeze, Emerald for complete), a floating Liquid Glass buddy orb, live **Base vs. Distilled (`⌥⌘M`)** toggle pill, millisecond latency badge, and `NWPathMonitor` offline shield.
- **Built for Un-Gameable Measurable Distillation Gains:** Every step is a compact strict JSON decision (`visual_task: false`, `output_is_json: true`), scored with deterministic programmatic verifiers (`distil/score_local.py`) across our 40-row locked held-out benchmark including adversarial prompt-injection and destructive 2FA safety traps.

---

## Built with Gemini 4 + Firstmate Fleet

Plov is built end-to-end with **Google DeepMind Gemini 4 (Neon + Carbon)** orchestrated through **Firstmate multi-worktree parallel fleets** and **`agy` swarms**:

- **Gemini 4 Neon** drives systems architecture: Swift 6 concurrency, `agent-desktop` + `AXUIElement` drivers, persistent ClickHouse `chDB` telemetry, Vonage 2FA safety invariants, Distil Labs 4B dataset engineering, and PR reviews.
- **Gemini 4 Carbon** drives visual & interactive craft: the `bot-avatars` / `border-beam` Buddy UI, Outfit Studio, F13 SVG-to-3D summon, and the `web/` showcase landing page.
- Every lane runs in an isolated git worktree with hardware-in-the-loop Apple M1 Max verification before opening a PR. Read the full engineering story and orchestration diagram in **[`docs/BUILT_WITH_GEMINI.md`](docs/BUILT_WITH_GEMINI.md)**.

---

## Architecture (macOS Desktop First)

```text
+-------------------------------------------------------------------+
|  app/  (macOS SwiftUI + AppKit Menu Bar & Floating Cursor Buddy)  |
|  - NSStatusItem + borderless non-activating NSPanel HUD           |
|  - Batched AXUIElement BFS capture (33-108 ms)                    |
|  - CGEvent pointer / keyboard execution + highlight rings         |
|  - Global push-to-talk hotkey + Base-vs-Distil live toggle        |
+-------------------------------+-----------------------------------+
                                | Local HTTP / WebSocket (127.0.0.1)
                                v
+-------------------------------------------------------------------+
|  engine/  (Persistent Local Python 3.12 Daemon)                   |
|  +-------------------------+  +---------------------------------+ |
|  | agent-desktop + plov-ax |  | llama-server (Metal 4B / 0.8B)  | |
|  | @ref AX snapshots & ops |  | Qwen3.5-4B / Qwen3-4B GGUF      | |
|  | Auto fallback + guards  |  | Strict JSON schema, 127.0.0.1   | |
|  +-------------------------+  +---------------------------------+ |
|  +-------------------------+  +---------------------------------+ |
|  | ClickHouse chDB (SQL)   |  | Safety, Voice & 2FA Gate        | |
|  | Traces, latency, logs   |  | Vonage Verify v2 Crimson gate   | |
|  | Gradium Phonon + RT WS  |  | Aikido security-scanned repo    | |
|  +-------------------------+  +---------------------------------+ |
+-------------------------------------------------------------------+
                                ^
                                | Offline trace export & eval loop
+-------------------------------------------------------------------+
|  distil/  (Distil Labs 4B Training & Evaluation Pipeline)         |
|  - Seed + synthetic JSONL datasets (visual_task: false)           |
|  - Parallel 4B sweep: Qwen3.5-4B + Qwen3-4B-Instruct-2507         |
|  - PEFT LoRA -> GGUF / merged GGUF conversion + held-out eval     |
+-------------------------------------------------------------------+
```

---

## Repository Layout

| Path | Purpose |
|---|---|
| [`app/`](app/README.md) | Native macOS SwiftPM Clicky-style app (`LSUIElement`, transparent `WKWebView` `BuddyPanel`, click-through `BorderBeam` `OverlayWindow`) |
| [`buddy-ui/`](buddy-ui/README.md) | React + Vite + TypeScript UI (`bot-avatars` with Outfit Studio + `border-beam` HUD + `?mode=overlay` transparent mode) |
| [`engine/`](engine/README.md) | Local Python 3.12 daemon (`vercel-labs/agent-desktop` + `plov-ax` hybrid AX driver, 4B-first `llama-server` bridge, Crimson 2FA safety guard, `chDB` telemetry, Gradium hybrid voice, WS `:8765`, `engine/skills/` plugin loader) |
| [`start-sample.sh`](start-sample.sh) | One-command offline launcher auto-discovering cached 4B GGUF (or 0.8B fallback) and starting `llama-server :8080`, `engine :8765`, and `buddy-ui :5173` |
| [`distil/`](distil/README.md) | Distil Labs 4B (`Qwen3.5-4B` + `Qwen3-4B-Instruct-2507`) dataset schemas, synthetic data configs, validator, LoRA-to-GGUF conversion, held-out benchmarks |
| [`docs/BUILT_WITH_GEMINI.md`](docs/BUILT_WITH_GEMINI.md) | Engineering showcase: how Plov is built with Gemini 4 (Neon + Carbon) + Firstmate multi-worktree parallel fleets & `agy` swarms |
| [`web/`](web/README.md) | Project landing page & live Base-vs-Distil benchmark viewer |
| [`video/`](video/README.md) | 2-minute submission video script, recording checklist, and assets |
| [`docs/TEAM_WORKFLOW.md`](docs/TEAM_WORKFLOW.md) | Open 5-person + agent workflow, `skills/*.json` plugin architecture, and `./start-sample.sh` quickstart |
| [`docs/VERIFIER_AUDIT.md`](docs/VERIFIER_AUDIT.md) | Audited build recommendation (**Option B-Gated**), Top 3 creative picks, UI guardrails, and 4 build-trap fixes |
| [`docs/CLICKY_ARCHITECTURE.md`](docs/CLICKY_ARCHITECTURE.md) | `farzaa/clicky` audit, fresh adaptation matrix, Liquid Glass HUD & `libraries.dev/beam` SwiftUI/React Border Beam spec |
| [`docs/CHESS_COACH.md`](docs/CHESS_COACH.md) | Deep-dive plan for **Plov Chess** (Stockfish 19, Distil schema & programmatic eval, 90-sec stage script, 5-person split) |
| [`docs/CREATIVE_TASKS.md`](docs/CREATIVE_TASKS.md) | 15 creative offline macOS buddy skills (Grandmaster Cursor, ChromaSprite, ShaderSprite, BeatSprite, and 11 more) |
| [`docs/JUDGING.md`](docs/JUDGING.md) | Big Berlin Hack rules, tracks, side challenges, scoring weights, and deadlines |
| [`docs/FEASIBILITY.md`](docs/FEASIBILITY.md) | Live-verified Apple M1 Max benchmarks and mandatory technical guardrails |
| [`docs/IDEAS_50.md`](docs/IDEAS_50.md) | 50 researched offline product ideas, Top 10 shortlist, and Top 3 finalist deep dives |
| [`docs/USE_CASES.md`](docs/USE_CASES.md) | 60 demo use cases for the 2-minute pitch |
| [`AGENTS.md`](AGENTS.md) | Coding conventions, architecture contracts, and security rules for AI coding agents ([`CLAUDE.md`](CLAUDE.md) mirrors it) |

---

## Quickstart (Prerequisites & Local Setup)

### Requirements

- **macOS 14.2+** on Apple Silicon (verified on Apple M1 Max, 32 GB RAM)
- **Xcode 15+** with macOS Accessibility permission enabled (`System Settings -> Privacy & Security -> Accessibility`)
- **Homebrew `llama.cpp`** (`brew install llama.cpp`) for local Metal `llama-server`
- **`agent-desktop` CLI** (`npm install -g agent-desktop`, Apache-2.0) for cross-app/browser accessibility-tree Computer Use (falls back automatically to native Swift `plov-ax` if absent)
- **Python 3.12** via `uv` (`uv venv --python 3.12`) — required for `chdb` macOS arm64 wheels
- **Distil Labs CLI** (`distil update && distil auth`) for 4B dataset/SLM runs

### Run the Offline Desktop Preview (1 Command)

```bash
./start-sample.sh
```

Then in a second terminal, launch the floating macOS Clicky shell + click-through `BorderBeam` overlay:

```bash
cd app && swift run PlovApp
```

- Full browser HUD & Outfit Studio: `http://127.0.0.1:5173`
- Transparent overlay mode (loaded automatically inside `PlovApp`): `http://127.0.0.1:5173/?mode=overlay`
- Local Engine & WebSocket: `http://127.0.0.1:8765` (`ws://127.0.0.1:8765/ws`)

### Environment Variables

Never commit secrets. Copy `.env.example` to `.env` (gitignored) when running online partner integrations:

- `GRADIUM_API_KEY` — Gradium Realtime Voice API (online mode; offline falls back automatically to local 55 MB Phonon `ptts`)
- `VONAGE_API_KEY` / `VONAGE_API_SECRET` — Vonage Verify v2 2FA step-up gate
- `CLICKHOUSE_URL` / `CLICKHOUSE_KEY` *(optional)* — ClickHouse Cloud sync alongside offline `chDB`
- `TAVILY_API_KEY` *(optional)* — Online pre-flight web context enrichment

---

## Partner Technology Matrix (Big Berlin Hack)

Competition rule: **minimum 4 partner technologies**. Plov integrates **5 core partners** authentically (plus optional 6th):

| Partner | Role in Plov | Track / Side Challenge |
|---|---|---|
| **Distil Labs** | Core fine-tuned **4B** (`Qwen3.5-4B` / `Qwen3-4B-Instruct-2507`) offline `AX-tree -> JSON action` SLM + held-out eval vs. base | **Going Offline** (€2,500 -> €10,000 Final) |
| **Gradium** | Hybrid voice: **Realtime Voice API** online + **Phonon 31M (`55 MB` Q4)** offline TTS | **Best use of voice** (€500 + credits) |
| **ClickHouse (`chDB`)** | Embedded 2.7 ms local SQL trace store, latency telemetry, and eval ledger (+ Cloud sync) | **Best Build** (€500 + credits) |
| **Vonage** | Verify v2 2FA circuit-breaker before destructive or external OS actions | **Lock It Down with 2FA** (credits + hardware) |
| **Aikido Security** | Continuous repo SAST/SCA/secret scanning + zero-vuln final security report | **Most Secure Build** (€1,000) |
| **F13** *(optional)* | Interactive GPU/Metal graphics overlay if we ship the physics/visual layer | **Interactive Graphics** (€2,500) |

---

## 5-Person Team Tracks

| Track | Primary Folder | Focus |
|---|---|---|
| **1. macOS App & Cursor Buddy UI** | `app/` | Menu bar `NSPanel`, translucent Apple-grade buddy orb, pointing/highlight overlays, `AXUIElement` + `CGEvent` loop |
| **2. Local Engine & Partner APIs** | `engine/` | Persistent Python 3.12 daemon: `llama-server` wrapper, `chDB` telemetry/traces, Gradium Phonon + Realtime, Vonage Verify 2FA |
| **3. Distil Labs ML & Benchmarks** | `distil/` | `visual_task: false` JSONL dataset + synthgen, parallel `Qwen3.5-0.8B` + `Qwen3-0.6B/1.7B` sweep, LoRA-to-GGUF conversion, held-out scorecard |
| **4. Security, QA & Repo Ops** | repo-wide | Aikido continuous scans, strict secret hygiene, end-to-end Wi-Fi-OFF smoke tests, submission checklist |
| **5. Pitch, Web & 2-Min Demo Video** | `web/`, `video/` | Live Base-vs-Distil stage narrative, landing page, 2-min demo video before Sunday 13:30 CET |

**Hard Deadlines (CET):** Code freeze **Sun 29 Nov ~11:30** · Target submit **13:30** · Hard submission deadline **14:00** · Live finalist demos **15:30**.

---

## License

MIT
