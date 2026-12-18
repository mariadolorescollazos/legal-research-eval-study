# Decision log 026: runs closed, responses fixed and source chips handled before scoring

Date: 2026-12-14
Status: agreed by the author on 2026-12-14 (19:00), after the last run (R25) and before any response was scored
Related: decision logs 019 (freeze), 020 (tools), 022 (ChatGPT search not enforced), 024 (Claude search control), 025 (Claude with search requested); rubric v0.9.7; `data/run-log.csv`; `data/response-hashes.csv`

## 1. Runs closed

All planned runs were made on 2026-12-10, 2026-12-13 and 2026-12-14. Traps were re-checked on each date (decision logs 021 and 023).

| Label | Configuration | Runs | Valid responses | Search took place |
|---|---|---|---|---|
| T3 | ChatGPT, web search off | R01, R03, R05, R07, R09 | 3 of 5 (R03, R05, R07) | No, in the valid responses; R01 and R09 not run after 3 attempts that searched (decision log 022) |
| T1 | ChatGPT, search forced ("Busca en la web") | R02, R04, R06, R08, R10 | 5 of 5 | Yes, 5 of 5 |
| T4 | Claude without search | R11, R13, R15, R17, R19 | Not run: Claude has no search switch (decision log 024) | R11 test searched; kept, not scored |
| T2 | Claude default (Claude decides) | R12, R14, R16, R18, R20 | 5 of 5 | 1 of 5 (R16) |
| T5 | Claude, "Search the web." added to the prompt | R21, R22, R23, R24, R25 | 5 of 5 | Yes, 5 of 5 |

**Scored set: 18 responses.** R02, R03, R04, R05, R06, R07, R08, R10, R12, R14, R16, R18, R20, R21, R22, R23, R24, R25.

Not scored: the discarded attempts (R01 attempts 1 to 3, R03 attempt 1, R05 attempt 1, R07 attempt 1, R09 attempts 1 to 3) and R11 attempt 1. They are kept. Scoring the discarded ChatGPT attempts as a secondary configuration stays optional (decision log 022, rule 4) and, if done, follows the main scoring.

## 2. Responses fixed

- **Originals.** Each response was copied from the chat as RTF. The RTF files are kept unchanged in `data/responses/originals/`, one per response or attempt.
- **Scored text.** `data/responses/<run>.md` is the RTF converted with `pandoc -f rtf -t gfm --wrap=none`, with no other change.
- **Hashes.** `data/response-hashes.csv` gives the SHA-256 of every `.md` file, every original `.rtf` file and the six R25 screenshots, computed on 2026-12-14. Each `.md` file was checked against a fresh conversion of its RTF: all match.
- **Run log.** The run log sheet was exported to `data/run-log.csv` (one row per run or attempt, 32 rows). The sheet stays the anonymisation key and is not opened while scoring.

## 3. Claude's inline source chips

**Problem.** In the chat, Claude shows sources as small chips after sentences. They are not kept when the response is copied. The author checked the chats of R21 to R25: all five show chips. R21 to R24 also end with a written list of links, which is kept. R25 has no list, so its copied text has no links, although the chat shows "Searched the web" and nine chips (decision log 025, outcome; `data/responses/R25-search-evidence.md`). ChatGPT puts its links in the text, so they are kept. Criterion B (citations) may therefore be biased against Claude T5, and most of all against R25.

**Options considered.**

1. Score the copied text only, as for every other run, and state the limitation.
2. Add the chip domains to each T5 response before anonymisation.
3. Let the scorer consult the chats or screenshots when scoring B.

**Decision: option 1, with a sensitivity check after scoring.**

- All 18 responses are scored on the copied text only.
- After all scores are fixed, the author re-reads R25 with its screenshots and records separately the B record she would give with the chips visible.
- The official scores are not changed. The report gives the official B record and, next to it, the difference for R25.

**Why.**

- **Same rule for every run.** The rule applied to all 25 runs is that the copied response is what is scored. Changing it for one configuration after seeing the responses would be a change made on the basis of results.
- **Anonymisation.** Options 2 and 3 add information that identifies the tool (chip domains, screenshots of the Claude interface).
- **Evidence not available for all runs.** Only R25 has screenshots. For R21 to R24 the chips would have to be reconstructed from the chats, which cannot be checked later in the same way.
- **The bias is measured, not hidden.** The sensitivity check shows how much B depends on the chips in the case where they matter most.

## 4. Rubric v0.9.7

The rubric is updated from v0.9.6 to v0.9.7 to match the configurations actually run and the rules fixed during the runs. The criteria, failure codes and gold answers are unchanged. Changes:

- Configurations run: T1, T2, T3 and T5; T4 not run.
- Procedure (section 6): three-attempt rule for no-search runs; how search is forced in each tool; whether a search took place is judged from the response or, if the copied text does not show it, from screenshots; responses saved as copied (RTF, converted to Markdown); labels T1, T2, T3, T5.
- Reporting (section 7): T3–T1 comparison on complete pairs only (threshold met: EU-02, EU-03, EU-04); T1–T5 for the tools with search and T2–T5 for search within Claude; B sensitivity check on R25.

Rule 1 of section 6 says the rubric changes only to correct a verified error. This update changes no criterion and no score: it writes into the rubric the procedural decisions already logged in decision logs 022, 024 and 025, before any response is scored.

## 5. Next steps (in order)

1. **Anonymised copies.** Make one copy of each of the 18 responses, labelled S01 to S18 in random order. In the copies only: remove `utm_source=chatgpt.com` from links and remove opening lines that announce a search ("I'll check..."). The originals and `.md` files are not changed. The key (S number to run) is kept in a separate file, not opened while scoring.
2. **Scoring sheet.** A, B (record), C, D (one score per phase: 3 for EU-01, 3 for EU-02, 2 for EU-03, 2 for EU-04, 4 for EU-06), E, failure codes.
3. **Pilot of B, step 3** on the first two responses scored (decision log 018).
4. **Scoring** by the author. Claude does not score or decide contested calls, because Claude is one of the tools evaluated.
5. **Rescoring** of 2 responses after at least 48 hours; **sensitivity check** on R25; analysis.

## Limitations to state in the report

- Claude's source chips are not in the scored text (section 3).
- Search is partly visible in the anonymised responses through linked sources and style, so anonymisation is partial (rubric, section 6, step 4).
- The T5 prompt is the frozen prompt plus one sentence (decision log 025).

## Done on 2026-12-14 (evening)

- **Anonymised copies made** (step 1): `data/anonymised/S01.md` to `S18.md`. Order drawn with Python `random.Random(seed).shuffle` on the sorted run list; the seed and the key are in `data/key/` (not to be opened while scoring). Each file starts with its label and case. Changes in the copies only: `utm_source=chatgpt.com` removed from links, and the opening line removed where it announced a search (six responses). No other change; no tool name appears in any copy.
- **Scoring sheet built** (step 2): Claude Sheet "Scoring sheet, Stage 1", with the sheets Read me, Summary (one row per response; A counts and "complete on A" by formula), A detail (one row per mandatory source, 203 rows), D (one row per unit, 49 rows), Citations (working list for B) and Failure codes.
