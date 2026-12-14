---
name: ba-design
description: 'Write architecture/data/API design doc at .howl/ba/design/<slug>.html and ADRs at .howl/ba/adr/.'
disable-model-invocation: true
argument-hint: "design <slug> | adr <title>"
---

# ba-design

Fixes module boundaries, the data model, the API contract and every deviation from the defaults **before** code
is written. Output is decisions and pointers, never code. Who edits and who reads: `pm-orchestrate` `## Roles`.

Project overrides: if `.claude/skills/ba-design-x-*/SKILL.md` exists in the project, read it first; its rules
win over this file (naming: see pm-evolve (howls-pm) references/constitution.md).

`<lib>` = `../howls-lib/scripts/` beside this skill (`HOWLS_LIB` overrides); requires the howls-lib skill installed.

## Input / Output

- **Input**:
  - the SRS `.howl/ba/srs/<slug>.html`, or a legacy `.md` of an older run read as is (entities, lifecycles, roles,
    screens, endpoints); otherwise the user's requirement;
  - `.howl/dev/project.md` when present (the layout already in use) — missing on an existing repo → ask for
    `dev-codemap` (howls-dev) first; not installed or skipped by the PM → read only what the feature touches and
    say so in the Done report;
  - stack signals detected from the repo (manifests, `CLAUDE.md` / `AGENTS.md`).
  - An S change, or an M / single-module CRUD feature that follows the existing repo layout with no ADR or complex
    state machine, needs no separate design file — put a Technical notes & Test seams section inline in the SRS
    instead.
  - Read `context.md` (when provided by the PM) before opening extra source files.
- **Output** (standalone: shown before written; inside a `pm-orchestrate` run: written at once with
  `howl:status` `draft`, approved at Gate 1); HTML pages created with `node <lib>/html-doc.mjs new <template>
  <dest> SLUG=<slug> TITLE=<title> DATE=<today> [NNNN=<n>] --lang <DOC_LANG> --apply`, then filled in, per
  [html-doc.md](../howls-lib/references/html-doc.md):
  1. `.howl/ba/design/<slug>.html` per [templates/DESIGN.template.html](templates/DESIGN.template.html): layout +
     directory tree (≤ 25 lines), layering, data model, API table, test seams, decisions, post-deploy checklist;
     figures: a module/layer `flowchart`, an `erDiagram`, a `sequenceDiagram` per key API call;
  2. an ADR at `.howl/ba/adr/NNNN-<slug>.html` per [templates/ADR.template.html](templates/ADR.template.html)
     when the ADR test passes (rule 9).

## References to load

| Situation | File |
| --- | --- |
| Layout choice, directory tree, layering, API conventions, error codes, ADR test, scalability, post-deploy chain | [references/module-architecture.md](references/module-architecture.md) |
| Writing the design document | [templates/DESIGN.template.html](templates/DESIGN.template.html) |
| Writing an ADR | [templates/ADR.template.html](templates/ADR.template.html) |
| Page structure, figures, meta | [html-doc.md](../howls-lib/references/html-doc.md) |

## Rules

1. Existing repo → the existing layout and conventions are the default. Read them from `.howl/dev/project.md`;
   departing from them is an ADR candidate (rule 9).
2. New repo → the simplest layout the detected ecosystem expects (one deployable, layered by folder). Splitting
   into more modules/packages/services needs a demonstrated independent artifact, lifecycle, contract or
   pipeline, and is an ADR candidate (rule 9).
3. Dependency direction and DTO rules:
   [references/module-architecture.md](references/module-architecture.md#layering-and-dependency-direction).
4. Business rules (authorization, validation, state transitions) live in the application/domain layer, never
   only in the transport layer or the UI.
5. API conventions and error codes follow
   [references/module-architecture.md](references/module-architecture.md#api-conventions) unless the repo already
   has its own — then the repo wins and the reference is not cited.
   - Status vocabulary and roles come from `ba-srs`; never invent them here.
6. Data model & API deltas: never duplicate the SRS's Fields or Endpoints tables — link SRS §3 / §8 and record only
   technical deltas (SQL types, indexes, constraints, exact table/column names, error codes). Every table and column
   traces to an SRS field (`From SRS field`); a column with no SRS field is an Open question of the SRS, not a design
   choice. Testers read these names, so they are exact.
7. Changing the database, migration tool, auth model, framework, runtime version or production topology stops
   for a user decision (an Open decision, rule 9 for the ADR).
8. Every design ships with its post-deploy verification sequence; a design that cannot be verified is not
   finished. `devops-monitor check <env> <slug>` (howls-devops) runs it after a deploy; a change that is never
   deployed (library, script, dev tool) lists the commands to run after merge instead.
9. ADRs: when to write one, length, numbering and status follow
   [references/module-architecture.md](references/module-architecture.md#adrs).
10. A change after approval updates the design's Change log and is announced through the PM; never silently.
11. No code, no config files, no scaffolding. Never commit.
12. `## Test seams`: per user-visible flow, the highest seam a test can drive (HTTP endpoint through the real
    guard chain, CLI entry, queue consumer), the dependencies that run for real locally vs the ones mocked (only
    what is outside the system), and one line "catches / misses"; aim for one seam per flow. Reviewed at Gate 1;
    dev writes tests only at these seams.

## Done report (< 30 lines)

One block headed `### Done — design`:

- File written (or "draft in plan file"); layout chosen (existing / default / ADR) and module count.
- Data model: tables N · columns N; migrations additive or destructive.
- API table: endpoint count, new vs changed; breaking changes (or none).
- ADRs written: path · status, one sub-bullet each (or none).
- Post-deploy checklist length.
- Test seams N (flows without one, if any).
- Open decisions, verbatim, in the SRS Open questions format (`ba-srs` rule 12).
- Next: Gate 1 (`pm-orchestrate`) approves SRS + design + ADRs; `dev-implement` (howls-dev) plans tasks from it,
  `tester-testcase` (howls-tester) takes table/column names from its data model.

