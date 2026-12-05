# Access Administration

**Status:** Implemented  
**Primary audience:** System administrators

![Illustrative permission administration using synthetic users](visual-module-access.svg)

*Illustrative mockup — Synthetic data. Not a production screenshot.*

## Question answered

Who may access each workspace, and which users may perform controlled actions inside it?

## Input

Dashboard-owned user records, roles, active state, salted password digests, and explicit permissions.

## User action

An administrator creates a user, selects an admin or user role, assigns tab and action permissions, activates or deactivates the account, and can reset the password. Admins can also configure how long optional market context appears on the wallboard and how frequently it rotates.

## Decision enabled

Access can follow least-privilege boundaries: for example, one user may view reconciliation without refreshing ledger data or running a new match, while another can perform both actions.

## Connections

Permissions gate the Payment Control Room, priorities, liquidity scheduling, tax upload, reconciliation actions, Collector Operations, market rotation, user management, and developer tools. Page access and protected API routes use the same permission vocabulary.

## Synthetic scenario

**Synthetic data:** User “Analyst A” receives view access to liquidity and reconciliation, plus permission to run reconciliation, but no user-management or tax-upload access. “Supervisor B” can manage priorities and payment schedules.

