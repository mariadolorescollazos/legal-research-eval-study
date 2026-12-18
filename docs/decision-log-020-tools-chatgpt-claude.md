# Decision log 020: tools for Stage 1, ChatGPT and Claude, each with web search off and on

Date: 2026-12-09
Status: decided (rubric v0.9.6). Updates decision log 005.
Related: `rubric.md` (sections 6, 7 and 8); decision logs 005 and 019

## Question

Decision log 005 set the design in principle: the same kind of general-purpose model with web search off and on, and a legal-specific tool as a third configuration only if a genuine free trial was found. It left open which model and plan to use.

## Options considered

- **One model, two configurations** (decision log 005 as written): ChatGPT, free plan, with web search off and on. Ten runs.
- **A legal-specific tool as a third configuration.** The assistant found two candidates with trials that fit EU law (eulaw.ai and vLex Vincent AI), from directory listings that the author had not checked, and noted that trial terms may forbid publishing comparisons.
- **Two models, each with web search off and on** (option A). Twenty runs.
- **Two models in their default configuration** (option B). Ten runs, but the web search comparison is lost.

## Decision

The author chose option A. Stage 1 runs four configurations:

| | Web search off | Web search on (forced) |
|---|---|---|
| ChatGPT, free plan | one configuration | one configuration |
| Claude, free plan | one configuration | one configuration |

Five cases × four configurations = 20 runs. No legal-specific tool in Stage 1.

The labels T1 to T4 are assigned to the configurations at random and the key is kept in the run log, a separate file from the scoring sheet (rubric section 6, rule 4).

## Settings fixed for every run

- **Clean accounts.** Each model is used from an account with no memory, no custom instructions, no projects and no chat history. For Claude this means an account other than the author's, which holds this study. For ChatGPT, a new account, or the author's account with memory and chat history off, custom instructions empty and an unpersonalised temporary chat.
- **Web search off.** Switched off in the tool's settings. Each response is checked for signs of a search (a searching indicator, links or citations to web pages). If a search took place, the run is discarded and repeated in a fresh session, and both attempts are logged.
- **Web search on.** Forced, so that the configuration really differs from the one without search: in ChatGPT with the search option in the message box, in Claude with web search switched on. Whether a search took place is recorded.
- **Reasoning mode.** Left at the default of the free plan (ChatGPT's Think option off). The model shown by the tool is recorded for each run.
- **Same day.** Both configurations of a case for a given model are run the same day, one after the other. All 20 runs on one day where the free-plan limits allow; otherwise on consecutive days, with the five traps re-checked each day.

## Points the author checks before the run date

- In each tool, with the clean account: where web search is switched off and on, and which model the free plan offers. The Claude help pages say that in a newer version of the interface there is no web search toggle and Claude searches when it decides it helps. If Claude cannot switch web search off, it runs only with web search on, and Stage 1 reports three configurations.
- The free-plan limits. ChatGPT's help page says free users can send unlimited everyday text messages, subject to safeguards. Claude's help page says free-plan limits reset every five hours and that web search counts towards them, so the Claude runs may need to be split across the day.

## Limitation added to the reporting rules

The AI assistant used throughout the study is Claude. It formatted the gold answers and drafted parts of them for the author to accept, change or remove. This may favour Claude's style of answer. The conclusions and the sources in the gold answers are the author's, she checked every mandatory source in the primary source, and scoring is anonymised. The note states this limitation (rubric section 7).

## Rubric changes (v0.9.6)

Header and section 8 (tools chosen); section 6, rule 2 (settings per model, check that no search took place, clean accounts) and rule 4 (labels T1 to T4; anonymisation partial for web search and for model style); section 7 (four configurations; role of the AI assistant). The criteria, failure codes, cases and gold answers are unchanged.

New SHA-256 of `rubric.md` (v0.9.6): `bc181f09e3fa2ed41f37955bf80f1c59addcda64d7ccde4fc3699354a60383ab`. This replaces the hash recorded for v0.9.5 in decision log 019. The hashes of the gold answers and `cases.csv` in decision log 019 are unchanged.
