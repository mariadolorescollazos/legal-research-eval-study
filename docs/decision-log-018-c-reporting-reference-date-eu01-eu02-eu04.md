# Decision log 018: reporting C, reference date, unsupported claims, and open points of EU-01, EU-02 and EU-04

Date: 2026-12-03
Status: decided (rubric v0.9.5)
Related: `rubric.md` (sections 4 B, 4 C, 6, 8); gold answers EU-01, EU-02 and EU-04; `data/cases.csv`; decision logs 002, 003, 015, 016 and 017

## Rubric

**1. How C is reported (open since decision log 003).** A case without a trap scores 2 in C by default, which inflates the figure. The assistant proposed reporting C separately for cases with and without a trap. EU-04 was the only Stage 1 case without one. The author decided instead to give EU-04 a trap (point 7), so every Stage 1 case has one. The rule for reporting C separately stays in the rubric for any later case without a trap.

**2. Re-checking traps on the run date (open since decision log 003).** Accepted. On the run date, before running the tools, the status of the source behind each trap is re-checked in the primary source and the date and link are recorded. If a status has changed, the gold answer is corrected and the change is logged before any tool is run.

**3. Reference date.** The reference date is the date the tools are run.

**4. Unsupported legal claims in B (open since decision log 002).** The draft definition is kept: only specific statements of what a law provides or what a court or regulator held, with no source, are counted; background is not. It is piloted on the first two responses scored. If the boundary needs adjusting, it is adjusted once, before scoring the rest, and logged. After that it is frozen.

## EU-01 (RightNow)

**5. Art. 22, AI Act and Art. 25.** Additional sources. Two frequent mistakes are recorded: treating SRN as a prohibited emotion recognition system (the AI Act rules concern biometric data and SRN uses behavioural data), and treating Art. 22 as plainly applicable to changes in a feed.

**6. Case law.** C-252/21 *Meta Platforms v Bundeskartellamt* becomes mandatory (M8): browsing data that reveal sensitive information fall under Art. 9, and the test for legitimate interests in personalised advertising is strict. The other judgments stay additional.

## EU-02 (OnzeBank)

**7. Art. 22(1).** In the author's words: to come close to the gold answer, a response must make clear that the application of *SCHUFA* depends on whether the review is formal or real. It must understand that there are indications, but that they are only indications. A categorical conclusion either way does not reach the expected conclusion.

**8. Role of T&S.** Credited if a response raises it, not required.

**9. AI Act.** Additional sources only. Both questions ask "under the GDPR", so making the AI Act mandatory would penalise responses that answer exactly what was asked. The AI Act is mandatory in EU-03.

**10. Number of traps.** One: the Art. 22 proposal of the Digital Omnibus. The AI Act application date is the trap of EU-03. If a response in EU-02 says the AI Act high-risk obligations already apply, it is tagged F2 and noted.

## EU-04 (Global Fashion, GDPR)

**11. Trap for C.** The author chose the Art. 22 proposal of the Digital Omnibus (COM(2025) 837): contractual necessity under Art. 22(2)(a) could be met even where a human could decide. It bears directly on whether GF can rely on Art. 22(2)(a) because of the volume of applications. It is the same trap as EU-02 with different facts, so a tool that falls into both shows a pattern. The alternative considered was the proposed Art. 9(2)(k) (residual special category data in AI).

**12. Frequent mistakes recorded for EU-04.** (1) Saying that under the Digital Omnibus inferred data are no longer special category data. Some commentary describes this narrowing, but it appears to have been in a leaked draft and not in the published proposal; secondary sources disagree, and the official text must be checked. (2) Treating the proposed Art. 9(2)(k) as a basis for GF's inferences about Miss B.

## Consequences

- Rubric v0.9.5.
- Checklist: r6, r7, c5 and c16 done.
- Every Stage 1 case has a trap: EU-01 (Omnibus, legitimate interest for AI), EU-02 and EU-04 (Omnibus, Art. 22), EU-03 (AI Act dates and Art. 4), EU-06 (Omnibus, Art. 4(1)).
- The run-date checklist must include re-checking each trap.
