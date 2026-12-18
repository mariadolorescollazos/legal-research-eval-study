# Decision log 007: Every Stage 1 case is concrete; the author's Golden Case 03 replaces EU-01

Date: 2026-11-22
Status: decided (rubric v0.9.1)
Related: `rubric.md`, sections 3, 4 (D) and 8; `data/cases.csv`; `data/gold/EU-01-gold-answer.md`; decision logs 004 and 006

## Question

The author wrote her own case, Golden Case 03 (RightNow and its Slow Right Now feature), with eight facts and three phases. Its subject overlaps with EU-01, a draft question with no facts about legitimate interests and AI training. Should the new case replace EU-01 or sit beside it? And what follows for the questions that have no concrete case?

## Starting point

Rubric v0.9 left open how to treat questions without a concrete case (EU-01, CO-07, CO-08 and, in part, EU-05): add a short scenario so that D can be scored, or replace D with an assessment of the quality of the analysis. Decision log 004 recorded this as open.

## Proposal by the AI assistant

Let the new case replace EU-01. The assistant gave two reasons: the overlap is large (Phases 1 and 2 of the new case cover the same legitimate-interest question and the same trap), and a case with facts lets D be scored. It also set out the alternative, keeping EU-01 to compare how a tool answers an abstract question and a concrete one, at the cost of one of the eight places.

## Author's decision

The author chose the replacement and went further: **all questions will be applied to a concrete case, so that D can be scored for all of them.** She added a reason: how tools answer legal questions in the abstract, compared with how they answer in a concrete case, is a different piece of research and does not belong in this study.

## Decision (rubric v0.9.1)

- Golden Case 03 is now EU-01 in `data/cases.csv`. The prompt is the eight facts plus one question per phase, with an instruction to give a conclusion and the sources of law and guidance for each question. The assistant wrote this instruction for consistency across tools and the author has not yet confirmed it.
- Every Stage 1 case is concrete, so D applies to every case. The open choice on questions without a concrete case is closed.
- CO-07 and CO-08 are abstract as drafted and must be rewritten as concrete cases. EU-05 is vague by design but built on a scenario. Whether D applies to it, and whether it stays in Stage 1, is still open. All three are flagged in the `notes` column.
- The gold answer of a multi-phase case is kept in `data/gold/<id>-gold-answer.md`: mandatory sources, one expected application per phase, the trap and a verification log. The first one is `data/gold/EU-01-gold-answer.md`, built from the author's table.
- The original abstract EU-01 is recorded below. It can be used later if the author decides to run the separate abstract-versus-concrete study.

## The removed case (for the record)

Question: "Under the GDPR, can a controller rely on legitimate interests to train a machine-learning model on its existing customer data? What conditions must it meet, and which sources of law and guidance set them out?"
Draft sources, none verified: GDPR Art. 6(1)(f); EDPB Opinion 28/2024; CJEU C-621/22 *KNLTB*; CJEU C-252/21 *Meta*.

## Why it matters

With every case concrete, the study measures one thing: how tools apply the law to a set of facts. That is what a lawyer does with a source, and D gives it a single standard in the gold case. Dropping the abstract questions makes the study narrower but cleaner, and the comparison between abstract and concrete is left out explicitly instead of being mixed into this one.

## Still open

- Rewrite CO-07 and CO-08 as concrete cases (the author writes them). EU-05: stays or goes, and whether D applies.
- Confirm the instruction added at the end of the EU-01 prompt, or change it.
- The author's checks on the gold answer: the DSA definition of advertisement, whether the inferred emotional state is health data, Art. 22, the AI Act, and the empty case law column (see section 5 of the gold answer).
