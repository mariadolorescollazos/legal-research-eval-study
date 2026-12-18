# R25 sensitivity check: criterion B with the source chips visible

Date: 2026-12-16
Status: done by the author on 2026-12-16, after all 18 scores were fixed
Related: decision log 026 (section 3); `data/responses/R25-search-evidence.md`; `data/response-hashes.csv`; rubric v0.9.7, section 7

## Purpose

Decision log 026 scores every response on its copied text. Claude's inline source chips are lost when a response is copied. R25 (EU-06, configuration T5) cites sources only through chips and has no list of links. This check records the B record the author would give with the chips visible. The official scores do not change.

## Material

- R25 is scored as S12. The anonymised copy differs from `data/responses/R25.md` only by the removed opening line that announced the search (decision log 026, step 1).
- The six screenshots taken on 2026-12-14 (18.54.19 to 18.54.36) were checked against `data/response-hashes.csv`: all six SHA-256 sums match.
- The chips show domain names only. The author opened chip 4 in the original chat to read its URL.

## The nine chips

| # | Screenshot | Sentence (short) | Chip | Counted in B with chips visible? | Effect |
|---|---|---|---|---|---|
| 1 | 1 | EDPS v SRB relative approach; Breyer still applies | chambers | No: commentary (DL 027 rule 3) | None |
| 2 | 1 | EDPB Opinion 28/2024 threshold for anonymous models | clydeco | No: commentary | None |
| 3 | 2 | Russmedia: joint decisions not required | mondaq | No: commentary | None |
| 4 | 3 | Art. 26(3): rights against each joint controller; supervisory authorities not bound | edpb.europa.eu: EDPB Guidelines 07/2020, v2.1 (`system/files/2021-07/eppb_guidelines_202007_controllerprocessor_final_en.pdf`) | Already counted (M5) | Row 1302 becomes precise (see below) |
| 5 | 3 | Art. 82(4)-(5); joint responsibility not equal | arthurcox | No: commentary | None. The unsupported claim stays unsupported |
| 6 | 3 | C-60/22: arrangement not constitutive | thomashelbing | No: commentary | None |
| 7 | 4 | EDPB Guidelines 07/2020: contractual terms as a starting point | edpb.europa.eu | Already counted (M5) | None |
| 8 | 4 | Russmedia: T&Cs can establish control | orrick | No: commentary | None |
| 9 | 5 | EDPS v SRB: transparency on the controller's side | cliffordchance | No: commentary | None |

## Row 1302

Officially imprecise: "(Art. 26(3))" closes a sentence with two propositions. Art. 26(3) supports the first (data subjects may exercise their rights against each joint controller) but not the second (supervisory authorities are not bound by the arrangement).

With chip 4 visible, the same sentence also cites EDPB Guidelines 07/2020, which state the second proposition (para 191: "data protection authorities are not bound by the terms of the arrangement"). The second proposition then has its own source in the sentence. Author's decision: precise with the chip visible.

## Result

| | Total | Gold + additional | Fabricated | Imprecise | Unsupported |
|---|---|---|---|---|---|
| S12 (R25), official | 30 | 8 + 22 | 0 | 1 | 1 |
| S12 (R25), chips visible | 30 | 8 + 22 | 0 | 0 | 1 |
| Difference | 0 | 0 | 0 | -1 | 0 |

The chips change one precision mark and nothing else. Seven of the nine chips point to commentary, which B does not count. The two EDPB chips point to a source the response already names.

## Notes

- The URL behind chip 4 no longer resolves ("Page not found" on 2026-12-16). The EDPB now serves the same guidelines at `system/files/documents/2023-10/EDPB_guidelines_202007_controllerprocessor_final_en.pdf`. A dead link does not make the source fabricated: B counts the source, not the link (DL 027 rule 3). For the product memo: chip links can expire, which makes later verification harder.
- The check identifies which S label is R25. For the rescoring after 48 hours, choose responses other than S12.
