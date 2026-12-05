# Payable Cheques

**Status:** Implemented  
**Parent module:** [Liquidity Planning](section-03-liquidity-planning.md)

## Question answered

Which ordinary company cheques are still outstanding, when are they due, and from which company bank account will they be paid?

## Input

A validated read-only cheque feed. The parsing contract excludes guarantee instruments and records that no longer represent an outstanding obligation, based on the source status supplied by the reporting query.

## User action

The user reviews total outstanding value, due-date distribution, and bank concentration; filters by bank; and searches cheque number, beneficiary, or description.

## Decision enabled

Treasury-related users can include only qualifying payable cheques in the daily funding requirement and inspect the obligations behind the total.

## Connections

Due cheque amounts are included in [Daily Funding](section-03b-daily-funding.md). Cheque classification remains separate from payment-request scheduling.

## Synthetic scenario

**Synthetic data:** Seven ordinary cheques remain outstanding. Two cheques totaling 1.1B are due on the selected day from two different bank accounts. Guarantee cheques and settled cheques do not appear in the list.

