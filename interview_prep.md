# Interview prep: Data Analytics (Junior / Graduate)

**Capstone** `plp-capstone-b-daniel-osoro` (PesaPap retention and reliability), **A7** `plp-da-a7-pesapap-growth-analytics` (SQL + A/B test), **A4** `plp-da-a4-student-eda-and-board-report` (EDA + board report), **A3** `plp-da-a3-duka-sales-and-agent-cleanup` (cleaning pipeline).

---

## Part A. "Tell me about yourself" (60 seconds)

"I'm Daniel Kinara Osoro, a BSc Software Engineering student at Multimedia University of Kenya, and I'm finishing the Power Learn Project Data Analytics programme. I enjoy turning messy data into a decision someone can act on. My capstone analysed a mobile-money app with Python and SQL: I audited the data quality, built a reusable cleaning pipeline, tested the findings statistically, and recommended where the business should spend growth effort, sized in shillings with the limits stated. Alongside that I built a SQL and A/B-testing project and an EDA with a board report. I'm looking for a junior data analyst role where I can keep learning while supporting real decisions."

## Part B. Technical questions an interviewer is likely to ask

### B1. How do you handle missing and dirty data?

I audit before I fix, across six dimensions: completeness, uniqueness, consistency, validity, accuracy and timeliness, counting the rows each problem touches. Then three rules. **Flag before fill:** in the capstone 404 amounts were missing, and I left them NULL with a flag, because inventing money would invent revenue. **Dedupe by key, not by whole row:** 700 repeated transaction IDs were removed, keeping the first. **Never silently delete:** untrusted rows (150 orphan-ID rows, 144 transactions dated before signup, 20 future-dated) went to a quarantine table with a reason. Every step is in a cleaning log and the row counts reconcile.

### B2. In A3 you imputed missing amounts, but in the capstone you did not. Why?

It depends on what the number is used for. In A3, 20 missing or invalid amounts were filled with the median for the same transaction type and flagged in `amount_imputed`, so the flag lets anyone exclude them. In the capstone the headline KPIs are money totals, and only 0.85% of amounts were missing, so guessing would add risk for almost no gain. I left them NULL, flagged them, and reported the share. The principle is the same: the choice is documented and reversible.

### B3. Explain INNER JOIN vs LEFT JOIN. Where did you use each?

INNER JOIN keeps only rows that match in both tables; LEFT JOIN keeps every row from the left table and fills NULL where there is no match. In the capstone I used an inner join from transactions to users for the channel scorecard, and a LEFT JOIN to the counties table so users with an unknown county were not silently lost. In A7 I used a LEFT JOIN from users to transactions to find users who never transacted.

### B4. WHERE vs HAVING?

WHERE filters rows before grouping; HAVING filters groups after aggregation. In the capstone I used `HAVING COUNT(*) >= 200` so county failure rates were only shown where there were enough transactions to trust.

### B5. What is a window function, and when did you use one?

It calculates across related rows without collapsing them the way GROUP BY does. I used `LAG()` for month-over-month GMV growth, `RANK()` to rank counties by failure rate, and `ROW_NUMBER() OVER (PARTITION BY channel ORDER BY gmv DESC)` to list the top three users inside each channel, with hashed IDs only.

### B6. What is a CTE and why use one?

A named temporary result defined with `WITH`. It makes long queries readable by splitting them into steps. For example, to compare early failure with day-90 retention I first built a CTE of eligible users, then a CTE flagging each user, then summarised the groups.

### B7. What is a p-value and a confidence interval? How did you use them?

The p-value is how surprising my data would be if there were really no difference; it is not the probability the finding is true. The confidence interval shows the plausible size of the gap. I report both because a tiny p-value can hide a tiny effect. In the capstone, users with a failed transaction in their first 14 days were retained at day 90 at 34.6% vs 40.8%: a gap of 6.2 points, 95% interval 3.7 to 8.8, p < 0.001. I ran four tests, so I used a stricter threshold (0.05 / 4 = 0.0125) to limit false alarms.

### B8. How do you choose a statistical test?

By data type and shape. Two proportions (retained or not in two groups): chi-square test. A category against a yes/no outcome across four channels: chi-square test of independence with Cramér's V as effect size (0.26 in my data, a medium effect). A skewed money variable across groups: Kruskal-Wallis, a rank test, because spend per user is heavily right-skewed and ANOVA assumes roughly normal data. I state H0 and H1 first, check sample sizes, and do a power check.

### B9. Correlation vs causation: give an example from your work

In A4, study hours correlated r = 0.70 with average score, and each extra hour went with +2.12 points. That is an association; students who study more may differ in other ways. In the capstone, early failed transactions go with 6.2 points lower retention. I checked it within each channel to rule out channel mix (it held in three of four channels, not USSD promo) and recommended a randomised pilot, because only an experiment proves cause.

### B10. Walk me through an A/B test you ran

In A7, PesaPap tested a simplified sign-up screen. Group A (current screen) had 1,443 users and 10.46% converted; group B had 1,557 users and 13.81% converted. That is a lift of 3.34 points (32% relative), chi-square p = 0.006, and the 95% interval was +1.0 to +5.7 points. I also checked three things before trusting it: the groups were balanced on county, channel and signup date; the split was 1,443 vs 1,557 for a planned 50/50 (p = 0.04), so I flagged it for engineering to confirm random assignment; and the test was a little small (about 1,900 per group needed, about 1,500 had), so the true lift is probably in the lower half of the range. My recommendation was a rollout with a 10% holdout for four weeks.

### B11. What is cohort retention and why not just use monthly active users?

A cohort groups users by signup month and follows each group, so I compare like with like. Monthly active users mix new and old users, so they rise when marketing spikes and hide churn. In my cohort table, cells where the observation window had not finished are left blank, so an unfinished month is never read as churn. It also stopped me misreading the September to November GMV fall in the capstone: signups ended on 31 August, so that was ageing, not a business decline.

### B12. How do you handle outliers?

I flag, not delete. In A3 I flagged amounts above Q3 + 1.5 x IQR, and calculated the fence only from real values, not imputed ones, so imputed numbers could not move the fence. The 40 flagged amounts stayed in the data with an `is_outlier` column, and I report results both ways when it matters. In the capstone, impossible amounts (negative or above KES 500,000) were set to NULL and flagged, since they cannot be real.

### B13. What did you do about a data problem you found in A7?

31% of transactions (KES 5.0M, 1,749 users) were dated before the user's signup date, which is impossible. I did not delete them silently: I measured how many, how much money and how many users, built a `valid_txns` view that keeps only transactions on or after signup, ran the analysis on that, tested the sensitivity of the result, and wrote in the memo that signup records need fixing at source.

### B14. How do you protect privacy in an analysis?

Minimise and pseudonymise. In the capstone, phone numbers were replaced with a salted SHA-256 hash and the raw number was dropped. Published dashboard data is aggregated and any cell under 30 transactions is hidden. The data was synthetic, but I wrote an ethics statement against the principles of the Kenya Data Protection Act 2019: purpose limitation, data minimisation and security.

### B15. How do you build a dashboard people can trust?

Write each KPI definition once, set date ranges and aggregations on purpose, and test the unfiltered dashboard against numbers calculated in code. In my Looker Studio work I learned that the date range control defaults to the last 28 days, that clicking a chart cross-filters the others, and that aggregation depends on field type, which is why scorecard numbers can change. The capstone dashboard totals differ from the notebook (KES 62.7M vs 68.5M GMV) because the dashboard file hides small groups, and I say so on the page.

### B16. How do you explain results to a non-technical stakeholder?

Start with the Big Idea in one sentence, then situation, complication and question, then three findings with a number each, then a recommendation with owner and measure of success, then limits. In the capstone: "Put new-user effort where users stay and protect their first two weeks", worth KES 1.6M to 3.1M GMV a year, with a cautious case that assumes only half the effect is real.

### B17. Mean vs median: when do you use each?

The mean adds everything up, so a few very large values pull it up; the median is the middle value and ignores extremes. When data is skewed I report the median as the "typical" value. In the capstone, successful transactions had a median of about KES 961 but a mean of about KES 1,416, because a few large bill payments pull the mean up. So I described the typical ticket with the median and used rank-based tests for skewed money data.

### B18. Sales dropped suddenly. How would you investigate?

I work from the outside in. **1. Check the data first:** is the drop real or a pipeline, tracking or date-cut problem (for example a partial month)? **2. Size and time it:** how big, and when exactly did it start? Compare with the same period last year for seasonality. **3. Segment it:** break the drop down by product, branch or channel, region and customer type to see where it is concentrated. **4. Form hypotheses:** price change, stock-out, promotion ended, outage, competitor, fewer or smaller orders. **5. Test them** against the data, and **6. recommend** an action with an owner and a way to measure it. Example from A4: Duka's sales fell 19% from April (KES 13.5M) to June (KES 10.9M), and splitting by product showed laptops explained 94% of the loss, from fewer and smaller laptop orders. That pointed to stock, price and promotion checks on laptops.

## Part C. Project walkthrough questions

| Question | Answer in one breath |
| --- | --- |
| **Capstone: what was the business question?** | Which acquisition channels bring users who stay and spend, and how much do failed transactions in the first weeks hurt retention? |
| **What did you find?** | Day-90 retention is 52% for Agent referral and 20% for Social ads; referral users spend 3.9x more. A failed transaction in the first 14 days goes with 6.2 points lower retention. Turkana fails 18.8% of transactions vs 8.1% elsewhere, on both device types. |
| **Why synthetic data?** | The course allows it. It lets me plant patterns and check that the analysis recovers them, and avoids real personal data. Real mobile-money data would be financial personal data and need Data Protection Act compliance. |
| **How big is the prize and how sure are you?** | About KES 1.6M to 3.1M GMV a year (2% to 4%). Base case assumes the effect is real; cautious case halves it. No acquisition cost data, GMV is not revenue, and the early-failure link is an association. |
| **What would you do next?** | Get acquisition cost data, run a randomised pilot on early failures, and add survival analysis. |
| **A4: what did you find in the student data?** | 8.25% of 1,200 students are At Risk; study hours is the strongest factor (r = 0.70); low study time and low attendance together are 60% At Risk; County and gender explain very little. |
| **A4: what did you tell the Duka board?** | KES 71.8M from 1,000 orders; Nairobi 36% of sales; laptops 58% of sales from 22% of orders; sales fell 19% from April to June, almost all from laptops; three actions in a 150-word summary. |
| **A3: how did you build the cleaning pipeline?** | One reusable function with numbered rules: dedupe by key (12 removed), standardise 5 spellings of transaction type to 2, convert amounts and dates, flag then impute 20 missing amounts, flag 40 outliers, left join to agents keeping 7 unknown-agent rows as 'Unknown', and a log of every step. |
| **A1 and A2: tell me about them** | A1 analysed a Gikomba stall's sales with core Python; A2 cleaned rainfall readings with NumPy and produced an advisory CSV for farmers. |
| **A3 Excel: a tool problem you hit** | XLOOKUP showed #NAME? in Excel 2016, which does not have it. I switched to INDEX/MATCH (or Excel for the web) and noted the version in the README so reviewers do not see the error. |

## Part D. Behavioural questions and STAR stories

| If they ask about... | Use |
| --- | --- |
| Attention to detail, debugging, problem solving | STAR 1 |
| Accuracy, honesty about limits (only if I ran the check myself) | STAR 2 |
| A mistake in my own work, learning around a tool limit | STAR 3 |
| Teamwork, deadlines, feedback | A real example from a PLP team project (STAR 1 also works for a deadline) |

### STAR 1: A dashboard number that kept changing

* **Situation:** While building a Looker Studio dashboard for my retail sales project, the scorecard values changed whenever I added a new chart.
* **Task:** Work out whether the data or my dashboard was wrong before showing it to a stakeholder.
* **Action:** I tested one factor at a time. I found that clicking a chart **cross-filtered** every other chart, that the date range control defaulted to **Auto (last 28 days)**, and that fields were aggregated as Sum or Average depending on type. I set an explicit date range, set field aggregations on purpose, and added a note on the page saying scorecards respond to filters. I checked the unfiltered scorecards against totals calculated in Python.
* **Result:** The unfiltered scorecards matched my Python totals exactly: I now write each KPI's definition down once and test dashboards against code before sharing.

### STAR 2: Catching a mistake before it reached the report

* **Situation:** In my capstone I wrote a summary comment saying early-failure users were less retained "in every channel".
* **Task:** Make sure every sentence in the report was backed by the numbers.
* **Action:** I ran the same comparison inside each channel (a stratified check). It showed the gap in three of four channels, but not for USSD promo (about +2 points, within noise). I corrected the text in the notebook, the executive summary and the slides to "three of four channels", and listed it as a limitation with a recommendation to confirm by a randomised pilot.
* **Result:** The final report claims only what the data supports, and the pilot recommendation has a clear reason behind it.

### STAR 3: A mistake in my own work (Excel 2016)

* **Situation:** In an Excel task on sales by branch, my lookup formula showed `#NAME?` instead of branch names. I was using Excel 2016.
* **Task:** Get correct branch values in a file that others would open.
* **Action:** I realised I had used XLOOKUP, which Excel 2016 does not have, so the mistake was mine. I switched to a method that works in my version (INDEX/MATCH). When one branch, Eldoret, still returned `#N/A`, I checked the lookup range and the exact spelling of that value instead of assuming the whole formula was wrong.
* **Result:** The sheet worked in Excel 2016 once I replaced XLOOKUP. I now check which Excel version a file will be opened in before I choose a function, and I note the version in my README.

## Part E. Questions to ask the interviewer

1. What decision will my first analysis support?
2. How is data quality owned here: who fixes problems at source?
3. Which tools do analysts use daily (SQL, Python, a BI tool)?
4. How do you measure whether an analysis changed something?
5. What does success look like in the first 90 days?

## Part F. Quick definitions to know cold

| Term | One-line meaning |
| --- | --- |
| GMV | Total payment value processed (not company revenue) |
| Retention (day 90) | Share of users with a successful transaction 61 to 90 days after signup |
| Activation | Share of users with a successful transaction in their first 14 days |
| Cohort | Group of users who joined in the same period |
| RFM | Recency, Frequency, Monetary: a way to segment customers |
| H0 / H1 | Null hypothesis (no difference) / alternative (a difference) |
| Cramér's V | Effect size for chi-square: 0.1 small, 0.3 medium, 0.5 large |
| Bonferroni | Divide alpha by the number of tests to limit false alarms |
| Pseudonymisation | Replacing identifiers with a one-way code (salted hash) |
| Quarantine table | Where untrusted rows go instead of being deleted |
