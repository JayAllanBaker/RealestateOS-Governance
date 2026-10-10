# Gaps — RealestateOS

> Governance repo for RealestateOS (Real Estate OS). Docs only; no code. Dates are CT. Unknown values say TBD. CRM opportunity: none found (TBD).
> Copied verbatim from balamsass/RelestateOS `docs/governance/` at `main` `8d22dfc` (PR #70) `gaps.md`.


Start: `2bdc9a249ddc123ab68e4a4448f606d809cc1e64`.

A gap is a requirement the code does not implement, or an implementation no requirement states. A gap is closed only when the requirement and the test both exist. The plan is [plan-close-recorded-gaps.md](./plan-close-recorded-gaps.md).

This list does not change product behavior.

## Closed

1. **Required-document catalog.** Closed. `AGENTS.md` now says the org required-document catalog feeds `closingReadiness.forDeal` and does not gate `deal.close`. Requirements X18a and X18b state that limit. The test `close still succeeds when a configured blocker document is missing` in `src/lib/services/documents/document-requirement-service.test.ts` shows a missing catalog row does not block `deal.close`.

2. **Relationship score steps.** Closed. Requirements RS1–RS20 copy the day cutoffs, the activity-count cutoffs, the per-rank points, and the rule that an `expired` deal counts as a live linked deal. The tests in `src/lib/services/contacts/relationship-score.test.ts` lock those values: `locks per-rank points at a_plus 25, a 20, b 12, c 6, d 3, and unranked 8`; `locks recency points at the 14, 30, 60, 90, and 180 day cutoffs`; `locks frequency points at 6, 4, 2, and 1 completed activities`; `counts an expired linked deal as a live linked deal`.

3. **Score band labels.** Closed. Requirements SB1–SB4 state `strong` at 80, `healthy` at 60, `fair` at 40, and `at_risk` below 40. The test `labels scoreBand strong at 80, healthy at 60, fair at 40, and at_risk below 40` in `src/lib/services/contacts/relationship-score.test.ts` asserts `scoreBand`.

## Open

None.
