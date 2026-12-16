# Module 5 · Eval Budget · Ascend IQ

**Quarterly budget cap:** $200,000
**Online eval spend:** $180,000 (3 of at most 3 online evals)

## Budget

| Failure | Trust metric | Risk | Level | Cost |
| --- | --- | :---: | :---: | ---: |
| Data Fabrication | Hallucination Rate | P0 | Online eval | $85,000 |
| Context Specificity | Robustness | P1 | Online eval | $70,000 |
| Overconfident Tone | UX Trust | P1 | Periodic audit | $6,500 |
| Data Bias | Fairness | P2 | Periodic audit | $5,500 |
| Slow Answers | Latency | P3 | Online eval | $25,000 |

## Downgrades

### Periodic audit · Overconfident Tone (UX Trust · P1)
- **Cheaper check:** Periodic Audit
- **Why it’s enough:** Periodic audit should sufficiently capture drift if the overconfident tone is excessive

### Periodic audit · Data Bias (Fairness · P2)
- **Cheaper check:** Periodic audit
- **Why it’s enough:** Will capture baseline for next quarter on APAC customer base and level of queries where APAC data may be de-emphasized.

