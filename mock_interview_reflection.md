# Mock interview reflection

| | |
| --- | --- |
| **Interviewer** | Alex Meroka, Mentor |
| **Date and length** | 8 December 2026, about 15 minutes (6 questions plus 1 follow-up) |
| **Format** | In person |
| **Recording** | No audio or video recording. |
| **Role practised** | Junior Data Analyst |

> I plan a second mock interview with a peer.

## What was asked

1. Tell me about yourself and why you want to be a data analyst.
2. Explain a LEFT JOIN and when you would use it instead of an INNER JOIN.
3. What is a p-value, and how did you use one? Follow-up: explain it to a non-technical manager in two sentences.
4. Sales dropped 20% last month. How would you investigate?
5. Tell me about a time you found a mistake in your own work (STAR).
6. Do you have any questions for me?

## Scores (1 weak to 5 strong)

| Question | Score | Note |
| --- | --- | --- |
| 1. About me | 4 for structure; example revised | Clear motive and a good ending on decisions. The first version used an example that was not from my own work, so I replaced it with my capstone result |
| 2. LEFT JOIN | 5 | Correct definition, the anti-join pattern, and the pitfall that a WHERE filter on the right table turns a LEFT JOIN into an INNER JOIN |
| 3. p-value | 5 accuracy, 2 own words | All facts correct but it was word for word from my prep notes |
| 3b. Plain-language follow-up | 5 plain language, 3 limits | Clear and used my real numbers, but said fixing failures "would" improve retention, which overclaims |
| 4. Sales drop | 5 structure, 2 own example | Textbook structure, but generic. Needed my Duka example (laptops explained 94% of the 19% fall) and about 250 words was too long |
| 5. Mistake in my work | Revised | The first version described a work situation that did not happen to me. I replaced it with a real one (the Excel 2016 XLOOKUP error) |
| 6. My questions | 4 | Practical questions about data infrastructure and time spent cleaning versus analysing |

## What went well

* **Technical depth:** my LEFT JOIN answer covered the definition, the "users who never transacted" pattern and the ON-versus-WHERE trap.
* **Plain language with real numbers:** I explained the early-failure result to a manager as 34.6% vs 40.8%, a 6.2-point gap, with a plausible range of 3.7 to 8.8.
* **Structured thinking:** my approach to a sales drop was clear: check the data, segment, form hypotheses, validate, quantify.
* **Motivation:** I explained why I like analysis (finding out what is actually going on, and decisions changing because of evidence).
* **Good questions back:** I asked about data infrastructure and how much time goes on cleaning data.

## What to improve

1. **Use only my own real experience.** In two answers my first draft described jobs and events that were not mine. In an interview that fails on the first follow-up. From now on every example must come from my capstone, A3, A4, A7 or my Excel and Looker work.
2. **Say answers in my own words.** Reading a memorised answer sounded recited. I will practise from bullet points, not full sentences.
3. **Do not overclaim cause.** Say "associated with" and "worth testing in a pilot", not "would improve".
4. **Be concise.** Keep each answer to 60 to 90 seconds, about 150 words. Lead with the answer, then one example with a number.
5. **Always add a real example with a number.** For generic answers, use Duka (April to June fall, 94% from laptops), A7 (13.81% vs 10.46% conversion) or the capstone.

## Feedback received (from the interviewer)
>
> "Your LEFT JOIN answer is strong, and the ON-versus-WHERE point is what separates juniors from people who have been burned by it. Your biggest risk is not knowledge, it is credibility: when an example sounds invented or recited, it undermines accurate answers. Tie every answer to a real project with a real number."

## Practice plan (next 2 weeks)

| Action | When | Done when |
| --- | --- | --- |
| Re-answer Q4 (sales drop) out loud in 90 seconds using the Duka example, and record a voice memo | 9 Dec | Under 90 seconds and the example is included |
| Solve 9 SQL practice problems: 3 JOIN, 3 GROUP BY with HAVING, 3 window function (LAG, RANK, ROW_NUMBER) | 9, 11 and 13 Dec (3 each) | All 9 solved without notes |
| Rehearse STAR 1 (Looker numbers) and STAR 3 (Excel XLOOKUP) out loud from bullet points, not a script | 10 and 12 Dec | Each under 2 minutes |
| Re-read my capstone and A7 notebooks and write one sentence plus one number for each project | 11 Dec | Six sentences in `interview_prep.md` |
| Second mock interview with a human peer or mentor, spoken aloud | By 15 Dec | Name and date added to this file, score 4 or more on "own words" |
