# Borrower Document Vault

M10 added the borrower document vault: paystubs, W-2s, bank statements,
and IDs arrive as **streamed multipart uploads**, are sealed with a
per-object envelope cipher into a per-tenant MinIO bucket, quarantined
until ClamAV passes them, and handed back through short-lived
capability URLs. Plaintext exists only inside streams — never a temp
file, never a buffer.

## The pipeline

```text
multipart file ─▶ magic-byte allowlist ─▶ VaultCipher seal ─▶ quarantine/<docId>
                                                          └▶ vault_docs row + scan outbox row (same tx)

VaultScanWorker: claim ─▶ GET ciphertext ─▶ open-stream decrypt ─▶ zINSTREAM ─▶
    clean       CopyObject → clean/<docId>, destroy quarantine source, vault_scan_clean
    infected    registry infected + signature, destroy object,        vault_scan_infected
    unavailable backoff → 10 attempts → unavailable (DLQ),            vault_scan_unavailable
```

- **Uploads** (`POST …/applications/{id}/uploads?classification=`) —
  `MultipartReader` streams the section body; the file is never
  buffered. Magic bytes decide the stored type — `Content-Type` and
  filename are caller claims. `VAULT_MAX_BYTES` (25 MiB default) is
  enforced mid-stream → 413 with the partial object destroyed.
  Request-hash dedupe returns the original doc id; 202 is the
  contract.
- **Cipher** — `VaultCipher` is chunked AES-256-GCM with a per-object
  DEK wrapped under the tenant's transit key. The store only ever
  holds `LVL1` ciphertext; the registry stores `filename` and
  `wrapped_dek` as field ciphertext too.
- **Scanner** — `ClamAvScanner` speaks raw `zINSTREAM` over
  `TcpClient` (no package dep): `OK` → clean, `FOUND` → infected,
  and refused/timeout/malformed → `Unavailable` — scanning fails
  closed, never a silent clean.
- **Registry** — `vault_docs` + `vault_scan_outbox` live in the
  tenant's SQLCipher file: classification, encrypted filename,
  content type, plaintext SHA-256, wrapped DEK, S3 key, status,
  timestamps. References and ciphertext metadata only.

## The adapter seam

```csharp
public interface IObjectVault          // ambient-tenant buckets
public interface IVirusScanner         // Clean | Infected | Unavailable
public interface IVaultUrlSigner       // mint + verify capability URLs
public interface ITenantVaultProvisioner // bucket create + purge
```

`VAULT_ADAPTER=stub` (default) seals into an in-memory store so the
quarantine→scan flow is exercisable without MinIO; `minio` requires
`S3_*` + `CLAMAV_ADDR` or the app fails fast — an unrecognized value
also fails fast, so uploads can't silently stay in memory. Buckets are
`lola-vault-<tid>` and the ambient `TenantContext` is the only scope
selector — no code path can name another tenant's objects.

## Downloads

`GET …/uploads/{docId}/download` is the authorized step: borrower-own
or staff scoping, `clean` status required (409 otherwise), audits
`vault_download`, and 302s to

```text
/api/vault-content/{docId}?tid=<t>&exp=<unix>&sig=<hmac>
```

The capability route is auth-free — the signature *is* the credential:
transit HMAC-256 over `v1|tid|docId|exp` under the tenant's index key,
`FixedTimeEquals`, expiry checked before crypto, every malformed input
collapsing to the same 403. `tid` is both the scope selector and part
of the signed payload, so a URL can't be re-anchored to another
tenant — and it dies with the tenant's keys on erasure. TTL defaults
to 15 minutes and is hard-clamped to `[60, 900]` seconds even if
`VAULT_URL_TTL_SECONDS` is misconfigured. The response streams the
decrypt path with `Cache-Control: no-store`, `X-Content-Type-Options:
nosniff`, and an RFC5987 `filename*` — no `filename=` fallback.

Query strings are credentials here, so `sig` is scrubbed from Seq
request logs by the sensitive-data masking operators and `url.query`
is stripped from every OTel server span.

## Ops and lifecycle

- Provisioning runs `ITenantVaultProvisioner` as the `vault-bucket`
  step — re-entrant, like the ISPPr binding before it.
- `DELETE /api/admin/tenants/{id}` purges all objects then the bucket
  **before** the crypto-shred — a purge failure aborts erasure
  (`vault_purged` on the control-plane audit when it succeeds).
- `VAULT_SCAN_ENABLED` / `VAULT_SCAN_INTERVAL_MS` gate the hosted
  worker; tests drain `VaultScanProcessor` explicitly.

## Surfaces

| Endpoint | Actor | Result |
|---|---|---|
| `POST …/applications/{id}/uploads` | staff/borrower-own | 202 + `{vaultDocId, quarantined}` |
| `GET …/applications/{id}/uploads` | staff/borrower-own | registry list, newest first |
| `GET …/uploads/{docId}` | staff/borrower-own | status, filename, size, timestamps, error |
| `GET …/uploads/{docId}/download` | staff/borrower-own | 302 → capability URL + `vault_download` audit |
| `GET /api/vault-content/{docId}` | anonymous (sig = credential) | decrypted stream or uniform 403 |

## Env

`VAULT_ADAPTER` (`stub`|`minio`), `S3_ENDPOINT`, `S3_ACCESS_KEY`,
`S3_SECRET_KEY`, `CLAMAV_ADDR` (`host:port`), `VAULT_SCAN_ENABLED`,
`VAULT_SCAN_INTERVAL_MS`, `VAULT_MAX_BYTES` (25 MiB),
`VAULT_URL_TTL_SECONDS` (≤900).
