# Status vocabulary (canonical)

Single source for status values, labels and semantic color roles. Other skills link here; never redefine this
table elsewhere.

## Naming rules

1. The stored and transmitted value is a machine constant: English, `UPPER_SNAKE_CASE`, no diacritics, never
   changed after release.
2. The human label is a presentation-layer translation, kept wherever the project keeps UI strings (detect
   from the repo). Never store the label, never compare on it.
3. The color role is semantic (`neutral` / `success` / `warning` / `error` / `info`), not a color code; actual
   colors live in the project's design tokens.
4. Each aggregate has its own enum, even when names match (`ACTIVE` for a catalog item ≠ `ACTIVE` for a result).
5. A status chip always shows readable text; color is never the only channel.

## Canonical table

| Aggregate | Machine value | Default label (en) | Color role | Notes |
| --- | --- | --- | --- | --- |
| Proposal | `DRAFT` | Draft | `neutral` | Editable and deletable |
| Proposal | `PENDING_APPROVAL` | Pending approval | `warning` | Locked, awaiting `REVIEWER` |
| Proposal | `RETURNED` | Returned | `error` | Reason required; editable, resubmittable |
| Proposal | `APPROVED` | Approved | `success` | Immutable |
| Catalog item | `ACTIVE` | Active | `success` | Selectable in a new record |
| Catalog item | `INACTIVE` | Inactive | `neutral` | Not selectable; issued results unchanged |
| Result/award | `ACTIVE` | In effect | `success` | Created on approval |
| Result/award | `REVOKED` | Revoked | `error` | Decision data, signer, reason required |

Labels in another UI language are translated in the project's string files, not here. Pick one color role for
`RETURNED` system-wide (default `error`).

## Color role → rendering

| Role | Used for | Requirement |
| --- | --- | --- |
| `neutral` | Inactive or archival status | No emphasis |
| `success` | Final positive status, in effect | Never for a pending status |
| `warning` | Waiting on someone else | Hint who holds it |
| `error` | Returned, revoked, rejected | Always show a readable reason |
| `info` | Informational, outside the approval flow | Only when the 4 roles above don't fit |

Text contrast ≥ 4.5:1 on the chip background, in every theme the project ships.

## Extending for a feature

1. Add the state to the spec's lifecycle diagram and a row to its Transitions table; its label goes in the
   project's string files, its color role in the spec.
2. Reuse an existing value when the meaning matches; add a value only for a genuinely different status.
3. A status shared by several features → update the table above, don't duplicate it.
4. Never change the meaning of a released value; add a new value and migrate data.
