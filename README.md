<p align="center">
  <img src="docs/assets/prism-logo-dark.png" alt="Intersoft PRISM" width="520" />
</p>

# PRISM

**Principle-driven · Reviewed · Integrity-gated · Stewardship**

An operational governance layer for AI-assisted engineering on production and long-lived codebases.

PRISM is stack-agnostic. It does not prescribe a language, framework, or agent vendor. Instead, it defines the rules that keep AI-assisted changes safe to merge:

- **Separate authority.** The agent that writes code does not approve or merge it.
- **Prove blast radius.** Exit gates require executable evidence covering what could break, not just a passing unit test for the new line.
- **Isolate parallel work.** Concurrent agents run in separate workspaces and never mutate shared caches, databases, or environments.
- **Gate rule changes on humans.** Agents can draft edits to instructions, skills, or policy files, but cannot commit or publish them without explicit human approval.

## Why PRISM

Most teams hit the same failure modes as soon as AI agents move past throwaway prototypes:

| Failure mode | How PRISM stops it |
|---|---|
| An agent passes its own test, approves its own PR, and merges | Implementer, reviewer, and merger are separate roles. Merge judgment belongs to another seat, ideally a different model. |
| A change ships without behavioral tests, packaging, or docs | Every change class declares a companion set up front, anchored to an existing peer change in the repo. |
| Parallel agents poison a shared cache, port, or test database | Verification runs inside the task workspace. Writing to shared state is a serialized integration step. |
| Agents quietly rewrite `AGENTS.md`, skills, or lint suppressions | Rule files require human approval before commit. Suppressions require line-level justification in a reviewed ledger. |
| Work stops at "PR opened" while queues stall or trackers drift | The workflow does not stop at publish—the same claim, intake, merge, integration-tip proof, and per-criterion close gates run across the queue. |

These map to PRISM's four pillars (detailed in [PRISM-METHOD.md](PRISM-METHOD.md)): **Principle-driven**, **Reviewed**, **Integrity-gated**, and **Stewardship**.

## How it's layered

PRISM separates portable process rules from project-specific tooling so you never have to fork the core specification:

```text
Universal Code          Cryptographically sealed constitution (vendored verbatim)
  └─ Project Contract   AGENTS.md + PRISM-ANNEX-<project>.md (your stack, commands, gates)
       └─ PRISM Pack    PRISM-METHOD.md + PRISM-WORKFLOW.md (portable rules, Phases 0–7)
```

On conflict, higher layers win: Universal Code → local override → `AGENTS.md` → PRISM.

Build tools, test commands, CI analyzers, forges, and tracker paths live exclusively in your project's `AGENTS.md` and Instantiation Annex. A blank or unresolvable Annex entry is a stop, not a prompt for an agent to invent a tool.

## Quick start

### Option A: Guided onboarding (`prism-init` skill)

Use the [prism-init](skills/prism-init/SKILL.md) skill to onboard a new or existing repository in one pass. It vendors Universal Code with signature verification, copies the portable pack, scaffolds `PRISM-ANNEX-<project>.md`, wires `AGENTS.md`, and runs the initial verification checks from [PRISM-WIZARD.md](PRISM-WIZARD.md).

Link the skill into your global agent skills directory:

```bash
ln -s <path-to-prism>/skills/prism-init ~/.agents/skills/prism-init
```

### Option B: Manual setup

Follow [PRISM-WIZARD.md](PRISM-WIZARD.md) step by step:

1. Vendor Universal Code (`docs/policies/UC-EMBED-v1.0.2.md`) and `.hashseal/allowed_signers`, then verify the seal.
2. Copy the portable pack into your repository.
3. Copy [PRISM-ANNEX.md](PRISM-ANNEX.md) to `PRISM-ANNEX-<project>.md` and fill in your stack, proof ladder, and close-gate commands.
4. Wire your root `AGENTS.md` to reference the constitution, your annex, and the human rule gate.
5. Run Phases 0–7 (steps 1–36) from [PRISM-WORKFLOW.md](PRISM-WORKFLOW.md).

## What's in the box

| File | Purpose |
|---|---|
| [PRISM-METHOD.md](PRISM-METHOD.md) | Core model: authority hierarchy, four pillars, proportionality table, and proof without a compile step |
| [PRISM-WORKFLOW.md](PRISM-WORKFLOW.md) | Operational sequence: Phases 0–7, steps 1–36 (single item through queue-to-merge) |
| [PRISM-ANNEX.md](PRISM-ANNEX.md) | Blank instantiation template mapping portable gates to your repository's commands and paths |
| [PRISM-WIZARD.md](PRISM-WIZARD.md) | Step-by-step onboarding checklist for new and existing repositories |
| [PRISM-COMPARE.md](PRISM-COMPARE.md) | How PRISM complements spec-driven tools (OpenSpec, GitHub Spec Kit, BMAD) |

## Self-governance & verification

This repository uses PRISM to govern itself:

- Constitution: [docs/policies/UC-EMBED-v1.0.2.md](docs/policies/UC-EMBED-v1.0.2.md) (pinned signer key: [.hashseal/allowed_signers](.hashseal/allowed_signers))
- Root contract: [AGENTS.md](AGENTS.md)
- Filled annex: [PRISM-ANNEX-prism.md](PRISM-ANNEX-prism.md)

Verify the vendored Universal Code signature:

```bash
hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
