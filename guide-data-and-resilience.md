# Data contracts and resilience

The project does more than render tables: it establishes explicit boundaries around incoming operational data.

## Input patterns observed

- **Read-only CSV feeds** for payment queues, liquidity pipeline records, outstanding cheques, and scheduled credit repayments.
- **User-supplied CSV snapshot** for tax invoices when no direct system integration is available.
- **User-supplied XLSX statement** for bank reconciliation.
- **Cached ledger extract** selected by account and date range for reconciliation.
- **External market feed** for optional wallboard context.
- **Internal API adapter** for the Collector Operations prototype.

## Validation and normalization

The implementation checks required headers, parses Persian and Arabic digits, normalizes Persian characters, validates dates and amounts, rejects duplicate identifiers where appropriate, and maps source statuses to bounded domain states. Bank files are streamed and size-limited rather than loaded without constraint.

## Failure behavior

Read-only feeds retain the last known good snapshot. The health endpoint distinguishes normal, degraded, and error states. Local development can fall back to atomic JSON files with backups, while the server design uses PostgreSQL for dashboard-owned state.

## What was not verified

- Production refresh frequency and service-level targets.
- Accuracy of any production source system.
- Production-scale performance or concurrency.
- Business outcomes produced by the application.

Those items require environment evidence and should not be inferred from the repository alone.

