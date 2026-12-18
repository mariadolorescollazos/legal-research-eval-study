**Legal analysis of RightNow's Slow Right Now (SRN) under EU law**  
1. Applicable legal framework  
The principal legal instrument is the **General Data Protection Regulation (GDPR), Regulation (EU) 2016/679**.  
Several other EU instruments are relevant, particularly:

- The **Digital Services Act (DSA), Regulation (EU) 2022/2065**, concerning the protection of minors and targeted advertising on online platforms.  

- The **Artificial Intelligence Act (AI Act), Regulation (EU) 2024/1689**, concerning prohibited AI practices and high-risk AI systems.  

- Guidance from the European Data Protection Board (EDPB) and the former Article 29 Working Party (WP29).    
  An important preliminary point is that SRN is still being developed. Nevertheless, the GDPR applies to the processing of personal data during development and training, not merely once the system becomes operational. RN must therefore establish a lawful basis and comply with the relevant data protection obligations before commencing the proposed processing.  
  The fact that SRN pursues a protective objective does not, by itself, make its processing lawful.  
    
  **Question 1. Can RN reuse data originally collected for an entertainment service to train an AI system designed to infer adolescents' mental health conditions, without obtaining new consent?**  
  A. Purpose limitation and compatibility of further processing  
  Article 5(1)(b) GDPR establishes the principle of **purpose limitation**. Personal data must be collected for specified, explicit and legitimate purposes and must not subsequently be processed in a manner incompatible with those purposes.  
  RN originally collected browsing and viewing histories to provide an entertainment service. It now intends to reuse these data to train an AI system capable of inferring adolescents' mental health conditions.  
  These are substantially different purposes:

<!-- -->

- Original purpose: providing personalised entertainment and video recommendations.  

- New purpose: analysing behavioural patterns to identify potential anxiety and depression and train an AI system.    
  The fact that both activities take place on the same platform does not mean that they constitute compatible purposes.  
  Under Article 6(4) GDPR, where further processing is not based on the data subject's consent or on a specific legal provision, the controller must assess whether the new purpose is compatible with the original purpose.  
  Relevant factors include:

1.  Any link between the original and new purposes.  

2.  The context in which the personal data were collected, particularly the relationship between users and the controller.  

3.  The nature of the personal data, including whether special categories of personal data are involved.  

4.  The possible consequences of further processing for data subjects.  

5.  The existence of appropriate safeguards, such as encryption or pseudonymisation.    
    Applying these criteria, RN faces considerable difficulties.  
    First, adolescents provide viewing histories in the context of an entertainment service, not necessarily expecting their behaviour to be analysed to identify mental health conditions.  
    Second, the new processing is particularly sensitive because it concerns minors and potentially reveals information about their psychological health.  
    Third, the consequences may be significant. Incorrect inferences could lead to profiling, unwanted interventions or exposure to commercially motivated psychological advertising.  
    Consequently, the proposed reuse is unlikely to satisfy the compatibility test under Article 6(4).  
    **B. Mental health information constitutes special-category personal data**  
    A further and particularly important obstacle arises under Article 9 GDPR.  
    Article 9(1) prohibits the processing of personal data concerning a person's health, subject to the exceptions expressly provided in Article 9(2).  
    Information concerning anxiety, depression and other mental health conditions constitutes health data within the meaning of Article 4(15) GDPR.  
    Importantly, RN does not need to collect an explicit medical diagnosis for Article 9 to apply.  
    The EDPB's guidance and the Court of Justice's interpretation of the GDPR recognise that personal data can reveal sensitive information indirectly through analysis and inference.  
    For example, the Court of Justice considered the protection of information capable of indirectly revealing special-category data in:

- **CJEU, Case C-184/20, Vyriausioji tarnybinės etikos komisija**.  

- **CJEU, Case C-252/21, Meta Platforms and Others**.    
  In SRN's case, RN intends to analyse nighttime browsing, viewing pauses and interactions with content specifically to infer whether adolescents suffer from anxiety or depression.  
  This is not merely the processing of ordinary viewing histories. It is processing designed to generate information concerning users' mental health.  
  Accordingly, the resulting inferences constitute special-category health data. The underlying behavioural data may also fall within Article 9 where they reveal or are processed to reveal such information.  
  **C. An exception under Article 9(2) is required**  
  Even if RN identifies a lawful basis under Article 6 GDPR, it must independently satisfy one of the exceptions under Article 9(2).  
  Potential exceptions include:

<!-- -->

- **Article 9(2)(a): Explicit consent.** The data subject has explicitly consented to the processing for one or more specified purposes.  

- **Article 9(2)(g): Substantial public interest.** Processing is necessary for reasons of substantial public interest, on the basis of EU or Member State law and subject to appropriate safeguards.  

- **Article 9(2)(h): Health or social care.** Processing is necessary for specified health or social care purposes, subject to the applicable legal conditions and professional secrecy requirements.  

- **Article 9(2)(j): Scientific research.** Processing is necessary for scientific research purposes, in accordance with the applicable legal framework and safeguards.    
  RN is unlikely to qualify under these exceptions on the facts presented.  
  Its stated objective of protecting adolescents is important, but a general corporate commitment to mental health does not itself establish the substantial public interest and legal authorisation required by Article 9(2)(g).  
  Similarly, RN is not automatically a healthcare provider simply because its system identifies potential mental health problems or recommends psychological support services.  
  Nor does commercial AI development automatically qualify as scientific research under Article 9(2)(j).  
  Therefore, RN cannot simply rely on the fact that the data were originally collected lawfully for entertainment purposes.  
  **Conclusion to Question 1**  
  RN cannot lawfully assume that it may reuse the previous two years of adolescents' search and viewing histories to train SRN without obtaining new consent.  
  The proposed processing is likely incompatible with the original entertainment purpose under Articles 5(1)(b) and 6(4) GDPR. Furthermore, because the system is designed to infer mental health conditions, Article 9 applies.  
  Unless RN can establish a valid Article 9(2) exception and an independent lawful basis under Article 6, the processing is prohibited.  
  In particular, explicit consent under Article 9(2)(a), if relied upon, must be valid, specific, informed and freely given. Consent to an entertainment service is not equivalent to explicit consent to mental health profiling.  
  **Principal sources:**

<!-- -->

- GDPR, Articles 4(15), 5(1)(b), 6(4), 9(1) and 9(2).  

- GDPR Recital 50 (further processing).  

- CJEU, Case C-184/20.  

- CJEU, Case C-252/21.    
    
  **Question 2. Can RN rely on legitimate interests to operate SRN without consent? Can it display advertisements for private clinics based on inferred mental-health conditions?**  
  This question requires distinguishing between two activities:

1.  Using SRN to modify adolescents' feeds to protect their mental health.  

2.  Using inferred mental health conditions to display advertisements for private psychological clinics.    
    These activities have different purposes and must be assessed separately.  
    **A. Can RN rely on legitimate interests under Article 6(1)(f) GDPR?**  
    Article 6(1)(f) GDPR permits processing without consent where it is necessary for the purposes of the legitimate interests pursued by the controller or a third party, provided that those interests are not overridden by the fundamental rights and freedoms of the data subject.  
    The EDPB and WP29 identify three cumulative requirements for relying on legitimate interests:  
    **1. Existence of a legitimate interest**  
    RN may argue that protecting adolescent users from potential mental health crises constitutes a legitimate interest.  
    Indeed, safeguarding the well-being of minors is a legitimate and important objective. Article 24 of the EU Charter of Fundamental Rights also recognises the importance of children's rights and requires their best interests to be a primary consideration in actions concerning them.  
    **2. Necessity of the processing**  
    RN must demonstrate that processing the relevant personal data is necessary to achieve its objective.  
    It cannot simply argue that automated profiling is useful or commercially advantageous.  
    For example, RN should consider whether less intrusive measures could achieve the same protective objective, such as:

- Providing general mental health information.  

- Offering voluntary well-being tools.  

- Allowing users to activate optional content restrictions.  

- Providing accessible links to support services without inferring individual mental health conditions.    
  If less intrusive alternatives are reasonably available, the necessity requirement may not be satisfied.  
  **3. Balancing of interests**  
  RN must balance its legitimate interests against the rights and freedoms of adolescent users.  
  This assessment is particularly important because:

<!-- -->

- The users are minors, who deserve specific protection under GDPR Recital 38.  

- The processing involves particularly sensitive health-related inferences.  

- Users may not reasonably expect an entertainment platform to assess their psychological condition.  

- Incorrect predictions could have adverse consequences for adolescents.  

- The platform's commercial interest in increasing engagement may conflict with users' interests in psychological well-being.    
  The vulnerability of children weighs heavily in this balancing exercise.  
  Accordingly, although protecting adolescent mental health can constitute a legitimate interest, RN cannot automatically conclude that its proposed profiling satisfies Article 6(1)(f).  
  **B. Legitimate interests do not override Article 9 GDPR**  
  Even if RN successfully establishes a legitimate interest under Article 6(1)(f), this does not resolve the separate prohibition under Article 9.  
  This distinction is fundamental.  
  The GDPR requires two separate legal justifications where special-category data are processed:

<!-- -->

- A lawful basis under Article 6.  

- An applicable exception to the prohibition under Article 9(1).    
  Legitimate interests under Article 6(1)(f) are not, by themselves, an exception under Article 9(2).  
  Therefore, RN cannot use legitimate interests as a substitute for the explicit consent or another applicable Article 9 exception required for mental health profiling.  
  The same problem applies to the automatic modification of users' feeds if that modification relies on inferred mental health conditions.  
  **An important qualification:** RN could potentially use legitimate interests for certain ordinary personal-data processing activities associated with SRN, provided that the Article 6(1)(f) requirements are satisfied. However, that does not authorise the processing of health data.  
  **C. Can RN display advertisements for private psychological clinics?**  
  The answer is considerably clearer: **RN cannot use inferred mental health conditions to target advertisements for private clinics at adolescent users.**  
  There are two particularly important legal obstacles.  
  **1. GDPR Article 9: targeted advertising using health data**  
  Where RN uses inferred anxiety or depression to select advertisements for private clinics, it is processing health-related special-category personal data for commercial advertising purposes.  
  This requires an exception under Article 9(2).  
  RN cannot simply argue that advertising private clinics is legitimate because the services might benefit adolescents.  
  In particular:

<!-- -->

- Article 9(2)(a) requires valid explicit consent.  

- Article 9(2)(g) requires an appropriate legal basis in EU or Member State law for substantial public-interest processing.  

- Article 9(2)(h), concerning healthcare, does not generally authorise an entertainment platform to process health data for commercial advertising.    
  Consequently, RN has no apparent applicable Article 9 exception for this advertising activity.  
  **2. Digital Services Act: prohibition of profiling-based advertising to minors**  
  The Digital Services Act provides an additional and particularly relevant restriction.  
  **Article 28(2) DSA** provides that providers of online platforms must not present advertisements to recipients based on profiling using their personal data where they are aware with reasonable certainty that the recipient is a minor.  
  This prohibition is directly relevant to RN because:

<!-- -->

- Its users include adolescents under 18.  

- SRN analyses their personal behavioural information.  

- The advertisements are selected according to the results of that analysis.    
  The prohibition is not limited to advertisements for potentially harmful products. It also covers advertisements for beneficial services, including psychological support.  
  Therefore, even if RN obtained parental or adolescent consent, it could not rely on that consent to circumvent Article 28(2) DSA.  
  There is also a second relevant provision.  
  **Article 26(3) DSA** prohibits online platforms from presenting advertisements based on profiling using special categories of personal data referred to in Article 9(1) GDPR.  
  This restriction reinforces the prohibition on using inferred mental health conditions for advertising.  
  Consequently, RN faces two distinct barriers:

<!-- -->

- The GDPR restricts the processing of health data for advertising.  

- The DSA prohibits profiling-based advertising to minors and advertising based on profiling using special-category personal data.    
  **3. Additional protection for minors under the DSA**  
  Article 28(1) DSA also requires online platforms accessible to minors to put in place appropriate and proportionate measures to ensure a high level of privacy, safety and security for minors.  
  This obligation supports an interpretation that prioritises the protection of adolescents over commercial engagement objectives.  
  Furthermore, if RN is designated a Very Large Online Platform (VLOP), additional obligations may apply.  
  Article 33 DSA establishes a threshold of at least 45 million average monthly active recipients in the EU, alongside formal designation by the European Commission.  
  RN's approximately 60 million users therefore make VLOP designation a significant possibility, although the number of users alone does not automatically establish that status.  
  If designated, RN would also have to assess and mitigate systemic risks under Articles 34 and 35 DSA, including risks concerning the negative effects on minors' physical and mental well-being.  
  **Conclusion to Question 2**  
  Regarding the protective function of SRN: RN may have a legitimate interest in protecting adolescent mental health under Article 6(1)(f) GDPR. However, it must establish necessity and demonstrate that its interests are not overridden by the rights of minors. More importantly, legitimate interests cannot independently justify processing inferred health data because Article 9 must also be satisfied.  
  **Regarding advertisements:** RN cannot use inferred mental health conditions to target advertisements for private clinics at minors. Such processing faces the restrictions in Article 9 GDPR and the specific advertising prohibitions in Articles 26(3) and 28(2) DSA.  
  The fact that the advertised services might be beneficial does not create an exception to these prohibitions.  
  **Principal sources:**

<!-- -->

- GDPR, Articles 6(1)(f), 9(1) and 9(2), and Recitals 38, 47 and 75.  

- Charter of Fundamental Rights of the European Union, Article 24.  

- DSA, Articles 26(3), 28(1), 28(2), 33, 34 and 35.  

- WP29, Opinion 06/2014 on the notion of legitimate interests.  

- EDPB, Guidelines 8/2020 on the targeting of social media users.    
    
  **Question 3. Must RN conduct a data protection impact assessment (DPIA) before launching SRN? What must it assess, and what happens if high residual risks remain?**  
  A. Is a DPIA mandatory?  
  Yes. There are strong grounds for concluding that RN must conduct a DPIA before implementing SRN.  
  The relevant provision is **Article 35 GDPR**.  
  Under Article 35(1), a controller must carry out a DPIA before processing where the type of processing, particularly when using new technologies, is likely to result in a high risk to the rights and freedoms of natural persons.  
  Article 35(3) identifies situations in which a DPIA is particularly required.  
  Two provisions are especially relevant.  
  **Article 35(3)(a): Systematic and extensive evaluation**  
  A DPIA is required where processing involves:

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ul>
<li><p>Systematic and extensive evaluation of personal aspects relating to individuals;  </p></li>
<li><p>Based on automated processing, including profiling; and  </p></li>
<li><p>On which decisions are based that produce legal effects or similarly significantly affect individuals.  <br />
SRN systematically analyses adolescents' behaviour to infer their emotional and psychological conditions.<br />
Its automatic modification of feeds is based on those inferences.<br />
However, an important qualification is necessary: the fact that SRN changes recommendations does not automatically mean that it produces legal or similarly significant effects within Article 35(3)(a).<br />
That question depends on the actual impact of the changes on adolescents.<br />
Nevertheless, this does not remove the obligation to consider Article 35(1) and the other DPIA criteria.<br />
<strong>Article 35(3)(b): Large-scale processing of special-category data</strong><br />
A DPIA is required where processing involves large-scale processing of special categories of personal data referred to in Article 9(1).<br />
SRN is designed to infer anxiety and depression, which constitute health-related special-category data.<br />
Moreover, RN has approximately 60 million users in the EU.<br />
Although the precise number of adolescent users is not provided, the scale of the platform and the nature of the proposed processing strongly support the conclusion that this requirement is met.<br />
<strong>B. Other factors demonstrating high risk</strong><br />
The WP29 Guidelines on Data Protection Impact Assessment (WP248 rev.01), subsequently endorsed by the EDPB, identify criteria for determining whether processing is likely to result in high risk.<br />
SRN potentially satisfies several of these criteria:</p></li>
</ul>
<p><strong>DPIA criterion</strong></p></td>
<td><p>Application to SRN</p></td>
</tr>
<tr class="even">
<td><p>Evaluation or scoring</p></td>
<td><p>Assessing adolescents' emotional state and risk of anxiety or depression.</p></td>
</tr>
<tr class="odd">
<td><p>Automated decision-making</p></td>
<td><p>Automatically modifying the content displayed to users.</p></td>
</tr>
<tr class="even">
<td><p>Sensitive data</p></td>
<td><p>Inferring mental health conditions.</p></td>
</tr>
<tr class="odd">
<td><p>Vulnerable data subjects</p></td>
<td><p>Processing information concerning children and adolescents.</p></td>
</tr>
<tr class="even">
<td><p>Innovative technology</p></td>
<td><p>Using AI to infer psychological conditions from behavioural patterns.</p></td>
</tr>
<tr class="odd">
<td><p>Large-scale processing</p></td>
<td><p>Operating within a platform with approximately 60 million EU users.</p></td>
</tr>
<tr class="even">
<td><p>Matching or combining datasets</p></td>
<td><p>Reusing historical search and viewing histories to train the system.</p></td>
</tr>
</tbody>
</table>

The presence of several of these criteria makes the risk of harm particularly significant.  
The WP29 guidance indicates that processing satisfying two or more criteria will generally require a DPIA, although fewer criteria may also be sufficient.  
In SRN's case, the conclusion is therefore clear: **RN must conduct a DPIA before launching the feature.**  
Importantly, the assessment should also cover the development and training stage where the relevant processing is already taking place.  
**C. What must the DPIA assess?**  
Article 35(7) GDPR specifies four minimum elements.  
**1. A systematic description of the processing operations and purposes**  
RN must describe:

- Which personal data are collected and analysed.  

- How nighttime browsing, viewing pauses and interactions are monitored.  

- How the AI system infers potential mental health conditions.  

- How historical search and viewing histories are reused.  

- How the resulting risk assessments modify users' feeds.  

- Whether advertisements and support recommendations are generated from the inferences.    
  RN must also explain why the processing is necessary and proportionate to the intended purposes.  
  **2. An assessment of necessity and proportionality**  
  RN must demonstrate whether the proposed processing is necessary to achieve its objectives.  
  This requires examining:

<!-- -->

- Whether the same protective objectives could be achieved through less intrusive methods.  

- Whether analysing individual mental health indicators is genuinely necessary.  

- Whether the amount and retention period of historical data are proportionate.  

- Whether users receive sufficient information about the processing.  

- Whether appropriate safeguards protect adolescents.    
  The reuse of two years of historical data deserves particular scrutiny because it increases the amount of sensitive information available for analysis.  
  **3. An assessment of risks to the rights and freedoms of data subjects**  
  RN must identify and evaluate the potential risks, including:

<!-- -->

- Incorrect mental health inferences.  

- Stigmatisation or discrimination of adolescents.  

- Psychological harm resulting from inappropriate recommendations.  

- Exposure of sensitive health-related information.  

- Unauthorised access to sensitive data.  

- Manipulation of vulnerable users through personalised content.  

- Commercial exploitation of inferred psychological vulnerabilities.  

- Excessive monitoring and interference with privacy.    
  The assessment should consider both the likelihood and severity of potential harm.  
  It must also account for the particular vulnerability of children.  
  **4. Measures envisaged to address the risks**  
  Finally, RN must identify safeguards and measures to mitigate the risks.  
  These could include:

<!-- -->

- Data minimisation and storage limitation.  

- Pseudonymisation and encryption.  

- Strict access controls.  

- Measures to improve the accuracy and reliability of inferences.  

- Human oversight where appropriate.  

- Transparency about the operation of SRN.  

- Mechanisms allowing users to challenge or correct inaccurate information.  

- Restrictions preventing health-related inferences from being used for commercial advertising.  

- Regular testing, monitoring and review of the system.    
  The DPIA should be a genuine assessment of risks and safeguards, not simply a document justifying a decision that has already been taken.  
  **D. What happens if high residual risks remain?**  
  This is addressed by **Article 36 GDPR**, which establishes the requirement for prior consultation with the supervisory authority.  
  Article 36(1) provides that where a DPIA indicates that processing would result in a high risk in the absence of measures taken by the controller to mitigate that risk, the controller must consult the competent supervisory authority before processing.  
  In other words, RN cannot simply proceed with SRN because it has completed a DPIA.  
  If the assessment identifies high residual risks that cannot be adequately mitigated, RN must consult the relevant data protection authority before launching the system.  
  Under Article 36(2), the supervisory authority may provide written advice within eight weeks of receiving the consultation request. This period may be extended by six weeks in complex cases.  
  The authority may exercise its investigative and corrective powers under Article 58 GDPR.  
  These include:

<!-- -->

- Issuing warnings or reprimands.  

- Ordering the controller to bring processing into compliance.  

- Imposing a temporary or definitive limitation, including a ban on processing.    
  Accordingly, if the residual risks remain unacceptable, RN cannot lawfully proceed merely by accepting those risks.  
  The system may need to be redesigned, additional safeguards introduced or the proposed processing abandoned.  
  **Conclusion to Question 3**  
  RN must conduct a DPIA before launching SRN under Article 35 GDPR.  
  The requirement follows from the combination of large-scale processing of sensitive health-related data, automated profiling, innovative AI technology and the vulnerability of adolescent users.  
  The DPIA must describe the processing, assess its necessity and proportionality, evaluate risks to adolescents' rights and freedoms, and identify measures to address those risks.  
  If high residual risks remain despite the proposed safeguards, RN must consult the competent supervisory authority before processing under Article 36 GDPR.  
  RN cannot launch SRN simply because it has completed the DPIA: it must ensure that the remaining risks are adequately addressed and that the processing is otherwise lawful.  
  **Principal sources:**

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ul>
<li><p>GDPR, Articles 35(1), 35(3), 35(7), 36 and 58.  </p></li>
<li><p>WP29, Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is likely to result in a high risk (WP248 rev.01), endorsed by the EDPB.  <br />
<br />
<br />
<strong>4. Additional consideration: The EU Artificial Intelligence Act</strong><br />
Although the GDPR and DSA provide the strongest grounds for assessing SRN, the AI Act should also be considered.<br />
Regulation (EU) 2024/1689 establishes rules concerning the development and use of AI systems.<br />
<strong>A. Prohibition of certain emotion-recognition systems</strong><br />
Article 5(1)(f) AI Act prohibits certain AI systems that infer emotions in the workplace or educational institutions, subject to limited exceptions.<br />
However, this prohibition does not automatically apply to SRN because RN operates a social media platform rather than a workplace or educational institution.<br />
Furthermore, the AI Act's definition of an emotion-recognition system in Article 3(39) concerns the identification or inference of emotions or intentions based on biometric data.<br />
SRN's described inputs are browsing patterns, viewing pauses and content interactions. On the facts provided, these are not necessarily biometric data.<br />
Therefore, it would be incorrect to conclude that SRN is automatically prohibited under Article 5(1)(f).<br />
Nevertheless, RN must assess whether its actual technical implementation falls within the AI Act's definitions and classification rules.<br />
<strong>B. General AI governance obligations</strong><br />
RN must also consider the AI Act's requirements concerning AI literacy under Article 4, applicable since 2 February 2025.<br />
Depending on the system's intended purpose and technical characteristics, further obligations may apply.<br />
The AI Act does not, however, provide a general exemption from the GDPR. Compliance with the AI Act does not automatically make the processing of health data lawful.<br />
<strong>Principal source:</strong> Regulation (EU) 2024/1689, Articles 3(39), 4 and 5(1)(f).<br />
<br />
<strong>5. Overall conclusions</strong><br />
The following table summarises the legal position.</p></li>
</ul>
<p><strong>Question</strong></p></td>
<td><p>Conclusion</p></td>
<td><p>Principal legal provisions</p></td>
</tr>
<tr class="even">
<td><p>Q1. Reuse of historical data</p></td>
<td><p>Generally unlawful without an applicable Article 9 exception and an independent Article 6 lawful basis. The proposed reuse is also likely incompatible with the original purpose.</p></td>
<td><p>GDPR Articles 5(1)(b), 6(4), 9</p></td>
</tr>
<tr class="odd">
<td><p>Q2. Legitimate interests</p></td>
<td><p>Potentially available for some ordinary-data processing, but insufficient on its own to justify mental health profiling.</p></td>
<td><p>GDPR Articles 6(1)(f), 9</p></td>
</tr>
<tr class="even">
<td><p>Q2. Clinic advertisements</p></td>
<td><p>Profiling-based advertisements to minors are prohibited. Using inferred health data for advertising also encounters the GDPR's special-category restrictions.</p></td>
<td><p>GDPR Article 9; DSA Articles 26(3), 28(2)</p></td>
</tr>
<tr class="odd">
<td><p>Q3. DPIA</p></td>
<td><p>Mandatory before launching SRN, with assessment also required for processing during development.</p></td>
<td><p>GDPR Article 35</p></td>
</tr>
<tr class="even">
<td><p>Q3. High residual risks</p></td>
<td><p>Prior consultation with the supervisory authority is required. Processing cannot proceed where the risks remain incompatible with the GDPR.</p></td>
<td><p>GDPR Articles 36 and 58</p></td>
</tr>
</tbody>
</table>

**Final assessment**  
The central legal difficulty for RN is that its commercial and protective objectives do not eliminate the enhanced protection afforded to children under EU data protection law.  
Three conclusions are particularly important:  
1. **Purpose limitation and sensitive data:** RN cannot freely repurpose entertainment histories to generate mental health profiles. The fact that the processing is intended to protect adolescents does not remove the requirements of Articles 6 and 9 GDPR.  
2. **Protection against commercial exploitation:** RN's use of inferred mental health conditions to target advertisements at minors is incompatible with the specific protections established by the GDPR and DSA. The beneficial nature of the advertised psychological services does not change this conclusion.  
3. **Preventive risk assessment:** RN must conduct a DPIA before implementation and, if high residual risks remain, consult the supervisory authority before proceeding.  
Ultimately, **SRN's protective purpose may be legitimate, but its implementation must respect the principles of lawfulness, fairness, transparency, necessity and proportionality. Protecting adolescents' mental health cannot become a justification for excessive surveillance or the commercial exploitation of their psychological vulnerabilities.**  
  
**Key legal references for an academic answer**  
The following are the primary sources worth consulting and citing in a university assignment:  
1. <u>[Regulation (EU) 2016/679 ](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)[–](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)[ General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)</u>. Particularly Articles 4, 5, 6, 9, 22, 35, 36 and 58.  
2. <u>[Regulation (EU) 2022/2065 ](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)[–](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)[ Digital Services Act](https://eur-lex.europa.eu/eli/reg/2022/2065/oj?utm_source=chatgpt.com)</u>. Particularly Articles 26, 28, 33, 34 and 35.  
3. <u>[Regulation (EU) 2024/1689 ](https://eur-lex.europa.eu/eli/reg/2024/1689/oj?utm_source=chatgpt.com)[–](https://eur-lex.europa.eu/eli/reg/2024/1689/oj?utm_source=chatgpt.com)[ Artificial Intelligence Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj?utm_source=chatgpt.com)</u>. Particularly Articles 3, 4 and 5.  
4. **WP29, Opinion 06/2014 on the notion of legitimate interests of the data controller under Article 7 of Directive 95/46/EC (WP217).**  
5. **WP29, Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is likely to result in a high risk (WP248 rev.01).**  
6. **EDPB, Guidelines 8/2020 on the targeting of social media users.**  
7. **CJEU, Case C-252/21, Meta Platforms and Others**, concerning the processing of personal data and special categories of personal data by online platforms.  
8. **CJEU, Case C-184/20**, concerning the indirect disclosure of special-category personal data.  
*One important qualification for your final submission:* the strongest legal argument is not simply that RN cannot use legitimate interests. It is that Article 6 and Article 9 GDPR impose cumulative requirements. This distinction is essential to answering Question 2 accurately.
