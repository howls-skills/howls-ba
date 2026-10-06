---
spec: .howl/ba/specs/<slug>.md
plan: .howl/pm/plans/<slug>.md   # delete when there is no plan
status: active                   # active | done
created: YYYY-MM-DD
---

# Test cases: <slug>

> Written by `ba-test-cases cases` after the spec is approved, before implementation. Delete `>` lines when done.

## Automated

> One row per behaviour a spec row or plan task names. `Test name` = the test the developer will create
> (`—` when unknown). `Source` = spec § + row, and plan task.

| ID | Given / When / Then | Level | Test name | Source | Status |
| --- | --- | --- | --- | --- | --- |
| TC-1 | Given `<Entity>` in `DRAFT`, actor `SUBMITTER`, when submit, then status `PENDING_APPROVAL` and audit `<ENTITY>_SUBMITTED` | integration | `—` | §10 #1 / task 1 | planned |
| TC-2 | Given `<Entity>` in `PENDING_APPROVAL`, actor `REVIEWER`, when return without reason, then validation error and status unchanged | unit | `—` | §5 return | planned |
| TC-3 | Given a record outside the actor's scope, when read detail, then not found and no data leaked | integration | `—` | §9 #1 | planned |

Level: `unit` · `integration` · `e2e`. Status: `planned` → `written` → `passed` / `failed`, or
`pending: <what is missing>`.

## Manual (optional)

> Scenarios that need a person or a running environment. Never a gate; leave empty when nothing applies.

| ID | Scenario | Where (screen / command / endpoint) | Status |
| --- | --- | --- | --- |
| MC-1 | <what a user does and sees> | <screen> | optional |

## Coverage

| Spec row | Cases |
| --- | --- |
| §10 #1 | TC-1 |
| §5 return | TC-2 |

Rows with no case: `pending: <reason>` here.

cases: auto N · manual N
