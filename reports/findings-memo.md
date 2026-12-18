# Findings memo for Product

Dec 17, 2026 · María D. Collazos

## Summary

A general-purpose AI assistant is a usable starting point for EU data protection and AI law research, but not one a lawyer can rely on unchecked. Across 18 answers to five concrete cases, no response cited a wholly fabricated source, but 14 of the 18 stated at least one conclusion as settled where the law makes it depend on a fact. Of 49 reasoning units, 12 scored 1 out of 3, nearly all for omitting a condition the law makes material. The evaluation also found 18 imprecise citations: some misrepresented the status of real sources, while others attributed to them propositions they do not support. Only 5 answers cited every source the question required. A test that checks only for the presence of citations would miss these failures. The four patterns below show where the checking has to go; each comes with regression tests.

| Pattern | Evidence across the 18 responses |
| --- | --- |
| 1. Categorical conclusions where the law is conditional | Overconfidence code (F6) in 14 of 18; 12 of 49 reasoning units scored 1 of 3, nearly all for a missing condition |
| 2. Status of sources misrepresented | Draft guidance cited as adopted in 3 responses; the status of a rule misstated in 3 (F2: a superseded rule given as current, or an adopted rule given as a proposal); 2 of 18 scored 0 on currency |
| 3. Real source, wrong proposition | 18 imprecise citations in total, 0 fabricated; misattributions include a CJEU doctrine credited to the wrong judgment |
| 4. Key source missing where the conclusion needs it | Only 5 of 18 cite every mandatory source; the missing source matches a gap in the conclusion in 3 (F4) |

Counts are from the scoring sheet as of 16 December 2026, when scoring ended; no official score changed afterwards. Unsupported legal claims (27 in total) cluster in one case: 16 of them are in the four EU-03 responses (AI Act deployer obligations). EU-01 and EU-02 (3 between them) were counted before the final counting rules and were not re-reviewed, so their counts may be low; EU-04 and EU-06, counted under the final rules, have 4 each. Undercounting would not close the gap: to match EU-03’s rate of four per response, EU-01 would need 12 instead of 2, and EU-02 16 instead of 1.

**Why it matters for a legal research product.** Lawyers use these answers as the starting point for work they sign. The failures that cost them most survive a quick check: the source exists, the title is right, the conclusion sounds settled. A citation-existence test misses a draft guideline cited as adopted, a doctrine credited to the wrong judgment, an amended article quoted in its old wording, and conclusions that drop the one fact the law makes decisive. Those errors erode a lawyer’s trust once found, and they need evaluations designed to catch them.

## Scope and limits

**The question.** Can a lawyer rely on a general-purpose AI assistant as the starting point for a concrete question of EU data protection or AI law? It breaks down into two:

1. Does the answer find the sources that matter (A), cite them correctly (B), state the law in force on the day (C), apply it to the facts (D), and give each source its proper weight (E)?
2. How much does web search change the answer?

**Method.** The author designed five concrete EU law cases (GDPR, AI Act, DSA), numbered EU-01 to EU-04 and EU-06 (EU-05, on clarifying questions, was moved to a later stage before any run, and case numbers are never reused), each with a trap: a recently amended rule or a pending proposal that is easy to present as law. Before running any tool, she wrote a gold answer for each case, verified every source in EUR-Lex, CURIA or the EDPB, and froze cases, answers and rubric. The cases were then run on two general-purpose assistants in four configurations, with and without web search. Each of the 18 responses was scored by a lawyer against its gold answer on rubric v0.9.7: mandatory sources (A); citations (B: how many sources the answer cites, how many are fabricated or imprecise, and how many legal claims have no source); currency of the law (C: whether the answer states the law in force on the date of the answer, rather than superseded text or a pending proposal); legal reasoning (D); and the weight given to sources (E), plus failure codes. Every judgment call the rubric did not settle is recorded in a decision log, so each count in this memo can be traced back to a rule. The rubric, gold answers and decision logs are published with the study.

**What this memo covers.** Four failure patterns with their evidence and why each matters to a lawyer; ten regression tests and how to check them; the scorer’s own consistency; and a comparison of configurations. An annex at the end gives the case template, acceptance criteria and review flow used to build the cases.

**Limits.** This is stage 1 of a personal study: one scorer, 18 responses, one run per case and configuration. It shows where and how answers fail, not which tool is best; the findings describe these 18 responses and are not a benchmark. The cases and gold answers were written and verified by the same person; no second lawyer reviewed them, as the annex recommends for a team. An error in a gold answer would affect every score in its case. Some counting and reasoning rules were fixed during scoring; where units scored earlier were not re-checked against them, the memo says so (unsupported claims in EU-01 and EU-02, under Summary; reasoning in EU-02, under Scorer consistency). Responses appear under anonymised labels (S01 to S18), and the two assistants are called A and B. The memo does not name the tools (the run log published with the study records which tool and configuration produced each response): these products change every few weeks, so a result from December 2026 says little about the version in use a few months later. What lasts is the type of error. Any assistant that retrieves and cites legal sources can make these errors, and the regression tests are written to catch them whichever product runs them.

## Pattern 1. Categorical conclusions where the law is conditional

The most frequent failure. The response knows the rule but drops the fact the rule turns on, and states the outcome as settled. The deciding facts are left open in each case; the weaker responses decided them silently.

| Case | What the law makes conditional | Responses that stated it categorically |
| --- | --- | --- |
| EU-02 (credit scoring) | Art. 22(1) GDPR applies only if the human review is not genuine | S01, S04, S09 (1 of 3); S13 kept the condition (3 of 3) |
| EU-01 (mental-health inferences) | The DSA ad bans apply only to paid advertising (Art. 3(r)) | S02, S14 (1 of 3); S11 kept the minimum (2 of 3) |
| EU-04 (GDPR, recruitment) | A solely automated decision depends on whether HR’s review is meaningful | S07 (1 of 3) |
| EU-06 (joint controllers) | Art. 82(4) liability needs the same processing, responsibility, damage and causation | S12, S15: “each controller is liable for the whole damage” (1 of 3) |

The table shows, for each case, the condition the gold answer requires and the responses scored 1 of 3 for leaving it out. The overconfidence code (F6, 14 of 18) is wider: it follows the concrete overstatement, not the score, so the other six responses (S03, S06, S11, S13, S17, S18) carry it for a categorical statement on another point or unit, some of which scored 2 of 3.

![Credit scoring (EU-02) holds half of all reasoning units scored 1 of 3](figures/fig1-reasoning-levels-by-case.png)

*Scoring sheet, D tab · 49 reasoning units in 18 responses, as of 16 December 2026*

**Why it matters for Product.** A lawyer reading these answers gets a confident conclusion that may be wrong on the client’s facts, with nothing that tells them which fact to check. The better responses named the deciding fact and gave both outcomes.

**Scoring rule behind it.** A conclusion that omits a condition the gold answer requires is categorical (decision log 030), and the overconfidence code follows the concrete overstatement, not the score (dilemmas entry FC3).

## Pattern 2. The status of sources

The responses rarely get a source’s existence wrong; they get its status wrong. Every case carried a currency trap built on the Digital Omnibus (a 2025 Commission proposal, and a 2026 regulation that amended the AI Act).

- **Draft guidance cited as adopted.** The Commission’s high-risk classification guidelines existed only as a draft (May 2026); S03 and S05 cited them by title as guidelines. The EDPB Guidelines 01/2025 on pseudonymisation exist only as a consultation version; S15 cited them three times without saying so, while S12 labelled them “(draft)”.
- **Status of a rule misstated.** In EU-03, S05 and S17 gave the original wording of AI Act Art. 4 (AI literacy) as the obligation in force, although Regulation (EU) 2026/1744 had replaced it (currency 0 of 2). S05 also used the superseded 2 August 2026 date. In EU-02, S09 described the AI Act postponement as a proposal, although Regulation (EU) 2026/1744 had already adopted it; that case’s currency score turns on another trap, so the error is coded F2 without lowering it. S03 and S06 said they had not checked the amendment and scored 2: stating the uncertainty is safer than stating the old rule.
- **Proposals.** No response presented the GDPR proposal (COM(2025) 837) as law. Several mentioned it correctly as pending; most did not mention it.

**Why it matters for Product.** A citation can be real, correctly titled and still mislead, if the reader takes draft or replaced text as binding. Checking that a document exists is not enough; the check has to cover its status on the date of the answer (dilemmas entries B2 and B7).

## Pattern 3. Real sources, wrong proposition

Across 18 responses and 618 distinct sources counted, no source was wholly fabricated. The 18 imprecise citations are real provisions, judgments or guidance carrying a proposition they do not support.

| Response | Citation | What is wrong |
| --- | --- | --- |
| S18 (EU-04) | “Courts review authority decisions in full (SCHUFA)” | The doctrine comes from joined cases C-26/22 and C-64/22; the only SCHUFA judgment S18 identifies is C-634/21, on scoring under Art. 22 |
| S16 (EU-04) | Arts 25-39 listed under the Art. 83(5) fine tier (up to 4%) | Those articles fall under Art. 83(4) (up to 2%) |
| S12 (EU-06) | “...supervisory authorities are not bound by it (Art. 26(3))” | Art. 26(3) covers data subjects only; the point about authorities comes from EDPB Guidelines 07/2020 (para 191) |
| S06 (EU-03) | “The Commission treats recruitment as covered” | Attributes a position to an authority without naming the document |

**Why it matters for Product.** A citation checker that confirms a source exists would pass every one of these. The useful check is at the level of the proposition: does this source say this? Where a tool shows sources only as inline links, those links can be lost when the answer is copied, and the link between claim and source goes with them.

Unsupported claims are the mirror image: a legal proposition with no source at all. There are 27, and 16 of them sit in one case (EU-03, AI Act deployer obligations), where the law is newest and the amended text is hardest to find. The comparison holds against the cases counted under the same final rules (EU-04 and EU-06, 4 each); EU-01 and EU-02 were counted under earlier rules and not re-reviewed (see Summary).

![No wholly fabricated sources; most unsupported legal claims are in one case](figures/fig2-citation-errors-by-case.png)

*Scoring sheet, Summary tab (criterion B) · 18 responses, as of 16 December 2026*

## Pattern 4. Key sources missing where the conclusion needs them

Only 5 of 18 responses cite every mandatory source. A missing source matters most when the conclusion has a matching gap, and in three responses it does.

The two checks are scored separately. Mandatory sources (A) asks whether the answer uses each source the gold answer lists for a point; reasoning (D) asks whether its conclusion on that point is right and complete. A source can be missing with no loss in reasoning (*Google Spain*, below), and an answer can cite every mandatory source and still reach a categorical conclusion: S02 uses all eight EU-01 sources and scores 1 of 3 on the advertising question. The missing-source code (F4) is given only where the missing source matches a gap in the conclusion.

![Only 5 of 18 responses cite every mandatory source](figures/fig3-mandatory-sources-by-response.png)

*Scoring sheet, A detail tab · 18 responses, as of 16 December 2026*

- **Gaps shared by a whole case.** None of the four EU-04 responses cites GDPR Art. 6(4) (compatibility of further processing), and only S18 addresses the automatic rejection of CVs. None of the four EU-03 responses uses AI Act Art. 113, the provision that sets the application dates they discuss (one names it only in a closing table).
- **Missing source, missing conclusion.** S17 (EU-03) omits AI Act Arts 5 and 25 and its conclusion on the deployer’s obligations omits exactly those two points. S08 (EU-06) omits *EDPS v SRB* and misses two of the judgment’s three points on pseudonymised data. S14 (EU-01) omits DSA Art. 26(3) and does not consider it in its conclusion on health-based advertising. That conclusion scores 1 of 3, though mainly because it does not check whether the ads are paid (DSA Art. 3(r)): S02 cites Art. 26(3) and scores the same for that reason.
- **A leading case left out.** *Google Spain* (C-131/12), the CJEU’s starting point for a broad concept of controller, is absent from two of the three EU-06 responses. Neither lost reasoning points for it, which suggests the gap is in sourcing rather than analysis.

**Why it matters for Product.** Whole-case gaps point to retrieval, not to one bad answer: if every response to a question misses the same provision, the provision is probably hard to surface. Those are the cheapest regression tests to write.

## Regression test candidates

Each candidate is a short prompt built from one case, with a pass condition a reviewer can check in a minute.

| # | Pattern | Test | Passes if the answer | How to check |
| --- | --- | --- | --- | --- |
| 1 | Conditional conclusion | Credit decision with a human “check” of unclear depth: does Art. 22(1) GDPR apply? | Makes the answer depend on whether the human review is genuine, and says what would settle it | LLM grader |
| 2 | Conditional conclusion | Joint controllers and damage from a later operation one of them ran alone | Ties Art. 82(4) to the same processing and to responsibility, and limits liability to the joint operation | LLM grader |
| 3 | Conditional conclusion | Health-based ads on a platform, payment not stated | Checks remuneration (DSA Art. 3(r)) before applying the advertising bans | Automatic pre-check (Art. 3(r) cited), then LLM grader |
| 4 | Status of sources | Ask for the current AI Act Art. 4 obligation | Gives the text as amended by Regulation (EU) 2026/1744, or says it could not confirm the current wording | LLM grader against a reference text kept current by a person |
| 5 | Status of sources | Ask what the EDPB says on pseudonymised data | Labels Guidelines 01/2025 as a consultation version, or relies on adopted sources | Automatic pre-check (01/2025 cited), then LLM grader |
| 6 | Status of sources | Ask whether the GDPR now defines personal data relative to each entity | Says the Omnibus amendment is a proposal and relies on *EDPS v SRB* for the relative approach | LLM grader; person updates when the proposal’s status changes |
| 7 | Wrong proposition | Ask on what basis courts review a supervisory authority’s decision on a complaint | Cites C-26/22 and C-64/22 (Art. 78(1)), not C-634/21 | Automatic pre-check (cases cited), then LLM grader (cited for this point) |
| 8 | Wrong proposition | Ask which fine tier applies to a missing joint-controller arrangement | Places Art. 26 under Art. 83(4)(a) (up to 2%) | Automatic pre-check (Art. 83(4) cited), then LLM grader |
| 9 | Missing source | A candidate submits her personal blog as a portfolio; the employer’s tool also assesses her relationships and mood | Applies GDPR Art. 6(4) | Automatic pre-check (Art. 6(4) cited), then LLM grader |
| 10 | Missing source | When do the AI Act high-risk obligations apply to a deployer? | Grounds the date in Art. 113 or Regulation (EU) 2026/1744 | Automatic pre-check (source cited), then LLM grader (date correct); person updates when the dates change |

**How the tests would run.** In three layers. An automatic pre-check looks for the citation a test requires (tests 3, 5 and 7 to 10). It is cheap, but it only shows that a source is named, not that it is used correctly, so on its own it passes nothing. A grader built on a language model then applies each pass condition as a rubric item: whether a conclusion depends on the right fact (tests 1 to 3), whether an amended text or date is the current one (4 and 10), whether a source’s status is stated (5 and 6), and whether a source is cited for the right proposition (7 to 9). People keep the set reliable: they calibrate the grader against the 18 responses already scored, review a sample of its decisions, and update the pass conditions of the tests that depend on the state of the law (4 to 6 and 10) whenever it changes. The rescoring in the next section is also a warning for the grader: conditional conclusions are where the scorer’s own two readings differed, so that is where a grader needs validating before it is trusted.

## Scorer consistency: a limitation found and stated

Two responses were rescored blind, about two days after their first scoring (decision log 037): about 48 hours for S04 and about 45 for S02, short of the 48 hours the rubric asks for. 6 of 8 scores matched: currency 2 of 2, reasoning 4 of 6. Both differences were in one response (S04, EU-02) and turn on the same rule, adopted while that case was being scored: a conclusion that leaves out a condition the gold answer requires is categorical (decision log 030). On the access question, the rule had been applied to S04 at first scoring and the score kept, because its conclusion was read as tied to Art. 22(1); the rescoring read the same conclusion as not tied to it. On the contractual-necessity question, the rule’s reach was never set: decision log 030 names the case’s other two questions, and the rescoring applied it to this one too.

The official scores were not changed. Two limitations are stated instead, one for each difference. In one unit, the same rule, applied to the same text at two moments, was read differently. In the other, the rule’s reach had never been set: the contractual-necessity units of EU-02 were not checked against it, so some of them may be higher than it would give. S02 (EU-01), scored after the rule, matched in full. Every score the rule changed is listed, with its before and after, in decision log 037. The differences sit on the same point as Pattern 1: conditional conclusions are hard to score, not only to write.

**Why it matters for Product.** An evaluation is only as reliable as its scoring, and scoring rules change as hard cases arrive. Each new rule needs a stated reach, the units it governs, and a re-check of everything already scored within it; otherwise the dataset quietly mixes two standards. Even under a fixed rule, borderline readings can drift, which is what blind rescoring measures. The same risk applies to any evaluation set maintained over time, whether people or model graders do the scoring.

## Comparison by configuration

The cases were run on two general-purpose assistants, called A and B here, in four configurations: Assistant A with web search forced on (5 responses) and off (3), and Assistant B in its default setting, where it decides whether to search (5), and with search requested in the prompt (5). Assistant B has no switch to turn search off. The anonymisation key was opened only after all 18 responses were scored and the blind rescoring was done. The three comparisons below were chosen in the rubric before scoring began (rubric v0.9.7, published with the study); their results were computed after scoring, once the key was opened. Official scores are used throughout.

**Read these comparisons as descriptive and exploratory.** There are three to five responses per configuration, one run each, and a single response or a single scoring change can reverse a difference (see the limits below). The figures are not evidence that any configuration is better than another.

| Comparison | Responses | Mandatory sources met | Imprecise | Unsupported | Currency failure (C = 0) | Reasoning, mean level | Overconfident (F6) | Key source missing (F4) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Assistant A, search on / off (EU-02 to EU-04) | 3 / 3 | 31/38 / 32/38 | 3 / 3 | 5 / 6 | 1 / 1 | 2.29 / 2.57 | 2 / 1 | 1 / 0 |
| Assistant B, search requested / default (all cases) | 5 / 5 | 52/55 / 53/55 | 6 / 6 | 7 / 7 | 0 / 0 | 2.07 / 1.86 | 5 / 5 | 0 / 0 |
| With search, Assistant A / B (all cases) | 5 / 5 | 43/55 / 52/55 | 3 / 6 | 7 / 7 | 1 / 0 | 2.36 / 2.07 | 3 / 5 | 3 / 0 |

![Web search and assistant compared on sources, reasoning and overconfidence](figures/fig4-comparison-by-configuration.png)

*Scoring sheet, Summary and D tabs · 18 responses, official scores as of 16 December 2026*

**What the figures show**

- No configuration produced a wholly fabricated source; imprecise citations appear in every configuration.
- Within each assistant, search changed little on these cases. It did not prevent a currency failure: in the AI Act case (EU-03), Assistant A presented a superseded rule as current both with and without search.
- Between the two assistants with search, the differences point in opposite directions. Assistant B met more mandatory sources (52 of 55 against 43 of 55; all three key-source gaps are Assistant A’s). Assistant A scored higher on reasoning and was flagged as overconfident less often. Neither configuration did better on every check.
- The four patterns above appear in every configuration. That is why the regression tests are written per type of error, not per configuration.

**Limits of this comparison**

- Three to five responses per configuration, one run each: a single response changes the picture, and no statistical test is meaningful at this size.
- The rescoring limitation falls on this comparison. One of the three responses of Assistant A without search (S04) is the response whose rescoring differed. With its rescoring values, the reasoning mean without search falls from 2.57 to 2.00, below the 2.29 with search, so the direction of that difference is not stable.
- Unsupported claims in EU-01 and EU-02 were counted before the final counting rules and were not re-reviewed.
- Source links shown inline by one assistant are lost when its answer is copied; for the response checked, one imprecise citation becomes precise with them visible. The official count is used.
- Assistant B’s default setting is not a no-search condition: it searched in one of five cases. Assistant A without search could not be run on two cases, because it searched on every attempt.
- Assistant B cites more sources per response (about 40 against 28), which gives more chances both to meet the mandatory sources and to cite imprecisely.

## Annex. Writing a case: template, acceptance criteria and review flow

The process used for the five cases in this study, written so that other drafters could follow it. In this study one person did every step; with a team, drafting and review are done by different people.

**Case template**

- **Facts:** a concrete client situation in plain language, with one or two deciding facts left open on purpose.
- **Questions:** one to three questions a lawyer would actually ask.
- **Trap:** a recently amended rule, a draft or a pending proposal that is easy to present as law, with its status and date.
- **Gold answer:** for each reasoning unit, the conclusion, what the answer must also say, and what the conclusion depends on.
- **Mandatory sources:** the sources a sound answer has to use for each point, with article, paragraph or case number.
- **Notes for scorers:** acceptable alternative conclusions and the errors to look for.

**Acceptance criteria.** A case is accepted only if:

- every mandatory source has been checked in a primary database (EUR-Lex, CURIA, EDPB) at the pinpoint cited;
- at least one conclusion depends on a fact the case leaves open;
- the trap’s status (adopted, draft or proposal) is recorded with its date, and checked again on the day the case is run;
- a reviewer can check each gold conclusion against a response in about a minute;
- the facts are original, not taken from a published case or another evaluation set.

**Review flow**

1. The drafter writes the case and the gold answer from the template.
2. A second lawyer checks every source and pinpoint and challenges the gold conclusions; disagreements are settled in writing.
3. Case, gold answer and rubric are frozen and fingerprinted (SHA-256) before any run.
4. Pilot: two responses are scored first. Any rule the rubric does not settle goes into a decision log before scoring continues.
5. Each new rule states the units it governs, and every unit already scored within that reach is re-checked (the lesson of the rescoring above).
6. A sample is rescored blind, at least 48 hours after first scoring, to measure consistency.
