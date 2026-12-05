# Financial Control Center

A workspace for finance teams to **prioritize payments, plan daily funding, monitor tax-invoice deadlines, and reconcile bank activity** without working across disconnected reports.

[Explore the modules](#explore-the-modules) · [See the architecture](#how-the-system-fits-together) · [Check implementation status](guide-status-and-evidence.md)

![Finance dashboard mockup showing the payment queue, priority exceptions, and daily funding with synthetic data](visual-hero.svg)

*Illustrative mockup with synthetic data, not a production screenshot.*

## The problem

A payment list can tell a finance team what is open, but not what to review first or how much cash is needed on a selected day. Tax invoices and bank reconciliation add separate follow-up queues. This workspace brings those decisions into one place while keeping the underlying financial records read-only.

## A quick walkthrough

1. **Find what needs attention.** Start in the [Payment Control Room](section-01-payment-control-room.md), then open the requests behind a busy queue segment or check [Special Priorities](section-02-special-priorities.md).
2. **Turn the queue into a funding plan.** Schedule selected requests, then use [Daily Funding](section-03b-daily-funding.md) to see how scheduled payments, cheques, and credit repayments add up for the day.
3. **Review exceptions.** Use [Tax Invoice Control](section-04-tax-invoice-control.md) to prioritize approaching deadlines and [Bank Reconciliation](section-05-bank-reconciliation.md) to separate clear matches from items that need a person to investigate.

## Explore the modules

### Payment operations
- [Payment Control Room](section-01-payment-control-room.md): queue health, overdue items, [matrix drill-down](section-01a-queue-matrix-drilldown.md), and optional [market context](section-01b-market-context.md).
- [Special Priorities](section-02-special-priorities.md): a shared queue for urgent exceptions.

### Liquidity management
- [Payment planning](section-03-liquidity-planning.md) and [liquidity overview](section-03a-liquidity-overview.md): see the pipeline and schedule upcoming payments.
- [Daily Funding](section-03b-daily-funding.md): break down the cash requirement for a selected date.
- [Payable Cheques](section-03c-payable-cheques.md) and [Credit Repayments](section-03d-credit-repayments.md): trace the obligations that feed the daily total.

### Tax and reconciliation
- [Tax Invoice Control](section-04-tax-invoice-control.md): review [response deadlines](section-04a-tax-reaction-deadlines.md) and [exceptions](section-04b-tax-exception-controls.md).
- [Bank Reconciliation](section-05-bank-reconciliation.md): compare statements with the ledger, review [monthly fees](section-05a-monthly-bank-fees.md), and open the [Excel review export](section-05b-reconciliation-export.md).

### Administration and prototype
- [Access Administration](section-07-access-administration.md): manage who can view each area and perform specific actions.
- [Collector Operations](section-06-collector-operations.md) **(prototype)**: preview the collection-slip queue. Approve and correction actions are not wired up.

## How the system fits together

![Diagram showing read-only source data and validated uploads passing through application services into the finance workspaces](visual-information-flow.svg)

*Illustrative architecture with generic systems and synthetic examples.*

Read-only feeds and validated uploads enter the application. The dashboard stores its own schedules, priorities, and results separately from upstream records.

[System architecture](guide-architecture.md) · [Data and resilience](guide-data-and-resilience.md) · [Access and privacy](guide-security-and-privacy.md)

## Scope and evidence

Six of the seven areas are implemented in the reviewed local version; Collector Operations is a prototype. Production rollout and measured business impact were not verified. This case study includes documentation and synthetic mockups only, not source code or production data.
