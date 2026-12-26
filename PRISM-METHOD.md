# PRISM Method

**Principle-driven · Reviewed · Integrity-gated · Stewardship**

PRISM is an operational governance model for AI-assisted engineering on production and long-lived codebases. Agents operate under human authority and objective exit gates so that incomplete work, unreviewed rule drift, and unverified claims are caught before they reach `main`.

The model is stack-agnostic and supports two adoption levels:

- **PRISM Core (Phases 0–6, steps 1–22):** Full single-item governance—vendored Universal Code, isolated workspace, peer companions, blast-radius proof, independent review, human gate on rule files, no self-merge, and per-criterion close gate. Requires the **12-row Core Annex**.
- **PRISM Fleet (Phases 0–7, steps 1–36):** Everything in Core, plus Phase 7 queue cycling, claim/release discipline, multi-worker triage, conflict consolidation, and structured cycle reporting. Requires all **27 rows (Core + Fleet & Specialized Annex)**.

Without vendored Universal Code and the filled rows for its adoption level in [PRISM-ANNEX.md](PRISM-ANNEX.md), PRISM is intent rather than executable instructions. For new repositories, start with [PRISM-WIZARD.md](PRISM-WIZARD.md).

**Layering.** This document explains *why* the rules exist. [PRISM-WORKFLOW.md](PRISM-WORKFLOW.md) defines *how* work executes (Phases 0–6 for PRISM Core; Phase 7 added for PRISM Fleet). The [Instantiation Annex](PRISM-ANNEX.md) binds both to a specific repository. Build tools, frameworks, reviewers, forges, trackers, and doc paths are named only in the Annex and the project's agent contract. For how PRISM fits alongside OpenSpec, GitHub Spec Kit, and BMAD, see [PRISM-COMPARE.md](PRISM-COMPARE.md).

---

## Authority

1. **Universal Code** is the required moral constitution. Its Supreme Principle (prevent physical harm to humans) overrides everything else. Vendor a signed copy inside the repository so it takes precedence over older global copies. Keep it verbatim and **verify** its signature against a pinned signer key rather than relying on the embedded key or a bare hash. A project without a vendored copy has not instantiated PRISM.
2. **The project's agent contract** (root, area, and local instruction files) is the binding instantiation. Resolution order within the contract is: local/personal override → area contract → root contract.
3. **PRISM** is the portable governance layer. On conflict: constitution → project contract → PRISM.

A blank or unresolvable Annex row is a stop condition. Report the gap instead of inventing a substitute tool, path, or gate (see fill rules in [PRISM-ANNEX.md](PRISM-ANNEX.md)). If the Annex and the contract disagree, the contract wins until a human-approved change reconciles them; record known drift explicitly in the Annex.

---

## The Four Pillars

### 1. Principle-driven

- Every session starts under Universal Code. All ten foundational principles apply; day-to-day engineering most frequently turns on **truthfulness** (verify before asserting—an unverified "done" is false witness), **stewardship**, **restraint**, and **accountability**.
- When principles conflict: apply the Supreme Principle first, then choose the path that best protects human safety and dignity. Do not look for loopholes. When refusing an action, explain clearly and offer a lawful alternative.
- Treat legacy systems as living environments. Do not assume modern conventions or introduce parallel patterns without reason.

### 2. Reviewed — separation of authority

No agent grades its own homework, merges its own change, or rewrites its own rules.

- **Humans own the rules.** Agents may draft edits to instructions, skills, prompts, tool-host rules, or pattern memory, but must not commit or publish them until a human owner approves the diff.
- **Implementer opens; someone else merges.** Implementer, reviewer, and merger are separate authorities. A review tool run on the implementer's seat produces *evidence*, not merge judgment. Merge approval belongs to a different seat—ideally a different model. Never unattended-merge human-authored changes or unapproved rule diffs. Extra analyzers block merge only when the contract says they do.
- **Findings converge instead of looping.** In-scope findings receive one fix pass on the same change, followed by one re-review. Out-of-scope and pre-existing issues become capped residual items—tracked explicitly rather than silently dropped or allowed to block an in-scope merge.
- **Reviews are durable.** Sanitize reports (strip local paths, provider IDs, and credential names), store them in a permanent repository location, and summarize them in the change request. A one-line approval is not a review.
- **One canonical pattern memory.** Capture recurring review findings in a single designated location. Any other copies should be pointers or mirrors with an explicit sync owner.

### 3. Integrity-gated — objective exit criteria

Verification depth scales with the **change class**. Work stops until the exits for that class pass.

- **Companion completeness.** Identify the change class, inspect a peer change of the same class, and deliver the full companion set together: production code, behavioral tests, packaging/distribution updates, and user/operator documentation when behavior is user-facing. One unit test for a new helper is not a complete companion set. Ship slices vertically rather than splitting layers across PRs.
- **Blast-radius proof.** Prove what could break, not just what was added, using the strongest executable checks the stack supports (see *Proof without a build*). Do not skip tests to green a handoff, and introduce no new warnings. For public-contract changes, verify known reverse dependents and record the result (`none` only when inapplicable). The Annex defines the integration-tip command (Workflow step 35).
- **Tiered verification with explicit exclusions.** Affected-scope runs are sufficient per seat only where the Annex proof ladder allows. Changes touching shared runtime contexts, shared static/global state, or public cross-boundary contracts always require the full suite per seat.
- **Isolation.** Run proofs inside the task workspace. Do not publish to or mutate shared resources consumed by other seats (artifact caches, package stores, databases, running servers, ports, or published environments). Writing to shared state is a serialized integration step, even when a seat appears to run alone.
- **Tests match production.** Fakes and test doubles must use production types and wiring. Any shared state stubbed during a test must be restored in teardown.
- **Portability.** Paths, I/O, and required scripts must work on every platform and runtime declared in the Annex, and only those.
- **Credential and host safety.** Never print, commit, or round-trip secrets (writing a redacted placeholder back destroys the real credential—stop and report instead). Prefer read-only auth checks and never switch credentials unasked. Do not run elevated or host-sharing sandboxes; evidence produced inside them is invalid.
- **User-facing documentation.** User-visible changes ship with customer-facing docs; internal notes do not substitute. Handoffs mark docs as *updated* or *N/A* with a reason.
- **Suppression hygiene.** Suppress only verified false positives, on the exact line, with the correct rule ID and a justification recorded in the designated ledger. Reviewers re-verify every suppression; an unjustified suppression blocks merge. Dismiss re-flagged alerts by referencing the ledger rather than adding duplicate suppressions.
- **Close gate.** Closing a tracker item requires evidence for *every* acceptance criterion on the integration tip; quantitative criteria require concrete numbers. Umbrella items stay open across partial slices and close only when no open children, changes, or human sign-offs remain. Reopen unverified closes.
- **Queue discipline.** Claim work before starting and release the claim on exit; never clear another runner's active claim. Unknown counts run rather than defaulting to zero. Untrusted or hostile intake is never seated. Bound every wait so a single stuck item cannot starve the queue. Generate handoffs and reports from structured records rather than freehand prose. See Workflow Phase 7 for the full mechanics.

### 4. Stewardship — durable, portable governance

- **Vendor-neutral home.** When multiple AI hosts operate on the same repo, keep shared agents, skills, prompts, and policy in one neutral location so every host follows the same contract.
- **Single source of truth.** Maintain one canonical definition per rule; mirrors point to it, and the contract names which copy wins.
- **Tracker-resident progress.** Track multi-slice status on the parent tracker item rather than in committed status files that create merge conflicts across concurrent changes.
- **Generalize over patch.** When a governance gap appears, tighten the change-class rule instead of leaving a one-off ticket footnote.
- **One workspace per parallel task.** Keep workspaces isolated, seed uncommitted personal overrides from the primary checkout, verify workspace identity at start and before edits, and clean up on completion or abort.
- **The workflow does not end at publish.** Opening a change request is an intermediate step. The same gates continue through Phase 7: independent merge, integration-tip proof, close gate, and residual tracking.

---

## Proof without a build

Stacks without a compile step, headless test runner, or text-native source format do not bypass these gates. "No build" never means "no proof"; interpreted code still requires executed tests. The Annex proof ladder (Workflow step 14) and integration-tip row (step 35) specify how each stack satisfies these checks.

- **No test suite yet.** Add characterization tests around the touched behavior before modifying it, or record the coverage gap as a residual. Never report "suite green" when no suite ran.
- **Interactive-only proof.** If a change can only be verified inside an IDE, editor, or device with no scripted path in the Annex, report it as *unverified — needs human proof*.
- **Reviewable form.** Changes must be reviewable as text. Binary or designer-generated assets require a text-serialized form or an Annex-approved review method; an unreviewable diff fails review.
- **Isolation without build artifacts.** When there are no compiled artifacts, isolation applies to the mutable resources the stack does use (databases, dev servers, published environments, shared configuration).

---

## Proportionality and deliberate non-gates

| Change class | Required gates |
|---|---|
| Product / API / UI / config | Full closure: peer companions, behavioral tests, isolated blast-radius proof, user-facing docs, independent review |
| Internal fix / pure refactor | Regression or behavioral tests, isolated blast-radius proof, independent review; docs *N/A* with reason |
| Trivial / docs-only / typo | Targeted verification, clean diff, and independent review (may be lightweight) |
| Agent rules / skills / prompts / policy | Draft in the working tree → independent review → **human approval before commit** |

Proof depth and doc requirements scale with change class, but no change class skips independent review. Product-facing work outranks debt in the queue (Workflow step 27).

**Non-gates:** PRISM gates correctness, completeness, isolation, and portability. Repo-wide formatting sweeps and cosmetic churn are excluded to keep diffs small and reviewable.

---

## Failure modes PRISM prevents

| Recurring failure | Countermeasure |
|---|---|
| "My test passed" while the wider suite or shared runtime fails | Tiered verification with full-suite exclusions; tests use production types and wiring |
| Core change ships without packaging, end-to-end coverage, or docs | Peer discovery and a companion checklist written before editing |
| Agent rules quietly change or real findings get suppressed | Human rule gate; reviewer-verified suppression ledger |
| Implementer approves or merges its own change | Implementer opens; a different seat or model merges |
| Works locally, fails on another supported OS or runtime | Portability gate covering declared paths, I/O, and scripts |
| Parallel seats poison a shared cache or database | Workspace-local proof; shared state writes are serialized integration steps |
| One increment splits into conflicting layer-wise PRs | Vertical slices; one covering change per parent; conflicts serialized or consolidated |
| Unknown counts treated as zero, or untrusted intake seated | Optional queue steps fail open; author and hostile-instruction checks fail closed |
| "Suite green" reported when no tests actually executed | Proof ladder; unverified work is explicitly reported as unverified |
| Trackers closed early or left open after completion | Per-criterion close gate on the integration tip; finished umbrellas close; reports reopen unverified closes |
| Fix pushed while review threads stay open or bare-resolved | Reply with the mitigation before resolving; leave deferred threads open |
| Workspaces pile up or stuck seats starve the cycle | Remove workspaces on completion; Annex cadence bounds waits |
