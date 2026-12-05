# Bank Reconciliation

**Status:** Implemented  
**Primary audience:** Accounting operators reviewing bank-to-ledger differences

![Illustrative bank reconciliation summary using synthetic data](visual-module-reconciliation.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

Which bank transactions match accounting-ledger entries, which are plausible candidates, and which remain open on either side?

## Input

A user-selected bank statement in XLSX format and a cached read-only ledger extract filtered to the relevant bank account and Persian-calendar date range. The ledger contract includes description, secondary-language description, debit, credit, follow-up reference, date, and account dimensions.

## User action

The user selects an account, enters a date range, uploads the statement, and runs reconciliation. The dashboard summarizes exact matches, items needing review, open bank items, and open ledger items. Detailed review is delivered through an Excel workbook rather than crowded into the dashboard.

## Decision enabled

The user can separate reliable matches from human-review candidates and isolate the remaining work. Matching stages prioritize shared tracking references plus amount validation, then constrained amount/date candidates.

## Connections

Standalone bank charges are handled by [Monthly Bank Fees](section-05a-monthly-bank-fees.md). Full detail is delivered through [Reconciliation Export](section-05b-reconciliation-export.md). Access to ledger refresh, reconciliation execution, and viewing can be granted separately.

## Synthetic scenario

**Synthetic data:** A statement has 64 rows and the ledger extract has 61. Fifty-four rows match on a shared reference and amount; five become review candidates based on amount and date; five bank rows and two ledger rows remain open.

