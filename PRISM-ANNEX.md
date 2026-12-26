# PRISM Instantiation Annex (template)

Project-specific bindings for the [PRISM Method](PRISM-METHOD.md) and [PRISM Workflow](PRISM-WORKFLOW.md). Copy this file into your repository, populate the rows for your adoption level (**PRISM Core** or **PRISM Fleet**), and leave `PRISM-METHOD.md` and `PRISM-WORKFLOW.md` unchanged. For initial setup, start with [PRISM-WIZARD.md](PRISM-WIZARD.md).

**Adoption levels**
- **PRISM Core (Phases 0–6, steps 1–22):** Fill all **12 Core Annex rows**. Fleet rows may be left marked `N/A — PRISM Core`.
- **PRISM Fleet (Phases 0–7, steps 1–36):** Fill all **27 rows (Core + Fleet & Specialized)**.

**Fill rules**
- Blank or unresolvable rows required for your adoption level stop dependent Workflow steps and require reporting the gap.
- Rows marked `(required)` cannot be `N/A`.
- `N/A` + reason means the capability does not apply to this repository.
- `none` means the capability applies and is currently empty (no drift, no CI wait, no human-QA step).
- Proof rows must contain exact runnable commands, not prose descriptions.

This repository's filled annex is [PRISM-ANNEX-prism.md](PRISM-ANNEX-prism.md).

## Core Annex (12 rows — required for PRISM Core and Fleet)

| PRISM element | Fill with |
|---|---|
| Constitution embed | Path to vendored, sealed Universal Code; pinned signer key file (upstream `allowed_signers`, vendored alongside UC); exact signature-verification command against that key (required). A digest-only check does not count. |
| Root contract | Primary repository contract file defining area and local overrides (required) |
| Rule-file classes (human gate) | Paths that require explicit human approval before commit (required) |
| Supported platforms | OSes, runtimes, and engines that portability checks must cover (required) |
| Workspace mechanism | Isolation method (worktree, clone, or copy); whether solo work may use the primary checkout; override seeding and checks (or `none` if no local override files exist); cleanup command; shared resources seats must not mutate (required) |
| Forge, change request, tracker | Where changes open, items are tracked, and trusted authors are resolved (required) |
| Integration branch and push policy | Base/integration branch name, branch protection rules, and whether force-push requires a lease/lock (required) |
| Proof ladder — one item | Static checks, tests, tiering (which changes may run affected scope) with full-suite exclusions, and isolated caches for Phases 0–6 (required) |
| Proof ladder — integration tip | Serialized proof commands run once on the integration tip per Phase 7 cycle at step 35 (required) |
| Reviewer | Independent role (not the implementer; the human owner is valid), review tool, sanitizer, report path, and approval/merge fallback if the forge blocks self-approval (required) |
| Pattern memory | Single canonical path for recurring findings; a path to create later is fine (required) |
| Close action | Close syntax, per-criterion evidence on the integration tip, and whether merging auto-closes items (required) |

## Fleet & Specialized Annex (15 rows — required for PRISM Fleet / Phase 7)

| PRISM element | Fill with |
|---|---|
| Phase 7 cadence | Who or what runs Workflow steps 23–36, how often, and where it is documented (a human maintainer is valid). Bound waits with a heartbeat or timebox, hard timeout, one retry with a different approach, and capped live-proof retries (required for Fleet) |
| Phase 7 mapping | `"Workflow Phase 7 as written"` (steps 23–36), or local names mapped to step numbers (required for Fleet) |
| Claim mechanism | How items are claimed, verified, expired, and released; queue-time vs. seat-start (required for Fleet) |
| Forge wait policy | Whether seats wait on remote CI/checks (or `none`) |
| Follow-up order | Order for draining in-flight threads and conflicts; whether conflicting changes may be combined per step 33 (or `none`) |
| Triage debt and residuals | How debt competes with product work; maximum residual items filed per change (required for Fleet) |
| Live / UI proof | Runtime/UI harness and verification tiers (or `N/A` + reason) |
| Live-proof teardown | How live harnesses and test environments are torn down (or `N/A` + reason) |
| Interactive-only fallback | Handling when no scripted proof path exists (or `N/A` + reason) |
| Cycle-verify human routing | Human-QA step following step 35 (or `none`) |
| Reviewable form | How binary or designer-generated sources are converted to reviewable text (or `N/A` + reason, e.g., all sources are text) |
| Security analyzer and suppression ledger | Alert source for step 34, suppression ledger path, and analyzer config (or `N/A` + reason: no analyzer, step 34 is a known zero, nothing may be suppressed) |
| Docs tree | Customer-facing documentation path and smoke check (or `N/A` + reason) |
| License rule | Header rule for new files (or `N/A` + reason) |
| Known contract drift | Any contract text that currently disagrees with this Annex (or `none`) |
