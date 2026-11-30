# Officer Console

M11 shipped the loan-officer console (`clients/web`): a Next.js App
Router + TypeScript surface over the existing API, styled to the
GitHub-dark internal-tool convention. Every vendor boundary stays
server-side — the browser never holds an access token and never calls
MPEx, Zara, ISPPr, or MinIO directly.

## Authentication — PKCE + BFF

- Authorization-code + PKCE login against the API's OpenIddict server
  (`lola-officer-console` client, `localhost:3200/callback`).
- Tokens live server-side only (MPE-289/290): the browser holds an
  opaque `__Host-` handle; access/refresh tokens sit in the API's
  control-plane `bff_sessions` store as transit ciphertext. A
  `/bff/[...path]` route resolves the handle through `/bff-sessions`
  and attaches the bearer itself. Download 302s (presigned
  capability URLs) are surfaced to the browser, not followed.
- Refresh rotation runs in the API (per-handle single-flight +
  compare-and-swap) and revalidates `auth_version` on every resolve;
  `lola.auth` on the IdP side is `Secure`/`Lax`/`HttpOnly`.
- Post-login `next`/`returnUrl` values are sanitized — only local
  paths, and `\\` variants that WHATWG normalizes to `//host` are
  rejected. BFF path segments reject `.`/`..`, backslashes, and
  encoded slashes, so the proxy can't escape its `/api` prefix.

## Pipeline

![Pipeline](images/officer-pipeline.png)

Active loans with borrower name (enriched server-side on
`ApplicationMeta` — no per-row fetches), status chips, current step,
version, and the TRID "LE due" countdown. New-loan drafts start from
here; rows deep-link into the workspace.

## Loan workspace

![Workspace — masked](images/officer-workspace.png)

Tabbed, catalog-driven 1003 (Borrowers / Employment & Income / Assets /
Liabilities / Property & Loan / Steps / Audit) fed by a generated field
map (`mismo-field-map.json` → `lib/field-map.ts`), so sections, labels,
enums, and PII classes never drift from the domain catalog.

- **Masked by default** — PII-class fields render `•••xxxx`; masked
  inputs stay writable via a replace affordance that never round-trips
  mask text.
- **Audited reveal** — staff get a reveal affordance; a validated
  reason **code** is required (`reveal.borrower_request`,
  `reveal.underwriting_review`, or `reveal.compliance_audit`) and lands
  on the hash-chained audit log. Free-text reasons are deliberately not
  accepted — prose was a PII-injection channel into the tamper-evident
  log. The unmasked doc swaps in with a persistent banner until re-mask:

![Audited reveal](images/officer-revealed.png)

- **Draft merge-patch / submitted corrections** — drafts `PATCH`;
  submitted applications `POST /correct` (immutable-snapshot friendly);
  422 `FieldError[]` maps onto the exact inputs and jumps to the first
  error's section.
- Steps and Audit tabs are lazy per-tab queries, so a reveal's audit
  event is always fresh.

### Steps — vendor orders

![Steps tab — vendor orders](images/officer-steps-vendor.png)

The Steps tab leads with the **Vendor orders** table (M13): one row
per ordered verification service — credit, VOE, VOI, flood, fraud,
AUS — with kind, adapter, live status chip (`ordered` → `submitted`
→ `completed`/`failed`), a normalized one-line summary per kind, and
ordered/completed timestamps. Raw vendor result documents never
cross the read surface — the summary is all that leaves the
`vault:`-encrypted row. The pipeline events list below carries the
same lifecycle as `Credit ordered` / `webhook:fraud completed` step
events, attributed to the channel actor (officer id or
`webhook:<kind>`). Borrowers get `null` from the `vendorOrders`
resolver and 403 on the REST reads — vendor vocabulary never reaches
the portal.

## Closing Costs & Docs

![Closing](images/officer-closing.png)

Three columns on one surface:

- **Loan Estimate fees** — LE sections (A/B/C/E + extras) from the Zara
  eval; async `202`-poll recalculate; per-line overrides gated by a
  required reason (audited, variant-scoped).
- **Pricing & rate lock** — MPEx offers with eligible/ineligible rows;
  lock and unlock are reason-gated and enforce the frozen-path rules
  from M7.
- **Packages & documents** — ISPPr-generated packages (kind + reason
  codes, e.g. `le-package`) with completed-status polling and a
  BFF-relayed download; the borrower-vault uploads grid (M10) shares
  the panel.
- **Classification intel (M18)** — each vault row carries the rule
  classifier's read: detected kind + confidence chip (e.g.
  `read as w2 · 100%`), finding chips for `expired_doc` /
  `kind_mismatch` / `unreadable` / `missing_field`, and the extracted
  *field names* (`employer_name`, `wages`, …) — never the values,
  which stay sealed in `vault:`-encrypted `classification_json`.
  Findings auto-open/close conditions (M15), so a stale statement
  flags `expired_doc` and lands on the Queue as a blocking
  replace-doc task without an officer touching anything. See
  [[Document Intelligence]].

### Partner links (M19)

Officers and admins with `TenantStaff` can link an already-accepted
Broker/Realtor user to one application through
`PUT …/applications/{id}/partners/{userId}` and revoke with the matching
DELETE. The link is row-scoped and immediate: it writes
`partner_linked`/`partner_revoked` to audit + `loan_events`, and the
partner's portal list changes on the next read. Partner invites
themselves remain TenantAdmin-only; the console administration surface
currently exposes users/groups while the link operation is API-level.
See [[TPO Partners]].

## Loan search

![Search](images/officer-search.png)

Exact-match search over the blind index — first/last name, SSN, phone,
email, property address, general loan fields. Search terms travel in
the POST body and never appear in URLs, history, or logs (the page
says so on-screen, as the shot shows).

## Queue — next-best-task

See [[Conditions and Tasks]] for the underlying event/condition/queue contract.

![Queue](images/officer-queue.png)

The task engine's unified ranked list (M16). A PII-free `tasks` table
in the control plane carries work items the evaluator derives from
tenant state — open+blocking conditions, failed/referred steps, TRID
clock proximity, and drafts stale over a week — so the queue itself is
an egress boundary: refs and generated titles only, never document
fields or borrower attributes.

- **Ranked** priority → due → seq; urgent TRID deadlines float to the
  top automatically as the window closes.
- **Next best task** strip + **Do next** claims the top item and lands
  on its loan workspace.
- **Claim / Complete** move `open → claimed → done` — audited
  transitions on the control-plane hash chain; a task claimed by
  another officer conflicts (409).
- **Filters** narrow by skill tag (processing / underwriting / closing)
  or to tasks the officer already claimed.
- Reads refresh the evaluator lazily — no background worker; tasks
  resolve automatically when their source clears (condition waived,
  step completed, app decisioned).

## Administration

![Admin](images/officer-admin.png)

Users, groups (+ membership), borrower invites (one-time accept URLs),
tenant audit (filterable hash-chained events), and the retention
report. GraphQL reads per ADR-0011 (depth ≤ 8, cost ≤ 300 enforced),
REST mutations. TenantAdmin actions are gated server-side; officers
see the read-only surface shown above.

## Screenshots

All shots come from the isolated `lolashots` compose project
(`docker-compose.e2e.yml` + `tools/wiki-shots/`) — fresh control.db,
tenant files, and OpenBao tokens that never touch the dev data plane.
Borrowers are unmistakably synthetic (`Demo`/`Test`/`Sample` names,
`000`-area SSNs, `example.test` mail).
