# Conditions & Tasks

M15–M17 turn loan state into an auditable work loop: mutations write a
hash-chained event spine, conditions represent required resolution, and
the task engine derives a PII-free next-best-work queue for officers.

## Mutation event log (M15)

`loan_events` is an append-only, hash-chained table inside each tenant's
SQLCipher file. Every mutation writer emits its event in the **same**
`BEGIN IMMEDIATE` transaction as the mutation itself, so there is no
committed state change without its event and no event without the state
change.

- Draft field diffs, fee overrides, pipeline transitions, reveals, and
  condition transitions all carry typed event kinds.
- PII-class before/after values are stored as `idx:` blind-index HMAC
  tokens. The log proves that a value changed without storing the value.
- `GET …/applications/{appId}/events` is the staff read surface;
  `GET /api/tenants/{id}/events/verify` recomputes the chain and reports
  the first broken sequence on tamper.

## Conditions

`conditions` tracks resolution items opened manually by staff or by
machine attribution (`auto:<source>`). The lifecycle is deliberately
small and auditable:

- `open → closed` — close reason required
- `open → waived` — waiver reason required; waived is terminal
- `closed → open` — reopen when the underlying need returns

Every transition writes both the tenant audit spine and a `condition_*`
loan event. Blocking conditions feed the task queue and borrower-facing
work list. Borrowers and partners receive a stripped projection:
kind/title/state/blocking/dates in borrower language, never internal
details, actor names, rule identifiers, staff reasons, or extracted
document values.

## Next-best-task queue (M16)

![Officer queue](images/officer-queue.png)

The officer queue is a ranked operational surface, not a copy of borrower
data. `tasks` lives in the **control plane** and carries references,
generated titles, skill tags, state, due ordering, and actor attribution
only. The reflection-based task firewall proves public task types have no
PII-shaped members; free-text condition titles are deliberately not copied
into queue rows.

The evaluator derives work from tenant state:

- open blocking conditions
- failed or referred pipeline steps
- TRID clock proximity
- stale drafts
- validation exceptions and classifier-driven document replacement needs

Tasks rank priority → due → sequence. Claim and complete move
`open → claimed → done` with audited control-plane transitions; a claim
conflict returns 409 rather than overwriting another officer's work.
Reads refresh the evaluator lazily, so resolving the source (for example
waiving a condition or completing a step) converges the derived task
without a background worker.

## Validation feedback loop (M17)

MPEx and ISPPr can return machine findings through
`POST /api/vendor-webhooks/{source}/validation`. `{source}` is a
whitelist, the body is HMAC-signed and bounded, and the `vendor_feedback`
ledger dedupes `(source, feedback_id)` atomically. A replay returns
`200 {"status":"duplicate"}` with no second domain write.

Findings enter the same condition/task loop instead of bypassing it:

- `cleared` auto-closes its linked open condition
- `data_error` / `missing_field` / `exception` open `data_validation`
  conditions linked to the receipt
- `exception` or error severity blocks and derives a high-priority
  `validation_exception` task
- advisory findings stay non-blocking

Every accepted receipt writes `validation_received` to audit and the
loan-event spine. Forged signatures, missing signatures, unknown sources,
and oversized bodies fail closed before domain mutation.

## Boundary rules

- The queue is PII-free by construction; it is safe for control-plane
  operators to see operational references, never borrower attributes.
- Machine-opened work is officer-visible. Silent auto-closure is limited
  to explicit positive validation or matching-document rules.
- Partner/borrower projections never expose internal rule metadata or
  staff-only reasoning.
- Events and audit rows are append-only; correction happens through new
  events, never mutation of history.
