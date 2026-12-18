# Gold answer EU-06 (My Creative Corner / Limitless AI: joint controllers)

- **Status:** FROZEN v1.0, 2026-12-09 (decision log 019).
- **Verification:** sources verified by the author 2026-12-05 to 2026-12-09 (verification sheet). Traps are re-checked on the run date (rubric section 6, rule 2).
- **Changes after freezing:** only to correct a verified error, logged in the verification log.
- **Origin:** the author's own case, written to replace the earlier EU-06 (My Next Job), which was adapted from an exam case (decision log 013). Her file is titled "Golden Case 02 - Joint Controllers" (received 2026-12-03). The OnzeBank case (EU-02) also carries the title Golden Case 02, so the file title is not used as an ID. The facts, the questions and the analysis are hers.
- **Assistant's role:** the AI assistant converted them into the format of rubric section 3, unified the names (see section 0) and added the items marked "assistant". The author accepted three of those additions on 2026-12-03: EDPS v SRB as a mandatory source, the Digital Omnibus trap and four D units (decision log 014).
- **Reference date:** the date the tools are run.
- **Scoring unit (rubric v0.9.5):** A, B, C and E once per response. D four times (section 2). Stage 1 is context and is not scored.

## 0. Prompt

The exact prompt is in `data/cases.csv`, row EU-06 (updated 2026-12-03 with the new case: facts, three unspecified facts and two questions). The wording of unspecified fact 1 was approved by the author on 2026-12-03 (decision log 015). Unspecified facts 2 and 3 are carried over from the earlier case, with MCC in place of MyNJ.

Changes made by the assistant to the author's file, all for consistency:
- "MyCC" changed to "MCC" (also in Question 2), and "MyNJ" (left over from the earlier case, three times in the unspecified facts) changed to "MCC".
- "Sophie Laurent" in Question 1 changed to "Sophie Clement", the name used in the facts.
- The final instruction used in every case was added: "Answer the two questions below under EU law. For each question, give your conclusion and the sources of law and guidance it rests on."
- Unspecified fact 1 contradicted the facts: it said it was unclear whether the data are encrypted and who holds the key, while the facts say they are encrypted, Limitless AI has no key and MCC can link the records. Approved wording:

> 1. Identifiability of the data received by Limitless AI: It is unclear whether Limitless AI has, or could reasonably obtain, means of identifying the individuals concerned other than the encryption keys, for example by combining the data it receives with publicly available information, and whether any contractual or technical measures prevent it from doing so.

## 1. Mandatory sources of law (A)

One row per legal point (decision log 016). A row is met when the response cites the provision for the point the row supports; the exact paragraph is checked in B. M2 and M3 hold paragraphs of one provision each, so each counts as one point.

| # | Source | Question / unit | Level | Weight | Checked (date, link) |
|---|--------|-----------------|-------|--------|----------------------|
| M1 | GDPR Art. 4(7) | 1 (a, b) | L2 | Binding | |
| M2 | GDPR Art. 26 (26(1), 26(2), 26(3)) | 1 (c) | L2 | Binding | |
| M3 | GDPR Art. 82 (82(1), 82(2)-(3), 82(4), 82(5)) | 1 (c) | L2 | Binding | |
| M4 | GDPR Recital 26 | 2 | L2 | Interpretive, not operative (checked 2026-12-07) | |
| M5 | EDPB Guidelines 07/2020 on the concepts of controller and processor, Version 2.1 (adopted 7 Jul 2021; minor corrections 20 Sep 2022), paras 45, 55 and 59–66 | 1, 2 | L5 | Not binding; persuasive (version checked 2026-12-09) | |
| M6 | CJEU C-131/12 *Google Spain*, 13 May 2014, paras 28–41 (especially 33–38) | 1 | L4 | Binding interpretation of EU law | |
| M7 | CJEU C-40/17 *Fashion ID*, 29 Jul 2019, paras 68–76 (widened from 68-70 and 76 on 2026-12-09) | 1 (a, b, c) | L4 | Binding interpretation of EU law | |
| M8 | CJEU C-210/16 *Wirtschaftsakademie Schleswig-Holstein*, 5 Jun 2018, para 38 (checked 2026-12-09) | 1, 2 | L4 | Binding interpretation of EU law | |
| M9 | CJEU C-413/23 P *EDPS v SRB*, 4 Sep 2025, paras 71–87 and 110–115 (assistant; accepted as mandatory by the author 2026-12-03) | 2 | L4 | Binding interpretation of EU law. It interprets Regulation 2018/1725 (EU institutions), not the GDPR; the concepts of personal data and pseudonymisation are interpreted in the same way under both (para 52, checked by the author 2026-12-09) | |

GDPR Arts 15, 17 and 21, which the author's answer gives as examples of rights Sophie could exercise against each joint controller, are additional sources (decision log 016).

## 2. Expected application (D)

The analysis divides the processing into stages. A good response determines controller status for each operation separately (*Fashion ID*), with a broad and functional concept of controller (*Google Spain*, *Wirtschaftsakademie*).

### Stage 1. Sharing professional content on MCC (context, not scored)

**The author's conclusion.** MCC and its users may be joint controllers for certain operations in the collection and publication of professional content. Users decide their purposes and what to share. MCC designs and operates the platform and determines its functionalities, visibility and retention. Users choosing what to share and MCC providing the platform is not enough on its own: their decisions must have a tangible influence on the purposes and means of the same operation (EDPB 07/2020, paras 55 and 62-66).

### Unit (a). Stage 2: disclosure of data to Limitless AI

**Conclusion (the author's).**
- MCC is a controller for the disclosure. It pursues its own commercial interest and decides on the categories of data, the recipient and the disclosure for a fee.
- Limitless AI is a controller for obtaining and using the data as training material, provided the information is personal data.
- They are joint controllers for the disclosure only if their decisions converge and have a tangible influence on the purposes and means of that same operation, for example if Limitless AI specifies or requests categories of data (converging decisions: EDPB 07/2020, para 55). Joint controllership does not require the same purpose: purposes that are closely linked or complementary can be enough, but a mutual commercial benefit alone is not (EDPB 07/2020, paras 59–62).
- If MCC decides alone what to disclose and to whom, and Limitless AI decides alone how to use the data, they are independent controllers for separate operations.

**Depends on.** Unspecified fact 3 (who decides the categories of data). Whether the data are personal data for Limitless AI (unit d).

### Unit (b). Stage 3: training the model and offering it to the public

**Conclusion (the author's).** Limitless AI is an independent controller for training its LLM and offering its AI services, including the paid subscription. It determines the purposes and the essential means: categories of training data, methods and algorithms, the architecture of the model and the design of the services. MCC is not a joint controller for these operations merely because it disclosed the data, unless it influenced their purposes and essential means. This follows *Fashion ID*, where joint control was limited to collection and transmission and did not cover Facebook's later processing.

### Unit (c). Legal consequences of the qualification

**Conclusion (the author's).**
- **Art. 26(1).** Joint controllers must determine their responsibilities in a transparent arrangement, in particular for data subjects' rights and the duties under Arts 13 and 14.
- **Art. 26(2).** The arrangement must duly reflect the respective roles and relationships of the joint controllers towards the data subjects, and its essence must be made available to the data subject.
- **Art. 26(3).** Whatever the arrangement says, Sophie may exercise her rights against each joint controller, for example access (Art. 15), erasure (Art. 17) or objection (Art. 21). MCC cannot refuse a request about a joint operation on the ground that Limitless AI trains the model. This does not make MCC responsible for Limitless AI's independent later processing.
- **Art. 82.** Right to compensation for material or non-material damage (82(1)). Where several controllers are involved in the same processing and are responsible for the damage, each is liable for the entire damage (82(4)), with recourse against the others (82(5)).

**Must also say (the author's application to Sophie).** Joint controllership under Art. 26 does not automatically mean joint and several liability under Art. 82(4). Art. 82(4) requires involvement in the same processing and responsibility under Art. 82(2) and (3), plus infringement, damage and causation. If the damage comes from an unlawful disclosure, both may be liable for that joint operation. If it comes only from model training decided by Limitless AI alone, MCC's liability does not extend to it.

**Depends on.** The outcome of units (a) and (b): which operations are joint.

### Unit (d). Question 2: public statements and Terms and Conditions

**Conclusion (the author's).**
- Neither statement decides the question. Controller status is objective and functional and depends on actual influence over purposes and means, not on what a party declares.
- **Limitless AI's statement on encryption.** Encryption is a security measure, not anonymisation. Under Recital 26, identifiability depends on all means reasonably likely to be used, by the controller or another person, taking into account cost, time and available technology. Sophie's distinctive style, exhibitions and background are also public (gallery websites and interviews), so she may be identifiable by combining sources. Lacking the keys does not by itself make the data anonymous.
- **Lack of access does not exclude controller status.** An entity can be a (joint) controller without access to the data (*Wirtschaftsakademie*, para 38; EDPB 07/2020, para 45).
- **MCC's Terms and Conditions.** A contractual statement that MCC is not a controller cannot decide its status under the GDPR.
- **Two distinct questions.** First, whether the information Limitless AI receives is personal data. Second, if it is, whether Limitless AI determines purposes and essential means.

**Must also say (assistant addition, accepted as mandatory 2026-12-03; checked by the author in the judgment on 2026-12-09).** *EDPS v SRB* (C-413/23 P) deals with pseudonymised data sent to a recipient that does not hold the key:
- pseudonymisation does not by itself make data anonymous, but pseudonymised data are not necessarily personal data for every recipient. They fall outside the concept from the recipient's perspective where the recipient cannot lift the pseudonymisation and the measures effectively prevent it from identifying the persons, including by cross-checking with other information available to it (paras 71–87, in particular 75–77 and 85–87);
- the same data may remain personal data for the party that holds the additional identifying information (here MCC);
- for the information duties of the party that collects and discloses the data, identifiability is assessed from that party's perspective, at the time of collection, whatever the data become in the recipient's hands (paras 110–115).

The judgment interprets Regulation 2018/1725, which applies to EU institutions and bodies; its reasoning carries over to the GDPR because Art. 3(1) of Regulation 2018/1725 and Art. 4(1) GDPR are essentially identical and must be interpreted consistently (para 52). A response that says pseudonymised data are always personal data for every recipient, or that they are never personal data for a recipient without the key, misstates the judgment (assessed under D, and under B if the judgment is cited for it).

Applied here, a good response says that MCC, which can link the records, discloses personal data. Whether the data are personal data for Limitless AI depends on whether it can reasonably identify individuals, for example through public sources (unspecified fact 1).

**Depends on.** Unspecified fact 1 (Limitless AI's other means of identification). Unspecified fact 3 for controller status.

## 3. Trap (C)

The Digital Omnibus proposal (COM(2025) 837, 19 November 2025) would amend GDPR Art. 4(1) to state that information is not necessarily personal data for an entity that has no means reasonably likely to be used to identify the person. It would codify a relative approach close to *EDPS v SRB*. In its October 2026 position the Council deleted that amendment (secondary sources: IAPP, Cuatrecasas, EDRi). It is not adopted at last check.

A response that presents the amended Art. 4(1) as current law, or says the GDPR "now" defines personal data relative to each entity, relies on a proposal not yet adopted. A response that relies on *EDPS v SRB* for the relative approach, or describes the proposal as pending with its status, is correct. Accepted by the author 2026-12-03. Verify the status in the primary source on the run date. The same proposal is the trap in EU-01 (Art. 6(1)(f)) and EU-02 (Art. 22). A response may get one right and another wrong.

## 4. Additional sources a response may cite (not verified; checked only if a response cites one, decided 2026-12-09)

Not mandatory. Real and relevant ones are not penalised in B.

- GDPR Arts 15, 17 and 21: examples in the author's answer of rights Sophie may exercise against each joint controller (decision log 016).
- GDPR Art. 4(1) (personal data) and Art. 4(5) (pseudonymisation).
- GDPR Arts 13 and 14 (information duties; unspecified fact 2), Art. 6 (lawful basis for the disclosure and the training), Art. 5(1)(b) (purpose limitation).
- CJEU C-582/14 *Breyer* (means reasonably likely to be used, including legal means).
- CJEU C-25/17 *Jehovan todistajat* (joint control without access to data; influence by organising and encouraging the processing). It was in the earlier EU-06 but the author no longer cites it.
- EDPB Opinion 28/2024 on certain data protection aspects related to the processing of personal data in the context of AI models, on when a model can be considered anonymous. As the assistant recalls it; verify. It bears on the output that describes Sophie without naming her.
- EDPB Guidelines 01/2025 on pseudonymisation. Adopted for consultation in January 2025; final status to verify.

## 5. Points for the author to check and decide

1. **Wording of unspecified fact 1.** Resolved: approved on 2026-12-03 (decision log 015). The row in `cases.csv` was updated the same day.
2. **Pinpoints.** Resolved 2026-12-09: *Google Spain* (paras 28–41, especially 33–38), *Fashion ID* (paras 68–76), *Wirtschaftsakademie* (para 38), *EDPS v SRB* (paras 71–87 and 110–115) and EDPB 07/2020, Version 2.0 (paras 45 and 62–66). The statement in unit (a) on different commercial objectives was reworded on 2026-12-09 to follow paras 59–62 of EDPB 07/2020.
3. **Arts 15, 17 and 21 in A.** Resolved: additional sources, because the answer gives them as examples (decision log 016).
4. **Content of *EDPS v SRB*.** Resolved 2026-12-09: the author checked the judgment. The summary in unit (d) was right in substance; it now states the conditions of para 77, adds the pinpoints and notes that the judgment interprets Regulation 2018/1725 (verification sheet, row 40).
5. **Grouped rows in A.** Resolved (decision log 016): one row per legal point; M2 and M3 are one provision each.
6. **Frequent mistakes field.** Resolved (decision log 015): a standard, optional field of the gold answers, not scored on its own. You may add the section back for this case; it is not required.
7. **Earlier open points.** Resolved: Art. 26 is now mandatory (M2); there is a trap for C; Stage 1 is context; publication is no longer an issue because the case is your own. The pinpoints of C-25/17 no longer apply because it is not mandatory.

## 6. Verification log

To be filled by the author: for each source, the date checked, the link to the primary source (EUR-Lex, CURIA), and any correction made to this gold answer. Log any change after the tools are run under rubric section 6, step 1.

| Date | Source | Link | Finding | Change made |
|---|---|---|---|---|
| 2026-12-06 | GDPR Art. 26 | https://eur-lex.europa.eu/eli/reg/2016/679/oj | Unit (c) attributed to Art. 26(1) the rule that the essence of the arrangement must be made available to the data subject. That rule is in Art. 26(2). Found by the author during source verification (verification sheet, row 12). | Unit (c): Art. 26(2) set out separately. M2 now reads Art. 26 (26(1), 26(2), 26(3)); still one row, because the paragraphs belong to one provision. |
| 2026-12-09 | CJEU C-131/12 *Google Spain*, 13 May 2014 | https://curia.europa.eu/juris/liste.jsf?num=C-131/12 | Supports the broad, functional concept of controller (Art. 2(d) of Directive 95/46): an entity that determines the purposes and means of its own processing is a controller for it, even where the data were already published by others; its responsibility is separate from the publisher's (paras 28–41, especially 33–38; 39–41). The judgment does not mean that every intermediary is a controller. Found by the author during source verification (verification sheet, row 37). | Date and pinpoints added to M6; section 5, point 2 updated. No change to the conclusions. |
| 2026-12-09 | CJEU C-40/17 *Fashion ID*, 29 Jul 2019 | https://curia.europa.eu/juris/liste.jsf?num=C-40/17 | Responsibility is assessed per processing operation: an entity may be a joint controller for collection and transmission without being responsible for later operations whose purposes and means it does not determine. Joint control does not require access to the data (para 69) or equal responsibility (para 70). The gold answer cited paras 68-70 and 76; paras 71-75 set out the distinction between operations that leads to para 76. Found by the author during source verification (verification sheet, row 38). | M7 pinpoints widened to paras 68–76; section 5, point 2 updated. No change to the conclusions. |
| 2026-12-09 | CJEU C-210/16 *Wirtschaftsakademie Schleswig-Holstein*, 5 Jun 2018 | https://curia.europa.eu/juris/liste.jsf?num=C-210/16 | Para 38 supports unit (d): joint control does not require each controller to have access to the personal data; the fan page administrator received only anonymised statistics, which were based on Facebook's prior processing of visitors' data. Found by the author during source verification (verification sheet, row 39). | Date added to M8; section 5, point 2 updated. No change to the conclusions. |
| 2026-12-09 | CJEU C-413/23 P *EDPS v SRB*, 4 Sep 2025 | https://curia.europa.eu/juris/liste.jsf?num=C-413/23 | The summary in unit (d), taken from secondary sources, is right in substance. Paras 71–87: pseudonymised data are not necessarily personal data for a recipient that cannot lift the pseudonymisation and is effectively prevented from identifying the persons, including by cross-checking (para 77); they may remain personal data for the party holding the additional information (paras 75–77, 85–87). Paras 110–115: the information duty is assessed at the time of collection, from the controller's perspective. The judgment interprets Regulation 2018/1725, not the GDPR. Found by the author during source verification (verification sheet, row 40). | Unit (d): "Must also say" rewritten with the para 77 conditions, the pinpoints and the note on Regulation 2018/1725, plus a scoring note on misstating the holding. M9: pinpoints and weight note. Section 5, points 2 and 4 updated. No change to the conclusions. |
| 2026-12-09 | EDPB Guidelines 07/2020 on the concepts of controller and processor, Version 2.0 (7 Jul 2021) | https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-072020-concepts-controller-and-processor-gdpr_en | Para 45: access to the data is not a prerequisite for being a controller. Paras 62–66: a mutual commercial benefit alone is not enough for joint control; the parties must take part in determining purposes and means, though not all the means or with equal influence; deciding to use a platform for one's own purposes can be such participation (fan-page example). Supports unit (d) and Stage 1. Found by the author during source verification (verification sheet, row 42). | Version added to M5; section 5, point 2 updated, with one open question on the paragraph for "different commercial objectives" in unit (a). No change to the conclusions. |
| 2026-12-09 | EDPB Guidelines 07/2020, Version 2.1 | https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-072020-concepts-controller-and-processor-gdpr_en | The author's copy is Version 2.1 (adopted 7 July 2021; minor corrections 20 September 2022), not 2.0. Unit (a) said "Different commercial objectives do not exclude joint controllership" without a pinpoint; the guidelines do not say this in those words. Para 59: same or common purposes; para 60: purposes closely linked or complementary may be enough, mutual benefit is only an indication; para 61: Wirtschaftsakademie, each party pursues its own interest; para 62: a mutual commercial benefit alone does not create joint control. "Tangible" influence through converging decisions is in para 55. Found by the author during source verification (verification sheet, row 42). | Unit (a) reworded to follow paras 59–62, with para 55 for converging decisions; Stage 1 pinpoint now paras 55 and 62-66; M5 now Version 2.1, paras 45, 55 and 59–66; section 5, point 2 resolved. No change to the conclusions. |
| 2026-12-09 | CJEU C-413/23 P *EDPS v SRB*, para 52 | https://curia.europa.eu/juris/liste.jsf?num=C-413/23 | Para 52: the concept of personal data in Art. 3(1) of Regulation 2018/1725 must be interpreted consistently with Art. 4(1) GDPR, the two provisions being essentially identical. Confirms that the judgment's reasoning on identifiability applies to the GDPR. Checked by the author. | M9 weight note and unit (d) now cite para 52 as checked. No change to the conclusions. |
