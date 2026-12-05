# Liquidity Overview

**Status:** Implemented  
**Parent module:** [Liquidity Planning](section-03-liquidity-planning.md)

## Question answered

How much value is moving through each payment stage, unit, type, readiness state, and planned date?

## Input

The normalized liquidity pipeline plus saved payment schedules.

## User action

The user reads aggregate cards and charts, then filters the underlying requests. The overview separates ready-to-pay value, urgent items, and requests that still lack a plan.

## Decision enabled

Leadership can see concentration and readiness before opening a detailed scheduling queue. The page supports prioritization; it does not claim to forecast bank balances or cash collections.

## Connections

The overview summarizes decisions made in [Liquidity Planning](section-03-liquidity-planning.md). Selecting a date-specific need moves the user to [Daily Funding](section-03b-daily-funding.md).

## Synthetic scenario

**Synthetic data:** The overview shows 18.4B in the pipeline, of which 6.1B is ready for payment and 3.2B remains unplanned. The largest unit concentration is “Operations.” A leader opens planning filtered to that unit.

