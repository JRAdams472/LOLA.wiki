# Operations Runbooks

Index of the operational runbooks in the repo — DR, unseal, retention,
backup/restore, and identity ops. These are the drill-tested
procedures (M14 Phase 2 executed them live on scratch tenants).

## `docs/openbao-runbook.md`

OpenBao operations for `lola-transit` + `lola-kv`:

- Unseal (dev auto-unseal vs. production multi-share), seal status,
  scoped tokens
- Per-tenant transit keys (`tenant-<id>`, `tenant-<id>-idx`), rotation
  via rewrap, crypto-shred key destruction
- **DR section (M14):** sealed-vault recovery, production multi-share
  unseal, auto-unseal options (KMS/HSM in real deployments),
  root-token revocation/rotation, transit-key loss consequences
  (key loss = data unrecoverable by design), restore-from-backup
  sequence

## `docs/data-plane-runbook.md`

Tenant file lifecycle:

- `data/tenants/<id>.db` ACLs, WAL + `secure_delete`/`auto_vacuum`/
  `foreign_keys` pragmas, single-writer concurrency
- Backup (`POST /api/admin/tenants/{id}/backup` → file + sha256
  manifest) and restore (manifest verified first)
- Erasure: retention gate (409 inside the 25-month Reg B window),
  forced erase requires a reason (`retention_override` audit event),
  key destruction before file deletion, control-plane residuals
  (svc client, users, invites, vault bucket)
- Retention dry-run procedure + failure notes (incomplete-provisioning
  tenants erase cleanly; sealed OpenBao fails loudly)

## `docs/identity-runbook.md`

- OIDC clients (per-audience PKCE clients, per-tenant `svc-<id>`
  service clients, `lola-ops` platform operator)
- Provisioning pipeline steps (registry → transit-keys → data-file →
  migrate → activate → svc-client → isppr-docs → vault-bucket)
- Invite ops, group/role→visibility management

## `docs/threat-model.md` · `docs/uat-matrix.md`

STRIDE threat model (see [[Threat Model]]) and the milestone UAT
matrix (see [[Close-Out]]) — both M14 deliverables.

## Drills executed (proof on MPE-234/MPE-235)

1. **Backup/restore** — manifest sha256 verified → mutate → restore →
   mutation reverted
2. **Crypto-shred** — erase → file+backups gone, transit keys
   destroyed, svc client revoked (`invalid_client`), restore 404s
3. **Retention** — erase blocked 409 in-window → force w/o reason 400
   → force+reason → `retention_override` event
4. **OpenBao seal/unseal** — sealed → ops fail `503 Vault is sealed` →
   unseal → recovery, no silent corruption
