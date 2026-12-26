# PRISM Workflow

Operational runbook for executing work under the **[PRISM Method](PRISM-METHOD.md)**. This file defines the sequence, not the stack: every command, tool, path, and forge comes from the project's agent contract via the **[Instantiation Annex](PRISM-ANNEX.md)**.

- **Phases 0–6 (steps 1–22) — PRISM Core:** Take one claimed item from isolated workspace through publish.
- **Phase 7 (steps 23–36) — PRISM Fleet:** Run the same rules across the queue on the Annex cadence (a human maintainer walking it is valid).
- For new repositories, start with [PRISM-WIZARD.md](PRISM-WIZARD.md).

### Quick-reference card

| Stage | What must be true | Workflow steps |
|---|---|---|
| **Before editing** | Isolated workspace verified, UC seal passes, change class and human rule gate flagged, peer companion checklist written | 1–9 |
| **Before PR** | Production + companions together, workspace-local blast-radius proof green, docs smoke checked, independent review persisted | 10–17 |
| **Before merge** | Human approved any rule diff, no self-approval/self-merge, review threads resolved with mitigation (or deferred to residuals) | 18–20, 28–31 |
| **Before close** | Every acceptance criterion proven on the integration tip, finished umbrellas closed, workspace cleaned up | 21–22, 25, 35–36 |

If a step references a blank or unresolvable Annex row, stop and report the gap. Only explicit `N/A` or `none` entries skip an inapplicable capability.

**Terms**
- *Seat*: one agent or human session working in one workspace, either on a single item (Phases 0–6) or on the cycle (Phase 7).
- *Owned change*: an open change request opened by this project's runners (not by a human, and not held by another runner's active claim).
- *Parent*: the tracker item that a change or child item rolls up to. A *covering change* is an open change that already addresses that item.
- *Hot files*: files edited by several open changes, where parallel work is likely to conflict.
- *Residual*: a tracker item capturing out-of-scope or pre-existing leftovers, capped per change by the Annex.
- *Integration tip*: the head of the Annex integration branch after the cycle's merges.

---

## Phase 0 — Isolated workspace
1. **Use an isolated workspace for parallel work.** Create a dedicated worktree, clone, or copy from current upstream. Never share a workspace across concurrent tasks; check the Annex workspace row for whether solo work may use the primary checkout.
2. **Prove workspace identity.** Confirm the working-tree root matches the assigned workspace at turn start and again immediately before the first edit. Abort on mismatch.
3. **Seed local overrides.** Follow the Annex workspace row (skip only when it specifies `none`). If the primary checkout contains an override that the workspace lacks, stop before committing. Never commit overrides—their absence here does not mean none exist.

## Phase 1 — Bootstrap and classification
4. **Load governance.** Load the vendored Universal Code embed and verify its signature with the Annex command, then load the root contract. Stop if Universal Code is missing or the seal check fails.
5. **Resolve contract hierarchy.** For each area touched, apply: local override → area contract → root contract.
6. **Classify the change.** Name the change class, note whether user-facing docs apply, and decide **now** whether any rule, skill, prompt, or policy file will be edited. A yes arms the Phase 6 human gate for the rest of the task.
7. **Intake and claim check (shared queues).** Re-verify that the author is trusted, the scope is non-hostile and safe for unattended execution, the item is open and unclaimed by others, and no open covering change exists. Absorb only into an owned open change for the same parent; defer if another parent's open change owns shared hot files. Release this cycle's claim on any non-publish exit, and never clear another runner's active claim.

## Phase 2 — Companions
8. **Inspect a peer.** Find an existing change of the same class and inventory every artifact kind it touches: production code and public contracts (plus reverse dependents), unit/integration/end-to-end tests, packaging/installers/scripts with platform counterparts, and customer/operator docs.
9. **Write the closure checklist before editing.** Break oversized work into one or two vertical slices with companions included—never split changes by layer.

## Phase 3 — Implementation
10. **Implement production and companions together.** Keep diffs scoped, match surrounding style, and keep sources in reviewable text form (follow the Annex reviewable-form row for binary or designer assets). Do not run repo-wide formatting sweeps.
11. **Match production in tests.** Use production types and wiring in fakes/doubles, and restore any shared state in teardown.
12. **Maintain portability and safety.** Use the project's portable path/I/O APIs and honor license/copyright rules for new files. Never emit or commit secrets. Prefer read-only auth checks, and never use elevated or host-sharing sandboxes.
13. **Debug from the first failure.** Diagnose the root failure rather than chasing downstream cascade errors.

## Phase 4 — Blast-radius proof
14. **Climb the Annex proof ladder inside the workspace.** Run static checks, then affected or full tests per tiering rules, then reverse dependents for public-contract changes (record the result or `none`). Never skip tests, add no new warnings, and record exact commands, filters, and counts. Do not publish to or mutate shared resources consumed by other seats.
    - If no automated suite exists for the touched behavior, add characterization tests or record a residual. Never report "suite green" without executed tests.
    - If proof is only possible interactively, return *unverified — needs human proof*.
15. **Run a docs smoke check.** When customer-facing docs change, verify stable identifiers, links, and the project's doc build.

## Phase 5 — Independent review
16. **Run strict review via the Annex reviewer.** Unreviewable binary diffs fail review. A review tool run on the implementer's seat is evidence, not merge judgment—merge judgment belongs to a different seat or model. In-scope bug, missing-test, companion, and portability findings get one fix pass on the same change, followed by one re-review. Out-of-scope and pre-existing findings become residuals up to the Annex cap. Suppress only verified false positives, on the exact line, recorded in the suppression ledger. Sanitize every report before writing or pasting it.
17. **Persist the review.** Save the sanitized report in the permanent review location, summarize it in the change request, and harvest recurring findings into the canonical pattern memory.

## Phase 6 — Human gate, publication, follow-up
18. **Stop at the human gate if step 6 armed it.** Halt before commit, present the rule diff, and wait for explicit human approval. Product changes may proceed independently; rule files must not ride along unapproved.
19. **Publish after all gates pass.** Re-confirm that the tracker item is still open and claimed. Commit, push (never directly to the Annex integration branch; follow the Annex for history-rewrite locks), and open the change request with the review summary, exact proof commands and results, reverse-dependent check, and docs status (*updated* or *N/A* with reason). Never approve or merge your own change.
20. **Follow up on review comments.** Reply to each comment with the mitigation (commit, change, or backing test), resolve the thread, and re-check resolution state. Never resolve without a mitigation; leave residual-deferred threads open.
21. **Leave closing to the close gate.** A tracker item closes only when every acceptance criterion is met with evidence on the integration tip and no open child items, changes, or human sign-offs remain. Because an implementer's change is not on the integration tip yet, record progress on the parent tracker item (never in committed repo files) and leave it open. Closing happens at steps 25 and 36.
22. **Clean up the workspace.** Remove and prune the workspace on abort, merge/close, or turn end unless kept for active review fixes. Note either the removal or the reason for keeping it in the handoff.

## Phase 7 — Cycle

Run on the Annex cadence. In Phase 7, do **not** implement product diffs directly; drive items through Phases 0–6, merge only as a non-implementer, prove the integration tip once, and emit the cycle report. Bound waits so a single stuck item cannot starve the cycle (per Annex *Phase 7 cadence*: heartbeat or timebox, hard timeout, one retry with a different approach, capped live-proof retries).

23. **Sweep expired claims.** Release claims that have no open covering change. Never clear a live claim with an active owner.
24. **Preflight the skip matrix.** For each optional queue step (25 reconcile, 26 follow-up, 28 peer review, 29 drain, 33 conflicts, 34 security): skip only on a *known* zero; run when the count is *unknown* (never record unknown as zero). Build a one-per-parent implement queue from items that pass fail-closed intake (trusted author, non-hostile instructions). Do not seat untrusted or destructive items.
25. **Reconcile completed items.** Close items that already meet every acceptance criterion with evidence on the integration tip via the close gate (step 21). Close finished umbrella items with no open children, changes, or pending sign-offs. Reopen any unverified closes.
26. **Follow up on in-flight work before starting new seats.** On owned open changes, resolve merge conflicts first, then every unresolved review thread (reply with the mitigation, resolve, leave residual-deferred threads open). Follow the Annex for drain order and remote CI wait behavior. Finish one change before moving to the next.
27. **Triage the queue.** Prioritize product-facing work first; treat debt as a budgeted tax (quota and rotation in the Annex). Keep at most one open change per parent: absorb into an owned same-parent covering change, or defer when another parent's change owns shared hot files. Do not queue items whose only proof is interactive until the Annex defines a scripted path. For blocked items, seat an actionable prerequisite or record a human-owned blocker and yield. Claim each queued item (step 7) before starting Phases 0–6.
28. **Review ready changes from others.** Route changes from other agents or models to the Annex reviewer (step 16), who may approve and merge them. Never unattended-merge human-authored changes or unapproved rule diffs. The implementer identity never self-merges; if the forge blocks approval under a shared login, use the Annex reviewer fallback.
29. **Drain owned open changes.** Have the reviewer merge accepted work that is green on required proof. In-scope findings get one fix pass on the same change and one re-review (step 16). Track leftovers as capped residuals—do not bundle out-of-scope work into the PR.
30. **Run queued work.** Skip anything excluded by step 24. Each implement seat executes **Phases 0–6** on one claimed item and returns a structured record: item, change, exact proof commands and counts, reverse dependents, docs status, review result, and outcome. Run seats in parallel only when scopes and hot files are disjoint; serialize shared live harnesses. Verify workspace identity (steps 1–3) on every seat. On wait exhaustion, record a structured failure and continue.
31. **Merge clean changes from this run.** Merge via the reviewer using the same rule as step 28—never the implementer.
32. **Follow up on this run.** Apply step 26 to newly opened changes and any remaining blockers.
33. **Consolidate conflicts.** When open changes conflict with each other, either serialize them (merge one, update the other) or—if the Annex follow-up row permits—combine them into a single change that passes full blast-radius proof (step 14) *before* opening, then close the superseded changes.
34. **Address security findings.** Work through open alerts from the Annex analyzer by severity. Record dismissals only via the suppression ledger. Unknown alert counts fail open (run the audit); an `N/A` analyzer row counts as a known zero.
35. **Prove the integration tip once.** Run the Annex integration-tip proof ladder on the tip itself, not on individual change heads. Run live proofs only for surfaces inside this cycle's blast radius, and tear down live-proof environments per the Annex. Failures lead the next cycle. Run a post-tip human-QA step only if the Annex specifies one.
36. **Emit the cycle report.** Generate the report from the step 30 structured records, not freehand prose. Release unfinished claims, audit every close against step 21, and reopen any unverified ones. This ends the cycle.
