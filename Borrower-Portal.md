# Borrower Portal

M12 shipped the borrower-facing portal (`clients/portal`): a second
Next.js App Router app on the same server-side token custody as the
officer console — an opaque handle backed by the API's `bff_sessions`
store — hardened for a public surface. Borrowers never see
internal workflow vocabulary — their entire application view is one
borrower-safe GraphQL projection.

## Authentication — PKCE + BFF, session bounds

- Authorization-code + PKCE login against the API's OpenIddict server
  (`lola-borrower-portal` client, `localhost:3300/callback`); the
  browser gets an opaque `lola_portal` `__Host-` handle while tokens
  stay in the API's `bff_sessions` store (transit ciphertext).
  `/bff/[...path]` proxies API calls with the bearer attached
  server-side after a `/bff-sessions/resolve`.
- **Idle + absolute session bounds**: a 30-minute sliding idle window
  (`PORTAL_SESSION_IDLE_MIN`) under a 4-hour absolute cap
  (`PORTAL_SESSION_MAX_H`) that refresh rotation cannot extend —
  enforced on the stored session row, not by the client.
- Invite acceptance is the only unauthenticated call: officers issue
  72-hour single-use invites (`/api/admin/tenants/{id}/invites`), the
  link lands on `/invites/accept`, and the token is stored SHA-256
  hashed. The portal-side route bounds its body by counting the real
  stream, not the declared content-length.

![Invite acceptance](images/portal-invite-accept.png)

## Borrower-safe read plane

- GraphQL `portalLoan(s)` is the only application read on this plane:
  masked PII, friendly status vocabulary, and a serialized contract
  test proving `pipelineStep`, `currentVersion`, `borrowerUserId`,
  TRID fields, and raw internal statuses never reach the wire.
- Every officer resolver (applications, pricing, fees, rate lock,
  documents, uploads, steps) returns null/empty to a borrower token,
  and the same officer-eval reads refuse borrowers over REST — the
  portal's surface is a denylist of zero, not a filtered view.
- Cross-borrower access fails closed (403/404); officer tokens get
  nothing from the portal resolvers.

## Dashboard — friendly status tracker

![Dashboard](images/portal-dashboard.png)

Loan cards with masked borrower name, a 3-stage tracker (Your
application → Under review → Decision) mapped from internal statuses
by `BorrowerStatusMap` — unknown statuses collapse to stage 0 rather
than leaking — plus next-action hints and document/upload counts.
Drafts get a "Continue application" handoff into the wizard.

## Intake wizard — masked-confirm editing

![Wizard](images/portal-apply-wizard.png)

Five-section wizard (Borrower info / Employment & income / Assets /
Liabilities / Property & loan) generated from the same
`mismo-field-map.json` catalog as the officer console, so labels,
enums, required flags, and PII classes can't drift.

- **Save as you go** — per-field merge PATCHes; the app survives
  logout/login with a masked resume.
- **Masked confirm** — PII renders `•••xxxx` with a Change affordance;
  mask text is never serialized back into a PATCH.
- **Review** — validation errors deep-link into the owning section;
  submit transitions to "Under review" and locks the wizard.

## Documents — vault upload + disclosure download

![Documents](images/portal-documents.png)

- **Upload** — classification picker (pay stub / W-2 / bank statement /
  photo ID / other) + file input, streamed multipart through the BFF
  into the M10 vault quarantine. ClamAV promotion is off the request
  path, so the page polls while anything is "Checking…" and surfaces
  friendly chips: Received / Checking… / "We couldn't accept this
  file" with a Try again action.
- **What we need** — open conditions render in borrower language
  ("Please send a new copy — it looks out of date.") with a
  `Needed from you` chip for blocking asks and `In review` for
  items the officer is handling. Classifier-driven conditions
  (expired docs, kind mismatches, unreadable uploads) land here
  automatically via the M18 auto-condition pipeline — the borrower
  never sees internal condition kinds, actor names, or extracted
  field data. See [[Document Intelligence]] and [[Conditions and Tasks]].
- **Downloads** — uploads and officer-generated disclosure packages
  link to the audited `/download` routes; the BFF relays the 302 so
  the browser lands on an expiring capability URL (vault stub-signer
  `sig=`/`exp=`, or a real MinIO presign through ISPPr) and never
  touches object storage directly.
- Allowlist + magic-byte enforcement server-side (PDF/PNG/JPEG/TIFF/
  DOCX, 25 MiB streamed cap); friendly client copy for 413/415.

## Partner area (M19)

Broker and Realtor accounts use the same public portal shell but land on
`/partner` instead of the borrower dashboard. That area is covered in
[[TPO Partners]]: the linked-loan list is SQL-scoped server-side, detail
reads are metadata-only, vault rows are own-uploads-only, and the only
partner-triggerable generated document is the minimal-payload
pre-approval letter.

![Partner list](images/portal-partner-list.png)

## Session expiry proof

The idle window is enforced by the stored session row, not the browser —
`e2e/session.spec.ts` runs a second portal instance with a 3-second
idle bound and asserts a real 401 once the window passes.
