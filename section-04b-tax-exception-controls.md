# Tax Exception Controls

**Status:** Implemented  
**Parent module:** [Tax Invoice Control](section-04-tax-invoice-control.md)

## Question answered

Are invoices in two sensitive groups — over-limit and deferred/mixed-settlement — in an allowed final state?

## Input

The current tax-invoice snapshot, including classification, settlement method, and response status. The reviewed UI defines rejected or cancelled as the allowed states for these controls.

## User action

The user opens each control panel, sees total and unresolved counts, and inspects every exception whose status is still pending or confirmed.

## Decision enabled

The workflow turns a broad invoice file into a small, explicit exception list. It does not infer a tax conclusion beyond the rule encoded in the reviewed interface.

## Connections

The same records remain searchable in the main [Tax Invoice Control](section-04-tax-invoice-control.md) table and retain their deadline context from [Reaction Deadlines](section-04a-tax-reaction-deadlines.md).

## Synthetic scenario

**Synthetic data:** Ten over-limit invoices are present: eight rejected, one cancelled, and one confirmed. The confirmed item is counted as an open exception. A deferred invoice still waiting for reaction is also flagged.

