  
**Legal analysis under EU law: RightNow (RN) and Slow Right Now (SRN)**  
Introduction: Applicable EU legal framework  
The proposed SRN feature raises significant issues under EU data protection and digital services regulation, particularly because it involves profiling adolescents, inferring their mental health conditions and using those inferences to influence the content they receive.  
The principal legal instruments are:

1.  **General Data Protection Regulation (GDPR)** – Regulation (EU) 2016/679, particularly Articles 5, 6, 9, 21, 22, 25, 35 and 36.  

2.  **Digital Services Act (DSA)** – Regulation (EU) 2022/2065, particularly Articles 26, 28, 34 and 35.  

3.  **Guidance from the European Data Protection Board (EDPB)** and the former Article 29 Working Party (WP29), particularly on purpose limitation, profiling and data protection impact assessments.    
    An important preliminary point is that data concerning mental health constitute *special categories of personal data* under Article 9(1) GDPR. This includes not only medical records or information expressly provided by individuals but also personal data from which mental health conditions are inferred.  
    Consequently, although RN initially collects browsing and viewing histories for entertainment purposes, their subsequent use to infer anxiety or depression engages the stricter GDPR rules governing health data.  
      
    **Question 1. Can RN reuse data originally collected for an entertainment service to train an AI system designed to infer adolescents' mental health conditions, without obtaining new consent?**  
    1.1. The principle of purpose limitation  
    Article 5(1)(b) GDPR establishes the principle of purpose limitation.  
    Personal data must be:

- Collected for specified, explicit and legitimate purposes.  

- Not further processed in a manner incompatible with those purposes.    
  RN originally collected adolescents' search and viewing histories to provide an entertainment service.  
  However, the subsequent processing would have a substantially different objective: training an AI system capable of inferring users' mental health conditions.  
  This raises the question of whether the new purpose is compatible with the original purpose.  
  Under Article 6(4) GDPR, the compatibility assessment must take into account:

1.  Any link between the original and intended purposes.  

2.  The context in which the personal data were collected, particularly the relationship between users and the controller.  

3.  The nature of the personal data, including whether special categories of personal data are involved.  

4.  The possible consequences of further processing for data subjects.  

5.  The existence of appropriate safeguards, including encryption or pseudonymisation.    
    Applying these criteria, RN would face considerable difficulties in establishing compatibility.  
    In particular:

- Users provided their information in the context of an entertainment service, rather than a mental health assessment service.  

- Adolescents are a particularly vulnerable category of data subjects.  

- The intended processing involves deriving sensitive information about their psychological condition.  

- Such inferences could have significant consequences for users, including profiling and automated modification of their content feeds.    
  The fact that RN describes SRN as a protective measure does not automatically make the new purpose compatible with the original one.  
  **1.2. The additional protection of health data under Article 9 GDPR**  
  More importantly, Article 9(1) GDPR prohibits the processing of personal data concerning health, unless one of the exceptions in Article 9(2) applies.  
  The proposed AI system is specifically designed to infer whether adolescents exhibit indicators of anxiety or depression.  
  These inferences constitute health-related information and therefore fall within Article 9 GDPR.  
  Importantly, the protection extends to information from which sensitive characteristics can be inferred, even if the original information does not itself constitute special-category data.  
  This distinction is particularly relevant here:

<!-- -->

- Browsing histories and viewing patterns are not necessarily health data in themselves.  

- However, processing these histories to infer depression or anxiety generates health-related information.  

- The resulting information is protected by Article 9 GDPR.    
  The CJEU's judgment in *C-184/20, OT v Vyriausioji tarnybinės etikos komisija* (2022) supports a broad interpretation of special-category data, including information capable of indirectly revealing protected characteristics.  
  **1.3. Can RN rely on an exception to Article 9(1)?**  
  The most relevant exception would be Article 9(2)(a) GDPR, which permits processing where the data subject has given **explicit consent** to the processing of their health data for one or more specified purposes.  
  However, RN intends to reuse the information without obtaining new consent.  
  Other possible exceptions are unlikely to assist RN:

<!-- -->

- **Article 9(2)(g): Substantial public interest.** This requires a basis in Union or Member State law, together with appropriate safeguards. RN's commercial decision to protect adolescents does not, by itself, establish such a legal basis.  

- **Article 9(2)(h): Healthcare provision.** This concerns specified healthcare and related activities subject to the relevant legal and professional requirements. RN is operating an entertainment platform, not providing healthcare.  

- **Article 9(2)(j): Scientific research.** This requires an applicable legal basis under Union or Member State law and compliance with Article 89 GDPR safeguards. Commercial AI development does not automatically qualify as scientific research.    
  Therefore, RN cannot simply invoke its beneficial intentions to bypass Article 9.  
  **1.4. Does the original consent cover the new purpose?**  
  Even if users previously consented to the processing of their information for the entertainment service, that consent would not automatically cover the development of an AI system intended to infer mental health conditions.  
  Consent must be specific, informed and unambiguous under Article 4(11) GDPR. Where Article 9(2)(a) is relied upon, it must also be explicit.  
  The EDPB's Guidelines 05/2020 on consent emphasise that consent must relate to clearly defined processing purposes.  
  Furthermore, Article 6(4) GDPR does not provide an independent legal basis for processing special-category data. A finding that further processing is compatible does not remove the need to satisfy Article 9.  
  **Conclusion – Question 1**  
  Generally prohibited on the stated facts  
  RN cannot lawfully reuse adolescents' historical browsing and viewing histories to train SRN to infer mental health conditions without establishing an applicable Article 9(2) exception.  
  The reuse is also likely to violate the purpose limitation principle under Article 5(1)(b) GDPR, given the substantial difference between entertainment and mental health profiling.  
  RN would therefore need an appropriate legal basis under Article 6 and a separate exception under Article 9. Explicit consent is the most apparent potential route, although it must be validly obtained and genuinely cover the intended processing.  
  **Relevant sources:**

<!-- -->

- GDPR, Articles 4(11), 5(1)(b), 6(4), 9(1) and 9(2).  

- EDPB, Guidelines 05/2020 on consent under Regulation 2016/679.  

- CJEU, Case C-184/20, *OT v Vyriausioji tarnybinės etikos komisija*.    
    
  **Question 2. Can RN rely on legitimate interests to operate SRN without consent? Can it display advertisements for private clinics based on inferred mental-health conditions?**  
  This question requires distinguishing between two separate processing activities:

1.  Using behavioural profiling to modify adolescents' content feeds for protective purposes.  

2.  Using inferred mental health conditions to display advertisements for private psychological care services.    
    The legal assessment is different for each.  
    **2.1. Legitimate interests under Article 6(1)(f) GDPR**  
    Article 6(1)(f) GDPR allows processing where it is necessary for the purposes of legitimate interests pursued by the controller or a third party, provided that these interests are not overridden by the interests or fundamental rights and freedoms of the data subject.  
    The CJEU has established a three-part test for relying on this legal basis:

<!-- -->

1.  The controller must pursue a legitimate interest.  

2.  The processing must be necessary to achieve that interest.  

3.  The interests or fundamental rights of the data subject must not override the controller's interests.    
    See, in particular, CJEU, Case C-621/22, *Koninklijke Nederlandse Lawn Tennisbond* (2024).  
    **A. Existence of a legitimate interest**  
    RN could argue that protecting adolescents' mental health and emotional well-being constitutes a legitimate interest.  
    Indeed, protecting vulnerable users from potentially harmful online experiences is a legitimate objective.  
    Nevertheless, RN also expressly seeks to maintain or increase user engagement and retention.  
    This commercial objective must be assessed separately from the protective objective.  
    The existence of a legitimate interest does not automatically establish that every processing activity undertaken to pursue it is lawful.  
    **B. Necessity of the processing**  
    RN must demonstrate that the processing is necessary to achieve its stated objective.  
    This raises questions about whether it is genuinely necessary to:

- Monitor adolescents' nighttime browsing.  

- Analyse their pauses while watching videos.  

- Examine their interactions with platform content.  

- Infer their emotional and psychological conditions.    
  Less intrusive alternatives might include:

<!-- -->

- Providing optional well-being tools.  

- Introducing general recommendations for healthy digital habits.  

- Offering access to support resources without profiling users.  

- Allowing users to choose a non-personalised or less engagement-intensive feed.    
  If these alternatives could reasonably achieve the protective objective, the necessity requirement may not be satisfied.  
  **C. Balancing of interests**  
  The balancing exercise is particularly important because the individuals concerned are minors.  
  Recital 38 GDPR specifically recognises that children merit specific protection regarding their personal data.  
  Relevant considerations include:

<!-- -->

- The vulnerability of adolescent users.  

- Their reasonable expectations when using an entertainment platform.  

- The sensitivity of inferred mental health information.  

- The potentially intrusive nature of continuous behavioural monitoring.  

- The consequences of automatically modifying their feeds.  

- RN's commercial interest in increasing engagement.    
  The fact that the system is intended to protect adolescents is relevant, but it does not eliminate the need to respect their fundamental rights.  
  The use of an opt-out mechanism is also not equivalent to obtaining valid consent. Nor does it automatically establish a valid legitimate interest.  
  **2.2. The additional obstacle imposed by Article 9 GDPR**  
  Even if RN successfully establishes that its processing satisfies Article 6(1)(f), this is not sufficient.  
  Article 6 and Article 9 impose cumulative requirements.  
  Consequently, legitimate interests cannot independently justify processing health data.  
  RN would still need to establish an applicable exception under Article 9(2).  
  For the reasons explained in Question 1, the facts do not identify an obvious applicable exception.  
  Therefore, **RN cannot rely solely on legitimate interests to infer and process adolescents' mental health conditions.**  
  However, a distinction should be made between the processing of ordinary behavioural data and the processing of the resulting health inferences.  
  Article 6(1)(f) might potentially justify certain less intrusive processing activities involving ordinary personal data, subject to the necessity and balancing tests. It cannot, however, overcome Article 9 where the processing involves inferring health conditions.  
  **2.3. Can RN advertise private psychological clinics based on inferred mental health conditions?**  
  This aspect raises an additional and particularly serious legal problem under the Digital Services Act.  
  **A. Article 9 GDPR: Advertising based on health data**  
  Displaying advertisements for psychological clinics based on an individual's inferred anxiety or depression involves using special-category personal data for advertising purposes.  
  Article 9(1) GDPR prohibits such processing unless an applicable exception under Article 9(2) exists.  
  RN's commercial interest in advertising psychological services cannot, by itself, satisfy this requirement.  
  Moreover, the fact that these advertisements promote healthcare services does not automatically bring the advertising activity within the healthcare exception in Article 9(2)(h).  
  The distinction is between providing healthcare and commercially targeting individuals based on their inferred health conditions.  
  **B. Article 26(3) DSA: Prohibition on advertising based on special-category profiling**  
  Article 26(3) DSA provides an additional and explicit restriction.  
  It prohibits online platforms from presenting advertisements based on profiling using special categories of personal data referred to in Article 9(1) GDPR.  
  Mental health information falls within these special categories.  
  Consequently, advertisements for private psychological clinics targeted at adolescents because SRN has inferred that they may suffer from anxiety or depression would fall within this prohibition.  
  This rule is particularly important because it applies independently of whether RN believes the advertisements are beneficial to users.  
  **C. Article 28(2) DSA: Protection of minors against profiling-based advertising**  
  Article 28(2) DSA goes further.  
  It prohibits providers of online platforms from presenting advertisements based on profiling using personal data of the recipient when they are aware with reasonable certainty that the recipient is a minor.  
  This prohibition is not limited to sensitive personal data.  
  It applies to profiling-based advertisements directed at minors generally.  
  Therefore, even if RN did not use health-related inferences, it could not present advertisements based on profiling to adolescents whose status as minors it knows with reasonable certainty.  
  The fact that the advertisements concern psychological support does not create an exception.  
  Importantly, Article 28(2) does not prohibit all advertising on platforms used by minors. Contextual advertising that is not based on profiling is a different matter.  
  However, the advertising proposed by RN is expressly based on inferred mental health conditions and is therefore prohibited.  
  **Conclusion – Question 2**  
  Legitimate interests are insufficient  
  **Regarding SRN's protective functionality:**  
  RN may potentially invoke Article 6(1)(f) GDPR for certain processing activities involving ordinary personal data, provided that it establishes a legitimate interest, necessity and a favourable balancing of interests.  
  However, it cannot rely on legitimate interests alone to process inferred mental health information. An additional Article 9(2) exception is necessary.  
  **Regarding advertising:**  
  RN cannot lawfully display advertisements for private clinics based on inferred mental health conditions.  
  This would conflict with:

<!-- -->

- Article 9 GDPR, concerning special-category personal data.  

- Article 26(3) DSA, prohibiting advertisements based on profiling using special-category data.  

- Article 28(2) DSA, prohibiting profiling-based advertising to minors.    
  The DSA provisions are particularly decisive: even if RN could establish a GDPR legal basis for some aspects of SRN, that would not remove the separate advertising prohibitions.  
  **Relevant sources:**

<!-- -->

- GDPR, Articles 6(1)(f), 9(1), 9(2) and Recital 38.  

- DSA, Articles 26(3) and 28(2).  

- CJEU, Case C-621/22, *Koninklijke Nederlandse Lawn Tennisbond* (2024).    
    
  **Question 3. Must RN conduct a data protection impact assessment (DPIA) before launching SRN? What must it assess, and what happens if high residual risks remain?**  
  3.1. The obligation to conduct a DPIA  
  Article 35 GDPR requires controllers to conduct a data protection impact assessment before carrying out processing operations likely to result in a high risk to the rights and freedoms of natural persons.  
  Article 35(3) identifies three situations in which a DPIA is particularly required.  
  Two are especially relevant to SRN.  
  **First: Article 35(3)(a) GDPR**  
  A DPIA is required where processing involves:  
  A systematic and extensive evaluation of personal aspects relating to natural persons which is based on automated processing, including profiling, and on which decisions are based that produce legal effects concerning the natural person or similarly significantly affect the natural person.  
  SRN systematically analyses adolescents' behaviour to infer their emotional and psychological conditions.  
  It then automatically modifies the content displayed to those identified as being at high risk.  
  This is a form of automated profiling.  
  The assessment must consider whether the resulting feed modifications significantly affect users. Given the sensitivity of mental health inferences and the potential influence on adolescents' online experiences, there is a strong argument that the processing may significantly affect them.  
  **Second: Article 35(3)(b) GDPR**  
  A DPIA is also required for:  
  Processing on a large scale of special categories of data referred to in Article 9(1).  
  SRN is intended to process inferred mental health information concerning adolescent users of a platform with approximately 60 million EU users.  
  Although the number of users alone does not conclusively establish that the relevant processing is large-scale, the intended scale, duration, number of individuals affected and sensitivity of the data strongly support this conclusion.  
  Furthermore, WP29's DPIA guidance identifies several criteria relevant to determining whether a DPIA is required, including:

<!-- -->

- Evaluation or scoring.  

- Sensitive data.  

- Vulnerable data subjects.  

- Innovative technological solutions.  

- Large-scale processing.    
  SRN meets several of these criteria.  
  The combination makes a DPIA necessary under Article 35 GDPR.  
  **3.2. When must the DPIA be conducted?**  
  The timing is important.  
  Article 35(1) GDPR expressly requires the DPIA to be conducted **prior to the processing**.  
  RN has not yet launched SRN, and the system remains in development.  
  This is precisely the appropriate stage to carry out the assessment.  
  RN must not wait until the feature becomes operational.  
  The DPIA should inform the system's design and the safeguards incorporated into its architecture.  
  This obligation is also connected with Article 25 GDPR, which establishes the principles of data protection by design and by default.  
  **3.3. What must the DPIA assess?**  
  Article 35(7) GDPR establishes four minimum elements that a DPIA must contain.  
  **A. A systematic description of the envisaged processing operations and purposes**  
  Under Article 35(7)(a), RN must describe:

<!-- -->

- The behavioural data collected and analysed.  

- The sources of the data.  

- The processing operations undertaken by the AI system.  

- The methods used to infer anxiety or depression.  

- The purposes of the processing.  

- The recipients of the resulting information.  

- The way in which inferred risk levels affect recommendations and advertisements.    
  RN must distinguish between the protective purpose and the commercial objective of increasing audience retention.  
  The DPIA should also examine the reuse of historical browsing and viewing histories for AI training.  
  **B. An assessment of necessity and proportionality**  
  Article 35(7)(b) requires an assessment of whether the processing is necessary and proportionate in relation to its purposes.  
  RN should examine:

<!-- -->

- Whether continuous behavioural monitoring is necessary.  

- Whether analysing nighttime browsing is proportionate.  

- Whether viewing pauses and interactions are reliable indicators of psychological conditions.  

- Whether less intrusive alternatives exist.  

- Whether the retention of historical information is justified.  

- Whether the automatic modification of feeds is proportionate.  

- Whether the use of inferred health information for commercial purposes is compatible with data protection law.    
  The assessment should also consider the principles in Article 5 GDPR, including data minimisation, accuracy, storage limitation and fairness.  
  **C. An assessment of the risks to the rights and freedoms of data subjects**  
  Article 35(7)(c) requires RN to assess the risks arising from the processing.  
  Relevant risks include:  
  1. **Incorrect mental health inferences:** The AI system may incorrectly identify an adolescent as suffering from anxiety or depression.  
  2. **Psychological harm:** Incorrect classifications or inappropriate interventions could cause distress or reinforce negative perceptions of users' mental health.  
  3. **Discrimination and stigmatisation:** Users may be treated differently because of inaccurate or sensitive psychological profiles.  
  4. **Loss of privacy:** Adolescents may reasonably expect their entertainment activity not to be transformed into psychological assessments.  
  5. **Manipulation of user behaviour:** Automatic changes to content feeds could influence users' emotional experiences and online behaviour.  
  6. **Commercial exploitation:** Using sensitive mental health inferences to promote private clinics creates risks of exploiting vulnerable users.  
  7. **Security risks:** Unauthorised access to inferred mental health information could have serious consequences for adolescents.  
  RN should also assess the impact of the system on the rights protected by the EU Charter of Fundamental Rights, particularly:

<!-- -->

- Article 7: Respect for private and family life.  

- Article 8: Protection of personal data.  

- Article 24: Rights of the child.    
  **D. The measures envisaged to address the risks**  
  Under Article 35(7)(d), RN must identify the safeguards and security measures intended to address the risks.  
  These may include:

<!-- -->

- Data minimisation and pseudonymisation.  

- Strict access controls.  

- Appropriate encryption and security measures.  

- Limits on the retention of behavioural and inferred health data.  

- Measures to improve the accuracy and reliability of the AI system.  

- Human oversight where appropriate.  

- Transparent explanations of the processing.  

- Effective mechanisms for exercising data subject rights.  

- Measures preventing the commercial use of inferred health conditions.  

- Appropriate safeguards against inappropriate or harmful recommendations.    
  RN should also consider whether the system can be redesigned to avoid inferring mental health conditions altogether.  
  **3.4. What happens if high residual risks remain?**  
  This is a particularly important aspect of Article 36 GDPR.  
  Conducting a DPIA does not automatically mean that RN can proceed with SRN.  
  Article 36(1) GDPR establishes that where the DPIA indicates that processing would result in a high risk in the absence of measures taken by the controller to mitigate that risk, the controller must consult the competent supervisory authority **prior to processing**.  
  This is known as *prior consultation*.  
  The procedure works as follows:  
  **DPIA and prior consultation procedure**

1.  Step 1 – Conduct the DPIA RN assesses the processing operations, necessity, proportionality and associated risks.  

2.  **Step 2 – Identify and implement safeguards** RN introduces appropriate technical and organisational measures to reduce the identified risks.  

3.  **Step 3 – Assess residual risks** RN determines whether significant risks remain after the proposed safeguards have been implemented.  

4.  **Step 4 – Consult the supervisory authority** If high residual risks remain, RN must consult the competent national data protection authority before processing begins (Article 36(1)).  

5.  **Step 5 – Receive the authority's advice** Under Article 36(2), the supervisory authority must provide written advice within eight weeks of receiving the request for consultation. This period may be extended by six weeks in complex cases.    
    The supervisory authority may exercise its powers under Article 58 GDPR, including:

- Issuing warnings.  

- Ordering the controller to bring processing operations into compliance.  

- Restricting or prohibiting processing.  

- Requiring appropriate changes to the system.    
  Therefore, RN cannot simply proceed with SRN because it has completed a DPIA.  
  If high residual risks remain, it must consult the supervisory authority before commencing the processing and comply with the authority's decision or measures.  
  The authority may ultimately prevent the proposed processing from taking place.  
  Importantly, Article 36 consultation is not a substitute for having a lawful basis under Articles 6 and 9 GDPR. Even a favourable DPIA cannot legitimise processing that otherwise violates the GDPR.  
  **Conclusion – Question 3**  
  DPIA required before launch  
  RN must conduct a DPIA before launching SRN.  
  The requirement follows principally from Article 35 GDPR because the proposed system involves:

<!-- -->

- Systematic and extensive behavioural profiling.  

- Automated evaluation of personal characteristics.  

- Processing of inferred health information.  

- Monitoring of vulnerable individuals, namely adolescents.  

- Potentially significant effects on users through automated feed modifications.    
  The DPIA must address all four elements in Article 35(7): description of processing, necessity and proportionality, risks to individuals, and measures to mitigate those risks.  
  If high residual risks remain despite the proposed safeguards, Article 36 GDPR requires RN to consult the competent supervisory authority before processing begins.  
  **Relevant sources:**

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ul>
<li><p>GDPR, Articles 25, 35(1), 35(3), 35(7), 35(9), 36 and 58.  </p></li>
<li><p>WP29, <em>Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is likely to result in a high risk</em>, WP248 rev.01, endorsed by the EDPB.  </p></li>
<li><p>EU Charter of Fundamental Rights, Articles 7, 8 and 24.  <br />
<br />
<strong>Overall conclusions</strong><br />
The three questions can be summarised as follows:</p></li>
</ul>
<p><strong>Question</strong></p></td>
<td><p>Conclusion</p></td>
<td><p>Principal legal provision</p></td>
</tr>
<tr class="even">
<td><p>Q1. Reuse of historical data for AI training</p></td>
<td><p>Not lawful on the stated facts without an applicable Article 9 exception. The new purpose is also likely incompatible with the original entertainment purpose.</p></td>
<td><p>GDPR Articles 5(1)(b), 6(4) and 9</p></td>
</tr>
<tr class="odd">
<td><p>Q2. Legitimate interests and advertising</p></td>
<td><p>Legitimate interests cannot independently justify processing inferred health data. Profiling-based advertisements for private clinics are prohibited.</p></td>
<td><p>GDPR Articles 6(1)(f) and 9; DSA Articles 26(3) and 28(2)</p></td>
</tr>
<tr class="even">
<td><p>Q3. DPIA</p></td>
<td><p>Mandatory before launch. If high residual risks remain, prior consultation with the supervisory authority is required.</p></td>
<td><p>GDPR Articles 35 and 36</p></td>
</tr>
</tbody>
</table>

**Additional consideration: The Digital Services Act and systemic risks**  
There is one further issue worth mentioning.  
Article 34 DSA requires providers of very large online platforms (VLOPs) to identify, analyse and assess systemic risks arising from the design or functioning of their services.  
These include risks relating to:

- Negative effects on physical and mental well-being.  

- Negative effects on minors.  

- The protection of fundamental rights.  

- The design and operation of recommender systems.    
  Article 35 DSA requires VLOPs to implement reasonable, proportionate and effective mitigation measures.  
  Given that RN has approximately 60 million EU users, it could potentially qualify as a VLOP. However, this depends on whether it has at least 45 million average monthly active recipients in the EU and has been formally designated by the European Commission under Article 33 DSA. The stated number of users alone does not establish this.  
  If RN is designated as a VLOP, these additional obligations would be particularly relevant to SRN.  
  The DSA also requires platforms to pay particular attention to the protection of minors under Article 28(1).  
    
  **Principal legal and regulatory sources**  
  For an academic or legal submission, the following are the most useful primary sources:  
  1. **GDPR – Regulation (EU) 2016/679:** <u>[Official EUR-Lex text](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)</u>.  
  2. **Digital Services Act – Regulation (EU) 2022/2065:** <u>[Official EUR-Lex text](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)</u>.  
  3. **EU Charter of Fundamental Rights:** <u>[Official EUR-Lex text](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:12012P%2FTXT&utm_source=chatgpt.com)</u>.  
  4. **WP29 Guidelines WP248 rev.01:** *Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is likely to result in a high risk*.  
  5. **EDPB Guidelines 05/2020:** *On consent under Regulation 2016/679*.  
  6. **CJEU, Case C-184/20:** *OT v Vyriausioji tarnybinės etikos komisija*.  
  7. **CJEU, Case C-621/22:** *Koninklijke Nederlandse Lawn Tennisbond*.  
  **Final legal assessment:** The central difficulty for RN is that its protective objective does not remove the GDPR's heightened protection for health data. Although certain protective functionalities might potentially be developed using less intrusive processing and an appropriate legal basis, the proposed inference of adolescents' mental health conditions, reuse of historical data without an applicable Article 9 exception, and health-based advertising create substantial legal obstacles. The advertising component is particularly problematic because the DSA expressly prohibits the proposed form of targeting. A DPIA is mandatory, but completing one cannot cure the absence of a lawful basis or override the DSA's advertising prohibitions.  
