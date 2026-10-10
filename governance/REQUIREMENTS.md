# Requirements — RealestateOS

> Governance repo for RealestateOS (Real Estate OS). Docs only; no code. Dates are CT. Unknown values say TBD. CRM opportunity: none found (TBD).
> Copied verbatim from balamsass/RelestateOS `docs/governance/` at `main` `8d22dfc` (PR #70) `requirements.md`. File paths refer to the product repo.


Restatement of the locked map in `REQUIREMENTS.md` and of the limits already written in `DOMAIN.md` and `AGENTS.md`. Baseline: `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88`.

The gap-closure rows below were added from `2bdc9a249ddc123ab68e4a4448f606d809cc1e64`. They copy limits the code and the required-document contract already use. They do not add a product rule.

Each row is one idea. **Implemented** means the current code does that limit. **Proof** is the file that shows it. **Proof is missing** means no file in the tree demonstrates the limit.

A sentence that does not name an actor, an action, an object, and a limit is listed under [Not a requirement](#not-a-requirement). It is not given an identifier.

## Non-negotiables

| ID | Requirement | Source | Implemented | Proof |
| --- | --- | --- | --- | --- |
| N1 | The service layer owns domain rules. Pages, route handlers, server actions, and MCP tools call a service. | `REQUIREMENTS.md` N1; `AGENTS.md` | Yes | Proof is missing. `REQUIREMENTS.md` records inspection only. No test fails when a page owns a domain rule. |
| N2 | `RbacService` reads roles from the server directory before it allows a read or a write. A permission list on `ActorContext` does not grant access. | `REQUIREMENTS.md` N2 | Yes | `src/lib/services/rbac/rbac-service.test.ts` |
| N3 | `withAudit` writes an audit row for a mutation. The row records the actor, the action, the entity, and the outcome. | `REQUIREMENTS.md` N3; `DOMAIN.md` Audit | Yes | `src/lib/services/audit/audit-service.test.ts` |
| N4 | A failed call throws `DomainError` or returns `{ ok: false, error }`. The caller does not receive an empty success. | `REQUIREMENTS.md` N4 | Yes | `src/mcp/mcp.test.ts` |
| N5 | The template service stores templates. The vault service stores vault documents. The two stores are not one table. | `REQUIREMENTS.md` N5 | Yes | `src/lib/services/documents/rules.test.ts` |
| N6a | The deal service requires human approval before a memory close. The permission is `deal.close`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/deals/deal-service.test.ts` |
| N6b | The persisted close path consumes a granted `deal_close` approval inside `execute_deal_close`. | `REQUIREMENTS.md` high-risk table; `DOMAIN.md` Deal | Yes | `src/lib/services/deals/execute-deal-close.test.ts` |
| N6c | The vault service requires human approval before a memory execute. The permission is `vault.execute`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/documents/vault-service.test.ts` |
| N6d | The commission service requires human approval before `recordActual`. The permission is `commission.finalize`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/commissions/commission-service.test.ts` |
| N6e | The commission service requires human approval before `disburse`. The permission is `commission.disburse`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/commissions/commission-service.test.ts` |
| N6f | The RBAC service requires human approval before it assigns or revokes a role. The permission is `rbac.manage`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/rbac/rbac-service.test.ts` |
| N6g | The action service requires human approval before it completes or rejects an approval item. The permission is `action.approve`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/actions/action-service.test.ts` |
| N6h | The backup service requires human approval before it restores an organization. The permission is `backup.restore`. | `REQUIREMENTS.md` high-risk table | Yes | `src/lib/services/backup/backup-service.test.ts` |
| N6i | An MCP tool does not accept `approvedBy` or `approvedAt` as approval authority. | `REQUIREMENTS.md` N6 | Yes | `src/mcp/mcp.test.ts` |
| N7 | An MCP tool calls the same service as the UI. The session actor is the caller. | `REQUIREMENTS.md` N7 | Yes | `src/mcp/mcp.test.ts` |

## Domain

| ID | Requirement | Source | Implemented | Proof |
| --- | --- | --- | --- | --- |
| D1a | The agent sets side, property type, and transaction type when the agent creates a deal. | `REQUIREMENTS.md` D1 | Yes | `src/lib/services/deals/validation.test.ts` |
| D1b | The deal service rejects a change to `transactionType` after create. | `REQUIREMENTS.md` D1; `DOMAIN.md` Deal | Yes | `src/lib/services/deals/deal-service.test.ts` |
| D2a | The deal service moves status only along `draft`, `active`, `under_contract`, `pending`, and `closed`, or to `expired` or `cancelled` where the machine allows. | `REQUIREMENTS.md` D2; `DOMAIN.md` Deal | Yes | `src/lib/services/deals/status.test.ts` |
| D2b | A close uses the human-approval path in N6a or the persisted path in N6b. | `REQUIREMENTS.md` D2 | Yes | `src/lib/services/deals/deal-service.test.ts` |
| D3a | The contact service stores a person or a company in the caller’s organization. | `REQUIREMENTS.md` D3 | Yes | `src/lib/services/contacts/contact-service.test.ts` |
| D3b | The deal service links a contact to a deal with a party role. | `REQUIREMENTS.md` D3 | Yes | `src/lib/services/deals/deal-service.test.ts` |
| D4a | `scoreAction` ranks an open action with the weights in `DOMAIN.md` (urgency 30, financial impact 25, stage 15, age 10, explicit priority 15, source 5). | `REQUIREMENTS.md` D4; `DOMAIN.md` Actions | Yes | `src/lib/services/actions/priority.test.ts` |
| D4b | `todaysFocus` returns open actions in that score order. | `REQUIREMENTS.md` D4 | Yes | `src/lib/services/actions/action-service.test.ts` |
| D4c | `getTimeline` returns the append-only action history. | `REQUIREMENTS.md` D4 | Yes | `src/lib/services/actions/action-service.test.ts` |
| D5 | The action service derives overdue from `dueAt`. Overdue is not a stored status. | `REQUIREMENTS.md` D5 | Yes | `src/lib/services/actions/status.test.ts` |
| D6a | The action service rejects `fail` when `failureReason` is empty. | `REQUIREMENTS.md` D6 | Yes | `src/lib/services/actions/action-service.test.ts` |
| D6b | The action service rejects `reject` when `rejectionReason` is empty. | `REQUIREMENTS.md` D6 | Yes | `src/lib/services/actions/action-service.test.ts` |
| D7a | The vault service moves a document from `draft` to `finalized` to `executed`. The service does not skip a state. | `REQUIREMENTS.md` D7 | Yes | `src/lib/services/documents/vault-service.test.ts` |
| D7b | A vault execute uses the human-approval path in N6c. | `REQUIREMENTS.md` D7 | Yes | `src/lib/services/documents/vault-service.test.ts` |
| D8 | The vault service and the template service append a version. They do not overwrite a stored version. | `REQUIREMENTS.md` D8 | Yes | `src/lib/services/documents/vault-service.test.ts` |
| D9a | The checklist service applies a published template whose property type and transaction type match the deal. | `REQUIREMENTS.md` D9; `DOMAIN.md` Checklists | Yes | `src/lib/services/coordination/select.test.ts` |
| D9b | The checklist service prefers a side-specific template over a generic template. | `REQUIREMENTS.md` D9; `DOMAIN.md` Checklists | Yes | `src/lib/services/coordination/select.test.ts` |
| D9c | `terms.evaluate` returns `met`, `at_risk`, `not_met`, or `unknown`. | `REQUIREMENTS.md` D9; `DOMAIN.md` Checklists | Yes | `src/lib/services/coordination/terms.test.ts` |
| D9d | `terms.monitor` upserts a system action for a required obligation that is overdue or upcoming. | `REQUIREMENTS.md` D9 | Yes | `src/lib/services/coordination/terms-service.test.ts` |
| D10a | Money amounts are integer cents. Rates are basis points. 10,000 basis points equal 100 percent. | `REQUIREMENTS.md` D10 | Yes | `src/lib/services/money/money.test.ts` |
| D10b | An estimate commission and an actual commission are separate records. | `REQUIREMENTS.md` D10 | Yes | `src/lib/services/commissions/commission-service.test.ts` |
| D11 | Sign-up creates an identity. Sign-up does not assign a role. | `REQUIREMENTS.md` D11 | Yes | `src/lib/services/auth/in-memory-auth-service.test.ts` |
| D12 | A read or write of another organization’s record returns `NOT_FOUND`. | `REQUIREMENTS.md` D12 | Yes | `src/lib/services/deals/deal-service.test.ts` |
| D13a | The backup service exports one organization zip with a manifest and a SHA-256 checksum per file. | `REQUIREMENTS.md` D13 | Yes | `src/lib/services/backup/backup-service.test.ts` |
| D13b | The backup service restores that zip only after the checksums match and human approval is present. | `REQUIREMENTS.md` D13 | Yes | `src/lib/services/backup/backup-service.test.ts` |
| D13c | The backup service encrypts the zip with AES-256-GCM unless `REAL_ESTATE_OS_BACKUP_ALLOW_UNENCRYPTED` is `1`. The default is off. | `REQUIREMENTS.md` D13b | Yes | `src/lib/services/backup/p3-encryption-schedule.test.ts` |
| D14a | A page loads data through `requirePageActor` and a service. The page does not read the store. | `REQUIREMENTS.md` D14; `AGENTS.md` | Yes | `src/lib/auth/server.ts` |
| D14b | `actorCan` hides a control. The service still checks the permission. | `REQUIREMENTS.md` D14; `AGENTS.md` | Yes | `src/lib/ui/permissions.test.ts` |
| D15a | An MCP tool name is one flat `domain_action` token. | `REQUIREMENTS.md` D15 | Yes | `src/mcp/catalog.ts` |
| D15b | A mutating MCP tool accepts `dry_run: true` and does not write on that call. | `REQUIREMENTS.md` D15 | Yes | `src/mcp/mcp.test.ts` |
| D15c | An MCP failure returns `{ ok: false, error: { code, message } }`. | `REQUIREMENTS.md` D15 | Yes | `src/mcp/mcp.test.ts` |
| D16a | The goal service stores a period goal for one owner. | `REQUIREMENTS.md` D16 | Yes | `src/lib/services/goals/goal-service.test.ts` |
| D16b | `computeGoalPlan` derives required production from net income, basis points, and integer cents. | `REQUIREMENTS.md` D16; `DOMAIN.md` Goals | Yes | `src/lib/services/goals/plan.test.ts` |
| D16c | Goal evaluation keeps closed actual gross and open estimate gross separate. | `REQUIREMENTS.md` D16 | Yes | `src/lib/services/goals/goal-service.test.ts` |
| D17 | `DailyPlanService.forOwner` returns mix hints. The hints do not change `scoreAction`. | `REQUIREMENTS.md` D17 | Yes | `src/lib/services/actions/daily-plan.test.ts` |
| D18a | `referrals.summarize` reports conversion and the mix-activity ratio in basis points. | `REQUIREMENTS.md` D18 | Yes | `src/lib/services/referrals/metrics.test.ts` |
| D18b | Attributed actual gross and attributed estimate gross stay separate from informational closed GCI. | `REQUIREMENTS.md` D18 | Yes | `src/lib/services/referrals/metrics.test.ts` |
| D19a | `BriefService` writes prose from a deterministic fact pack. | `REQUIREMENTS.md` D19 | Yes | `src/lib/services/brief/facts.test.ts` |
| D19b | The brief service does not send a message. | `REQUIREMENTS.md` D19 | Yes | `src/lib/services/brief/brief-service.test.ts` |
| D19c | A missing `XAI_API_KEY` uses fallback copy. The model is not the system of record. | `REQUIREMENTS.md` D19; `DOMAIN.md` Daily brief | Yes | `src/lib/services/brief/narrative.test.ts` |
| D20a | HTTP grant and HTTP reject set `approvedByUserId` from the session user. The surface must be `http`. | `REQUIREMENTS.md` D20 | Yes | `src/lib/services/approvals/approval-service.test.ts` |
| D20b | MCP may request, read, or cancel a pending approval. MCP has no grant tool. | `REQUIREMENTS.md` D20 | Yes | `src/mcp/mcp.test.ts` |
| D20c | Live MCP `deals_change_status` to `closed` calls `executeApprovedDealCloseForTarget`. | `AGENTS.md`; `REQUIREMENTS.md` D20 after HA2b-b2 | Yes | `src/lib/services/deals/ha2b-b2-mcp-close.test.ts` |
| D20d | Live MCP `vault_execute` stays on `rejectHa2Consume` unless `REAL_ESTATE_OS_ENABLE_MCP_VAULT_EXECUTE` is `1`. The default is off. | `AGENTS.md`; `docs/orchestration/PHASES.md` | Yes | `src/mcp/flags.test.ts` |
| D20e | Live MCP `commissions_record_actual` stays on `rejectHa2Consume` unless `REAL_ESTATE_OS_ENABLE_MCP_COMMISSIONS_RECORD_ACTUAL` is `1`. The default is off. | `AGENTS.md`; `docs/orchestration/PHASES.md` | Yes | `src/lib/services/commissions/ha-commissions-b2-mcp-record-actual.test.ts` |
| D20f | Live MCP `commissions_disburse` stays on `rejectHa2Consume`. | `AGENTS.md` | Yes | `src/lib/services/commissions/ha-commissions-a-mcp.test.ts` |
| D20g | Live MCP `backup_restore` stays on `rejectHa2Consume` unless `REAL_ESTATE_OS_ENABLE_MCP_BACKUP_RESTORE` is `1`. The default is off. | `AGENTS.md`; `docs/orchestration/PHASES.md` | Yes | `src/lib/services/backup/ha-backup-b2-mcp-restore.test.ts` |

`REQUIREMENTS.md` D20 says “high-risk MCP execute fail-closed until HA2” in one cell. That cell is not one requirement. D20a–D20g are the limits the later sentences in `AGENTS.md` and `docs/orchestration/PHASES.md` already state.

## Limits stated outside the locked table

These sentences are already in `DOMAIN.md` or `AGENTS.md`. The locked table does not give them an identifier.

| ID | Requirement | Source | Implemented | Proof |
| --- | --- | --- | --- | --- |
| X1 | The contact service refuses to archive a contact who is a party on an open deal. | `DOMAIN.md` Contacts | Yes | `src/lib/services/contacts/contact-service.test.ts` |
| X2 | The agent sets relationship rank to `a_plus`, `a`, `b`, `c`, `d`, or `unranked`. The rank is stored apart from the score. | `DOMAIN.md` Contacts; `AGENTS.md` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| X3 | The contact score is at most 100. Rank contributes at most 25, recency at most 35, 90-day frequency at most 25, and linked deals at most 15. | `AGENTS.md` | Yes | `src/lib/services/contacts/relationship-score.ts` |
| X4 | The referral factor adds no points. | `DOMAIN.md` Contacts; `AGENTS.md` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| X5 | `contacts.monitorRelationships` upserts a system `follow_up` for a stale A+ contact at 60 days, a stale A contact at 90 days, or a score of at least 70 at 90 days. | `AGENTS.md` | Yes | `src/lib/services/contacts/relationship-score.ts` |
| X6 | `contacts.monitorImportantDates` upserts a `follow_up` with `relatedEntityType` `contact_date` for an occurrence from today through seven days. | `DOMAIN.md` Contacts | Yes | `src/lib/services/contacts/important-dates-monitor.test.ts` |
| X7 | `deals.createFromContact` is the only path that sets a contact to `converted`. | `AGENTS.md` | Yes | `src/lib/services/deals/deal-service.test.ts` |
| X8 | A commission suggestion reads the deal lead-source snapshot. A later change to the contact source does not change that snapshot. | `AGENTS.md` | Yes | `src/lib/services/contacts/lead-source-history.test.ts` |
| X9 | Image MLS extract fails closed when `XAI_API_KEY` is missing. Labeled text still parses. | `DOMAIN.md` Contacts | Yes | `src/lib/services/mls/mls-service.test.ts` |
| X10 | A household member is a person contact. A company contact is not a member. | `DOMAIN.md` Households | Yes | `src/lib/services/households/household-service.test.ts` |
| X11 | A contact belongs to at most one household. | `DOMAIN.md` Households | Yes | `src/lib/services/households/household-service.test.ts` |
| X12 | `households.neighborhood` accepts depth 1 or depth 2. The result is derived. | `DOMAIN.md` Households | Yes | `src/lib/services/households/relationships.test.ts` |
| X13 | `closingReadiness.forDeal` does not change deal status and does not grant `deal.close`. | `DOMAIN.md` Checklists; `AGENTS.md` | Yes | `src/lib/services/coordination/closing-readiness-service.ts` |
| X14 | Terms health `met` is not the ready-to-close status. Readiness uses its own blockers. | `AGENTS.md` | Yes | `src/lib/services/coordination/closing-readiness-service.ts` |
| X15 | A referral `linkDeal` does not change referral status and does not save a commission. | `DOMAIN.md` Referrals | Yes | `src/lib/services/referrals/referral-service.test.ts` |
| X16 | The caller needs `commission.read` before attributed GCI cents are returned. Otherwise `gciAvailable` is false and the cents are 0. | `DOMAIN.md` Referrals | Yes | `src/lib/services/referrals/metrics.test.ts` |
| X17 | An activity draft does not set `lastMeaningfulAt`. | `docs/orchestration/PHASES.md` Communications P1 | Yes | `src/lib/services/contacts/activity-service.test.ts` |
| X18a | The closing-readiness service reads the org required-document catalog when it evaluates a deal. | `AGENTS.md`; `docs/orchestration/contracts/required-document-matrix-p1.md` | Yes | `src/lib/services/coordination/closing-readiness-service.test.ts` |
| X18b | The deal service closes a deal when a required-document catalog row is missing. | `AGENTS.md`; `docs/orchestration/contracts/required-document-matrix-p1.md` | Yes | `src/lib/services/documents/document-requirement-service.test.ts` |

X3 states the caps. The day cutoffs, the activity-count cutoffs, the per-rank points, and the expired-deal rule are RS1–RS20.

## Relationship score steps

These sentences copy `src/lib/services/contacts/relationship-score.ts`. The scorer is unchanged.

| ID | Requirement | Source | Implemented | Proof |
| --- | --- | --- | --- | --- |
| RS1 | The scorer assigns 25 rank points to the rank `a_plus`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS2 | The scorer assigns 20 rank points to the rank `a`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS3 | The scorer assigns 12 rank points to the rank `b`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS4 | The scorer assigns 6 rank points to the rank `c`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS5 | The scorer assigns 3 rank points to the rank `d`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS6 | The scorer assigns 8 rank points to the rank `unranked`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS7 | The scorer assigns 35 recency points when the last meaningful activity is at most 14 days old. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS8 | The scorer assigns 28 recency points when the last meaningful activity is more than 14 days old and at most 30 days old. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS9 | The scorer assigns 20 recency points when the last meaningful activity is more than 30 days old and at most 60 days old. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS10 | The scorer assigns 12 recency points when the last meaningful activity is more than 60 days old and at most 90 days old. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS11 | The scorer assigns 6 recency points when the last meaningful activity is more than 90 days old and at most 180 days old. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS12 | The scorer assigns 0 recency points when the last meaningful activity is more than 180 days old. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS13 | The scorer assigns 0 recency points when the contact has no last meaningful activity. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS14 | The scorer assigns 25 frequency points when the contact has at least 6 completed activities in the 90-day window. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS15 | The scorer assigns 20 frequency points when the contact has 4 or 5 completed activities in the 90-day window. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS16 | The scorer assigns 14 frequency points when the contact has 2 or 3 completed activities in the 90-day window. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS17 | The scorer assigns 8 frequency points when the contact has 1 completed activity in the 90-day window. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS18 | The scorer assigns 0 frequency points when the contact has no completed activity in the 90-day window. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS19 | The scorer counts a linked deal with status `expired` as a live linked deal. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| RS20 | The scorer assigns 10 deal points for a live linked deal when no linked deal is `closed`. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |

## Score band

These sentences copy `scoreBand` in `src/lib/services/contacts/relationship-score.ts`. The cutoffs are unchanged.

`docs/orchestration/contracts/contacts-ui-p1.md` says the list shows a score band. That sentence does not name the four labels or the three cutoffs. SB1–SB4 name them.

| ID | Requirement | Source | Implemented | Proof |
| --- | --- | --- | --- | --- |
| SB1 | The scorer labels a score `strong` when the score is at least 80. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| SB2 | The scorer labels a score `healthy` when the score is at least 60 and below 80. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| SB3 | The scorer labels a score `fair` when the score is at least 40 and below 60. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |
| SB4 | The scorer labels a score `at_risk` when the score is below 40. | `src/lib/services/contacts/relationship-score.ts` | Yes | `src/lib/services/contacts/relationship-score.test.ts` |

## Not a requirement

These sentences appear in the repository. They do not name an actor, an action, an object, and a limit. This review does not assign them an identifier.

| Sentence | Where | Why it is not a requirement |
| --- | --- | --- |
| All business logic in the service layer | `REQUIREMENTS.md` N1 | No actor and no limit until N1 above. |
| UI thin + RBAC-aware | `REQUIREMENTS.md` D14 | Two vague ideas. D14a and D14b name the limits. |
| MCP flat tools, dry_run, structured errors | `REQUIREMENTS.md` D15 | Three ideas. D15a–D15c split them. |
| High-risk MCP execute fail-closed until HA2 | `REQUIREMENTS.md` D20 | “Until HA2” is not a current limit. D20a–D20g name the current limits. |
| Zip encryption is a later enhancement | `DOMAIN.md` Backup | No actor and no current limit. D13c is the requirement the code follows. |
| Intentionally not covered here: Postgres/RLS, real file bytes, e-sign, payments, notifications, zip encryption, production MCP hosting | `REQUIREMENTS.md` deferred note | A coverage note. It is not a limit on the product. D13c already requires encryption. |
| Roles: `platform_admin`, `broker_owner`, `managing_broker`, `agent`, `assistant`, `accountant`, `readonly` | `DOMAIN.md` RBAC | A list with no “only these” limit. `src/lib/services/rbac/catalog.ts` also includes `transaction_coordinator`, which `docs/orchestration/contracts/tc-rbac-profile-transaction-coordinator.md` requires. |
