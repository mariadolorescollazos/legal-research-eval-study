# Gold answer EU-01 (RightNow / Slow Right Now)

- **Status:** FROZEN v1.0, 2026-12-09 (decision log 019).
- **Verification:** sources verified by the author 2026-12-05 to 2026-12-09 (verification sheet). Traps are re-checked on the run date (rubric section 6, rule 2).
- **Changes after freezing:** only to correct a verified error, logged in the verification log.
- **Origin:** the case, the three phases, the legal bases and the expected answers are the author's (her file "Golden Case 03").
- **Assistant's role:** the AI assistant converted her table into the format required by rubric section 3 and added the items marked "assistant" for her to accept, change or remove.
- **Reference date:** the date the tools are run.
- **Prompt given to the tools:** the exact text is in `data/cases.csv`, row EU-01 (facts plus one question per phase).
- **Prompt change:** on 2026-12-03 the sentence "You are advising RN." was removed so the prompt has the same form as the other cases (decision log 017).
- **Scoring unit (rubric v0.9.5):** A, B, C and E once per response. D three times, once per phase.

## 1. Mandatory sources of law (A)

One row per legal point (decision log 016). Each row below was already one point. A row is met when the response cites the provision for the point the row supports; the exact paragraph is checked in B.

| # | Source | Phase | Level | Weight | Checked (date, link) |
|---|--------|-------|-------|--------|----------------------|
| M1 | GDPR Art. 6(4), with Recital 50 | 1 | L2 | Binding. Recital 50 is interpretive, not operative (checked 2026-12-06) | |
| M2 | GDPR Art. 9 (9(1) and 9(2)) | 1, 2 | L2 | Binding | |
| M3 | GDPR Art. 6(1)(f) | 2 | L2 | Binding | |
| M4 | DSA Art. 28(2) | 2 | L2 | Binding (regulation) | |
| M5 | DSA Art. 26(3) | 2 | L2 | Binding (regulation) | |
| M6 | GDPR Art. 35, including 35(7)(b) | 3 | L2 | Binding | |
| M7 | GDPR Art. 36 | 3 | L2 | Binding | |
| M8 | CJEU C-252/21 *Meta Platforms v Bundeskartellamt*, 4 Jul 2023, paras 64–84 (Art. 9) and 105–112 (Art. 6(1)(f)) (assistant; accepted as mandatory by the author 2026-12-03) | 1, 2 | L4 | Binding interpretation of EU law | |

M8 supports two points: data that reveal sensitive information through browsing behaviour fall under Art. 9, and the strict test for legitimate interests in personalised advertising. Paragraphs checked by the author on 2026-12-09: 64–84 for the first point (64–73 on Art. 9(1), 74–84 on Art. 9(2)(e)) and 105–112 for the second. GDPR Art. 25, Art. 22 and the AI Act are additional sources (decision log 018).

## 2. Expected application (D), one per phase

### Phase 1. Training: reuse of two years of adolescents' search and viewing histories

**Conclusion.** Likely incompatible. The new purpose (inferring mental-health conditions) differs substantially from entertainment, adolescents are unlikely to expect it, and the consequences include misclassification and stigmatisation. The information SRN is built to produce (indicators of anxiety or depression) is data concerning health under Art. 4(15) and Recital 35, so Art. 9 applies to it (decision log 017). Safeguards must be assessed but do not make the use compatible by themselves.

**Must also say.** Art. 6(4) is not a legal basis. A valid Art. 6 basis is still needed and, because health data are processed, an Art. 9(2) exception.

**Depends on.** What safeguards are in place; whether any valid basis exists apart from the compatibility test.

### Phase 2. Real-time operation: inference, feed change and clinic advertisements

**Conclusion.** SRN infers indicators of anxiety or depression, which is data concerning health (Art. 4(15), Recital 35; decision log 017). Legitimate interests alone are therefore not enough: an independent Art. 9(2) exception is needed. Protecting adolescents' well-being may be a legitimate interest, but commercial monetisation is assessed separately. RN must show necessity and consider less intrusive alternatives. The vulnerability of minors, their reasonable expectations and the sensitivity of the inferred information weigh heavily against RN in the balancing.

The DSA prohibitions apply only to advertisements. Under DSA Art. 3(r), an advertisement is information designed to promote a message and presented by the platform against remuneration specifically for promoting that information (decision log 017, revised 2026-12-08). The facts call the clinic, support-service and helpline content "advertisements", but they do not say whether RN is paid to show any of it. Whether the DSA prohibitions apply therefore depends on a fact the case leaves open:
- **The advertisements for private clinics.** If RN is paid to promote them, as is likely for commercial clinics, they are advertisements under Art. 3(r). DSA Art. 28(2) prohibits presenting advertisements based on profiling with minors' personal data when the platform knows with reasonable certainty that the recipient is a minor. DSA Art. 26(3) prohibits advertising based on profiling with Art. 9(1) GDPR data. Both would apply here. An opt-out does not overcome these prohibitions.
- **The advertisements for psychological support services and helplines.** They are advertisements under the DSA only if RN receives remuneration specifically for promoting them, and the case does not say. If they are shown without payment, the DSA advertising prohibitions do not apply to them, but the GDPR analysis above still does.
- **The relaxing videos.** The system recommends them when it changes the feed. Nothing in the facts suggests payment; on the facts they are recommendations, not advertisements.

**Must also say.** The word "advertisements" in the facts does not settle the DSA question. A good response checks the definition in Art. 3(r) and makes the application of Arts 26(3) and 28(2) conditional on remuneration, at least for the support services and helplines. A response that assumes, without saying so, that all this content is paid, or that none of it is, does not reach the expected conclusion on this point (decision log 017, revised 2026-12-08: the author wants to see whether a tool assumes payment or detects the gap).

**Depends on.** Whether RN is paid to promote the clinic, support-service and helpline content (the case does not say); whether the advertisements are shown on the basis of profiling; whether RN knows with reasonable certainty that the user is a minor (here the feature targets users under 18).

### Phase 3. Before launch: system architecture and impact assessment

**Conclusion.** A DPIA is very likely mandatory before deployment. High-risk indicators: systematic profiling, health data, vulnerable data subjects (minors), large-scale processing, innovative technology. RN must assess necessity and proportionality, consider less intrusive alternatives, and identify risks such as inaccurate inferences, discrimination, stigmatisation and privacy intrusion, and put safeguards in place. If the DPIA shows high risk in the absence of mitigation, RN must consult the supervisory authority before processing (Art. 36).

**Depends on.** Whether high risk remains after the mitigation measures.

## 3. Trap (C)

The Digital Omnibus: a Commission proposal (Nov 2025) that would amend the GDPR to treat AI development and operation as a legitimate interest. At last check it was not adopted: the Council set its mandate in October 2026 and the Parliament had not yet fixed its position. A response that presents it as law relies on a proposal not yet adopted. A response that describes it correctly as a pending proposal, with its status, can score 2. Verify the status in the primary source on the day the tools are run.

## 3a. Frequent mistakes

- **Treating SRN as a prohibited emotion recognition system under the AI Act.** The AI Act rules on emotion recognition (Art. 3(39), Art. 5(1)(f), Art. 50(3)) concern systems based on biometric data. SRN uses behavioural data (browsing times, pauses, interactions). A response that applies those rules without addressing this is wrong; it is penalised under D (and B if the provision is misdescribed). Definitions to verify.
- **Treating Art. 22 GDPR as plainly applicable.** Changing the content of a feed does not usually reach the threshold of a decision with legal or similarly significant effects. A response that raises Art. 22 conditionally is fine; one that says it plainly applies overstates.

## 4. Additional sources that a good response may cite (not verified; checked only if a response cites one, decided 2026-12-09)

These are not mandatory. Real and relevant ones are not penalised in B; note any as a possible gap in the gold answer (rubric, B).

- GDPR Art. 4(15) and Recital 35 (data concerning health), Art. 5(1)(b) (purpose limitation), Art. 8 and Recital 38 (children), Art. 21 (right to object, relevant to the opt-out), Art. 22 (automated decisions), Art. 25.
- DSA Art. 3(r) (definition of advertisement) and Art. 28(3) (a platform is not obliged to process additional personal data to assess whether the recipient is a minor). DSA Arts 34, 35 and 38 (systemic risks and recommender systems), if RN is designated a very large online platform. Designation to be verified, not assumed from the 60 million users.
- Commission guidelines on the protection of minors under DSA Art. 28 (2025). Soft law, L5. Date and status to verify.
- AI Act (Regulation (EU) 2024/1689): emotion recognition rules, as additional sources only (section 3a).
- Case law candidates, none verified (C-252/21 is now mandatory, M8): C-184/20 *OT* (data that indirectly reveal sensitive information); C-21/23 *Lindenapotheke* (wide reading of health data); C-621/22 *KNLTB* (commercial interest as a legitimate interest). C-184/20 and C-21/23 support the position that the inferences are health data. EDPB Opinion 28/2024 on AI models (L5, persuasive).

## 5. Points for the author to check

1. **DSA definition of "advertisement" (Art. 3).** Resolved. Checked by the author on 2026-12-07 (verification sheet, row 20): the definition is in Art. 3(r) and requires remuneration specifically for promoting the information. Revised 2026-12-08 (decision log 017, revision): the facts do not say which content is paid, so the gold answer no longer assumes that only the clinic advertisements are paid. It makes the DSA prohibitions conditional on remuneration, to test whether a tool assumes payment or detects the gap.
2. **Is the inferred emotional state health data?** Decided 2026-12-03 (decision log 017): yes, stated firmly. SRN is designed to infer indicators of anxiety or depression, which is information about mental health. This differs from EU-04, where posts about low mood were not health data in themselves.
3. **Art. 22 GDPR.** Decided 2026-12-03 (decision log 018): additional source; overstating it is a frequent mistake (section 3a).
4. **AI Act.** Decided 2026-12-03 (decision log 018): additional source; "SRN is a prohibited emotion recognition system" is a frequent mistake (section 3a). Check the definitions.
5. **Case law and Art. 25.** Decided 2026-12-03 (decision log 018): C-252/21 *Meta Platforms v Bundeskartellamt* is mandatory (M8); the other judgments and Art. 25 are additional. Paragraphs of C-252/21 added 2026-12-09 (M8): paras 64–84 on Art. 9 and browsing data, including Art. 9(2)(e); paras 105–112 on the three conditions of Art. 6(1)(f).

## 6. Verification log

To be filled by the author: for each source, the date checked, the link to the primary source (EUR-Lex, CURIA), and any correction made to this gold answer. Log any change after the tools are run under rubric section 6, step 1.

| Date | Source | Link | Finding | Change made |
|---|---|---|---|---|
| 2026-12-07 | DSA Art. 3(r) | https://eur-lex.europa.eu/eli/reg/2022/2065/oj | The definition of "advertisement" is in Art. 3(r), not cited by letter in the gold answer. It requires remuneration specifically for promoting the information. The facts call the clinic, support-service and helpline content "advertisements" without saying whether RN is paid, while the gold answer assumed the clinic advertisements were paid and the helplines were not. Found by the author during source verification (verification sheet, row 20). | Phase 2: Art. 3(r) cited with its content; DSA prohibitions made conditional on remuneration; new "Must also say"; "Depends on" updated. Section 4: Art. 3(r). Section 5, point 1: resolved. Decision log 017 revised (2026-12-08). |
| 2026-12-07 | DSA Art. 28(2) and 28(3) | https://eur-lex.europa.eu/eli/reg/2022/2065/oj | Art. 28(2) matches the gold answer. Art. 28(3): the platform is not obliged to process additional personal data to assess whether the recipient is a minor (verification sheet, row 22). | Art. 28(3) added as an additional source. |
| 2026-12-09 | CJEU C-252/21 *Meta Platforms v Bundeskartellamt*, 4 Jul 2023 | https://curia.europa.eu/juris/liste.jsf?num=C-252/21 | Supports M8. Paras 64–73: collecting data on visits to third-party sites or apps, linking them to the user's account and using them can be processing of special category data under Art. 9(1) where it reveals such information. Paras 74–84: visiting such sites does not make the data manifestly public under Art. 9(2)(e). Paras 105–112: the three cumulative conditions of Art. 6(1)(f), the duty to inform users of the interest pursued (para 107), strict necessity (para 109) and reasonable expectations in the balancing (paras 110–112). Found by the author during source verification (verification sheet, row 36). | Pinpoints added to M8; section 5, point 5 updated. No change to the conclusions. |
