# Roadmap — RealestateOS

> Governance repo for RealestateOS (Real Estate OS). Docs only; no code. Dates are CT. Unknown values say TBD. CRM opportunity: none found (TBD).
> Office twin: `office/ROADMAP.xlsx`. Consolidated from balamsass/RelestateOS `docs/governance/` at `main` `8d22dfc` (PR #70) and `docs/product/real-estate-os-roadmap.md`.

## Releases and milestones

| ID | Milestone | Owner | Start | End | Status |
|---|---|---|---|---|---|
| P1-13 | Phases 1–13 (deals, RBAC, audit, dashboard, vault, money, MCP, UI, backup, auth, CRM + MLS) | REOS team | TBD | TBD | Done |
| R0/R1/R2/R3 | Persist/RBAC lessons; relationships; referrals; goals | REOS team | TBD | TBD | Done |
| R5/R6/R8/R9 | Daily plan hints; AI daily brief; households; attribution | REOS team | TBD | TBD | Done |
| R7a | Important dates → dashboard/plan/brief | REOS team | TBD | TBD | Done (in tree; PHASES.md text stale) |
| PR70 | Platform done-for-now on main 8d22dfc (PR #70); live checks pass (Fly MCP, Vercel prod) | REOS team / Jay | 2026-10-10 | 2026-10-10 | Done |
| GOV | Governance repo seeded | Jay | 2026-10-10 | 2026-10-10 | In progress |
| T6 | Custom domain | TBD | TBD | TBD | Deferred |
| R4 | Optional opportunity layer | TBD | TBD | TBD | Not started (needs Lead contract) |
| R7 | Map/nearby, marketing, mobile, full calendar | TBD | TBD | TBD | Not started (needs Lead contract) |
| R9b | Lifetime value; focus/effort | TBD | TBD | TBD | Not started (needs Lead contract) |
| R10 | Team routing; brokerage intelligence | TBD | TBD | TBD | Not started (needs Lead contract) |

Completion dates for past releases are not recorded in the source docs (TBD). Commit refs: R1 `543de05`, R2 `c6f24e1`, R3 `1814b28`, R5 `e6aa973`, R9 `a4eb646`, R6 `9f874d8`, R8 `a285463`.

## Planned releases (from the product roadmap)

| Release | Outcome | Depends on | Notes |
|---|---|---|---|
| R4 | Optional opportunity layer | R2, Start-deal rule | Skip until a brokerage needs a pre-deal pipeline |
| R7 remainder | Map, marketing, mobile, full calendar | R1, contact addresses, R7a | Split when contracted |
| R9b | Lifetime value, focus/effort | R9 | No hard-coded LTV formulas yet |
| R10 | Team routing, brokerage intelligence | Team RBAC, R7 | |

Rule: do not start the next slice until the Lead publishes a contract.

## Imported roadmap record (balamsass/RelestateOS `docs/governance/` at `main` `8d22dfc` (PR #70))

This is the development record of the roadmap already written in `docs/product/real-estate-os-roadmap.md` and `docs/orchestration/PHASES.md`. Baseline: `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88`. This review adds no release.

### Done on this commit

The product roadmap marks these done: Phases 1–13, R0, R1, R2, R3, R5, R6, R8, and R9.

`docs/orchestration/PHASES.md` still says R7a is not merged to `main`. The important-date code is in this commit (`src/lib/services/contacts/important-dates-monitor.ts`). The governance progress file records that fact. This review does not edit `PHASES.md`.

Pull request 68 is the tip: sticky and anchor navigation. `docs/orchestration/PHASES.md` records that package as implemented. HA flags, Fly deploy, and spend stays are holds in that same file. This review does not change those holds.

### Stated and not started

The product roadmap leaves these unstarted until a later contract:

| Release | Stated outcome | Stated dependency |
| --- | --- | --- |
| R4 | Optional opportunity layer | R2 and the Start-deal rule |
| R7 remainder | Map, marketing, mobile, full calendar | R1, contact addresses, and R7a |
| R9b | Lifetime value and focus or effort | R9 |
| R10 | Team routing and brokerage intelligence | Team RBAC and R7 |

`docs/product/real-estate-os-roadmap.md` says not to start the next slice until the Lead publishes a contract. That sentence still stands.

### Holds this review does not change

`docs/orchestration/PHASES.md` and `docs/orchestration/STATE.md` keep these holds:

- Live MCP `vault_execute`, `commissions_record_actual`, and `backup_restore` stay off unless the matching env flag is `1`.
- Live MCP `commissions_disburse` stays fail-closed.
- Fly deploy of the MCP host and of scheduled backup cron stays on deploy hold.
- Paid Sentry and linked database apply stay on their existing holds.

This pull request does not deploy and does not merge.

### Gap closure

This branch starts at `2bdc9a249ddc123ab68e4a4448f606d809cc1e64`. The plan is [plan-close-recorded-gaps.md](./plan-close-recorded-gaps.md). The three gaps in [gaps.md](./gaps.md) are closed. This branch adds no release. The holds above stay as written.
