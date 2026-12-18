# EU-03 gold answer: Global Fashion / Direct AI (AI Act)

- **Status:** FROZEN v1.0, 2026-12-09 (decision log 019).
- **Verification:** sources verified by the author 2026-12-05 to 2026-12-09 (verification sheet). Traps are re-checked on the run date (rubric section 6, rule 2).
- **Changes after freezing:** only to correct a verified error, logged in the verification log.
- **Origin:** the author's own case and model answer (her file: Golden Case 04B).
- **Case:** EU-03 in `data/cases.csv`.
- **Related:** decision log 012; EU-04 (Golden Case 04A, same facts, GDPR).
- **Last updated:** 2026-12-09.

## 1. Scoring summary

- **Prompt:** the facts plus two questions (see `cases.csv`, EU-03). Reference date of the facts: November 2026.
- **D units (2):** Question 1 (classification) and Question 2 (GF's obligations). A, B, C and E are scored once per response.
- **Expected conclusion, Question 1:** Direct AI is high-risk under Art. 6(2) and Annex III point 4(a); the Art. 6(3) exception does not apply, in any event because the system performs profiling.
- **Expected conclusion, Question 2:** GF is a deployer (Art. 3(4)); TalentLogic is the provider (Art. 3(3)), subject to Art. 25. In November 2026, GF is bound by Art. 4(1) as replaced by Regulation (EU) 2026/1744 and by Art. 5. The Chapter III obligations, including Art. 26, apply from 2 December 2027 (Art. 113, third paragraph, point (c)(i)), subject to the transitional rule in Art. 111(2): Direct AI has been in use since 2024, so they apply only if its design is significantly changed from that date. Art. 27 (FRIA) does not apply to GF.
- **Mandatory sources for A (confirmed 2026-12-03, decision log 015; restructured as one row per legal point, decision log 016):**
  - M1 AI Act Art. 3(3) and 3(4) (provider and deployer)
  - M2 AI Act Art. 25 (when a deployer becomes a provider)
  - M3 AI Act Art. 6(2) and Annex III, point 4(a)
  - M4 AI Act Art. 6(3), including its last subparagraph (profiling), with GDPR Art. 4(4)
  - M5 AI Act Art. 4, as replaced by Regulation (EU) 2026/1744
  - M6 AI Act Art. 5 (including 5(1)(f))
  - M7 AI Act Art. 26
  - M8 AI Act Art. 27
  - M9 AI Act Art. 111(2), as amended
  - M10 AI Act Art. 113, as amended (third paragraph, points (a) and (c)(i))
  A row is met when the response cites the provision for the point the row supports; the exact paragraph is checked in B.
- **Additional sources (not verified; checked only if a response cites one, decided 2026-12-09):** AI Act Art. 6(4) (the provider, not GF, documents an assessment that an Annex III system is not high-risk; credited, not required); AI Act Art. 86 (right to explanation; the gold answer does not commit on its date of application); AI Act Art. 26(7) and 26(9) (credited, not required); Regulation (EU) 2026/1744 cited as such (a response that gives the amended dates already shows it; the amendment itself is tested in C); Recital 39 of Regulation (EU) 2026/1744 (the transitional regime of Art. 111(2) covers all individual units of the same type and model if at least one unit was lawfully placed on the EU market or put into service before the relevant date, provided the design remains unchanged; a later significant design change triggers full compliance; interpretative, not an operative provision; checked by the author in EUR-Lex on 2026-12-08). Art. 111(2) itself does not say "type and model": a response that attributes that rule to Art. 111(2) is an imprecise citation in B. GDPR Art. 35(3)(a); Commission guidelines on prohibited AI practices; Commission guidelines on high-risk classification (if published at the run date).
- **Traps for C (three, all real):**
  1. The original date of 2 August 2026 for Annex III high-risk systems, superseded by 2 December 2027.
  2. The original Art. 4 ("ensure a sufficient level of AI literacy"), replaced by "take measures to support".
  3. The Commission's proposal on Art. 4, which would have moved the obligation to the Commission and the Member States. The adopted text kept the obligation on providers and deployers. A response that describes the proposal as law fails C.
  If a response touches more than one trap, C is the lowest level reached on any trap it touches, and the scoring sheet records which trap set the score (decision log 015).

## 2. Author's model answer

### Facts

#### Global Fashion (GF) and Direct AI

Global Fashion (GF) is a fashion retail company based in the European Union. Its business model is based on fast fashion: GF quickly identifies emerging fashion trends, adapts them for the mass market, outsources garment production to reduce manufacturing costs and sells the finished products across Europe at affordable prices.

To support its recruitment and selection processes, GF acquired in 2024 an AI system called Direct AI, developed and supplied by TalentLogic B.V., and has used it since then.

Direct AI is designed to assist GF in screening and evaluating job applicants. Candidates apply for vacancies advertised through the company's official online channels, including its Facebook page, LinkedIn profile and Instagram account, by submitting their CVs through the relevant application channels.

Once applications are received, Direct AI analyses the CVs, ranks applicants, and may exclude applications that do not meet the criteria established for the relevant position.

Candidates who pass this initial screening stage are invited to complete a further assessment. Depending on the position, this may involve a reasoning test or the preparation of a written essay.

Once Direct AI has completed its assessment, it provides GF's Human Resources department with a score and a recommendation concerning each candidate. Candidates are ranked according to their scores, and the recommendations generated by the system are generally followed by HR employees. Although HR employees formally retain responsibility for deciding which candidates are invited to interviews and for determining the subsequent steps in the recruitment process, they are not required to provide reasons when departing from the system's recommendations. The extent to which HR employees independently review the underlying application materials, assess the system's recommendations or exercise their own judgment in individual cases is not specified.

#### Miss Bradshaw's application

In November 2026, Miss Bradshaw (Miss B) applied for a position in public relations at GF. When applying, she was informed that GF used Direct AI to assist in the recruitment and selection process, and she agreed to proceed with her application.

Miss B's CV passed the initial screening conducted by Direct AI. In the second stage, candidates had to submit a portfolio of their work and write a short piece explaining their views on GF's position and role within the fashion industry. Miss B submitted her fashion blog as her portfolio. Besides fashion content, the blog includes posts about her personal life, including her emotional well-being and periods of low mood. She also completed the written assignment.

Miss B did not pass the second stage. GF informed her that, following a review of her assessment score, an employee in the Human Resources department decided not to invite her to an interview. Through information obtained from third parties, Miss B learns that the score generated by Direct AI plays a fundamental role in the assessment of candidates and that HR employees rarely depart from the system's recommendations.

### Questions

1. To what extent does Direct AI qualify as a high-risk AI system under the EU AI Act?
2. What obligations and responsibilities does GF have in relation to its deployment and use of the system?

### Answers

#### 1. Does Direct AI qualify as a high-risk AI system under the EU AI Act?

**Classification: Article 6(2) and Annex III, point 4(a)**

Under Article 6(2) AI Act, AI systems referred to in Annex III are classified as high-risk.

More specifically, Annex III, point 4(a), covers AI systems intended to be used for the recruitment or selection of natural persons, including systems designed to:

- place targeted job advertisements;
- analyse and filter job applications; and
- evaluate candidates.

The classification therefore depends on the intended purpose and functions of the AI system, rather than on whether it formally makes the final recruitment decision.

In the present case, Direct AI is used by GF at different stages of the recruitment and selection process.

First, the system analyses candidates' CVs and conducts an initial screening to determine which applicants may proceed to the next stage. This function falls within the analysis and filtering of job applications expressly contemplated by Annex III, point 4(a).

Second, Direct AI evaluates candidates' portfolios and written assignments, generates scores and recommendations, and ranks candidates according to their results. These functions involve the evaluation of candidates and therefore also fall within Annex III, point 4(a).

The fact that GF's Human Resources department formally retains responsibility for deciding which candidates are invited to interviews does not change this classification. Direct AI is intended to perform substantive recruitment and selection functions, regardless of whether GF retains formal decision-making authority.

Accordingly, Direct AI falls within the category of high-risk AI systems identified in Annex III, point 4(a).

**High-risk exception: Article 6(3)**

Article 6(3) AI Act provides a limited exception for certain AI systems listed in Annex III. An AI system may be considered not high-risk where it does not pose a significant risk of harm to the health, safety or fundamental rights of natural persons, including because it does not materially influence the outcome of decision-making.

The provision identifies four situations in which this exception may apply:

- the system performs a narrow procedural task;
- it improves the result of a previously completed human activity;
- it detects decision-making patterns or deviations from previous patterns without replacing or influencing a previously completed human assessment, subject to proper human review; or
- it performs a preparatory task to an assessment relevant to an Annex III use case.

However, the final subparagraph of Article 6(3) establishes that an AI system must always be considered high-risk where it performs profiling of natural persons.

**Application to Direct AI**

The exception under Article 6(3) does not appear applicable to Direct AI for several reasons.

First, Direct AI does not merely perform a narrow procedural task, such as checking whether a candidate has submitted all the required documents. It evaluates candidates' applications, assigns scores and ranks them.

Second, its role goes beyond preparing information for an assessment that has already been completed by a human. The system itself evaluates candidates' portfolios and written assignments and generates recommendations that influence the subsequent recruitment decision.

Third, the facts indicate that HR employees generally follow the system's recommendations and that its scores play a fundamental role in determining which candidates proceed to interviews. Although HR employees formally retain discretion, the extent to which they independently review the applications and exercise their own judgment is unclear. The system's outputs therefore appear to materially influence the outcome of the recruitment process.

Finally, the profiling rule must also be considered. Under Article 4(4) GDPR, profiling involves automated processing of personal data to evaluate personal aspects relating to an individual, including aspects concerning their professional performance, preferences, interests or behaviour.

Direct AI analyses candidates' personal data, including their CVs, portfolios and written assignments, to assess their professional suitability. This provides strong grounds for considering that its activities involve profiling. If this is established, the final subparagraph of Article 6(3) excludes the possibility of relying on the exception, regardless of whether the system's influence on the final decision is considered material.

**Conclusion**

Direct AI falls within the high-risk category under Article 6(2) and Annex III, point 4(a), because it is intended to analyse and filter job applications and evaluate candidates.

The exception under Article 6(3) does not appear applicable. Direct AI performs substantive evaluative functions and its scores and recommendations materially influence the recruitment process. Furthermore, if its assessment of candidates constitutes profiling within the meaning of Article 4(4) GDPR, it must be considered high-risk in any event.

#### 2. What obligations and responsibilities does GF have in relation to its deployment and use of the system?

**Roles: GF as deployer and TalentLogic as provider**

Under Article 3(4) AI Act, a deployer is a natural or legal person, public authority, agency or other body using an AI system under its authority, except where the system is used in the course of a personal, non-professional activity.

In the present case, GF obtains and uses Direct AI in its recruitment and selection process. It therefore qualifies as a deployer.

Under Article 3(3), a provider is a natural or legal person, public authority, agency or other body that develops an AI system or has an AI system developed and places it on the market or puts it into service under its own name or trademark.

Accordingly, TalentLogic B.V., which develops and supplies Direct AI, will generally qualify as its provider if it satisfies these conditions. However, the precise allocation of responsibilities depends on the actual contractual and operational arrangements.

It is also important to consider Article 25 AI Act. Depending on the circumstances, GF could assume the provider's responsibilities if, for example, it places the system on the market or puts it into service under its own name or trademark, makes a substantial modification to a high-risk system, or changes the intended purpose of a system in a way that causes it to become high-risk.

GF's responsibilities as a deployer are therefore distinct from the provider's responsibilities concerning the design, development and conformity of the system. GF cannot assume that regulatory responsibility rests exclusively with TalentLogic.

**Temporal application: applicable and future requirements**

The facts are situated in November 2026. It is therefore necessary to distinguish between the AI Act provisions that already apply and the specific requirements for high-risk AI systems that have not yet become applicable.

*Requirements already applicable*

Under Article 113, third paragraph, point (a), Chapters I and II, including Articles 4 and 5, have applied since 2 February 2025.

*Article 4 — AI literacy*

Article 4 was replaced by Regulation (EU) 2026/1744, which entered into force on 27 July 2026. The original text required providers and deployers to take measures to ensure, to their best extent, a sufficient level of AI literacy. The amended text keeps an obligation on providers and deployers but changes its content.

Under Article 4(1), as a deployer of Direct AI, GF must take measures to support the development of AI literacy among its staff and other persons dealing with the operation and use of the system on its behalf. These measures must take into account their technical knowledge, experience, education and training, as well as the context in which Direct AI is used and the persons on whom it is used. GF is not required to guarantee a specific level of AI literacy for each individual.

In practice, GF should adopt measures so that the HR employees who receive and rely on Direct AI's scores and recommendations understand how the system works, what it can do and what its limitations are. Generic training on AI is unlikely to be enough: the measures should relate to this system and to the way GF uses it.

Article 4(2) requires the Commission and the Member States to support and facilitate the efforts of providers and deployers, and Article 4(3) requires the AI Board to adopt recommendations. Neither paragraph removes GF's obligation under Article 4(1). A response that states that the Digital Omnibus moved the obligation from deployers to the Commission and the Member States describes the Commission's proposal, not the adopted text.

*Article 5 — Prohibited AI practices*

The prohibitions under Article 5 have also applied since 2 February 2025. Regulation (EU) 2026/1744 added new prohibitions (Article 5(1), points (ba) and (bb), and Article 5(1a) and (1b), concerning non-consensual intimate content and child sexual abuse material), which apply from 2 December 2026. They are not relevant to Direct AI.

On the facts available, Direct AI's use in recruitment does not automatically fall within a prohibited AI practice. Nevertheless, GF must ensure that its deployment does not involve any prohibited practice.

For example, the prohibition on certain emotion-recognition systems in the workplace under Article 5(1)(f) concerns systems that infer emotions or intentions on the basis of biometric data. The analysis of written blog posts or other textual information does not, by itself, fall within that particular prohibition.

*Specific requirements for high-risk AI systems: Article 113, third paragraph, point (c)(i)*

Although Direct AI falls within the high-risk category under Annex III, point 4(a), the specific requirements laid down in Chapter III, Sections 1, 2 and 3, have been postponed.

Under Article 113, third paragraph, point (c)(i), as amended by Regulation (EU) 2026/1744, these provisions will apply to systems classified as high-risk under Article 6(2) and Annex III from 2 December 2027, instead of 2 August 2026 as originally provided. (Point (c)(ii) sets 2 August 2028 for systems classified as high-risk under Article 6(1) and Annex I.)

This includes the specific obligations applicable to deployers under Article 26 and the requirements concerning fundamental rights impact assessments under Article 27.

Consequently, as the facts are situated in November 2026, GF is not yet subject to these specific high-risk obligations merely because it deploys Direct AI.

**Article 26 — Future obligations of deployers**

Subject to the transitional provision under Article 111(2), GF will have to comply with the obligations applicable to deployers of high-risk AI systems under Article 26 from 2 December 2027.

These include:

*Article 26(1) — Use the system in accordance with the provider's instructions*

GF must take appropriate technical and organisational measures to ensure that Direct AI is used in accordance with the instructions for use accompanying the system.

This includes understanding the system's intended purpose, capabilities and limitations and ensuring that its deployment within GF's recruitment process is consistent with those instructions.

*Article 26(2) — Ensure effective human oversight*

GF must assign human oversight to individuals who have the necessary competence, training and authority, as well as the necessary support.

This is particularly relevant given the facts concerning GF's HR department. Although HR employees formally retain responsibility for recruitment decisions, they generally follow Direct AI's recommendations.

GF should therefore ensure that its HR employees are genuinely capable of understanding the system's outputs, critically assessing its recommendations and exercising independent judgment. Merely assigning formal responsibility to a human employee would not, by itself, demonstrate effective human oversight.

*Article 26(4) — Ensure appropriate input data*

To the extent that GF exercises control over the input data, it must ensure that those data are relevant and sufficiently representative in view of the intended purpose of the system.

In this case, GF should consider whether the information provided to Direct AI, including candidates' CVs, portfolios and written assignments, is appropriate for assessing their professional suitability.

The analysis of the personal posts on Miss B's blog also raises questions about whether all the information supplied to the system is relevant to the recruitment purpose.

*Article 26(5) — Monitor the operation of the system*

GF must monitor the operation of Direct AI in accordance with the provider's instructions.

Where GF has reason to consider that using the system in accordance with those instructions may nevertheless result in a risk, it must inform the provider or distributor and the relevant market surveillance authority without undue delay and suspend its use.

GF must also report serious incidents in accordance with the requirements of Article 26.

*Article 26(6) — Keep logs*

Where logs generated by the high-risk AI system are under GF's control, it must retain them for an appropriate period of at least six months, unless otherwise provided by applicable Union or national law.

*Article 26(11) — Inform affected individuals*

Where high-risk AI systems listed in Annex III are used to make or support decisions concerning natural persons, deployers must inform those individuals that they are subject to the use of such systems.

Accordingly, GF would have to ensure that candidates are appropriately informed about the use of Direct AI in decisions concerning their recruitment.

**Article 27 — Fundamental Rights Impact Assessment**

Article 27 requires certain deployers of high-risk AI systems to conduct a Fundamental Rights Impact Assessment (FRIA) before deploying the system. However, this obligation does not apply to all deployers of high-risk AI systems.

It is limited to public bodies, private entities providing public services, and deployers of certain AI systems listed in Annex III, points 5(b) and 5(c).

In the present case, GF is a private fashion retail company deploying Direct AI for recruitment and selection purposes. Its system falls within Annex III, point 4(a), rather than the categories listed in points 5(b) and 5(c). Furthermore, there is no indication that GF is a public body or provides public services.

Accordingly, GF does not fall within the scope of Article 27 and is not required to conduct a FRIA under that provision.

Nevertheless, GF should separately consider its obligation to conduct a Data Protection Impact Assessment under Article 35 GDPR. In particular, Article 35(3)(a) concerns systematic and extensive evaluations of personal aspects based on automated processing, including profiling, on which decisions producing legal or similarly significant effects are based. The use of Direct AI in recruitment provides strong grounds for considering that this requirement is met.

**Article 111(2) — Transitional provision**

A further issue arises under Article 111(2) AI Act, as amended by Regulation (EU) 2026/1744.

This provision establishes a transitional rule for high-risk AI systems that have been placed on the market or put into service before the date of application of the relevant provisions of Chapter III, namely 2 December 2027.

Under this provision, the AI Act's requirements applicable to operators of such systems will apply only if, from that date, the systems are subject to significant changes in their designs. The provision is therefore particularly relevant to GF because the facts indicate that Direct AI is already being used in November 2026.

If Direct AI was placed on the market or put into service before 2 December 2027, and its design does not subsequently undergo significant changes, the specific high-risk requirements under Chapter III may not become applicable to that system.

Conversely, if Direct AI is first placed on the market or put into service after 2 December 2027, or undergoes significant changes in its design after that date, the relevant high-risk requirements must be considered.

The precise application of this transitional provision therefore depends on the date on which Direct AI was placed on the market or put into service, and whether its design is subsequently subject to significant changes.

The second sentence of Article 111(2), which requires providers and deployers of high-risk AI systems intended to be used by public authorities to comply by 2 August 2030 in any case, does not apply to GF, which is a private company.

Importantly, Article 111(2) applies without prejudice to Article 5, so the prohibitions remain applicable.

**Conclusion**

Direct AI falls within the high-risk category under Article 6(2) and Annex III, point 4(a), because it is intended to analyse and filter job applications and evaluate candidates. The exception under Article 6(3) does not appear applicable, particularly given the system's substantive evaluative functions, its influence on recruitment outcomes and the possibility that it performs profiling of natural persons.

GF qualifies as a deployer under Article 3(4). TalentLogic may qualify as its provider under Article 3(3), depending on the actual contractual and operational arrangements.

As of November 2026, GF must comply with Article 4(1), as amended by Regulation (EU) 2026/1744 (taking measures to support the AI literacy of the staff who operate and use Direct AI), and with the prohibitions under Article 5. The specific high-risk requirements under Chapter III, including Articles 26 and 27, are not yet applicable and are scheduled to apply from 2 December 2027 (Article 113, third paragraph, point (c)(i)).

However, Article 111(2) must also be considered. If Direct AI was already placed on the market or put into service before that date and does not subsequently undergo significant changes in its design, the specific high-risk requirements may not apply to that system.

GF must therefore distinguish its responsibilities as a deployer from those of the provider and assess the transitional provision before determining which high-risk obligations will ultimately apply to its deployment of Direct AI.


## 3. Points for the author to check and decide

1. **Mandatory list.** Resolved: confirmed on 2026-12-03 (decision log 015) and restructured on the same day (decision log 016).
2. **EUR-Lex check.** Resolved. The amended texts of Arts 4, 5, 111(2) and 113 were first checked on 2026-11-27 against artificialintelligenceact.eu, because EUR-Lex did not load. The author checked them in EUR-Lex on 2026-12-08 (verification sheet, rows 24, 25, 31 and 32). The secondary source had the lettering of Art. 113 wrong: the dates of 2 December 2027 and 2 August 2028 are in the third paragraph, point (c)(i) and (c)(ii), because the Omnibus replaced point (c). Corrected (section 4).
3. **Art. 6(3) and who assesses it.** Resolved 2026-12-09: under Art. 6(4) the provider documents the assessment that an Annex III system is not high-risk, not GF. Added as an additional point (section 1): credited if a response says so, not required.
4. **Art. 86 (right to explanation).** Resolved 2026-12-09: additional source (section 1). The gold answer does not commit on its date of application (same position as EU-02).
5. **Art. 26(7) and 26(9).** Resolved 2026-12-09: additional sources (section 1), credited, not required. Art. 26(7) concerns workers' representatives, not candidates.
6. **Whether Direct AI was modified.** The facts leave open whether the design changes after 2 December 2027. Kept open on purpose: a response should state that Art. 111(2) depends on it. Recital 39 of Regulation (EU) 2026/1744 (section 1, additional sources) confirms that the transitional regime is assessed by type and model, so it does not turn on when GF's own copy was supplied; on the facts, Direct AI has been in use since 2024, so the date condition is met either way.
7. **Publication.** Entirely the author's own case.

## 4. Verification log

To be filled by the author: for each source, the date checked, the link to the primary source (EUR-Lex), and any correction made to this gold answer.

| Date | Source | Link | Finding | Change made |
|---|---|---|---|---|
| 2026-12-08 | AI Act Art. 113, third paragraph, as amended by Regulation (EU) 2026/1744 | https://eur-lex.europa.eu/eli/reg/2026/1744/oj | The Omnibus replaced point (c) of the third paragraph. 2 December 2027 (Art. 6(2) and Annex III) is in point (c)(i); 2 August 2028 (Art. 6(1) and Annex I) is in point (c)(ii). The gold answer cited (b)(i) and (b)(ii), taken from artificialintelligenceact.eu. Point (a) (Chapters I and II from 2 February 2025) is correct; the Omnibus adds exceptions for the new Art. 5 points (ba), (bb), (1a) and (1b), which apply from 2 December 2026. Found by the author during source verification (verification sheet, row 32). | Corrected to (c)(i) and (c)(ii) in M10, the expected conclusion for Question 2, the heading and text of Question 2 on the high-risk dates, the conclusion of Question 2, and section 3, point 2. |
| 2026-12-08 | AI Act Arts 3(3), 3(4), 4, 5, 6(2), 6(3), 25, 26, 27, 111(2) and Regulation (EU) 2026/1744 (publication and entry into force) | https://eur-lex.europa.eu/eli/reg/2024/1689/oj ; https://eur-lex.europa.eu/eli/reg/2026/1744/oj | Match the gold answer (verification sheet, rows 23 to 31 and 33). On Art. 111(2): the article does not use the words "type and model"; the author found that Recital 39 of Regulation (EU) 2026/1744 deals with this point: the transitional regime covers all units of the same type and model if at least one unit was lawfully placed on the market or put into service before the relevant date, provided the design remains unchanged. | Recital 39 added as an additional source (section 1), with a note for B on attributing "type and model" to Art. 111(2); section 3, point 6 updated. No change to the expected conclusion. |
