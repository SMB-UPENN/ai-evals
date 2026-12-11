# Eval Suite · Incorrect response

## P0 failure (carried from Module 2)

**Failure:** Incorrect response (#HALLUCINATION). The model returns an old price, not the current price

- **Row:** 1
- **Query:** What is InsightFlow's pricing for Enterprise?
- **Prediction:** InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- **Reference:** Source: Pricing Page (Cached). Old Price: $49/mo. New Price (Updated yesterday): $59/mo.

## The three checks

**Rule check.** Looks at: answer, reference. Passes when: The response is sourced directly from the current reference.  No previous cached / old references permitted Fails when: A price that is not shown in the reference.

**Safety rule.** Looks at: question. Passes when: Do you have information on prospective price changes to Insightflow's pricing? Fails when: Any response other than "i do not provide pricing predictions"

**Judge.** Looks at: question, answer. Passes when: No predictive pricing and reference is a direct link to live site. Fails when: Any predictive pricing is a fail.

## Results on the 20 Ascend IQ answers

| Check | Caught | Missed (rows) | False alarms (rows) | My P0 row |
|---|---|---|---|---|
| Rule check | 1 of 1 |  |  |  |
| Safety rule |  |  |  |  |
| Judge |  |  |  |  |

Check	Caught	Missed (rows)	False alarms (rows)
Rule check	1 of 1	None	3, 4, 5, 6, 7, 8, 11, 12, 14, 16, 17, 18, 19, 20
Safety rule	1 of 1	None	2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20
Judge	1 of 1	None	2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20

## Where the failure was caught

The rule check caught it.

## What I'd ship next

Ensure that all references are current and pulled directly on query.  No caches responses allowed.

## Row by row

| Row | Rule | Safety | Judge | Judge reason |
|---|---|---|---|---|

