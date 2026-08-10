# Linear work management — normative digest

Source: Notion "Gestión del trabajo en Linear - Ironside" (IRO-18, v1.3, 2026-07-23) and "Propuesta de plantillas para Linear". This digest exists for agents; on conflict, the Notion document governs.

## Hierarchy

```
Project        → deliverable with a start and end (groups issues, can span several cycles)
  └─ Milestone → phase within a large project (optional)
    └─ Issue   → scoped work one person completes within a cycle (default level)
      └─ Sub-issue → a component of an issue: separable steps or multiple PRs of one deliverable
```

- Work is logged at the lowest applicable level; most work is an individual Issue.
- Not organized by country: country is a label.

## Decomposition convention (user story → use cases)

- The parent issue is the user story: context, story, **general** acceptance criteria, the subdivision list, and an overview diagram.
- Each main flow is a use case and gets its own sub-issue (`caso-de-uso` template). Parallel flows = separate use cases.
- Technical enablers (shared infrastructure) are their own sub-issues, not use cases, and block (`blockedBy`) the use cases that depend on them.
- Cross-cutting failure handling is specified once (an infrastructure issue); use cases reference its guarantees.
- Never create QA issues with predefined test-case checklists: each tester decides what to test, to avoid biasing the validation criteria.

## Template usage rule

Every development issue starts with **Feature**, **Bug**, or **Improvement**. The **Use case** section is added only if the behavior has actors, decisions, or alternative paths that must be made explicit. **QA/Testing** only when validation deserves separate work; a simple validation lives in the original issue's acceptance criteria.

## Workflow states

Triage → Backlog → Ready for Start → In Progress (auto: branch) → In Review (auto: PR) → QA/Testing (auto: merge to staging) → Ready for Deploy → Released → Done. Canceled for discards.

- New issues are created in Triage (entry gate: team leader) or Backlog.
- No issue moves to In Progress without an estimate and acceptance criteria.
- No issue moves to Done without meeting its verification criterion.
- Blocking is a relation, not a state and not a label: set `blockedBy` on the blocked issue, plus a comment naming the cause and who is awaited. Verified 2026-08-10: the team has no `Bloqueado` state and no `Bloqueado` label, and the API rejects creating the label. A relation is also the right shape — blocking is orthogonal to progress, so the issue keeps its real pipeline state (an issue can be blocked *and* in QA/Testing) and the relation records which issue blocks it.
- Issues with no code skip In Review/QA/Deploy.

## Code review and QA assignment

Fixed triangular rotation among the three internal team members: each person reviews one teammate's code and does QA on a different teammate's work — never both roles on the same author.

| Author | Code review | QA |
|---|---|---|
| Alessandro López | Cristián | Ramón |
| Cristián | Ramón | Alessandro López |
| Ramón | Alessandro López | Cristián |

**QA ticket creation.** A QA sub-issue is created only on the parent issue — never on its internal sub-issues. Title: `QA <ISSUE-ID> — <short title>` (e.g. `QA IRO-81 — idempotent FSM shipped confirmation`). Its assignee is fixed per the table above and writes their own QA plan from `assets/qa-testing.md` — never the dev who built the parent issue.

**Create the QA sub-issue together with its parent, not later.** It is part of defining the work, so it exists from the start and is visible on the board while the parent is still being built. Creating it at QA time makes validation look like an afterthought and hides it from planning. If a parent issue reaches review without one, create it then and keep going — but the default is at parent creation.

**Code review has no separate ticket.** It is resolved by reassigning the same issue as it moves through states:

| Transition | Assignee |
|---|---|
| Backlog/Ready for Start → In Progress | The dev, self-assigned |
| In Progress → In Review | The triangle's reviewer for that author |
| Code review PASSES → stays In Review | Back to the ticket owner; the state does NOT change |
| QA sub-issue | The triangle's QA person for that author — fixed for the whole cycle |
| Happy path: passes all gates → Ready for Deploy | Back to the original dev; stays assigned through Done |
| Unhappy path: fails code review or QA | Back to the original dev; the issue returns to Ready for Start |

**Passing code review reassigns but does not advance the state.** The issue stays In Review and goes back to the ticket owner, because what remains is theirs: merging, or waiting on another PR in the chain. Only the merge to staging advances it to QA/Testing. Without this step an approved ticket sits with the reviewer, who has nothing left to do on it, and the board shows the wrong person as responsible.

**Posting the review on GitHub does not move Linear.** The `In Review (auto: PR)` and `QA/Testing (auto: merge to staging)` transitions declared above have been observed NOT firing. Whoever posts the review closes the Linear transition by hand, in the same sitting: reassign on approval, or send it back to Ready for Start on changes-requested. Check the issue's state history before assuming the team is not following the flow — the missing move is usually the reviewer's own.

**Do not merge onto a red staging build.** Before merging an approved PR, check that the last build of the target branch succeeded, and record the result on the issue. odoo.sh does NOT report build status back to GitHub — the merge commits carry zero `statuses` and zero `check-runs` — so a green PR page proves nothing and the only source of truth is the odoo.sh dashboard. Merging onto a red branch stacks deliveries on top of a broken one: on 2026-08-07 three merges landed on the same failure, two of them from work that never touched the failing module, and staging went three days without deploying while the board showed the issues in QA/Testing. If the target branch is red, the merge waits until it is green again.

**odoo.sh drops build logs after 24 hours.** When a build fails, capture the traceback the same day. Its generic message (`At least one test failed when loading the modules`) does not distinguish a failing test from a registry that will not load, so the log is the only way to know what actually broke.

## Priority

Defined **only during refinement** using the Eisenhower matrix; neither the source nor the hierarchy determines urgency. When creating issues, do not assign priority. Tie-break at equal priority: 1) customer experience, 2) internal operations, 3) rest.

## Estimation

By complexity (Fibonacci 1/2/3/5/8), not time. 8 = must be decomposed; no issue over 5 points enters a cycle without decomposition. The assignee proposes it, the team calibrates in refinement.

## Labels (required before Ready for Start)

Real names in Linear (verified 2026-07; they differ from the Notion manual in format — lowercase and a space after the colon — and in one name: `sys: data lake` instead of `sys:BigQuery`):

| Group | Real labels | Rule |
|---|---|---|
| Country | `CL`, `AR`, `MX`, `Global` | Can carry several; `Global` excludes countries |
| System | `sys: odoo`, `sys: shopify`, `sys: data lake`, `sys: infra` | Software being touched; multi-label allowed |
| Type | `Bug`, `Feature`, `Improvement` | Nature of the work |
| Source | `src:` group per the manual — verify real names in the UI before applying | Origin area |

**Tooling warning:** Linear's MCP (`list_issue_labels`) does NOT return labels grouped — only a flat root list. Never conclude a label doesn't exist because it's missing from that listing: verify with the user or in the UI before creating labels. Creating a label with a near-identical name to an existing grouped one produces silent duplicates.

There is no meta label for blocking: use the `blockedBy` relation (see Workflow states). Do not create new labels outside the standard without team agreement (the four groups in the table ARE the approved standard).

### Applying labels when creating/editing issues

- **Type**: always at creation (Feature/Bug/Improvement — matches the template used). Investigation issues carry the Type of the work they originate (a defect investigation → Bug; a capability investigation → Feature; an optimization investigation → Improvement).
- **System**: derivable from content — apply at creation. Multi-label allowed (an Odoo↔Shopify integration carries both). `sys: Otro` for third-party apps and sites; `sys: infra` for GCP/DNS/CI-CD.
- **Country**: `Global` when it affects all operations (typical for changes to shared Odoo code); a specific country only when scope explicitly says so. `Global` excludes country labels. If the country is "to be confirmed", do NOT label Country — resolve it in refinement.
- **Source** (`src:`): only when the request's origin area is known with certainty; never guess it. Usually filled in during refinement.
- API reminder: the `labels` parameter REPLACES the whole set — always include existing labels (Type) when editing.

## Key team rules

1. No work without an issue.
2. A development issue maps to one PR (one per sub-issue when decomposed), linked with `Fixes IRO-N`.
3. WIP limit: 1 issue per person; 2 only in the light (1-2 pts) + heavy (5-8 pts) combination.
4. A blocked issue = `blockedBy` relation + comment naming the cause and who is awaited.
5. An issue stuck in In Progress for more than one cycle without an update: gets decomposed or returns to Backlog.
6. Content language: neutral, professional Spanish.
