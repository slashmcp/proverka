# Proverka

**Recording is free. Proof is the product.**

Anyone can record an agent skill now — the labs give it away. What nobody does is check that the skill still works next month, when the website has changed and the agent is confidently doing the wrong thing.

Proverka is the verification layer for agent skills:

- **Verify** — recorded skills are re-run cold, unattended, against their declared success criteria on the live web. A skill's own report is never trusted; only the run counts.
- **Watch** — verified skills are re-checked on a schedule. Drift is caught when it happens, not when someone's agent fails in production.
- **Repair** — a failed check produces a proposed fix as a diff. Nothing changes without human approval, and a patched skill is re-verified cold before its stamp returns.
- **Port** — skills carry their receipts to any runtime: OpenClaw, Claude Code, Hermes, Codex, and the wider Gauntlet set.

When a skill breaks, the response is a protocol, not a missing stamp: point-of-use warning in the runtime, rollback to the last verified version, and a revocation that travels the receipt network.

## Status

Landing site live at [proverka-zeta.vercel.app](https://proverka-zeta.vercel.app/). The 30-day Phase 1 drift study (12 skills, daily cold runs) is the next milestone; its survival data is the product's founding evidence.

## This repository

The public face of Proverka: the static site (both the human surface and the agents surface) plus brand assets. The verification workers run on Nebius, with hosted inference calling Token Factory directly.

## License

MIT — see [LICENSE](LICENSE).
