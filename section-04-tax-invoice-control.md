# Tax Invoice Control

**Status:** Implemented  
**Primary audience:** The finance or tax operator responsible for daily invoice review

![Illustrative tax-invoice control board using synthetic invoices](visual-module-tax.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

Which tax invoices require action before their response window expires, and which special invoice groups violate an explicit review rule?

## Input

A user-uploaded CSV export with a stable expected structure. Fields used by the interface include seller name, tax invoice number, seller identifier, settlement method, response time remaining, total amount, and response status.

## User action

An authorized user uploads the latest snapshot. The application validates and replaces the current file, then shows deadline buckets, response statuses, high-value pending invoices, searchable details, and special control panels.

## Decision enabled

The team can work from one current snapshot and focus on invoices that risk automatic system confirmation or violate a special control rule. The workflow does not claim to write back to the tax platform.

## Connections

The main workflow branches into [Reaction Deadlines](section-04a-tax-reaction-deadlines.md) and [Exception Controls](section-04b-tax-exception-controls.md). Upload permission is administered separately in [Access Administration](section-07-access-administration.md).

## Synthetic scenario

**Synthetic data:** A new CSV contains 120 invoices. Eight are pending, three have fewer than five days remaining, and one special-control invoice is in a disallowed confirmed state. The operator filters the exception before reviewing lower-risk invoices.

