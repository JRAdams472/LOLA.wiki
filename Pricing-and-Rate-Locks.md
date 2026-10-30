# Pricing and Rate Locks

M7 wired the `PPE` workflow seam to a live pricing engine: loan
scenarios leave LOLA **PII-free**, MPEx evaluates eligibility and
prices rates, and every step lands on an append-only, audited spine
inside the tenant file.

## The egress firewall

`IPricingService` is the only contract handlers see:

```csharp
Task<PricingEvaluation> EvaluateAsync(
    PricingScenario scenario, PricingRequestOptions options,
    CancellationToken ct = default);
```

`PricingScenario` mirrors MPEx's `LoanScenario` — `loan`, `property`,
`borrower`, `scenario` sections with **no identity fields** (no
names, SSNs, DOBs, addresses, emails, phones). A reflection-based CI
guard scans the egress namespace: any member carrying `[PiiClass]`
or matching the denylist (ssn/name/dob/email/phone/address…) fails
the build — the firewall already caught `IPricingService.Name` in
review, which is why the adapter identity is `Adapter`.

`ScenarioMapper` builds the scenario straight from the catalog
(`loan.*`, `subject_property.*`, `party[0].credit_*`,
`declaration.*`) and normalizes enum values into MPEx vocabulary —
`credit_model` maps to the `FICO`/`VantageScore`/`F10T`/`Other`
spellings.

## Adapters

- `StubPricingAdapter` (default, `PRICING_ADAPTER=stub`) — returns a
  fixed product set; used by the whole hermetic test surface.
- `MpexPricingAdapter` (`PRICING_ADAPTER=mpex`) — Dex
  `client_credentials` via `MPEX_TOKEN_URL`/`_CLIENT_ID`/`_CLIENT_SECRET`/
  `_AUDIENCE` with an expiry-cached, single-flight token
  (invalidate + retry once on 401); calls eligibility then pricing
  for eligible products only; typed `PricingAdapterException`
  (`Auth`/`Rejected`/`Unavailable`/`Contract`) drives the outbox's
  retry-vs-DLQ decision. The eval `HttpClient` is bounded to 30s —
  the drain loop can't stall behind a hung call.

Swapping vendors = implementing `IPricingService`. A second
implementation (`AltStubPricingAdapter`) proves it in the API suite
end-to-end.

## The outbox

`POST /api/tenants/{id}/applications/{appId}/price` does not call
MPEx inline. `pricing_evals` + `pricing_outbox` insert **in one
transaction** → `202` + eval id. The `PricingOutboxWorker`
(`PRICING_OUTBOX_ENABLED`/`_INTERVAL_MS`) drains pending rows per
registry tenant under an explicit `TenantContext`; transient errors
reschedule `5s × 2ⁿ` (cap 5m), dead-letter at 5 attempts or on a
non-retryable adapter error. `UNIQUE(request_hash)` makes a
byte-identical re-request a no-op returning the original eval id —
and no duplicate audit event.

`GET …/pricing` returns the latest eval; `GET …/pricing/history` the
full append-only spine. `POST …/price {asOf}` re-evaluates against a
historic publication snapshot (MPEx resolves each artifact's latest
published row `<= asOf`) and tags the outbox row `reval`.

Every non-deduped enqueue writes `price_eval` to the tenant audit
log (field classes, never values).

## Rate locks

`POST …/lock {productCode, rate, lockTermDays}` requires a `done`
eval containing that offer; `expires_utc = locked + term` —
persisted with product, rate, price, investor, actor, and the
**frozen paths** in `rate_locks` (append-only; re-locking appends).

While a lock is `active`, `UpdateDraft` and `CorrectApplication`
reject patches to `ScenarioMapper.FrozenPaths` — the catalog fields
that determined the eval (`loan.base_amount`, `loan.ltv`,
`party[0].credit_score`, …) — with **409 + `frozenFields`**
naming the offending paths. Everything else stays editable.

`POST …/unlock {reason}` releases the lock (reason required,
`rate_unlock` audit) and the freeze lifts. `GET …/lock` returns the
active lock; `ApplicationDto.Lock` carries status + expiry on REST
and GraphQL.

> Constraint: the frozen set pins `party[0]` — when multi-borrower
> pricing lands it needs index parameterization.

## Surfaces

| Endpoint | Actor | Result |
|---|---|---|
| `POST …/applications/{id}/price` | staff | 202 + eval id |
| `GET …/pricing` | staff/borrower-own | latest eval |
| `GET …/pricing/history` | staff | append-only spine |
| `POST …/lock` | staff | lock + expiry |
| `POST …/unlock` | staff | clears freeze |
| `GET …/lock` | staff/borrower-own | active lock |
