---
title: <Feature title>
srs: .howl/ba/srs/<slug>.md
created: YYYY-MM-DD
status: draft          # draft | approved | superseded
---

# Design: `<slug>`

> Persisted to `.howl/ba/design/<slug>.md` after approval. Decisions and pointers, never code.
> Delete sections that do not apply and every `>` guidance line once filled in.

## 1. Layout

Existing | default | ADR-<NNNN>. One sentence on why.

```text
<project>/                 # ≤ 25 lines, only the folders this feature touches or adds
```

## 2. Layering

`transport → application service → domain → storage`; one line per module this feature touches: its
responsibility and what it must not do.

## 3. Data model

> Tester and dev read table and column names from here; a name missing here is asked of the BA, never guessed.

| Table / collection | Column | Type | Null | Key / index | From SRS field |
| --- | --- | --- | --- | --- | --- |
| `<table>` | `<column>` | `varchar(50)` | no | unique (`code`, `year`) | `<Entity>.code` |

Migrations: additive | destructive (ADR-<NNNN>).

## 4. API contract

> HTTP shown. Keep only the interface kinds the SRS lists: a CLI uses `Command | Flags | Output | Exit codes`,
> an event `Name | Producer | Payload | Consumers`.

| Method | Path | Query | Body | Success | Errors |
| --- | --- | --- | --- | --- | --- |
| `POST` | `<prefix>/<resources>/{id}/submit` | — | `{ version }` | `200` record + `allowedActions` | 403, 404, 409, 422 |

Error body: `code`, `message`, correlation id. Codes follow the repo, else `references/module-architecture.md`.

## Test seams

> Per user-visible flow, the highest seam a test can drive; aim for one per flow. Dev tests only at these seams.

| Flow | Seam | Real locally | Mocked (outside the system only) | Catches / misses |
| --- | --- | --- | --- | --- |
| Submit | `POST …/{id}/submit` through the real guard chain | DB | mail provider | auth, transition, audit / UI |

## 5. Decisions

- ADR-<NNNN> `<title>` · `Proposed` — <one line>. (or: none — every choice is the repo's default)

## 6. Post-deploy verification

1. <Ordered checks, stop at the first failure — see `references/module-architecture.md`.>

## 7. Open decisions

1. <question worded so "yes" accepts the recommendation>? Recommended: <answer> — <reason>

## Change log

| Date | Section | Change | Reason |
| --- | --- | --- | --- |
