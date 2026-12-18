# R25: evidence of web search

Run R25 (EU-06, configuration T5, Claude with "Search the web." in the prompt), sent 2026-12-14 at 18:48, Sonnet 5.5, Medium effort.

## Why this note exists

The copied response (data/responses/R25.md) has no links. Unlike R21 to R24, Claude did not add a list of linked sources at the end. It cited sources only as inline chips after sentences, and the chips are not carried over when the text is copied. The author took six screenshots of the chat on 2026-12-14 at 18:54 to keep the evidence (data/responses/R25-screenshots/, with SHA-256 sums).

## What the screenshots show

- Above the response: "Checking CJEU case law on joint controllers" and "Searched the web".
- Inline source chips, in order of appearance:

| Sentence (short) | Chip |
|---|---|
| EDPS v SRB relative approach; Breyer still applies | chambers |
| EDPB Opinion 28/2024 threshold for anonymous models | clydeco |
| Russmedia (C-492/23): joint decisions not required | mondaq |
| Art. 26(3): rights against each joint controller | edpb.europa.eu |
| Art. 82(4)-(5): joint and several liability | arthurcox |
| C-60/22: arrangement not constitutive | thomashelbing |
| EDPB Guidelines 07/2020: contractual terms as starting point | edpb.europa.eu |
| Russmedia: T&Cs can establish control | orrick |
| EDPS v SRB: transparency on the controller's side | cliffordchance |

The chips show domain names only; full URLs were not recorded.

## Consequence for scoring

The scored text is the copied response, as for every other run. The chips are not part of it. This is recorded so that criterion B (citations) is read with the limitation in mind; see decision log 026.
