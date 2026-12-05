# Daily Funding Requirement

**Status:** Implemented  
**Parent module:** [Liquidity Planning](section-03-liquidity-planning.md)

## Question answered

For a selected Persian-calendar date, what funding is required from scheduled requests, due cheques, and scheduled credit repayments?

## Input

Three bounded inputs are combined: dashboard payment schedules, outstanding normal cheques that meet the due-state rules, and non-archived credit repayments with a matching next-payment date.

## User action

The user selects today, a nearby working day, or a custom Persian date. The page shows the requirement for that day, amounts due through that date, and the remaining unplanned payment requests.

## Decision enabled

The user receives a transparent composition of the selected day's requirement rather than one unexplained total. Each component remains traceable to its own detailed workflow.

## Connections

Request schedules come from [Liquidity Planning](section-03-liquidity-planning.md); cheque detail comes from [Payable Cheques](section-03c-payable-cheques.md); scheduled credit obligations come from [Credit Repayments](section-03d-credit-repayments.md).

## Synthetic scenario

**Synthetic data:** On 1406/02/18, scheduled requests total 4.8B, normal cheques total 1.1B, and credit repayments total 0.6B. The page presents a combined 6.5B requirement and separate drill-down counts for each component.

