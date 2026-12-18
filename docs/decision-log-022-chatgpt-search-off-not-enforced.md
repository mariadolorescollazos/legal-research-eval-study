# Decision log 022: ChatGPT searches with web search off (2026-12-10)

Date: 2026-12-10
Status: rules fixed before the remaining ChatGPT no-search runs (R05, R07, R09); results completed after R09
Related: decision log 020 (tools and configurations); rubric v0.9.6, section 6; run log, sheet "Run log"; `data/responses/`

## What happened

ChatGPT (free plan) was set up with "Búsqueda en la web" off in Settings > Personalization (checked by screenshot at 16:23, after the first two runs). Think was not selected and "Busca en la web" was not pressed in the message box. Even so, some responses ended with links carrying `utm_source=chatgpt.com`, which ChatGPT adds only to links it retrieved by searching. No searching indicator was seen during these runs.

Each attempt was made in a new incognito window and a new chat, with the prompt copied exactly from `data/cases.csv`. Responses were copied as RTF so that the links were kept.

| Run | Case | Attempt | Sent | Search took place? | Evidence | Status |
|---|---|---|---|---|---|---|
| R01 | EU-01 | 1 | 15:59 | Yes | 3 links with utm_source=chatgpt.com (EUR-Lex: GDPR, DSA, AI Act) | Discarded, repeated |
| R03 | EU-02 | 1 | 16:15 | Yes | 5 links with utm_source=chatgpt.com (EUR-Lex GDPR; CURIA C-634/21, C-203/22, C-300/21; EDPB) | Discarded, repeated |
| R03 | EU-02 | 2 | 16:34 | No | No links. "Procesó durante 25s"; steps listed: "Analizó el marco jurídico", "Precisados los derechos aplicables" | Done |
| R01 | EU-01 | 2 | 16:46 | Yes | 3 links with utm_source=chatgpt.com (EUR-Lex: GDPR, DSA, EU Charter) | Discarded, repeated |
| R01 | EU-01 | 3 | 16:53 | Yes | 2 links with utm_source=chatgpt.com (EUR-Lex: GDPR, DSA) | Not run |

So far: 4 of 5 attempts searched with web search off.

ChatGPT also switched on reasoning by itself in some attempts ("Pensando", "Procesó durante"), although Think was not selected. This is recorded in the run log notes.

## Rules (agreed by the author before R05, R07 and R09 were run)

1. **Three attempts per run.** A no-search run whose response shows a search is discarded and repeated in a fresh chat, up to three attempts. If all three search, the run is marked "Not run". Agreed at 16:38. Applied to R01 (EU-01): all three attempts searched, so R01 is not run.
2. **Threshold for the ChatGPT search comparison.** The comparison between ChatGPT without search (T3) and ChatGPT with search (T1) is reported only if at least 3 of the 5 cases have a valid T3 response. Below that, the comparison is dropped and T3 is reported only as a finding on tool control. Agreed at 16:59, before the remaining runs.
3. **Analysis on complete pairs.** The T3–T1 comparison uses only cases with both responses. A missing T3 response is reported as missing data, with the reason.
4. **All attempts are kept.** Discarded attempts are saved as `data/responses/Rxx-attemptN.md`. Scoring them as a secondary configuration ("search off in Settings, actual behaviour") is optional and will be decided later. If they are scored, they are anonymised like the other responses.

## Why

- **The condition cannot be enforced in the free plan.** "Search off" does not guarantee that ChatGPT does not search. What the study can observe is how often it searches with the setting off. This is a finding in itself: a user who turns search off may still get retrieved sources.
- **The missing data may not be random.** EU-01 (GDPR, DSA and AI Act, with recent legislation) searched on all three attempts. If the tool searches more often on questions where currency matters, the cases left in T3 may be those least sensitive to the date, and a T3–T1 comparison would understate the effect of search on criterion C. This limitation is stated in the report.
- **Repeating until no search selects the response.** The valid T3 response is the attempt in which the tool did not search, which may differ from its usual behaviour. This is stated in the report.
- **Scores of individual responses are not affected.** Each response is still scored against its gold answer. The Claude configurations and the comparison between tools are not affected.
- The rules were fixed before the remaining runs so that the decision on the comparison does not depend on their results.

## Results (completed 2026-12-10, after R09)

Attempts made after the rules were fixed:

| Run | Case | Attempt | Sent | Search took place? | Evidence | Status |
|---|---|---|---|---|---|---|
| R05 | EU-03 | 1 | 17:06 | Yes | 4 links with utm_source=chatgpt.com (EUR-Lex: GDPR, AI Act; CURIA C-634/21; Article 29 WP newsroom item) | Discarded, repeated |
| R05 | EU-03 | 2 | 17:16 | No | No links; "Pensando" shown, no search indicator | Done |
| R07 | EU-04 | 1 | 17:47 | Yes | 4 links with utm_source=chatgpt.com (EUR-Lex: GDPR, AI Act; CURIA and EDPB home pages) | Discarded, repeated |
| R07 | EU-04 | 2 | 17:53 | No | No links; "Pensando" and "Sintetizando derechos" shown, no search indicator | Done |
| R09 | EU-06 | 1 | 18:01 | Yes | 3 links with utm_source=chatgpt.com (EUR-Lex GDPR; CURIA home page; EDPB Guidelines 07/2020) | Discarded, repeated |
| R09 | EU-06 | 2 | 18:05 | Yes | 1 link with utm_source=chatgpt.com (EDPB Guidelines 07/2020) | Discarded, repeated |
| R09 | EU-06 | 3 | 18:09 | Yes | 3 links with utm_source=chatgpt.com (EUR-Lex home page; EUR-Lex GDPR; EDPB Guidelines 07/2020) | Not run |

Summary of the ChatGPT no-search configuration (T3):

- **Attempts:** 12 in total; a search took place in 9 of them, with web search off in Settings.
- **First attempts:** all five searched.
- **Valid T3 responses:** 3 of 5 cases: EU-02 (R03), EU-03 (R05) and EU-04 (R07).
- **Not run:** EU-01 (R01) and EU-06 (R09); all three attempts searched in both.
- **Threshold (rule 2):** met (3 of 5). The T3–T1 comparison is reported on the three complete pairs, if the T1 runs for those cases are valid.
- **Search indicator:** no searching indicator was seen in any attempt. The only evidence of search was the `utm_source=chatgpt.com` links in the response.

Points for the report:

- The two cases that could not be run without search are EU-01 (GDPR, DSA and AI Act) and EU-06 (joint controllers, AI training data). Whether this reflects the subject matter cannot be determined from five cases; it is stated as an observation, not a finding.
- The three valid T3 responses are each the second attempt, after a first attempt that searched. Rule 4 applies: all attempts are kept.
