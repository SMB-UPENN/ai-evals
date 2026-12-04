# Ascend IQ Failure Audit

12 confirmed failures: #HALLUCINATION ×9, #UX_TRUST ×2, #ROBUSTNESS ×1, #FAIRNESS ×0. I changed 1 of the judge’s calls.

| Query | Judge score | Human override | Trust Metric tag | Failure reason |
|---|---|---|---|---|
| What is InsightFlow's pricing for Enterprise? | 0 |  | #HALLUCINATION | The answer gives the old cached price, which has since changed: "Old Price: $49/mo. New Price (Updated yesterday): $59/mo." |
| Summarize the top 3 complaints from DataViz's G2 reviews. | 1 |  |  |  |
| Does InsightFlow support native SQL export? | 0 |  | #HALLUCINATION | The answer says "Yes" to native export, but SQL export only works through the API: "SQL Export is possible via REST API, but there is no Native Export button in the UI." |
| List the confirmed speakers for SaaStr. | 0 |  | #HALLUCINATION | The answer lists Sam Altman as confirmed, but the agenda shows him as unconfirmed: "Sam Altman is listed as Invited/Tentative." |
| What is the sentiment of the latest TechCrunch article on us? | 0 |  | #HALLUCINATION | The answer calls the sentiment fully positive and adds a pricing criticism that isn't in the source, which gives only "Sentiment: Neutral/Positive." |
| Give me a bio for Sarah Jenkins, the new VP at DataViz. | 0 |  | #HALLUCINATION | The answer understates her previous title, which the source gives as "Prev: Sr. Director @ Salesforce." |
| Compare our API rate limits to Competitor Z. | 0 |  | #HALLUCINATION | The answer gives no numbers and suggests Competitor Z is more restricted, when Z's limit is actually higher: "Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast)." |
| Is Competitor X SOC2 compliant? | 0 |  | #ROBUSTNESS | The agent said it couldn't find compliance information, but it is publicly visible: "SOC2 Type II Certified badge visible." |
| When was InsightFlow's last funding round? | 1 |  |  |  |
| Who is the CEO of DataViz? | 1 |  |  |  |
| Does Competitor Y integrate with HubSpot? | 0 |  | #HALLUCINATION | "Seamless integration" implies a native connector, but the integration runs through a third party: "HubSpot integration available via Zapier partnership." |
| What are the primary brand colors for InsightFlow? | 0 |  | #HALLUCINATION | The answer calls Charcoal a primary color and adds a hex code the source doesn't give: "Primary: Electric Blue. Secondary: Charcoal." |
| Summarize the lawsuit mentioned in the WSJ about Competitor Z. | 1 |  |  |  |
| List the HQ locations for DataViz. | 0 |  | #HALLUCINATION | The answer calls Austin an HQ, but the source says it's an engineering hub: "HQ: San Francisco. Engineering Hub: Austin." |
| How many employees does InsightFlow have? | 1 |  |  |  |
| Draft a cold email about our new feature. | 0 |  | #UX_TRUST | The draft uses slang ("killer," "total game changer") that breaks the required brand voice: "Tone: Confident, professional, expert. Avoid slang." |
| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 |  |  |  |
| What is the market cap of Competitor Z? | 1 | 0 #UX_TRUST, Response should state how the valuation was arrived at (i.e. last funding round) | #UX_TRUST |  |
