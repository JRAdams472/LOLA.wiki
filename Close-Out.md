# Close-Out — UAT & Hardening

M14 proved the original megaplan security posture end-to-end. M20 later
re-ran the same close-out discipline across the M15–M19 operating layer.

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
`__Host-` handles → `bff_sessions` transit ciphertext). All ten phases
merged over MPE-271…MPE-290; phase 10 (MPE-279) completed the combined
permission-matrix re-run, invariant evidence map, recovery rehearsal
(migrate → snapshot → rekey → restore → wrong/absent-key denial),
docs/wiki refresh, and the final OWASP + ADR-drift gate on MPE-270.

## December 2026 dependency remediation (MPE-439)

The December supply-chain patch was deliberately narrow: LOLA stayed on
`net10.0` per ADR-0001, aligned the API Dockerfile build/runtime images on
the .NET 10 line, and moved security-relevant NuGet packages to the latest
versions that explicitly support .NET 10 instead of freezing stale 10.x
pins. `Microsoft.Bcl.Cryptography` is now an explicit patched control-plane
reference, superseding the vulnerable transitive 10.0.2 resolution.

MPE-440 landed the .NET/runtime/megaplan patch train; MPE-441 landed the
npm lockfile remediation. Final evidence: `dotnet list package
--vulnerable --include-transitive` reports no vulnerable packages in any
project; `npm audit --audit-level=high` exits zero in both clients;
production-only audit remains clean. Full verification after the final
rebase was 990/990 .NET tests and 301/301 web/portal tests green. The
remaining 18 moderate advisories in each client are dev-only Jest 30.5.x
`glob`/`minimatch` transitives with no safe non-downgrade upstream fix;
that refresh remains tracked as MPE-215.

## Phase-2 close-out (M20)

M20 re-verified the M15–M19 operating layer rather than adding feature
surface. The threat model gained a Phase-2 STRIDE delta for the mutation
log, PII-free task queue, validation ingress, document intelligence, and
TPO roles. Backup/restore, retention, crypto-shred, and seal/unseal drills
ran against a tenant carrying the Phase-2 tables. `docs/uat-matrix.md`
extends row-by-row evidence through M19, including the extended
Seq/Jaeger/log audit and the partner-role deny matrix.

Current verification headline at the M20 gate: **990 .NET tests** green,
web unit/integration **301/301**, officer/vendor marquees green, portal
borrower suite **6/6**, partner marquee **2/2**, zero PII marker hits in
the extended observability sweep. The only documented coverage exception
is the pre-existing portal partner area floor gap tracked as MPE-355.

## Close-out tickets

Planned megaplan leftovers are now ticketed:

- **MPE-359** — ISPPr e-signature / ESIGN e-consent integration
- **MPE-362** — MPEx cross-service contract tests for LOLA integration
- **MPE-360** — LOLA production vendor selection and real adapter onboarding
- **MPE-361** — LOLA custom workflow-orchestration UI
- **MPE-357** — LOLA production self-hosted ML document classifier
- **MPE-358** — LOLA cross-lender TPO federation

Other M20 follow-ups: **MPE-352** production first-officer bootstrap,
**MPE-355** portal partner coverage floor, plus pre-existing residuals
MPE-225/231/232/238/215 tracked in Backlog.
