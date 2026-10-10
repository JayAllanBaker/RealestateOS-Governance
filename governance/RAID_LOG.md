# RAID log — RealestateOS

> Governance repo for RealestateOS (Real Estate OS). Docs only; no code. Dates are CT. Unknown values say TBD. CRM opportunity: none found (TBD).
> Office twin: `office/RAID_LOG.xlsx`. Severities set on 2026-10-10 are proposed; Jay to confirm.

| ID | Type | Description | Owner | Severity | Mitigation / response | Status | Raised | Source |
|---|---|---|---|---|---|---|---|---|
| R-01 | Risk | Live MCP `vault_execute`, `commissions_record_actual`, `backup_restore` could be enabled by an env flag set to `1` without the human gate. | Jay | High | Keep flags off; lift only after a separate human gate (Jay GO). | Open (hold in place) | 2026-10-10 | roadmap.md Holds; dependencies.md |
| R-02 | Risk | Code repo is in a personal GitHub account (balamsass), not the HTI org. | Jay | Medium | Jay to decide on transfer or access arrangement. | Open | 2026-10-10 | GitHub metadata |
| R-03 | Risk | Backups need `REAL_ESTATE_OS_BACKUP_ENCRYPTION_KEY` (name only); losing the key loses encrypted backups. | Heather / Jay | High | Store the key in a managed secret store with an owner; test restore. | Open | 2026-10-10 | dependencies.md (D13b) |
| A-01 | Assumption | Platform is done-for-now; no active release until a Lead contract. | Jay | Low | Re-plan when a contract is published. | Open | 2026-10-10 | Jay status; product roadmap |
| A-02 | Assumption | REOS agent team (Plan, Develop, Review, QA) remains the delivery model. | Jay | Low | Confirm when the next slice starts. | Open | 2026-10-10 | Jay brief |
| I-01 | Issue | Imported docs (baseline `708fead`) state Fly deploy of the MCP host is on hold, but 10/10 status says Fly MCP live checks pass. | Jay | Medium | Reconcile `docs/orchestration/PHASES.md`/`STATE.md` with the live state in the product repo. | Open | 2026-10-10 | roadmap.md; Jay status |
| I-02 | Issue | Product records disagree with code: PHASES.md and product roadmap say R7a not merged; STATE.md names `ba79ed55`; DOMAIN.md backup/roles text stale. | REOS Plan | Low | Docs-only PR in the product repo to align records. | Open | 2026-10-10 | progress.md |
| I-03 | Issue | No CRM opportunity exists for RealestateOS. | Jay | Low | Jay decides whether to create one; then rename this repo with the OPP ID if wanted. | Open | 2026-10-10 | CRM search 2026-10-10 |
| I-04 | Issue | T6 custom domain deferred; production runs on the Vercel default domain. | Jay / Heather | Low | Runbook exists (T6-CUSTOM-DOMAIN-RUNBOOK); resume on Jay GO. | Deferred | 2026-10-10 | Jay status |
| D-01 | Dependency | Next release needs a published Lead contract. | Lead (Jay) | Medium | — | Open | 2026-10-10 | product roadmap |
| D-02 | Dependency | Paid Sentry and linked database apply stay on holds. | Jay | Medium | Lift only on Jay GO. | Open (hold) | 2026-10-10 | roadmap.md Holds |
| D-03 | Dependency | `commissions_disburse` stays fail-closed. | Jay | High | No change without a design + Jay GO. | Open (hold) | 2026-10-10 | roadmap.md Holds |
| D-04 | Dependency | Governance repo hosting (HealthTrixssLLC creation returned 403; org base permission is read). | Jay | Medium | Resolved: hosted at JayAllanBaker/RealestateOS-Governance (D-012). | Closed | 2026-10-10 | GitHub 403, 2026-10-10 |

## Imported dependencies (balamsass/RelestateOS `docs/governance/` at `main` `8d22dfc` (PR #70))

Dependencies already stated in `docs/product/real-estate-os-roadmap.md` and `docs/orchestration/PHASES.md`. Baseline: `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88`.

| Later work | Depends on | Where that is stated |
| --- | --- | --- |
| R4 opportunity layer | R2 referrals and Start deal as the only convert path | `docs/product/real-estate-os-roadmap.md` |
| R7 map, marketing, and mobile | R1 activities, contact addresses, and R7a dates | `docs/product/real-estate-os-roadmap.md` |
| R9b lifetime value | R9 conversion and attribution | `docs/product/real-estate-os-roadmap.md` |
| R10 team routing | Team RBAC and R7 | `docs/product/real-estate-os-roadmap.md` |
| Goal daily mix hints | Period goals | `DOMAIN.md` Daily plan |
| Daily brief prose | Goal evaluation, daily mix, and Today’s Focus facts | `DOMAIN.md` Daily brief |
| Deal close through MCP | A granted `deal_close` approval and `execute_deal_close` | `AGENTS.md` |
| Vault execute, commission actual, and backup restore through MCP | The matching env flag set to `1` after a separate human gate | `docs/orchestration/PHASES.md` |
| Document-requirement blockers | An org catalog row. An empty catalog stays a warning | `docs/orchestration/PHASES.md` |
| Encrypted backup create | `REAL_ESTATE_OS_BACKUP_ENCRYPTION_KEY`, unless unencrypted create is explicitly allowed | `REQUIREMENTS.md` D13b |

Service code depends on `ActorContext` minted by the server. Tool arguments do not supply roles, permissions, or surface. That dependency is stated in `AGENTS.md`.

### Gap closure

This change adds no later release. `deal.close` does not depend on the required-document catalog. Closing readiness may report a missing catalog row. The deal service still closes the deal when human approval is present. That limit is X18b.

The scorer steps RS1–RS20 and the bands SB1–SB4 copy `src/lib/services/contacts/relationship-score.ts`. They do not change a roadmap dependency. They do not change the score math.
