# Decision log 012: Golden Case 04 is split into EU-04 (GDPR) and EU-03 (AI Act)

Date: 2026-11-27
Status: decided
Related: `data/cases.csv` (EU-03, EU-04); `data/gold/EU-03-gold-answer.md`; `data/gold/EU-04-gold-answer.md`; decision logs 007, 010 and 011

## Question

The author wrote Golden Case 04 (Global Fashion / Direct AI, an AI system used to screen job applicants), with three questions: GF's obligations under the GDPR, Miss B's rights and remedies under the GDPR, and the AI Act (high-risk classification and GF's obligations as deployer). Should it stay one case, and where does it go in Stage 1?

## Author's decision

- The case is split in two (2026-11-27). The author wanted to close the case design stage.
- **EU-04** = Golden Case 04A: GDPR, Questions 1 and 2. It replaces the abstract EU-04 on transfers to a US cloud provider, which is dropped from Stage 1.
- **EU-03** = Golden Case 04B: AI Act, the former Question 3, now two questions (classification; GF's obligations). It replaces the abstract EU-03 on the AI Act and job applicants, which it makes concrete.
- Both cases use the same facts and names. EU-03 keeps only the facts the AI Act analysis needs. Each run is a new session, so the two prompts do not affect each other.

## Reasons

- The AI Act and the GDPR are different regimes, and the AI Act question has its own currency traps (application dates and Art. 4 as replaced by Regulation (EU) 2026/1744).
- One case with three questions and many D units would be long to run and to score.
- The premise of Golden Case 04 was the text of the abstract EU-03, so the AI Act part is the concrete version that EU-03 needed.

## Changes made to the case before the split (2026-11-26/27)

- Translated into English throughout.
- Errors corrected: one judgment cited as two (C-21/23); C-184/20 added for indirect revelation; a single conditional conclusion on Art. 22(1), with a scoring note; Art. 4 AI Act described as replaced by Regulation (EU) 2026/1744 (the obligation stays on deployers); Art. 113 cited as third paragraph, point (b)(i); "type and model" removed from Art. 111(2).
- Gaps filled: controller and processor (Arts 4(7), 24, 28); Art. 9(2)(e) (the posts versus the system's inferences, and Art. 22(4)); DPIA (Art. 35, WP248); rights in Question 2 (Arts 15, 16-18, 21, 22); the first stage of automatic exclusion; WP251 and EDPB Guidelines 05/2020 in place of uncited statements by the Dutch DPA.
- Facts: the provider is named (TalentLogic B.V.); the premise is removed; the environmental commentary is kept, with a position on political opinions (Art. 9).

## Consequences

- Stage 1 still has six EU cases: EU-01, EU-02, EU-03, EU-04, EU-06 and EU-05 (still to decide).
- D units: EU-03 two, EU-04 two.
- EU-04 overlaps with EU-02 (Art. 22, Art. 15(1)(h), SCHUFA, Dun & Bradstreet). Kept on purpose: the same error in two fact patterns is evidence of a pattern. To be recorded in the coverage map.
- The topic of the old EU-04 (international transfers, Chapter V) is no longer covered in Stage 1. To be recorded as a gap in the coverage map.

## Still open

- The mandatory list of each case (drafts in the gold answers; the author confirms before any tool is run).
- Checking the amended AI Act provisions in EUR-Lex (checked on 2026-11-27 against a site that reproduces the regulation, because EUR-Lex did not load).
- The other open points listed in each gold answer.
