# Special Priorities

**Status:** Implemented  
**Primary audience:** Authorized finance supervisors or leaders

![Illustrative priority queue using synthetic requests](visual-module-priorities.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

Which payment requests should be treated as explicit operational exceptions, independent of the normal working-time order?

## Input

Open payment requests plus dashboard-owned priority overrides. Each override has one of three bounded urgency levels: now, within one hour, or by end of workday.

## User action

An authorized user finds a request and applies or removes an urgency level. The queue presents operational fields such as request number, requester, unit, amount, beneficiary/account owner, description, type, and director decision date.

## Decision enabled

The team receives one shared exception queue instead of relying on informal messages. The feature communicates urgency but does not assign a request to a named finance operator.

## Connections

Active priorities appear on the [Payment Control Room](section-01-payment-control-room.md) and its matrix drill-down. Priority state is stored separately from source-system records, so the source remains read-only.

## Synthetic scenario

**Synthetic data:** Request 1088 is marked “within one hour.” It moves into the active priority list and appears in the wallboard strip. After the request leaves the operational concern, an authorized user removes the override.

