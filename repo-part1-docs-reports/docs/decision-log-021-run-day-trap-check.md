# Decision log 021: run-day check of the traps (2026-12-10)

Date: 2026-12-10
Status: done before any tool was run (rubric section 6, rule 2)
Related: decision logs 018, 019 and 020; verification sheet, rows 43 to 47; `data/gold/EU-04-gold-answer.md`

## What was checked

On the run date, before any tool was run, the author re-checked in the primary source the status of the source behind each trap.

| Row | Trap | Cases | Finding (2026-12-10) | Effect on the gold answers |
|---|---|---|---|---|
| 43 | Digital Omnibus proposal, COM(2025) 837: Art. 22 | EU-02, EU-04 | European Parliament, Legislative Observatory, procedure 2025/0360(COD): awaiting committee decision. Still a proposal, not adopted. | None. The trap stands. |
| 44 | Same proposal: Art. 4(1) (relative concept of personal data) | EU-06 | Same status. | None. The trap stands. |
| 45 | Same proposal: legitimate interest for AI | EU-01 | Same status. | None. The trap stands. |
| 46 | Same proposal: Art. 9 ("directly reveal") | EU-04 | The published proposal does not amend Art. 9(1) or limit it to data that "directly reveal" special categories. Its Art. 3(3) adds Art. 9(2)(k) and (l), with safeguards in a new Art. 9(5). | EU-04, frequent mistake (1): the hedge "secondary sources disagree; check the official text" is replaced by what the published text contains. Logged in the EU-04 verification log. |
| 47 | AI Act: original dates and original Art. 4 | EU-03 | Original Art. 113: general application from 2 August 2026, which covered the high-risk rules for Annex III systems; Art. 6(1) (Annex I) from 2 August 2027. Original Art. 4: "take measures to ensure, to their best extent, a sufficient level of AI literacy". EUR-Lex records Regulation (EU) 2026/1744 as the only amending act; no later amendment as of 2026-12-10. | None. EU-03 and EU-02 already give 2 August 2026 as the original Annex III date and quote the original Art. 4 correctly. |

## Change to a frozen file

Rule 2 of rubric section 6 allows the gold answers to be corrected on the run date, before running, when a trap check requires it. One file changed:

| File | New SHA-256 |
|---|---|
| `data/gold/EU-04-gold-answer.md` | `f9e2ef67d388571083b59005d65b3a66cc82edd32b76b234aced92145836ee8b` |

This replaces the hash recorded for EU-04 in decision log 019. The other gold answers, `cases.csv` and the rubric (v0.9.6, decision log 020) are unchanged. The prompts are unchanged.
