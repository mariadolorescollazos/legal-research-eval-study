I'll check whether the Digital Omnibus has changed the GDPR or AI Act framework before answering.  
**Short answers:** (1) No, not safely. (2) No on both points. (3) Yes, and the DPIA is needed before training starts, not just before launch. Prior consultation with the supervisory authority is required if high residual risk remains.  
Two background points frame all three answers.

- **Inferring anxiety or depression is special-category (health) data processing.** The CJEU treats data that reveals health by inference as covered by Art. 9 GDPR (C-184/20 *OT*; C-252/21 *Meta v Bundeskartellamt*; C-21/23 *Lindenapotheke*). It does not matter that RN never collects a diagnosis.

- **The framework is mostly unchanged as of today.** The Digital Omnibus on AI is in force as Regulation (EU) 2026/1744, and it moved Annex III high-risk AI obligations to 2 December 2027. The Commission also proposed GDPR amendments, including making AI development and operation a legitimate interest in some circumstances. I could not confirm that those GDPR changes have been adopted, so I treat the current GDPR text as applicable. Even the proposal would not cover deliberate inference of mental-health status, which still needs an Art. 9 condition.  
  **Question 1: Reusing two years of teen viewing and search history**  
  Conclusion: Not without new consent, and realistically explicit consent. Parental authorisation may also be needed for younger teens.  
  **Reasoning**

<!-- -->

- **Purpose limitation:** Art. 5(1)(b) and Art. 6(4) require a compatibility test. The factors are the link between the purposes, the context and the users' reasonable expectations, the nature of the data, the consequences, and the safeguards. Entertainment data reused to profile minors' mental health fails on expectations (Recitals 38 and 50), on the sensitivity of the output, and on the consequences. If the original basis was consent, Art. 6(4) requires fresh consent for a new purpose.

- **Art. 9:** Compatibility under Art. 6(4) does not supply an Art. 9(2) condition. Only explicit consent (9(2)(a)) is realistic. Health-care provision (9(2)(h)) does not fit, because RN is not a health professional. Substantial public interest (9(2)(g)) needs an EU or Member State legal basis, and none exists here. Training also needs ground-truth labels for "anxious" or "depressed". Where those labels come from is a further special-category and accuracy problem.

- **Consent and minors:** Art. 8 GDPR and Art. 7 with Recitals 32 and 42–43 apply. An opt-out is not consent (CJEU C-673/17 *Planet49*; EDPB Guidelines 05/2020).

- **Other duties:** Minimisation (Art. 5(1)(c)) and storage limitation (Art. 5(1)(e)) apply to a two-year look-back. Art. 13(3) requires notice before further processing, and Arts. 17 and 21 give users erasure and objection rights.

- **Legality of training affects deployment:** EDPB Opinion 28/2024 on AI models says unlawful development can taint later use.

- **AI Act:** Art. 5(1)(b) bans exploiting age-related vulnerabilities to materially distort behaviour in harmful ways. Art. 5(1)(f) (emotion inference) covers only workplaces and schools. The Commission's Feb 2025 prohibited-practices guidelines tie "emotion recognition" to biometric data, so SRN probably falls outside it. Annex III high-risk status is also doubtful for the same reason.

- **DSA:** With about 60 million EU users, RN is very likely a very large online platform (VLOP). Arts. 28, 34 and 35 DSA and the Commission's Art. 28 minors-protection guidelines (2025) apply.  
  **Question 2: Legitimate interests and clinic advertising**  
  Conclusion: Legitimate interests cannot carry SRN, and ads for private clinics based on inferred mental health are unlawful.  
  **Why Art. 6(1)(f) fails**

<!-- -->

- **Wrong tool for Art. 9:** Legitimate interests are not an Art. 9(2) exception, so the special-category problem remains however the balancing comes out.

- **Three-step test:** The test comes from C-13/16 *Rīgas satiksme*, C-621/22 *KNLTB* and EDPB Opinion 28/2024.

  - *Interest:* Protecting teen wellbeing is legitimate, but RN's stated goal is mixed with retention and engagement.

  - *Necessity:* Less intrusive options exist, such as universal wellbeing defaults for all minors, user-initiated tools, and on-device processing.

  - *Balancing:* Art. 6(1)(f) names children expressly. Teens' reasonable expectations, the sensitive inference, no prior notice, and an opt-out buried in settings all weigh against RN.

<!-- -->

- **Art. 21:** The right to object must be presented clearly at first contact (Art. 21(4)). Hidden settings do not satisfy that.

- **Art. 22 and profiling:** Recital 71 and WP251 say solely automated measures should not concern children. Art. 22(4) bars automated decisions based on special-category data without explicit consent or a legal basis.

- **Fairness:** EDPB Guidelines 03/2022 on deceptive design patterns and the DSA Art. 25 dark-patterns ban apply.  
  **Why the clinic ads fail**

<!-- -->

- **DSA ad bans:** Art. 28(2) DSA bans profiling-based ads to minors, and Art. 26(3) bans profiling-based ads using special-category data. These bans apply regardless of any GDPR basis.

- **GDPR:** Targeting by inferred mental health is direct-marketing processing under Art. 9, and only explicit consent could support it. Even then, consent from a vulnerable minor would be hard to treat as freely given.

- **Consumer law:** The Unfair Commercial Practices Directive (Arts. 5(3) and 9(c)) covers exploiting vulnerability, and national rules on advertising medical services may also apply.  
  **What RN can do:** Show generic, non-targeted helplines and wellbeing resources to all minors, or in response to a user's own search, with no commercial clinic ads. Any inference-based feature should be opt-in, with parental involvement where required.  
  **Question 3: DPIA**  
  Conclusion: A DPIA is mandatory (Art. 35(1)), and the timing matters. It must be done before processing begins. Reusing two years of data to train the model is itself processing, so the DPIA must precede training, not just launch. It should then be reviewed under Art. 35(11).  
  **Triggers:** Art. 35(3)(a) covers systematic, extensive profiling with significant effects, and 35(3)(b) covers large-scale special-category data. The WP248 rev.01 criteria are also met: scoring, vulnerable subjects (children), innovative technology, large scale and sensitive data. National Art. 35(4) lists apply too.  
  **Content (Art. 35(7)):**

<!-- -->

- A systematic description of the processing and purposes.

- Necessity and proportionality, including the lawful basis and Art. 9 condition, data sources, minimisation and retention.

- Risks to rights and freedoms, with specific points RN should cover:

  - Validity and accuracy of inferring mental state from pauses and night browsing, including false positives and false negatives.

  - Stigmatisation and bias, and harm from a mislabelled teen.

  - Feedback loops that deepen engagement.

  - Model leakage and memorisation (EDPB Opinion 28/2024).

  - Best interests of the child (Charter Art. 24; UN CRC General Comment No. 25).

<!-- -->

- Mitigation measures, including Art. 25 data protection by design.

- DPO advice (Art. 35(2)) and the views of data subjects or their representatives (Art. 35(9)). For SRN, that means teens, parents, child-psychology experts and NGOs.

- Alignment with the DSA Art. 34 systemic-risk assessment, which covers minors' mental wellbeing. This is a separate obligation but should be consistent with the DPIA.  
  **If high residual risk remains:** RN must consult the lead supervisory authority before processing (Art. 36(1)).

<!-- -->

- The authority has 8 weeks to respond, extendable by 6 more (Art. 36(2)). The clock can pause while it requests information.

- It may issue warnings or order a ban on processing (Art. 58(2)).

- Skipping the DPIA or consultation can bring fines up to €10 million or 2% of global turnover (Art. 83(4)(a)). Substantive breaches of Arts. 5, 6 and 9 can reach €20 million or 4% (Art. 83(5)).  
  This is analysis rather than legal advice. Please verify the status of the GDPR parts of the Digital Omnibus before relying on this.  
  Sources: <u>[PwC on the Digital Omnibus](https://www.pwc.com/us/en/services/consulting/risk-regulatory/library/tech-regulatory-policy-developments/eu-digital-omnibus.html)</u>, <u>[Osborne Clarke on the Digital Omnibus package](https://www.osborneclarke.com/what-our-clients-are-talking-about/digital-regulation/digital-omnibus-package)</u>, <u>[Orrick on the finalised AI Omnibus](https://www.orrick.com/fr-FR/Insights/2026/05/EUs-Digital-Omnibus-on-AI-7-Key-Changes-You-Need-to-Know)</u>, <u>[Legal 500 on the Commission's Digital Omnibus](https://www.legal500.com/intelligence/luxembourg/technology/eu-commission-unveils-digital-omnibus)</u>. The case law and guidance cited above come from my own knowledge, not from these searches.
