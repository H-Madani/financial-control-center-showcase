# Tax Reaction Deadlines

**Status:** Implemented  
**Parent module:** [Tax Invoice Control](section-04-tax-invoice-control.md)

## Question answered

Which pending invoices are closest to the end of their source-reported response window?

## Input

The latest validated tax-invoice snapshot, especially response status and remaining reaction days.

## User action

The user reads critical and urgent counts, reviews the remaining-time distribution, searches by seller or identifier, and filters status or settlement method.

## Decision enabled

The operator can order daily review by remaining time and avoid overlooking a pending item in a large seasonal file.

## Connections

This timeline view shares the same invoice snapshot as [Exception Controls](section-04b-tax-exception-controls.md), but answers a time-risk question rather than a rule-compliance question.

## Synthetic scenario

**Synthetic data:** Invoice TX-204 has 2 days remaining, Invoice TX-219 has 7, and Invoice TX-230 has already been rejected. The operator works TX-204 first and removes rejected records from the pending filter.

