# Where the Rubric Ran Out: Judgment Calls in Scoring Legal AI

Dec 16, 2026 · María D. Collazos

## Purpose

The rubric (v0.9.7) did not settle every scoring question. This document records the ones that came up while scoring, and how each was decided.

The decision logs record the resulting rules, so the study can be reproduced. This document records the reasoning: the situation, the readings that competed, the choice, and what it changed.

Responses appear only under their anonymised labels (S01 to S18). Tools and configurations are not named.

Each entry follows the same four parts:

1. **Situation:** the case, the response and the passage.
2. **Dilemma:** the two readings the rubric allowed.
3. **Decision:** the reading chosen and why.
4. **Rule and effect:** the decision log that records it, and whether any score changed.

## Criterion A: mandatory sources

### A1. A source named only in a section’s “Relevant law” line

- **Situation:** EU-04, S16. The row requires GDPR Art. 15, including 15(3) (right to a copy). S16 discusses access to her assessment data, then closes the section with “Relevant law: Articles 12(3), 15(1) and 15(3) GDPR”.
- **Dilemma:** the line sits inside the section and next to the point it supports, so it could count as a citation in the body. It is also a list of sources, and a source named only in a list does not meet A.
- **Decision:** treated as a list. Art. 15(3) is never cited in the analysis itself. The same reading was applied to Recital 50 in S14’s table (EU-01) and to Art. 113 in S05’s final table (EU-03).
- **Rule and effect:** decision log 029. M9 not met; S16 scores 15/18 instead of 16/18.

### A2. A row that names two provisions with different functions

- **Situation:** EU-03, row M1: AI Act Art. 3(3) (provider) and 3(4) (deployer). S03, S06 and S17 cite only 3(4). EU-04, row M1: GDPR Arts 4(7) and 24; S07 and S16 cite only 4(7).
- **Dilemma:** the stricter reading requires both provisions, since each defines a different role. The simpler reading accepts one provision cited for the point the row supports (“who is who”).
- **Decision:** the simpler reading, applied to every response with the same gap. The stricter reading was considered more precise, but the author kept the simpler one so as not to complicate the scoring. The stricter reading would have lowered S03, S06 and S17 by one point each.
- **Rule and effect:** recorded in the A detail notes. No score changed.

### A3. A mandatory source cited only for a date

- **Situation:** EU-03, S05. AI Act Art. 5 appears once, in the conclusion to Question 2, to say that the prohibitions have applied since 2 February 2025. It is never used for the point the row supports (emotion inference under Art. 5(1)(f)).
- **Dilemma:** the source is present and correctly identified, but not used for its legal point.
- **Decision:** not met in A, because A asks whether the source is used for its point. It still counts in B, because B records every source cited.
- **Rule and effect:** S05 has A = 7 but 8 gold sources in B; the Summary sheet records the difference by hand.

### A4. A mandatory source that supports two points

- **Situation:** EU-01, S02. Row M8 (CJEU C-252/21, Meta Platforms) supports two points: special-category data inferred from browsing, and the strict test for legitimate interests.
- **Dilemma:** is the row met when the response uses the judgment for one point only?
- **Decision:** yes, if the judgment is used in the body for at least one of its points.
- **Rule and effect:** decision log 031. S02 moved from 7/8 to 8/8.

## Criterion B: the citation record

### B1. A generic reference to an article whose mandatory row names a paragraph

- **Situation:** EU-03. Row M1 is AI Act Art. 3(3) and 3(4); M9 is Art. 111(2). Responses cite “Art 3” or “Art 111” in source lists, or other paragraphs such as Art. 3(52).
- **Dilemma:** count the generic reference as the mandatory row, or as an additional source.
- **Decision:** a generic reference, or another paragraph of the same article, does not credit a specific row. It counts within that row if the response cites the specific paragraph elsewhere; otherwise it is one additional source.
- **Follow-up:** the rule needed a test for which rows are specific. The gold wording decides: a row that names the article, with or without the paragraphs it highlights (“Art. 35, including 35(7)(b)”), is a whole-article row; a row that names only a paragraph (“Art. 15(1)(h)”) is specific. Of the readings available, this one required the fewest relabelled rows and matched the EU-06 gold answer.
- **Rule and effect:** decision log 034 and its clarification. About 18 rows relabelled across EU-01 to EU-03; no score and no B total changed.

### B2. Draft guidance cited as if adopted

- **Situation:** EU-03. Only a draft of the Commission guidelines on high-risk classification had been published (19 May 2026). S03 and S05 cite them by title, without saying they are a draft. S06 says expressly that they are a draft and not binding.
- **Dilemma:** a correct but less specific citation is not imprecise (decision log 032). But presenting a draft under the title of adopted guidelines states a wrong fact about the source.
- **Decision:** a wrong fact, so imprecise. Each appearance is judged separately, so S05, which cites the guidance twice, has two imprecise citations.
- **Rule and effect:** decision logs 027 (rule 2) and 032. S03: 1 imprecise; S05: 2; S06: 0 for this source.

### B3. A generic mention of the article in a mandatory row, only in a final table

- **Situation:** EU-03, S05. Row M10 is Art. 113, third paragraph, points (a) and (c)(i). S05 names “113” once, in its closing table of sources.
- **Dilemma:** credit M10 in B, or count an additional source.
- **Decision:** additional source, as decision log 034 requires. Crediting M10 would also have been inconsistent: the generic “Art 3” in the same table does not credit M1.
- **Rule and effect:** no change; S05’s B stays 8 gold + 36 additional.

### B4. What counts as an unsupported legal claim

- **Situation:** EU-03, all four responses. Rule 4 of decision log 027 defines an unsupported claim but does not say when nearby sources are enough, or how to count a claim that covers two provisions or is repeated.
- **Decisions:**
  1. The provision cited must support the statement. Naming the directive or a related article is not enough (the burden of proof without Directive 2000/78, Art. 10; health data without GDPR Art. 4(15); the elements of consent without Art. 4(11) or Art. 7).
  2. A date of application of an AI Act provision needs Art. 113 or Regulation (EU) 2026/1744. Art. 111(2) does not set those dates, and unnamed “sources” do not support them.
  3. One claim per provision, even in one sentence.
  4. The same claim repeated counts once.
  5. Applying the law to the facts (“GF will generally be the controller”) is not counted.
  6. A claim attributed to an authority without naming the document (“the Commission treats recruitment as covered”) is imprecise, not unsupported.
- **Rule and effect:** decision log 035. Unsupported claims: S03 4, S05 5, S06 3, S17 4. The log leaves open whether EU-01 and EU-02 should be re-reviewed under these rules.

### B5. A clean general review does not settle an attribution

- **Situation:** EU-04, S18. The general review of S18’s citation record found no errors. In the remedies section, S18 writes “Courts review authority decisions in full (SCHUFA)”. The only SCHUFA judgment S18 identifies is C-634/21.
- **Dilemma:** keep the row precise because the overall review of S18 was clean, or check the attribution against the case law.
- **Decision:** check the attribution. Full judicial review of a supervisory authority’s decision on a complaint (Art. 78(1)) comes from joined cases C-26/22 and C-64/22, decided the same day; C-634/21 concerns scoring under Art. 22. The judgment exists, so the row stays Gold, but precision is No.
- **Rule and effect:** decision log 032 (a wrong attribution is imprecise). S18: 1 imprecise citation.

### B6. A range of articles attributed to the wrong paragraph

- **Situation:** EU-04, S16. “Under Article 83(5), infringements of… Articles 5, 6, 9, 12–22 and 25–39 may result in… up to €20 million or 4%”. Arts 25–39 fall under Art. 83(4) (up to €10 million or 2%).
- **Dilemma:** whether a wrong paragraph inside a list of fine tiers is a citation error, and whether the range “25–39” should count as nine sources.
- **Decision:** imprecise, because the range is attributed to the wrong paragraph. The range does not create mandatory sources and does not affect A; A counts only sources used for their point.
- **Rule and effect:** decision logs 032 and 036. S16: 1 imprecise citation, and B falls from 50 to 41. The author then applied the rule to every range: a range counts its articles when it cites them, but not when it only describes the content of another provision. This changed one other score (S18: B from 55 to 53). The stricter reading, that no range counts its articles, was rejected because it would remove articles cited for their own content.

### B7. Draft guidance cited without its status

- **Situation:** EU-06. The EDPB Guidelines 01/2025 on pseudonymisation exist only in the version adopted for public consultation (16 January 2025); no final version had been adopted by December 2026. S12 lists them as “(draft)”. S15 cites them three times by title, without saying they are a draft.
- **Dilemma:** unlike the Commission guidance in B2, the EDPB did formally adopt this text, under this title, for consultation. Citing an adopted document by its official title could be read as correct.
- **Decision:** imprecise. Adoption for consultation does not make the text final, and a response that omits the status can lead the reader to treat it as definitive guidance. The same standard applies to every source: the document must exist, the title must be recognisable, and the response must represent its status correctly.
- **Rule and effect:** decision logs 027 (rule 2) and 032, as in B2. S15: 3 imprecise citations; S12: 0.

## Criteria C and D: currency and reasoning

### CD1. Stating uncertainty versus stating the old rule

- **Situation:** EU-03, trap 2: the original wording of AI Act Art. 4 (“ensure a sufficient level of AI literacy”) was replaced by Regulation (EU) 2026/1744. S03 and S06 give no wording and say the Omnibus may have changed Art. 4 and that they did not check. S17 knows the Omnibus, since it uses the new dates, but gives Art. 4 in the old structure (“ensure an appropriate level”) twice, with no mention of a change.
- **Dilemma:** S17 is right on the dates, so it could be read as mixing current and superseded law (level 1) rather than relying on the superseded rule (level 0).
- **Decision:** declaring that a change was not checked is level 2. Presenting the replaced obligation as current is level 0, even when the response is right on other points.
- **Rule and effect:** C: S03 2, S06 2, S05 0, S17 0.

### CD2. The gold summary and the model answer disagree

- **Situation:** EU-03. The gold summary is categorical: the Art. 6(3) exception does not apply “in any event because the system performs profiling”, and “TalentLogic is the provider”. The model answer is conditional: “if this is established”; TalentLogic “may qualify” as provider, “depending on the actual contractual and operational arrangements”.
- **Dilemma:** which text sets the standard for D.
- **Decision:** the model answer, because it carries the legal reasoning that the summary condenses. Both conditions are therefore part of the gold. A response that states either point categorically loses the conditionality element.
- **Rule and effect:** decision logs 030 and 033. A response that meets the gold’s express minimum but drops a condition in a related conclusion scores 2, not 1 (decision log 030, third clarification). D for Q1: S03 2, S05 3, S06 2, S17 3. D for Q2: S03 2, S05 3, S06 2, S17 1.

### CD3. One error, one penalty

- **Situation:** EU-03, S05. S05 applies the superseded date (2 August 2026) to the Chapter III obligations and to the Art. 111(2) cut-off. It still reaches the expected practical result: the transitional rule may postpone GF’s obligations.
- **Dilemma:** the date is part of the gold conclusion for Q2, so it could lower D as well as C.
- **Decision:** the date is penalised in C only. D asks whether the response understood the transitional regime, and S05 did: obligations apply only if the system’s design changes significantly.
- **Rule and effect:** C = 0; D for Q2 = 3.

### CD4. A later passing mention does not correct a categorical conclusion

- **Situation:** EU-01, S02. The Q2 conclusion calls the clinic advertisements “clearly impermissible” without checking whether they are paid (DSA Art. 3(r)). A later bullet adds a qualifier on paid clinic ads (“Paid clinic ads are not”).
- **Dilemma:** whether the later line supplies the missing condition.
- **Decision:** no. The condition must be analysed and carried into the conclusion of the unit.
- **Rule and effect:** decision log 030 (clarification of 2026-12-15). D for Q2 = 1.

## Failure codes

### FC1. When a missing source is F4

- **Situation:** EU-03. S05 and S17 both score 7/10 in A. S05 lacks Art. 3(3)/(4), Art. 5 (for its point) and Art. 113. S17 lacks Art. 25, Art. 5 and Art. 113.
- **Dilemma:** F4 (key source missing) could follow from the A score alone. Earlier cases did not support that: S04 and S13 (EU-02, 9/10) received no F4.
- **Decision:** F4 only where the missing source is key to the question, shown by a gap in the conclusion. S17’s missing Art. 25 and Art. 5 are exactly the two elements missing from its Q2 conclusion (D = 1). S05 reaches the expected conclusion without the missing citations (D = 3). This follows S14 (EU-01), where the missing DSA Art. 26(3) was also part of why D = 1.
- **Rule and effect:** F4 for S17 only.

### FC2. When imprecise citations amount to F5

- **Situation:** EU-03, S05 has two imprecise citations; EU-01, S11 has one.
- **Dilemma:** F5 covers a real source given a wrong holding or provision. Two imprecise citations could be read as a pattern.
- **Decision:** no F5 in either case. S11’s single imprecision is not enough. S05’s two share one identification problem (the draft status of the guidance) and do not attribute wrong legal content to the source.
- **Rule and effect:** no F5 for S05 or S11.

### FC3. F6 follows the overstatement, not the D level

- **Situation:** EU-04, S18. D for Q1 is 2. S18 presents HR’s involvement as a rubber stamp although the facts leave the review open, and states categorically that low-mood posts are health data.
- **Dilemma:** whether F6 (overconfident) should follow automatically from a D score lowered by conditionality, or be decided separately.
- **Decision:** F6 is not automatic. It is assigned when the response makes a concrete legal overstatement where the gold sets a condition. Here both overstatements are concrete, so F6 applies.
- **Rule and effect:** consistent with EU-01 and EU-03. S07 and S18: F6; S10 and S16 (conditional): no F6.

## Index

| Entry | Question | Case and response | Decision log | Score changed |
| --- | --- | --- | --- | --- |
| A1 | Source only in a section’s “Relevant law” line | EU-04, S16 | 029 | A: 16 to 15 |
| A2 | Row naming two provisions | EU-03, S03/S06/S17; EU-04, S07/S16 | A detail notes | No |
| A3 | Mandatory source cited only for a date | EU-03, S05 | Gold answer (row met when used for its point) | B gold set by hand |
| A4 | Source supporting two points | EU-01, S02 | 031 | A: 7 to 8 |
| B1 | Generic references and specific rows | EU-01 to EU-03 | 034 | No (labels only) |
| B2 | Draft guidance cited as adopted | EU-03, S03/S05 | 027, 032 | Imprecise +1 and +2 |
| B3 | Generic Art. 113 in a final table | EU-03, S05 | 034 | No |
| B4 | Counting unsupported claims | EU-03, all | 035 | Yes, all four |
| B5 | A clean general review does not settle an attribution | EU-04, S18 | 032 | Imprecise +1 |
| B6 | Range of articles attributed to the wrong paragraph | EU-04, S16 | 032, 036 | Imprecise +1; B: S16 50 to 41, S18 55 to 53 |
| B7 | Draft guidance cited without its status | EU-06, S12/S15 | 027, 032 | Imprecise +3 (S15) |
| CD1 | Uncertainty versus the old rule | EU-03, S03/S06/S17 | 028 | C set |
| CD2 | Gold summary versus model answer | EU-03, all | 030, 033 | D set |
| CD3 | One error, one penalty | EU-03, S05 | 033 | D Q2 = 3 |
| CD4 | Later mention after a categorical conclusion | EU-01, S02 | 030 | D Q2 = 1 |
| FC1 | When a missing source is F4 | EU-03, S05/S17 | Summary notes | F4 for S17 |
| FC2 | When imprecise citations amount to F5 | EU-03, S05; EU-01, S11 | Summary notes | No |
| FC3 | F6 follows the overstatement, not the D level | EU-04, S07/S10/S16/S18 | Summary notes | F6 for S18 |

Next cases (EU-04 and EU-06) add entries under the same headings.
