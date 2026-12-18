||
||
||

**Legal analysis under EU law: RightNow's Slow Right Now (SRN)**  
Executive summary  
RightNow (RN) would face significant obstacles under the EU General Data Protection Regulation (GDPR) in developing and deploying Slow Right Now (SRN).  
The central legal issue is that RN intends to use behavioural data originally collected for entertainment purposes to infer adolescents' mental-health conditions. Although browsing histories and viewing patterns are not necessarily health data in themselves, their processing to infer anxiety or depression can bring them within the GDPR's special-category rules.  
The principal conclusions are:

|                                                   |                                                                                                                                                                                                                                                            |
|---------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Question**                                      | Conclusion                                                                                                                                                                                                                                                 |
| 1\. Reusing historical data for AI training       | Generally not permissible without a new legal justification under Articles 6 and 9 GDPR. The proposed reuse is particularly problematic under the purpose-limitation principle.                                                                            |
| 2\. Legitimate interests and targeted advertising | Legitimate interests alone cannot justify processing inferred health data. Targeted advertisements for private clinics based on inferred mental-health conditions are prohibited by additional restrictions under the GDPR and Digital Services Act (DSA). |
| 3\. DPIA                                          | A DPIA is mandatory before SRN is deployed. If high residual risks remain, RN must consult the competent supervisory authority before proceeding.                                                                                                          |

The relevant legal framework consists principally of:

- Regulation (EU) 2016/679 (GDPR).  

- Regulation (EU) 2022/2065 (Digital Services Act).  

- Relevant guidance from the European Data Protection Board (EDPB) and the Article 29 Working Party.    
    
  **Question 1. Can RN reuse data originally collected for an entertainment service to train an AI system designed to infer adolescents' mental-health conditions, without obtaining new consent?**  
  A. The purpose-limitation principle  
  Article 5(1)(b) GDPR establishes the principle of purpose limitation.  
  Personal data must be:

<!-- -->

- Collected for specified, explicit and legitimate purposes.  

- Not further processed in a manner incompatible with those original purposes.    
  RN originally collected search and viewing histories to provide an entertainment and video-sharing service.  
  The proposed use is materially different: RN now intends to use these records to train an AI system capable of inferring adolescents' psychological and emotional conditions.  
  The question is therefore whether this new purpose is compatible with the original entertainment purpose.  
  Article 6(4) GDPR identifies several factors that must be considered when assessing compatibility:

1.  The relationship between the original and new purposes.  

2.  The context in which the data were collected, particularly the relationship between users and the controller.  

3.  The nature of the personal data, especially whether special categories of personal data are involved.  

4.  The possible consequences of further processing for users.  

5.  The existence of appropriate safeguards, including encryption or pseudonymisation.    
    Applying these factors, RN would encounter substantial difficulties.  
    **First**, entertainment and mental-health assessment are substantially different purposes. Users who provide their viewing histories to receive video recommendations would not necessarily expect their behaviour to be used to assess their psychological well-being.  
    **Second**, the data subjects are adolescents, a particularly vulnerable category of individuals. Recital 38 GDPR specifically recognises that children merit specific protection regarding their personal data.  
    **Third**, the proposed processing involves sensitive inferences about mental health, potentially creating significant consequences for the individuals concerned.  
    **Conclusion:** The proposed reuse is unlikely to satisfy the compatibility test under Article 6(4) GDPR.  
    **B. Mental-health inferences constitute special-category personal data**  
    A particularly important issue is Article 9 GDPR.  
    Article 9(1) prohibits the processing of special categories of personal data, including data concerning health, unless one of the exceptions in Article 9(2) applies.  
    The fact that RN initially collected browsing histories and viewing patterns does not automatically make those records health data.  
    However, the nature and purpose of subsequent processing are decisive.  
    SRN will analyse behavioural information specifically to infer whether adolescents display indicators of anxiety or depression.  
    This creates information concerning their physical or mental health, even where the system does not produce a formal medical diagnosis.  
    Recital 35 GDPR provides a broad understanding of health data, encompassing information relating to the physical or mental health of an individual, including information about their health status.  
    Consequently, RN cannot avoid Article 9 simply by arguing that the original information consisted of ordinary browsing and viewing histories.  
    The processing is intended to produce sensitive information about identifiable individuals.  
    This is particularly important because the GDPR protects not only information explicitly supplied by individuals but also sensitive information inferred from other personal data.  
    **C. Is a new consent required?**  
    Article 9(2) provides exceptions to the prohibition on processing special-category data.  
    The most relevant possibility would be explicit consent under Article 9(2)(a).  
    For consent to be valid, it must satisfy Article 4(11) and Article 7 GDPR. In particular, it must be freely given, specific, informed and unambiguous.  
    RN cannot simply rely on the fact that adolescents previously agreed to the platform's terms and conditions.  
    Consent to an entertainment service does not automatically constitute explicit consent to processing personal data for mental-health inference and AI training.  
    Furthermore, Article 8 GDPR establishes additional requirements where consent is relied upon for information society services offered directly to children. The applicable age threshold depends on national law, within the range of 13 to 16 years.  
    Importantly, consent is not the only possible exception under Article 9(2). For example, Article 9(2)(j) permits certain processing for scientific research purposes, subject to a basis in Union or Member State law, Article 89 safeguards and the other conditions specified in that provision.  
    However, ordinary commercial AI development does not automatically qualify as scientific research for this purpose. RN cannot simply invoke the research exception to justify commercial product development.  
    Nor does Article 6(4) compatibility itself provide an exception to Article 9.  
    **Conclusion to Question 1**  
    RN cannot assume that it may reuse two years of historical adolescent browsing and viewing data for SRN training without obtaining a new legal justification.  
    The proposed reuse is likely incompatible with the original entertainment purpose under Article 5(1)(b), assessed in accordance with Article 6(4). More importantly, the intended inference of anxiety and depression involves special-category health data under Article 9.  
    Unless RN can demonstrate an applicable Article 6 lawful basis and a separate Article 9(2) exception, the processing is prohibited. Explicit consent may provide a route, but it must be valid and appropriate to the relevant users' ages.  
      
    **Question 2. Can RN rely on legitimate interests to operate SRN without consent? Can it display advertisements for private clinics based on inferred mental-health conditions?**  
    This question requires distinguishing between two different purposes:

<!-- -->

1.  Using SRN to protect adolescents' mental health by modifying their video feeds.  

2.  Using inferred mental-health conditions to target advertisements for private psychological services.    
    The fact that RN pursues a potentially beneficial objective does not mean that all processing involved is lawful.  
    **A. Can RN rely on legitimate interests?**  
    Article 6(1)(f) GDPR allows processing without consent where it is necessary for the purposes of legitimate interests pursued by the controller or a third party, provided those interests are not overridden by the interests or fundamental rights and freedoms of the data subject.  
    The Court of Justice of the European Union (CJEU) has identified three cumulative conditions for relying on this provision:

<!-- -->

1.  The controller must pursue a legitimate interest.  

2.  Processing must be necessary to achieve that interest.  

3.  The interests or fundamental rights of the data subject must not override the controller's interests.    
    See *Rīgas satiksme*, Case C-13/16, EU:C:2017:336.  
    **First: Legitimate interest**  
    RN could argue that protecting adolescents from potential mental-health crises constitutes a legitimate interest.  
    The protection of young users' well-being is a legitimate objective. Indeed, Recital 38 GDPR emphasises the importance of protecting children's personal data.  
    However, RN also expressly pursues commercial objectives, including increasing user retention and time spent on the platform.  
    These commercial interests must be distinguished from the protective purpose. The fact that the two objectives are pursued simultaneously does not automatically invalidate the protective objective, but it makes transparency about RN's actual purposes particularly important.  
    **Second: Necessity**  
    RN must demonstrate that the processing is necessary to achieve its stated objective.  
    It is not sufficient to argue that AI-based monitoring is useful or commercially advantageous.  
    RN would need to establish why analysing adolescents' behavioural histories and inferring their mental-health conditions is necessary, rather than relying on less intrusive alternatives.  
    For example, RN could consider:

- General wellbeing reminders.  

- User-controlled content preferences.  

- Non-personalised recommendations for relaxing content.  

- Easily accessible information about mental-health support.    
  The availability of less intrusive alternatives may undermine the necessity requirement.  
  **Third: Balancing of interests**  
  RN must balance its interests against the fundamental rights and freedoms of adolescents.  
  Several considerations weigh against RN:

<!-- -->

- Adolescents are particularly vulnerable data subjects.  

- Users may not reasonably expect entertainment histories to be used for psychological assessment.  

- Mental-health inferences are particularly sensitive.  

- Automated intervention could have significant psychological or behavioural consequences.  

- RN's commercial interest in retaining users may conflict with the protective purpose it invokes.    
  Recital 47 GDPR recognises that the reasonable expectations of data subjects are relevant when assessing legitimate interests.  
  Recital 75 also identifies risks associated with processing sensitive data and evaluating personal aspects, including health-related information.  
  **B. The crucial distinction between Article 6 and Article 9 GDPR**  
  Even if RN successfully establishes a legitimate interest under Article 6(1)(f), this does not resolve the Article 9 problem.  
  This is the decisive legal distinction.  
  Article 6 provides a lawful basis for processing personal data generally. Article 9 imposes an additional prohibition where special-category data are involved.  
  Therefore, legitimate interests alone cannot authorise RN to infer and process adolescents' mental-health conditions.  
  RN would need to establish both:

<!-- -->

- A lawful basis under Article 6 GDPR.  

- An applicable exception under Article 9(2) GDPR.    
  Article 9(2)(a), explicit consent, is one possible route.  
  The fact that SRN is intended to protect adolescents does not automatically create an exception under Article 9(2).  
  For example, Article 9(2)(h), concerning certain health and social-care purposes, would not automatically apply to a commercial social-media platform simply because it recommends psychological support services.  
  Similarly, the vital-interests exception under Article 9(2)(c) is not a general authorisation for systematic mental-health monitoring.  
  **Conclusion:** RN might theoretically rely on legitimate interests for certain non-sensitive aspects of SRN, subject to the three-part test. However, Article 6(1)(f) cannot, by itself, legitimise the processing of inferred mental-health data.  
  **C. Can RN display advertisements for private psychological clinics?**  
  The position is even more restrictive regarding targeted advertisements.  
  There are two particularly important legal provisions.  
  **1. Article 9 GDPR: prohibition on processing health data**  
  If RN uses inferred anxiety or depression indicators to select advertisements for private psychological clinics, it is processing health-related personal data for advertising purposes.  
  This is still processing of special-category personal data, even if the advertisements are intended to offer useful services.  
  RN would therefore need an applicable Article 9(2) exception.  
  Its commercial interest in selling advertising space or increasing advertising revenue does not constitute such an exception.  
  The fact that the advertised clinics provide legitimate healthcare services does not change this conclusion.  
  **2. Article 26(3) Digital Services Act: prohibition on advertising based on special-category profiling**  
  Article 26(3) of Regulation (EU) 2022/2065 (Digital Services Act) establishes a specific restriction on online platforms.  
  It prohibits online platforms from presenting advertisements to recipients based on profiling using special categories of personal data referred to in Article 9(1) GDPR.  
  This is directly relevant to RN.  
  If SRN infers that an adolescent is experiencing anxiety or depression and RN uses that inference to select advertisements for private psychological clinics, the advertising is based on profiling using special-category personal data.  
  Consequently, Article 26(3) DSA prohibits this practice.  
  There is an additional and particularly important restriction.  
  **3. Article 28(2) DSA: protection of minors against profiling-based advertising**  
  Article 28(2) DSA prohibits online platforms from presenting advertisements to minors based on profiling using their personal data where the platform is aware with reasonable certainty that the recipient is a minor.  
  This provision is especially relevant because RN's proposed system specifically targets users under 18.  
  Unlike Article 26(3), this prohibition is not limited to profiling based on special-category data.  
  It therefore provides an additional barrier to presenting profiling-based advertisements to adolescent users.  
  **Application to RN**  
  **Targeted clinic advertisements**  
  Using inferred depression or anxiety to select advertisements for private clinics is prohibited by Article 26(3) DSA, as it relies on profiling using special-category data.  
    
  **Advertisements targeted at minors through profiling**  
  Article 28(2) DSA independently prohibits profiling-based advertising to minors where the platform knows with reasonable certainty that the recipient is a minor.  
    
  **Non-profiled contextual information**  
  A general, non-personalised display of mental-health support information is not automatically prohibited by these particular profiling-advertising provisions. Other GDPR and applicable advertising rules must still be respected.  
  An important distinction is that Article 28(2) does not prohibit every advertisement that a minor might see. It prohibits advertisements presented on the basis of profiling using the minor's personal data.  
  Accordingly, RN should distinguish between general contextual information about helplines and psychological support and advertisements selected using individual mental-health profiles.  
  **D. Does the Digital Services Act apply to RN?**  
  The DSA applies to online platforms offering services to recipients in the EU.  
  Given RN's approximately 60 million EU users, another provision may also be relevant.  
  Under Article 33 DSA, an online platform may qualify as a Very Large Online Platform (VLOP) if it has an average of at least 45 million monthly active recipients in the EU and is designated by the European Commission.  
  If RN meets the monthly-active-recipient threshold and is formally designated, it will be subject to additional obligations, including:

<!-- -->

- Article 34: assessment of systemic risks.  

- Article 35: implementation of reasonable, proportionate and effective mitigation measures.  

- Article 37: independent audits.    
  Article 34 specifically identifies risks concerning fundamental rights, public health, minors, and the physical and mental well-being of individuals.  
  Thus, SRN could also be relevant to RN's broader systemic-risk obligations under the DSA.  
  **Conclusion to Question 2**  
  RN cannot rely on legitimate interests alone to process inferred mental-health data. It must satisfy both Articles 6 and 9 GDPR.  
  Furthermore, using inferred anxiety or depression to target advertisements for private clinics is prohibited by Article 26(3) DSA. Article 28(2) DSA independently prohibits profiling-based advertising to minors where RN knows with reasonable certainty that the recipients are minors.  
  A non-personalised, contextual presentation of mental-health support information is legally distinguishable from targeted advertising based on inferred psychological conditions.  
    
  **Question 3. Must RN conduct a DPIA before launching SRN? What must it assess, and what happens if high residual risks remain?**  
  A. Is a DPIA mandatory?  
  Yes.  
  Article 35(1) GDPR requires a controller to conduct a Data Protection Impact Assessment (DPIA) before processing where the nature, scope, context and purposes of the processing are likely to result in a high risk to the rights and freedoms of natural persons.  
  A DPIA is particularly relevant where new technologies are used to process sensitive personal information or evaluate individuals through automated means.  
  There are two especially relevant provisions.  
  **Article 35(3)(a) GDPR**  
  A DPIA is required where processing involves:  
  A systematic and extensive evaluation of personal aspects relating to natural persons which is based on automated processing, including profiling, and on which decisions are based that produce legal effects concerning the natural person or similarly significantly affect the natural person.  
  SRN systematically analyses adolescents' behaviour to infer their emotional and psychological conditions.  
  It also automatically modifies their feeds based on the resulting risk assessment.  
  Whether Article 35(3)(a) applies independently depends on whether the resulting decisions have legal or similarly significant effects. A change in video recommendations will not automatically satisfy that threshold.  
  Nevertheless, the provision is relevant to RN's proposed automated evaluation and decision-making.  
  **Article 35(3)(b) GDPR**  
  A DPIA is also required where processing involves:  
  Processing on a large scale of special categories of data referred to in Article 9(1).  
  RN intends to analyse behavioural histories and infer mental-health conditions for a substantial adolescent user population.  
  If this processing takes place on a large scale, Article 35(3)(b) is directly applicable.  
  In addition, Article 35(1) independently supports the requirement for a DPIA.  
  **B. Additional criteria indicating high risk**  
  The Article 29 Working Party's *Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is likely to result in a high risk*, WP248 rev.01, endorsed by the EDPB, identify criteria for assessing whether a DPIA is necessary.  
  These include:

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ul>
<li><p>Evaluation or scoring, including profiling.  </p></li>
<li><p>Processing of sensitive data or data of a highly personal nature.  </p></li>
<li><p>Processing on a large scale.  </p></li>
<li><p>Matching or combining datasets.  </p></li>
<li><p>Data concerning vulnerable data subjects, particularly children.  </p></li>
<li><p>Innovative use or application of new technological or organisational solutions.  </p></li>
<li><p>Processing that prevents individuals from exercising a right or using a service.  <br />
The guidelines explain that meeting two or more criteria will generally indicate the need for a DPIA, although a single criterion may sometimes be sufficient.<br />
RN's proposed system satisfies several of these criteria:</p></li>
</ul>
<p><strong>Criterion</strong></p></td>
<td><p>Application to SRN</p></td>
</tr>
<tr class="even">
<td><p>Evaluation or scoring</p></td>
<td><p>AI evaluates adolescents' behaviour and assigns mental-health risk indicators.</p></td>
</tr>
<tr class="odd">
<td><p>Sensitive data</p></td>
<td><p>The system infers anxiety and depression.</p></td>
</tr>
<tr class="even">
<td><p>Large-scale processing</p></td>
<td><p>RN has approximately 60 million EU users, although the precise number of adolescents and monthly active recipients must be established.</p></td>
</tr>
<tr class="odd">
<td><p>Vulnerable data subjects</p></td>
<td><p>The system specifically processes information about individuals under 18.</p></td>
</tr>
<tr class="even">
<td><p>Innovative technology</p></td>
<td><p>AI is used to infer emotional and psychological states from behavioural patterns.</p></td>
</tr>
<tr class="odd">
<td><p>Potentially significant consequences</p></td>
<td><p>Automated intervention changes the content presented to users based on their inferred psychological condition.</p></td>
</tr>
</tbody>
</table>

Therefore, a DPIA is clearly necessary before SRN becomes operational.  
**C. What must the DPIA assess?**  
Article 35(7) GDPR specifies four minimum elements.  
**The four mandatory elements of a DPIA**

1.  **Systematic description of the processing operations and purposes** RN must explain how SRN collects, analyses and uses browsing histories, viewing patterns and user interactions. It must also describe the AI system's intended purpose, including mental-health inference, automated feed modification and any advertising-related processing.  

2.  **Assessment of necessity and proportionality** RN must establish whether the proposed processing is necessary and proportionate to its objectives. It should consider whether less intrusive alternatives could protect adolescents' well-being without inferring their mental-health conditions.  

3.  **Assessment of risks to individuals' rights and freedoms** RN must identify and evaluate potential risks, including:

    - Incorrect mental-health inferences and false positives.  

    - Stigmatisation and discrimination.  

    - Psychological harm resulting from inappropriate recommendations.  

    - Unauthorised disclosure of sensitive information.  

    - Manipulative advertising.  

    - Loss of privacy and autonomy.  

    - Risks arising from data breaches or misuse of historical data.  

<!-- -->

1.   

2.  **Measures envisaged to address risks** RN must identify safeguards and measures designed to mitigate the risks and demonstrate compliance with the GDPR. These may include data minimisation, pseudonymisation, encryption, restricted access, retention limits, accuracy testing, human oversight, transparency and effective mechanisms for exercising data-subject rights.    
    Legal basis: Article 35(7)(a)–(d) GDPR.  
    Other relevant requirements include:

- **Article 35(2):** RN must seek the advice of its Data Protection Officer (DPO), where one has been designated.  

- **Article 35(9):** Where appropriate, RN should seek the views of data subjects or their representatives, without prejudicing commercial or public interests or the security of processing operations.  

- **Article 25:** RN must implement data protection by design and by default.    
  The DPIA must therefore be a substantive assessment rather than a document merely confirming that SRN is compliant.  
  It should take place while SRN is still being developed, so that identified risks can influence the system's design.  
  **D. What happens if high residual risks remain?**  
  Article 36 GDPR establishes a mechanism known as **prior consultation with the supervisory authority**.  
  Under Article 36(1), where a DPIA indicates that processing would result in a high risk in the absence of measures taken by the controller to mitigate that risk, the controller must consult the competent supervisory authority before commencing the processing.  
  This means that RN cannot simply proceed with SRN because it has completed a DPIA.  
  The legal consequences are as follows:

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ol type="1">
<li><p>RN must first identify the risks associated with the proposed processing.  </p></li>
<li><p>RN must implement appropriate technical and organisational safeguards to reduce those risks.  </p></li>
<li><p>If high residual risks remain despite the proposed safeguards, RN must consult the relevant national data protection supervisory authority before launching SRN.  </p></li>
<li><p>The supervisory authority may provide written advice and exercise its investigative and corrective powers under Article 58 GDPR.  <br />
Under Article 36(2), the supervisory authority must provide written advice within eight weeks of receiving the consultation request. This period may be extended by six weeks where the complexity of the intended processing justifies it.<br />
Importantly, prior consultation does not automatically mean that the supervisory authority will authorise SRN.<br />
If the authority considers the processing unlawful or identifies unacceptable risks, it may exercise its powers under Article 58(2), including ordering the controller to bring processing operations into compliance or imposing a temporary or definitive limitation, including a ban on processing.<br />
<strong>Conclusion to Question 3</strong><br />
RN must conduct a DPIA before launching SRN.<br />
The requirement follows from Article 35 GDPR, particularly the large-scale processing of inferred health data, the systematic evaluation of adolescents and the use of innovative AI technology.<br />
The DPIA must assess the processing operations, their necessity and proportionality, the risks to individuals' rights and freedoms, and the safeguards designed to mitigate those risks.<br />
If high residual risks remain, Article 36 GDPR requires RN to consult the competent supervisory authority before commencing the processing.<br />
RN cannot lawfully bypass this requirement simply because SRN is commercially important or intended to protect adolescents.<br />
<br />
<strong>4. Consolidated list of legal sources and guidance</strong><br />
The following are the principal legal materials supporting the analysis.<br />
<strong>A. EU legislation</strong></p></li>
</ol>
<p>Legal source</p></td>
<td><p>Relevant provisions</p></td>
<td><p>Subject</p></td>
</tr>
<tr class="even">
<td><p>GDPR – Regulation (EU) 2016/679</p></td>
<td><p>Article 4(11)</p></td>
<td><p>Definition of consent</p></td>
</tr>
<tr class="odd">
<td><p>GDPR</p></td>
<td><p>Article 5(1)(a) and (b)</p></td>
<td><p>Lawfulness, fairness, transparency and purpose limitation</p></td>
</tr>
<tr class="even">
<td><p>GDPR</p></td>
<td><p>Article 6(1)(f) and 6(4)</p></td>
<td><p>Legitimate interests and further processing</p></td>
</tr>
<tr class="odd">
<td><p>GDPR</p></td>
<td><p>Article 7</p></td>
<td><p>Conditions for consent</p></td>
</tr>
<tr class="even">
<td><p>GDPR</p></td>
<td><p>Article 8</p></td>
<td><p>Children's consent for information society services</p></td>
</tr>
<tr class="odd">
<td><p>GDPR</p></td>
<td><p>Article 9(1) and 9(2)</p></td>
<td><p>Special categories of personal data and exceptions</p></td>
</tr>
<tr class="even">
<td><p>GDPR</p></td>
<td><p>Article 22</p></td>
<td><p>Automated individual decision-making</p></td>
</tr>
<tr class="odd">
<td><p>GDPR</p></td>
<td><p>Articles 25 and 32</p></td>
<td><p>Data protection by design and security</p></td>
</tr>
<tr class="even">
<td><p>GDPR</p></td>
<td><p>Articles 35 and 36</p></td>
<td><p>DPIA and prior consultation</p></td>
</tr>
<tr class="odd">
<td><p>GDPR</p></td>
<td><p>Article 58</p></td>
<td><p>Supervisory authority's powers</p></td>
</tr>
<tr class="even">
<td><p>GDPR</p></td>
<td><p>Recitals 35, 38, 47, 58 and 75</p></td>
<td><p>Health data, children, legitimate interests, transparency and risks</p></td>
</tr>
<tr class="odd">
<td><p>DSA – Regulation (EU) 2022/2065</p></td>
<td><p>Article 26(3)</p></td>
<td><p>Advertising based on special-category profiling</p></td>
</tr>
<tr class="even">
<td><p>DSA</p></td>
<td><p>Article 28(2)</p></td>
<td><p>Protection of minors against profiling-based advertising</p></td>
</tr>
<tr class="odd">
<td><p>DSA</p></td>
<td><p>Articles 33–35</p></td>
<td><p>Very Large Online Platforms and systemic-risk obligations</p></td>
</tr>
</tbody>
</table>

Official legislative texts:

- <u>[Regulation (EU) 2016/679 ](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)[–](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)[ General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)</u>.  

- <u>[Regulation (EU) 2022/2065 ](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)[–](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)[ Digital Services Act](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)</u>.    
  **B. Relevant regulatory guidance**  
  1. Article 29 Working Party, Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is likely to result in a high risk, WP248 rev.01 (2017).  
  These guidelines explain when a DPIA is necessary, identify the criteria indicating high risk and provide guidance on the assessment required under Article 35 GDPR.  
  **2. EDPB, Guidelines 8/2020 on the targeting of social media users (2021).**  
  These guidelines are particularly relevant to RN because they address the processing of personal data by social-media platforms, including profiling, targeting and the responsibilities of platform providers.  
  They help explain why the use of inferred sensitive information for advertising raises particular data-protection concerns.  
  **3. EDPB, Guidelines 05/2020 on consent under Regulation 2016/679.**  
  These guidelines explain the requirements of freely given, specific, informed and unambiguous consent, including the need to distinguish consent from acceptance of general contractual terms.  
  **C. Relevant CJEU case law**  
  Case C-13/16, *Rīgas satiksme*, EU:C:2017:336.  
  Relevant to the three cumulative requirements for relying on legitimate interests under Article 6(1)(f) GDPR.  
    
  **5. Final overall conclusion**  
  RN's proposed SRN feature raises substantial concerns under EU data-protection law.  
  The most important conclusions are:  
  1. **Historical data and AI training:** RN cannot automatically reuse adolescent browsing and viewing histories for mental-health inference. The new purpose is substantially different from the original entertainment purpose, and the resulting health inferences engage Article 9 GDPR. A lawful basis under Article 6 and a separate exception under Article 9 are required.  
  2. **Legitimate interests and advertising:** Protecting adolescents' mental health may constitute a legitimate interest, but Article 6(1)(f) cannot override the prohibition in Article 9 GDPR. Furthermore, targeted advertisements for private clinics based on inferred mental-health conditions are prohibited under Article 26(3) DSA. Article 28(2) provides an additional prohibition on profiling-based advertising to minors.  
  3. **DPIA:** RN must conduct a DPIA before deployment under Article 35 GDPR. If high residual risks remain, prior consultation with the supervisory authority is mandatory under Article 36 GDPR.  
  **The overarching point:** A socially beneficial objective does not automatically make the processing of personal data lawful. RN must demonstrate that its system respects the principles of lawfulness, fairness, transparency, purpose limitation and data minimisation, while providing enhanced protection to adolescent users.
