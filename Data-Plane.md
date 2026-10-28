# Data Plane — per-tenant SQLCipher vaults (M4)

Every tenant's borrower data lives in **one SQLCipher-encrypted SQLite
file** (`data/tenants/<tenant>.db`), keyed with a per-tenant 256-bit
file key that exists only as OpenBao transit ciphertext at rest
(`tenants.db_key_wrapped`). There is no code path that can name another
tenant's file: request-scoped queries open through `TenantContext` only
(a reflection-based CI guard proves no data-plane API takes a tenant
parameter), and operator job surfaces take a registry-derived
`TenantRecord`.

## Connection contract

Every keyed open — request or job — applies, in order:

```sql
PRAGMA key = "x'<hex>'";
PRAGMA secure_delete=ON;
PRAGMA auto_vacuum=FULL;
PRAGMA journal_mode=WAL;
PRAGMA foreign_keys=ON;
```

Pooling is deliberately OFF: a pooled physical connection would hold
the tenant handle *and* its plaintext key across requests.

## Lifecycle

```
registry → transit-keys → data-file → migrate → activate → svc-client
```

Provisioning creates only the keyed empty file; schema lives in DbUp
append-only migrations (`Lola.DataPlane/Migrations/*.sql`) applied by
`TenantMigrationRunner` over a keyed `IConnectionManager`. A failed
migrate leaves the registry row `provisioning` — re-running resumes.

Fleet rollout: `POST /api/admin/migrations` (Provision policy) rolls
every active tenant to latest, isolating per-tenant failures, and
records status in control-plane `tenant_migrations`. Each file's own
`SchemaVersions` journal stays authoritative.

## Repository seam

`TenantRepository` is a **provisional** base over the scoped
`TenantConnectionFactory` (protected `OpenAsync`/`QueryAsync`/
`ExecuteAsync`, no tenant parameters). `SchemaInfoRepository` is the
first consumer — reports `schema_info` version + DbUp journal. M5
reshapes the seam for real MISMO repositories.

## Backup / restore

| Route | Effect |
|---|---|
| `POST /api/admin/tenants/{id}/backup` | `VACUUM INTO` snapshot + sha256 manifest |
| `GET /api/admin/tenants/{id}/backups` | manifest list, newest first |
| `POST /api/admin/tenants/{id}/restore` | verified swap (see below) |

Snapshots land in `data/backups/<tenant>/<utc>.db` **encrypted under
the tenant's own file key** — wrong/absent key reads them as
`file is not a database`. They are normalized to `journal_mode=DELETE`
so each is a single byte-stable artifact (a WAL-mode file is never
byte-stable: every keyed open checkpoints and re-encrypts pages).

Restore order: manifest sha256 → **read-only** keyed `integrity_check`
(zero mutation; wrong key dies here) → live `wal_checkpoint(TRUNCATE)`
(busy aborts before the swap) → file swap → post-swap keyed verify.
Snapshot names are flat files in the tenant's backup dir only — the
manifest list + path-shape guard makes traversal-shaped names 404.

## Erasure (crypto-shredding)

`DELETE /api/admin/tenants/{id}` (Provision policy):

1. `DestroyAsync` — two-step transit deletion of BOTH `tenant-<id>`
   and `tenant-<id>-idx` keys. From this point every ciphertext,
   blind index, wrapped file key, AND backup snapshot is permanently
   unrecoverable.
2. Delete `<tenant>.db` (+ `-wal`/`-shm`) and `data/backups/<id>/`.
3. Registry status → `retired`.

Keys die **before** files (invariant 9): a crash mid-erasure leaves
ciphertext nobody can unwrap — deletion is cleanup, not the security
boundary. Reg B/ECOA retention gating lands in M6; until then this is
an explicit operator action only.

## Ops

See `docs/data-plane-runbook.md` — filesystem ACLs (0600/owner/volume
rules), WAL single-writer guidance, restore during write-quiet windows,
failure notes.
