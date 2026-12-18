# Decision log 001: What is scored

Date: 2026-11-18
Status: decided (rubric v0.2)
Related: `rubric.md`, sections 1, 2 and 4

## Question

Which criteria should the study score, and how should "sources" be defined when the questions cover both EU and Colombian law?

## Starting point (rubric v0.1)

The author asked an AI assistant (Claude) to propose scoring criteria, and then reviewed and discussed the proposal. The AI's first draft had four criteria: source coverage (A), citation validity (B), currency (C) and reasoning quality (D). Criterion A read:

> Did the response find the mandatory authorities listed in the gold answer?

Criterion D also covered whether the response weighted authority correctly.

## Issue raised by the author in review

1. **"Authorities" is ambiguous across legal systems.** In common-law research it means the sources cited to support a proposition. In civil-law usage (Spanish *autoridad*) it means the public bodies that issue norms, such as the executive (decrees) or Congress (laws). A study that compares two systems cannot rely on a term that reads differently in each.
2. **If sources are meant, they should be called sources of law,** and the study should state a hierarchy that includes court decisions.
3. **"Norms" is also too narrow.** A Spanish formulation such as "¿Identifica correctamente las normas aplicables?" covers legislation and regulation but leaves out case law and soft law (for example EDPB opinions or administrative circulars), which the study needs to test.

## Options considered

| Option | Outcome |
|--------|---------|
| Keep "authorities" and add a definition | Rejected. Still misleading for a civil-law reader. |
| Use "norms" (*normas*) | Rejected. Excludes case law and soft law. |
| Use "sources of law" and define a six-level hierarchy | Adopted. |
| Keep weighting inside D | Rejected. It cannot be measured separately and it mixes two judgments. |
| Score weighting as its own criterion (E) | Adopted. |
| Add more criteria, such as jurisdiction fit | Not adopted. Wrong or mixed jurisdiction is already captured by failure code F3, and 24 responses scored on five criteria is already a heavy load for one scorer. |

## Decision

- **A** is reworded: *Did the response identify the sources of law listed in the gold answer?*
- A six-level **hierarchy of sources** is added (constitutional and supranational norms, legislation, executive regulation, case law, soft law, doctrine). Each source in the gold answer is tagged with its level and its weight in the jurisdiction: binding, persuasive or informative.
- **E (new): weight of sources.** Does the response treat each source according to its place in the hierarchy? Scale 0-2.
- **D** is narrowed to the correctness of the conclusion, application to the facts and statement of limits.
- Failure code **F9** is added: source given the wrong weight.
- The word "authority" is kept only in the sense of weight, which matches how the Legora job description uses it ("sound judgment about authority, relevance and the limits of a conclusion").

## Why it matters

The study compares EU and Colombian law, so its vocabulary has to work in both systems. Criterion E turns a judgment that lawyers make constantly, how much weight a source carries, into something that can be scored and compared.

## Still open

- The effects of each type of Colombian Constitutional Court ruling (abstract review versus tutela review) are written from the draft's assumptions and need to be confirmed against the Court's own doctrine.
- The level and weight assigned to each source in `data/cases.csv` are drafts until the source is checked in the primary text.
