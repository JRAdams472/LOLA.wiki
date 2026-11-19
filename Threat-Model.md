# Threat Model

STRIDE over every PII flow, per `docs/threat-model.md` (M14 Phase 1).
This page is the summary; the repo doc is the source of truth with
per-threat mitigations and invariant/ADR anchors.

## Flow stages

| Stage | Surfaces | Boundary crossings |
|---|---|---|
| Ingress | officer BFF, borrower BFF, REST/GraphQL, vendor webhooks, admin API | internet → BFF → API → tenant file |
| At-rest | SQLCipher tenant files, OpenBao transit envelope, MinIO vault, backups | repo→disk, disk→key custody |
| Egress | MPEx (PII-free), ISPPr (manifest fields), vendor allowlist, Zara (PII-free), OpenBao KV | LOLA → authenticated vendor |
| Logs/traces | Seq, Jaeger, redaction filter, classes-only audit | app → observability backends |
| Deletion | crypto-shredding, retention gate, backup shred, secure_delete | key destruction → file purge |

## STRIDE → shipped mitigations (abridged)

- **Spoofing** — OIDC PKCE for humans, client-credentials for services;
  HMAC-SHA256 `X-Vendor-Signature` on webhooks (constant-time compare);
  per-tenant OIDC clients and transit keys.
- **Tampering** — hash-chained audit (`prev_hash`/`hash`, `/audit/verify`
  detects row edits); immutable submitted snapshots; signed backup
  manifests (sha256 verified before restore).
- **Repudiation** — every PII read/write + reveal + retention override +
  erasure writes an attributed audit event (actor, entity, field
  classes, reason — never values).
- **Information disclosure** — ciphertext at rest twice (field-level
  transit + SQLCipher file), masked-by-default responses, audited
  reveal, blind-index search, PII-free MPEx/Zara egress, manifest-only
  ISPPr payloads, zero-PII logs (CI-enforced redaction).
- **Denial of service** — rate limiting (per-IP + dedicated webhook
  policy), stream-bounded bodies, outbox timeouts→DLQ, seal-fails-loud
  OpenBao behavior (proven in the unseal drill).
- **Elevation of privilege** — role→visibility map, staff-only admin/
  audit/reveal surfaces, borrower can't name other tenants or rows
  (403 tenant-scope guard), `PlatformOps` separate from tenant roles.

## Residual risks (R1–R7)

Dev-only accepted risks, all ticketed or documented: single-share dev
unseal custody, dev-only npm transitive advisories (jest/eslint
`glob`/`minimatch` — no high-severity fix), no production WAF,
push-channel submitted-order timeout (MPE-231), webhook hex-case
(MPE-232), borrower vocabulary in projections (MPE-225), real vendor
selection deferred to close-out.
