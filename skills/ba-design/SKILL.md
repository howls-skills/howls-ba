---
name: ba-design
description: 'BA role: writes the design document for an approved SRS — module layout and directory tree, layering and dependency direction, the data model (tables, columns, keys), the API contract and error codes, the post-deploy verification checklist — at `.howl/ba/design/<slug>.md`, plus an ADR at `.howl/ba/adr/NNNN-<slug>.md` for every deviation from the defaults. Stack-agnostic: starts from the layout the repo already uses. Use after `ba-srs`, when starting a new project or a large vertical slice, when a change splits a module, adds a runtime/framework/database, extracts a service or breaks an API contract, or when asked "design this feature", "chốt kiến trúc", "thiết kế", "module layout", "API conventions", "write an ADR". Commands: `design <slug>` · `adr <title>`. Not for: requirements (ba-srs), task plans or code (dev-implement), test cases (tester-testcase), CI/CD or deployment (devops-pipeline, devops-deploy), UI visual design or DESIGN.md (ba-ui).'
argument-hint: "design <slug> | adr <title>"
---

# ba-design

Fixes module boundaries, the data model, the API contract and every deviation from the defaults **before** code
is written. Output is decisions and pointers, never code. The BA owns these files; developers read them and
never edit them — a design gap found during coding comes back through the PM.

Project overrides: if `.claude/skills/ba-design-x-*/SKILL.md` exists in the project, read it first; its rules
win over this file (naming: see pm-evolve (howls-pm) references/constitution.md).

## When to use

- After `ba-srs`, for every M/L feature: `design <slug>`.
- A new project or a large vertical slice: a layout must be chosen and the directory tree laid out.
- A proposal to split a module, change packaging, add a runtime/library/framework/database, or extract a
  standalone service: `adr <title>`.
- Not for: writing code, UI visual design (`ba-ui`), or an S change that stays inside one existing module and its
  contract (the SRS alone is enough).

## Input / Output

- **Input**:
  - the SRS `.howl/ba/srs/<slug>.md` (entities, lifecycles, roles, screens, endpoints); otherwise the user's
    requirement;
  - `.howl/dev/project.md` when present (the layout already in use) — missing on an existing repo → ask for
    `dev-codemap` (howls-dev) first;
  - stack signals detected from the repo (manifests, `CLAUDE.md` / `AGENTS.md`).
- **Output** (shown before written; inside a `pm-orchestrate` run, drafted in the plan file and persisted after
  Gate 1):
  1. `.howl/ba/design/<slug>.md` per [templates/DESIGN.template.md](templates/DESIGN.template.md): layout +
     directory tree (≤ 25 lines), layering, data model, API table, decisions, post-deploy checklist;
  2. an ADR at `.howl/ba/adr/NNNN-<slug>.md` for every deviation from the defaults
     ([templates/ADR.template.md](templates/ADR.template.md)).

## References to load

| Situation | File |
| --- | --- |
| Layout choice, directory tree, layering, API conventions, error codes, scalability, post-deploy chain | [references/module-architecture.md](references/module-architecture.md) |
| Writing the design document | [templates/DESIGN.template.md](templates/DESIGN.template.md) |
| Recording a deviation from the defaults | [templates/ADR.template.md](templates/ADR.template.md) |

## Rules

1. Existing repo → the existing layout and conventions are the default. Read them from `.howl/dev/project.md`;
   departing from them needs an ADR.
2. New repo → the simplest layout the detected ecosystem expects (one deployable, layered by folder). Splitting
   into more modules/packages/services needs a demonstrated independent artifact, lifecycle, contract or
   pipeline — and an ADR.
3. One-way dependency direction: `transport (HTTP/CLI/UI) → application service → domain → storage`.
   - Persistence models never travel through the API or an event contract; DTOs do.
4. Business rules (authorization, validation, state transitions) live in the application/domain layer, never
   only in the transport layer or the UI.
5. API conventions and error codes follow
   [references/module-architecture.md](references/module-architecture.md#api-conventions) unless the repo already
   has its own — then the repo wins and the reference is not cited.
   - Status vocabulary and roles come from `ba-srs`; never invent them here.
6. Data model: every table and column traces to an SRS field (`From SRS field`); a column with no SRS field is
   an Open question of the SRS, not a design choice. Testers read these names, so they are exact.
7. Changing the database, migration tool, auth model, framework, runtime version or production topology means
   stopping for a user decision and recording an ADR.
8. Every design ships with its post-deploy verification sequence; a design that cannot be verified is not
   finished. The sequence is run by `devops-monitor check <env> <slug>` (howls-devops) after a deploy.
9. ADRs: `.howl/ba/adr/NNNN-<slug>.md`, `NNNN` = next free number (4 digits). Status starts `Proposed`; only
   the user moves it to `Accepted`. Never edit an accepted ADR — supersede it.
10. A change after approval updates the design's Change log and is announced through the PM; never silently.
11. No code, no config files, no scaffolding. Never commit.

## Done report (< 30 lines)

One block headed `### Done — design`:

- File written (or "draft in plan file"); layout chosen (existing / default / ADR) and module count.
- Data model: tables N · columns N; migrations additive or destructive.
- API table: endpoint count, new vs changed; breaking changes (or none).
- ADRs written: path · status, one sub-bullet each (or none).
- Post-deploy checklist length.
- Open decisions waiting for the user (≤ 3) and the next phase.

## Previous / next phase

- Previous: `ba-srs`; `dev-codemap` (howls-dev) for the existing layout.
- Next: Gate 1 in `pm-orchestrate` (howls-pm) approves SRS + design + ADRs; then `dev-implement` (howls-dev)
  plans tasks from it, `tester-testcase` (howls-tester) takes table/column names from its data model.
