# Eval Spec · Ascend IQ

Paste the reply from the Module 3 Lab Guide (Activity 2) over this file once you've edited the messages, then commit.

| Part | Spec |
|---|---|
| Target risk | Incorrect response (#HALLUCINATION), an output risk |
| Evaluator | Ensure that no cached or non-current data is provided |
| Threshold | 1 (supported by Rule Check) |
| Business stakes | Incorrect information directly impacts the trust in the product and users will not use a product that they do not trust. |
| Owner | PM |

## Messages

**Engineering · acceptance criteria:**
 Implement a deterministic Rule Check on every response that returns 1 (pass) if and only if all data is sourced directly from the current live reference without relying on cached or non-current records, and returns 0 (fail) if any cached, outdated, or unverified data is present. Block any response that scores below the threshold of 1 from reaching the user.

**Design · what the user sees:**
When the Rule Check blocks an answer, display a clear fallback message stating that live, current data is temporarily unavailable rather than showing outdated information. Include a direct prompt or button allowing the user to retry their query once the live source refreshes.

**Leadership · risk and return:**
Enforcing a threshold of 1 on this Rule Check eliminates the risk of serving stale or hallucinated data to clients. Protecting user trust directly prevents product abandonment, making the engineering effort and latency cost of live verification worthwhile.
