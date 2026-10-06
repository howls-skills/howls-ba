# Workflow, roles and capabilities (spec level)

Lock down the state machine, roles and audit **before** any interface action is wired. This file says what the
spec must fix; how it is implemented is the developer's call (see `dev-architecture` in howls-dev).

## 1. Approval state machine (default shape)

```text
DRAFT ──submit──> PENDING_APPROVAL ──approve──> APPROVED
  ▲                       │
  └──edit/resubmit── RETURNED <──return(reason)──┘
```

| Transition | From → to | Role | Required data | Audit event |
| --- | --- | --- | --- | --- |
| `submit` | `DRAFT` \| `RETURNED` → `PENDING_APPROVAL` | `SUBMITTER` | ≥ 1 item | `PROPOSAL_SUBMITTED` |
| `return` | `PENDING_APPROVAL` → `RETURNED` | `REVIEWER` | return reason | `PROPOSAL_RETURNED` |
| `approve` | `PENDING_APPROVAL` → `APPROVED` | `REVIEWER` | approval note (if the business requires it) | `PROPOSAL_APPROVED` |
| `edit` | `DRAFT` \| `RETURNED` (unchanged) | `EDITOR` \| `SUBMITTER` | — | `PROPOSAL_UPDATED` |
| `delete` | `DRAFT` only | `EDITOR` | — | `PROPOSAL_DELETED` |

Default rule: deletable only in `DRAFT`; editable only in `DRAFT` and `RETURNED`; an `APPROVED` record is
immutable. Revocation is **not** rewriting an approved record — see §2. Labels come from
[status-vocabulary.md](status-vocabulary.md).

## 2. Separate lifecycles

For a "catalog → proposal → result" style feature, never represent all three with one enum:

```text
Catalog item : ACTIVE <-> INACTIVE
Proposal     : DRAFT -> PENDING_APPROVAL -> RETURNED / APPROVED
Result/award : ACTIVE -> REVOKED
```

- Approval **creates** result records linked to the proposal and the catalog item; it does not just flip the
  catalog item's status.
- Whether a catalog item may have several results (per year, per round) is a business rule: the spec names the
  unique business key that blocks duplicates.
- Revocation targets one result ID and records decision number/date, signer, reason, attachment; the source
  `APPROVED` record stays immutable. Audit `AWARD_REVOKED`.
- Deactivating a catalog item (`CATALOG_DEACTIVATED`) does not revoke issued results; separate capabilities,
  separate audit.
- "Selectable in a new record" considers catalog status, open proposals and valid results together — never one
  merged status field.

## 3. Roles and scope

| Role | Allowed to |
| --- | --- |
| `VIEWER` | View records within the permitted scope |
| `EDITOR` | Manage catalog items and own/team drafts |
| `SUBMITTER` | Submit valid proposals |
| `REVIEWER` | View the approval queue, approve or return |
| `REVOKER` | Revoke a valid result with decision data and reason |
| `ADMIN` | Configure scope, handle exceptions; **must not** bypass the audit log |

- Map the project's real identity model (groups, org units, claims) to these capabilities in **one** place, not
  scattered across every handler or screen.
- The spec carries a `role × action` matrix with `✓` / `—` cells and each role's data scope (system-wide /
  per-unit / own records only).

## 4. Capability contract with clients

Every record returned to a client (UI, CLI, other service) carries:

```json
{ "allowedActions": ["VIEW", "EDIT", "SUBMIT"], "version": 7 }
```

- `allowedActions` ⊆ the actions in the role matrix, computed from the current user **and** the record state.
- `version` is the optimistic-locking counter, incremented on every write.
- Clients hide or disable actions from `allowedActions` and explain why; the server re-checks anyway.
- Capability changed between load and click → a normal "forbidden" or "conflict" error, then reload.
- Lists return `allowedActions` per row in the same response; no extra permission call per row.

## 5. Audit events

Append-only; each entry: actor, timestamp, aggregate + ID, source state, target state, action, reason, decision
data, record `version`. Show the history in chronological order on the record detail. Never infer legally
significant history from an overwritable `updatedBy` field.

## 6. Write sequence (declared in the spec, enforced server-side)

1. Resolve the authenticated identity.
2. Load the record within the scope the user may see (out of scope = not found, no leak).
3. Check the capability for this action.
4. Check current state and `version`.
5. Validate server-managed and user-entered data separately.
6. Store the change and its audit entry in **one transaction**.
7. Return the updated record with current `allowedActions`.

Never trust client-sent: creator, approver, approval time, signer, status, scope, audit data.

## 7. Integrity rules to lock down

- Each aggregate's unique business key and how codes are normalized before duplicate checks.
- A child must share scope and state with its parent; block duplicates with a combined unique key.
- Min/max item count before submit.
- Required data per transition: return reason, revocation reason, deadline, approval note, decision data,
  signer, attachment.
- Freshness check for transitions: `version` or an `If-Match` equivalent.
- User rich text is sanitized or rendered safely; plain notes stay plain text.

The interface security checklist (CSRF, object-level authorization, mass assignment, page-size limits, sort
allowlist, information leakage) belongs to `dev-verify` (howls-dev).
