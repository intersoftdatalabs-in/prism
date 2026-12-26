# PRISM New-Project Wizard

Use this checklist to take a repository from zero to a runnable PRISM instantiation. **Universal Code** and **PRISM Core (Phases 0–6, steps 1–22)** are required for every repository; **PRISM Fleet (Phase 7, steps 23–36)** adds queue cycling for multi-worker or backlog-driven repos. Spec Kit, OpenSpec, and BMAD are optional.

Do not run Phases 0–6 on real work items until every row required for your adoption level is populated (`N/A` with a reason, or `none`, counts as filled; blank does not).

---

## 1. Vendor Universal Code (required)

PRISM's moral constitution is **Universal Code** (currently v1.0.2; record the version you vendor). Every PRISM repository vendors its own copy—a global or user-level file does not substitute.

1. Fetch the canonical file: [UC-v1.0.2.md](https://github.com/monkeyking-hq/universal-code/blob/main/UC-v1.0.2.md).
2. Store it in the repo **verbatim**, including its `hashseal` / signature frontmatter. Without that frontmatter, signature verification cannot run.
3. Vendor the signer's public key by copying upstream's [`.hashseal/allowed_signers`](https://github.com/monkeyking-hq/universal-code/blob/main/.hashseal/allowed_signers) into your repo. Do not trust the key embedded inside a signature block—a forger can embed their own.
4. Install the `hashseal` CLI using the installer referenced in the [Universal Code](https://github.com/monkeyking-hq/universal-code) repository.
5. Verify the signature against the pinned key:
   ```bash
   hashseal check --require-signature --allowed-signers <key file> <UC path>
   ```
   A digest-only check proves the text matches its own hash, not who signed it.
6. Record the UC path, key file, and exact verification command in **Constitution embed**. Seats re-run this command at Workflow step 4.

Stop if you cannot vendor a verified copy. PRISM does not run on an unstated ethics file.

## 2. Copy the portable pack

Keep these four files together (preserving relative links) and unchanged, except for updating the annex template's pointer:

| File | Role |
|---|---|
| [PRISM-METHOD.md](PRISM-METHOD.md) | Why: authority hierarchy, four pillars, proportionality |
| [PRISM-WORKFLOW.md](PRISM-WORKFLOW.md) | How: Phases 0–7, steps 1–36 |
| [PRISM-ANNEX.md](PRISM-ANNEX.md) | Blank template to copy and fill for your project |
| [PRISM-WIZARD.md](PRISM-WIZARD.md) | This onboarding checklist |

Copy `PRISM-ANNEX.md` to a project-named file such as `PRISM-ANNEX-<project>.md`. Keep `PRISM-METHOD.md` and `PRISM-WORKFLOW.md` pointing at the template. After copying, update the template's top pointer line to reference **your** repo's filled annex rather than a donor repository's filename.

Optional: copy [PRISM-COMPARE.md](PRISM-COMPARE.md). `README.md` is repository-specific; write your own or omit it. Do not copy `research/` or a donor repo's filled annex.

## 3. Write a root agent contract

Create or update the root instruction file your agent tools already load (`AGENTS.md`, `CLAUDE.md`, or equivalent) so it:

- Points to the vendored Universal Code, `PRISM-METHOD.md`, `PRISM-WORKFLOW.md`, and your **filled** annex
- Names local override files (personal identity/settings) and forbids committing them
- Defers stack-specific commands to the annex instead of forking `PRISM-METHOD.md`
- Specifies which extra analyzers, if any, block merge

Record its path in **Root contract**.

## 4. Fill the annex (Core first, Fleet when adopting Phase 7)

Walk through [PRISM-ANNEX.md](PRISM-ANNEX.md) top to bottom:

- **PRISM Core:** Fill all **12 Core Annex rows** with zero blanks. Fleet rows may be marked `N/A — PRISM Core`.
- **PRISM Fleet:** Fill all **27 rows** (Core + Fleet & Specialized). Proof rows must contain exact runnable commands, not prose descriptions.

Set **Known contract drift** to `none` until actual drift exists.

## 5. Configure Phase 7 (PRISM Fleet only)

Steps 23–36 in [PRISM-WORKFLOW.md](PRISM-WORKFLOW.md) are required only for **PRISM Fleet**. To make Phase 7 operational:

1. **Set the cadence** (for example: nightly, weekly, or every Friday).
2. **Assign the runner** (a human walking the checklist, or an agent that does not implement product diffs during Phase 7).
3. **Record both in `Phase 7 cadence`**, and map any local names (or `"Workflow Phase 7 as written"`) in **`Phase 7 mapping`**. Leaving `Phase 7 cadence` blank or `N/A` means the repository is at **PRISM Core**, not Fleet.

## 6. Run initial proofs

1. **One-item smoke test (Core & Fleet).** Run one trivial change through Phases 0–6: isolated workspace, annex-driven proof, independent review, human gate if rules changed, and publish without self-merge. The human owner counts as a valid reviewer when they did not implement the change.
2. **Cycle smoke test (Fleet only).** Run one Phase 7 pass (steps 23–36), even with zero work items. Confirm that claim sweeping, the skip matrix, integration-tip proof, and report generation all execute cleanly.
3. **Fail-closed intake check (Fleet only).** Verify that an untrusted or hostile tracker item is refused before seating. If the tracker is empty, test with a dummy item or document the concrete check you will enforce once items exist.

## 7. Done when

**PRISM Core**
- [ ] Sealed Universal Code and the pinned signer key are in-repo, the signature verifies with the recorded command, and the annex points to both
- [ ] `PRISM-METHOD.md` and `PRISM-WORKFLOW.md` are present unmodified
- [ ] All **12 Core Annex rows** are filled with no blanks
- [ ] Root contract points to Universal Code, PRISM, and the filled annex
- [ ] One-item smoke test has run once

**PRISM Fleet (in addition to Core)**
- [ ] All **15 Fleet & Specialized Annex rows** are filled with no blanks
- [ ] `Phase 7 cadence` and `Phase 7 mapping` are populated (steps 23–36 will actually run)
- [ ] Cycle smoke test and fail-closed intake check have each run once (or the empty-tracker check is documented)

Until the Core boxes are checked, PRISM is still intent. Do not tell agents the repository is "on PRISM."
