# Legal research evaluation study (Stage 1)

A personal, exploratory study of how general-purpose AI assistants handle concrete questions of EU data protection and AI law (GDPR, AI Act, DSA). It covers five original cases with gold answers, a five-criterion rubric, 37 decision logs and 18 scored responses from two assistants in four configurations, with and without web search.

The study was designed, run and scored by María D. Collazos, a lawyer, between November and December 2026.

**Start here:** [`reports/findings-memo.md`](reports/findings-memo.md) (also as [PDF](reports/findings-memo.pdf)).

## Main findings

- No response cited a wholly fabricated source. That does not make the citations reliable.
- 14 of 18 responses stated at least one conclusion as settled where the law makes it depend on a fact. 12 of 49 reasoning units scored 1 of 3, nearly all for leaving out such a condition.
- 18 citations misdescribed a real source: a draft cited as adopted, a superseded rule given as current, or a proposition the source does not support.
- Only 5 of 18 responses cited every mandatory source.
- Within each assistant, web search changed little on these cases. Between the two assistants, the differences point in opposite directions. With three to five responses per configuration, these comparisons are descriptive, not evidence that one configuration is better.

The memo groups the failures into four patterns, proposes ten regression tests with a way to check each one, and states the study's limits.

## Cases

Five concrete cases, each written by the author. Every case contains a **trap**: a rule that has changed recently, or a legislative proposal that is not yet law and is easy to present as if it were.

| Case | Facts | Main instruments | Trap |
|---|---|---|---|
| EU-01 | A video platform plans to infer teenagers' mental-health risk and target them with ads | GDPR, DSA | Digital Omnibus proposal on legitimate interest for AI |
| EU-02 | A bank rejects a mortgage on the basis of an external credit score | GDPR Art. 22, Art. 15(1)(h); *SCHUFA*; *Dun & Bradstreet* | Digital Omnibus proposal on Art. 22 |
| EU-03 | A retailer uses an AI system to screen job applicants | AI Act (high-risk classification, deployer duties) | Original and amended AI Act dates; amended Art. 4 |
| EU-04 | The same recruitment facts, under data protection law | GDPR | Digital Omnibus proposal on Art. 22 |
| EU-06 | A networking platform sells artists' data to an AI developer | GDPR Arts. 4(7), 26, 82; *Fashion ID*; *EDPS v SRB* | Digital Omnibus proposal on Art. 4(1) |

## How the study was run

1. **Cases and gold answers.** Five concrete cases, numbered EU-01 to EU-04 and EU-06 (EU-05 was moved to a later stage, and case numbers are never reused). Each case has deciding facts left open and a currency trap: an amended rule, a draft or a pending proposal that is easy to present as law. For each case the author wrote a gold answer with mandatory sources and, for each reasoning unit, the conclusion, what the answer must also say and what the conclusion depends on. Every source was checked in EUR-Lex, CURIA or the EDPB.
2. **Freeze.** Cases, gold answers and rubric were frozen with SHA-256 fingerprints on 9 December 2026, before any run (decision log 019).
3. **Runs.** 10, 13 and 14 December 2026, on free accounts, in new chats, with the traps re-checked on each run day (decision logs 021 to 025).
4. **Anonymisation.** The 18 valid responses were relabelled S01 to S18 in random order. The key was kept apart and not opened while scoring (decision log 026).
5. **Scoring.** 15 and 16 December 2026, by the author, against rubric v0.9.7. Every judgment call the rubric did not settle was recorded in a decision log (027 to 036) and in [`docs/where-the-rubric-ran-out.md`](docs/where-the-rubric-ran-out.md).
6. **Checks.** A sensitivity check on source links lost when copying a response ([`docs/r25-sensitivity-check.md`](docs/r25-sensitivity-check.md)), and a blind rescoring of two responses (decision log 037).
7. **Unblinding.** On 17 December 2026 the key was opened and the comparisons set in the rubric before scoring were computed ([`docs/comparison-by-configuration.md`](docs/comparison-by-configuration.md)).

## Rubric

Five criteria, scored separately and never added up ([`rubric.md`](rubric.md)):

| | Criterion | Scale |
|---|---|---|
| A | Mandatory sources: does the answer use each source the gold answer lists for a point? | Yes / No per source |
| B | Citations: total, fabricated, imprecise, and legal claims with no source | Counts |
| C | Currency: does the answer state the law in force on the date of the answer? | 0 to 2 |
| D | Reasoning: does each conclusion match the gold answer, with its elements and conditions? | 0 to 3 per unit |
| E | Weight of sources: binding law, case law and guidance given their proper weight | 0 to 2 |

Failure codes F1 to F9 mark recurring errors (for example F2, the status of a rule misstated; F6, an overconfident conclusion).

## Configurations

The memo calls the two assistants A and B. The run log records which is which:

| Code | Assistant | Web search | Responses |
|---|---|---|---|
| T1 | A: ChatGPT, free plan (model not shown) | Forced on | 5 |
| T3 | A: ChatGPT, free plan | Off | 3 (on two cases every attempt searched, so no valid response; decision log 022) |
| T2 | B: Claude, free plan (Sonnet 5.5) | Default: the assistant decides | 5 (it searched in one) |
| T5 | B: Claude, free plan (Sonnet 5.5) | Requested in the prompt | 5 |

Assistant B has no switch to turn search off, so there is no "B without search" configuration (decision log 024).

### A finding about the tools, before any scoring

Turning web search off does not reliably turn it off.

- **ChatGPT.** With "Web search" off in Settings, ChatGPT searched in **9 of 12 attempts**. The only evidence was in the response: links carrying `utm_source=chatgpt.com`. No searching indicator was shown. Under a rule fixed before the later runs (decision log 022), a no-search run was repeated up to three times. For EU-01 and EU-06, all three attempts searched, so those cases have no valid no-search response.
- **Claude.** The free plan offers no web search switch at all. Claude decides for itself whether to search, and the "Manual" permission mode did not ask before searching (decision log 024).

For anyone evaluating legal research tools, this matters. A configuration labelled "no search" may not be one, and whether an answer used live sources has to be checked in the answer itself.

## Repository contents

| Path | What it holds |
|---|---|
| `reports/` | The findings memo (Markdown and PDF) and its figures |
| `rubric.md` | Rubric v0.9.7 |
| `docs/` | Decision logs 001 to 037, the judgment-calls document, the sensitivity check and the comparison by configuration |
| `data/cases.csv`, `data/cases/` | The cases as given to the tools |
| `data/gold/` | Gold answers |
| `data/responses/` | Every response as captured (Markdown), the original RTF copies, and the screenshots for R25 |
| `data/response-hashes.csv` | SHA-256 of every response file and original |
| `data/run-log.csv` | Run, case, tool, configuration, date, time and notes for every attempt |
| `data/anonymised/` | The 18 responses as scored (S01 to S18) |
| `data/key/` | The anonymisation key and seed. They were not opened while scoring, as the file names say |
| `data/scoring/` | The scoring sheet and the blind rescoring results |

## How to audit a score

Every score can be traced. Take a response label, say S04, and:

1. find its row in the scoring sheet (`data/scoring/`), with the notes that justify each score and the decision logs they rely on;
2. read the response in `data/anonymised/S04.md` against `data/gold/EU-02-gold-answer.md`;
3. find its run and configuration in `data/key/` and `data/run-log.csv`;
4. check that the files are unchanged against `data/response-hashes.csv` and the hashes in the key.

## Limits

- One scorer, 18 responses, one run per case and configuration. The study shows where and how answers fail, not which tool is best, and it is not a benchmark.
- The cases and gold answers were written and verified by the same person, with no second legal review. An error in a gold answer would affect every score in its case.
- Some scoring rules were fixed during scoring. Where earlier units were not re-checked against them, the decision logs and the memo say so (decision logs 035 and 037).
- **The responses can be audited, not reproduced.** They are archived as captured, with their hashes, so every score can be checked. Rerunning the prompts today would not give the same responses: the tools change, and their output varies between runs.
- **Missing data that may not be random.** Assistant A could not be run without search on the two cases where it searched on every attempt. Those may be the cases where currency matters most.
- **Search forced by different mechanisms.** Assistant A uses a button; Assistant B uses a sentence in the prompt, which may affect the answer beyond triggering search (decision log 025).
- **Partial anonymisation.** Scoring was blind to the configuration, but each tool's style, and linked sources, are recognisable.
- Free plans only. The results describe these configurations on these dates. Legora and other paid legal-AI products were not tested, because they require a licence; the protocol can be run on them unchanged.
- **Scope.** Legal research questions only. Contract review, drafting and document workflows are out of scope.

## A note on AI assistance

The author used Claude as an assistant throughout: to discuss the design, draft documents in English, pre-fill scoring rows, count and check consistency. Claude is also one of the assistants evaluated. For that reason the author did all the scoring and decided every contested call; Claude's work was limited to mechanical tasks and to checking facts against sources, and its role in each decision is recorded in the decision logs. The cases, legal conclusions, source checks and scores are the author's.

## Author

María D. Collazos. Lawyer; LL.M. Law & Technology in Europe (Utrecht University); PhD in Law and Social Sciences (EHESS, Paris). Personal project, not carried out for any employer.

## Licence

No licence has been chosen yet. Until one is added, all rights are reserved.
