# Security Model

LOLA stores protected personal data. These invariants are non-negotiable
and outrank convenience (source of truth: `AGENTS.md`).

## The ten invariants

1. **No plaintext PII at rest** — `[PiiClass]`-annotated fields are
   ciphertext in the tenant DB (OpenBao transit, per-tenant DEK); the
   file itself is SQLCipher-encrypted.
2. **PII-free egress contract** — DTOs toward MPEx are statically
   verified to carry no PII-class members (reflection-based CI
   "PII firewall"). ISPPr payloads carry only template-required fields.
3. **Zero PII in logs/traces** — Serilog sensitive-data masking; audit
   events record field *classes*, never values.
4. **Append-only, hash-chained audit** — every PII read/write attributed
   (actor, tenant, entity, field class, reason); audit rows are never
   updated or deleted.
5. **TLS on every hop** — API, MinIO, MPEx, ISPPr; service-to-service
   auth via OIDC client-credentials.
6. **Immutable application snapshots** — submitted applications are
   append-only versions; never UPDATE a submitted snapshot.
7. **Secrets never in repo** — env/docker-secrets and OpenBao;
   `data/` and local MCP config stay untracked; gitleaks runs in CI.
8. **Masked-by-default UI** — SSN-class fields render masked; reveal is
   an explicit authorized, audited action.
9. **Crypto-shredding erasure** — erasure destroys tenant data keys
   before files; Reg B/ECOA 25-month retention honored first.
10. **SQLite hygiene pragmas** — `secure_delete=ON`,
    `auto_vacuum=FULL`, WAL checkpoint discipline, `foreign_keys=ON` on
    every tenant connection.

## Tenant isolation

- One SQLCipher file per tenant under `TENANT_DATA_DIR`; the per-tenant
  file key is a DEK wrapped by OpenBao transit.
- `tid` claim → active-tenant resolution once per request in
  middleware; unknown/inactive tenants are refused with 403. There is
  no code path that names another tenant's file.
- Cross-tenant path IDs are rejected at both the endpoint guard and the
  handler (GraphQL can't bypass it).

## Masking model

Role → visibility map decides which `PiiClass` members arrive
plaintext vs masked (absence of a `role_visibility` row = masked):

| Role | Plaintext classes | Masked classes |
|---|---|---|
| TenantAdmin | all 8 (Name, Address, Contact, Ssn, Dob, Account, Income, Other) | — |
| LoanOfficer | Name, Address, Contact, Income, Other | Ssn, Dob, Account |
| Borrower | — | all |
| Service | — | all |
| (no role grant) | — | all |

Masking is applied through the shared `InvokeMaskedAsync` seam on every
admin route, so REST and GraphQL produce byte-identical masking. When
plaintext is genuinely required, `POST …/applications/{id}/reveal`
with a validated reason code returns the unmasked document to
TenantAdmin/LoanOfficer only — and writes a `reveal` event carrying
that code, never free-text prose, to the hash-chained audit log
(see [[Audit and Retention]]).

## Cryptography

- **Envelope encryption:** OpenBao transit wraps per-tenant DEKs and
  per-field ciphertext (`IFieldCipher`); blind indexes (`IBlindIndex`)
  allow equality lookups without decrypting.
- **OIDC:** RSA signing + encryption keys; dev keys are generated under
  gitignored `data/oidc/` — production must source key material from a
  KMS/HSM or mounted secret.
- **Passwords:** Argon2id (`Argon2PasswordHasher`).
- **Invites:** 256-bit RNG tokens; only the SHA-256 hash is stored.
- **Erasure:** crypto-shredding — destroy the tenant's transit key +
  DEK, then the file; retention rules gate the schedule.
- **Session custody:** the browser never holds token material — an
  opaque `__Host-` handle maps to a control-plane `bff_sessions` row
  (access/refresh tokens as transit ciphertext). Resolution is
  namespace-pinned per BFF client, `auth_version`-revalidated live,
  and fail-closed (MPE-289/290).

## Hardening gates

Every milestone ends with an OWASP + hardening review posted to its
milestone ticket. Findings become tickets; criticals block close.
M3's gate produced MPE-88…MPE-92 (dev-login hardening, production
config, input validation, operator-identity design, dependency
advisories).
