# Scheduled Credit Repayments

**Status:** Implemented  
**Parent module:** [Liquidity Planning](section-03-liquidity-planning.md)

## Question answered

Which non-archived credit obligations have a scheduled repayment on the selected day?

## Input

A read-only repayment feed containing an archive flag, next repayment date in compact Persian-date form, amount, and source identifiers. Only active records are included.

## User action

The user does not schedule these obligations in the dashboard. They appear automatically on the matching date in Daily Funding and can be inspected as a separate component.

## Decision enabled

The daily requirement includes fixed repayment commitments without mixing them with manually scheduled payment requests.

## Connections

Repayment amounts contribute to [Daily Funding](section-03b-daily-funding.md). Their source lifecycle remains outside the dashboard.

## Synthetic scenario

**Synthetic data:** An active repayment of 600M has next date `14060218`. Selecting 1406/02/18 includes it in the day's requirement; an otherwise identical archived record is excluded.

