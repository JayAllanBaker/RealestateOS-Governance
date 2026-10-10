# Decision log — RealestateOS

> Governance repo for RealestateOS (Real Estate OS). Docs only; no code. Dates are CT. Unknown values say TBD. CRM opportunity: none found (TBD).
> Office twin: `office/DECISION_LOG.docx`. D-001–D-008 are copied from the product repo; their original dates are not recorded (TBD).

| ID | Date | Decision | Owner | Rationale | Source | Status |
|---|---|---|---|---|---|---|
| D-001 | TBD (pre-10/10) | Deal stays the transaction; an opportunity is not required to unlock goals. | Lead | Keep one transaction entity. | product roadmap, Architectural decision 1 | Active |
| D-002 | TBD (pre-10/10) | Action Dashboard stays `todaysFocus` / `scoreAction`; goal math, daily plan, brief, and attribution do not re-rank work. | Lead | Deterministic ranking. | Architectural decision 2 | Active |
| D-003 | TBD (pre-10/10) | Referral remains the R2 entity; attribution adds derived metrics only. | Lead | No second referral table. | Architectural decision 3 | Active |
| D-004 | TBD (pre-10/10) | Lead is a Contact status until a contract says otherwise. | Lead | No parallel Lead aggregate. | Architectural decision 4 | Active |
| D-005 | TBD (pre-10/10) | Calculations are configurable (basis points, cents, rates stored on the goal). | Lead | No proprietary coaching numbers. | Architectural decision 5 | Active |
| D-006 | TBD (pre-10/10) | AI is not the system of record. | Lead | Deterministic facts feed AI, not the reverse. | Architectural decision 6 | Active |
| D-007 | TBD (pre-10/10) | The same services power web, MCP, and future mobile. | Lead | One service layer. | Architectural decision 7 | Active |
| D-008 | TBD (pre-10/10) | Org required-document catalog feeds closing readiness and does not gate `deal.close` (X18a/X18b). | Lead | Missing catalog row is a warning. | gaps.md item 1 | Active |
| D-009 | 2026-10-10 | Platform declared about 100% done-for-now at `main` `8d22dfc` (PR #70); T6 custom domain deferred. | Jay | Live checks pass (Fly MCP, Vercel prod). | Jay status 2026-10-10 | Active |
| D-010 | 2026-10-10 | Create a private governance repo under HealthTrixssLLC (not balamsass), Jay-only access; named `RealestateOS-Governance` because no CRM opportunity exists. | Jay | Keep governance under Jay's control; balamsass is Heather's personal account. | Jay instruction 2026-10-10 12:02 PM CT | Superseded by D-012 (owner) |
| D-011 | 2026-10-10 | No pointer PR into balamsass/RelestateOS for now, so Heather does not see a link to a private repo she cannot open. | Jay | Access is Jay-only. | Jay instruction 2026-10-10 | Active |
| D-012 | 2026-10-10 | Host the governance repo in Jay's personal account: JayAllanBaker/RealestateOS-Governance, private, no collaborators. | Jay | HealthTrixssLLC base permission is read, so every org member would see an org repo. | Jay instruction 2026-10-10 12:10 PM CT | Active |
