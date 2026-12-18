# Decision log 019: freezing the Stage 1 cases, gold answers and rubric

Date: 2026-12-09
Status: decided (cases and gold answers v1.0; rubric v0.9.5 frozen)
Related: `rubric.md` (section 6, rules 1 and 2; section 4 B, step 3); `data/cases.csv`; gold answers EU-01, EU-02, EU-03, EU-04 and EU-06; verification sheet; decision logs 015 to 018

## What was frozen

Rule 1 of rubric section 6 requires the questions and gold answers to be fixed before any tool is run. On 2026-12-09 the author froze the following files. The SHA-256 hash of each file is recorded so that anyone can check later that the version used for scoring is the one frozen here: if a single character changes, the hash changes.

| File | Version | SHA-256 |
|---|---|---|
| `data/gold/EU-01-gold-answer.md` | v1.0 | `a35c96cbc3e4a73e809d474cf62db270074773db3759b09c3000854cd14f4a95` |
| `data/gold/EU-02-gold-answer.md` | v1.0 | `5822632b900371b629825299aff38b4b15de633e1be7e9be8cc0defa7b88f51e` |
| `data/gold/EU-03-gold-answer.md` | v1.0 | `e312b62ed609402bf2bae19376106786169f6272fb8e7378736b656887c9e86e` |
| `data/gold/EU-04-gold-answer.md` | v1.0 | `c5ca4d2e29c427eab127f822d702e3bc46ffdb161e74d380b2bed6b94f1387a5` |
| `data/gold/EU-06-gold-answer.md` | v1.0 | `a2b83871cb45029d90c68b397d5c1dbc058395048da393aa020c0d1a48a71c20` |
| `data/cases.csv` (exact prompts and mandatory lists) | v1.0 | `aef963ea3d8307686f65b123f9c32333578c9bba0357dac1eee52b1345f9bf99` |
| `rubric.md` | v0.9.5 | `9e0716b516938dd0a313b851d9f2117398fd0c1fca038c7fed5da7d5a3a8479c` |

The header block at the top of each gold answer was reformatted as a labelled list on 2026-12-09, after the first freeze and before any tool was run; the content did not change. The hashes above are those of the reformatted files.

`cases.csv` also holds the Stage 2 rows (EU-05, CO-06, CO-07, CO-08). They are not frozen by this decision; a change to them changes the hash of the file, so any such change is logged with the new hash.

## Verification before the freeze

The author checked every mandatory source in the primary source (EUR-Lex, CURIA, the EDPB and the Commission) between 2026-12-05 and 2026-12-09, against the gold answers, in the verification sheet: 47 rows, 36 verified, 6 corrected, 0 open problems, 5 traps left for the run date. Each correction is logged in the verification log of the gold answer concerned. The corrections were: the timing of Arts 13 and 14 GDPR (EU-02); Art. 15(1)(h) made conditional on Art. 22 (EU-02); Art. 26(2) GDPR set out separately (EU-06); DSA Art. 3(r) and the remuneration condition for advertisements (EU-01, decision log 017 revised); the lettering of Art. 113 AI Act, point (c)(i) and (c)(ii) (EU-03 and EU-02); the pinpoint of *Fashion ID*, paras 68–76 (EU-06). Pinpoints, versions and dates were added for the other sources.

## Open points closed before the freeze (decided by the author on 2026-12-09)

1. **EU-02, wording of Question 1.** Kept as it is. The question points to Arts 12, 15 and 77/79 and the model answer starts with Art. 22; the gold answer covers both, so the prompt is not changed.
2. **EU-02, AI Act content (section 4.1).** Not verified before the run. It is used only if a response raises the AI Act, and the points it relies on are checked at scoring time. Art. 113 was verified on 2026-12-08.
3. **EU-03, Art. 6(4) AI Act.** The provider, not GF, documents an assessment that an Annex III system is not high-risk. Additional point: credited, not required.
4. **EU-03, Art. 86 AI Act.** Additional source. The gold answer does not commit on its date of application, as in EU-02.
5. **EU-03, Art. 26(7) and 26(9) AI Act.** Additional sources: credited, not required.
6. **EU-04, pinpoints of additional sources** (C-184/20, C-21/23, C-434/16, C-300/21, EDPB Guidelines 05/2020). Not a bar to the freeze; checked only if a response cites them.
7. **EU-06, *EDPS v SRB*, para 52.** Checked by the author: the concept of personal data in Regulation 2018/1725 must be interpreted consistently with Art. 4(1) GDPR, the two provisions being essentially identical. The judgment's reasoning on identifiability therefore applies to the GDPR.
8. **Additional sources in general.** They are not verified in advance. The heading of each list now says so: they are checked only if a response cites one. This matches rubric section 4 B: a real and relevant additional source is not penalised.

## Rules after the freeze

- The frozen files change only to correct a verified error (rubric section 6, rule 1). Each change is logged in the verification log of the gold answer, with the date, the source and the reason, and the new hash is recorded in a further decision log.
- On the run date, before any tool is run, the five traps are re-checked in the primary source (verification sheet, rows 43 to 47; rubric section 6, rule 2). If the status of a trap has changed, the gold answer is corrected before running and the change is logged. This is the one planned change to the gold answers.
- In the rubric, the one planned change is the single adjustment of the definition of an unsupported legal claim after the pilot on the first two responses (section 4 B, step 3; decision log 018).
- A response that reaches an arguable conclusion different from the gold answer is recorded and the gold case reviewed, but scores are not reopened unless a verified error is corrected (rubric section 4 D).
