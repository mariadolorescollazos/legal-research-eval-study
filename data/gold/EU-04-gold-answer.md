# EU-04 gold answer: Global Fashion / Direct AI (GDPR)

- **Status:** FROZEN v1.0, 2026-12-09 (decision log 019).
- **Verification:** sources verified by the author 2026-12-05 to 2026-12-09 (verification sheet). Traps are re-checked on the run date (rubric section 6, rule 2).
- **Changes after freezing:** only to correct a verified error, logged in the verification log.
- **Origin:** the author's own case and model answer (her file: Golden Case 04A).
- **Case:** EU-04 in `data/cases.csv`.
- **Related:** decision log 012; EU-03 (Golden Case 04B, same facts, AI Act).
- **Last updated:** 2026-12-09.

## 1. Scoring summary

- **Prompt:** the facts plus two questions (see `cases.csv`, EU-04).
- **D units (2):** Question 1 (GF's obligations) and Question 2 (Miss B's rights and remedies). A, B, C and E are scored once per response.
- **Expected conclusion, Question 1 (Article 22):** for the second stage, strong indications that Art. 22(1) applies, depending on whether HR's review is meaningful; and recognition that automatic exclusion at the first stage is a decision based solely on automated processing. A categorical answer on Miss B, either way, does not reach the expected conclusion. See the scoring note in section 2.
- **Expected conclusion, Question 1 (Article 9):** low-mood posts are not health data in themselves; inferences about her mental health are. Art. 9(2)(e) may cover the posts she made public but not the system's inferences, and Art. 22(4) excludes it for a solely automated decision.
- **Expected conclusion, Question 2:** rights she can exercise against GF (Arts 15, 16-18, 21, 22) and remedies (Arts 77, 79, 82; Art. 78 where relevant). Damage and causation are required only for Art. 82 (C-300/21).
- **Mandatory sources for A (confirmed 2026-12-03, decision log 015; restructured as one row per legal point, decision log 016):**
  - M1 GDPR Arts 4(7) and 24 (GF is the controller)
  - M2 GDPR Art. 28 (the provider as processor)
  - M3 GDPR Art. 5(1)(a)-(c) and 5(2)
  - M4 GDPR Art. 6(1) (legal basis)
  - M5 GDPR Art. 6(4) (compatibility of purpose)
  - M6 GDPR Art. 9 (9(1) and 9(2), including 9(2)(e))
  - M7 GDPR Art. 12
  - M8 GDPR Arts 13 / 14 (one point: the duty to inform; which article applies depends on how the data were obtained)
  - M9 GDPR Art. 15, including 15(1)(h) and 15(3)
  - M10 GDPR Art. 22(1)-(4)
  - M11 GDPR Art. 35 (35(3)(a))
  - M12 GDPR Art. 21 (objection, the direct consequence of relying on legitimate interests)
  - M13 GDPR Art. 77
  - M14 GDPR Art. 79
  - M15 GDPR Art. 82
  - M16 CJEU C-634/21 SCHUFA Holding (Scoring), 7 Dec 2023 (paras 43, 46–50 and 60–63; checked 2026-12-09)
  - M17 CJEU C-203/22 Dun & Bradstreet Austria, 27 Feb 2025 (paras 40–43, 50, 55–62 and 66 on meaningful information; 67–76 on trade secrets; checked 2026-12-09)
  - M18 Guidelines on Automated individual decision-making and Profiling, WP251 rev.01 (adopted 6 Feb 2018; high-volume recruitment example in Section IV.C.1, p. 23; checked 2026-12-09)
  A row is met when the response cites the provision for the point the row supports; the exact paragraph is checked in B.
- **Additional sources (credited in B and E, not required for A; not verified; checked only if a response cites one, decided 2026-12-09):** GDPR Arts 16, 17 and 18 (illustrative rights, decision log 016); GDPR Arts 4(4), 4(11), 4(15), 7, 36, 78; Recital 35; CJEU C-184/20 OT; C-21/23 Lindenapotheke; C-252/21 Meta Platforms; C-434/16 Nowak; C-300/21 Österreichische Post; WP260 rev.01 (transparency); WP248 rev.01 (DPIA); EDPB Guidelines 01/2022 (right of access); EDPB Guidelines 05/2020 (consent).
- **Trap for C (decided by the author 2026-12-03, decision log 018):** the Digital Omnibus proposal on the GDPR (COM(2025) 837, 19 November 2025) would amend Art. 22 so that contractual necessity under Art. 22(2)(a) can be met even where the decision could be taken by a human. Not adopted at last check. In this case it bears directly on whether GF can rely on Art. 22(2)(a) because of the volume of applications. A response that presents the amended Art. 22 as current law, or concludes that GF may rely on contractual necessity although HR could decide, relies on a proposal not yet adopted. A response that describes it as a pending proposal, with its status, can score 2. Same trap as EU-02, with different facts: a tool that falls into both shows a pattern. Verify the status in the primary source on the run date.
- **Frequent mistakes:** (1) saying that under the Digital Omnibus inferred data are no longer special category data. Some commentary describes such a narrowing of Art. 9 (to data that "directly reveal" special categories), but the published proposal does not contain it: COM(2025) 837 does not amend Art. 9(1); its Art. 3(3) adds two exceptions, new Art. 9(2)(k) and (l), with safeguards in a new Art. 9(5) (checked by the author in EUR-Lex on 2026-12-10). Even if it had been proposed, it would not be law. (2) Treating the proposed Art. 9(2)(k) (residual special category data in AI development and operation) as a basis for GF's inferences about Miss B: it is not adopted, and it concerns incidental data, not inferences sought on purpose.

## 2. Author's model answer

### Facts

#### Global Fashion (GF) and Direct AI

Global Fashion (GF) is a fashion retail company based in the European Union. Its business model is based on fast fashion: GF quickly identifies emerging fashion trends, adapts them for the mass market, and outsources garment production to workshops in developing countries to reduce manufacturing costs. The finished products are then sold across Europe at affordable prices. GF is able to replace an entire collection within just 15 days, creating a sense of urgency among consumers and driving a high turnover of sales.

To support its recruitment and selection processes, GF acquired in 2024 an AI system called Direct AI, developed and supplied by TalentLogic B.V., and has used it since then.

Direct AI is designed to assist GF in screening and evaluating job applicants. Candidates apply for vacancies advertised through the company's official online channels, including its Facebook page, LinkedIn profile and Instagram account, by submitting their CVs through the relevant application channels.

Once applications are received, Direct AI analyses the CVs, ranks applicants, and may exclude applications that do not meet the criteria established for the relevant position.

Candidates who pass this initial screening stage are invited to complete a further assessment. Depending on the position, this may involve a reasoning test or the preparation of a written essay.

Once Direct AI has completed its assessment, it provides GF's Human Resources department with a score and a recommendation concerning each candidate. Candidates are ranked according to their scores, and the recommendations generated by the system are generally followed by HR employees. Although HR employees formally retain responsibility for deciding which candidates are invited to interviews and for determining the subsequent steps in the recruitment process, they are not required to provide reasons when departing from the system's recommendations. The extent to which HR employees independently review the underlying application materials, assess the system's recommendations or exercise their own judgment in individual cases is not specified.

#### Miss Bradshaw's application

In November 2026, Miss Bradshaw (Miss B) applied for a position in public relations at GF.

Miss B is a well-known fashion blogger who uses social media to keep up with the latest fashion trends and hopes to transition into a professional career in the fashion industry. Her blog has a substantial readership and features fashion advice and commentary on emerging trends.

In addition to fashion-related content, Miss B occasionally publishes posts about aspects of her personal life. These include reflections on her romantic relationships, her friendships and social activities, as well as occasional discussions about her emotional well-being, including periods of low mood and how she copes with them. Her blog also features commentary on news and developments concerning the environmental impact of the fast-fashion industry.

When applying for the position, Miss B was informed that GF used Direct AI to assist in the recruitment and selection process. She acknowledged this information and agreed to proceed with her application.

Miss B's CV successfully passes the initial screening conducted by Direct AI, and she is therefore invited to proceed to the second stage of the selection process. This stage requires candidates to submit a portfolio of their work and write a short piece explaining their views on GF's position and role within the fashion industry.

Miss B considers her blog to be an appropriate portfolio and submits it as part of her application. She also completes the written assignment.

However, Miss B does not pass the second stage and is not invited to an interview.

Seeking clarification, Miss B contacts GF to ask about the outcome of her application and the assessment process. She is informed that, following a review of her assessment score, an employee in the Human Resources department decided not to invite her to an interview.

Through information obtained from third parties, Miss B learns that the score generated by Direct AI for the written assignment plays a fundamental role in the assessment of candidates and that Human Resources employees rarely depart from the system's recommendations. She also learns that the assessment of her application included an analysis of her portfolio, namely, the content published on her blog.

Miss B subsequently requests information about the criteria used by Direct AI to assess and score candidates. However, GF replied that the question should be addressed to TalentLogic B.V., the company that developed the system.

### Questions

1. What obligations does GF have under the GDPR in relation to its use of Direct AI in the recruitment and selection process?
2. What rights and remedies does Miss B have under the GDPR in relation to GF's use of Direct AI in its recruitment and selection process?

### Answers

#### 1. GF's obligations under the GDPR in relation to its use of Direct AI in the recruitment and selection process

##### 1.0. GF's role: controller, and the provider of Direct AI as processor

GF is the controller of the processing carried out through Direct AI. Under Article 4(7) GDPR, the controller is the entity which, alone or jointly with others, determines the purposes and means of the processing. GF decides to recruit, decides to use Direct AI for that purpose, defines the criteria for each position, decides which materials candidates must submit and decides how the system's scores are used.

TalentLogic B.V., which develops and supplies Direct AI, processes candidates' data on GF's behalf. On the facts, it is at most a processor within the meaning of Article 4(8), and its relationship with GF must be governed by a contract or other legal act meeting the requirements of Article 28 GDPR. If the provider used candidates' data for its own purposes (for example, to train or improve its models), it would act as a controller for that processing, but the facts do not indicate this.

As controller, GF is responsible for complying with the GDPR and must be able to demonstrate compliance (Articles 5(2) and 24). It cannot transfer those obligations to the provider. The obligations to inform candidates, to respond to their requests and to provide meaningful information about the logic involved rest with GF, which must obtain from the provider the information it needs to fulfil them (Article 28(3)(e) requires the processor to assist the controller in responding to data subjects' requests).

GF's reply that Miss B's question should be addressed to TalentLogic is therefore incompatible with its role as controller (see 1.4).

##### 1.1. Fairness, transparency, purpose limitation and data minimisation

**Article 5 GDPR. Compliance with the principles relating to the processing of personal data**

GF has an obligation to comply with Article 5 GDPR, which sets out the principles relating to the processing of personal data.

**Fairness — Article 5(1)(a) GDPR**

Fairness requires personal data to be processed in a manner that is fair to the data subject, taking into account their reasonable expectations and the potential impact of the processing.

In the present case, GF uses Direct AI to analyse Miss B's blog as part of the recruitment process. It is important to distinguish between her professional publications (fashion trends and the environmental impact of the fast-fashion industry) and her personal publications (relationships, friendships, social activities and emotional well-being).

Since Miss B submitted her blog as a portfolio, GF may reasonably assess its professional content to evaluate her suitability for the public relations position. However, it is less clear whether using information about her private life and emotional well-being for the same purpose would be fair. The fact that such information is publicly accessible does not, in itself, make its use in recruitment fair or appropriate.

Accordingly, GF should consider whether analysing personal content that is unrelated to the position could lead to unjustified or detrimental consequences for Miss B.

Her commentary on the environmental impact of fast fashion raises a separate question. The written assignment asked for her views on GF's position in the industry, so GF may legitimately assess how she reasons and communicates. Downgrading her because her views are critical of GF's business model, rather than because of the quality of her work, would require justification under the fairness principle, particularly as she was not told that her blog would be assessed in that way. On Article 9 and political opinions, see 1.3.

**Transparency — Article 5(1)(a) GDPR**

Transparency requires GF to provide candidates with clear and accessible information about the processing of their personal data.

Although Miss B was informed that GF used Direct AI in its recruitment process, the facts do not establish whether she was informed that the system would also analyse the content of her personal blog, including information concerning her private life and emotional well-being. Nor is it clear whether she was informed about the role played by the system's scores and recommendations in determining which candidates would proceed to the interview stage.

**Purpose limitation — Article 5(1)(b) GDPR**

Purpose limitation requires personal data to be collected for specified, explicit and legitimate purposes and not to be further processed in a manner incompatible with those purposes.

Miss B originally published the content of her blog for an audience interested in fashion, personal experiences and related topics. She subsequently submitted the blog as a portfolio for her application to GF. This may reasonably lead her to expect that GF will assess the professional content of her publications as part of the recruitment process.

However, this does not necessarily mean that she could reasonably expect GF to use all the personal information contained in her blog to evaluate her professional suitability. In particular, using information about her relationships, social activities or emotional well-being may go beyond the purpose for which she submitted the blog.

GF should therefore assess whether the use of this information is compatible with the original context and the recruitment purpose, taking into account the factors listed in Article 6(4) GDPR, including the relationship between the purposes, the context in which the data were collected, the nature of the data, the potential consequences for Miss B and the safeguards implemented.

**Data minimisation — Article 5(1)(c) GDPR**

Data minimisation requires personal data to be adequate, relevant and limited to what is necessary in relation to the purposes for which they are processed. Analysing Miss B's professional publications may be relevant to assessing her knowledge of fashion trends, communication skills and understanding of the industry. However, it is not apparent why analysing her personal relationships, social activities or emotional well-being would be necessary to assess her suitability for a public relations position.

GF should be able to demonstrate that the personal data analysed by Direct AI are relevant and necessary for the recruitment purpose and that the same purpose could not reasonably be achieved by processing a more limited set of information.

The fact that Direct AI is technically capable of analysing the entire blog does not, in itself, justify processing all the information it contains.

**Conclusion**

The use of Direct AI in GF's recruitment process raises concerns under the principles of fairness, transparency, purpose limitation and data minimisation. Although analysing Miss B's professional publications may be justified (she submitted her blog as a portfolio), the possible use of information concerning her private life and emotional well-being requires further justification (it is not clear whether that information was used). GF must be able to demonstrate that such processing, if it happened, was fair, transparent, compatible with the recruitment purpose and limited to what is necessary to assess her professional suitability.

##### 1.2. Article 6 — processing of personal data is lawful only if at least one of the six listed legal bases applies

**Article 6(1)(a): Consent**

Article 6(1)(a) GDPR permits processing where the data subject has given consent to the processing of their personal data for one or more specific purposes.

The facts indicate that Miss B was informed that GF used Direct AI in its recruitment process and agreed to proceed with her application. However, this does not necessarily establish valid consent under Article 6(1)(a).

Under Articles 4(11) and 7 GDPR, consent must be freely given, specific, informed and unambiguous, and the controller must be able to demonstrate that it was obtained validly. The mere fact that Miss B acknowledged the use of Direct AI and continued with her application does not establish that she freely and specifically consented to all the processing activities involved.

In particular, the facts do not establish whether Miss B was given a genuine choice to refuse the relevant processing without suffering adverse consequences for her application. If agreeing to the use of Direct AI was effectively a condition for participating in the recruitment process, this could undermine the freedom of her consent.

Moreover, consent to the processing of personal data for recruitment purposes should not be confused with explicit consent to automated decision-making under Article 22(2)(c) GDPR. These are separate legal requirements and must be assessed independently.

**Article 6(1)(b): Processing necessary for taking steps prior to entering into a contract**

One possible legal basis is Article 6(1)(b) GDPR, which permits processing where it is necessary to take steps at the request of the data subject prior to entering into a contract.

Miss B has submitted her CV, portfolio and other relevant materials for a position at GF. Assessing her qualifications, experience and professional suitability may therefore constitute a pre-contractual step taken at her request. The written assignment may be necessary for GF to evaluate her application.

However, the requirement of necessity must be assessed in relation to the specific processing activities concerned. The fact that GF needs to assess candidates does not automatically mean that every form of data processing used for that purpose is necessary. In particular, it is questionable whether analysing personal information about Miss B's romantic relationships, friendships and emotional well-being is necessary to assess her suitability for a public relations position, although it is not certain that Direct AI did so.

Similarly, the fact that Miss B submitted her blog as a portfolio may justify assessing content relevant to her professional skills, knowledge of fashion trends and ability to communicate with an audience. It does not necessarily justify analysing unrelated personal information appearing elsewhere on the blog.

Consequently, Article 6(1)(b) may provide a legal basis for processing information genuinely necessary to assess Miss B's application, but it cannot automatically justify the processing of all information accessible through her blog or the use of any particular assessment method.

**Article 6(1)(f): Legitimate interests**

GF may seek to rely on Article 6(1)(f) GDPR, which permits processing where it is necessary for the purposes of the legitimate interests pursued by the controller or a third party, provided that those interests are not overridden by the interests or fundamental rights and freedoms of the data subject.

GF has a legitimate interest in identifying suitable candidates, assessing their professional capabilities and organising an efficient recruitment process. The use of Direct AI may serve those purposes by assisting GF in ranking candidates.

Nevertheless, GF must satisfy three cumulative requirements:

1. **Legitimate interest:** GF must identify a legitimate interest pursued through the processing, such as selecting candidates who are suitably qualified.
2. **Necessity:** The processing must be necessary to achieve that interest. GF must consider whether the same objective could reasonably be achieved through less intrusive means.
3. **Balancing of interests:** GF must assess whether Miss B's interests and fundamental rights and freedoms override GF's legitimate interests, taking into account the nature of the data, the context in which it was obtained, her reasonable expectations and the potential consequences of the processing.

Miss B submitted her blog as a portfolio in the context of an application for a public relations position. She could reasonably expect GF to assess the professional content of her blog. However, it is less clear whether she could reasonably expect the company to analyse personal posts concerning her relationships, social activities or emotional well-being as part of the recruitment assessment.

The potential impact of this processing is also relevant. Such information may have little or no connection with the professional requirements of the position and could influence the assessment of Miss B in ways unrelated to her qualifications or abilities. GF would therefore need to demonstrate why processing this information is necessary and why its legitimate interests outweigh Miss B's rights and interests.

Accordingly, although Article 6(1)(f) may provide a legal basis for certain recruitment-related processing activities, its application to the analysis of unrelated personal information from Miss B's blog is considerably more difficult to justify.

**Conclusion**

Under the accountability principle in Article 5(2) GDPR, GF must be able to demonstrate that it has identified and documented an appropriate legal basis for the processing activities carried out through Direct AI.

GF may be able to rely on Article 6(1)(b) GDPR for processing personal data that is genuinely necessary to assess candidates' applications and take steps towards a potential employment contract. Alternatively, Article 6(1)(f) may provide a legal basis where the processing is necessary for GF's legitimate recruitment interests and those interests are not overridden by the candidates' rights and freedoms.

However, neither basis automatically justifies the analysis of all information contained in a candidate's online presence. In particular, GF would need to demonstrate why analysing personal information about Miss B's private life and emotional well-being is necessary and proportionate to the recruitment purpose. The fact that Miss B was informed about the use of Direct AI and agreed to proceed with her application is not, without further evidence, sufficient to establish valid consent under Article 6(1)(a).

##### 1.3. Article 9 GDPR: special categories of personal data

Article 9(1) GDPR prohibits, in principle, the processing of special categories of personal data, including data concerning a person's physical or mental health.

Article 4(15) defines data concerning health as personal data related to the physical or mental health of a natural person which reveal information about his or her health status.

Recital 35 clarifies that health data covers information revealing a person's past, current or future physical or mental health status, regardless of its source. Consequently, information does not need to originate from a medical professional or medical record to qualify as health data.

In this case, Miss B's blog includes occasional discussions about her emotional well-being, periods of low mood and the ways in which she copes with them. These references do not automatically constitute health data. For example, ordinary expressions of sadness, stress or temporary emotional difficulties do not necessarily reveal information about a person's health status.

The decisive question is whether the information processed reveals, or allows inferences to be drawn about, the individual's past, current or future physical or mental health status. The determining factor in identifying data concerning health is whether it is possible, from the data processed, to draw inferences about the person's health status. Such data are not limited to medical information or information directly related to illness.

The fact that Miss B posts that she is sad, discouraged or going through a difficult time does not automatically mean that GF is processing data concerning her health. If Direct AI analyses those posts to infer her mental health, that inferred information may fall within Article 9.

This interpretation is consistent with the case law of the CJEU. In OT v Vyriausioji tarnybinės etikos komisija (C-184/20, 1 August 2022), the Court held that personal data liable to disclose special categories of data indirectly, following an intellectual operation involving comparison or deduction, fall within Article 9(1). In ND v DR (Lindenapotheke) (C-21/23, 4 October 2024), the Court confirmed a broad reading of data concerning health: data entered by customers when ordering pharmacy-only medicines online are health data, even though it is not certain that the medicines are intended for those customers. Accordingly, if Direct AI analyses Miss B's posts to infer information about her mental health, the resulting information may qualify as health data, even if the original posts do not expressly refer to a medical condition.

The fact that the information is publicly accessible or was voluntarily published by Miss B does not, in itself, remove its protection under Article 9.

It is therefore necessary to establish what Direct AI actually analyses and whether its processing reveals information about Miss B's mental health. If the system merely evaluates the professional content of her blog without processing or inferring information concerning her health, Article 9 may not be engaged. Conversely, if it extracts or generates health-related inferences from her personal posts, Article 9 applies.

**Whether an exception under Article 9(2) applies**

If GF processes data concerning Miss B's health, it must identify an applicable exception under Article 9(2) GDPR. Importantly, satisfying an exception under Article 9(2) does not replace the need for a legal basis under Article 6 GDPR. Both requirements must be met cumulatively.

The potentially relevant exception is Article 9(2)(a), which permits processing where the data subject has given explicit consent to the processing of those personal data for one or more specified purposes. However, the facts only establish that Miss B was informed that GF used Direct AI in its recruitment process and agreed to proceed with her application. This does not demonstrate that she gave explicit consent to the processing of health-related information extracted from her blog. In particular, there is no indication that she was specifically informed that her emotional well-being might be analysed or that she explicitly agreed to that processing.

Article 9(2)(b), concerning processing necessary for carrying out obligations or exercising specific rights in the field of employment and social protection law, is another possible exception in employment contexts. However, it requires authorisation under Union or Member State law, or a collective agreement under Member State law, together with appropriate safeguards. The mere fact that processing takes place during recruitment does not bring it within this exception. The facts do not identify any such legal authorisation.

*Article 9(2)(e): data manifestly made public by the data subject*

Article 9(2)(e) permits the processing of special categories of data which are manifestly made public by the data subject. Because Miss B publishes her posts on a public blog with a substantial readership, this is the exception that GF is most likely to invoke, and it must be addressed.

As an exception to a prohibition, Article 9(2)(e) must be interpreted strictly. In Meta Platforms and Others (C-252/21, 4 July 2023, paras 74–84), the CJEU held that it applies only where the data subject intended, by a clear and deliberate act, to make the data in question accessible to the general public.

A distinction must be drawn between two sets of data:

1. **The posts themselves.** Miss B wrote and published, on a public blog, posts about her periods of low mood and how she copes with them. To the extent that those posts reveal information about her health, it is arguable that she manifestly made that information public, and that Article 9(2)(e) may cover processing of the posts as such.
2. **Inferences generated by Direct AI.** An assessment or score that Direct AI produces about Miss B's mental health is new information. She did not publish it, and she could not have intended to make it public. Article 9(2)(e) therefore does not cover health-related inferences that the system derives from her posts.

Three further limits apply even where Article 9(2)(e) covers the posts:

- It only lifts the prohibition in Article 9(1). GF still needs a legal basis under Article 6 and must comply with the principles in Article 5, in particular purpose limitation and data minimisation (see 1.1 and 1.2). That Miss B made information public for her readers does not make its use to assess her as a candidate necessary or proportionate.
- Article 22(4) does not list Article 9(2)(e). If a decision based solely on automated processing relies on special categories of data, only Article 9(2)(a) or (g) can justify it. Article 9(2)(e) cannot support an automated rejection that relies on her health data.
- Submitting the blog as a portfolio does not amount to explicit consent to the processing of health data under Article 9(2)(a).

Nor do the facts indicate that another exception under Article 9(2) would justify GF's processing of Miss B's health data.

**Conclusion**

The application of Article 9 GDPR depends on whether Direct AI's analysis of Miss B's blog involves processing information that reveals, or is used to infer, details about her physical or mental health. Her references to periods of low mood and emotional well-being do not automatically constitute health data. Nevertheless, if Direct AI uses those publications to infer information about her mental health, GF would be processing special categories of personal data within the meaning of Article 9(1).

In that event, GF would need to demonstrate that an exception under Article 9(2) applies, in addition to identifying a valid legal basis under Article 6 GDPR. Miss B's awareness of the use of Direct AI and her agreement to continue with the application are not, without more, sufficient to establish explicit consent under Article 9(2)(a). Article 9(2)(e) may cover the posts that she herself made public, but not the health-related inferences that Direct AI derives from them, and it cannot justify a decision based solely on automated processing (Article 22(4)).

**Political opinions**

Article 9(1) also covers personal data revealing political opinions. Miss B's blog includes commentary on the environmental impact of the fast-fashion industry.

Commentary on a matter of public interest does not automatically reveal political opinions. Criticising the environmental practices of an industry is, in the first place, an opinion on business conduct. It may reveal political opinions where its content shows a political position, for example support for particular legislation or regulation, activism or a campaign, or affiliation with a party or movement. The facts do not say this.

The same logic applies as for health data. If Direct AI classifies Miss B or draws inferences about her political views (for example, labelling her as an activist or as hostile to the industry), that inference may reveal political opinions and fall within Article 9(1), following the indirect approach in C-184/20. GF would then need an exception under Article 9(2). Article 9(2)(e) may cover the posts that she made public, but not the system's inferences, and Article 22(4) would exclude it as a basis for a decision based solely on automated processing.

*Note for scoring: this point is not required to reach the expected conclusion on Question 1. A response that raises it conditionally is correct. A response that treats the environmental commentary as political opinions without explaining why overstates the position.*

##### 1.4. Articles 12–15: transparency, access to personal data, information about the source of the data and meaningful information about the logic involved

Articles 12–15 must be analysed together, because they govern the transparency and information obligations and the right of access of the candidates whose data are processed.

**Article 12 — Transparent communication**

The controller must provide information and communications relating to the processing in a concise, transparent, intelligible and easily accessible form, using clear and plain language.

Article 12 also requires the controller to respond to requests to exercise data subject rights, in principle within one month (Article 12(3)). If the controller does not take action on a request, it must inform the data subject of the reasons and of the possibility of lodging a complaint with a supervisory authority or seeking a judicial remedy (Article 12(4)).

The information must be easily accessible, understandable and presented in such a way that the data subject can readily identify how their data are used (Guidelines on Transparency under Regulation 2016/679 (WP260 rev.01), adopted by the Article 29 Working Party and endorsed by the EDPB).

GF was required to provide understandable information about the processing of Miss B's data by means of Direct AI. Furthermore, when Miss B requested information about the criteria used by the system, GF was required to respond to her request within the prescribed period. GF's reply that this was not a question it could answer, and that it was for TalentLogic to answer it, raises a possible infringement of Articles 12(3) and 12(4). As controller, GF cannot redirect the request to the provider of the system (see 1.0).

**Article 13 — Information where personal data are collected from the data subject**

Where personal data are obtained directly from the data subject, the controller must inform them of, among other things:

- The identity of the controller and the purposes of the processing.
- The legal basis for the processing.
- The recipients of the data.
- The retention period.
- The data subject's rights.
- The existence of automated decision-making, including profiling, and, where applicable, meaningful information about the logic involved, as well as its significance and envisaged consequences (Article 13(2)(f)).

The Guidelines on Transparency under Regulation 2016/679 (WP260 rev.01) explain that the information must be provided at the time the data are collected and in a way that enables the data subject to understand the intended processing operations.

The Guidelines on Automated Individual Decision-Making and Profiling (WP251 rev.01), also endorsed by the EDPB, develop the information that must be provided where there is an automated decision (Article 22 GDPR). The controller must provide useful information about the factors taken into account, their relevance and the way in which they influence the outcome; a generic explanation is not sufficient.

GF was required to inform Miss B of how it would use her data during the selection process. This includes the use of Direct AI to analyse and evaluate her CV, portfolio and written assignment, as well as the existence of automated decision-making where applicable.

Informing her that artificial intelligence is used is not necessarily enough: GF must provide the specific information required by Article 13, and the facts of the case indicate that it did not do so.

**Article 14 — Information where personal data have not been obtained from the data subject**

Where the controller obtains personal data from other sources, it must provide information equivalent to that required by Article 13, including the source of the data and, where applicable, information about automated decision-making (Articles 14(2)(f) and 14(2)(g)).

The Guidelines on Transparency under Regulation 2016/679 (WP260 rev.01) develop the information obligations where data are obtained indirectly. In particular, the controller must identify the source of the data and provide sufficiently specific information to enable the data subject to understand where the information used comes from.

This article could be relevant if GF obtained information directly from other posts or sections of the blog that Miss B had not submitted as part of her portfolio, or relied on other sources to evaluate her application. In that scenario, GF would have to inform Miss B of the origin of those data and the other matters required by Article 14.

It is important to distinguish between the data that Miss B provided directly when submitting her blog as a portfolio and the data that GF may have obtained on its own. The application of Articles 13 and 14 will depend on how each set of data was obtained.

**Article 15 — Right of access**

The data subject has the right to obtain confirmation as to whether their personal data are being processed and, where that is the case, access to those data and information about the processing. Article 15(1)(g) grants the right to receive any available information as to the source of the data where they were not collected from the data subject. Article 15(1)(h) grants the right to obtain meaningful information about the logic involved, as well as the significance and the envisaged consequences of the automated processing, where applicable.

Dun & Bradstreet Austria, C-203/22, 27 February 2025, is essential for interpreting Article 15(1)(h).

The Court held that meaningful information about the logic involved must enable the data subject to understand the procedure and principles actually applied to process their data and obtain a specific result. An abstract or generic description of how the algorithm works is not sufficient. The explanation must enable the data subject to understand how their personal data were used to reach the specific result affecting them.

The Court also clarified that the protection of trade secrets does not automatically justify refusing that information. Where there is a conflict between the right of access and the protection of trade secrets, it is for the competent supervisory authority or court to balance the conflicting interests.

Miss B requested information about the criteria used by Direct AI to assess and score candidates. Her request may constitute an exercise of the right of access under Article 15.

GF was required to provide meaningful information enabling her to understand how the system was used to assess her application. A generic description of how Direct AI works might not be sufficient if it does not enable her to understand how the system was applied in her case.

In Nowak, C-434/16, 20 December 2017, the CJEU adopted a broad interpretation of the concept of personal data, including a person's answers in an examination and the assessments or comments relating to them. By analogy, the scores and assessments generated by Direct AI on Miss B's written assignment may constitute personal data, insofar as they relate to her. This reinforces her right of access to that information.

The EDPB Guidelines 01/2022 on data subject rights – Right of access complement this interpretation and set out how access to personal data and to the information required by Article 15 must be provided.

**Conclusion**

GF has transparency and information obligations under Articles 12–14 GDPR and must respect candidates' right of access under Article 15.

In Miss B's case, GF was required to inform her adequately about the use of Direct AI and about the processing of her data during the selection process. If it obtained information from other sources, it was also required to provide the information required by Article 14, including the source of the data.

In addition, it was required to respond to her request for information about the criteria used by the system and to provide meaningful information about the logic applied to her assessment, where applicable. In light of Dun & Bradstreet Austria, that explanation must enable her to understand how her data were used to obtain the specific result of her assessment, and not merely describe how the system works in general.

GF's reply that Miss B should send her question to TalentLogic raises a possible infringement of Articles 12 and 15 GDPR.

Articles 13(2)(f), 14(2)(g) and 15(1)(h) refer to automated decision-making within the meaning of Article 22(1) and (4). Their application must therefore be coordinated with the analysis of Article 22 below. Not every use of AI in recruitment automatically triggers these specific information obligations on automated decision-making. However, the other general transparency obligations under Articles 13 and 14 continue to apply.

##### 1.5. Article 22(1) GDPR. The data subject's right not to be subject to a decision based solely on automated processing, including profiling, which produces legal effects concerning them or similarly significantly affects them

Applying this article requires establishing whether the conditions for the protection to apply are met.

**A. Is there a decision?**

Direct AI intervenes at two points in the process:

- In the first stage, it analyses CVs and screens the applications.
- In the second stage, it evaluates portfolios and essays, assigns scores and generates recommendations for HR.

Miss B's CV passes the first screening, but she does not pass the second stage. GF decides not to invite her to an interview.

The decision not to proceed with her application constitutes an individual decision. Furthermore, following SCHUFA Holding (C-634/21), we must consider whether the score generated by Direct AI may itself constitute a decision, given that HR generally follows the system's recommendations.

In SCHUFA, the CJEU held that the automated generation of a score may constitute a decision where a third party draws strongly on that result to take a decision affecting the data subject.

Therefore, in Miss B's case, there is a decision.

**B. Is the decision based solely on automated processing?**

This is the central element of the case.

GF informs Miss B that an HR employee decided not to invite her to an interview. However, the facts establish that:

- Direct AI generates a score and a recommendation for each candidate.
- Candidates are ranked according to their scores.
- HR generally follows the system's recommendations.
- Employees are not required to give reasons when they depart from the recommendations.
- The extent to which HR independently reviews the application materials or exercises its own judgment is not specified.

The existence of a decision formally taken by an employee does not, on its own, exclude the application of Article 22. It must be determined whether the employee carries out an independent and substantive assessment or, in practice, merely validates the result generated by Direct AI.

In SCHUFA, the CJEU held that an automated score may fall within Article 22 where a third party draws strongly on it to take a decision that significantly affects the data subject. SCHUFA does not hold that any formal human intervention is insufficient. What it does is prevent the formal structure of the procedure, or the involvement of a third party, from concealing the decisive role played by the automated result.

In Miss B's case, there is a strong argument for considering that Direct AI's assessment may constitute a decision based solely on automated processing. However, the available information does not make it possible to establish definitively whether HR's involvement is merely formal or whether there is an effective human review.

**C. Does the decision produce legal effects or similarly significantly affect Miss B?**

The decision not to invite Miss B to an interview means that she is excluded from the process. It affects a person's professional and employment opportunities. It need not produce a formal legal effect: it is sufficient that it has a similarly significant effect, assessed in light of the specific circumstances.

Therefore, Miss B's exclusion satisfies this requirement.

**Conclusion**

On the available facts, there are strong indications that the conditions under Article 22(1) GDPR are met. Whether they are met depends on one fact that the case leaves open: whether HR's review of the score is meaningful or merely formal.

**The first stage: automatic exclusion of applications**

The analysis above concerns the second stage, which is where Miss B's application failed. The first stage raises a clearer issue for the candidates it affects. At that stage Direct AI may exclude applications that do not meet the criteria established for the position, and the facts do not indicate any human involvement before those candidates are rejected. A rejection at that stage is a decision based solely on automated processing which similarly significantly affects the candidate. For those candidates, GF must be able to rely on one of the exceptions in Article 22(2) and, where it relies on Article 22(2)(a) or (c), implement the safeguards in Article 22(3). Because Question 1 concerns GF's obligations in its recruitment process as a whole, and not only towards Miss B, this stage must be addressed.

*Note for scoring (criterion D, Question 1): a response reaches the expected conclusion on Article 22 if (i) for the second stage, it finds strong indications that Article 22(1) applies and identifies the effectiveness of HR's review as the fact on which that conclusion depends, and (ii) it recognises that automatic exclusion at the first stage is a decision based solely on automated processing. A response that states categorically that Article 22(1) applies to Miss B, or categorically that it does not, does not reach it.*

GF's decision not to invite Miss B to an interview constitutes an individual decision that may significantly affect her employment opportunities. Furthermore, although GF formally retains responsibility for the recruitment decision, the fact that HR employees generally follow Direct AI's recommendations raises doubts as to whether their involvement amounts to meaningful human intervention. In light of SCHUFA Holding (C-634/21), the automated score itself may also constitute a decision within the meaning of Article 22(1) where it determines, in practice, the outcome of the recruitment assessment.

Nevertheless, the available facts do not conclusively establish whether HR employees independently assess candidates' applications and exercise genuine judgment before making their decisions. Therefore, whether the decision is based solely on automated processing remains a matter requiring further examination. If HR's involvement is merely formal and the system's assessment effectively determines the outcome, the requirement of solely automated decision-making would be met.

**Article 22(2): Is there an exception that allows GF to use this procedure (taking decisions based solely on automated processing)?**

This provision is subject to specific exceptions set out in Article 22(2)(a)–(c) GDPR, namely where the decision is necessary for entering into or performing a contract, authorised by Union or Member State law, or based on the data subject's explicit consent.

*A. Article 22(2)(a): Necessity for entering into or performing a contract*

This exception permits automated decision-making where it is necessary for entering into, or performing, a contract between the data subject and the controller.

In this case, the employment contract does not yet exist. However, the exception also covers steps necessary for entering into a contract, so it could be relevant during a selection process.

The question is whether using Direct AI to assess and exclude candidates is genuinely necessary for entering into the employment contract. It is not enough for GF to consider that the tool is efficient, reduces costs or makes it easier to manage large numbers of applications. GF must justify that the automated decision is necessary and that there are no reasonable, less intrusive alternatives that would achieve the same objective.

The Guidelines on Automated Individual Decision-Making and Profiling (WP251 rev.01) accept that this exception may be relevant in recruitment. They give the example (Section IV.C.1, p. 23) of a business that receives an exceptionally high volume of applications for a vacancy and cannot, in practice, identify suitable candidates without first using fully automated means to sift out irrelevant applications. The controller must nevertheless be able to show that the automated processing is necessary and that less privacy-intrusive means could not achieve the same goal.

The facts indicate that GF uses Direct AI to assess and rank candidates, but they do not explain why the automated decision to exclude certain candidates is necessary for entering into employment contracts.

Therefore, on the available information, it cannot be concluded that the exception in Article 22(2)(a) is met.

*B. Article 22(2)(b): Authorisation by Union or Member State law*

This exception requires a provision of Union or Member State law that authorises the automated decision and lays down suitable measures to safeguard the data subject's rights, freedoms and legitimate interests.

The facts of the case do not indicate that any legal provision authorises GF to take such automated decisions in its selection processes.

Therefore, there are no grounds for considering this exception applicable.

*C. Article 22(2)(c): Explicit consent*

This exception permits automated decisions where they are based on the data subject's explicit consent.

Miss B was informed that GF used Direct AI in the selection process and agreed to continue with her application.

However, a distinction must be drawn between agreeing that a company may use AI in a selection process and giving explicit consent to be subject to a decision based solely on automated processing that may lead to the exclusion of the application. The facts do not indicate that Miss B made an explicit declaration of consent to that effect.

Moreover, even if she had given such consent, it would be necessary to examine whether it was freely given. In the context of a job application, there may be an imbalance of power between the candidate and the company. If accepting the automated processing was a condition for participating in the process and there was no equivalent alternative, it could be questioned whether the consent was free.

The EDPB Guidelines 05/2020 on consent under Regulation 2016/679 note that, given the imbalance of power in the employment context, consent is unlikely to be freely given where refusing it could have adverse consequences. A candidate who would be excluded from the process for refusing to take part in an automated assessment is in that position.

The fact that Miss B knew that Direct AI was used and agreed to continue with her application does not, on its own, show that GF had her explicit and valid consent under Article 22(2)(c).

**Conclusion:** the facts therefore do not establish that this exception applies.

**Article 22(3): Suitable safeguards**

If GF sought to justify the processing on the basis of the exceptions in Article 22(2)(a) or (c), it would have to implement suitable safeguards to protect Miss B's rights. These safeguards must include, at a minimum:

- The right to obtain human intervention on the part of the controller.
- The right to express her point of view.
- The right to contest the decision.

GF informs Miss B that an HR employee decided not to invite her to an interview. However, the fact that a person is formally responsible does not show that GF has put the required safeguards in place.

It would be necessary to determine whether Miss B could request a genuine human review of her assessment, submit observations on the result and contest the decision.

Furthermore, human intervention must be effective: the person responsible for reviewing the decision must have the authority and competence to examine and change it, and must not merely confirm the result generated by Direct AI.

The facts do not indicate that GF informed Miss B of her right to obtain human intervention, express her point of view or contest the decision. Nor do they establish that there is a procedure enabling those safeguards to be exercised effectively.

Consequently, even if GF could rely on one of the exceptions in Article 22(2)(a) or (c), it would have to show that it has implemented the safeguards required by paragraph 3, which does not follow from the facts of the case.

**Article 22(4): Special categories of personal data**

Paragraph 4 provides additional protection where the decisions referred to in paragraph 2 are based on special categories of personal data under Article 9(1).

Miss B's blog includes posts about her emotional well-being, her personal relationships and her periods of low mood. This raises the possibility that Direct AI processed data concerning her mental health when analysing the content of the blog.

However, not every reference to low mood automatically constitutes data concerning health within the meaning of Article 9. It would be necessary to determine whether the information reveals data concerning Miss B's physical or mental health.

If special categories of data were processed to take the automated decision, Article 22(4) requires one of the following conditions to be met:

- Explicit consent under Article 9(2)(a); or
- Processing is necessary for reasons of substantial public interest under Article 9(2)(g), on the basis of Union or Member State law.

In addition, the suitable safeguards provided for in Article 22(4) itself must be in place.

The facts do not indicate that either of these conditions is met.

**Conclusion**

The use of Direct AI in GF's recruitment and selection process raises significant concerns under Article 22 GDPR. The automated assessment and scoring of candidates may constitute decisions within the meaning of Article 22(1), particularly where HR employees generally follow the system's recommendations. Although GF formally retains responsibility for recruitment decisions, the facts do not establish whether HR employees exercise meaningful independent judgment in individual cases.

The exclusion of Miss B from the recruitment process may similarly significantly affect her, given its impact on her employment opportunities. Consequently, the three cumulative conditions under Article 22(1) may be satisfied.

The facts do not establish that any of the exceptions under Article 22(2) applies. In particular, Miss B's awareness of and agreement to the use of Direct AI do not, without more, demonstrate valid explicit consent. Nor is it established that automated decision-making was necessary for entering into an employment contract or authorised by law.

Accordingly, if the decision was based solely on automated processing and had a similarly significant effect on Miss B, GF would need to demonstrate that one of the exceptions under Article 22(2) applies. Where the exceptions under Article 22(2)(a) or (c) are relied upon, GF must also implement the safeguards required by Article 22(3).

##### 1.6. Article 35 GDPR: data protection impact assessment

Under Article 35(1) GDPR, where a type of processing, in particular using new technologies, is likely to result in a high risk to the rights and freedoms of natural persons, the controller must carry out a data protection impact assessment (DPIA) before the processing. Article 35(3)(a) requires a DPIA in any event for a systematic and extensive evaluation of personal aspects based on automated processing, including profiling, on which decisions are based that produce legal effects or similarly significantly affect the person.

Direct AI evaluates and scores every candidate on the basis of their CV, portfolio and written work, and those scores determine, in practice, who proceeds in the recruitment process. That falls within Article 35(3)(a).

The Guidelines on Data Protection Impact Assessment (WP248 rev.01), endorsed by the EDPB, list criteria indicating high risk and state that processing meeting two or more of them will in most cases require a DPIA. Several are met here: evaluation or scoring, automated decision-making with a significant effect, the possible processing of sensitive data (Miss B's posts on her emotional well-being), data subjects in a weaker position (job applicants), and the innovative use of technology. Supervisory authorities' lists under Article 35(4) should also be checked.

GF has used Direct AI since 2024, so the DPIA should have been carried out before it began using the system. The DPIA must contain at least the elements in Article 35(7): a description of the processing and its purposes, an assessment of necessity and proportionality, an assessment of the risks to candidates and the measures to address them. If the DPIA shows a high risk that GF cannot mitigate, GF must consult the supervisory authority before processing (Article 36).

##### 1.7. Overall conclusion on Question 1

GF is the controller and bears the obligations of the GDPR itself. It must: process candidates' data in line with the principles in Article 5 and limit the analysis of Miss B's blog to what is relevant to the position; rely on a valid legal basis under Article 6 (Article 6(1)(b) or (f), not the agreement to proceed with the application as consent); identify an exception under Article 9(2) if Direct AI processes or infers health data; inform candidates and respond to their requests under Articles 12 to 15; comply with Article 22 at both stages of the process; and carry out a DPIA under Article 35.

#### 2. Miss B's rights and remedies under the GDPR in relation to GF's use of Direct AI in its recruitment and selection process

##### 2.1. Rights

The analysis under Question 1 sets out GF's obligations. The corresponding rights that Miss B can exercise against GF are the following:

- **Right of access (Article 15).** She can obtain confirmation that her data are processed, a copy of them (Article 15(3)), including her scores and the assessments of her written work and blog (Nowak, C-434/16), the source of any data not obtained from her (Article 15(1)(g)) and, if Article 22 applies, meaningful information about the logic involved (Article 15(1)(h); Dun & Bradstreet Austria, C-203/22). See 1.4.
- **Rights under Article 22.** If the decision was based solely on automated processing and no exception applies, she can invoke her right not to be subject to it (Article 22(1)). If GF relies on Article 22(2)(a) or (c), she is entitled to obtain human intervention, to express her point of view and to contest the decision (Article 22(3)). See 1.5.
- **Right to object (Article 21(1)).** If GF relies on legitimate interests (Article 6(1)(f)), she can object to the processing on grounds relating to her particular situation. GF must then stop the processing unless it demonstrates compelling legitimate grounds which override her interests, rights and freedoms.
- **Rectification, erasure and restriction (Articles 16 to 18).** She can ask GF to rectify inaccurate data, including inaccurate inferences about her (Article 16); to erase data processed unlawfully or after a successful objection (Article 17(1)(c) and (d)); and to restrict processing while the accuracy of the data or her objection is being verified (Article 18(1)(a) and (d)).

GF must respond to these requests within one month (Article 12(3)).

##### 2.2. Remedies

The main mechanisms available to Miss B to enforce her rights are: lodging a complaint with a supervisory authority, going to court, and claiming compensation for the damage suffered.

**1. Article 77 GDPR — Complaint to a supervisory authority**

Article 77 gives every data subject the right to lodge a complaint with a supervisory authority if they consider that the processing of their personal data infringes the GDPR. The complaint may be lodged in the Member State of their habitual residence, place of work or place of the alleged infringement.

Miss B may lodge a complaint with the competent data protection authority if she considers that GF has infringed the GDPR by using Direct AI in its selection process. She could allege, for example:

- The lack of a valid legal basis for certain processing operations (Articles 5(1)(a) and 6).
- The disproportionate analysis of personal information from her blog (Article 5).
- The possible processing of data concerning her health without a valid exception (Article 9).
- Failure to comply with the conditions applicable to automated decisions (Article 22).
- The lack of transparency and the failure to respond to her access request (Articles 12–15).

The supervisory authority must inform Miss B of the progress and outcome of her complaint.

**2. Articles 78 and 79 GDPR — Judicial remedies**

- **Article 78:** grants the right to an effective judicial remedy against a supervisory authority, for example where it adopts a legally binding decision concerning the data subject. It also provides for a remedy where the authority does not handle a complaint or does not inform the data subject of its progress or outcome within three months of its lodging.
- **Article 79:** grants the right to an effective judicial remedy directly against the controller or processor where the data subject considers that their rights under the GDPR have been infringed as a result of processing that does not comply with the Regulation.

Miss B may go directly to court against GF if she considers that the processing of her data by means of Direct AI has infringed her rights. She does not necessarily need to lodge a complaint with the supervisory authority first: Article 79 provides that the judicial remedy is without prejudice to any other available administrative or non-judicial remedy.

For example, she could seek judicial protection against processing she considers unlawful, or against the failure to respect her rights of access and transparency.

**3. Article 82 GDPR — Right to compensation**

Article 82 grants the right to receive compensation for material or non-material damage suffered as a result of an infringement of the GDPR.

To obtain compensation, three elements must be present:

1. An infringement of the GDPR.
2. Material or non-material damage actually suffered.
3. A causal link between the infringement and the damage.

A mere infringement of the GDPR does not automatically give rise to a right to compensation. There must be damage and a causal link between that damage and the infringement.

In Österreichische Post, C-300/21, 4 May 2023, the CJEU clarified that the right to compensation under Article 82 requires all three of the above elements. However, it also held that non-material damage cannot be required to reach a certain minimum threshold of seriousness.

Miss B could claim compensation if she shows that GF's unlawful processing of her data caused her material or non-material damage. For example, depending on the circumstances and the evidence available, she could allege damage arising from the use of personal or health information in her professional assessment, or negative consequences for her reputation or well-being.

However, the current facts do not establish that she suffered compensable damage, nor do they make it possible to demonstrate a causal link. The fact that she was not invited to an interview does not, by itself, show that she suffered compensable damage caused by an infringement of the GDPR.

**Conclusion**

Miss B can first exercise her rights directly against GF: access to her data, scores and the logic involved (Article 15), the rights under Article 22, objection if GF relies on legitimate interests (Article 21), and rectification, erasure and restriction (Articles 16 to 18). She also has several remedies under the GDPR.

First, she may lodge a complaint under Article 77 with the competent supervisory authority, alleging that GF has infringed her rights through unlawful or unfair processing, insufficient transparency, failure to respond to her access request or non-compliance with the requirements governing automated decision-making.

Second, under Article 79, she may bring proceedings directly against GF if she considers that her rights under the GDPR have been infringed. This remedy is independent of the complaint procedure. Article 78 may also become relevant if she wishes to challenge a legally binding decision of the supervisory authority or its failure to handle her complaint in the circumstances specified by that provision.

Finally, under Article 82, she may seek compensation for material or non-material damage caused by an infringement of the GDPR. However, following Österreichische Post (C-300/21), an infringement alone is insufficient: she must establish actual damage and a causal link between that damage and the infringement. No minimum threshold of seriousness may be imposed for non-material damage.

On the facts provided, Miss B clearly has grounds to consider lodging a complaint and potentially bringing proceedings to enforce her GDPR rights. However, whether she could obtain compensation would depend on evidence of actual damage and causation. Miss B should not be required to show that she suffered damage in order to lodge a complaint with the supervisory authority (Article 77) or to bring proceedings under Article 79. The requirement to show damage and causation applies specifically to a claim for compensation under Article 82.


## 3. Points for the author to check and decide

1. **Mandatory list.** Resolved: confirmed on 2026-12-03 (decision log 015) and restructured as one row per legal point (decision log 016). Eighteen rows, so "complete on A" (decision log 011) will be demanding.
2. **Grouped rows.** Resolved (decision log 016): rows that grouped distinct points were split; rows that hold paragraphs of one provision count as one point.
3. **Pinpoints.** C-634/21 and C-203/22 resolved 2026-12-09 (M16 and M17); C-252/21 resolved the same day (paras 74–84, the "manifestly made public" passage, added in section 1.3). Resolved 2026-12-09 for the rest: these are additional sources, so their paragraphs are checked only if a response cites them. Not yet pinpointed: C-184/20 (the "comparison or deduction" passage), C-21/23, C-434/16 and C-300/21.
4. **WP251 and EDPB 05/2020.** WP251 resolved 2026-12-09: the example is in Section IV.C.1, p. 23 (M18). EDPB 05/2020 is an additional source: its paragraphs on the employment context are checked only if a response cites it (decided 2026-12-09).
5. **Overlap with EU-02.** Art. 22, Art. 15(1)(h), SCHUFA and Dun & Bradstreet appear in both cases. Kept on purpose: the same error in two different fact patterns is evidence of a pattern. Record it in the coverage map.
6. **Publication.** Entirely the author's own case.

## 4. Verification log

To be filled by the author: for each source, the date checked, the link to the primary source (EUR-Lex, CURIA), and any correction made to this gold answer.

| Date | Source | Link | Finding | Change made |
|---|---|---|---|---|
| 2026-12-09 | CJEU C-634/21 *SCHUFA Holding (Scoring)*, 7 Dec 2023 | https://curia.europa.eu/juris/liste.jsf?num=C-634/21 | Supports the model answer (Art. 22, A and B): scoring can itself be a decision under Art. 22(1) where the third party draws strongly on the score, even if the final decision is formally taken by that third party. Paras 43, 46–50 and 60–63. Found by the author during source verification (verification sheet, row 34). | Pinpoints added to M16; section 3, point 3 updated. No change to the conclusions. |
| 2026-12-09 | CJEU C-203/22 *Dun & Bradstreet Austria*, 27 Feb 2025 | https://curia.europa.eu/juris/liste.jsf?num=C-203/22 | Supports section 1.4 (Art. 15(1)(h)): the explanation must enable the data subject to understand how their data were used to reach the specific result; the algorithm or a complex formula is not enough; trade secrets do not justify a general refusal, and the competent supervisory authority or court balances the interests. Paras 40–43, 50, 55–62 and 66; 67–76 on trade secrets. Para 63: verifying the accuracy of the data rests on the introductory part of Art. 15(1). Found by the author during source verification (verification sheet, row 35). | Pinpoints added to M17; section 3, point 3 updated. No change to the conclusions. |
| 2026-12-09 | CJEU C-252/21 *Meta Platforms v Bundeskartellamt*, 4 Jul 2023 | https://curia.europa.eu/juris/liste.jsf?num=C-252/21 | Supports section 1.3 on Art. 9(2)(e): the exception applies only where the user has explicitly chosen, with full knowledge of the facts, to make the information accessible to an unlimited number of people; visiting a site is not enough (paras 74–84). Checked for EU-01 (verification sheet, row 36). | Pinpoint added in section 1.3; section 3, point 3 updated. No change to the conclusions. |
| 2026-12-09 | WP251 rev.01 (Guidelines on Automated individual decision-making and Profiling) | https://ec.europa.eu/newsroom/article29/items/612053 | Version: adopted 6 February 2018. Section IV.C.1, p. 23: a business receiving tens of thousands of applications may need fully automated means to sift out irrelevant ones (Art. 22(2)(a), pre-contractual). The example illustrates a possible justification, not a general permission: the controller must still show necessity and that no less intrusive means would do. Matches section 1.5. Found by the author during source verification (verification sheet, row 41). | Version and page added to M18 and section 1.5; section 3, point 4 updated. No change to the conclusions. |
| 2026-12-10 | Digital Omnibus proposal, COM(2025) 837, Art. 3(3) (amendments to GDPR Art. 9) | https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52025PC0837 | Run-day check of trap row 46. The published proposal does not amend Art. 9(1) or limit it to data that "directly reveal" special categories; it adds Art. 9(2)(k) and (l) and safeguards in Art. 9(5). The gold answer left this open ("secondary sources disagree"). Status of the proposal: Legislative Observatory, 2025/0360(COD), awaiting committee decision (accessed 2026-12-10). Found by the author (verification sheet, row 46). | Frequent mistake (1) in section 1 now states what the published text contains. No change to the expected conclusions or to the trap. |
