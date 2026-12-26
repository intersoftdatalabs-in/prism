# PRISM

**Principle-driven · Reviewed · Integrity-gated · Stewardship**

Portable governance for AI-assisted engineering on long-lived systems. PRISM is stack-agnostic: vendor Universal Code, copy the portable pack, fill the Instantiation Annex, and run Phases 0–7 (steps 1–36).

Start a new repository with [PRISM-WIZARD.md](PRISM-WIZARD.md).

## Copy-pack

| File | Role |
|---|---|
| [PRISM-METHOD.md](PRISM-METHOD.md) | Why: four pillars, proportionality, proof without a compile step |
| [PRISM-WORKFLOW.md](PRISM-WORKFLOW.md) | How: Phases 0–7, steps 1–36 (one item, then the queue) |
| [PRISM-ANNEX.md](PRISM-ANNEX.md) | Blank instantiation template (copy and fill; portable) |
| [PRISM-WIZARD.md](PRISM-WIZARD.md) | New-project wizard: vendor UC, fill annex, run steps 1–36 |
| [PRISM-COMPARE.md](PRISM-COMPARE.md) | Optional: how PRISM relates to OpenSpec, GitHub Spec Kit, and BMAD |

## This repository's instantiation

PRISM dogfoods itself here:

- Constitution: [docs/policies/UC-EMBED-v1.0.2.md](docs/policies/UC-EMBED-v1.0.2.md) (pinned signer key: [.hashseal/allowed_signers](.hashseal/allowed_signers))
- Root contract: [AGENTS.md](AGENTS.md)
- Filled annex: [PRISM-ANNEX-prism.md](PRISM-ANNEX-prism.md)

Verify the vendored Universal Code seal:

```bash
hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md
```

## Onboarding a repo (Skill)

Use the [prism-init](skills/prism-init/SKILL.md) skill to apply PRISM to a new or existing repository in one guided pass (vendor UC + seal check, copy the portable pack, scaffold `PRISM-ANNEX-<project>.md`, wire `AGENTS.md`, and run the Wizard §6 proofs).

To make it available across all workspaces:

```bash
ln -s /home/nate/workspaces/intersoft-workspace/prism/skills/prism-init ~/.agents/skills/prism-init
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
