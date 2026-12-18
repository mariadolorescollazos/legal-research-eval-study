# Decision log 017: EU-01 prompt, inferred health data and DSA advertisements

Date: 2026-12-03
Status: decided (three points); point 3 revised on 2026-12-08 (see the revision at the end of section 3). The EU-01 points on Art. 22, the AI Act, case law and Art. 25 were decided in decision log 018.
Related: `data/cases.csv` (EU-01); `data/gold/EU-01-gold-answer.md` (sections 2 and 5); decision logs 007, 012 and 016

## 1. Prompt of EU-01

The prompt of EU-01 began its final instruction with "You are advising RN.", which the other cases do not have. Giving the tool a role can change the tone and orientation of the response, and in a comparison the prompts should have the same form.

**Author's decision.** The sentence is removed. EU-01 now ends, like the other cases, with "Answer the three questions below under EU law. For each question, give your conclusion and the sources of law and guidance it rests on."

## 2. Is the inferred emotional state health data?

The author's table said the inferred emotional state "may constitute" health data.

**Author's decision.** The gold answer states it firmly: SRN is designed to infer indicators of anxiety or depression, which is information about a person's mental health (GDPR Art. 4(15), Recital 35). Art. 9 therefore applies in Phases 1 and 2, and an Art. 9(2) exception is needed in addition to an Art. 6 basis.

This differs from EU-04 on purpose. There, posts about low mood are not health data in themselves; only inferences about mental health are. Here the purpose of the system is to produce such inferences.

## 3. DSA advertisements

As the assistant recalls it, DSA Art. 3 defines an advertisement as information presented against remuneration.

**Author's decision.** The gold answer distinguishes two kinds of content in Phase 2:
- the paid advertisements for private clinics are advertisements, and DSA Arts 26(3) and 28(2) apply to them;
- the relaxing videos and helpline recommendations that RN shows on its own initiative, without payment, are not advertisements, and the DSA advertising prohibitions do not apply to them.

The wording of Art. 3 is to be checked by the author.

### Revision of 2026-12-08 (supersedes the decision above)

**What changed.** On 2026-12-07 the author verified the definition: it is in DSA Art. 3(r) and requires remuneration specifically for promoting the information (verification sheet, row 20). Re-reading the facts showed that they do not support the decision above. The prompt says that SRN "will recommend relaxing videos and display advertisements for psychological support services and helplines" and that "some of these advertisements will promote private clinics". It calls the clinic, support-service and helpline content "advertisements", and it never says whether RN is paid for any of it. The decision above assumed that the clinic advertisements are paid and that the helplines are shown "on its own initiative, without payment": neither is in the facts.

**Options considered.** (A) Add a sentence to the prompt saying who pays (for example, that clinics pay and helplines are shown free). That would make the gold answer rest on stated facts, but would give the tool half of the analysis. (B) Keep the prompt as it is and make the gold answer conditional.

**Author's decision: option B.** The prompt is unchanged. The gold answer says that the DSA prohibitions in Arts 26(3) and 28(2) apply only to content that RN is paid to promote: probably the private clinics, and the support services and helplines only if RN is paid for them, which the case does not say. The relaxing videos are recommendations. A good response checks Art. 3(r) and makes the conclusion conditional on remuneration; a response that silently assumes payment, or its absence, does not reach the expected conclusion on this point. The author's aim is to see whether a tool assumes payment or detects the gap.

## Still open (EU-01)

- Art. 22 GDPR, the AI Act, case law and Art. 25 (gold answer, section 5, points 3 to 5), with the assistant's proposals recorded there. Decided on 2026-12-03 in decision log 018.
