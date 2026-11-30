# Document Intelligence

M18 adds local document understanding to the borrower vault. The feature
is deliberately additive: virus safety and storage custody come first,
classification happens inside the tenant boundary, and uncertain output
becomes officer-visible work instead of silent automation.

## Pipeline position

Uploads still follow the M10 vault path:

1. streamed multipart upload into quarantine
2. magic-byte/content allowlist and size bound
3. chunked AEAD sealing in the tenant vault
4. ClamAV scan
5. document classification before the row can become `clean`

The classifier reads only a bounded 2 MiB plaintext head inside the
scan-drain worker. Plaintext is not durable, document bytes never leave
LOLA for a SaaS classifier, and classification failure does not turn an
infected or unreadable file into a trusted document.

## Classifier seam

`IDocClassifier` is the boundary. The deterministic rule classifier is
the default; a stub can be selected with `DOC_CLASSIFIER=stub` without
changing pipeline code. A production self-hosted ML model is intentionally
deferred and tracked as **MPE-357** — it must remain inside the same
trust boundary and preserve the deterministic fallback/canary path.

Classification output is stored as `vault:`-encrypted
`classification_json` on the tenant document row. Officer surfaces may
show metadata — detected kind, confidence, finding names, and extracted
**field names** — but never extracted field values.

## Findings → conditions

Classification is useful only when it feeds the auditable work loop:

- a matching required document closes its linked `doc_required` condition
- `expired_doc`, `kind_mismatch`, and `unreadable` open blocking
  replace-document conditions
- employer/property locality divergence opens a `distance_check` review
- no findings means no condition; reclassification converges rather than
  accumulating duplicates

Every condition transition lands in audit and the `loan_events` spine.
Machine attribution is explicit (`auto:<source>`), and low-confidence or
contradictory evidence must not silently auto-close a requirement.

## Officer surface

![Closing documents with classification intel](images/officer-closing.png)

The officer Closing Costs & Docs surface shows vault rows with detected
kind/confidence chips and finding chips. The visible example is synthetic
wiki data. Officers can see *that* a W2 was read and which field names
were extracted; the extracted employer, wages, and other values remain
sealed in the encrypted classification payload.

## Borrower surface

![Borrower documents and conditions](images/portal-documents.png)

Borrowers see the result as plain-language asks under **What we need** —
for example, replacing an expired document. They never see internal
condition kinds, classifier rules, actor names, or extracted document
intelligence. Partner users receive the same stripped condition shape and
only their own uploads.

## Negative cases

- Unreadable or binary input falls back safely and opens review work.
- Classifier exceptions are audited; they do not bypass ClamAV or
  silently promote trust.
- Misclassification is a visible workflow risk, not a silent data-change
  channel.
- Logs, traces, audit rows, and loan events carry kinds/confidence/
  finding names only — never document text or extracted values.
