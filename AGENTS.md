# Agent Guidelines — PRISM

This repository follows **Universal Code v1.0.2** — read [docs/policies/UC-EMBED-v1.0.2.md](docs/policies/UC-EMBED-v1.0.2.md) (vendored; upstream `https://github.com/monkeyking-hq/universal-code`).

## Authority and Governance

1. **Universal Code** (vendored embed, verified against `.hashseal/allowed_signers`):
   ```bash
   hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md
   ```
2. **This contract** (`AGENTS.md`, plus gitignored `AGENTS.local.md` for personal overrides — never commit `AGENTS.local.md`).
3. **PRISM** (`PRISM-METHOD.md`, `PRISM-WORKFLOW.md`, and this repo's filled annex `PRISM-ANNEX-prism.md`).

On conflict: Universal Code → local override (`AGENTS.local.md`) → `AGENTS.md` → PRISM.

## Human Review of Rule Files (HARD GATE)

All core files in this repository (`PRISM-METHOD.md`, `PRISM-WORKFLOW.md`, `PRISM-ANNEX.md`, `PRISM-WIZARD.md`, `PRISM-ANNEX-prism.md`, `AGENTS.md`, and `docs/policies/UC-EMBED-v1.0.2.md`) are governance/rule files. Draft changes in the working tree, stop before commit, and obtain explicit human approval before committing or pushing.

## Verification

Follow [PRISM-ANNEX-prism.md](PRISM-ANNEX-prism.md) for all proof, review, and close-gate commands. Do not fork `PRISM-METHOD.md` or `PRISM-WORKFLOW.md` with repo-specific commands; put those only in `PRISM-ANNEX-prism.md`.
