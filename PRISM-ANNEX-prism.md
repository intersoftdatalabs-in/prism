# PRISM Instantiation — `prism`

Filled annex for **this repository** (`intersoftdatalabs-in/prism`). Rows match the portable template in [PRISM-ANNEX.md](PRISM-ANNEX.md).

**Adoption level:** PRISM Fleet (Phases 0–7, steps 1–36)

## Core Annex

| PRISM element | `prism` |
|---|---|
| Constitution embed | `docs/policies/UC-EMBED-v1.0.2.md` (hashsealed; wins over global copies). Signer key `.hashseal/allowed_signers` (vendored from upstream `monkeyking-hq/universal-code`). From the repository root: `hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md`. |
| Root contract | `AGENTS.md` (personal override: gitignored `AGENTS.local.md`) |
| Rule-file classes (human gate) | `AGENTS*.md`, `PRISM-METHOD.md`, `PRISM-WORKFLOW.md`, `PRISM-ANNEX.md`, `PRISM-WIZARD.md`, `PRISM-ANNEX-*.md`, `docs/policies/UC-EMBED-*.md`, `.hashseal/allowed_signers` |
| Supported platforms | Cross-platform Markdown/Git (Linux, macOS, Windows); `hashseal` CLI 0.7.0+ |
| Workspace mechanism | Dedicated git worktree for parallel tasks; solo-on-primary permitted for maintainer. Local overrides: `AGENTS.local.md` (gitignored, never committed). Cleanup: `git worktree remove <path>` and `git worktree prune`. No shared artifact caches or databases. |
| Forge, change request, tracker | GitHub PRs and issues (`intersoftdatalabs-in/prism`); trusted authors: repo maintainers/collaborators |
| Integration branch and push policy | Integration branch `main`. Never push directly to `main` for unreviewed changes. No lease-less force-push (`--force-with-lease` only on feature branches). |
| Proof ladder — one item | Verify UC seal (`hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md`), confirm clean relative Markdown links between copy-pack files, and confirm `git diff` touches only scoped files. |
| Proof ladder — integration tip | On `main` tip: `hashseal check --require-signature --allowed-signers .hashseal/allowed_signers docs/policies/UC-EMBED-v1.0.2.md` and `git status -sb` clean. |
| Reviewer | Human maintainer (when not the implementer) or an independent AI reviewer seat (`mkd-code-review` or separate model). Reports stored in `docs/reviews/`. If GitHub blocks self-approval on a shared login, post a `COMMENT` LGTM containing the reviewed head SHA and reviewer identity. |
| Pattern memory | `docs/reviews/patterns.md` (create when the first recurring finding is harvested) |
| Close action | Use `Refs #N` in PR bodies; close with `gh issue close <N>` after step 35 tip proof with per-criterion evidence. |

## Fleet & Specialized Annex

| PRISM element | `prism` |
|---|---|
| Phase 7 cadence | Weekly manual pass by the human maintainer walking Workflow steps 23–36 against open issues and PRs. Wait bounds: 30-minute timebox per pass, 10-minute hard timeout per automated check, one retry with a different approach. |
| Phase 7 mapping | Workflow Phase 7 as written (steps 23–36) |
| Claim mechanism | Seat-start: assign issue on GitHub before starting Phases 0–6; unassign on non-publish exit |
| Forge wait policy | `none` (no remote CI configured yet) |
| Follow-up order | Oldest PR first; resolve all review threads on one PR before moving to the next. No union/cluster branches needed. |
| Triage debt and residuals | Product/portability fixes outrank editorial polish; maximum 3 residual issues filed per PR. |
| Live / UI proof | N/A — no UI or running application |
| Live-proof teardown | N/A — documentation-only governance repository with no runtime harness or server environment |
| Interactive-only fallback | N/A — all verification is CLI-scriptable |
| Cycle-verify human routing | `none` |
| Reviewable form | N/A — all sources are plain-text Markdown |
| Security analyzer and suppression ledger | N/A — Markdown-only repository with no executable code or CodeQL analyzer; step 34 is a known zero and nothing may be suppressed |
| Docs tree | Repository root (`README.md`, `PRISM-*.md`); smoke check via relative-link review and `hashseal check` |
| License rule | Apache-2.0 (`LICENSE`); no per-file header required in Markdown docs |
| Known contract drift | `none` |
