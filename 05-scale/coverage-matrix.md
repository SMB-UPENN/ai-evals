# Module 5 · Coverage Matrix · AI Report Summaries

## Coverage Row

| Product | Hallucination Rate | Fairness | Latency | UX Trust | Robustness |
|---|---|---|---|---|---|
| AI Report Summaries | ✅ Covered | ❌ Gap | ❌ Gap | ❌ Gap | ❌ Gap |

## What Runs Today

- An LLM judge compares each summary with its source report before every release.
- Response time is logged, but nobody has set a target.

## Accepted Gap

**Latency.** We accept this gap for now as the lack of hard timelines for report generation has been there for a long time with no supporting data that latencies are unacceptable.

We’ll look again: Pending customer feedback that system latency is becoming an issue I would defer prioritizing closure.

## Critical Gap

We’ve flagged Robustness as the most critical gap for AI Report Summaries because when users ask for specific data / answers in the summary these must be provided.  Lack of responsiveness to specific requests will cause users to spend more time digging into the report themselves which will reduce the perceived effectiveness of the product,

## After the Pressure Test

Feedback did not change my prioritization, it merely stated that I needed to be more detailed on how to close the gap.

Question of why we are sending reports without a human review is legitimate for tone is legitimate.  Again this is an existing product with existing users and I have no data to determine that it is a pressing proble,
