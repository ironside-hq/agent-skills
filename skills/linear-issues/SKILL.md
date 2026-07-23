---
name: linear-issues
description: "Trigger: Linear issue, sub-issue, ticket, IRO-, use case, user story, create issue in Linear. Create Ironside Linear issues following team templates and hierarchy rules."
license: Apache-2.0
metadata:
  author: "alopezm-ironside"
  version: "1.1"
---

## Activation Contract

Apply when creating or editing issues, sub-issues, or use-case specifications in the Linear team "Ironside Development" (IRO-*), or when embedding diagrams in Linear descriptions.

## Hard Rules

- Never create issues from one-line initiatives, vague bullets, or unscoped requests. If Contexto, Alcance, or Criterios de aceptación cannot be filled with real, confirmed information, STOP and discuss scope with the user first — the initiative may already be designed, in progress, or solved. Placeholder content ("A definir en refinamiento") is not acceptable issue content.
- Requirements are gathered, never guessed. Do not infer business context, impact, or scope that the source material does not state.
- Sub-issues ARE the normal decomposition of one large deliverable: a big feature gets its use-case sub-issues, technical enablers, and separately reviewable PR slices from the start (e.g. a parent user story with one sub-issue per use case). Create them whenever a single deliverable exceeds one person/one PR of work.
- What is never created proactively: Linear Projects, milestones, and umbrella issues whose only purpose is grouping INDEPENDENT deliverables — that is a Project in disguise. Such structure exists only when the team decides its absence hurts the board; until then, independent deliverables stay as flat issues.
- Write all issue content in neutral, professional Spanish — that is the team's working language for tickets, independent of this skill's own English documentation.
- No internal jargon without explanation: repo-internal terms (SDD slice numbers, codenames, phase labels) never go in titles, and in descriptions only with a note explaining the term and citing its source. Every issue must be workable by someone who never read the source repo or conversation.
- Every development issue starts from one template: `assets/feature.md`, `assets/bug.md`, or `assets/improvement.md`. Fill every section; drop none.
- One use case = one main flow. Parallel flows (e.g. shipping vs pickup) are separate use cases, each in its own sub-issue built from `assets/caso-de-uso.md`.
- The parent issue (user story) holds only: context, user story, general acceptance criteria, the subdivision list, and an overview diagram. Detailed flows live in the sub-issues.
- Technical enablers (infra, outbox, tooling) are sub-issues, not use cases. Wire real `parentId` and `blockedBy` relations — prose mentions are not relations.
- Never create QA issues with predefined test-case checklists: testers choose their own tests to avoid biased criteria. Verification expectations (environment, evidence) stay in each issue's Verificación section.
- **QA sub-issue**: create it only on the parent issue, never on internal sub-issues. Title it `QA <ISSUE-ID> — <short title>`, linked as a sub-issue. Its assignee (fixed for the whole cycle, per the review/QA rotation) writes their own QA plan from `assets/qa-testing.md` — never the dev who built the parent issue.
- An Improvement without a measurable baseline and target is a hypothesis, not ready work — do not create it as an Improvement.
- Mermaid diagrams must pass `references/mermaid-linear.md` before embedding.
- Do not set priority (refinement-only, Eisenhower) and do not assign people unless asked. Leave new issues in Triage/Backlog — the review/QA rotation in `references/linear-workflow.md` only applies once work starts.
- Labels (Fuente/País/Sistema/Tipo) and estimate are required before Ready for Start; issues above 5 points must be decomposed. One dev issue ↔ one PR (`Fixes IRO-N`).

## Decision Gates

| Situation | Action |
|---|---|
| New behavior or capability | `assets/feature.md` |
| Defective behavior to correct | `assets/bug.md` |
| Measurable reduction of friction/cost/risk | `assets/improvement.md` |
| Flow with actors, decisions, or alternative paths | Use case — one sub-issue per main flow |
| Validation deserving separate scoped work | `assets/qa-testing.md` — scope and risk only, never a prescriptive test list |
| Question, not work | Not an issue — discuss instead |

## Execution Steps

1. Search Linear for duplicates before creating anything.
2. Pick the template from `assets/` and complete it in Spanish.
3. For multi-flow work: create the parent user story, then one use-case sub-issue per main flow plus technical sub-issues; set `parentId`, `blockedBy`, and `relatedTo`.
4. If the parent issue needs QA, create its QA sub-issue per the naming rule above — never one per internal sub-issue.
5. Embed diagrams only after applying `references/mermaid-linear.md`; ask the user to confirm the diagram renders.
6. Report what was created and any template deviation.

## Output Contract

Return: issue identifiers with URLs, the hierarchy (parent → sub-issues), relations set, and any deviation from the templates with its reason.

## References

- `references/linear-workflow.md` — normative digest: hierarchy, states, entry gate, priority, estimation, WIP, labels, review/QA rotation, team rules.
- `references/mermaid-linear.md` — mermaid compatibility rules for Linear's renderer.
- `assets/feature.md`, `assets/bug.md`, `assets/improvement.md`, `assets/qa-testing.md`, `assets/caso-de-uso.md` — team templates, written in Spanish (source: Notion "Propuesta de plantillas para Linear", IRO-18).
