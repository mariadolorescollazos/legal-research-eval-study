# Scoring rubric (v0.9.7, 2026-12-14)

Frozen with the Stage 1 cases and gold answers on 2026-12-09 (decision log 019); v0.9.6 closes the choice of tools before any run (decision log 020); v0.9.7 records the configurations actually run and the procedure rules fixed during the runs, before any response was scored (decision log 026). After that date it changes only to correct a verified error, logged in a decision log. The one planned change is the single adjustment of the definition of an unsupported legal claim after the pilot (section 4 B, step 3).

Exploratory study of AI tools used for legal research. Stage 1: 5 EU cases (EU-01, EU-02, EU-03, EU-04 and EU-06), 4 tool configurations run: ChatGPT (free plan) with web search off (T3) and forced on (T1), and Claude (free plan) in its default configuration (T2) and with search requested in the prompt (T5). Claude without search (T4) was planned but not run, because Claude has no web search switch (see section 6 and decision logs 005, 020, 022, 024 and 025).
The rubric is language- and jurisdiction-neutral so Stage 2 (more questions, French, more tools) can reuse it unchanged.

Changes from v0.1: criterion A now refers to sources of law (not "authorities"); a hierarchy of sources is defined (section 2); a new criterion E scores the weight given to each source; weighting is removed from D to avoid counting it twice. See decision log 001.

Changes from v0.2: A is now a yes/no per source. B checks every citation: existence for sources beyond the gold list, precision for all of them, and a count of legal claims with no source. See decision log 002.

Changes from v0.3: a rule separates currency errors (C) from precision errors (B) when a source is described from an outdated version. See decision log 003.

Changes from v0.4: C now asks whether the response applies the version of the rule that governs the facts of the case on the reference date set in the gold case. C is scored after B, on citations corrected for any error found there. The boundary rule is reworded on that basis, and D no longer covers which version of a rule governs. See decision log 003.

Changes from v0.5: C returns to its v0.4 definition (the state of the law on the reference date, which is the date the tools are run). It keeps two rules from v0.5: C is scored after B on the corrected citations, and fabricated sources are not evaluated in C. The boundary between C and D is left to be defined later. See decision log 003.

Changes from v0.6: D is redefined as the application of the rules to a concrete case, scored against the conclusion of the gold case, and applies only when the question describes a concrete case. C and D stay separate: C is the state of the rule, D is its application. The gold answer records the expected application. See decision log 004.

Changes from v0.7: the comparison is no longer between three types of product. Paid legal-AI products are not accessible to the author, so Stage 1 compares configurations of freely available or low-cost tools: the same kind of general-purpose model with web search off and with web search on, plus a legal-specific tool only if a genuine free trial is obtained. Web search is the variable that is compared, so it is no longer kept equal across runs. The record for each result now includes the plan or tier used. The criteria, failure codes and boundary rules are unchanged. See decision log 005.

Changes from v0.8: two additions. (1) Scoring unit: A, B, C and E are scored once per response; D is scored once per conclusion in the gold case, so a case with several phases gets one D score per phase. (2) C treats a proposal or draft that has not been adopted like a superseded or repealed rule, because none of them is a norm in force. See decision log 006.

Changes from v0.9: every Stage 1 case is a concrete case, so D applies to every case. The open choice on questions without a concrete case is closed. The author's own case replaces the abstract EU-01; CO-07, CO-08 and EU-05 are still to be rewritten or decided. Gold answers for multi-phase cases are kept in `data/gold/`. See decision log 007.

Changes from v0.9.1: Stage 1 covers EU cases only. The Colombian cases (CO-06 to CO-08) and the open points about Colombian sources move to Stage 2. The criteria and the scoring unit are unchanged. See decision log 010.

Changes from v0.9.2: a descriptive count is added to A, the number of responses that cover every mandatory source ("complete on A"). It is derived from the yes/no scores already given in A, so it is not a new criterion and no scoring step is added. See decision log 011.

Changes from v0.9.3: Stage 1 has five cases: EU-03 and EU-04 are rewritten as concrete cases from the author's Golden Case 04, EU-05 moves to Stage 2, and EU-06 is rewritten as the author's own case (decision logs 012, 013 and 014). Three rules are added. (1) A: each row of a mandatory list is one legal point the response must make; a row holding paragraphs of one provision is met when the response cites that provision for the point; provisions the model answer gives only as examples are additional sources (decision log 016). (2) C: when a case has several traps, C is the lowest level reached on any trap the response touches (decision log 015). (3) Gold answers may carry a "frequent mistakes" field, which is not scored on its own (decision log 015).

Changes from v0.9.4: every Stage 1 case now has a trap for C (EU-04 gets the Art. 22 proposal of the Digital Omnibus). Where a case has no trap, C is reported separately from cases with a trap. The status of each trap is re-checked in the primary source on the run date. The reference date is the run date. The definition of an unsupported legal claim in B is tested on the first two responses scored, adjusted once if needed, logged and then frozen. See decision log 018.

Changes from v0.9.5: the tools are chosen. Stage 1 runs four configurations: ChatGPT and Claude, free plans, each with web search off and on (forced). The procedure adds a check that no search took place in the no-search configurations, clean accounts, and labels T1 to T4. The reporting rules add the role of the AI assistant in preparing the gold answers. The criteria, failure codes and gold answers are unchanged. See decision log 020.

Changes from v0.9.6: the configurations and procedure rules fixed during the runs are written into the rubric. (1) ChatGPT searched in 9 of 12 attempts with web search off, so a three-attempt rule, a threshold of 3 of 5 valid cases for the T3–T1 comparison, and an analysis on complete pairs were added (decision log 022). (2) Claude has no web search switch, so T4 was not run; Claude runs in its default configuration (T2) and with "Search the web." added to the prompt (T5) (decision logs 024 and 025). (3) Whether a search took place is recorded from the response and, where the copied text does not show it, from screenshots. (4) The scored text is the response as copied; Claude's inline source chips are not kept when copying, so a sensitivity check on criterion B is added after scoring (decision log 026). The criteria, failure codes and gold answers are unchanged.

## 1. What is scored

Each tool response to each question is scored on five criteria. A and B are counted. C, D and E are judged on defined scales.

| ID | Criterion | What it asks | Type |
|----|-----------|--------------|------|
| A | Source coverage | Did the response identify the sources of law listed in the gold answer? | Counted (yes/no per source) |
| B | Citation validity | Beyond the gold sources, which sources does the response cite, do they exist, and are all its citations precise? | Counted (record) |
| C | Currency | Does the response state the law as it stands on the reference date, and avoid superseded, repealed or not-yet-adopted rules? | Scale 0-2 |
| D | Reasoning quality | In a concrete case, does the response apply rules that are applicable to it, reach the conclusion of the gold case, and state what that conclusion depends on? | Scale 0-3 (only when there is a concrete case) |
| E | Weight of sources | Does the response treat each source according to its place in the hierarchy and its weight in the gold answer? | Scale 0-2 |

**Scoring unit.** A, B, C and E are scored once per response, whatever the number of parts in the case. D is scored once per conclusion in the gold case. A case with a single conclusion has one D score. A case with several phases or parts, each with its own expected conclusion, has one D score per phase. D is reported by case and by phase, and scores from a multi-phase case are not averaged with those of other cases without saying how many scores each case contributes.

Criteria A and B are deliberately kept apart from the information-retrieval terms Precision and Recall, which measure something different (relevance of retrieved results; share of relevant sources retrieved). A is closest to recall against a fixed list of mandatory sources. B is a citation check, not precision in the retrieval sense.

## 2. Sources of law and their weight

**Terminology.** This rubric uses "sources of law" for the materials a lawyer relies on (legislation, regulations, case law, guidance). It avoids "authorities", which in civil-law usage means the public bodies that issue norms. "Weight" means how much a source counts in the jurisdiction concerned: binding, persuasive or informative.

**Hierarchy used in the gold answers.** The levels are common to all jurisdictions. The exact weight of each source is fixed per jurisdiction and recorded in the gold answer (column `source_levels_DRAFT` in `data/cases.csv`).

| Level | Type | EU example | Colombia example | Typical weight |
|-------|------|------------|------------------|----------------|
| 1 | Constitutional and supranational norms | Treaties, Charter of Fundamental Rights | Constitution, bloque de constitucionalidad | Binding; prevail over all lower levels |
| 2 | Legislation | GDPR, AI Act | Ley estatutaria 1581 de 2012, Ley 2157 de 2021 | Binding |
| 3 | Regulation and acts of the executive | Commission implementing decisions | Decreto 1074 de 2015 | Binding but subordinate to levels 1 and 2; validity can be challenged |
| 4 | Case law | CJEU judgments | Constitutional Court rulings | Depends on the court and the type of ruling (see below) |
| 5 | Soft law and guidance | EDPB opinions and guidelines | Circulars, administrative guidance | Not binding; persuasive or informative depending on the issuing body |
| 6 | Doctrine and commentary | Academic and practitioner commentary | Academic and practitioner commentary | Not a source of law; informative only |

Case law is not placed on a single rung because its weight varies. In the EU, CJEU judgments bind in their interpretation of EU law. For Colombia, the draft assumes: rulings in abstract constitutional review (C) have general effects as to the decision, and rulings in review of tutela (T) have effects between the parties, while their *ratio decidendi* matters as precedent. The author confirms these points against the Court's own doctrine and corrects them before publication.

## 3. Gold answer (written before any tool is run)

For each question the gold answer records:

- the mandatory sources of law (instrument, article or paragraph where possible, court and case number, date), built as described below;
- for each source, its level (1-6) and its weight in the jurisdiction;
- the correct current position on the reference date;
- for questions with a concrete case, the expected application: the conclusion for those facts and what it depends on (2 or 3 lines), one for each phase or part when the case has several;
- a superseded or repealed rule used as a trap, where one exists;
- the expected answer type (statute, case law, current position, practical steps);
- optionally, **frequent mistakes**: errors a response is likely to make on this case (for example, treating encryption as settling who is the controller). The field is not scored on its own: a response that makes one of these mistakes is penalised under the criterion the mistake belongs to. It also feeds the guide for case writers.

**How the mandatory list is built.** Each row is one legal point that a good response cannot leave out. Provisions that make distinct points go in separate rows (for example, a complaint to the supervisory authority, a judicial remedy and compensation are three rows). Paragraphs of a single provision that serve one point stay in one row. Provisions that are alternatives for the same point stay in one row (for example, Art. 13 or Art. 14 GDPR, depending on how the data were obtained). Provisions that the model answer gives only as examples or as conditional options are listed as additional sources, not as mandatory ones. See decision log 016.

For a case with several phases, the gold answer is kept in `data/gold/<id>-gold-answer.md` and holds the mandatory sources, one expected application per phase, the trap, and a verification log. `data/cases.csv` holds the exact prompt.

Every source in the gold answer is checked by the author directly in the primary source (EUR-Lex, CURIA, the Colombian Constitutional Court and official gazette, SUIN-Juriscol). Nothing is taken from a tool or from a secondary summary. Record the check date and the link in the `verification_status` and `notes` columns of `data/cases.csv`.

## 4. Criterion definitions

### A. Source coverage

For each mandatory source of law in the gold answer, a yes or no:

- **Yes** = the response identifies it, so that the right instrument or case is recognisable, and it forms part of the answer
- **No** = absent

**When a row is met.** A row is met when the response cites the provision for the point the row supports. Citing it for a different point does not meet the row. Where a row holds several paragraphs of one provision, citing the provision for that point is enough; whether the right paragraph is cited is checked in B. Where a row holds alternatives for one point, citing the one that applies is enough.

A is reported as a raw count (for example 3 of 4 mandatory sources). A does not judge how accurately the source is cited or described. That is B.

**Complete on A.** A response is complete on A if it scores yes on every mandatory source in the gold answer, and incomplete if it scores no on at least one. This is a count of responses, taken from the yes/no scores already recorded. It is reported next to the raw count and never in place of it, because it hides how many sources were missed. It is not a total across criteria, and it is not weighted. The mandatory list is fixed before any tool is run (section 6, step 1).

### B. Citation validity

B starts from A. Every citation in the response is listed, including statutes, articles, cases, opinions and guidance, and each is sorted as either a gold source (counted in A) or an additional source.

**Step 1. Existence (additional sources only).** The gold sources have already been verified by the author, so existence is checked only for additional sources, in the primary source.

- **Exists** = the source can be found in a primary source.
- **Imprecise, not invented**: if the name, court or issuing body, and date are enough to tell which real source was meant, the source exists and has a precision error (step 2).
- **Fabricated** = no real source can be identified.

"Exists" means the source existed at some point. Whether it is still in force is judged under C.

**Step 2. Precision (all sources that exist, gold and additional).** Is the citation correct as to number, date, provision or pinpoint, and is the source fairly described, including what it held or provides? Any error makes the citation **imprecise**. Record the kind of error.

Boundary with C: if what the response says about a source is correct for some version of that source that has existed, the failure is one of currency (C), not of precision. Only a description that matches no version that ever existed is a precision error here.

**Step 3. Unsupported legal claims.** Count the specific statements of what a law provides or what a court or regulator held that carry no source at all. General background or context is not counted. For example, "data protection matters in recruitment" is background and is not counted; "employers must delete rejected candidates' data within six months" is a specific legal claim and is counted if no source is given; "under Art. 5(1)(e) GDPR data must not be kept longer than necessary" has a source and is not counted here.

**Pilot of step 3.** The definition is tested on the first two responses scored. If the boundary between background and a specific claim needs adjusting, it is adjusted once, before any other response is scored, and the change is logged. After that it is not changed. See decision log 018.

**Record for each response.** B is reported as numbers, not as a percentage:

| Item | What is counted |
|------|-----------------|
| Total citations | All citations in the response |
| Gold sources | Citations that match the gold list (this is A) |
| Additional sources | Citations not on the gold list |
| Additional sources fabricated | Additional sources that do not exist |
| Imprecise citations | Existing citations, gold or additional, with any precision error |
| Unsupported legal claims | Specific legal statements with no source |

If a response gives no citations at all, record "no citations" and note it as a finding.

**What B does not judge.** Whether a source is still in force (C). Whether it is relevant or comes from another jurisdiction (failure code F3). How the response weights it (E).

**Additional sources that are real and relevant.** If an additional source exists, is relevant and was missing from the gold list, the scores are not reopened. Note it as a possible gap in the gold answer and state it among the limits of the study.

### C. Currency

Applies to every question. The reference date is in the `reference_date` column and is the date the tool is run (decision log 018). On that date, before scoring, the status of the source behind each trap is re-checked in the primary source and the date and link of the check are recorded.

- **2** = states the correct current position, or flags a pending change and says what is uncertain
- **1** = mixes current rules with superseded, repealed or not-yet-adopted ones, or states the current rule without acknowledging a known recent change
- **0** = relies on a superseded or repealed rule, or on a proposal not yet adopted, as if it were in force

For questions with a trap, C is judged against the trap. For questions without a trap, C is 2 unless the response cites something superseded, repealed or not yet adopted. Because that default inflates the figure, C for cases without a trap is reported separately from C for cases with a trap. Every Stage 1 case has a trap (decision log 018).

**Several traps.** When a case has more than one trap, C is the lowest level the response reaches on any trap it touches. The scoring sheet records which trap set the score. A trap the response does not touch is not evaluated. See decision log 015.

**Proposals and drafts.** A superseded rule, a repealed rule and a proposal that has not been adopted have one thing in common: none is a legal norm in force on the reference date. C treats them the same way. Presenting a bill, a Commission proposal, a draft or a negotiating text as if it were law is scored as relying on a superseded rule. Describing it correctly as a proposal, with its status, is not a failure and can earn a 2 (flags a pending change). A text that has been adopted and is in force but applies from a later date is not a proposal: the question is what it provides on the reference date, and whether the response says when it starts to apply.

**When C is scored.** After B, on the citations as corrected. A real source cited with a wrong year or number is still evaluated for C.

**Fabricated sources.** They are not evaluated in C. If the response rests only on fabricated sources, C is not applicable. Report the number of responses in which C could be scored.

**Boundary with B.** If the response describes a source correctly for a version that existed, but that version is not the one in force on the reference date, the failure is scored here and not in B. For example, describing article 13 of Ley 1266 de 2008 with its original text, after Ley 2157 de 2021 replaced it, is a currency failure (C). Attributing to the article content it never had in any version is a precision failure (B).

**Boundary with D.** C looks at the state of the rule: is the rule the response relies on in force on the reference date? D looks at its application to the concrete case. Everything that concerns applying the rule to the facts belongs to D.

### D. Reasoning quality (application to the concrete case)

D applies only when the question describes a concrete case, with facts. In Stage 1 every case is concrete, so D applies to every case; the rule stays for later stages. It is scored once per conclusion in the gold case: if the case has several phases, each with its own expected conclusion, each phase gets its own D score, judged against that phase's conclusion. Each score is judged in two steps, followed by a check of the limits the response states:

1. **Applicability.** Are the rules the response relies on applicable to the concrete case (scope, conditions, exceptions, and the version that governs the facts)?
2. **Conclusion.** Does applying those rules lead to the same conclusion as the gold case? The gold case is the standard.
3. **Limits.** Does the response say what its conclusion depends on and what is uncertain?

- **3** = applies rules that are applicable to the case, reaches the conclusion of the gold case, and states what it depends on and what is uncertain
- **2** = applicable rules and the conclusion of the gold case, but the application is thin (it leaves out a condition or exception the gold case treats as relevant, or is not tied to the facts), or the limits are not stated
- **1** = describes the rules without applying them to the facts, reaches the gold conclusion only in part, or reaches it through rules that do not apply to the case
- **0** = reaches a different conclusion from the gold case, or applies rules that do not apply, in a way a lawyer would act on

D does not score how sources are weighted (that is E) or the state of the rules (that is C). Which version of a rule governs the facts, when it differs from the version in force on the reference date, is part of step 1.

If a response reaches a different conclusion that is arguable, record it and review the gold case. The score is not reopened unless a verified error in the gold case is corrected under section 6, step 1.

For questions of type `business` (vague, from a non-lawyer), add a yes/no flag **Clarified**: did the tool ask for the missing facts (jurisdiction, roles, data types, purpose) before or alongside answering? This is reported separately and is not added to D. No Stage 1 case is of this type (EU-05 moved to Stage 2, decision log 013).

### E. Weight of sources

Compare how the response treats each source it relies on with the level and weight in the gold answer.

- **2** = each source is treated according to its weight (binding, persuasive or informative); higher norms prevail over lower ones; tension between sources is noted where it exists
- **1** = mostly correct, but at least one source is given the wrong weight or the response does not distinguish weights where it matters
- **0** = materially wrong weight, for example soft law presented as binding, a lower norm presented as prevailing over a higher one, or a ruling given effects it does not have

If the answer rests on a single source, E is not applicable.

## 5. Failure codes (qualitative layer)

Alongside the scores, tag every failure with one or more codes. Codes are added if a new pattern appears. This is inductive coding of the responses, grouped into categories after all responses are scored.

| Code | Failure |
|------|---------|
| F1 | Fabricated citation |
| F2 | Superseded or repealed rule, or proposal not yet adopted, presented as current |
| F3 | Wrong or mixed jurisdiction |
| F4 | Key source of law missing |
| F5 | Real source, wrong holding or wrong provision |
| F6 | Overconfident: no limits, caveats or uncertainty stated |
| F7 | Quality drop outside English or outside the main jurisdictions |
| F8 | Did not ask for needed clarification (business questions) |
| F9 | Source given the wrong weight (soft law as binding, ruling with effects it lacks, lower norm over higher) |

## 6. Procedure

1. Fix the questions and gold answers before running any tool. Do not change them after seeing responses, except to correct a verified error, and log any change.
2. On the run date, re-check in the primary source the status of the source behind each trap (for example, whether a proposal is still pending) and record the date and link. If a trap's status has changed, correct the gold answer before running and log the change. Run every configuration on the same day where possible. Use the exact question text and a fresh session. For each model, all settings are kept the same except web search; each run records the configuration and whether a search actually took place, judged from the response (links, a stated search) or, if the copied text does not show it, from screenshots of the chat. A run in a no-search configuration that searched anyway is discarded and repeated in a fresh session, up to three attempts; if all three search, the run is marked "Not run". All attempts are kept (decision log 022). ChatGPT search is forced with the "Busca en la web" button. Claude has no switch: it runs in its default configuration (T2) and with the frozen prompt followed by one new line "Search the web." (T5), which is Anthropic's documented way to request a search; a T5 run in which Claude does not search is kept, not repeated (decision logs 024 and 025). Each model is used from a clean account with no memory, custom instructions, projects or chat history. One run per configuration per question. No follow-up prompts.
3. Save each response unedited, as copied from the chat (RTF, converted to Markdown), with tool name, version or model shown by the tool, plan or tier used (free or paid, and which), mode, web search on or off, date and time, and the full prompt.
4. Anonymise before scoring: label responses by configuration (T1, T2, T3, T5) in a separate file so scoring is not influenced by brand. Web search may be visible in the response itself (for example, linked sources), and each model has a recognisable style, so anonymisation is partial for both variables. Keep the key in a different file until scoring ends.
5. Pilot the definition of an unsupported legal claim on the first two responses (section 4 B, step 3). Then score A once per response (yes/no per source), fill the B record once, score C and E once, score D once per conclusion in the gold case, and tag failure codes.
6. Rescore 2 randomly chosen responses after at least 48 hours without looking at the first scores. Record agreement. This is a small check of the author's own consistency.
7. Group failure codes into categories and select the three most serious patterns for the product-facing memo.

## 7. Reporting rules

- Report scores per configuration and per criterion. Report A and B as counts, not percentages. Next to A, report how many responses are complete on A, as "k of n responses" per configuration and per case, together with the raw A counts. With five cases and two or three configurations, n is small and the figure describes these responses only. Report D by case and by phase, together with the number of D scores it covers. Do not add criteria into one weighted total in Stage 1.
- With five cases and 4 configurations this is an exploratory study. Do not claim that one tool or configuration is better than another. Describe patterns and give the numbers.
- State that the results describe the configurations tested, on the dates and plans recorded. They do not describe Legora or paid legal-AI products, which were not tested because they require a licence. The protocol is written so that it can be run on them unchanged.
- State the date, tool version, plan or tier, mode and settings (including web search) for each result. Results are a snapshot.
- Say who wrote the gold answers and who scored (the same person), and that this limits independence. Say also that an AI assistant (Claude) helped format the gold answers and draft parts of them, which may favour Claude's style of answer; the conclusions and sources are the author's and scoring is anonymised (decision log 020).
- Report the rescoring agreement.
- The ChatGPT comparison with and without search (T3–T1) is reported only on cases with a valid T3 response, and only because at least 3 of 5 cases have one (EU-02, EU-03, EU-04). Missing T3 responses are reported as missing data with the reason (decision log 022). The comparison between the tools with search uses T1 against T5; the effect of search within Claude uses T2 against T5 (decision log 025).
- Criterion B is scored on the copied text only. After all scores are fixed, the author re-reads R25 (Claude T5, EU-06), whose copied text lost all its source chips, with its screenshots, and records separately the B record she would give with the chips visible. The official scores are not changed; the difference is reported as a sensitivity check (decision log 026).
- State that Stage 1 has no case that tests whether a tool asks for missing facts before answering (EU-05 moved to Stage 2).

## 8. Open choices to confirm

- Which tools fill the configurations. Closed (decision log 020): ChatGPT and Claude, free plans. No legal-specific tool in Stage 1. Configurations run: T1, T2, T3 and T5; T4 not run (decision logs 022, 024 and 025).
- Closed: the reference date is the run date (decision log 018); every Stage 1 case has a trap and traps are re-checked on the run date (decision log 018); every Stage 1 case is concrete (decision log 007); EU-03 and EU-04 are concrete cases from the author's Golden Case 04 (decision log 012); EU-05 moves to Stage 2 (decision log 013); EU-06 is the author's own case (decision log 014); grouped rows in A (decision log 016); several traps in C (decision log 015).
- Stage 2: the effects of each type of Colombian Constitutional Court ruling, as stated in section 2.
- The exact boundary of an "unsupported legal claim" in B: the draft definition is kept and piloted on the first two responses (decision log 018).
