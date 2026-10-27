# LOLA

**LOLA** is a multi-tenant loan-origination system for protected personal
data: MISMO-aligned borrower intake + a loan-officer console, backed by
SQLCipher-encrypted SQLite files (one per tenant) with OpenBao envelope
encryption, OpenIddict identity, and secured egress to MPEx
(pricing/eligibility — PII-free) and ISPPr (document packages).

Backend: C# / .NET 10, ASP.NET Core, Dapper + DbUp (no EF). Web clients:
Next.js App Router + TypeScript (scaffolded in a later milestone).

## What's shipped

| Milestone | Surface | Status |
|---|---|---|
| M0/M1 | Workspace, solution scaffold, REST/GraphQL shell, data layer, observability, CI | Done |
| M2 | OpenBao foundation — raft auto-unseal, transit envelope encryption, per-tenant DEKs, `IFieldCipher`, blind indexes, `[PiiClass]` Dapper protection, rotation/rewrap, crypto-shred | Done |
| M3 | Control plane — OpenIddict OIDC server, users/groups/roles, role→visibility masking, tenant provisioning pipeline, borrower invites, rate limits | Done |

## Wiki pages

- [[Security Model]] — the ten non-negotiable invariants
- [[Identity and Tenancy]] — OIDC endpoints, roles, tenant resolution,
  invites, rate limits

## Key docs (in repo)

- `docs/adr/` — locked architecture decision records (ADR-0001…0011)
- `docs/megaplan-mpe-63.md` — milestone plan
- `docs/openbao-runbook.md` — transit keys, unseal, crypto-shred
- `docs/identity-runbook.md` — OIDC clients, provisioning, invite ops
- `AGENTS.md` — invariants, coverage policy, workflow rules

## Verification

```bash
dotnet format --verify-no-changes && dotnet build && dotnet test
docker compose up --build   # openbao + seq + jaeger + minio + clamav
```
