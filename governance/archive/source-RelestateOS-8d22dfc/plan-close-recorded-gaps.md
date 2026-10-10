
# Plan — close the three recorded gaps

Start: `2bdc9a249ddc123ab68e4a4448f606d809cc1e64` (pull request 69 on `main`).

This plan does not merge. This plan does not deploy. This plan does not change an HA flag, a Fly hold, or a spend hold. This plan does not change scoring math. This plan does not delete the required-document catalog. This plan does not make that catalog gate `deal.close`. This plan does not add a product rule.

A gap is closed only when its requirement and its test are both in the tree.

## Gap 1 — required-document catalog

The contract `docs/orchestration/contracts/required-document-matrix-p1.md` and the code agree. The catalog exists. The catalog does not gate `deal.close`.

`AGENTS.md` ends the transaction-coordination rule with “Do not invent a required-document catalog.” Replace that sentence with two sentences:

1. The org required-document catalog feeds `closingReadiness.forDeal`.
2. The catalog does not gate `deal.close`.

Write two requirements in [requirements.md](./requirements.md). Each sentence names an actor, an action, an object, and a limit.

- The closing-readiness service reads the org required-document catalog when it evaluates a deal.
- The deal service closes a deal when a required-document catalog row is missing.

Keep the test `close still succeeds when a configured blocker document is missing` in `src/lib/services/documents/document-requirement-service.test.ts`. That test is the proof that the catalog does not gate `deal.close`. Do not add a second close path.

## Gap 2 — relationship score steps

Read `src/lib/services/contacts/relationship-score.ts`. Copy the values below. Do not change the function.

Write one short sentence per limit in [requirements.md](./requirements.md).

Rank points:

- `a_plus` 25
- `a` 20
- `b` 12
- `c` 6
- `d` 3
- `unranked` 8

Recency day cutoffs, measured from the last meaningful activity:

- at most 14 days: 35
- more than 14 and at most 30: 28
- more than 30 and at most 60: 20
- more than 60 and at most 90: 12
- more than 90 and at most 180: 6
- more than 180: 0
- no last meaningful activity: 0

Frequency points for completed activities in the 90-day window:

- at least 6: 25
- 4 or 5: 20
- 2 or 3: 14
- 1: 8
- 0: 0

Expired deal:

- The scorer counts a linked deal with status `expired` as a live linked deal.
- The scorer assigns 10 deal points for a live linked deal when no linked deal is `closed`.

Add these tests in `src/lib/services/contacts/relationship-score.test.ts`:

- `locks per-rank points at a_plus 25, a 20, b 12, c 6, d 3, and unranked 8`
- `locks recency points at the 14, 30, 60, 90, and 180 day cutoffs`
- `locks frequency points at 6, 4, 2, and 1 completed activities`
- `counts an expired linked deal as a live linked deal`

## Gap 3 — score band

Copy `scoreBand` from the same file. Do not change the cutoffs.

- `strong` when the score is at least 80
- `healthy` when the score is at least 60 and below 80
- `fair` when the score is at least 40 and below 60
- `at_risk` when the score is below 40

Add this test in `src/lib/services/contacts/relationship-score.test.ts`:

- `labels scoreBand strong at 80, healthy at 60, fair at 40, and at_risk below 40`

## Records

Update [roadmap.md](./roadmap.md), [dependencies.md](./dependencies.md), [progress.md](./progress.md), [results.md](./results.md), and [gaps.md](./gaps.md). Mark each gap closed only after its requirement and its test exist.

## Out of scope

HA flags, Fly deploy, spend holds, scoring math, deletion of the catalog, and a close gate on the catalog.


