  
**Legal analysis under EU data protection law**  
Preliminary legal framework  
The central issue in this case is whether My Creative Corner (MCC) and Limitless AI determine, jointly or separately, the purposes and essential means of processing Sophie's personal data when information from MCC is transferred to and used for training Limitless AI's model and providing its commercial art-market intelligence service.  
The relevant legal framework is principally the **General Data Protection Regulation (GDPR), Regulation (EU) 2016/679**, interpreted in light of the Court of Justice of the European Union (CJEU) case law and the European Data Protection Board (EDPB) guidance.  
Three distinctions are particularly important:

1.  **Personal data versus anonymous data:** information does not cease to be personal data merely because it is encrypted or because a person's name is omitted.  

2.  **Controller versus processor:** the classification depends on who actually determines the purposes and essential means of processing, rather than the contractual labels chosen by the parties.  

3.  **Individual versus joint controllership:** two entities may be joint controllers even if they do not have equal influence, access to the data, or responsibility for every stage of processing.    
    Article 4(1) GDPR defines personal data as any information relating to an identified or identifiable natural person. Article 4(7) defines a controller as the person or entity that determines the purposes and means of processing, alone or jointly with others.  
    These definitions must be interpreted functionally, taking account of the actual arrangements and activities of the parties.  
    **Question 1. Can MCC and Limitless AI be considered joint controllers under the GDPR in relation to the processing of Sophie's personal data? What are the legal consequences?**  
    1.1. Is Sophie's information personal data?  
    Before determining whether MCC and Limitless AI are joint controllers, it is necessary to establish whether the information processed constitutes personal data.  
    Under Article 4(1) GDPR, personal data means:  
    Any information relating to an identified or identifiable natural person.  
    The concept is broad. Information can constitute personal data even if it does not contain a person's name. It is sufficient that the person can be identified, directly or indirectly, by reference to an identifier or other factors.  
    In this case, Sophie's profile and portfolio contain several categories of information:

- Her artistic skills and distinctive artistic style.  

- Her educational and professional background.  

- Her exhibition history.  

- Photographs of her artworks.  

- Links to gallery websites and interviews.  

- Information about her literary influences.    
  Taken together, these characteristics may make Sophie identifiable, particularly because some of the information is available on external gallery websites and in publicly accessible interviews.  
  The CJEU confirmed the broad interpretation of personal data in **Nowak (C-434/16)**, holding that information can relate to an individual through its content, purpose or effect.  
  Consequently, the fact that Limitless AI's response does not expressly identify Sophie by name does not necessarily mean that the information is anonymous. If a collector can identify her by combining the artistic characteristics and exhibition references with publicly available information, the generated response may still constitute personal data.  
  The distinction between anonymity and pseudonymisation is particularly important here.  
  Article 4(5) GDPR defines pseudonymisation as processing personal data in such a way that the data can no longer be attributed to a specific data subject without additional information, provided that this additional information is kept separately and subject to appropriate technical and organisational measures.  
  Recital 26 GDPR further establishes that identifiability must be assessed by considering all means reasonably likely to be used by the controller or another person, including the time, costs and available technology.  
  **Application to the encryption arrangements**  
  MCC retains the encryption keys and can link the encrypted records to individual profiles. Accordingly, the information remains personal data for MCC.  
  However, a further question arises concerning Limitless AI.  
  The fact that Limitless AI cannot access the encryption keys does not automatically establish that the information is anonymous in its hands. The relevant question is whether Limitless AI has other reasonably likely means of identifying the individuals concerned.  
  In particular:

<!-- -->

- Sophie's artistic style is distinctive.  

- Her exhibition history is publicly available.  

- Her interviews identify her literary influences.  

- Her portfolio contains combinations of characteristics that may distinguish her from other artists.  

- Limitless AI's model is capable of producing remarkably specific information about her work and exhibition history.    
  These circumstances suggest that re-identification may be possible without access to the encryption keys.  
  Nevertheless, the conclusion depends on the technical and contractual arrangements. If Limitless AI cannot reasonably identify Sophie, either directly or by combining the data with external sources, the information might not constitute personal data in its hands under the recipient-specific approach to identifiability.  
  The CJEU's judgment in **Breyer (C-582/14)** is relevant here. It established that information can constitute personal data where the recipient has legal means reasonably likely to be used to obtain additional information enabling identification, even if that recipient does not itself possess all the identifying information.  
  **Interim conclusion:** Sophie's information is personal data for MCC. It is also likely to be personal data for Limitless AI, given the distinctive characteristics of the information and the availability of external sources. However, this second conclusion requires an assessment of the actual possibilities of identification.  
  **1.2. Who determines the purposes and means of processing?**  
  Article 4(7) GDPR defines a controller as the natural or legal person that determines the purposes and means of processing, alone or jointly with others.  
  The controller is therefore identified by examining who exercises actual influence over:

<!-- -->

- **The purposes:** why personal data is processed.  

- **The means:** how the processing is carried out, particularly its essential means.    
  The EDPB's *Guidelines 07/2020 on the concepts of controller and processor in the GDPR* provide the principal interpretative guidance.  
  According to these Guidelines, the determination of purposes and means may arise from legal provisions, explicit decisions or factual circumstances. The assessment must reflect the actual activities of the parties rather than simply their contractual descriptions.  
  In the present case, the two entities have different but potentially complementary roles.  
  **MCC's role**  
  MCC determines the purposes and essential means of operating its professional networking platform. It decides which functionalities are offered, what information users can upload, and how profiles and portfolios are organised.  
  Importantly, MCC has identified a commercial opportunity in centralising information about emerging artists and small galleries and making that information available to third parties for a fee.  
  This suggests that MCC is not merely providing a neutral technical infrastructure. It may independently determine that users' information should be commercially disclosed and made available for purposes beyond professional networking.  
  MCC therefore appears to qualify as a controller under Article 4(7) GDPR, at least in relation to collecting, organising and disclosing the information.  
  **Limitless AI's role**  
  Limitless AI receives the information and uses it to train its LLM.  
  It also determines the commercial functionality of its service, including the provision of specialised information about the emerging primary art market to collectors, curators and larger galleries.  
  It therefore determines at least some of the purposes and essential means of the subsequent processing.  
  The fact that MCC is only one of several data sources used by Limitless AI does not prevent the latter from being a controller. A controller does not have to obtain all its data from a single source or exercise exclusive control over the processing.  
  Similarly, Limitless AI's lack of access to the encryption keys does not necessarily exclude controller status. Access to personal data is not a prerequisite for being a controller.  
  **1.3. Can the two entities be joint controllers?**  
  Article 26 GDPR establishes the concept of joint controllers. It applies where two or more controllers jointly determine the purposes and means of processing.  
  The CJEU has interpreted this concept broadly.  
  Three particularly relevant judgments are:  
  **1. Wirtschaftsakademie Schleswig-Holstein (C-210/16)**  
  The CJEU held that the administrator of a Facebook fan page could be considered a joint controller with Facebook because the administrator influenced the processing of visitors' personal data through the selection of parameters and target audiences.  
  The judgment demonstrates that joint controllership does not require equal influence over processing.  
  **2. Fashion ID (C-40/17)**  
  This judgment is particularly relevant to MCC and Limitless AI.  
  Fashion ID embedded a Facebook social plug-in on its website, resulting in the collection and transmission of visitors' personal data to Facebook.  
  The CJEU held that Fashion ID could be a joint controller with Facebook in relation to the collection and transmission of personal data, because both parties influenced the purposes and means of those processing operations.  
  However, the Court clarified that Fashion ID could not automatically be considered a joint controller for subsequent processing operations carried out by Facebook for purposes that Fashion ID did not determine.  
  This distinction is essential in the present case.  
  MCC and Limitless AI may be joint controllers in relation to the transfer of information and its use for AI training if they jointly determine the purposes and essential means of those operations. However, they should not automatically be considered joint controllers for every subsequent use of the LLM or every processing activity performed by Limitless AI.  
  **3. Jehovah's Witnesses (C-25/17)**  
  The CJEU confirmed that joint controllership does not require a formal agreement between the parties or equal responsibility for processing.  
  It is sufficient that their decisions are complementary and have a tangible influence on the determination of the purposes and means of processing.  
  The EDPB Guidelines 07/2020 further explain that joint determination may result from:

<!-- -->

- Common decisions, where two parties make decisions together.  

- Converging decisions, where separate decisions complement each other and have a tangible impact on the processing.    
  The parties must nevertheless have some influence over the determination of the purposes and means.  
  **1.4. Application to MCC and Limitless AI: three possible scenarios**  
  The facts expressly leave unspecified how MCC and Limitless AI establish their data-sharing arrangements. This prevents a definitive conclusion that they are joint controllers.  
  Three scenarios should therefore be distinguished.  
  **Scenario A: MCC independently decides to commercialise the data**  
  MCC decides independently to collect, organise and disclose users' information to third parties for commercial purposes.  
  Limitless AI independently obtains the information and determines how to use it to train its LLM and provide its subscription service.  
  Likely separate controllers  
  In this scenario, MCC and Limitless AI are likely to be independent controllers for their respective processing activities.  
  Their processing operations are connected, but this alone does not establish joint determination of purposes and means.  
  **Scenario B: Limitless AI requests particular categories of information**  
  Limitless AI specifies the types of information it needs, while MCC independently decides whether and how to disclose that information.  
  Joint controllership requires further assessment  
  A request for data alone does not establish joint controllership. However, if Limitless AI's requests and MCC's decisions form complementary decisions that jointly determine the purposes and essential means of the processing, Article 26 may apply.  
  If Limitless AI merely determines its own subsequent processing and MCC independently determines the disclosure, the entities may instead be separate controllers.  
  **Scenario C: MCC and Limitless AI jointly establish the data-sharing arrangement**  
  Both parties agree on the commercial objective of exploiting information about emerging artists, determine the categories of information to be transferred and establish how the information will be used to train the AI model and provide the art-market intelligence service.  
  Likely joint controllers  
  In this situation, the parties exercise complementary influence over the purposes and essential means of processing.  
  They would therefore qualify as joint controllers under Article 26 GDPR, at least in relation to the processing operations they jointly determine.  
  **1.5. Legal consequences of joint controllership**  
  If MCC and Limitless AI are found to be joint controllers, several important legal consequences follow.  
  **A. Joint controller arrangement – Article 26 GDPR**  
  The parties must transparently determine their respective responsibilities for complying with the GDPR.  
  In particular, their arrangement must allocate responsibility for:

<!-- -->

- Providing information to data subjects under Articles 13 and 14.  

- Responding to requests to exercise data subject rights under Articles 15–22.  

- Ensuring that the processing has a valid legal basis under Article 6.  

- Implementing appropriate technical and organisational measures.  

- Complying with the relevant security and accountability obligations.    
  The arrangement must reflect the parties' actual roles and relationships with data subjects.  
  Its essence must be made available to Sophie and other affected data subjects.  
  **B. Rights of data subjects – Article 26(3) GDPR**  
  Importantly, the allocation of responsibilities between joint controllers cannot restrict the rights of data subjects.  
  Article 26(3) provides that Sophie may exercise her rights under the GDPR against each of the joint controllers, irrespective of the arrangements made between them.  
  Consequently, MCC cannot simply direct Sophie to Limitless AI, or vice versa, where both are joint controllers.  
  **C. Lawfulness and transparency**  
  Joint controllership does not itself provide a legal basis for processing.  
  The parties must still identify a valid legal basis under Article 6 GDPR.  
  For example, they might seek to rely on legitimate interests under Article 6(1)(f). However, this requires demonstrating:

1.  A legitimate interest pursued by the controller.  

2.  That the processing is necessary to achieve that interest.  

3.  That the interests or fundamental rights and freedoms of the data subject do not override that interest.    
    The commercial value of information about emerging artists does not automatically satisfy this test.  
    The reasonable expectations of users are particularly relevant. Sophie provided her portfolio for professional networking purposes. It is therefore necessary to consider whether she could reasonably expect her information to be used to train a commercial AI model and provide paid intelligence services to third parties.  
    Purpose limitation under Article 5(1)(b) GDPR is also relevant. Processing for a purpose other than the original purpose requires an assessment of compatibility or an appropriate new legal basis.  
    Furthermore, Articles 13 and 14 require transparent information about the purposes of processing, recipients or categories of recipients, and other relevant information. If the data are obtained from MCC and subsequently disclosed to Limitless AI, the applicable transparency obligations must be assessed at each relevant stage.  
    **D. Accountability and security**  
    Under Articles 5(2) and 24 GDPR, controllers must be able to demonstrate compliance with the GDPR.  
    They must also implement appropriate security measures under Article 32.  
    Where processing is likely to result in a high risk to individuals' rights and freedoms, a data protection impact assessment may be required under Article 35.  
    **E. Liability – Article 82 GDPR**  
    Article 82 GDPR provides for compensation where a person suffers material or non-material damage as a result of an infringement of the GDPR.  
    Under Article 82(4), where more than one controller or processor is involved in the same processing and is responsible for the damage, each may be held liable for the entire damage to ensure effective compensation.  
    Article 82(5) provides for a right of recourse between the responsible entities, according to their respective responsibility for the damage.  
    Importantly, joint controllership does not automatically mean that both entities are liable for every infringement. Liability requires the conditions in Article 82 to be satisfied.  
    **Conclusion on Question 1**  
    MCC and Limitless AI can be considered joint controllers, but only if their decisions jointly determine the purposes and essential means of the relevant processing operations.  
    MCC appears to be a controller because it determines the purposes and means of operating its platform and may independently decide to commercialise users' information. Limitless AI also appears to be a controller because it determines the purposes and means of its AI training and commercial art-market intelligence services.  
    However, the facts do not establish whether their data-sharing arrangement involves common or converging decisions. If MCC independently decides to disclose the information and Limitless AI independently determines its subsequent use, they are more likely to be separate controllers. If they jointly determine the purposes and essential means of the transfer and AI training, they may qualify as joint controllers under Article 26 GDPR.  
    The distinction is operation-specific: joint controllership may apply to the collection and transfer or AI-training operations without necessarily extending to every subsequent activity of Limitless AI.  
    **Question 2. How relevant are the public statements made by MCC and Limitless AI, as well as the provisions in their Terms and Conditions, when determining their potential status as (joint) controllers?**  
    2.1. The actual role of the parties prevails over contractual labels  
    The starting point is that the definitions of controller and processor in Article 4(7) GDPR are autonomous concepts of EU law.  
    Consequently, parties cannot determine their GDPR status simply by declaring in a contract that they are not controllers.  
    The CJEU has consistently adopted a functional approach, examining the actual circumstances of the processing and the influence exercised by the parties over its purposes and means.  
    In **Wirtschaftsakademie (C-210/16)**, the Court emphasised that the concept of joint controllership must be interpreted broadly to ensure effective protection of data subjects.  
    Similarly, in **Jehovah's Witnesses (C-25/17)**, the Court confirmed that joint controllership does not depend on a formal agreement between the parties. It can arise from their factual conduct and complementary decisions.  
    The EDPB Guidelines 07/2020 also make clear that the allocation of roles must reflect the actual circumstances rather than the contractual terminology adopted by the parties.  
    Therefore, MCC's statement in its Terms and Conditions that it does not act as a data controller cannot exclude its controller status if, in practice, it determines the purposes and means of processing.  
    Indeed, MCC's commercial decision to centralise and sell information about emerging artists suggests that it exercises independent influence over the processing of personal data.  
    The fact that users voluntarily decide whether to join the platform and what information to share does not change this conclusion.  
    Users determine whether to provide information, but this does not mean they determine the purposes and essential means for which MCC subsequently processes that information.  
    In other words, **the autonomy of users in providing personal data does not eliminate the responsibility of the entity that determines how those data are processed.**  
    **2.2. Limitless AI's statement that it does not access personal data because the information is encrypted**  
    Limitless AI argues that it does not access personal data from MCC because the information it receives is encrypted and it does not possess the encryption keys.  
    This statement raises two separate legal questions.  
    **First: Does encryption mean that the information is no longer personal data?**  
    No, not necessarily.  
    Encryption is a security measure, not automatically a process of anonymisation.  
    Where the encrypted information can still be linked to an individual using additional information, it may remain personal data within the meaning of Article 4(1) GDPR.  
    In this case, MCC retains the encryption keys and can link the information to Sophie's profile.  
    Consequently, the information remains personal data in MCC's hands.  
    As regards Limitless AI, the analysis is more nuanced. Its lack of access to the keys is relevant, but not decisive. The possibility of identifying Sophie through other reasonably available means must also be considered.  
    This follows from Recital 26 GDPR and the CJEU's reasoning in **Breyer (C-582/14)**.  
    The availability of public information about Sophie's artistic style, education, exhibitions and interviews is particularly important. Such information could potentially enable Limitless AI or its customers to identify her without decrypting the original records.  
    Furthermore, the fact that the model produces a detailed description of her work and exhibition history suggests that the information retains characteristics that may relate to an identifiable person.  
    It is therefore necessary to distinguish between:

- Encryption that prevents unauthorised access but leaves the information identifiable through other means.  

- Effective anonymisation that makes identification no longer reasonably likely.    
  Only the latter would remove the information from the scope of the GDPR.  
  **Second: Does the lack of access to encryption keys exclude controller status?**  
  Again, no.  
  The definition of controller in Article 4(7) GDPR does not require an entity to have direct access to personal data or possess the technical ability to decrypt them.  
  What matters is whether the entity determines the purposes and essential means of the processing.  
  The judgment in **Fashion ID (C-40/17)** is particularly relevant. The CJEU recognised joint controllership in circumstances involving the collection and transmission of personal data to another entity, even though the parties did not exercise identical control over the subsequent processing.  
  Accordingly, Limitless AI cannot avoid potential controller status merely by arguing that MCC retains the encryption keys.  
  If Limitless AI determines that the information should be used to train its AI model and provide a commercial intelligence service, it may qualify as a controller for those purposes.  
  Its lack of technical access may nevertheless be relevant when assessing the extent of its responsibilities and whether the information constitutes personal data in its hands.  
  **2.3. The evidential relevance of public statements**  
  The public statements made by MCC and Limitless AI are not legally irrelevant. However, they should be treated as evidence of the parties' understanding and description of their arrangements, rather than as determinative legal conclusions.  
  For example:

<!-- -->

- MCC's statement that users independently decide whether to provide information may provide evidence about how the platform is presented to users.  

- Limitless AI's statement that it does not access personal data because of encryption may provide evidence about its technical arrangements and access restrictions.  

- MCC's commercial decision to sell data and Limitless AI's decision to use those data for AI training may indicate that both entities exercise influence over the processing.    
  Nevertheless, the competent supervisory authority or court must examine the actual processing activities.  
  The parties' own legal characterisation cannot override the objective requirements of Article 4(7) GDPR.  
  It is therefore possible that an entity publicly denies being a controller but nevertheless qualifies as one under the GDPR.  
  Equally, a party's assertion that it does not access personal data does not establish that the information is anonymous.  
  The distinction between technical access, identifiability and determination of purposes and means must be maintained.  
  **2.4. Can the Terms and Conditions exclude joint controllership?**  
  No.  
  A contractual provision stating that MCC does not act as a controller cannot override the GDPR where the factual circumstances establish otherwise.  
  However, contractual arrangements can still be relevant evidence when determining the actual relationship between the parties.  
  For example, an agreement between MCC and Limitless AI could help establish:

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ul>
<li><p>Which entity determines the purposes of the processing.  </p></li>
<li><p>Which entity selects the categories of personal data to be disclosed.  </p></li>
<li><p>Whether Limitless AI requests particular categories of information.  </p></li>
<li><p>Whether the parties jointly determine the data-sharing arrangements.  </p></li>
<li><p>Whether Limitless AI acts on MCC's instructions or pursues its own commercial purposes.  <br />
The content of such agreements is therefore relevant to identifying the parties' actual roles.<br />
It is important to distinguish between two situations.<br />
<strong>Situation 1: A contractual disclaimer</strong><br />
If MCC simply declares in its Terms and Conditions that it is not a controller, despite independently determining the purposes and means of processing, the declaration has no power to exclude its GDPR obligations.<br />
<strong>Situation 2: A genuine allocation of responsibilities</strong><br />
If MCC and Limitless AI have a genuine agreement allocating responsibilities in accordance with their actual activities, that agreement may be relevant.<br />
For instance, Article 26 GDPR expressly requires joint controllers to establish an arrangement allocating their respective responsibilities.<br />
However, even an Article 26 arrangement does not create or eliminate joint controllership by itself. The parties' actual involvement in determining the purposes and means remains decisive.<br />
Similarly, if Limitless AI genuinely acts only as a processor on behalf of MCC, the relationship may instead fall under Article 28 GDPR.<br />
However, this would require Limitless AI to process personal data on behalf of MCC and under its documented instructions, without independently determining the purposes of processing.<br />
Given that Limitless AI develops its own AI model and offers its own paid commercial service, it appears unlikely that it acts exclusively as a processor.<br />
Its independent commercial objectives suggest that it is at least a controller for the processing operations associated with its own AI services.<br />
<strong>2.5. Overall conclusion on Question 2</strong><br />
Neither the public statements nor the Terms and Conditions are decisive in determining whether MCC and Limitless AI qualify as controllers or joint controllers.<br />
The GDPR adopts a substantive, functional approach. The relevant question is who actually determines the purposes and essential means of processing.<br />
MCC's declaration that it is not a controller cannot exclude its status where it independently determines how users' personal data are collected, organised and commercially disclosed.<br />
Likewise, Limitless AI's statement that it does not access personal data because the information is encrypted does not automatically exclude either the existence of personal data or its potential controller status.<br />
Encryption may be relevant to the identifiability assessment, particularly if Limitless AI genuinely lacks any reasonably likely means of re-identification. However, the availability of external information about Sophie makes it necessary to investigate this possibility further.<br />
Ultimately, the parties' contractual and public statements can be used as evidence, but they cannot override the actual circumstances of processing or the autonomous definitions contained in Article 4 GDPR.<br />
<strong>3. Summary of the principal legal sources</strong><br />
The following sources provide the legal basis for the analysis and are particularly useful for an academic or legal assignment.<br />
<strong>A. Legislation</strong></p></li>
</ul>
<p>Source</p></td>
<td><p>Relevance</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Article 4(1)</p></td>
<td><p>Definition of personal data.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Article 4(5)</p></td>
<td><p>Definition of pseudonymisation.</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Article 4(7)</p></td>
<td><p>Definition of controller.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Article 4(2)</p></td>
<td><p>Definition of processing.</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Recital 26</p></td>
<td><p>Identifiability and anonymous information.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Article 5</p></td>
<td><p>Principles of processing, including purpose limitation and accountability.</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Article 6</p></td>
<td><p>Lawfulness of processing and legal bases.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Articles 12–14</p></td>
<td><p>Transparency and information obligations.</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Article 24</p></td>
<td><p>Controller's responsibility.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Article 26</p></td>
<td><p>Joint controllers and allocation of responsibilities.</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Article 28</p></td>
<td><p>Processor arrangements.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Article 32</p></td>
<td><p>Security of processing.</p></td>
</tr>
<tr class="even">
<td><p>GDPR, Article 35</p></td>
<td><p>Data protection impact assessments.</p></td>
</tr>
<tr class="odd">
<td><p>GDPR, Article 82</p></td>
<td><p>Right to compensation and liability.</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
</tbody>
</table>

Official legislation: <u>[Regulation (EU) 2016/679 ](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)[–](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)[ General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj?utm_source=chatgpt.com)</u>.  
**B. CJEU case law**

|                                                           |                                                                                                                        |
|-----------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Case                                                      | Principal legal principle                                                                                              |
| C-582/14, *Breyer* (2016)                                 | Identifiability does not require the controller to possess all identifying information itself.                         |
| C-210/16, *Wirtschaftsakademie Schleswig-Holstein* (2018) | Joint controllership can exist despite unequal influence over processing.                                              |
| C-40/17, *Fashion ID* (2019)                              | Joint controllership is operation-specific and does not automatically extend to subsequent processing.                 |
| C-25/17, *Jehovah's Witnesses* (2018)                     | Joint controllership does not require a formal agreement or equal responsibility.                                      |
| C-434/16, *Nowak* (2017)                                  | Broad interpretation of personal data; information can relate to an individual through its content, purpose or effect. |

The judgments can be located through the <u>[CJEU official case-law database](https://curia.europa.eu/jcms/jcms/j_6/en/?utm_source=chatgpt.com)</u>.  
**C. EDPB guidance**  
EDPB, Guidelines 07/2020 on the concepts of controller and processor in the GDPR, Version 2.0, adopted on 7 July 2021.  
This is particularly important for the two questions because it explains:

||
||
||

<table>
<tbody>
<tr class="odd">
<td><ul>
<li><p>How to identify controllers based on actual factual circumstances.  </p></li>
<li><p>The distinction between determining purposes and determining means.  </p></li>
<li><p>The concept of common and converging decisions.  </p></li>
<li><p>Why joint controllers do not need equal influence over processing.  </p></li>
<li><p>Why contractual arrangements cannot override the actual allocation of decision-making power.  </p></li>
<li><p>Why joint controllership must be assessed separately for different processing operations.  <br />
Official document: <u><a href="https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-072020-concepts-controller-and-processor-gdpr_en?utm_source=chatgpt.com">EDPB Guidelines 07/2020</a></u>.<br />
<br />
<strong>4. Final conclusions</strong><br />
The answers to both questions can be condensed as follows:</p></li>
</ul>
<p><strong>Question</strong></p></td>
<td><p>Conclusion</p></td>
</tr>
<tr class="even">
<td><p>Question 1: Joint controllership</p></td>
<td><p>MCC and Limitless AI may be joint controllers if they jointly determine the purposes and essential means of transferring and processing Sophie's personal data. The available facts do not establish this conclusively.</p></td>
</tr>
<tr class="odd">
<td><p><strong>Question 1: Legal consequences</strong></p></td>
<td><p>If Article 26 applies, they must transparently allocate their GDPR responsibilities, facilitate the exercise of data subject rights, and comply with the applicable controller obligations. Article 82 may also create joint and several liability where its conditions are met.</p></td>
</tr>
<tr class="even">
<td><p><strong>Question 2: Public statements</strong></p></td>
<td><p>The statements are potentially relevant evidence but do not determine GDPR status. The actual processing arrangements prevail.</p></td>
</tr>
<tr class="odd">
<td><p><strong>Question 2: Terms and Conditions</strong></p></td>
<td><p>MCC cannot contractually exclude its controller status if it actually determines the purposes and means of processing.</p></td>
</tr>
<tr class="even">
<td><p><strong>Encryption</strong></p></td>
<td><p>Encryption does not automatically anonymise information. Its effect depends on whether identification remains reasonably possible, including through external information.</p></td>
</tr>
</tbody>
</table>

**The most important distinction in this case is between joint controllership and independent controllership.** The fact that MCC supplies information and Limitless AI uses it does not, by itself, establish joint controllership. What matters is whether their respective decisions converge in determining the purposes and essential means of the relevant processing.  
Equally, the absence of encryption keys does not automatically remove Limitless AI from the scope of the GDPR or exclude controller status. The actual possibilities of identification and the extent of its decision-making power must be examined separately.  
*One final point worth emphasising:* Sophie’s reasonable expectations are particularly important when assessing the lawfulness of the processing. Providing a portfolio for professional networking is not necessarily an expectation that the information will subsequently be used to train a commercial AI model and supply market intelligence to paying subscribers. This issue remains relevant even if MCC and Limitless AI ultimately qualify as independent rather than joint controllers.  
