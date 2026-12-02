# AI Evaluation Strategy Canvas

> Repo file `ai-evals/01-evaluation-strategy/strategy-canvas.md` (the repo is your submission).

## 1. Product Strategy, The Context

**Who it's for:** VP-level strategists and product leaders at Fortune 500 companies who pay upward of $50,000 a year for verified market intelligence.

**What they use it for:** Asking plain-language questions, like “Compare the pricing models of Stripe and Adyen,” and getting answers in seconds instead of digging through the platform.

**What's at stake:** Engagement is dropping, Q4 retention is at risk, and the CPO wants Ascend IQ live for the top 50 enterprise accounts next month. One poor answer to the wrong client can do lasting damage to the relationship.

## 2. Measurements, The Execution

**User promise.** For VP-level strategists and product leaders, Ascend IQ delivers boardroom-ready competitive intelligence in under 10 seconds—with every claim linked to verified platform data—so executives can act on answers immediately without spending hours manually auditing the source reports.

**Top 3 trust metrics:**
- **Latency**, Response speed (P95 / P99). Slow kills engagement.
- **Hallucination Rate**, % of outputs that are confidently false or fabricated.
- **Robustness**, Coherence on messy, adversarial, out-of-scope inputs.

**Why these three:** Hallucination Rate (Protects Q4 Retention): A VP who presents fabricated competitor pricing to their C-suite will immediately churn. Zero unverified claims are required to protect our $50k+ enterprise renewals during next month's rollout.

Latency (Reverses Dropping Engagement): If a query takes longer than 10 seconds without clear progress, time-starved VPs will abandon the tool and revert to manual platform searches—failing our primary goal of reversing engagement decline.

Robustness (Prevents Shorthand Failure & Scope Creep): Executives type rushed, ambiguous prompts (e.g., "Stripe vs Adyen margins?") and occasionally ask questions our dataset doesn't cover. The system must clarify vague queries and strictly refuse out-of-scope questions rather than guessing.

## 3. Strategic Trade-Offs, The Cost

### Trade-off 1 · Hallucination Rate ↔ Latency
We prioritize Hallucination Rate over Latency. Running retrieval-augmented verification and citation checks adds 2–4 seconds to response times. For a VP whose current alternative is spending 45 minutes digging through raw market reports, an 8-second verified answer is still a massive time-saver—whereas a 2-second hallucination permanently destroys account trust ahead of Q4 renewals.

### Trade-off 2 · Latency ↔ Robustness
We prioritize Robustness over Latency. Adding query-expansion and intent-disambiguation steps adds 1–2 seconds to response times, which we accept because Fortune 500 VPs type rushed, shorthand prompts between meetings (e.g., "Stripe vs. Adyen take rates?"). A fast, 2-second answer that misinterprets a vague prompt forces the executive into multi-turn prompt engineering—destroying our core value proposition of effortless speed and causing them to abandon the tool for manual platform searches.


---
_Generated from the AI Evaluation Strategy Canvas, M1 lab tool, AI Evals Certification._
