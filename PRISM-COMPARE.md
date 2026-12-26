# PRISM vs. Spec-Driven Frameworks

Spec-driven frameworks define *what* to build. PRISM governs *how* agent labor moves safely to `main`.

They operate at different layers of the stack and compose cleanly.

## Comparison matrix

| Dimension | PRISM | OpenSpec | GitHub Spec Kit | BMAD |
|---|---|---|---|---|
| **Primary job** | Govern agent labor: authority, completeness, isolation, review, and merge gates | Capture a change: proposal → design → delta specs → tasks → archive | Capture a feature: constitution → spec → plan → tasks → implement | Simulate an agile team (analyst, PM, architect, SM, dev) to produce stories and code |
| **Scope** | Every change class across the workflow (Phases 0–7) | One named change (`openspec/changes/…`) | One feature (`.specify/` + `specs/…`) | Session personas and agile ceremony |
| **Artifacts** | `PRISM-METHOD.md`, `PRISM-WORKFLOW.md`, `PRISM-ANNEX.md`, `PRISM-WIZARD.md` | `proposal.md`, `design.md`, specs, `tasks.md` | `spec.md`, `plan.md`, `tasks.md`, checklists | Agent packs, stories, workflow YAML |
| **Verification / proof** | Blast-radius proof, companion sets, integration-tip proof (step 35), per-criterion close gate | Spec and task checkboxes (implementation happens separately) | Spec quality checklist, then implementation | Persona handoffs; proof depends on the dev agent |
| **Multi-worker / queue** | Built in (Phase 7: claim/release, fail-closed intake, bounded waits) | None | None | Multiple personas in one thread, not isolated parallel workspaces |

## How the layers stack

```text
Universal Code          Moral constitution (vendored, signature-verified)
PRISM                   Operational governance for agent labor
Project contract        AGENTS.md + PRISM-ANNEX-<project>.md
OpenSpec / Spec Kit     Optional: product spec and task breakdown for one increment
Code + proof            The change request and its verification evidence
```

### GitHub Spec Kit

Turns natural language into a stakeholder spec (what/why), technical plan, and task DAG. Its constitution constrains *product* decisions, not operational safety. It does not enforce workspace isolation, companion completeness, independent merge review, or a close gate.

### OpenSpec

Structures change-scoped development: explore before coding, write change artifacts, apply the change, and archive delta specs into main specs. It prevents coding directly from chat, but a completed `tasks.md` still does not guarantee blast-radius proof or prevent a layer-split change missing tests, packaging, or docs.

### BMAD

Uses role-based personas (analyst, PM, architect, scrum master, developer) to sharpen discovery and story writing. It provides ceremony for ideation, not portable verification gates, workspace isolation, or independent merge control.

### PRISM

Enforces operational rules regardless of how a requirement was authored: constitution → project contract → portable gates. It covers change-class completeness, workspace-local proof, human approval for rule diffs, reviewer-held merges, and queue discipline. It does not invent user stories, data models, or product specs.

## Choosing the right combination

- **Use PRISM on every change**, including small fixes and refactors that do not warrant a spec tree.
- **Pair with OpenSpec or Spec Kit** when product requirements are ambiguous and the team needs a shared what/why before implementation.
- **Pair with BMAD** when persona-driven discovery helps shape requirements, then run the resulting implementation through PRISM gates.

Keep the boundary clean: do not embed PRISM labor gates inside a Spec Kit constitution or an OpenSpec `rules:` block. Operational gates belong in `PRISM-METHOD.md`, `PRISM-WORKFLOW.md`, and your project's Instantiation Annex so they apply uniformly even when no feature spec exists.

To instantiate PRISM in a new or existing repository, start with [PRISM-WIZARD.md](PRISM-WIZARD.md).
