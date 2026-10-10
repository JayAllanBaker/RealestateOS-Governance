# RealestateOS — Governance

Private project-management repository for **RealestateOS** (Real Estate OS), Heather's real estate product. Sponsor: Jay Baker, Health Trixss, Inc. (HTI).

Repo: https://github.com/JayAllanBaker/RealestateOS-Governance (private; Jay Baker only).

CRM opportunity: **none found** on 2026-10-10 (searched "Realestate", "RealEstate", "Real Estate", "REOS"). TBD.

## Purpose

This repo is the **PM and governance source of truth** for RealestateOS: charter, roadmap, critical path, decisions, RAID, progress, results, requirements, and stakeholders.

**This repo holds no code and runs nothing.** Code stays in the product repo.

## Scope

- Platform status: about **100% done-for-now** (2026-10-10).
- `main` at `8d22dfc` (PR #70). Live checks pass: Fly MCP host and Vercel production.
- T6 custom domain: **deferred**.
- Planned later releases (R4, R7 remainder, R9b, R10) wait for a published Lead contract.
- Delivery uses the REOS agent team: Plan, Develop, Review, QA.

## Product repos

| Repo | Role |
|---|---|
| [balamsass/RelestateOS](https://github.com/balamsass/RelestateOS) | Product code repo (source of truth for code). |
| [JayAllanBaker/RealEstateOS](https://github.com/JayAllanBaker/RealEstateOS) | Earlier "Real Estate OS" repo in Jay's account; role TBD (Jay to confirm). |

Details: [product/README.md](product/README.md).

## Document index

| Markdown | Office twin | Use |
|---|---|---|
| [charter/PROJECT_CHARTER.md](charter/PROJECT_CHARTER.md) | — | Purpose, scope, authority |
| [governance/ROADMAP.md](governance/ROADMAP.md) | [office/ROADMAP.xlsx](office/ROADMAP.xlsx) (Gantt) | Releases, owners, dates |
| [governance/CRITICAL_PATH.md](governance/CRITICAL_PATH.md) | — | What gates the next work |
| [governance/DECISION_LOG.md](governance/DECISION_LOG.md) | [office/DECISION_LOG.docx](office/DECISION_LOG.docx) | Dated decisions |
| [governance/RAID_LOG.md](governance/RAID_LOG.md) | [office/RAID_LOG.xlsx](office/RAID_LOG.xlsx) | Risks, assumptions, issues, dependencies |
| [governance/CHANGE_LOG.md](governance/CHANGE_LOG.md) | — | Changes to this repo |
| [governance/PROGRESS.md](governance/PROGRESS.md) | [office/PROGRESS.docx](office/PROGRESS.docx) | Dated progress |
| [governance/RESULTS.md](governance/RESULTS.md) | — | Results and evidence |
| [governance/REQUIREMENTS.md](governance/REQUIREMENTS.md) | — | Requirement restatement (copied) |
| [governance/GAPS.md](governance/GAPS.md) | — | Requirement/code gaps (copied) |
| [governance/STAKEHOLDERS.md](governance/STAKEHOLDERS.md) | — | People, agents, decision rights |
| [governance/MEETING_NOTES/](governance/MEETING_NOTES/README.md) | — | One file per meeting |
| [governance/archive/source-RelestateOS-8d22dfc/](governance/archive/source-RelestateOS-8d22dfc/) | — | Verbatim copies of the product repo's governance docs |

Office files use HTI branding (orange `#FEA002`, grey `#6D6E71`). Update a Markdown file and its twin in the same PR.

## Rules

- Docs only. No code, env files, or secrets (env variable *names* may appear in requirements; never values).
- Merge waits for Jay Baker GO unless Jay names another rule.
- Access: private; Jay Baker only until Jay grants access.
