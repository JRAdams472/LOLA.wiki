# Identity and Tenancy (M3)

Control-plane identity surface: OpenIddict OIDC server, users, groups,
roles, tenant lifecycle, and borrower invites — all over the
control-plane SQLite DB (auth identifiers only; PII lives in the data
plane). Operational detail: `docs/identity-runbook.md`.

## OIDC endpoints

| Endpoint | Purpose |
|---|---|
| `GET /connect/authorize` | authorization-code + **mandatory PKCE** (login cookie required) |
| `POST /connect/token` | code exchange, refresh, client-credentials — `auth-tight` 10/min/IP |
| `GET /connect/userinfo` | `sub`, `name`, `tid`, `roles` |
| `GET /connect/logout` | end session |
| `POST /connect/revoke` | token revocation |
| `GET|POST /account/login` | dev login form (Argon2 verify → `lola.auth` cookie) — placeholder until the real UIs land |
| `POST /bff-sessions` + `/resolve` + `/touch`, `DELETE /bff-sessions/{handle}` | server-side BFF session custody — opaque handle → access token; `BffStore` policy only, rate-limit exempt |

Tokens: opaque reference access tokens (30 min), signed JWT id_tokens,
rotating refresh tokens (14 d) — a redeemed refresh is **immediately
refused** (`RefreshTokenReuseLeeway = 0`).

**BFF session custody (MPE-289/290):** browsers hold only an opaque
`__Host-` handle; access/refresh tokens live in control-plane
`bff_sessions` rows as transit ciphertext. Resolve revalidates the
stored `auth_version` against the live directory on every call
(privilege changes kill held sessions immediately), slides the idle
bound on live traffic, and fails closed — a dead store denies rather
than leaking a token fallback.

## Clients

- `lola-officer-console` — public, PKCE, `localhost:3200` callback
- `lola-borrower-portal` — public, PKCE, `localhost:3300` callback
- `lola-bff-console` / `lola-bff-portal` — confidential,
  client-credentials + `lola-bff` scope; tokens carry `lola_bff_ns`
  pinning the session namespace (wrong-namespace handles never resolve)
- `lola-svc` — confidential, client-credentials (global; no `tid`)
- `svc-{tenant}` — confidential, created per tenant by the provisioning
  pipeline; tokens carry `tid` and are confined to that tenant

## Roles and groups

`TenantAdmin`, `LoanOfficer`, `Borrower`, `Service` — roles attach to
users via tenant groups. Group membership → roles → data visibility
(see [[Security Model]] for the masking map).

## Tenant provisioning

`POST /api/admin/tenants` runs the re-entrant pipeline:

```
registry → transit-keys → data-file → activate → svc-client
```

Idempotent: a re-run resumes a stuck provision and does **not** return
the service secret again (it's hashed at rest; plaintext is shown once).

`GET /api/admin/tenants/{id}` — status view (own-tenant for user
tokens; Service may inspect any tenant).

## Borrower invites

1. `POST /api/admin/tenants/{id}/invites` (TenantAdmin/LoanOfficer) —
   256-bit token, only SHA-256 stored, 72h TTL. In dev the
   `IInviteDelivery` seam returns the link directly
   (`PORTAL_BASE_URL`); a real impl emails it.
2. `POST /api/invites/accept` (public, `auth-tight`) — set-password;
   creates an active Borrower in the tenant's `borrowers` group.
   Single-use enforced atomically; second accept → 400.

## Rate limits

- `auth-tight`: 10/min per IP — `/connect/token`, `/api/invites/accept`
- Global: 200/min fixed window

## Tenant resolution

`tid` claim → `TenantContext` + `CipherContext` + `VisibilityContext`
once per request (`TenantResolutionMiddleware`). Unknown/inactive →
403. The tenant data-file key is enforced lazily — control-plane
endpoints don't need it; data-plane connections refuse without it.

## Tests

94 test cases; the marquee e2e covers provision → service secret once
→ idempotent re-run → officer PKCE login → invite → accept →
borrower PKCE login → `tid` claim → admin denial → service-token
tenant scoping.
