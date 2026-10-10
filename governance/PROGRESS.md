# Progress — RealestateOS

> Governance repo for RealestateOS (Real Estate OS). Docs only; no code. Dates are CT. Unknown values say TBD. CRM opportunity: none found (TBD).
> Office twin: `office/PROGRESS.docx`. Newest first.

## 2026-10-10 CT

- Platform about 100% done-for-now. `main` at `8d22dfc` (PR #70).
- Live checks pass: Fly MCP host; Vercel production.
- T6 custom domain deferred.
- Governance repo live: JayAllanBaker/RealestateOS-Governance (private, Jay only). HealthTrixssLLC was not used (403; org base permission is read).
- No pointer PR into the product repo (D-011).

## Imported progress record (balamsass/RelestateOS `docs/governance/` at `main` `8d22dfc` (PR #70))

Baseline: `main` at `708fead0f7392c3bc2b1e4717b4dc2cb5f275c88`, pull request 68, “UX A+ sticky / anchor nav — spy aligned with hash landing”.

### What this commit contains

The locked requirements in `REQUIREMENTS.md` are implemented, except where [gaps.md](./gaps.md) names a conflict or an unstated limit. Proof files are in [requirements.md](./requirements.md).

Relationship dates (R7a) are in this tree: `src/lib/services/contacts/important-dates.ts` and `src/lib/services/contacts/important-dates-monitor.ts`. `docs/orchestration/PHASES.md` still says that slice is not merged. `docs/product/real-estate-os-roadmap.md` says the same. The code on this commit is ahead of those two sentences.

Sticky anchor navigation is the tip commit. The package note in `docs/orchestration/PHASES.md` matches that.

### Records that disagree with this commit

| Record | What it says | What this commit shows |
| --- | --- | --- |
| `docs/orchestration/PHASES.md` R7a | Not merged to `main` | Important-date monitor is in the tree |
| `docs/product/real-estate-os-roadmap.md` R7a | Same “not merged” sentence | Same code |
| `docs/orchestration/STATE.md` | Current main `ba79ed55` (pull request 66) | Tip is `708fead` (pull request 68) |
| `DOMAIN.md` Backup | Zip encryption is a later enhancement | `src/lib/services/backup/envelope.ts` encrypts with AES-256-GCM |
| `REQUIREMENTS.md` deferred note | Zip encryption is not covered | The same file’s D13b requires the envelope |
| `DOMAIN.md` role list | Seven roles, no `transaction_coordinator` | `src/lib/services/rbac/catalog.ts` includes that role |

The encryption sentence and the deferred note do not name an actor and a limit, so they are not requirements. D13c in [requirements.md](./requirements.md) is the requirement the code follows.

The role list does not say “only these roles”. The transaction-coordinator contract requires the extra role. That omission is recorded here. It is not a gap in [gaps.md](./gaps.md).

### Holds

HA flags, Fly deploy, and spend holds are unchanged. See [roadmap.md](./roadmap.md).

### Gap closure

Start: `2bdc9a249ddc123ab68e4a4448f606d809cc1e64`. Plan: [plan-close-recorded-gaps.md](./plan-close-recorded-gaps.md).

`AGENTS.md` says the org required-document catalog feeds `closingReadiness.forDeal`. The catalog does not gate `deal.close`.

Requirements X18a, X18b, RS1–RS20, and SB1–SB4 are in [requirements.md](./requirements.md).

The catalog test kept in place is `close still succeeds when a configured blocker document is missing` in `src/lib/services/documents/document-requirement-service.test.ts`.

Tests added in `src/lib/services/contacts/relationship-score.test.ts`:

- `locks per-rank points at a_plus 25, a 20, b 12, c 6, d 3, and unranked 8`
- `locks recency points at the 14, 30, 60, 90, and 180 day cutoffs`
- `locks frequency points at 6, 4, 2, and 1 completed activities`
- `counts an expired linked deal as a live linked deal`
- `labels scoreBand strong at 80, healthy at 60, fair at 40, and at_risk below 40`

The three gaps are closed. HA flags, Fly deploy, and spend holds are unchanged.
