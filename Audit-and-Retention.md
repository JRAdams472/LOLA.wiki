# Audit &amp; Retention (M6, M15)

LOLA's data-hygiene backbone: who touched which PII, proof nobody
tampered with that record, a canonical map of where personal data can
live, and the rules for when data must (and may) die.

## Hash-chained audit

Every PII read/write lands in an append-only `audit_events` table —
one inside each tenant's SQLCipher file (data-plane events) and one in
the control-plane DB (identity, admin, retention, erasure events that
must outlive a tenant shred). Each row carries actor, action, entity,
entity id, PII field **classes** (never values — invariant 3), optional
reason, UTC timestamp, and a SHA-256 hash chaining it to the previous
row (`GENESIS` for the first).

Writers serialize on `BEGIN IMMEDIATE` so concurrent requests can't
read the same tail hash and fork the chain; `busy_timeout=5000` makes
the loser wait, not fail. Audit rows are never updated or deleted —
verify with `GET /api/tenants/{id}/applications/audit/verify`
(staff-only): it recomputes every hash and reports `ok` plus the first
broken seq on tamper. A flipped row breaks at its seq; a deleted or
inserted row breaks the link after it.

## Mutation event log &amp; conditions (M15)

A second append-only, hash-chained table — `loan_events` — records
*what changed*, not just *who looked*. Every mutation writer emits a
typed event inside the **same** `BEGIN IMMEDIATE` transaction as the
change itself, so a failed PATCH rolls its event rows back with it:
no mutation without an event, no event without its mutation.

Kinds: `field_change` (draft PATCH diffs, computed against the doc
revealed inside the tx), `override` (fee set/clear), `transition`
(pipeline steps), `reveal` (per PII class — never values), and
`condition_opened`/`condition_closed`/`condition_waived`/
`condition_reopened`.

**Encoding:** PII-class before/after values are stored as `idx:`
blind-index HMAC tokens — the log can show "the value changed" without ever
holding plaintext. Non-PII fields may store plaintext. `field_class`
records the PII class name. A scan test proves raw PII never appears
in `before_val`/`after_val`.

**Read surface (staff-only):**

- `GET …/applications/{appId}/events` — the per-application spine
- `GET /api/tenants/{id}/events/verify` — recompute the whole chain;
  `ok` or `firstBrokenSeq` (tamper a row → that seq is reported)

**Conditions:** `conditions` tracks items opened by staff (`manual`)
or auto-derivation (`auto:<source>`). State machine: `open → closed`
(reason required), `open → waived` (waiver reason required — waived is
terminal), `closed → open` (reopen). Every transition writes both the
audit spine and its `condition_*` event. Borrowers see a stripped
projection — kind/title/state/blocking/dates only; internal `detail`,
linkage, actor, and staff reasons never reach the wire.

## Audited reveal

Reads are masked-by-default (ADR-0008). When an officer genuinely needs
a masked field, `POST /api/tenants/{id}/applications/{appId}/reveal`
with a validated reason code returns the unmasked document — only for
TenantAdmin and LoanOfficer (borrowers get 403) — and writes a `reveal`
audit event with actor, field classes, and the code. MPE-274 replaced
free-text reasons with the controlled vocabulary
`reveal.borrower_request` / `reveal.underwriting_review` /
`reveal.compliance_audit` so prose cannot inject PII into the
append-only log. The normal GET never returns the plaintext.

Access review surfaces for auditors:

- `GET …/applications/{appId}/audit` — who-read-what-when for one
  application (metadata only, never values).
- `GET /api/tenants/{id}/audit?actor=&action=&since=&until=` —
  tenant-wide filterable report.

## PII data map

`docs/pii-data-map.json` (schema `lola/pii-data-map/v1`) is generated
from the field catalog and `[PiiClass]`-annotated DTO members — every
catalog PII path plus every attributed member, with location (tenant
payload vs control-plane), index mode, and storage (payload /
index-column / blind-index). A test regenerates it byte-for-byte and
fails on drift; `REGEN_PII_MAP=1` rewrites it after intentional
changes. Generation pins LF newlines so the artifact is identical on
every platform.

## Reg B retention gate

Application records live 25 months (`retention_until = created_utc +
25 months`, Reg B/ECOA).

- `GET /api/tenants/{id}/retention` — report-only: per-application
  windows and the tenant's earliest-clear date.
- Erasure inside any window is refused with **409 + the clear date**.
- `DELETE /api/admin/tenants/{id}?force=true&reason=...` overrides:
  the reason is required (400 without it), and a `retention_override`
  event is written to the **control-plane** audit log before keys die —
  the in-file audit is shredded with the data it describes.

## Erasure &amp; the residual lifecycle

`TenantErasureService` order: transit keys → files/backups →
control-plane residuals → `retired`. The registry flag flips **last**
so any failure stays retryable (every step is idempotent).

The residual pass (`IControlPlaneResiduals`, one transaction) removes
what crypto-shredding can't reach — identity rows live outside the
tenant file:

- OIDC tokens/authorizations for the tenant's users and `svc-{id}`,
- the `svc-{id}` client itself (post-erase mints fail `invalid_client`),
- outstanding invites, groups, memberships, group roles,
- `users` — anonymized, not deleted: `erased-{id}@erased`,
  `display_name=erased`, `password_hash=NULL`, MFA cleared,
  `status=disabled`. Tombstones keep audit actor joins resolvable.

Retained — the explicit audit spine: the `tenants` row (`retired`),
`tenant_migrations` rollout history, and `audit_events`
(`retention_override`, `tenant_erased`). After erasure nothing in the
control plane can authenticate as, or identify a person from, the
retired tenant.
