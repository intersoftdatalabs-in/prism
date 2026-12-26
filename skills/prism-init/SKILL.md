---
name: prism-init
description: "Onboard a new or existing repository onto the PRISM governance model (Principle-driven, Reviewed, Integrity-gated Stewardship). Triggers on: apply PRISM, onboard repo to PRISM, set up PRISM, prism-init, instantiate PRISM, add PRISM governance."
---

# prism-init — Onboard a Repository onto PRISM

Walk a new or existing repository from zero to a verified PRISM instantiation following `PRISM-WIZARD.md`. Do **not** fork or edit `PRISM-METHOD.md` or `PRISM-WORKFLOW.md` with repo-specific commands; put all project answers in `docs/prism/PRISM-ANNEX-<project>.md` and `AGENTS.md`.

## Source of Truth

Resolve the PRISM source directory (`<prism-repo>`):
1. Prefer a sibling or workspace checkout of `intersoftdatalabs-in/prism` (e.g., `<workspace>/prism`).
2. Otherwise clone `https://github.com/intersoftdatalabs-in/prism` (or ask the user for its local path).

## Procedure

### 1. Inspect the target repository

Before editing anything, gather concrete facts from the target repo:
- **Project name** (`<project>`) and **primary language/stack** (e.g., Java/Maven, TS/Node, Python, Rust, docs-only).
- **Build, test, and lint commands** (e.g., `package.json`, `pom.xml`, `pyproject.toml`, `Cargo.toml`, `Makefile`).
- **Forge, remote, and integration branch** (`git remote -v`, default branch name).
- **Existing CI & security analyzers** (`.github/workflows/`, `.github/codeql/`, etc.).
- **Existing agent contracts** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.opencode/`, `.grok/`, `.kilocode/`).
- **Existing `.gitignore`** and **license file**.

### 2. Vendor Universal Code (required — fail closed)

1. Copy `<prism-repo>/docs/policies/UC-EMBED-v1.0.2.md` → `<target>/docs/policies/UC-EMBED-v1.0.2.md` **verbatim** (keep `hashseal` frontmatter intact).
2. Copy `<prism-repo>/.hashseal/allowed_signers` → `<target>/.hashseal/allowed_signers` **verbatim**.
3. Run inside `<target>`:
   ```bash
   hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md
   ```
   **Stop** if `hashseal` is missing or signature verification fails. Never proceed with an unverified ethics file.
4. Ensure `<target>/.gitignore` ignores `hashseal-bundle/` and `AGENTS.local.md`.

### 3. Copy the portable pack

Copy into `<target>/docs/prism/` without modifying `PRISM-METHOD.md` or `PRISM-WORKFLOW.md`:
- `PRISM-METHOD.md` (unmodified)
- `PRISM-WORKFLOW.md` (unmodified)
- `PRISM-ANNEX.md` (template)
- `PRISM-WIZARD.md` (checklist)
- Optional: `PRISM-COMPARE.md`

Do **not** copy any donor repo's filled annex (`PRISM-ANNEX-prism.md`, `PRISM-ANNEX-percussioncms.md`, etc.) or `research/` notes.

### 4. Scaffold and fill `docs/prism/PRISM-ANNEX-<project>.md`

1. Copy `docs/prism/PRISM-ANNEX.md` to `docs/prism/PRISM-ANNEX-<project>.md`.
2. Update **only** the pointer line in `docs/prism/PRISM-ANNEX.md`:
   `This repository's filled annex is [PRISM-ANNEX-<project>.md](PRISM-ANNEX-<project>.md).`
3. Pre-fill every row using Step 1 findings. Use exact runnable commands for proof rows (never prose descriptions).
4. Ask the human **only** for policy choices you cannot infer from the repo:
   - **Phase 7 cadence & owner** (who walks steps 23–36, how often, and wait bounds)
   - **Reviewer seat** (human maintainer, separate model, or CLI tool)
   - **Close action** (e.g., `Refs #N` + post-step-35 `gh issue close`, or `Fixes #N` + close audit)
   - **Debt quota / residual cap** (if applicable)
5. Confirm **zero blank rows**. Use `N/A — <reason>` only for non-`(required)` rows that do not apply, and `none` for applicable rows that are currently empty.
6. For **existing repos**: if current rules or CI conflict with PRISM, do **not** silently overwrite them — record the mismatch in **Known contract drift** until a human approves reconciling it.

### 5. Wire the root agent contract

Update (or create) `<target>/AGENTS.md` (or the contract file the repo's tools load, e.g., `CLAUDE.md`) with a concise **PRISM Governance** section that:
- Points to `docs/policies/UC-EMBED-v1.0.2.md` (with the `hashseal check --require-signature ...` command), `docs/prism/PRISM-METHOD.md`, `docs/prism/PRISM-WORKFLOW.md`, and `docs/prism/PRISM-ANNEX-<project>.md`.
- States conflict resolution order: Universal Code → local override (`AGENTS.local.md`, gitignored) → area/module contract → root contract → PRISM.
- Requires explicit **human approval before committing** rule-file changes (`AGENTS*.md`, `docs/prism/**`, `docs/policies/UC-EMBED-*.md`, `.hashseal/**`, agent prompts/skills).

### 6. Stop for human review (HARD GATE)

Present the drafted files and `Known contract drift` summary to the user. Do **not** commit or push rule files until the human explicitly approves.

### 7. First proofs checklist (Wizard §6)

After approval and commit, verify all three before telling agents the repo is "on PRISM":
- **One-item smoke:** run one trivial change through Phases 0–6 (isolated workspace, annex proof, independent review, PR without self-merge).
- **Cycle smoke:** run one Phase 7 pass (steps 23–36), even with zero work items, proving claim sweep, skip matrix, tip proof, and report all execute.
- **Fail-closed intake:** confirm an untrusted or hostile tracker item is not seated (or record the check to apply when the tracker is empty).
