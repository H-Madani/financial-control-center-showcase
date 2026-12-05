# Payment Control Room

**Status:** Implemented  
**Primary audience:** Finance operators and accounting supervisors

![Illustrative Payment Control Room with synthetic queue data](visual-module-control-room.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

What is currently sitting in the payment queue, where is work accumulating, and is the overall queue within the configured working-time threshold?

## Input

A read-only payment-request feed containing request status, unit, request type, amount, timestamps, requester, beneficiary/account information, and workflow context. The monitor can use a current feed, a last-known-good cached snapshot, or local sample data when no feed is configured.

## User action

The operator scans the headline counts, queue health, SLA distribution, and the request-type-by-unit matrix. Text scaling can be switched between laptop, large-screen, and TV modes. The display refreshes automatically and can surface active special priorities.

## Decision enabled

The team can choose which queue segment to inspect first without exposing a long operational table on the wallboard. The screen communicates workload shape rather than assigning ownership to a named individual.

## Connections

- Double-clicking an active matrix cell opens [Queue Matrix Drill-down](section-01a-queue-matrix-drilldown.md).
- Active overrides from [Special Priorities](section-02-special-priorities.md) appear as a focused strip.
- The bottom trend area can optionally rotate to [Market Context](section-01b-market-context.md).
- The same payment feed contributes requests to [Liquidity Management](section-03-liquidity-planning.md) through a broader pipeline view.

## Synthetic scenario

**Synthetic data:** The monitor shows 42 open requests. The “Expense × Operations” cell contains 8 requests and is visually stronger than neighboring cells; two items are beyond the working-time threshold. An operator opens the cell to inspect those eight items before reviewing lower-volume segments.

