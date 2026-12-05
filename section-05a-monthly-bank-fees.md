# Monthly Bank Fee Reconciliation

**Status:** Implemented  
**Parent module:** [Bank Reconciliation](section-05-bank-reconciliation.md)

## Question answered

Does the monthly aggregate of standalone bank-fee transactions match the corresponding accounting entry?

## Input

Bank transactions classified as standalone fees and ledger entries tagged as fee records in the secondary-language description. Fees embedded in another transaction, such as a cheque collection, are intentionally excluded from the monthly aggregate rule.

## User action

The user reviews one row per Persian month: bank row count, bank net amount, ledger amount, difference, status, and the expected ledger tag format.

## Decision enabled

The user can determine whether a monthly fee journal entry is missing or differs from the bank total without forcing one-to-one matching where the accounting process uses a monthly aggregate.

## Connections

Fee results are written to a dedicated worksheet in [Reconciliation Export](section-05b-reconciliation-export.md) and excluded from normal open-item matching.

## Synthetic scenario

**Synthetic data:** Nine standalone fee rows total 18.4M for month 1406-02. The ledger contains one tagged entry for 18.0M, leaving a 0.4M difference for review.

