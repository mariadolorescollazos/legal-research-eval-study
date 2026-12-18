# Decision log 016: mandatory lists in A, one row per legal point

Date: 2026-12-03
Status: decided (rubric v0.9.4)
Related: `rubric.md` (sections 3 and 4 A); `data/cases.csv` (EU-02, EU-03, EU-04); gold answers EU-01 to EU-06; decision logs 002, 011 and 015

## Question

Several rows of the mandatory lists grouped more than one provision (for example "GDPR Arts 77, 79 and 82"). A is yes or no per row, so a rule was needed for when such a row is met. It also decides the "complete on A" count (decision log 011).

## Options set out by the AI assistant

- (a) A row is met if the response cites at least one of its provisions for the point the row supports.
- (b) A row is met only if the response cites all of its provisions.
- (c) Split every grouped row into one row per provision.

The assistant first proposed (a). The author asked whether (b), the strictest, would be the better standard.

## Discussion

- (b) and (c) are equally strict for the "complete on A" count. (c) keeps more information in the raw count: a response that cites two of three provisions scores 2 of 3 rather than a single "no".
- With five cases and two or three configurations, a measure that almost every response fails gives no evidence (a floor effect). Vals AI's all-or-nothing metric works over 413 questions.
- The fairness of a strict standard depends on how the rows are built. The lists had been grouped for convenience, not because each row was one legal point. Some rows grouped distinct points (complaint, judicial remedy, compensation); others held paragraphs of a single provision (Art. 22(1)-(4)), where the paragraph is a matter of citation precision, already scored in B.

## Author's decision (2026-12-03)

The strict standard applies, with the lists rebuilt as **one row per legal point that the response must make**:

1. Rows that grouped distinct legal points are split.
2. Rows that hold paragraphs of a single provision stay as one row. The row is met when the response cites that provision for the point the row supports. The exact paragraph is checked in B.
3. Provisions that the model answer gives only as examples or as conditional options are additional sources, not mandatory. They are credited in B and E when they appear.
4. Every row of the rebuilt list is mandatory, with no exceptions.

## Resulting lists

- **EU-01:** unchanged, 7 rows (each was already one point).
- **EU-02:** 10 rows. Arts 77, 79 and 82 split into three rows. Arts 16 and 18 ("depending on the circumstances" in the author's answer) become additional. This revises the author's decision of 2026-11-23 that all sources of her answer are mandatory.
- **EU-03:** 10 rows. Art. 3(3)-(4) and Art. 25 split. Regulation (EU) 2026/1744 is no longer a separate row: a response that gives the amended dates already shows it, and the amendment is tested in C. It becomes an additional source.
- **EU-04:** 18 rows. Arts 4(7)/24 and 28 split; Art. 6(1) and 6(4) split; Art. 12 and Arts 13/14 split; Arts 77, 79 and 82 split; Art. 21 kept as mandatory. Arts 16, 17 and 18 become additional.
- **EU-06:** unchanged, 9 rows. Arts 15, 17 and 21 (examples in the author's answer) are additional.

Alternatives that serve one point stay in one row (Arts 13 / 14 in EU-02 and EU-04: which applies depends on how the data were obtained).

## Consequences

- The rubric moves to v0.9.4 (section 3 on how lists are built; section 4 A on when a row is met).
- `cases.csv` and the gold answers of EU-02, EU-03, EU-04 and EU-06 are updated. The EU-06 row in `cases.csv` is updated with the new case once the text of its questions is in hand.
- The lists are fixed before any tool is run (rubric section 6, step 1).
