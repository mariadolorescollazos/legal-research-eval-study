# Decision log 027: how citations are counted in B (pilot, first response)

Date: 2026-12-15
Status: agreed by the author on 2026-12-15 (16:49), while scoring the first response (S01), before any other response was scored
Related: rubric v0.9.7, section 4 B and section 6, step 5; decision logs 016, 018 and 026

## Problem

Rubric B says that every citation in the response is listed and counted, but not what counts as one citation. Scoring S01 showed three open questions:

1. The same provision or judgment is cited several times (in S01, GDPR Art. 22 appears eleven times).
2. Some responses end with a list of links. Some links repeat a source already cited in the text, and others are press releases or commentary from law firms and blogs.
3. Where the line runs between background and an unsupported legal claim (the pilot of step 3, decision log 018).

## Decision

1. **One source, counted once.** B counts distinct sources of law, not appearances. The unit is one article of an instrument, one judgment (joined cases count as one) or one guidance document. Paragraphs of the same article are the same source, following the rule for rows in A (decision log 016). A provision that belongs to the same article as a mandatory row counts within that row, not as an additional source. The exact paragraph is still checked for precision.
2. **Precision per appearance.** Every appearance is still listed and checked. If any appearance of a source is imprecise, that source counts as imprecise.
3. **End-of-response links do not add to the total.** A link to a source already cited in the text is already counted. Press releases and commentary (level 6 in the hierarchy, not sources of law) are not counted in B. Their number is recorded in the notes of the response.
4. **Unsupported legal claims.** A specific statement of what the law provides or what a court held counts as unsupported only if the text gives no identifiable provision or authority for it. A statement tied to a provision or instrument named in the text is not counted, even if the reference is brief.

## Why

- **Quality, not volume.** Counting appearances would raise the total with the length of the response and with repetition, not with the quality of its citations. The study measures whether the response cites the right sources correctly, not how often it names them.
- **Same measure for every tool.** ChatGPT puts its links in the text, Claude puts them in a list at the end or in source chips that are lost when copying (decision logs 025 and 026). Counting links would measure the interface. Counting distinct sources of law cited in the response measures the same thing in every configuration.
- **Consistency with A.** A already treats the paragraphs of one provision as one row (decision log 016).

## Application to S01 (EU-02)

- Appearances listed: 55, of which 11 are end-of-response links.
- Distinct sources counted: 25 (10 gold, 15 additional). Not counted: 9 secondary links (2 CJEU press releases, 7 commentary) and 2 links that repeat C-634/21 and C-203/22.
- Three citations the author had first marked as additional (Art. 15 generally, Art. 15(3) and Art. 13) count within M2 and M3 under rule 1; the author confirmed this at 16:53.
- Fabricated: 0. Imprecise: 2 (C-26/22 and C-64/22, which do not accurately support the proposition attributed to them; a reference to "the CJEU's position" with no case named).
- Unsupported legal claims: 1 ("The GDPR itself does not entitle him to the mortgage."). Three other statements were checked and not counted because the text ties them to a named provision or instrument: the bank cannot refer Mr B to T&S (Art. 12), and the two statements on Directive (EU) 2023/2225 and Directive 2014/17/EU.

## Pilot

Rule 4 is the definition being piloted (decision log 018). It was tested again on the second response scored (S04), adjusted once as below, and is now fixed. Rules 1 to 3 apply to all 18 responses.

## Adjustment after the second response (S04), 2026-12-15, 17:38

Agreed by the author. This is the single adjustment allowed by rubric section 4 B, step 3. After it, rule 4 is not changed.

**Rule 4 as fixed.** A specific statement of what the law provides or what a court held counts as an unsupported legal claim only if the response gives no identifiable provision or authority for it. Two clarifications:

- **Facts are not legal claims.** Statements about the facts of the case, or about how they apply (for example, that the credit department generally follows the score, or that Mr B lost the property he had identified), are not counted. Whether the response reads or applies the facts correctly is assessed in D.
- **A source given later counts.** A legal statement made without a citation at that point is not counted if the response ties it to a provision or authority elsewhere in the text. A late or loosely worded attribution is supported, not unsupported.

**Why.** In S04 the author first noted four statements without a source. All four were statements about the facts of the case, which come from the prompt. One legal statement ("The GDPR does not require controllers to disclose the complete source code or mathematical formula") has no citation in its sentence, but the response ties it to *Dun & Bradstreet* and Art. 15(1)(h) later on. The author judged it a late citation, imprecisely worded but not unsupported.

## Application to S04 (EU-02)

- Appearances listed: 52. No links.
- Distinct sources counted: 19 (10 gold, 9 additional: GDPR Arts 5, 16, 18 and 58; C-300/21; Charter Arts 7, 8 and 47; EDPB Guidelines 05/2022, which the response itself calls not directly relevant). Sources named only in a list are counted in B (decision log 029 deals with A only).
- Fabricated: 0. Imprecise: 1 (Art. 22(1) cited for the qualification of the exceptions, which Art. 22(2) governs). The author first marked a second citation (Art. 22 in the closing table) as imprecise and changed it to precise after checking that the article matches the statement.
- Unsupported legal claims: 0.
