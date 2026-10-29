# Applications & Intake — the MISMO domain (M5)

Loan applications are **field-catalog-driven**: one embedded
`mismo-field-map.json` is the single source of truth. Each entry maps a
canonical doc path (`party[0].ssn`) to its MISMO XML path, ULDD field,
`[PiiClass]`, index mode, validation rule, and TRID flag. The JSON1
document store, index columns, validators, masker, and both
interchange mappers all derive from it — full-1003 breadth lives in
data, not hand-written properties.

## Data model

| Table | Purpose |
|---|---|
| `applications` | head row — status, `pipeline_step`, `borrower_user_id`, `current_version`, once-only `trid_clock_start` |
| `application_versions` | append-only JSON1 payloads; `submitted_utc` non-NULL = immutable snapshot (never UPDATEd) |
| `application_parties` | relational index — PII columns hold `vault:` ciphertext only |
| `application_blind_idx` | `idx:` blind-index tokens for searchable PII (ssn/phone/email/address) |
| `application_step_events` | append-only workflow step log (`entered`/`keyed` + actor + reason) |

The crypto boundary is `ApplicationRepository`: `ProtectAsync` encrypts
every catalog PII leaf on write; `RevealAsync` decrypts inside
`CipherContext` on read. The stored payload and index columns never
contain plaintext — proven against real OpenBao + SQLCipher in tests.

## Lifecycle

```
draft → submitted → in_review → decisioned
        └─ operator correction appends a NEW version (never mutates)
```

- **PATCH** by catalog path on drafts only; unknown paths → 400.
- **Submit** runs catalog validation (`required`/`type`/`pattern`/`enum`)
  → failures return HTTP 422 with structured `errors[{path,code,message}]`.
- **Scoping** — officers/admins/services reach any draft; borrowers are
  restricted to own drafts (`borrower_user_id == sub`); transitions and
  blind search are staff-only.
- **Masking** — `DocMasker` walks doc leaves and masks catalog PII
  unless the caller's `VisibilityContext` covers the field's class.
  Export endpoints are the documented exception — a masked MISMO file
  is useless; they stay tenant-scoped and own-draft-guarded.

## Interchange

Hand-rolled, catalog-driven mappers in `Lola.Application/Interop/`:

- `GET .../applications/{id}/export-mismo` — doc → MISMO v3.4-style XML
- `POST .../applications/import-mismo` — XML → new draft (XXE-hardened:
  `DtdProcessing.Prohibit`, null resolver, unknown-element tolerant)
- `GET .../applications/{id}/export-uldd` — `CONTAINER/Field` grouped export

Repeating containers (`PARTY[n]`) map through index splicing between
canonical and MISMO paths.

## TRID clock

The catalog flags the six Reg Z trigger fields (name, income, SSN,
property address, estimated value, loan amount). First co-presence
stamps `trid_clock_start` — a NULL-guarded UPDATE makes it once-only.
Reads expose `tridClockStart` + `tridDeadlineUtc` (stamp + 3 business
days; federal-holiday refinement tracked in MPE-115).

## Workflow seam

`POSIntake → Validate → PPE → Fee → Doc → Package` — forward-only, one
step at a time. Intake/Validate are real (submit advances a passing
draft into `Validate`); the rest are registered but seam-keyed for
M7–M9 — attempts reject 400 and record a `keyed` audit event.
`GET .../applications/{id}/steps` reads the append-only step history.
