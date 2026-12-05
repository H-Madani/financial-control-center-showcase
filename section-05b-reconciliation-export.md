# Reconciliation Excel Export

**Status:** Implemented  
**Parent module:** [Bank Reconciliation](section-05-bank-reconciliation.md)

## Question answered

How can accounting users review every reconciliation outcome without turning the dashboard into a dense transaction browser?

## Input

The latest structured reconciliation result: metadata, summary counts, fee summaries, and categorized row detail.

## User action

The user downloads an XLSX workbook. It contains a summary sheet and separate tabs for matched, review, open-bank, open-ledger, and monthly-fee records. Filters, frozen headers, numeric formats, and right-to-left worksheet views support manual review.

## Decision enabled

The dashboard stays focused on status and workload, while the workbook becomes the operational audit artifact for row-level investigation.

## Connections

The export is generated only after [Bank Reconciliation](section-05-bank-reconciliation.md) has produced a result. Formula-like text is escaped before writing spreadsheet cells.

## Synthetic scenario

**Synthetic data:** The workbook opens with a one-page summary, then five detail tabs. An operator filters the “Review” tab to confidence below 80% and assigns those rows for manual checking outside the dashboard.

