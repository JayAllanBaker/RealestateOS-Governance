
# Roadmap

This is the development record of the roadmap already written in `docs/product/real-estate-os-roadmap.md` and `docs/orchestration/PHASES.md`. Baseline: `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88`. This review adds no release.

## Done on this commit

The product roadmap marks these done: Phases 1–13, R0, R1, R2, R3, R5, R6, R8, and R9.

`docs/orchestration/PHASES.md` still says R7a is not merged to `main`. The important-date code is in this commit (`src/lib/services/contacts/important-dates-monitor.ts`). The governance progress file records that fact. This review does not edit `PHASES.md`.

Pull request 68 is the tip: sticky and anchor navigation. `docs/orchestration/PHASES.md` records that package as implemented. HA flags, Fly deploy, and spend stays are holds in that same file. This review does not change those holds.

## Stated and not started

The product roadmap leaves these unstarted until a later contract:

| Release | Stated outcome | Stated dependency |
| --- | --- | --- |
| R4 | Optional opportunity layer | R2 and the Start-deal rule |
| R7 remainder | Map, marketing, mobile, full calendar | R1, contact addresses, and R7a |
| R9b | Lifetime value and focus or effort | R9 |
| R10 | Team routing and brokerage intelligence | Team RBAC and R7 |

`docs/product/real-estate-os-roadmap.md` says not to start the next slice until the Lead publishes a contract. That sentence still stands.

## Holds this review does not change

`docs/orchestration/PHASES.md` and `docs/orchestration/STATE.md` keep these holds:

- Live MCP `vault_execute`, `commissions_record_actual`, and `backup_restore` stay off unless the matching env flag is `1`.
- Live MCP `commissions_disburse` stays fail-closed.
- Fly deploy of the MCP host and of scheduled backup cron stays on deploy hold.
- Paid Sentry and linked database apply stay on their existing holds.

This pull request does not deploy and does not merge.

## Gap closure

This branch starts at `2bdc9a249ddc123ab68e4a4448f606d809cc1e64`. The plan is [plan-close-recorded-gaps.md](./plan-close-recorded-gaps.md). The three gaps in [gaps.md](./gaps.md) are closed. This branch adds no release. The holds above stay as written.


