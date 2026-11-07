# Documents and Disclosures

M9 wired the `Doc` workflow seam to a live document engine: disclosure
packages leave LOLA as **manifest-bounded JSON payloads**, ISPPr renders
them into PDFs and returns a ZIP over a short-lived presigned URL, and
every generation and retrieval lands on the tenant-file audit spine.
LOLA never stores package bytes — the registry holds references only.

## The adapter seam

`IDocumentService` is the only contract the outbox sees:

```csharp
Task<DocGeneration> GenerateAsync(DocPackageRequest request, CancellationToken ct);
Task<DocGeneration> GetStatusAsync(string requestId, CancellationToken ct);
Task<string?> GetDownloadUrlAsync(string requestId, CancellationToken ct);
```

`DocPackageRequest` mirrors ISPPr's wire shape —
`{customer_id, package_name, documents:[{template_id, payload}]}` — sent
with an `Idempotency-Key` so a retried submit returns the original
request, never a second render.

- `StubDocumentService` (`DOC_ADAPTER=stub`, default) — deterministic
  completed packages keyed on the idempotency key; the hermetic test
  surface and a second `AltStubDocumentService` prove the seam is
  interface-level.
- `IspprDocumentAdapter` (`DOC_ADAPTER=isppr`) — per-tenant `X-API-Key`
  resolved per call through `IDocumentCredentialSource` (registry row →
  transit decrypt under `CipherContext`); `AllowAutoRedirect=false`
  surfaces the download route's 302 → fresh MinIO presigned URL; typed
  `DocAdapterException` (`Auth`/`Rejected`/`Unavailable`/`Contract`)
  drives retry-vs-DLQ; every call bounded to 30s.

Swapping vendors = implementing `IDocumentService`.

## Per-tenant provisioning

`POST /api/admin/tenants` runs `IspprTenantProvisioner` as the last step
of the provisioning pipeline: ensure client (name=slug) → ensure
customer → mint a `generate`-scoped API key → upload the four manifest
templates. Client/customer ids and `key_id` + **transit-wrapped** key
material land on the tenant registry row — the plaintext key crosses
exactly once and never touches a log line. The step is re-entrant like
every provisioning step: a row left in `provisioning` resumes where it
stopped. When `ISPPR_ADMIN_*` env is absent, `MissingDocVendorAdmin`
fails closed — vendor-side operations never silently skip.

## Manifest minimization

`manifest.json` declares the **only** payload keys each template may
carry; `DisclosurePayloadBuilder` throws on any undeclared key and the
suite proves equality both directions (a new catalog field can't leak
into a package until the manifest says so). This is the egress
discipline for documents — bounded by contract, not by denylist, since
disclosures legitimately carry PII-class values (they are the document).
Templates use `{{}}` escaped interpolation only — no markup injection
into rendered output.

## Package kinds

| Kind | Gate | Documents |
|---|---|---|
| `le-package` | active rate lock + latest `done` fee eval | `loan-estimate`, `initial-disclosures`, `1003-summary` |
| `adverse-action` | enum `reasonCodes` allowlist (no lock/fees needed) | `adverse-action` — exactly one doc |

Reason codes are a closed Reg B allowlist (`credit-history`,
`insufficient-income`, `employment`, `collateral`,
`incomplete-application`, `excessive-obligations`) — invented values
400, never render.

## The outbox

`POST …/applications/{appId}/packages` enqueues `documents` +
`doc_outbox` **in one transaction** → `202` + doc id; the vendor call
never blocks the request. `DocOutboxWorker`
(`DOC_OUTBOX_ENABLED`/`_INTERVAL_MS`) drains per registry tenant:
no request id → `GenerateAsync`; request id stamped → `GetStatusAsync`
poll. `payload_json` is `vault:` ciphertext at rest — plaintext only
exists in memory between builder and adapter. `UNIQUE(request_hash)`
dedupes a byte-identical re-request to the original doc id.

## Registry and download

`documents` rows store references only: `doc_id`, `application_id`,
`kind`, `isppr_request_id`, `filename`, status, timestamps, actor —
**never package bytes or URLs**. List is newest-first
(`created_utc DESC, rowid DESC`); detail carries status + error.

`GET …/documents/{docId}/download` mints a **fresh** presigned URL per
call (≤15-min TTL enforced vendor-side) and 302s — the URL is never
persisted LOLA-side, and every retrieval writes `doc_download` on the
application audit spine (two downloads = two events).

## Ops and lifecycle

- `POST /api/admin/tenants/{id}/isppr/republish-templates`
  (PlatformOps) — publishes the next template version for existing
  masters and self-heals missing ones as v1; no-op-safe to repeat;
  audits `isppr_templates_republished`.
- `DELETE /api/admin/tenants/{id}` — `EraseTenant` revokes the
  tenant's vendor API key (`isppr_key_revoked` on the control-plane
  audit) **before** the transit crypto-shred destroys the wrapped
  copy — revocation failure aborts the whole flow, nothing dies.

## Surfaces

| Endpoint | Actor | Result |
|---|---|---|
| `POST …/applications/{id}/packages` | staff | 202 + `{docId, deduplicated}` |
| `GET …/applications/{id}/documents` | staff/borrower-own | registry list, newest first |
| `GET …/documents/{docId}` | staff/borrower-own | status, filename, timestamps, error |
| `GET …/documents/{docId}/download` | staff/borrower-own | 302 → presigned URL + `doc_download` audit |
| `POST /api/admin/tenants/{id}/isppr/republish-templates` | platform ops | template names + new versions |

## Env

`DOC_ADAPTER` (`stub`|`isppr`), `DOC_OUTBOX_ENABLED`,
`DOC_OUTBOX_INTERVAL_MS`, `ISPPR_BASE_URL`, and operator-only
`ISPPR_ADMIN_EMAIL`/`ISPPR_ADMIN_PASSWORD` for provisioning +
republish + erasure revoke. Test-only: `ISPPR_API_KEY`,
`ISPPR_CUSTOMER_ID` (never-skip live suite).
