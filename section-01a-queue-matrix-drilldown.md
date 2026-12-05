# Queue Matrix Drill-down

**Status:** Implemented  
**Parent module:** [Payment Control Room](section-01-payment-control-room.md)

## Question answered

Which individual requests make up a specific request-type and organizational-unit intersection?

## Input

The already-loaded payment queue, grouped by normalized request type and unit. Priority identifiers are layered onto the same rows.

## User action

The user double-clicks a non-empty matrix cell. A compact modal lists the request number, requester, unit, amount, beneficiary/account owner, description, type, and director decision date. The user closes the modal without leaving the wallboard.

## Decision enabled

The matrix can be used as an operational entry point rather than a static heatmap. A supervisor can move from an aggregate hotspot to the exact requests behind it, while preserving the one-screen monitoring context.

## Connections

Rows marked with a priority indicator are managed in [Special Priorities](section-02-special-priorities.md). The drill-down does not itself mutate a request or claim that a request is assigned to a specific operator.

## Synthetic scenario

**Synthetic data:** A cell labeled “Expense × Growth” contains 5 requests. The modal reveals that Request 1042 has the largest amount and an active priority marker, while Request 1047 is the oldest. The user decides to open the priorities workspace for the marked item.

