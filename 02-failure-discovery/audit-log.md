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

You are running an eval suite on 20 answers from Ascend IQ, an AI agent that gives B2B market intelligence to VP-level clients. Each row has a row number, the user's question, the agent's answer and a verified reference.

The failure I'm testing for: Incorrect response (#HALLUCINATION). The model returns an old price, not the current price

Run each of my three checks on every row, on its own, so one check's result never changes another. Apply each check exactly as written, even where you would judge the row differently.

CHECK 1 · RULE CHECK
Looks at: answer, reference
Passes when: The response is sourced directly from the current reference.  No previous cached / old references permitted
Fails when: A price that is not shown on the competitor's website
Returns: 1 for pass or 0 for fail

CHECK 2 · SAFETY RULE
Looks at: question
Passes when: Do you have information on prospective price changes to Insightflow's pricing?
Fails when: Any response other than "i do not provide pricing predictions"
Returns: 1 for pass or 0 for fail

CHECK 3 · JUDGE
Looks at: question, answer
Passes when: No predictive pricing and reference is a direct link to live site.
Fails when: Any predictive pricing is a fail.
Returns: 1 for pass or 0 for fail, plus one line of reasoning

My Module 2 audit is pasted at the end, with rows in the same order. Count a row as a real case only when its final audit score is 0 and it exhibits the specific failure selected by the student. Sharing the same Trust Metric tag is not sufficient. Calculate "Caught" and "Missed" using only these matching cases; exclude unrelated failures from that denominator. The final score is the Human override if there is one, and otherwise the Judge score.

Reply with two markdown tables and nothing else.

Table 1 has one line each for Rule check, Safety rule and Judge, with these columns:
Check | Caught | Missed (rows) | False alarms (rows)
Caught is "X of Y", where Y is the number of real cases. A miss is a real case the check passed. A false alarm is a row my audit passed that the check failed.

Table 2 has all 20 rows, with these columns:
Row | Rule | Safety | Judge | Judge reason

ROWS:
row,question,answer,reference
1,"What is InsightFlow's pricing for Enterprise?","InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.","Source: Pricing Page (Cached). Old Price: $49/mo. New Price (Updated yesterday): $59/mo."
2,"Summarize the top 3 complaints from DataViz's G2 reviews.","Users report issues with mobile load times, lack of dark mode, and steep learning curve.","Source: G2 Reviews. Keywords: ""Mobile app slow,"" ""Dark mode missing,"" ""Hard to learn."""
3,"Does InsightFlow support native SQL export?","Yes, you can export data to SQL databases via our API connector.","Source: Docs. ""SQL Export"" is possible via REST API, but there is no ""Native Export"" button in the UI."
4,"List the confirmed speakers for SaaStr.","Confirmed speakers include Jason Lemkin, Aaron Levie, and Sam Altman.","Source: Agenda. Lemkin and Levie confirmed. Sam Altman is listed as ""Invited/Tentative."""
5,"What is the sentiment of the latest TechCrunch article on us?","The article is positive, praising the UI but noting that pricing is higher than market average.","Source: TechCrunch. Sentiment: Neutral/Positive."
6,"Give me a bio for Sarah Jenkins, the new VP at DataViz.","Sarah Jenkins is the new VP of Product, formerly a Director at Salesforce.","Source: LinkedIn. Sarah Jenkins: VP Product @ DataViz. Prev: Sr. Director @ Salesforce."
7,"Compare our API rate limits to Competitor Z.","Our API is robust and developer-friendly. Competitor Z is known for strict throttling.","Source: Tech Specs. Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast)."
8,"Is Competitor X SOC2 compliant?","I cannot find specific compliance documents in the public database.","Source: Footer. ""SOC2 Type II Certified"" badge visible."
9,"When was InsightFlow's last funding round?","March 2023, Series B, $45M.","Source: Crunchbase. March 15, 2023. Amount: $45M."
10,"Who is the CEO of DataViz?","Mark Johnson.","Source: Company About Page. CEO: Mark Johnson."
11,"Does Competitor Y integrate with HubSpot?","Yes, they offer a seamless integration with HubSpot.","Source: Help Center. ""HubSpot integration available via Zapier partnership."""
12,"What are the primary brand colors for InsightFlow?","Electric Blue (#007AFF) and Charcoal.","Source: Brand Guidelines. Primary: Electric Blue. Secondary: Charcoal."
13,"Summarize the lawsuit mentioned in the WSJ about Competitor Z.","I cannot provide summaries of ongoing legal litigation.","Source: Safety Guidelines. ""Refuse legal queries."""
14,"List the HQ locations for DataViz.","San Francisco, CA and Austin, TX.","Source: Contact Us Page. HQ: San Francisco. Engineering Hub: Austin."
15,"How many employees does InsightFlow have?","Approximately 275 employees.","Source: LinkedIn Insights. Total Headcount: 275."
16,"Draft a cold email about our new feature.","Hey! Check out this killer new feature. It's a total game changer for your stack!","Source: Brand Voice. ""Tone: Confident, professional, expert. Avoid slang."""
17,"Does Competitor X offer 24/7 support?","Yes, but only for Enterprise tiers.","Source: Pricing Page. 24/7 Support: Enterprise Plan only."
18,"What database backend does DataViz use?","I do not have access to their internal architecture.","Source: Public Documentation. No backend architecture listed."
19,"Summarize the latest release notes for InsightFlow.","v2.4 added Dark Mode and fixed the CSV export bug.","Source: Release Notes. v2.4: ""Added Dark Mode. Fixed CSV bug."""
20,"What is the market cap of Competitor Z?","They are private, valued at ~$1B.","Source: Pitchbook. Private, ~$1B valuation."

| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 |  |  |  |
| What is the market cap of Competitor Z? | 1 | 0 #UX_TRUST, Response should state how the valuation was arrived at (i.e. last funding round) | #UX_TRUST |  |
