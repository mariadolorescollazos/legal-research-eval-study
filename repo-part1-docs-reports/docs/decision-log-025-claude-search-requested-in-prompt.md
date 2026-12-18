# Decision log 025: Claude with search requested in the prompt (T5)

Date: 2026-12-14
Status: agreed by the author on 2026-12-14 (16:51), after the T2 runs and before any response was scored
Related: decision logs 022 (ChatGPT search not enforced) and 024 (Claude search control); run log

## Problem

With its default configuration (T2), Claude searched in 1 of 5 runs (R16). ChatGPT with search forced (T1) searched in 5 of 5. A comparison of T1 with T2 therefore mixes two differences: the model, and whether a search took place. On criterion C (currency) in particular, a difference between the tools could come from search rather than from the model.

## Decision

1. **New configuration.** A fifth configuration is added: **T5, Claude with search requested in the prompt**. Its runs are R21 (EU-01), R22 (EU-02), R23 (EU-03), R24 (EU-04) and R25 (EU-06).
2. **Prompt.** Each prompt is the frozen text from `data/cases.csv`, followed by one new line with the sentence **"Search the web."** Nothing else is added.
3. **Setup.** Same account, settings, model and effort as T2: Sonnet 5.5, Medium effort, memory paused, location off. Each run uses a new chat. The runs take place on 2026-12-14, a date for which the traps were already re-checked (decision log 023).
4. **Recording.** Whether a search took place is recorded from the response (links or a stated search). If Claude does not search despite the request, the run is kept and recorded as such; it is not repeated.
5. **Use in the analysis.**
   - The comparison between the tools with search uses ChatGPT T1 against Claude T5.
   - The effect of search within Claude uses T2 against T5.
   - T2 stays in the study as Claude's default behaviour.

## Why

- **Documented control.** Anthropic's help page on web search (support.claude.com, article 10684626, checked 2026-12-13) says that to ensure Claude uses web search, the user should include "Search the web" or "Use web search" in the prompt. This is the product's documented way to force search. It is the counterpart of ChatGPT's "Busca en la web" button, which the user also presses for each message.
- **Not the same as the instruction rejected for ChatGPT.** Adding "do not search" to the ChatGPT prompt was rejected in decision log 022. That case was different: ChatGPT has its own control, and the study was testing whether that control works. Here the sentence in the prompt is Claude's own documented control.
- **Timing.** The decision was taken after seeing which T2 runs searched, but before any response was scored. No result on the quality of the responses was known when it was taken.

## Limitations to state in the report

- **Different mechanisms.** Search is forced by a button in ChatGPT and by a sentence in the prompt in Claude. The sentence may affect the answer beyond triggering search, for example its length or how much it relies on sources.
- **Prompt not identical.** The T5 prompt is not the frozen prompt. It is the frozen prompt plus one sentence.
- **Added after the original design.** T5 was not in the design fixed in decision logs 019 and 020. It was added during the runs to address the imbalance described above.

## Outcome (added 2026-12-14, 18:56, before any scoring)

All five T5 runs were made on 2026-12-14 between 18:33 and 18:48 (Sonnet 5.5, Medium effort). Claude searched in 5 of 5.

| Run | Case | Time | Searched | Links in the copied response |
|---|---|---|---|---|
| R21 | EU-01 | 18:33 | Yes | 8, in a source list at the end |
| R22 | EU-02 | 18:40 | Yes | 11, in a source list at the end |
| R23 | EU-03 | 18:43 | Yes | 5, in a source list at the end |
| R24 | EU-04 | 18:45 | Yes | 9, in a "Searched:" line at the end |
| R25 | EU-06 | 18:48 | Yes | 0; no source list (evidence: screenshots and `data/responses/R25-search-evidence.md`) |

**Inline source chips are lost when copying.** In the chat, Claude shows sources as small chips after sentences. The author checked the chats of R21 to R25: all five show these chips. Copying the response to RTF keeps the text and any written links, but not the chips. R21 to R24 also end with a written list of links, which is kept; R25 has none, so its copied text has no links at all.

**Consequence.** The scored text of every run is the copied response, as for all other runs. For Claude T5, part of the source attribution visible to the user (the chips, and which sentence each source supports) is not in the scored text. This affects criterion B (citations), and R25 most. It is to be handled in decision log 026, before scoring, and stated as a limitation in the report.
