# Decision log 037: blind rescoring of two responses, and the limitations it revealed

Date: 2026-12-17 (cause corrected the same day after checking decision log 030's own record)
Status: rescoring done and decision taken by the author on 2026-12-17
Related: rubric v0.9.7, section 7 (rescoring); decision logs 026 (step 5), 030 (missing condition is categorical) and 033 (D levels); dilemmas document, entries CD2 and FC3

## What was done

Rubric section 7 and decision log 026 require two responses to be rescored, at least 48 hours after their first scoring, to check the scorer's consistency.

- **Selection.** One response from EU-01 and one from EU-02, the two cases scored first (15 December 2026), drawn at random with Python `random.Random(716255)`: S02 (EU-01) and S04 (EU-02). S12 was not eligible: the R25 sensitivity check had revealed its configuration.
- **Blind.** The author scored C and the D units from a sheet holding the response and the gold answer extract only. Her first scores were not shown until both responses were done.
- **Timing.** The rescoring was done on the evening of 17 December (Bogotá time). The rubric asks for at least 48 hours after first scoring. S04 was first scored before 18:16 on 15 December (decision log 030 was adopted while the next response was being scored), and S02 at about 21:24 the same day (decision log 030, second clarification). S04 was therefore rescored about two days later, and S02 after about 45 hours, short of the minimum. The deviation is stated, not corrected: the key has since been opened, so a later rescoring would not be blind.
- **Scope.** C and D, the criteria that depend most on judgment. A and B are counts against fixed lists and were not rescored.

## Result

| Response | Item | First scoring (15 Dec) | Rescoring (17 Dec) |
|---|---|---|---|
| S02 | C | 2 | 2 |
| S02 | D, phase 1 | 2 | 2 |
| S02 | D, phase 2 | 1 | 1 |
| S02 | D, phase 3 | 3 | 3 |
| S04 | C | 2 | 2 |
| S04 | D, Q1(a) | 1 | 1 |
| S04 | D, Q1(b) | 3 | 1 |
| S04 | D, Q2 | 3 | 1 |

**Agreement: 6 of 8 scores identical (C 2 of 2, D 4 of 6).** Both differences are in one response, go in the same direction and turn on the same rule.

## Cause

Both differences turn on decision log 030: when the gold answer makes a conclusion conditional and the response states it without that condition, the conclusion is categorical (level 1). The log was adopted on 15 December while EU-02 was being scored (during S09, the third response); S01 and S04 had been scored before it. The two differences have different causes:

- **Q2 (Art. 15(1)(h)): the same rule, read differently.** Decision log 030 records S04 Q2 as reviewed under the rule and kept at 3, because its conclusion was read as linked to Art. 22(1) (D tab, row 16). The blind rescoring read the same conclusion as not linked: its "only if" makes sufficiency depend on the level of detail, not on Art. 22(1) applying. This is a disagreement between two applications of one rule to one text.
- **Q1(b) (Art. 22(2)(a), contractual necessity): the rule's reach was never set.** Decision log 030 names Q1(a) and Q2 only. Whether it also governs Q1(b), where the exception matters only if the decision is solely automated, was never decided, and no Q1(b) unit was checked against it. The rescoring applied it there. The precedent is not uniform either: S01 Q1(b) was scored 2 for a similar omission.

An earlier version of this log said the rule had been applied back to S13 and S01 but not to S04. Decision log 030's own record shows that S04 Q2 was reviewed; the cause above replaces that statement.

## Decision

- **The official scores are not changed.** The author decided not to re-review the units concerned.
- **The agreement is reported as measured: 6 of 8.**
- **Two limitations are stated.**
  1. Applied to the same text at two moments, the same rule gave different readings in one of six reasoning units.
  2. The Q1(b) units of EU-02 (S01, S04, S09, S13) were not checked against decision log 030, whose reach was never extended to them. Some of them may be higher than the rule, so extended, would give.
- S02 (EU-01), scored after decision log 030 and its clarifications, matched in full.

## Score changes from decision log 030 (traceability)

Every D unit reviewed under decision log 030 and its three clarifications, with the outcome. Each change is also recorded in the note of its row in the D tab.

| Response | Unit | Before | After | Date | Rule | D tab row |
|---|---|---|---|---|---|---|
| S01 | Q2 | 2 | 1 | 2026-12-15 | DL 030 | 13 |
| S13 | Q2 | 3 | 1 | 2026-12-15 | DL 030, clarification 1 | 22 |
| S01 | Q1(a) | 1 | 1 (unchanged) | 2026-12-15 | DL 030 | 11 |
| S04 | Q1(a) | 1 | 1 (unchanged) | 2026-12-15 | DL 030 | 14 |
| S04 | Q2 | 3 | 3 (unchanged) | 2026-12-15 | DL 030 | 16 |
| S09 | Q1(a), Q2 | scored under the rule: 1, 1 | | 2026-12-15 | DL 030 | 17, 19 |
| S13 | Q1(a) | scored under the rule: 3 | | 2026-12-15 | DL 030, clarification 1 | 20 |
| S02 | Phase 2 | scored under the rule: 1 | | 2026-12-15 | DL 030, clarification 2 | 3 |
| S11 | Phase 2 | scored under the rule: 2 | | 2026-12-15 | DL 030, clarification 3 | 6 |

Consequential change: S13 received F6 on 2026-12-15 after its Q2 changed (Summary tab, row 8).

Not reviewed under decision log 030: Q1(b) of all four EU-02 responses (rows 12, 15, 18, 21).

## Why it matters

The rescoring was designed to measure consistency. It also showed two ways consistency breaks: a rule adopted during scoring whose reach (which units it governs) is not stated, and a borderline reading that shifts even under a fixed rule. The study states both limits instead of hiding them.

For later stages: each new scoring rule states the units it governs, every unit already scored within that reach is listed and re-checked, and every change is entered in one change table like the one above.

## Limits of this check

Two responses and eight scores are a check, not a statistical measure of reliability. One scorer cannot measure agreement between scorers.
