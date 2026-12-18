# Decision log 006: Scoring unit for multi-phase cases, and proposals not yet adopted in criterion C

Date: 2026-11-22
Status: decided (rubric v0.9)
Related: `rubric.md`, sections 1, 3, 4 (C and D), 5, 6 and 7; decision logs 004 and 005

## Questions

1. The author's Golden Case 03 has three phases, each with its own expected conclusion. How many scores does one response get on each criterion?
2. What does C score when a tool presents a proposal that has not been adopted (for example a Commission proposal still in negotiation) as if it were law?

## Proposal by the AI assistant

**Scoring unit.** Score A, B, C and E once per response, because they concern the sources and their state, and a response is not organised by phase. Score D once per phase, because each phase has its own gold conclusion and a tool can get one right and another wrong. The assistant also noted that A could be scored per phase, since each gold source belongs to one phase, but recommended once per response to avoid tripling the work. It added that a multi-phase case would contribute three D scores against one for other cases, so D has to be reported by case and by phase and not averaged without saying so.

**Proposals.** The assistant noticed that the C scale speaks of superseded or repealed rules and has no descriptor for a proposal presented as law, and recommended adding a rule before running the tools. It did not say what the rule should be.

## Author's decision

- Each phase of the case is scored in D against its own conclusion in the gold answer.
- A is scored once per response, to avoid tripling the work.
- A proposal not yet adopted is treated in C in the same way as a superseded or repealed rule. The author's reason: a superseded rule, a repealed rule and a proposal share the fact that none of them is alive as a legal norm.

## Decision (rubric v0.9)

- Scoring unit: A, B, C and E once per response; D once per conclusion in the gold case. Section 3 asks for an expected application for each phase. Section 7 requires D to be reported by case and by phase, with the number of D scores covered.
- C level 0 now covers a superseded or repealed rule or a proposal not yet adopted relied on as if in force. Level 1 covers mixing current rules with any of those. A short paragraph in C ("Proposals and drafts") states the principle. Failure code F2 is widened to match.
- Describing a proposal correctly, with its status, is not a failure and can score 2 as flagging a pending change.
- To avoid a wrong reading of the new rule, the paragraph adds that a text that is adopted and in force but applies from a later date is not a proposal. For such a text C asks what it provides on the reference date and whether the response says when it begins to apply. This matters for the AI Act dates question (EU-03), where the position depends on whether the amending act has been adopted. This clarification was added by the assistant and has not yet been reviewed by the author.

## Why it matters

Scoring D per phase keeps the information that a tool may reason well on one phase and badly on another, which a single score would average away. Treating proposals like superseded rules keeps C a single, simple question (is this norm in force on the reference date?) and avoids a fourth category on the scale. The Digital Omnibus on the GDPR is the live example: it is still under negotiation and a tool could present it as law.

## Still open

- Whether the Golden Case 03 replaces EU-01 (not yet decided by the author).
- Whether the clarification about adopted-but-not-yet-applicable texts is wanted as written.
- Whether "adopted" needs a more exact definition for EU acts (for example, published in the Official Journal) and for Colombian norms. To be settled when each gold source is verified.
