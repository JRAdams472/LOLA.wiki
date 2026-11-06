# Fees and Overrides

M8 wired the `Fee` workflow seam to a live fee engine: loan scenarios
leave LOLA **PII-free**, Zara evaluates the TRID fee rules, and every
line item lands on an append-only spine inside the tenant file with an
audited override surface on top.

## The egress firewall

`IFeeService` is the only contract handlers see:

```csharp
Task<FeeEvaluation> EvaluateAsync(
    FeeScenario scenario, FeeRequestOptions options,
    CancellationToken ct = default);
```

`FeeScenario` carries `loan` (purpose/type/amount/term), `property`
(state/zip/county/purchase-price/est-value), and `borrower`
(VA-eligible/discount-points/self-employed) sections — **no identity
fields**. The same reflection-based CI guard that protects the pricing
namespace scans `Lola.Application.Fees` — it caught `FeeVariant.Name`
in review, which is why the variant tag field is `Label`.

## Adapters

- `StubFeeService` (default, `FEE_ADAPTER=stub`) — deterministic demo
  items across LE sections; used by the hermetic test surface.
- `ZaraFeeAdapter` (`FEE_ADAPTER=zara`) — `POST /api/evaluate/{env}`
  with `{tenantId, scenario}`; bearer token from `ZARA_TOKEN` or
  `ZARA_TOKEN_FILE` (re-read near `exp`, 401 → re-read + retry once);
  typed `FeeAdapterException` (`Auth`/`Rejected`/`Unavailable`/
  `Contract`) drives retry-vs-DLQ; eval `HttpClient` bounded to 30s.
  **Vendor transform:** the adapter omits `property.zip` — Zara's own
  PII guard denies it; county/state still cross, which is what the fee
  rules actually key on.

Swapping vendors = implementing `IFeeService`. A second implementation
(`AltStubFeeService`) proves it in the API suite end-to-end — and
emits `ufmip` only for `loan.type=fha`, which is how the comparison
e2e proves variants produce genuinely different fee sets.

## The outbox

`POST …/applications/{appId}/fees` does not call Zara inline.
`fee_evals` + `fee_outbox` insert **in one transaction** → `202` +
eval id. `FeeOutboxWorker` (`FEE_OUTBOX_ENABLED`/`_INTERVAL_MS`)
drains pending rows per registry tenant; transient errors reschedule
`5s × 2ⁿ` (cap 5m), dead-letter at 5 attempts or on a non-retryable
adapter error. `UNIQUE(request_hash)` makes a byte-identical
re-request a no-op.

Completed evals persist `fee_items` — stable `item_id`s per fee line,
the surface overrides key off.

## Variants — FHA vs conventional side-by-side

`POST …/fees {variants:[{label?, loanType?, discountPoints?}]}`
enqueues **one eval per variant sharing a `batch_id`**. Each variant's
scenario = the document's base scenario with that variant's feature
overrides stamped in (loan type, discount points — the shape
generalizes past product type). The tag is `label ?? loanType ?? ""`;
duplicate tags → 400. Variant rows drain **in parallel**
(`Task.WhenAll`) — each still completes in its own transaction.

`GET …/fees` returns `FeeComparisonDto`: the latest batch's breakdowns
keyed by `variant`, so an FHA column and a conventional column sit
side-by-side. A legacy no-variant request still works — it resolves to
tag `""`.

## Overrides

`PATCH …/fees/{itemId} {amount, reason}` sets an application-level
override keyed by `(app, variant, feeCode, section)` — the variant
dimension keeps an FHA correction from leaking into the conventional
comparison. `amount:null` clears. `reason` is required either way;
every toggle writes `fee_override` / `fee_override_clear` to the audit
spine.

`GET …/fees` shows `{computed, overrideAmount, effective}` per line
and `{computedTotal, effectiveTotal}` per section. Overrides survive
re-evaluation: `CompleteAsync` resyncs inside the same tx — a fee that
reappears goes live, a fee that vanished marks `stale=1` and surfaces
in `staleOverrides` — never silently deleted. Resync is scoped to the
completing eval's variant.

## Surfaces

| Endpoint | Actor | Result |
|---|---|---|
| `POST …/applications/{id}/fees` | staff | 202 + `{batchId, evalIds, deduplicated}` |
| `GET …/fees` | staff/borrower-own | latest batch's `FeeComparisonDto` |
| `GET …/fees/history` | staff | append-only eval spine |
| `PATCH …/fees/{itemId}` | staff | override set/clear + audit |
