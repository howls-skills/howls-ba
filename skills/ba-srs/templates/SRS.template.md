---
title: <Feature title>
type: feature          # feature | bugfix | refactor | chore
size: M                # S | M | L
created: YYYY-MM-DD
status: draft          # draft | approved | in-progress | done
---

# SRS: `<slug>`

> Persisted to `.howl/ba/srs/<slug>.md` after approval. Body ≤ 1 page (Fields table excluded).
> Delete sections that do not apply and every `>` guidance line once filled in.

## 1. Intent

One complete sentence: who needs what, and why now — the user's words, not the implementation. Then ≤ 2
sentences of context: what manual process or current behaviour it replaces.

## 2. Boundaries

- **Always**: <behaviour that must keep holding, e.g. existing permission gating unchanged>
- **Ask first**: <changes that need a user decision before doing them>
- **Never**: <explicitly out of scope, e.g. no schema change, no new navigation entry>
- **Source**: <SRS §… / mockup / the user's words justifying every field, label or rule touched>

## Terms

> Only project-specific terms with synonyms in the sources or likely confusion; omit when empty.

| Term | Definition | Avoid |
| --- | --- | --- |
| `<term>` | <one line> | <synonyms never used> |

## 3. Entities

| Entity | Description | Business key | Owner |
| --- | --- | --- | --- |
| `<Entity>` | <one line> | `code` + `year` | <module / service> |

### Fields

> One row per field an interface carries. No row → no column, no DTO field, no form field.

| Entity | Field | Type / length | Required | Source |
| --- | --- | --- | --- | --- |
| `<Entity>` | `code` | text 50 | yes | SRS §2.1 #1 |

## 4. Lifecycle & states

> Each aggregate has its own enum; values from `ba-srs/references/status-vocabulary.md`.

```text
<Entity> : DRAFT -> PENDING_APPROVAL -> RETURNED / APPROVED
```

## 5. Transitions

| Action | From → to | Role | Required data | Audit event |
| --- | --- | --- | --- | --- |
| `submit` | `DRAFT` \| `RETURNED` → `PENDING_APPROVAL` | `SUBMITTER` | ≥ 1 item | `<ENTITY>_SUBMITTED` |

## 6. Roles → capabilities

| Action | `VIEWER` | `EDITOR` | `SUBMITTER` | `REVIEWER` | `ADMIN` |
| --- | --- | --- | --- | --- | --- |
| `VIEW` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `EDIT` | — | ✓ | ✓ | — | ✓ |

Role mapping: <project role/group → capability role>. Data scope: <per role>. Each record returns
`allowedActions` + `version`.

## 7. Audit events

`<ENTITY>_SUBMITTED`, … — each records actor, timestamp, aggregate + ID, source/target state, reason, decision
data, `version`.

## 8. Interfaces

> Keep only the kinds the project has; follow the repo's existing conventions.

**Endpoints**

| Method | Path | Behaviour | Errors |
| --- | --- | --- | --- |
| `GET` | `<prefix>/<entity>s` | list; filter, paging, sort per repo convention | — |
| `POST` | `<prefix>/<entity>s/{id}/submit` | → `PENDING_APPROVAL` | 403, 404, 409 stale version |

**Screens**

| Screen | Slot | Shows | States |
| --- | --- | --- | --- |
| Record list | `page` | filter, table, status chip | loading, empty, error |

**CLI commands** — `<tool> <command> [flags]` · exit codes.

**Events** — `<name>` · producer · payload fields · consumers.

## 9. I/O matrix

| Input (endpoint / screen action / command / event) | Role | Output (status / body / UI state) |
| --- | --- | --- |
| `GET <prefix>/<entity>s/{id}` out of scope | `VIEWER` | not found, no data leaked |

## 10. Acceptance

> ≤ 8 rows, each testable; `tester-testcase` (howls-tester) maps every row to ≥ 1 case.

| # | Given | When | Then |
| --- | --- | --- | --- |
| 1 | `<Entity>` in `DRAFT`, actor `SUBMITTER` | submit | status `PENDING_APPROVAL`, audit `<ENTITY>_SUBMITTED` |

## Technical notes & Test seams

> Optional — include only for M / single-module CRUD that skips a separate `.howl/ba/design/<slug>.md`; delete for L features that have a design doc.

- **Tables / columns**: `<table>` (`<col>` type/constraint, ...) — exact names for dev and tester.
- **Error codes**: `<status>` `<condition>` (per repo conventions).
- **Test seams**: `<Flow>` → `<highest seam>` · real locally: `<DB/...>` · mocked: `<external only>` · catches / misses: `<one line>`.
- **Post-deploy check**: `<one ordered verify command or smoke call>`.

## 11. Open questions

> Decisions only (facts are looked up first); the PM asks them at Gate 1.

1. <question worded so "yes" accepts the recommendation>? Recommended: <answer> — <reason>

Write "No open questions" when none remain.

## Change log

| Date | Section | Change | Reason |
| --- | --- | --- | --- |
