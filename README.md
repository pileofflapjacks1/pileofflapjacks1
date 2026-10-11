# Hi, I'm Joe

I build open tools at the intersection of **AI**, **crystallography**, and **agent systems**.

## Flagship projects

### [grok_phase_solver](https://github.com/pileofflapjacks1/grok_phase_solver)
Open physics / AI phasing assistant for the X-ray crystallography phase problem.

- Classical solvers (charge flipping, HIO, RAAR, direct methods) + hybrid AI-PhaSeed and partial-phase paths
- Scientist-friendly CLI (`gps-solve`) that outputs density maps, peaks, and Olex2-ready trial models
- Honest scope: best on small molecules with good resolution; not a general protein ab initio solver
- Published on PyPI: `pip install grok-phase-solver`

### [agent-ledger](https://github.com/pileofflapjacks1/agent-ledger)
Reference ledger for agent spend caps, escrow, and reputation from settled jobs only.

Hard refusals for per-job / daily caps, approval thresholds, and freezes. Hash-chained audit log. Not an xAI product — a focused library for agent budgets.

### Neura suite (simulator-first, computer-side only)

| Project | What it is |
|---------|------------|
| [NeuraShell](https://github.com/pileofflapjacks1/NeuraShell) | Control plane for high-bandwidth intent: modes, panic/undo, ARM gate, profiles. Live demo. |
| [neurarobobridge](https://github.com/pileofflapjacks1/neurarobobridge) | Safe neural-intention → robot command middleware (simulator-first, humanoid-ready). |
| [neuraguard](https://github.com/pileofflapjacks1/neuraguard) | Continuous neural-state firewall for intention streams (research/simulation). |

All of the above are explicitly **not** implant software, medical devices, or affiliated with Neuralink.

## Other work
- [grok-fairness-layer](https://github.com/pileofflapjacks1/grok-fairness-layer) — AI-powered fairness scoring for high-demand queues and bot defense
- CRISPR Capital desk tools and related research prototypes

---

Most of my public work is early-to-mid stage research and tooling. The phase solver is the most mature. Feel free to open issues or PRs on anything that looks useful.
