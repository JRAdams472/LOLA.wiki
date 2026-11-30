# TPO Partners

M19 adds a deliberately narrow third-party-origination channel: lenders
can invite external **Brokers** and **Realtors** into their tenant and
link them to individual loan applications without making them staff.
The partner channel is an authorization boundary first and a UI second.

## Invite and organization attribution

- Partner invites are **TenantAdmin-only**
  (`POST /api/admin/tenants/{id}/partner-invites`) and carry `role` +
  `org`; acceptance through the same single-use hashed invite flow puts
  the user in the external-role group and stores the organization on the
  control-plane user row.
- TenantStaff link or unlink a partner per application with
  `PUT/DELETE …/applications/{id}/partners/{userId}`. Both transitions
  write `partner_linked` / `partner_revoked` to the loan-event spine and
  the audit chain.
- There is no officer-console partner-management screen yet; links are
  API operations in this milestone and are covered by the live marquee.

## Row-scoped access model

`application_partners` is the whole reach of a Broker/Realtor:

- `GET …/applications` is SQL-scoped to linked rows only.
- Cross-linked application reads are uniform 403s; application writes,
  draft creation, admin surfaces, reveal, staff events, pricing, fees,
  vendor orders, and non-letter packages remain closed.
- Detail reads use `PartnerApplicationDto` — status, step, version,
  submitted timestamp, and loan amount only. Partner roles have no
  `role_visibility` rows, so there is no partner reveal path and no
  plaintext borrower PII projection.
- Partner vault uploads reuse the M10 quarantine → ClamAV → clean
  pipeline, but registry reads are filtered to rows the partner uploaded
  themselves. Borrower and officer uploads are invisible.
- Conditions use the stripped borrower-language projection — no internal
  actor, rule, or extracted document intelligence.

## Partner portal

Broker/Realtor sessions landing in the borrower portal redirect to
`/partner`. The list is server-authoritative: revoked or never-linked
applications cannot be hidden client-side because they are never sent.

![Partner linked-loan list](images/portal-partner-list.png)

The detail page shows the allowlisted metadata, open conditions, and
only the partner's own uploads:

![Partner application detail](images/portal-partner-detail.png)

## Pre-approval letters

`POST …/applications/{id}/preapproval-letters` is the only generated-
document channel open to a partner. Staff may use it on any application;
a partner may use it only on a linked application. The payload builder
for the ISPPr `preapproval-letter` template is intentionally minimal:

- borrower name
- requested amount
- expiration date
- lender identity

No SSN, date of birth, income, employment, assets, or property address
crosses for this letter. Generated rows land in the normal document
registry and download through the same audited, per-call presigned
capability redirect as other packages, but partner document reads are
narrowed to `preapproval-letter` rows on linked applications.

Partner-triggered requests write `preapproval_requested` with actor
`partner:{userId}` to both the tenant audit chain and `loan_events`, so
external action attribution survives without exposing borrower values.
Unlinking the partner closes detail, upload, document, and letter access
immediately.

## Verification

The live marquee (`clients/portal/e2e/partner-marquee.spec.ts`) runs the
full broker path on the real compose stack — invite, accept, link,
linked-only list, cross-link 403, masked detail, own-uploads-only vault,
ISPPr pre-approval letter, presigned download, audit/event attribution,
and unlink closure — plus the realtor invite/link variant. Screenshots
come from the isolated `lolashots` stack and use synthetic `example.test`
identities only.
