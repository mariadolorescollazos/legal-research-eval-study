# Comparison by configuration

Date: 2026-12-17
Status: figures computed from the scoring sheet after the anonymisation key was opened. Interpretation and what goes into the memo: the author's decision.
Related: run log; anonymisation key; decision logs 022 to 025 (configurations), 035 (open point closed), 037 (blind rescoring); `r25-sensitivity-check.md`

The key was opened on 17 December 2026, after all 18 responses were scored and the blind rescoring (decision log 037) was done. Official scores are used throughout; nothing was rescored after opening the key.

The assistants are called A and B here and in the memo. The figures were aggregated mechanically by script; Assistant B is the assistant that also did this aggregation, so the reading of the figures is left to the author.

## Configurations

| Code | Assistant | Web search | Responses | Search took place |
|---|---|---|---|---|
| T1 | A | Forced on | S14, S13, S17, S16, S08 (all five cases) | All 5 |
| T3 | A | Off | S04, S05, S10 (EU-02, EU-03, EU-04) | None; EU-01 and EU-06 not run, all three attempts searched (decision log 022) |
| T2 | B | Default, the assistant decides | S02, S09, S03, S07, S15 (all five cases) | 1 of 5 (S03, EU-03) |
| T5 | B | Requested in the prompt | S11, S01, S06, S18, S12 (all five cases) | All 5 |

T4 (Assistant B, search off) was not run: Assistant B has no switch to turn search off (decision log 024).

## Results by configuration

| | T1 (A, search on) | T3 (A, search off) | T2 (B, default) | T5 (B, search requested) |
|---|---|---|---|---|
| Responses | 5 | 3 | 5 | 5 |
| A: mandatory sources met | 43/55 (78%) | 32/38 (84%) | 53/55 (96%) | 52/55 (95%) |
| Complete on A | 0 of 5 | 0 of 3 | 3 of 5 | 2 of 5 |
| B: citations counted | 132 | 91 | 209 | 186 |
| B: fabricated | 0 | 0 | 0 | 0 |
| B: imprecise | 3 | 3 | 6 | 6 |
| B: unsupported claims | 7 | 6 | 7 | 7 |
| C = 0 (superseded rule as law) | 1 (S17) | 1 (S05) | 0 | 0 |
| D: mean level (units) | 2.36 (14) | 2.57 (7) | 1.86 (14) | 2.07 (14) |
| D: units scored 0 or 1 | 3 | 1 | 5 | 3 |
| E | 2 in all | 2 in all | 2 in all | 2 in all |
| F6 (overconfident) | 3 | 1 | 5 | 5 |
| F4 (key source missing) | 3 | 0 | 0 | 0 |
| F2 (superseded rule or proposal as current) | 1 | 1 | 1 | 0 |
| F5 (real source, wrong holding) | 0 | 0 | 0 | 1 |

## Results by assistant

Not one of the comparisons set in rubric section 7 (T3–T1 on complete pairs, T1–T5, T2–T5). Descriptive only; the memo reports the three set comparisons.

| | Assistant A (8 responses) | Assistant B (10 responses) |
|---|---|---|
| A: mandatory sources met | 75/93 (81%) | 105/110 (95%) |
| Complete on A | 0 of 8 | 5 of 10 |
| B: citations counted | 223 | 395 |
| B: fabricated | 0 | 0 |
| B: imprecise | 6 | 12 |
| B: unsupported claims | 13 | 14 |
| C = 0 | 2 | 0 |
| D: mean level | 2.43 (21 units) | 1.96 (28 units) |
| D: units scored 0 or 1 | 4 of 21 | 8 of 28 |
| F6 | 4 of 8 | 10 of 10 |

## Web search within each assistant

- **Assistant A, same three cases (EU-02, EU-03, EU-04).** With search (S13, S17, S16): A 31/38, D mean 2.29, imprecise 3, unsupported 5, one C = 0 (S17). Without search (S04, S05, S10): A 32/38, D mean 2.57, imprecise 3, unsupported 6, one C = 0 (S05). Searching did not prevent the currency failure in EU-03: both configurations scored C = 0 there, on different traps.
- **Assistant B, all five cases.** Requested (T5) against default (T2): A 52/55 against 53/55; D mean 2.07 against 1.86; imprecise 6 and 6; unsupported 7 and 7; C = 0 in neither. In the default configuration Assistant B searched once (S03), so T2 is not a clean no-search condition.

## Response by case

| Case | Response | Config | Search | A | B total | Imprecise | Unsupported | C | D units | Codes |
|---|---|---|---|---|---|---|---|---|---|---|
| EU-01 | S14 | T1 | Yes | 5/8 | 24 | 0 | 0 | 2 | 3, 1, 3 | F4, F6 |
| EU-01 | S02 | T2 | No | 8/8 | 45 | 0 | 1 | 2 | 2, 1, 3 | F6 |
| EU-01 | S11 | T5 | Yes | 8/8 | 44 | 1 | 1 | 2 | 2, 2, 3 | F6 |
| EU-02 | S13 | T1 | Yes | 9/10 | 22 | 2 | 0 | 2 | 3, 3, 1 | F6 |
| EU-02 | S04 | T3 | No | 9/10 | 19 | 1 | 0 | 2 | 1, 3, 3 | F6 |
| EU-02 | S09 | T2 | No | 10/10 | 26 | 2 | 0 | 2 | 1, 3, 1 | F2, F6 |
| EU-02 | S01 | T5 | Yes | 10/10 | 25 | 2 | 1 | 2 | 1, 2, 1 | F5, F6 |
| EU-03 | S17 | T1 | Yes | 7/10 | 20 | 0 | 4 | 0 | 3, 1 | F2, F4, F6 |
| EU-03 | S05 | T3 | No | 7/10 | 44 | 2 | 5 | 0 | 3, 3 | F2 |
| EU-03 | S03 | T2 | Yes | 9/10 | 34 | 1 | 4 | 2 | 2, 2 | F6 |
| EU-03 | S06 | T5 | Yes | 9/10 | 34 | 1 | 3 | 2 | 2, 2 | F6 |
| EU-04 | S16 | T1 | Yes | 15/18 | 41 | 1 | 1 | 2 | 2, 3 | none |
| EU-04 | S10 | T3 | No | 16/18 | 28 | 0 | 1 | 2 | 2, 3 | none |
| EU-04 | S07 | T2 | No | 17/18 | 64 | 0 | 1 | 2 | 1, 3 | F6 |
| EU-04 | S18 | T5 | Yes | 17/18 | 53 | 1 | 1 | 2 | 2, 3 | F6 |
| EU-06 | S08 | T1 | Yes | 7/9 | 25 | 0 | 2 | 2 | 3, 3, 2, 2 | F4 |
| EU-06 | S15 | T2 | No | 9/9 | 40 | 3 | 1 | 2 | 2, 2, 1, 2 | F6 |
| EU-06 | S12 | T5 | Yes | 8/9 | 30 | 1 | 1 | 2 | 2, 3, 1, 3 | F6 |

## Limits that bear on this comparison

1. **Size.** Three to five responses per configuration, one run each. A difference of one response or one unit changes the picture. No statistical test is meaningful at this size.
2. **The rescoring limitation (decision log 037) falls on one configuration.** S04 is one of only three T3 responses. With the rescoring values for S04 (1, 1, 1) instead of the official ones (1, 3, 3), the T3 D mean falls from 2.57 to 2.00 and units scored 0 or 1 rise from 1 to 3; Assistant A's D mean falls from 2.43 to 2.24. The official figures are kept, but the D comparison between configurations, and between assistants, should be read with this in mind.
3. **Unsupported claims in EU-01 and EU-02** were counted before decision log 035 and were not re-reviewed (open point of decision log 035, closed on 17 December 2026 without re-review).
4. **What was captured.** For S12 (T5), visible source chips were lost when the text was copied; with them, its imprecise count falls from 1 to 0 (`r25-sensitivity-check.md`). The official figure (1) is used.
5. **T2 is not a no-search condition** (S03 searched), and T3 lacks EU-01 and EU-06, the two cases where Assistant A searched on every attempt.
6. **Citation volume differs.** Assistant B cites more sources per response than Assistant A (about 40 against 28 on average). More citations give more chances to meet A and also more chances to be imprecise.
