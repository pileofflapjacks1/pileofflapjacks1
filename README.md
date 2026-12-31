# Hi, I'm Joe 👋

I work on **computational X-ray crystallography and AI**: the phase problem, checking published structures, and tools that let AI agents work with diffraction data. I also build safety layers for agents, interfaces for brain-computer interface users, and firmware for handheld devices.

I care about measuring things honestly. When a project falls short of what I hoped, the README says so, with the numbers.

**Languages and tools:** Python · TypeScript · C (ESP32) · cctbx / SHELX / Olex2 / gemmi · MCP servers · React / Next.js · Three.js

**Jump to:** [Crystallography](#crystallography) · [Agent infrastructure](#agent-infrastructure) · [Neura suite](#neura-suite) · [Firmware and games](#firmware-and-games) · [Apps](#apps) · [How I work](#how-i-work)

---

## Crystallography

| Project | Question or purpose | Status |
|---|---|---|
| [low-resolution-phasing-benchmark](#low-resolution-phasing-benchmark) | When do the data alone pick out the right structure? | Preliminary, work in progress |
| [cdbo-pr](#cdbo-pr) | Could a two-beam experiment measure phases directly? | Preprint manuscript, simulation only |
| [grok_phase_solver](#grok_phase_solver) | Testbed for classical and ML phasing methods | On PyPI; does not yet phase real data |
| [disorder-pilot](#disorder-pilot) | Can a Claude agent find crystallographic disorder? | Pilot complete, inconclusive |
| [crystalx-connector](#crystalx-connector) | Lets Claude run and review CrystalX structure solutions | Prototype |
| [cifaudit](#cifaudit) | Offline consistency checks for CIF files | v0.1.0 |

### The phase problem

X-ray diffraction records intensities but loses the phases needed to compute a structure. These projects look at when and how they can be recovered.

#### [low-resolution-phasing-benchmark](https://github.com/pileofflapjacks1/low-resolution-phasing-benchmark)

How many measured reflections per unknown coordinate does it take before the data single out one structure?
- **Benchmark:** 468 small-molecule structures with measured intensities, cut at five resolutions from 2.5 to 1.2 Å, with a scorer and a no-data control.
- **Blind test on 55 structures**, predictions written first: the solver succeeded in 2% of cases below 1.6 reflections per coordinate, as predicted, and in 47% above 3, short of the predicted majority.
- **AI solvers:** at 2 Å, single runs of PhAI and GraPhAI solved 56% and 29% of their test crystals from measured data, and none when the intensities were shuffled. Both also lean on a learned expectation of molecules.
- **Also covers** phasing lysozyme from several crystal forms, and outside tests of a new electron-diffraction phasing method.
- Computed and drafted with Claude at my direction. Reviewed only by AI agents so far, so corrections from crystallographers are welcome.

#### [cdbo-pr](https://github.com/pileofflapjacks1/cdbo-pr)

*Coherent Dual-Beam Offset Phase Retrieval*: a proposed experiment that splits the beam with a multilayer Laue grating, so that phase differences can be recovered from the interference.
- Includes a preprint manuscript, proofs, a 1,952-atom simulated protein benchmark and a beamline feasibility study.
- All results are simulated or calculated. It needs a new measurement and does **not** solve the phase problem from ordinary single-beam data.

#### [grok_phase_solver](https://github.com/pileofflapjacks1/grok_phase_solver)

Research testbed for phasing methods (`pip install grok-phase-solver`).
- Classical solvers (charge flipping, HIO, RAAR, direct methods) and hybrid ML paths, with a `gps-solve` CLI and a browser GUI that write SHELX files for Olex2.
- A preregistered benchmark shows it does **not yet** recover phases on real data, and the README leads with that result.

### Structure solution and checking

#### [disorder-pilot](https://github.com/pileofflapjacks1/disorder-pilot)

A preregistered study: published structures had their disorder removed, and an agent and a rule-based baseline each had to find it again.
- The agent found **20 of 36** sites; the baseline found 9 of 36 (p = 0.013). The agent also modelled disorder in 3 of 10 ordered controls, against a preregistered limit of 2, so the verdict is **inconclusive**.
- Found and patched a bug in cctbx's SHELX parser, and reported it upstream ([cctbx/cctbx_project#1284](https://github.com/cctbx/cctbx_project/issues/1284)).

#### [crystalx-connector](https://github.com/pileofflapjacks1/crystalx-connector)

MCP server that lets Claude find new diffraction datasets, run [CrystalX](https://github.com/InternScience/CrystalX) on them, and list what a crystallographer should check.
- Runs SHELXT, CrystalX, SHELXL and PLATON on the lab's own computer. Raw `.hkl` files stay there.
- Not yet validated for scientific use. Independent of the CrystalX authors.

#### [cifaudit](https://github.com/pileofflapjacks1/cifaudit)

Offline checks for crystallographic CIF files, as a Python library, a CLI and an MCP server.
- checkCIF, the standard validator, is a web form with no documented API. cifaudit runs a small subset of comparable checks locally, without uploading unpublished structures.
- Nine checks, each mapped to its checkCIF/PLATON tests. Every report lists what it did *not* test and how often each check has been right.
- In a blind review of 20 sampled findings, a crystallographer judged 2 worth acting on. It does not replace checkCIF.

---

## Other projects

### Agent infrastructure

| Project | What it does | Stack |
|---|---|---|
| [agent-ledger](https://github.com/pileofflapjacks1/agent-ledger) | Spend caps, escrow and reputation for AI agents. Budget limits are enforced in code, not in prompts; the audit log is hash-chained; reputation counts only settled jobs. | Python |
| [carl-card-check-mcp](https://github.com/pileofflapjacks1/carl-card-check-mcp) | MCP server that returns rule-based risk signals for trading-card listings (replica wording, off-platform payment, missing cert numbers). | TypeScript, MCP |
| [grok-fairness-layer](https://github.com/pileofflapjacks1/grok-fairness-layer) | LLM-assisted fairness scoring to protect high-demand drops and queues from autonomous bots while treating real fans fairly. | Python |

### Neura suite

Safety-first interfaces for brain-computer interface (BCI) users: a family of computer-side apps that share one intent protocol. Everything runs against simulators. None of it is implant software or a medical device, and none of it is affiliated with Neuralink.

| Project | What it does | Demo |
|---|---|---|
| [NeuraShell](https://github.com/pileofflapjacks1/NeuraShell) | Control plane for intent-driven users: modes, panic/undo, an arm gate before actions, and per-user profiles. | [Live](https://neurashell-eta.vercel.app/demo) |
| [neuraguard](https://github.com/pileofflapjacks1/neuraguard) | Firewall for intention streams: estimates load, focus and fatigue, and only lets *committed* intents leave the device. | [Live](https://neuraguard.vercel.app/demo) |
| [neurarobobridge](https://github.com/pileofflapjacks1/neurarobobridge) | Middleware that turns high-level intentions into safe commands for simulated robot arms and humanoids. | — |
| [NeuraBinder](https://github.com/pileofflapjacks1/NeuraBinder) | Trading-card collection manager with an accessibility mode built for discrete intents and dwell selection. | [Live](https://neura-binder.vercel.app/demo) |
| [clarityforge](https://github.com/pileofflapjacks1/clarityforge) | Paper-trading companion that adds confirmations or freezes orders when simulated cognitive state drops. | — |
| [neural-flow-architect](https://github.com/pileofflapjacks1/neural-flow-architect) | AI co-pilot that detects and protects flow states and adjusts the user's environment. | — |
| [NeuraconX](https://github.com/pileofflapjacks1/NeuraconX) | Catalog browser for the suite, navigated by intentions with multi-step confirmation. | — |

### Firmware and games

| Project | What it does | Stack |
|---|---|---|
| [chromatic-grok](https://github.com/pileofflapjacks1/chromatic-grok) | Custom firmware for the ModRetro Chromatic handheld's ESP32: adds Wi-Fi, BLE and a text link to an LLM, with signed over-the-air updates and rollback. | C, ESP-IDF |
| [grok-chromatic-agent](https://github.com/pileofflapjacks1/grok-chromatic-agent) | Agent skill for building Game Boy Color homebrew with GB Studio and flashing it to the Chromatic. | Python, GB Studio |
| [grok-bot-platformer](https://github.com/pileofflapjacks1/grok-bot-platformer) | Original 50-level Game Boy Color platformer. Checked in an emulator only so far. | GB Studio |

### Apps

| Project | What it does | Stack |
|---|---|---|
| [MineGlobe3D](https://github.com/pileofflapjacks1/MineGlobe3D) | Interactive 3D globe of precious-metals mining companies, with live stock quotes, SEC EDGAR filings and an optional AI assistant. | React, Three.js, Python |
| [wirewise](https://github.com/pileofflapjacks1/wirewise) | Electrician simulator: wire a 3D house, read diagrams and diagnose faults. | Next.js, React Three Fiber |
| [PhoFinder](https://github.com/pileofflapjacks1/PhoFinder) | Find and review pho restaurants, rated on broth, meat, noodles and greens. Website and iPhone app from one codebase. | React, Express, Postgres, Capacitor |

---

## How I work

- **Write the success criteria before running the experiment.** Several of the research repos include preregistrations or predictions written first, and the results as they came out.
- **State scope and limits up front.** Every project says what it is *not*: not a medical device, not a replacement for checkCIF or a crystallographer, not financial advice.
- **Put safety in code.** Budget caps, confirmation gates and panic/undo are hard checks, not suggestions to a model.

Most of this work is early- to mid-stage. Issues, PRs and questions are welcome on any of it, and expert review of the crystallography work especially.
