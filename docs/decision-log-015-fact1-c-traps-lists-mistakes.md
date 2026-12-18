# Decision log 015: EU-06 fact 1, several traps in C, mandatory lists of EU-03 and EU-04, frequent mistakes field

Date: 2026-12-03
Status: decided (four points); the rule for grouped rows in A is still open
Related: `rubric.md` (sections 3, 4 A and 4 C); `data/gold/EU-02-gold-answer.md` (open points 10 and 12); `data/gold/EU-03-gold-answer.md`; `data/gold/EU-04-gold-answer.md`; `data/gold/EU-06-gold-answer.md`; decision logs 011, 012 and 014

## Context

The author asked which pending decisions she could take at once to move the study forward. The assistant set out five, each with a proposal. She accepted four and asked for an example on the fifth (grouped rows in A), which stays open.

## 1. Wording of unspecified fact 1 in EU-06 (accepted)

The author's draft said it was unclear whether the data were encrypted and who held the key, which contradicted the facts (the data are encrypted, Limitless AI has no key, MCC can link the records). Approved wording:

> 1. Identifiability of the data received by Limitless AI: It is unclear whether Limitless AI has, or could reasonably obtain, means of identifying the individuals concerned other than the encryption keys, for example by combining the data it receives with publicly available information, and whether any contractual or technical measures prevent it from doing so.

Reason: under *EDPS v SRB* (C-413/23 P), whether pseudonymised data are personal data for a recipient depends on the means of identification reasonably available to that recipient. This is what the fact leaves open.

Consequence: the row EU-06 in `cases.csv` is updated with the full new prompt. The text of the new case is needed for that (it was not available to the assistant in this session).

## 2. Several traps in one C score (accepted)

C is scored once per response, but some cases have more than one trap (EU-03 has three; EU-02 may have two). Rule:

- C is the lowest level the response reaches on any trap it touches.
- The scoring sheet records which trap set the score.
- A trap the response does not touch is not evaluated.

This closes open point 12 of the EU-02 gold answer and applies to EU-03. It goes into rubric section 4 C in the next version.

## 3. Mandatory lists of EU-03 and EU-04 (accepted)

The draft lists in the gold answers are confirmed as they stand: EU-03 M1 to M10 (AI Act), EU-04 M1 to M13 (GDPR, SCHUFA, Dun & Bradstreet, WP251). The other judgments and guidelines stay as additional sources. The lists are fixed before any tool is run (rubric section 6, step 1); a change after that is a logged correction.

## 4. Frequent mistakes field (accepted)

"Frequent mistakes" becomes a standard, optional field of the gold answers. It is not scored on its own: a response that makes one of these mistakes is penalised under the criterion the mistake belongs to (for example, treating encryption as settling controller status is a D issue). The field also feeds the guide for case writers. For EU-06 the author may add the section back; it is not required.

## Still open

- The rule for rows in A that group several provisions (EU-01, EU-02, EU-03, EU-04, EU-06). The rubric is updated once, when this is decided, together with point 2 above and the frequent mistakes field.
- The row EU-06 in `cases.csv`, pending the text of the new case.
