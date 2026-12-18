# Decision log 011: a count of responses that cover all mandatory sources ("complete on A")

Date: 2026-11-25
Status: decided (rubric v0.9.3)
Related: `rubric.md` (section 4, criterion A; section 7); decision logs 002 and 010

## Question

Criterion A gives a yes or no for each mandatory source and is reported as a raw count per response (for example 7 of 9). Should the study also say how many responses covered all of the mandatory sources?

## Proposal by the AI assistant

The assistant came across the Vals AI Legal Research Bench (US law, 413 questions). Its main metric counts a question only if every item of the rubric is met, and the page warns that a weighted score can hide a missed required element. The assistant proposed adding the same kind of figure for A: the number of responses that cover every mandatory source. It said this changes no criterion and adds no scoring step, because it comes from the yes/no scores already recorded, and it left the decision to the author because the rubric says criteria are not added up.

## Author's decision

She wants to count how many responses cover the mandatory sources (2026-11-25).

## Decision (rubric v0.9.3)

- A response is complete on A if it scores yes on every mandatory source in its gold answer. Otherwise it is incomplete.
- The count is reported as "k of n responses" per configuration and per case, next to the raw A counts and never in place of them.
- It is a descriptive count derived from A. It is not a new criterion, it is not weighted and it is not added to other criteria.
- The criteria, the scoring unit and the rule against weighted totals do not change.

## Conditions and limits

- The mandatory list of each case must be fixed before any tool is run (rubric section 6, step 1). EU-02 has nine mandatory sources, all taken from the author's answer. A long list makes "complete" hard to reach, and the figure will say so.
- The rule for grouped rows decides the count. Several rows group provisions (EU-02 M1, M3, M5 and M6; the same question applies to EU-01 and EU-06). Whether a row is met when one provision is cited or only when all are cited changes which responses are complete. This is open point 10 in the EU-02 gold answer and has to be decided first.
- With six cases and two or three configurations there are very few responses. The figure describes these responses and does not support a claim that a configuration is better.
- The figure measures coverage only. It says nothing about whether the sources are cited correctly (B), current (C), well applied (D) or weighted correctly (E).

## Still open

- The rule for grouped rows (EU-01, EU-02, EU-06).
- Whether EU-05, which has a different kind of answer (clarifying questions), has a mandatory list to which this count applies.
