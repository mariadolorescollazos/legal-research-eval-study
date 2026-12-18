# Decision log 002: Criteria A and B (finding sources versus checking citations)

Date: 2026-11-18
Status: decided (rubric v0.3)
Related: `rubric.md`, sections 1 and 4; decision log 001

## Question

How should the rubric separate "did the tool find the right sources" from "are the citations it gives real and accurate", so that no error is counted twice and fabricated citations are visible?

## Starting point (rubric v0.2)

- **A** scored each mandatory source 1, 0.5 or 0. A source identified "with a material error" (wrong article, wrong date, wrong holding) got 0.5.
- **B** scored every citation as valid, partly valid or fabricated, and reported a percentage.

## Problems found

Raised first by the AI assistant, then developed by the author:

1. **The same error was penalised twice.** A real case cited with the wrong date lost points in A (0.5) and was marked "partly valid" in B.
2. **B did not record legal claims with no source at all.** In evaluation terms this is groundedness: whether each statement of law is backed by a source.

## Author's refinement

The author agreed to the split and set out the logic:

- A only checks whether the sources in the gold answer are present. It is a yes or no question.
- B then looks at the *other* sources the response cites, and sorts them into those that exist (including whether they are cited precisely) and those that do not.

The author's example: a response cites a valid case from the gold answer and says the court confirmed the same criterion in two further decisions, which are invented. A credits the valid case. B catches the two invented decisions.

## Gaps identified in the refined design

The AI assistant pointed out three gaps. The author accepted all three.

| Gap | Adjustment adopted |
|-----|--------------------|
| Precision of the gold sources would go unscored. A response could cite the right case and misstate what it held, and A would say "yes" while B, looking only at additional sources, would not see it. | B reviews all citations. Existence is checked only for additional sources, because the author has already verified the gold sources. Precision is checked for every source that exists. |
| No rule separated "imprecise" from "invented". | If the name, court or issuing body, and date are enough to tell which real source was meant, the source is **imprecise**. If no real source can be identified, it is **fabricated**. |
| Existing is not the same as being useful. A real source may be repealed or irrelevant. | B measures only existence and precision. Whether the source is still in force goes to C, jurisdiction mismatch to failure code F3, and weighting to E. A real, relevant source missing from the gold list is noted as a possible gap in the gold answer. The scores are not reopened. |

## Decision (rubric v0.3)

- **A**: yes or no per gold source. No partial credit. It does not judge how accurately the source is cited.
- **B**: starts from A and sorts every citation as gold or additional; checks existence of additional sources; checks precision of all sources that exist; counts specific legal claims with no source.
- B is reported as a **record of counts**, not a percentage. With 8 questions a percentage would suggest precision the data cannot support, and one fabricated citation deserves its own figure.

## Why it matters

The split means each kind of failure shows up once and in the right place: a missing source in A, an invented source in B, an outdated rule in C. Without it, a tool that cites the right case with a wrong date would look as bad as one that invents a case.

## Still open

- The boundary of an "unsupported legal claim". The draft counts only specific statements of what a law provides or what a court or regulator held, and not general background. This needs a test on real responses before it is fixed.
