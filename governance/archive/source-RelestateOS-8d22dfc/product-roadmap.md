
# Real Estate OS — product roadmap

Maps the Referral Maker competitive blueprint (`docs/product/referral-maker-crm-competitive-feature-blueprint.md`) onto this repository’s actual dependencies.

Gap detail: `docs/product/referral-maker-blueprint-gap-analysis.md`.  
Orchestration: `docs/orchestration/PHASES.md`.  
Release records: `docs/orchestration/releases/`.

## North-star loop

```
FINANCIAL GOAL → REQUIRED GCI → REQUIRED CLOSINGS → REQUIRED OPPORTUNITIES
→ REQUIRED REFERRALS / LEADS → HIGHEST-VALUE RELATIONSHIPS → REQUIRED ACTIVITIES
→ TODAY'S ACTION PLAN → ACTIVITY COMPLETED → REFERRAL GENERATED → OPPORTUNITY
→ TRANSACTION → CLOSING → REVENUE / GCI → REFERRAL ATTRIBUTION
→ RELATIONSHIP STRENGTHENED → NEXT BEST ACTION
```

Do not ship isolated features that prevent this loop from becoming one deterministic system.

## Priority bands (blueprint)

| Band | Meaning |
| --- | --- |
| P0 | Competitive foundation |
| P1 | Referral Maker parity |
| P2 | Exceed Referral Maker |
| P3 | Advanced Agent OS |

Sequencing below **adjusts** those bands to what this repo already has. R1, R2, R3, R5, R6, R8, and R9 are complete on `origin/main` and must not be redone. R7a relationship calendar is on this integrate branch (not merged to main).

## Completed releases

| Release | Band | Outcome | Status |
| --- | --- | --- | --- |
| Phases 1–12 | P0 | Deals, RBAC, audit, Action Dashboard, vault, checklists/terms, money, MCP, UI, backup, Supabase Auth, vault storage | Done |
| Phase 13 | P0 | CRM contacts + MLS ingest | Done |
| R0 | — | Persist/RBAC production lessons | Done |
| **R1** | P0/P2 | Relationship rank, health score, activities, timeline, stale Actions | **Done** (`543de05`) |
| **R2** | P0/P1 | First-class referrals, lifecycle, deal link, summarize, MCP, UI | **Done** (`c6f24e1`) |
| **R3** | P0/P1 | Period goals, required production, GCI gap, MCP, `/goals` | **Done** (`1814b28`) |
| **R5** | P1 | Goal-aware daily plan **hints** on `/actions` + MCP `actions_daily_plan` | **Done** (`origin/main`, `e6aa973`) |
| **R9** | P1/P2 | Referral conversion, mix-activity ratio, attributed actual vs estimate GCI | **Done** (`origin/main`, `a4eb646`) |
| **R6** | P2 | AI Daily Brief + talking points + one-shot coach (SpaceXAI; fallback without key; never auto-sends) | **Done** (`origin/main`, `9f874d8`) |
| **R8** | P0/P2 | Households, directed relationship edges, derived referral neighborhood | **Done** (`origin/main`, `a285463`) |
| **R7a** | P1 | Important dates → Action Dashboard / Daily Plan / Brief (no full calendar) | **Done on this integrate branch** (not merged to main) |

## Planned releases

| Release | Band | Outcome | Depends on | Notes |
| --- | --- | --- | --- | --- |
| **R4** | P0 | Optional opportunity layer between referral/lead and deal | R2, Start deal rules | Must not replace deals or silently convert contacts. Skip until a brokerage needs a pre-deal pipeline. Required opportunities remain a **number** on the goal plan. |
| **R7** | P1 | Mapping/nearby + marketing campaigns + mobile-quality UX + full calendar views/sync | R1 activities, contact addresses, R7a | Remainder after R7a; split further when contracted |
| **R9b** | P2 | Lifetime value, focus/effort analysis | R9 conversion/attribution | Do not hard-code LTV formulas before more outcome data exists |
| **R10** | P3 | Team routing, brokerage intelligence, automated marketing | Team RBAC, R7 | |

## Architectural decisions

1. **Deal stays the transaction.** Blueprint “opportunity” is not required to unlock goals. R3 measures production from deals + commission snapshots + referrals + activities.
2. **Action Dashboard stays `todaysFocus` / `scoreAction`.** Goal math produces targets and gap; `DailyPlanService` produces mix **hints**; `BriefService` writes prose over those facts; R9 attribution metrics are derived on `referrals.summarize`. None of them re-rank work items.
3. **Referral remains the R2 entity.** Attribution enhancements add derived metrics on `summarize`; they do not create a second referral table or auto-post commission.
4. **Lead is Contact status** until a contract says otherwise. No parallel Lead aggregate in R3.
5. **Calculations are configurable** (basis points, cents, conversion rates stored on the goal). No Buffini-proprietary coaching numbers.
6. **AI is not the system of record.** Deterministic facts (deals, referrals, activities, goals) feed derived metrics, which feed optional AI recommendations.
7. **Same services power web, MCP, and future mobile.**

## This run

R7a relationship calendar (important-date-driven work) is implemented on this integrate branch. Do not mark it merged to `origin/main` before PR merge. Next bounded candidates are mapping/nearby, marketing/send (HumanApproval), or R9b LTV/focus-effort. Skip R4 unless a brokerage needs a pre-deal entity. Do not start the next slice until the Lead publishes a contract.


