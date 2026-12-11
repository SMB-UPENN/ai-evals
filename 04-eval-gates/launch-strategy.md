# Module 4 · Launch Strategy · Ascend IQ Copilot

## 4.0 Release Criteria

| Gate | Failure | Metric | Threshold | Dataset | Method | Runs at |
|---|---|---|---|---|---|---|
| Hard | Incorrect response (#HALLUCINATION) | Share of answers that accurately quote a live and current reference | 100% pass | Ascend IQ golden set | Code-based check | Pull Request |
| Soft | Row 3 · Latency: exceeded the maximum response time | P98 latency | fail if > 4 seconds | Ascend IQ golden set | LLM judge | Staging |
| Advisory | Row 17 · Tone: slang detected | Share of unprofessional slang  | < 0.1% | Ascend IQ golden set | LLM judge | Staging |

## CI Gate Request for Engineering

- **Hard gate · Incorrect response (#HALLUCINATION).** Check: the code-based check, run on the Ascend IQ golden set at Pull Request. Measures: Share of answers that accurately quote a live and current reference. Passes when: 100% pass. On a fail: block the merge.
- **Soft gate · Row 3 · Latency: exceeded the maximum response time.** Check: the LLM judge, run on the Ascend IQ golden set at Staging. Measures: P98 latency. Passes when: fail if > 4 seconds. On a fail: pause the release until the PM signs off on an override.
- **Advisory gate · Row 17 · Tone: slang detected.** Check: the LLM judge, run on the Ascend IQ golden set at Staging. Measures: Share of unprofessional slang . Passes when: < 0.1%. On a fail: post a warning, and don't block.

## Mitigation Plan · Soft Gate

If our Soft gate fails (P98 latency > 4.0 seconds) I recommend a Beta label as it will allow us to collect number of occurances in real life and abandonment data for long wait times.
