# Vendor Adapter Seam

M13 built the integration hub for third-party verification services —
credit (tri-merge), VOE, VOI, flood certification, fraud/OFAC, and AUS
(DU/LP-style) — behind one port so a real vendor is an implementation,
not a redesign. The default `StubVendorAdapter` returns deterministic,
normalized, PII-free reports; a real adapter lands behind the same
`IVendorAdapter` contract via `VENDOR_ADAPTER=<name>`.

## The contract

```csharp
public interface IVendorAdapter
{
    string Adapter { get; }
    bool SupportsPush { get; }
    IReadOnlySet<VendorKind> Kinds { get; }
    Task<VendorReceipt> SubmitAsync(VendorOrderRequest order,
        VendorCredentials? creds, CancellationToken ct = default);
    Task<VendorResult?> PollAsync(VendorReceipt receipt,
        VendorCredentials? creds, CancellationToken ct = default);
}
```

Six `VendorKind`s, each with a typed order-request record. Unlike the
MPEx/Zara seams, vendor requests legitimately carry PII — the control
is **minimum fields per kind**, not no fields: `VendorEgress.Allowed`
declares the exact member set each record may carry, and the
reflection firewall (`VendorFirewallTests`) asserts record shape ==
allowlist in both directions, plus `[PiiClass]` tags on every
sensitive member so masking/audit see the boundary.

## Credentials — OpenBao KV only

`lola-kv/vendors/{tenant}/{kind}` → `{api_key, webhook_secret}`,
resolved **per call** inside the scoped tenant — never config, never
DB, never repo (invariant 7). `tools/seed-vendor-secrets.sh` writes
dev creds; a miss yields a typed auth failure, not a fallback.

## Order lifecycle

`POST /api/tenants/{t}/applications/{id}/vendor-orders` (staff-only —
borrowers 403 everywhere, `vendorOrders` GraphQL returns `null`)
validates the kind + required doc paths, then writes order + outbox
row in one transaction. `VendorOutboxWorker` drains per tenant:
decrypt request → resolve creds → `SubmitAsync` → `MarkSubmitted`.
Both contexts (`TenantContext` **and** `CipherContext`) are set — the
transit cipher refuses without them.

Two completion channels, shared idempotent handler:

- **Poll** — the pending outbox row is the poll handle: 30 s cadence,
  120-attempt bound → timeout-fail with a step event; adapter errors
  keep the retry/backoff → DLQ discipline.
- **Push** — `SupportsPush` adapters close the row at submit;
  `POST /api/vendor-webhooks/{kind}` is the sole completion channel.
  Vendors hold no OIDC — `X-Vendor-Signature: sha256=<hex>` is
  HMAC-SHA256 over the raw body, keyed by the tenant's
  `webhook_secret`, compared via `FixedTimeEquals`. Stream-bounded
  64 KiB body, dedicated 60/min per-IP+path rate policy, unknown
  tenant and bad signature both 401 (no oracle). Replay is a 200
  no-op — the status-guarded update can never write a second
  `result_json` or step event; a wrong `request_hash` is 409, an
  unresolvable external id is `ambiguous` 409.

Results land `vault:`-encrypted behind a `status-guarded` transition
that also writes the `Credit|Voe|Voi|Flood|Fraud|Aus` service-step
event and a `vendor_result` audit row (field classes only).

## Read surface

Staff read `GET …/vendor-orders` / GraphQL `vendorOrders` — normalized
summaries only (`score 744 · 3 bureaus`, `OFAC clear · identity 92`);
the raw result document is structurally absent from the view type.
The officer console **Steps** tab renders kind / status chip /
summary / timestamps ahead of the pipeline event stream. Borrowers
see nothing — vendor vocabulary is forbidden in their serialized
payloads by contract test.

## Stub push simulator

`VENDOR_STUB_WEBHOOK_URL=http://api:8200/api/vendor-webhooks` puts the
stub in push mode: after each submit it POSTs a correctly-signed
completion at our own ingress, so e2e exercises the real HMAC path
without a vendor. Unset means poll mode (the default).

## Validation feedback ingress (M17)

Downstream validators push structured findings back through
`POST /api/vendor-webhooks/{source}/validation` — `{source}` is a
whitelist (`mpex`|`isppr`), not a `VendorKind`: unknown tokens 404
before the body is read. The signed-ingress discipline is identical to
order callbacks (`X-Vendor-Signature` HMAC over raw bytes, per-tenant
secret, 64 KiB stream bound, `vendor-webhook` rate policy); the
difference is credential lookup — sources bind at
`lola-kv/vendors/{tenant}/{source}` via
`IVendorCredentialSource.ForSourceAsync`, the same KV layout as kind
bindings.

The `ValidationFeedback` contract is payload-minimal (references and
enum tokens only — the source already holds the data it reports on)
and the reflection firewall proves it member-for-member. Receipts
dedupe on `(source, feedback_id)` in the tenant-side `vendor_feedback`
ledger (`INSERT OR IGNORE` — the ledger write decides under
concurrency); a replay answers `200 {"status":"duplicate"}` with no
second domain write.

Findings map into the domain loop: `cleared` auto-closes its linked
open condition; `data_error`/`missing_field`/`exception` open
`data_validation` conditions linked back to the receipt
(`linked_entity = vendor_feedback`); `exception` or `error` severity
blocks and derives a high-priority `validation_exception` task on the
M16 queue (skill by source — mpex→underwriting, isppr→processing);
advisory `info`/`warning` stays non-blocking. Every accepted receipt
lands `validation_received` on the tenant audit spine and the
hash-chained `loan_events` — every condition transition likewise.
Sibling teams implement against `docs/vendor-feedback-contract.md`.
