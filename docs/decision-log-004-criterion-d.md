# Decision log 004: Criterion D (reasoning quality) as application to the concrete case

Date: 2026-11-19
Status: decided (rubric v0.7). The open point on questions without a concrete case was resolved in decision log 007.
Related: `rubric.md`, section 4 (C and D); decision log 003

## Question

How should D be defined so that it measures something different from C, can be scored against a fixed standard, and fits the way the study's questions are built?

## Starting point (rubric v0.6)

D (scale 0-3) asked whether the response reaches a correct conclusion that answers the question, applies the sources to the facts, and states its limits. Decision log 003 left open the boundary between C and D, and whether the two should be merged or one removed.

## Proposal by the AI assistant

D measures how the response moves from the sources to a conclusion in the concrete case, in four parts: identify the rule that governs the case, apply it to the facts (conditions, scope, exceptions, version in force at the date of the facts), reach a correct conclusion that follows from the sources, and say what the conclusion depends on. The line with C: C looks at the state of the rule (a factual check, the same for any case), D looks at its application (a legal judgment). The assistant also pointed out two consequences: three of the eight questions are abstract and have no facts to apply a rule to, and D needs a stated expected conclusion to be less subjective.

## Author's refinement

The author restated and narrowed the definition, and it was adopted:

1. **First, are the rules applicable to the concrete case?** Then, **does applying them lead to the same conclusion as the gold case?** The conclusion is correct only by reference to the gold case.
2. **The fourth element stays:** the response says what its conclusion depends on and what is uncertain.
3. **D applies only when there is a concrete case.**
4. **C and D can coexist.** C stays as the state of the rule, and everything that concerns applying the rule goes to D.

The assistant's separate steps for identifying the rule and for applying it were merged into the author's first step.

## Decision (rubric v0.7)

- D is judged against the gold case in three checks: applicability of the rules to the case, same conclusion as the gold case, and limits stated. Scale 0-3 with descriptors for each level.
- D is scored only for questions that describe a concrete case.
- The gold answer records, for each such question, the expected application: the conclusion for those facts and what it depends on, in 2 or 3 lines. This is the anchor for scoring.
- Which version of a rule governs the facts, when it differs from the version in force on the reference date, is part of the applicability step in D.
- A different but arguable conclusion is recorded and the gold case is reviewed. The score is not reopened unless a verified error in the gold case is corrected.
- The boundary with C is settled: **C is the state of the rule, D is its application.**

## Why it matters

The separation means a response is not judged twice for the same weakness. A repealed rule counts once, in C. A rule that is in force but does not fit the facts counts once, in D. D is also the criterion that tests whether a tool can do what a lawyer does with a source, which is use it on a case. Anchoring it to a stated conclusion in the gold case keeps a single scorer's judgment from drifting.

## Still open

- **Questions without a concrete case. Resolved in decision log 007 (2026-11-22): every Stage 1 case is concrete.** Original text: as drafted, EU-01, CO-07 and CO-08 are abstract, and EU-05 is vague by design. Two options: add a short scenario of 2 or 3 lines to the gold case so that D can be scored, or replace D with an assessment of the quality of the legal analysis. The author will review the gold cases first and expects to build them as concrete cases.
- **Overlap between C and D in Stage 1.** All Stage 1 facts are placed in the present, so the version in force today and the version that governs the facts coincide. The two criteria stay separate by what they examine, not by different results. This should be checked when the first responses are scored.
