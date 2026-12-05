# Liquidity Planning

**Status:** Implemented  
**Primary audience:** Finance leaders and treasury-facing operators

![Illustrative liquidity planning board using synthetic requests](visual-module-liquidity.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

Which in-flight payment requests need a payment date, and how can many requests be scheduled with minimal interaction?

## Input

Payment requests in the supported workflow stages: finance review, finance-director review, executive review, treasury registration, and waiting for payment. Each record includes workflow stage, readiness, amount, due context, unit, type, and beneficiary details.

## User action

The user filters by planning state, workflow stage, unit, and readiness; selects one or many requests; and assigns a Persian-calendar payment date. A saved schedule belongs to dashboard state rather than changing the upstream request.

## Decision enabled

The payment pipeline becomes an explicit forward plan. Unplanned, overdue, today, and future requests are separated so leadership can decide what requires a date next.

## Connections

- Scheduled data feeds [Liquidity Overview](section-03a-liquidity-overview.md) and [Daily Funding](section-03b-daily-funding.md).
- Outstanding obligations from [Payable Cheques](section-03c-payable-cheques.md) and [Credit Repayments](section-03d-credit-repayments.md) are combined at the daily-funding layer, not mixed into request scheduling.

## Synthetic scenario

**Synthetic data:** Twelve requests have no payment date. A user filters to “ready for payment,” selects four requests, and schedules them for 1406/02/18. The overview immediately separates the newly scheduled amount from the remaining unplanned pipeline.

