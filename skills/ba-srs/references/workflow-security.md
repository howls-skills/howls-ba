# Workflow, roles and capabilities (SRS level)

What the SRS must fix (states, roles, capabilities, audit) before any interface action is wired. Enforcement
order and the interface security checklist: `dev-review` (howls-dev) `references/security.md`.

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

Deletable only in `DRAFT`; editable only in `DRAFT` and `RETURNED`; `APPROVED` is immutable (revocation: §2).
Labels: [status-vocabulary.md](status-vocabulary.md).

## 2. Separate lifecycles

For a "catalog → proposal → result" style feature, never represent all three with one enum:

```text
Catalog item : ACTIVE <-> INACTIVE
Proposal     : DRAFT -> PENDING_APPROVAL -> RETURNED / APPROVED
Result/award : ACTIVE -> REVOKED
```

- Approval **creates** result records linked to the proposal and the catalog item; the SRS names the unique
  business key that decides whether an item may have several results (per year, per round).
- Revocation targets one result ID and records decision number/date, signer, reason, attachment; the source
  `APPROVED` record stays immutable. Audit `AWARD_REVOKED`.
- Deactivating a catalog item (`CATALOG_DEACTIVATED`) does not revoke issued results; separate capabilities,
  separate audit.
- "Selectable in a new record" combines catalog status, open proposals and valid results — never one field.

## 3. Roles and scope

| Role | Allowed to |
| --- | --- |
| `VIEWER` | View records within the permitted scope |
| `EDITOR` | Manage catalog items and own/team drafts |
| `SUBMITTER` | Submit valid proposals |
| `REVIEWER` | View the approval queue, approve or return |
| `REVOKER` | Revoke a valid result with decision data and reason |
| `ADMIN` | Configure scope, handle exceptions; **must not** bypass the audit log |

- Map the project's identity model (groups, org units, claims) to these roles in **one** place (one SRS row,
  one authorization component), never scattered across handlers or screens.
- The SRS carries a `role × action` matrix (`✓` / `—`) with each role's data scope (system-wide / per-unit /
  own records).

## 4. Capability contract with clients

Every record returned to a client (UI, CLI, other service) carries:

```json
{ "allowedActions": ["VIEW", "EDIT", "SUBMIT"], "version": 7 }
```

- `allowedActions` ⊆ the actions in the role matrix, computed from the current user **and** the record state.
- `version` is the optimistic-locking counter, incremented on every write; a transition sends it back (`version`
  field or an `If-Match` header).
- Clients hide or disable actions from `allowedActions` and explain why; the server re-checks anyway, and a
  capability changed since load answers a normal forbidden/conflict error, then the client reloads.
- Lists return `allowedActions` per row in the same response; no permission call per row.

## 5. Audit events

Append-only; each entry: actor, timestamp, aggregate + ID, source state, target state, action, reason, decision
data, record `version`, correlation id. Show the history in chronological order on the record detail. Never
infer legally significant history from an overwritable `updatedBy` field.

## 6. Server-managed data

Never trust client-sent: creator, approver, approval time, signer, status, scope, audit data. The server-side
write order is `dev-review` (howls-dev) `references/security.md` §2.

## 7. Integrity rules to lock down

- Each aggregate's unique business key and how codes are normalized before duplicate checks.
- A child must share scope and state with its parent; block duplicates with a combined unique key.
- Min/max item count before submit.
- Required data per transition: return reason, revocation reason, deadline, approval note, decision data,
  signer, attachment.
- User rich text is sanitized or rendered safely; plain notes stay plain text.
