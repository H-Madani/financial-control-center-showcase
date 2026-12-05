# Status and evidence

Status labels in this showcase follow a conservative rule:

- **Implemented** — a user-facing route exists and the relevant read/write API or domain service is present.
- **Prototype** — a meaningful interface or adapter exists, but an important action or integration is explicitly incomplete.
- **Planned** — described in documentation or UI copy without a corresponding complete workflow. Planned items are not presented as delivered modules.

| Area | Status | Evidence reviewed | Limitation |
|---|---|---|---|
| Payment Control Room | Implemented | Monitor page, feed adapter, matrix drill-down, refresh and display controls | Production data quality not verified |
| Special Priorities | Implemented | Priority page, protected API, durable override store | Operational adoption not verified |
| Liquidity Management | Implemented | Planning, overview, daily, cheque routes; scheduling store and tests | Production forecast accuracy not verified |
| Tax Invoice Control | Implemented | CSV upload API, parser, snapshot store, deadline and exception UI | Source CSV is manually supplied |
| Bank Reconciliation | Implemented | XLSX parser, matching service, ledger adapter, export workbook | Matching quality on production data not verified |
| Collector Operations | Prototype | Protected queue route, internal API adapter, queue interface | Review buttons have no mutation route and are disabled |
| Access Administration | Implemented | User CRUD API, roles, permissions, session protection | Production identity-provider integration not found |
| Production rollout | Not verified | Deployment documentation and container files exist | No environment or deployment evidence reviewed |

The review deliberately makes no claim about the creator's formal role, team size, timeline, KPI improvement, cost saving, or financial impact.

