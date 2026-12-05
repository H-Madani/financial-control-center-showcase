# System architecture

The reviewed application is a server-rendered TypeScript web application with protected page and API routes. It separates presentation, domain parsing, external-feed adapters, and durable operational state.

## Logical layers

1. **User experience** — dashboard pages for monitoring, work queues, planning, uploads, reconciliation, and administration.
2. **Protected application APIs** — authenticated endpoints enforce page-level and action-level permissions.
3. **Domain services** — parsers normalize CSV and workbook inputs; domain modules calculate aggregates, deadlines, matching results, and daily funding totals.
4. **Read-only operational feeds** — payment, liquidity, cheque, credit-repayment, market, and ledger inputs are retrieved through configured adapters.
5. **Operational state** — priorities, payment schedules, users, settings, upload metadata, and reconciliation results use PostgreSQL in server mode, with an atomic file-backed fallback for local development.
6. **Resilience and operations** — last-known-good feed snapshots, backup copies, a health endpoint, container definitions, and reverse-proxy configuration are present in the reviewed implementation.

![Illustrative architecture and data boundary](visual-information-flow.svg)

*Illustrative diagram — no production system names, network addresses, or credentials are represented.*

## Important boundaries

- Incoming financial sources are treated as read-only by the dashboard adapters.
- Mutations are limited to dashboard-owned operational state, such as a selected payment date or priority override.
- Upload workflows validate expected file types and contracts before replacing the current snapshot.
- Permission checks exist both in navigation/page access and protected API routes.
- The local code includes a production container topology, but deployment to a production environment was not verified as part of this showcase.

## Technology observed

Next.js, React, TypeScript, PostgreSQL, server-side API routes, ExcelJS, SQL Server-compatible reporting queries, Docker Compose, and Caddy configuration are present in the reviewed project. The showcase intentionally does not copy source, configuration, or deployment values.

