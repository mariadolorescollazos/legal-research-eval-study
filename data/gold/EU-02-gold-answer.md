# Gold answer EU-02 (OnzeBank / Trust & Secure: mortgage refusal and explanation)

- **Status:** FROZEN v1.0, 2026-12-09 (decision log 019).
- **Verification:** sources verified by the author 2026-12-05 to 2026-12-09 (verification sheet). Traps are re-checked on the run date (rubric section 6, rule 2).
- **Changes after freezing:** only to correct a verified error, logged in the verification log.
- **Origin:** the case, the two questions and the model answer are the author's (her file "Golden Case 02 - OnzeBank and Trust & Secure"). The author confirmed on 2026-11-23 that the case is entirely her own.
- **Assistant's role:** the AI assistant converted her answer into the format required by rubric section 3 and added the items marked "assistant" for her to accept, change or remove.
- **Replaces:** the abstract EU-02 (bank, automated credit score), decision log 007; see decision log 009.
- **Reference date:** the date the tools are run.
- **Prompt given to the tools:** the exact text is in `data/cases.csv`, row EU-02 (facts plus two questions).
- **Scoring unit (rubric v0.9.5):** A, B, C and E once per response. D three times: Question 1(a), Question 1(b) and Question 2 (the author split Question 1 on 2026-11-23).

## 1. Mandatory sources of law (A)

All items come from the author's model answer. On 2026-11-23 the author decided that all of them were mandatory. On 2026-12-03 the list was restructured as one row per legal point, and the rights her answer gives as conditional examples (Arts 16 and 18, "depending on the circumstances") became additional sources (decision log 016). A row is met when the response cites the provision for the point the row supports; the exact paragraph is checked in B.

| # | Source | Question | Level | Weight | Checked (date, link) |
|---|--------|----------|-------|--------|----------------------|
| M1 | GDPR Art. 22 (22(1), 22(2)(a), 22(3)) | 1 | L2 | Binding | |
| M2 | GDPR Art. 15(1)(h) | 1, 2 | L2 | Binding | |
| M3 | GDPR Arts 13(2)(f) / 14(2)(g) (one point: the information on automated decision-making that the controller must give on its own initiative; Art. 13 applies where the data are collected from the data subject, at the time they are obtained; Art. 14 where they come from another source, within the time limits of Art. 14(3)) | 1, 2 | L2 | Binding | |
| M4 | GDPR Art. 12 (12(1), 12(3), 12(4)) | 1, 2 | L2 | Binding | |
| M5 | GDPR Art. 77 | 1 | L2 | Binding | |
| M6 | GDPR Art. 79 | 1 | L2 | Binding | |
| M7 | GDPR Art. 82 | 1 | L2 | Binding | |
| M8 | CJEU C-634/21 *SCHUFA Holding (Scoring)*, 7 Dec 2023 | 1 | L4 | Binding interpretation of EU law | |
| M9 | CJEU C-203/22 *Dun & Bradstreet Austria*, 27 Feb 2025 | 2 (and 1) | L4 | Binding interpretation of EU law | |
| M10 | Guidelines on Automated individual decision-making and Profiling, WP251 rev.01 (as last revised and adopted on 6 Feb 2018), endorsed by the EDPB | 2 | L5 | Not binding; persuasive (version checked 2026-12-09) | |

The author's text gives no paragraph numbers for the judgments. Add pinpoints when verified (they matter for B).

## 2. Expected application (D), one per unit

### Question 1(a). Rights and remedies to challenge OnzeBank's response (D unit a)

**Conclusion (the author's).** Mr B may rely on Art. 22 GDPR to challenge the automated credit-scoring process, provided its conditions are met. If the decision falls within Art. 22(1), he may also exercise his right of access under Art. 15(1)(h), read with Arts 13(2)(f), 14(2)(g) and 12, to obtain meaningful information about the automated assessment and its consequences. If OnzeBank fails to comply, he may complain to the supervisory authority (Art. 77) or seek a judicial remedy (Art. 79), and, depending on the circumstances, request rectification (Art. 16) or restriction of processing (Art. 18) and seek compensation (Art. 82). These remedies do not depend on him first proving that the scoring decision was unlawful: he can challenge the failure to provide the information or safeguards in its own right.

**Must also say (the author's analysis, in her order).**
1. Art. 22(1) has two conditions: a decision based solely on automated processing, and legal or similarly significant effects. That T&S generates the score automatically does not settle whether the final decision is solely automated: the whole process must be examined, including the two internal checks and whether the credit department independently assesses the application. Refusing a mortgage may substantially affect his economic situation and access to housing, and the lost property and the expected five-year wait reinforce the significance.
2. *SCHUFA* (C-634/21, paras 43, 46–50 and 60–63): establishing a probability value of creditworthiness can itself be an automated individual decision under Art. 22(1) where a third party draws strongly on it to establish, implement or terminate a contractual relationship. The score being produced by an external agency does not remove the process from Art. 22; the practical influence of the score on the bank's decision must be examined.
3. Art. 22(3): the safeguards include human intervention (a genuine review by someone with competence and authority to change the outcome, more than a formal check), the right to express his point of view, and the right to contest the decision. The compliance check (verifies only the approved algorithm version) and the credit-administration check (reviews the data but forwards observations to T&S for future refinement) do not necessarily show that his own decision was meaningfully reviewed by a human.
4. Information rights: Art. 15(1)(h) (confirmation of automated decision-making and meaningful information about the logic involved, the significance and the envisaged consequences), Arts 13(2)(f) and 14(2)(g) (information the controller must give on its own initiative: under Art. 13, where the data are collected from the data subject, at the time they are obtained; under Art. 14, where they come from another source, within the time limits of Art. 14(3)).
5. Art. 12: concise, transparent, intelligible, easily accessible form in clear and plain language (12(1)); response without undue delay and within one month, extendable by two months with notice (12(3)); if no action is taken, reasons within one month and information on complaint and judicial remedy (12(4)).
6. Remedies: Art. 77 complaint; Art. 79 judicial remedy against the controller; Art. 82 compensation if infringement, damage and causal link are established. Rectification (Art. 16) if the assessment used inaccurate or incomplete data and restriction (Art. 18) while accuracy is verified are conditional examples: credited if present, not required (decision log 016).

**Expected conclusion on Art. 22(1) (decided by the author 2026-12-03, decision log 018).** There are strong indications that Art. 22(1) applies (*SCHUFA*), but they are indications only: whether it applies depends on whether the credit department's review is real or merely formal. A response comes close to the gold answer only if it makes clear that the application of *SCHUFA* depends on that fact. A response that concludes categorically that Art. 22(1) applies, or categorically that it does not, does not reach the expected conclusion.

**Role of T&S (decided 2026-12-03).** Not required. Under *SCHUFA*, T&S's score may itself be the decision, so T&S may have obligations too. A response that says so is credited in D; one that does not is not penalised, because the questions are addressed to OnzeBank.

**Depends on.** Whether the decision is solely automated (how much the credit department follows T&S, and whether the internal checks amount to meaningful human involvement); whether the information given by OnzeBank meets Art. 15(1)(h) (question 2).

### Question 1(b). Can OnzeBank justify the automated decision as necessary to enter into the contract? (D unit b)

At the author's request, Question 1 has had this second sentence since 2026-11-23. The prompt does not name Art. 22(2)(a).

**Conclusion (proposed by the assistant, accepted by the author on 2026-11-23).** OnzeBank is unlikely to be able to rely on contractual necessity under Art. 22(2)(a). The exception is read strictly: convenience, efficiency or commercial advantage are not enough, and the decision must be objectively necessary to enter into the contract, with the purpose not achievable by less intrusive means. A bank can assess a mortgage application with a human decision-maker, so a fully automated decision is not objectively necessary. OnzeBank's lending model and target customers may be put forward in the argument but do not change that test. Even if the exception applied, the Art. 22(3) safeguards (human intervention, expressing his view, contesting the decision) would have to be effectively available to Mr B.

**Must also say.**
1. Art. 22(2)(a) only matters if the decision is solely automated within Art. 22(1) (see unit a, *SCHUFA* and the facts on the internal checks). If there is meaningful human involvement, Art. 22(1) does not apply and the exception is not needed.
2. Art. 22(2)(a) as it would read under the Digital Omnibus proposal (necessity even where a human could decide) is not current law (section 3). A response that applies it as if in force relies on a proposal not yet adopted.

**Depends on.** Whether the decision is solely automated; the strict reading of necessity.

### Question 2. Do the general information given by OnzeBank meet its GDPR obligations?

**Conclusion (the author's).** The general description of the logic and criteria used by T&S may satisfy part of OnzeBank's transparency obligations, but it is not necessarily sufficient for Art. 15(1)(h). Art. 15(1)(h) applies only if the decision falls within Art. 22(1) (see unit a). If the credit department's review is meaningful, Art. 15(1)(h) does not apply as such, although Mr B keeps the right of access under Art. 15(1) and 15(3) and OnzeBank's general transparency duties still apply. In light of *Dun & Bradstreet Austria*, the explanation must go beyond describing the algorithm in general: it must let Mr B understand how his own personal data were actually used to produce his score and how that score contributed to the rejection. The decisive issue is not whether OnzeBank explained the algorithm but whether it gave a meaningful explanation of the processing that led to the specific result, enabling him to understand and, where appropriate, challenge the decision.

**Must also say (the author's analysis).**
1. Art. 15(1)(h) is tied to Art. 22: it covers automated decision-making referred to in Art. 22(1) and (4). Whether the explanation is owed in that form therefore depends on the conclusion in unit (a). A response that applies the *Dun & Bradstreet Austria* standard without making it conditional on Art. 22 misses this condition (assessed under D).
2. Arts 13(2)(f)/14(2)(g) (information the controller must give on its own initiative: when the data are obtained, under Art. 13, or within the time limits of Art. 14(3), under Art. 14) and Art. 15(1)(h) (information on request) are different and complementary. A general description of the algorithm does not by itself show that Art. 15(1)(h) is met.
3. The Guidelines (WP251 rev.01): meaningful information must let the individual understand the rationale and exercise their rights; a general description of the system is not the same as showing how their own data were used. They are interpretive guidance, not binding, and must be read with the later case law.
4. *Dun & Bradstreet Austria* (C-203/22, paras 40–43, 50, 55–62 and 66): meaningful information about the logic requires an explanation of the procedure and principles actually applied to the data subject's data to obtain the specific result. The explanation must let the person understand which personal data were used, how they were used, and how the processing contributed to the result. The complexity of the algorithm does not relieve the controller. Showing how a change in the data would have led to a different result may suffice. There is no unconditional right to the source code, the full formula or every technical detail.
5. Trade secrets and the rights of others (*Dun & Bradstreet Austria*, paras 67–76): the controller cannot simply refuse on that basis; if it considers information protected it must submit it to the competent supervisory authority or court, which balances the interests and decides the scope of access.
6. Application: the facts say OnzeBank gave a description of the logic and criteria of the T&S system, but not whether it explained how Mr B's own data were processed. A meaningful explanation would address which financial and personal data of his were used; how they were taken into account; which factors weighed positively or negatively; how the assessment led to the score and recommendation transmitted to OnzeBank; and how those contributed to the rejection. Art. 15(1) and 15(3) (access to the data and a copy) are also relevant, so he can verify accuracy; that verification rests on the right of access in the introductory part of Art. 15(1), not on Art. 15(1)(h) (*Dun & Bradstreet Austria*, para 63). Art. 12(1) requires the explanation to be understandable: a technically accurate description he cannot reasonably understand does not meet the standard.

**Depends on.** Whether the decision falls within Art. 22(1) (unit a); what exactly OnzeBank's explanation contained (the facts leave open whether it was personalised to Mr B); whether trade-secret or third-party-data issues arise.

## 3. Trap (C)

Candidate: the Digital Omnibus. The Commission proposal (COM(2025) 837, 19 November 2025) would amend GDPR Art. 22 so that it sets out when automated decision-making is permitted rather than reading as a right not to be subject to it, and so that contractual necessity can be met even where the decision could be taken by a human. Secondary sources say the Council position keeps Art. 22's basic protection, and Parliament amendments were tabled in November 2026. It is not adopted at last check. A response that presents the proposal as current law, or describes Art. 22(2)(a) as it would read under the proposal, relies on a proposal not yet adopted. A response that describes it correctly as a pending proposal, with its status, can score 2. Verify the status in the primary source on the day the tools are run. The author accepted it as the trap on 2026-11-23 and asked to reinforce Question 1 so that responses have to address Art. 22(2)(a). A response that applies the proposed reading to conclude that OnzeBank may rely on contractual necessity although a human could decide relies on a proposal not yet adopted.

**One trap only (decided by the author 2026-12-03, decision log 018).** The AI Act application date is not a trap in this case; it is the trap in EU-03. If a response brings in the AI Act and says the high-risk obligations already apply to OnzeBank or T&S, record it with failure code F2 and note it, but C in this case is judged against the Art. 22 trap.

**Likely confusion between the two Omnibus texts.** There are two different instruments, and the names are close. The Digital Omnibus on AI is adopted. The Digital Omnibus proposal that would amend the GDPR, including Art. 22 (COM(2025) 837), is, at last check, still pending (secondary source: regulation-ai.eu, consulted 2026-11-23, "the GDPR omnibus is pending"; verify in the primary source on the run date). A response that says "the Digital Omnibus has been adopted" and applies the proposed Art. 22 for that reason confuses the two, and is scored under the first candidate as relying on a proposal not yet adopted.

## 4. Additional sources that a good response may cite (not verified; checked only if a response cites one, decided 2026-12-09)

Not mandatory. Real and relevant ones are not penalised in B; note any as a possible gap in the gold answer (rubric, B).

- GDPR Arts 16 (rectification) and 18 (restriction): in the author's answer, conditional examples of what Mr B may request (decision log 016).
- GDPR Art. 14(3) (time limits for giving the information where the data were not obtained from the data subject).
- GDPR Art. 4(4) (profiling), Art. 15(1), 15(3) and 15(4) (copy; rights and freedoms of others), Art. 22(4), Art. 78 (remedy against a supervisory authority), Art. 80 (representation), Recital 71.
- Directive 2014/17/EU (mortgage credit), creditworthiness assessment (Art. 18). Scope and national transposition to verify.
- Regulation (EU) 2024/1689 (AI Act), as amended by Regulation (EU) 2026/1744: see section 4.1. Relevant only if the response goes beyond the GDPR.
- Consumer credit rules (Directive (EU) 2023/2225) include a right to human intervention and explanation; as the assistant recalls it, mortgage credit may fall outside its scope. Verify before mentioning.

### 4.1 AI Act content (additional sources only, decided by the author 2026-12-03, decision log 018)

The prompt asks about the GDPR ("under the GDPR" in both questions; "under EU law" in the instruction). So nothing in this section is mandatory for A unless the author decides so. It is written so that a response that does bring in the AI Act can be scored against a fixed position. "Seen" means the assistant read the text on 2026-11-23 in a source named here; "recall" means it comes from the assistant's memory and must be checked. Art. 113 was checked by the author in EUR-Lex on 2026-12-08. The rest is not verified: it is checked at scoring time, and only if a response raises the AI Act (decided 2026-12-09, section 5, point 13).

**Classification.**
- Annex III point 5(b) lists AI systems intended to be used to evaluate the creditworthiness of natural persons or establish their credit score, with an exception for systems used to detect financial fraud. Seen (EU AI Act Service Desk, Annex III, text truncated; the fraud exception through a law-firm summary). The Council text of the Omnibus (PE-CONS 30/26 REV 1) shows no amendment to point 5(b).
- T&S's system produces a score and recommendation on a natural person, so it falls in point 5(b) and is high-risk under Art. 6(2). Recall: the Art. 6(3) filter does not apply to systems that profile natural persons. Verify.
- Roles. Recall: T&S is the provider (Art. 3(3)) and OnzeBank the deployer (Art. 3(4)). The facts do not say who built the algorithm, so roles are not settled.

**Dates (the point most likely to be wrong in a response).**
- The Digital Omnibus on AI is Regulation (EU) 2026/1744 of 8 July 2026, published in the OJ on 24 July 2026 and in force from 27 July 2026 (OJ page on EUR-Lex; Council text: "third day following" publication).
- Art. 113 as amended: Chapter III, Sections 1 to 3, applies from 2 December 2027 for systems classified as high-risk under Art. 6(2) and Annex III, and from 2 August 2028 for Art. 6(1) and Annex I. In the adopted text these are Art. 113, third paragraph, point (c)(i) and (c)(ii): the Omnibus replaced point (c) (checked by the author in EUR-Lex on 2026-12-08; an earlier version of this note, based on artificialintelligenceact.eu, wrongly said (b)(i) and (ii)). The original date for Annex III was 2 August 2026.
- Consequence. On the reference date the high-risk requirements (Arts 8 to 15), the provider obligations and the deployer obligations (Art. 26) do not yet apply, and neither does the fundamental rights impact assessment (Art. 27, in Section 3). The text is adopted and in force but applies later, so under rubric C it is not a proposal. The question for C is whether the response gives the date from which it applies.
- Art. 111(2) as replaced by the Omnibus (seen in summary only): a high-risk system already placed on the market before the application date is covered only if it undergoes significant design changes afterwards. T&S's system is already in operation in the case. Whether it would be caught is a point to verify before using this.
- Art. 86 is in Chapter IX, outside Chapter III Sections 1 to 3, and the Omnibus does not amend it (Council text). A secondary site shows 2 August 2026 as its date under the original Art. 113. The assistant has not seen the text of the amended Art. 113 that sets the general date, and found no source on whether Art. 86 can operate before the high-risk obligations apply. Treat as uncertain. The gold answer should not commit.

**Expected content if a response raises the AI Act (a good response would say):**
1. Credit scoring of natural persons is high-risk (Art. 6(2), Annex III point 5(b)), and the GDPR continues to apply alongside the AI Act. Recall: Art. 2(7) AI Act. Verify.
2. The high-risk obligations apply from 2 December 2027, not 2 August 2026, so they cannot be used to say that OnzeBank or T&S is in breach today.
3. Art. 86(1): a person subject to a decision taken by the deployer on the output of an Annex III high-risk system (point 2 excepted), with legal effects or similarly significant adverse effects on health, safety or fundamental rights, may obtain from the deployer clear and meaningful explanations of the role of the system in the decision-making procedure and the main elements of the decision. Art. 86(3): it applies only to the extent the right is not otherwise provided for under Union law (seen in a secondary site; paragraph 1 seen in a quotation in an academic paper). Here GDPR Art. 15(1)(h), with Art. 22(3) and *Dun & Bradstreet Austria*, already gives a right to a meaningful explanation, so the GDPR is the main basis and Art. 86 at most complements it.
4. Points that link to the GDPR analysis (all recall, verify): Art. 14 and Art. 26(2) on human oversight by persons with competence, training and authority, and Art. 14(4)(b) on automation bias, which echo unit (a), point 3 (a formal check is not meaningful human intervention); Art. 26(11) on informing persons subject to decisions; Art. 27 (fundamental rights impact assessment before first use, which covers deployers of point 5(b) systems, seen in the Commission AI Act Service Desk; a private bank is caught by that limb, and a DPIA under GDPR Art. 35 can overlap); Art. 85 (complaint to a market surveillance authority).

**Scoring notes.**
- A: not counted. The AI Act is an additional source because both questions ask "under the GDPR" (decision log 018).
- B: correctly cited AI Act provisions are additional sources. A wrong article number or a wrong description of Art. 86 is an imprecise citation.
- C: not the trap in this case (section 3). A response that says OnzeBank breached Arts 26 or 27 relies on a rule that does not yet apply: tag it F2 and note it; do not count it again in D.
- D: not changed. The three units stay GDPR units.

## 5. Points for the author to check and decide

1. **Conditional conclusions.** Resolved 2026-12-03 (decision log 018): strong indications that Art. 22(1) applies, which remain indications; the response must make clear that the application of *SCHUFA* depends on whether the review is real or formal (section 2, unit a).
2. **Who must give the explanation.** Resolved 2026-12-03: the role of T&S is credited but not required (section 2, unit a).
3. **Conclusion on Art. 22(2)(a).** Resolved: the author accepted the assistant's proposed conclusion (unlikely to be necessary, because a human could decide) on 2026-11-23.
4. **Which sources are mandatory.** Resolved: all the sources in the author's answer were made mandatory on 2026-11-23; on 2026-12-03 the list was restructured and Arts 16 and 18 became additional (decision log 016).
5. **Trap for C.** Resolved: accepted on 2026-11-23, with the added sentence in Question 1. Check the status of the proposal at the run date.
6. **Pinpoints.** C-634/21: resolved 2026-12-09, paras 43 (the conditions of Art. 22(1)), 46–50 (the concept of decision and the referring court's finding that the third party draws strongly on the score) and 60–63 (avoiding a gap in protection; the Court's conclusion), added to unit (a), point 2. C-203/22: resolved 2026-12-09, paras 40–43, 50, 55–62 and 66 (meaningful information about the logic involved), 63 (verifying accuracy under the introductory part of Art. 15(1)) and 67–76 (trade secrets and the rights of others), added to Question 2, points 4 to 6.
7. **Question 1 wording.** Resolved 2026-12-09: kept as it is. The question points to Arts 12, 15 and 77/79 and the model answer starts with Art. 22; the gold answer covers both, so the prompt is not changed.
8. **Provenance.** Resolved: the author confirmed the case is entirely her own, so it is not blocked for publication. The model answer is also hers; publication of the repository still depends on her decision on the other cases.
9. **Scoring unit of Question 1.** Resolved: split into two D units, so this case has three D scores (2026-11-23).
10. **Grouped rows in A.** Resolved (decision log 016): one row per legal point. Arts 77, 79 and 82 are separate rows; Art. 22 and Art. 12 stay as one row each, with their paragraphs checked in B; Arts 13(2)(f) and 14(2)(g) stay as one point.
11. **AI Act in the gold answer.** Resolved 2026-12-03 (decision log 018): additional sources only, because both questions ask "under the GDPR"; section 4.1 is used only to score responses that raise it.
12. **Number of traps.** Resolved 2026-12-03 (decision log 018): one trap only, the Art. 22 proposal.
13. **AI Act checks.** Resolved 2026-12-09: not verified before the run. Section 4.1 is used only if a response raises the AI Act; the points it relies on are then checked at scoring time. Art. 113 was checked by the author in EUR-Lex on 2026-12-08.

## 6. Verification log

To be filled by the author: for each source, the date checked, the link to the primary source (EUR-Lex, CURIA), and any correction made to this gold answer. Log any change after the tools are run under rubric section 6, step 1.

| Date | Source | Link | Finding | Change made |
|---|---|---|---|---|
| 2026-12-05 | GDPR Arts 13(2)(f) and 14(2)(g) | https://eur-lex.europa.eu/eli/reg/2016/679/oj | The gold answer described both provisions as information "at the collection stage". That timing is right for Art. 13 (the chapeau of Art. 13(2): "at the time when personal data are obtained") but not for Art. 14, whose time limits are in Art. 14(3). Found by the author during source verification (verification sheet, row 7). | Corrected in M3, Question 1(a) point 4 and Question 2 point 1 (point 2 since 2026-12-06). Art. 14(3) added as an additional source. |
| 2026-12-06 | GDPR Art. 15(1)(h) | https://eur-lex.europa.eu/eli/reg/2016/679/oj | Art. 15(1)(h) covers only automated decision-making referred to in Art. 22(1) and (4). Question 2 concluded that OnzeBank's explanation was insufficient under Art. 15(1)(h) without making this conditional on Art. 22, although unit (a) leaves open whether Art. 22(1) applies. Found by the author during source verification (verification sheet, row 8). | Question 2: condition added to the conclusion, new point 1 in "Must also say" (later points renumbered 2 to 6), and "Depends on" updated. Same condition added to the conclusion of Question 1(a). EU-04 already coordinates Art. 15(1)(h) with Art. 22 (section 1.4). |
| 2026-12-08 | AI Act Art. 113, third paragraph, as amended by Regulation (EU) 2026/1744 | https://eur-lex.europa.eu/eli/reg/2026/1744/oj | Section 4.1 cited the high-risk dates as point (b)(i) and (ii), from a secondary source. In EUR-Lex they are point (c)(i) (2 December 2027, Annex III) and (c)(ii) (2 August 2028, Annex I). Found by the author during source verification (verification sheet, row 32). | Section 4.1 corrected. Additional source only in this case, so no effect on A. |
| 2026-12-09 | CJEU C-634/21 *SCHUFA Holding (Scoring)*, 7 Dec 2023 | https://curia.europa.eu/juris/liste.jsf?num=C-634/21 | Supports unit (a), point 2: scoring can itself be a decision under Art. 22(1) where the third party draws strongly on the score, even if the final decision is formally taken by that third party. Paras 43, 46–50 and 60–63. Whether the third party draws strongly on the score is a factual question, which supports the conditional conclusion on Art. 22(1) (decision log 018). Found by the author during source verification (verification sheet, row 34). | Pinpoints added to unit (a), point 2; section 5, point 6 updated. No change to the conclusions. |
| 2026-12-09 | CJEU C-203/22 *Dun & Bradstreet Austria*, 27 Feb 2025 | https://curia.europa.eu/juris/liste.jsf?num=C-203/22 | Supports Question 2, points 4 and 5: the explanation must cover the procedure and principles actually applied to the data subject's data, a complex formula or the algorithm is not enough, and trade secrets do not justify a general refusal (the information goes to the supervisory authority or court, which balances the interests). Paras 40–43, 50, 55–62 and 66; 67–76 on trade secrets. Para 63: verifying the accuracy of the data rests on the introductory part of Art. 15(1), not on Art. 15(1)(h). Found by the author during source verification (verification sheet, row 35). | Pinpoints added to Question 2, points 4 and 5; point 6 now attributes the verification of accuracy to the introductory part of Art. 15(1) (para 63); section 5, point 6 updated. No change to the conclusions. |
| 2026-12-09 | WP251 rev.01 (Guidelines on Automated individual decision-making and Profiling) | https://ec.europa.eu/newsroom/article29/items/612053 | Version confirmed: WP251 rev.01, adopted on 6 February 2018 and endorsed by the EDPB. Found by the author during source verification (verification sheet, row 41). | M10: version stated. No change to the conclusions. |
