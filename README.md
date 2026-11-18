# Hi, I'm Joe 👋

I build open-source tools where **AI agents meet real-world systems**: scientific software for X-ray crystallography, safety layers for agents that spend money or control hardware, and firmware for handheld devices.

I care about measuring things honestly. When a project falls short of what I hoped, the README says so, with the numbers.

**Languages and tools:** Python · TypeScript · C (ESP32) · React / Next.js · Three.js · MCP servers · cctbx / SHELX / Olex2 · Vercel

---

## ⭐ Featured work

### 🔬 Scientific software and AI research

**[disorder-pilot](https://github.com/pileofflapjacks1/disorder-pilot)**: *Can a Claude agent find crystallographic disorder?* A preregistered study.
- The agent and a rule-based baseline each got published crystal structures with the disorder removed, and had to find it again.
- The agent found **20 of 36** sites; the baseline found 9 of 36 (p = 0.013). The agent also flagged disorder in 3 of 10 ordered controls, against a preregistered limit of 2, so the verdict is reported as **inconclusive**.
- Found and patched a bug in cctbx's SHELX parser, and reported it upstream ([cctbx/cctbx_project#1284](https://github.com/cctbx/cctbx_project/issues/1284)).

**[cifaudit](https://github.com/pileofflapjacks1/cifaudit)**: offline consistency checks for crystallographic CIF files, as a Python library, a CLI and an MCP server.
- checkCIF, the standard validator, is a web form with no API. cifaudit lets an agent or a pipeline run checks locally, without uploading unpublished structures.
- Nine checks, each mapped to the checkCIF/PLATON tests it corresponds to. Every report lists the tests it did *not* run.

**[grok_phase_solver](https://github.com/pileofflapjacks1/grok_phase_solver)**: research testbed for the crystallographic phase problem (`pip install grok-phase-solver`).
- Classical solvers (charge flipping, HIO, RAAR, direct methods) plus hybrid ML paths, a `gps-solve` CLI and a browser GUI that write Olex2-ready SHELX files.
- Published on PyPI, with a paper draft and a preregistered benchmark. That benchmark shows it does **not yet** recover phases on real data, and the README leads with that result.

### 🤖 Agent infrastructure

| Project | What it does | Stack |
|---|---|---|
| [agent-ledger](https://github.com/pileofflapjacks1/agent-ledger) | Spend caps, escrow and reputation for AI agents. Budget limits are enforced in code, not in prompts; the audit log is hash-chained; reputation counts only settled jobs. | Python |
| [carl-card-check-mcp](https://github.com/pileofflapjacks1/carl-card-check-mcp) | MCP server that returns rule-based risk signals for trading-card listings (replica wording, off-platform payment, missing cert numbers). | TypeScript, MCP |
| [grok-fairness-layer](https://github.com/pileofflapjacks1/grok-fairness-layer) | LLM-assisted fairness scoring to protect high-demand drops and queues from autonomous bots while treating real fans fairly. | Python |

### 🧠 Neura suite: safety-first interfaces for brain-computer interface (BCI) users

A family of computer-side apps that share one intent protocol. Everything runs against simulators. None of it is implant software or a medical device, and none of it is affiliated with Neuralink.

| Project | What it does | Demo |
|---|---|---|
| [NeuraShell](https://github.com/pileofflapjacks1/NeuraShell) | Control plane for intent-driven users: modes, panic/undo, an arm gate before actions, and per-user profiles. | [Live](https://neurashell-eta.vercel.app/demo) |
| [neuraguard](https://github.com/pileofflapjacks1/neuraguard) | Firewall for intention streams: estimates load, focus and fatigue, and only lets *committed* intents leave the device. | [Live](https://neuraguard.vercel.app/demo) |
| [neurarobobridge](https://github.com/pileofflapjacks1/neurarobobridge) | Middleware that turns high-level intentions into safe commands for simulated robot arms and humanoids. | — |
| [NeuraBinder](https://github.com/pileofflapjacks1/NeuraBinder) | Trading-card collection manager with an accessibility mode built for discrete intents and dwell selection. | [Live](https://neura-binder.vercel.app/demo) |
| [clarityforge](https://github.com/pileofflapjacks1/clarityforge) | Paper-trading companion that adds confirmations or freezes orders when simulated cognitive state drops. | — |
| [neural-flow-architect](https://github.com/pileofflapjacks1/neural-flow-architect) | AI co-pilot that detects and protects flow states and adjusts the user's environment. | — |

### 🎮 Firmware and hardware

| Project | What it does | Stack |
|---|---|---|
| [chromatic-grok](https://github.com/pileofflapjacks1/chromatic-grok) | Custom firmware for the ModRetro Chromatic handheld's ESP32: adds Wi-Fi, BLE and a text link to an LLM, with signed over-the-air updates and rollback. | C, ESP-IDF |
| [grok-chromatic-agent](https://github.com/pileofflapjacks1/grok-chromatic-agent) | Agent skill for building Game Boy Color homebrew with GB Studio and flashing it to the Chromatic. | Python, GB Studio |

### 🌐 Web apps

| Project | What it does | Stack |
|---|---|---|
| [MineGlobe3D](https://github.com/pileofflapjacks1/MineGlobe3D) | Interactive 3D globe of precious-metals mining companies, with live stock quotes, SEC EDGAR filings and an optional AI assistant. | React, Three.js, Python |
| [wirewise](https://github.com/pileofflapjacks1/wirewise) | Electrician simulator: wire a 3D house, read diagrams and diagnose faults. | Next.js, React Three Fiber |

---

## How I work

- **Write the success criteria before running the experiment.** The research repos include preregistrations, frozen-code hashes and the results as they came out.
- **State scope and limits up front.** Every project says what it is *not*: not a medical device, not a replacement for checkCIF, not financial advice.
- **Put safety in code.** Budget caps, confirmation gates and panic/undo are hard checks, not suggestions to a model.

Most of this work is early- to mid-stage. Issues, PRs and questions are welcome on any of it.
