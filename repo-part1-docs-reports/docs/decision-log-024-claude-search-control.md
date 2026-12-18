# Decision log 024: how web search is controlled in Claude (2026-12-13)

Date: 2026-12-13
Status: first decision agreed before any Claude run; revised after the R11 test (see "Outcome of the R11 test and final decision")
Related: decision logs 020 (tools and configurations) and 022 (ChatGPT search not enforced); run checklist, step 4; run log

## What the Claude account shows

The Claude runs use a new free account, created on 2026-12-13 in a private Safari window, separate from the author's own account. Settings on that account before the first run:

- **Memory and preferences.** "Generate memory from chats" was paused; memory was empty; instructions were empty.
- **Privacy.** "Help improve our AI models" was off; "Location metadata" was turned off.
- **Capabilities.** Left at their defaults: artifacts, charts and "Create and edit files" on; "Use the internet while making files" off.
- **Model and effort.** Sonnet 5.5 at "Medium" effort, the free-plan default; not changed.
- **Web search.** There is no web search switch in Settings or in the message box.
- **Permission mode.** Below the message box. "Manual" is selected by default; its description says Claude asks before using new tools or opening new sites.

## Decision

Step 4 of the run checklist said that, with no web search switch, Claude would run only with search on. Instead, the permission mode is used as the control:

1. **Claude without search (T4: R11, R13, R15, R17, R19).** In Manual mode, any request from Claude to search or to open a site is declined. If the response nevertheless shows a search (links or citations retrieved during the run), the 3-attempt rule of decision log 022 applies.
2. **Claude with search (T2: R12, R14, R16, R18, R20).** In Manual mode, any request to search or open a site is approved. Claude cannot be forced to search, unlike ChatGPT with "Busca en la web". If Claude does not search, the run is kept and recorded as "search available, not used". This difference between the tools is stated in the report.
3. **Test on R11.** Whether Manual mode asks before a web search is checked on the first run (R11). If Claude searches without asking, the runs stop and this decision is revisited.

## Why

- The permission mode gives the user a direct, visible control over search. ChatGPT's setting was not enforced (decision log 022).
- Fixing the rule before the first Claude run keeps the decision independent of the results.
- Leaving capabilities, model and effort at their defaults follows the approach used for ChatGPT: only memory, personalisation and location are turned off.

## Outcome of the R11 test and final decision

**Test result.** R11 (EU-01) was sent at 22:44 in Manual mode. Claude did not ask for permission and searched anyway. The response opens with "I'll check whether the Digital Omnibus has changed the GDPR or AI Act framework before answering" and ends with four sources (PwC, Osborne Clarke, Orrick, Legal 500). Manual mode does not gate web search. The response is kept as `data/responses/R11-attempt1.md`.

**Product documentation.** Anthropic's help page on web search (support.claude.com, article 10684626, checked 2026-12-13) states that in the new Claude experience there is no web search toggle and that Claude searches the web when it helps. This matches what the account shows.

**Options considered.** The author considered two options:

- **(A) Default configuration only.** Run Claude in its default configuration only.
- **(B) Three-attempt rule.** Apply the three-attempt rule of decision log 022 to the no-search runs.

**Decision: option A (agreed by the author on 2026-12-13, 22:55).**

1. **One configuration.** Claude has one configuration in this study, its default: search available, used when Claude decides (label T2). R12, R14, R16, R18 and R20 are run.
2. **Runs not made.** R11, R13, R15, R17 and R19 (T4) are marked "Not run": the product offers no way to turn search off. R11 attempt 1 is kept as the record of the test and is not scored.
3. **Configurations in the study.** The study has three:
   - ChatGPT without search (T3), valid for 3 of 5 cases;
   - ChatGPT with search forced (T1), 5 of 5;
   - Claude default (T2).

**Why option A.**

- **What the three-attempt rule tests.** For ChatGPT, the rule tested a promise the product makes: a switch labelled "web search off". The result (search in 9 of 12 attempts) is a finding about the product.
- **No such promise in Claude.** Claude makes no such promise. Repeating attempts until Claude does not search would only select the responses in which the model chose not to search. That is not a configuration a user can choose, so it would not measure anything about the product.
- **Prompt instruction rejected.** Adding "do not search" to the prompt was rejected for the same reasons as for ChatGPT: it changes the frozen prompt and may change the answer itself (decision log 022 discussion).
- **What the study still measures.** The effect of search is still measured on the three complete ChatGPT pairs (EU-02, EU-03, EU-04). The comparison between the tools is made on all five cases, ChatGPT with search against Claude default, with the difference in search control stated in the report.
- **Finding for the report.** The difference in search control between the tools is itself a finding. ChatGPT offers a switch that is not respected. Claude offers no switch and says so.

## Results of the Claude runs (2026-12-14)

All five T2 runs were made on 2026-12-14 in the same account and settings (memory paused, location off, Sonnet 5.5 at Medium effort, permission mode Manual). Claude never asked for permission before searching.

| Run | Case | Sent | Search took place? | Evidence |
|---|---|---|---|---|
| R12 | EU-01 | 16:14 | No | No links; the response says the Digital Omnibus proposals "may have moved since my information ends" |
| R14 | EU-02 | 16:19 | No | No links |
| R16 | EU-03 | 16:23 | Yes | Opens with "I'll check the current application dates"; cites one web source (ishighriskai.com) |
| R18 | EU-04 | 16:28 | No | No links; the response says it is based on its own knowledge "with no live research" |
| R20 | EU-06 | 16:44 | No | No links; the response says it answered "from knowledge without running a search" |

With search available, Claude searched in 1 of 5 runs (R16, the AI Act case), and in the R11 test on EU-01 (2026-12-13). On EU-01 it searched once (R11) and did not search once (R12), with the same prompt and settings.
