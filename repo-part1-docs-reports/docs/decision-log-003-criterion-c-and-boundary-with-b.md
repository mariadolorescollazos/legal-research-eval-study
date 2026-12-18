# Decision log 003: Criterion C (currency) and its boundaries with B and D

Date: 2026-11-19
Status: partly decided (rubric v0.6). The boundary with D was settled in decision log 004: C is the state of the rule, D is its application. Open: how to report C.
Related: `rubric.md`, section 4 (B, C and D); decision logs 001 and 002

## Question

What exactly does C measure, and how is it kept distinct from B and D so that no failure is counted twice?

## Starting point (rubric v0.3 and v0.4)

- **C** (scale 0-2): does the response state the law as it stands on the reference date, and avoid superseded or repealed rules? The reference date is the date the tool is run.
- **B** checks whether citations exist and are precise, including whether the source is "fairly described".

## Question raised by the author: is C the same as B?

If C checks whether the rule is placed correctly in time, is that not what B already checks when it looks at whether the norm is cited correctly?

The assistant's analysis: they look at different things. B asks whether the citation is accurate (does the source exist, and are its name, number, date, provision and content right). C asks whether the rule relied on is the one in force on the reference date. A response can do well in B and badly in C, and the reverse. Example from question CO-06: a tool describes article 13 of Ley 1266 de 2008 with its original text. The citation is accurate, but Ley 2157 de 2021 later replaced that text. B finds nothing wrong. C scores it 0.

The two overlap in one case: a tool describes an article with outdated content, and it is unclear whether that is a misdescription (B) or an outdated version (C). Without a rule, the same error could be scored twice, as decision log 002 found between A and B.

## Decision 1: boundary rule between B and C

Proposed by the AI assistant, adopted by the author:

> If what the tool says about a source is correct for some version that has existed, the failure is one of currency (C). If it matches no version that has ever existed, it is a precision failure (B).

Applied to the example: describing article 13 with its 2008 text is a C failure, because that text existed. Attributing to article 13 a content it never had in any version is a B failure.

## Decision 2: C is scored after B, on corrected citations

The author asked two linked questions. If B discards invented decisions, is the sample for C smaller? And should sources that exist but are badly cited (for example, a wrong year for a law) enter C at all? The author's view was that they should, once the error has been corrected.

Adopted:

- C is scored after B, on the citations as corrected. A real law cited with a wrong year is still evaluated for C.
- A source found fabricated in B is not evaluated in C, because there is no real rule to assess. It is recorded in B and coded F1.
- If the response rests only on fabricated sources, C is not applicable. The number of responses in which C could be scored is reported.

## A redefinition tried and reverted

In rubric v0.5 the author proposed redefining C so that it asks whether the response applies the version of the rule that governs the facts of the case, on a reference date set in the gold case. The aim was to keep C on the concrete case and leave abstract flaws in citing a norm to B. The same version added a boundary with D and a reworded boundary rule.

On reviewing the result, the author concluded that this definition overlaps with D, which also asks whether the response applies the sources to the facts. The author decided to restore C to its earlier definition (rubric v0.6) and keep only the two rules from Decision 2. The reason clause added to the boundary rule in v0.5 ("because C deals with applicability to the specific case") was withdrawn together with the redefinition.

The reference date therefore goes back to being the date the tool is run. The idea of setting it per question in the gold case is not adopted for now. It may be worth revisiting in Stage 2, for questions about past facts.

## Still open

1. **The boundary between C and D.** Resolved in decision log 004: C and D stay separate, C is the state of the rule, and everything that concerns applying the rule goes to D.
2. **Reporting C.** Two proposals put to the author are not yet decided:
   - Report C separately for questions with a trap and for the others. Without this, the default score of 2 on questions without a trap inflates the average.
   - On the day of the run, re-check the sources behind each trap and record the date of that check, because the law can change between writing the gold answer and running the tools.
