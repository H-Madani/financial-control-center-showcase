# Collector Operations

**Status:** Prototype  
**Primary audience:** Finance operators reviewing submitted collection slips

![Illustrative Collector Operations queue using synthetic data](visual-module-collector.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

Which submitted collection transactions are waiting for review, need correction, are ready for accounting export, or have already been exported?

## Input

The reviewed adapter can read bounded transaction states from a configured internal API and map them into a normalized queue with reference, date, operation type, amount, source account label, description, and status.

## User action

The prototype interface filters the queue by pending, needs correction, ready, or all, and reserves a detail panel for the selected item. Review-action buttons are visible but disabled in the reviewed implementation.

## Decision enabled

At prototype stage, the screen validates the queue model and intended review states. It does **not** yet enable a completed correction/approval workflow.

## Connections

A future completed workflow would send reviewed items toward an accounting export, but no finished mutation endpoint or export generator was found for this module. It therefore remains separate from the implemented [Bank Reconciliation](section-05-bank-reconciliation.md) process.

## Synthetic scenario

**Synthetic data:** The mock queue shows 12 pending slips, 3 needing correction, and 7 ready for export. Selecting Slip C-104 displays its amount and masked source account. The prototype cannot yet submit a review decision.

