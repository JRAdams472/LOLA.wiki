# Close-Out — UAT & Hardening (M14)

The megaplan's final milestone: prove the security posture end-to-end,
re-verify every milestone, and close out cleanly.

## UAT matrix

`docs/uat-matrix.md` re-verifies **every acceptance bullet on all 15
milestone tickets** live on the dev compose stack — bullet → check →
result → evidence. Headline results:

- **416 .NET tests** green (Release) · coverage **89.7%** overall,
  every module ≥80% floor
- web **79/79** + portal **45/45** jest · marquee e2e: officer journey,
  vendor seam (poll + push webhook), portal invite→download,
  vendor-denial, idle-session expiry — all green
- Full live lifecycle on a scratch tenant: provision → draft → submit
  → fees (Zara) → price+lock (MPEx) → package (ISPPr, presigned 900s)
  → vendor order → retention 409 → forced erase → crypto-shred
  verified (keys destroyed, client revoked, restore fails, audit
  spine `retention_override`→`isppr_key_revoked`→`vault_purged`→
  `tenant_erased`)
- Masked-by-default (`•••3456`), audited reveal, blind-index search,
  cross-tenant 403, MISMO round-trip, vault quarantine→clean — all
  exercised live

## PII-in-logs audit

Broadened sweep (all services, not just vendor paths): 2000 Seq events
+ 45,916 raw log lines + Jaeger span attributes — **0 hits** for
SSN/name/DOB/account shapes. Span names carry route templates only.

## Drills

Backup/restore, crypto-shredding, retention gate, and OpenBao
seal/unseal — executed live on scratch tenants with transcripts on
MPE-234. Three latent defects found and fixed in-phase (backup-dir
permissions, ISPPr erasure DI registration, empty-bucket purge).

## Hardening gates

Per-milestone OWASP + ADR-drift gates posted on every milestone
ticket (M1–M13 closed with gate comments; M14's gate lands with the
milestone close).

## UAT findings → follow-ups

- **MPE-238** — `healthz` + `/account/login` share the global
  rate-limit bucket (probe flapping under burst)
- **MPE-231** — push-channel submitted-order timeout/reconciliation
- **MPE-232** — webhook signature hex-case handling
- **MPE-225** — officer vocabulary in borrower own-application
  projections (M12 carry-over)
- **MPE-215** — dev-only npm transitive advisories (jest/eslint
  `glob`/`minimatch`)

## Security remediation (MPE-270)

A 10-phase plan from the `62f5516` security review, phased on the
parent ticket — fleet/tenant authority split, operation permissions on
REST + GraphQL, bound invites, scoped partner queries, audited access
changes, `auth_version` privilege revalidation, control-plane
encryption with keyed DbUp migrations, production-profile boot
validation, and BFF token custody moved server-side (opaque
`__Host-` handles → `bff_sessions` transit ciphertext). Phases 1–9
merged over MPE-271…MPE-290; phase 10 (MPE-279) runs the combined
permission-matrix re-run, invariant evidence map, recovery rehearsal
(migrate → snapshot → rekey → restore → wrong/absent-key denial),
docs/wiki refresh, and the final OWASP + ADR-drift gate on MPE-270.

## Close-out tickets (planned per megaplan)

- **ISPPr** project — e-signature / ESIGN e-consent
- **MPEx** project — contract tests
- **LOLA** project — real vendor selection (replaces stub adapters)
- **LOLA** project — custom workflow-orchestration UI
