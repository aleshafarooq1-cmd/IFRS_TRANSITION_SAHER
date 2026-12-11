# Audit Committee Deck: Checks and Grades (Draft 3)

**File:** `Deck/ifrs-transition-saher-deck.pptx` (Draft 3: 17 slides, 16:9, with speaker notes). Earlier drafts are kept as `ifrs-transition-saher-deck-draft1.pptx` and `-draft2.pptx`, with their checks in `deck-checks-and-grades-draft1.md` and `-draft2.md`.
**Baseline:** CFO Paper Draft 6 and Transition Manual Draft 4 (approved by you; figures identical to the Paper Draft 5 and Manual Draft 3 named in the brief, both read in full).
**Date:** 11 December 2026. Grades are Claude's own and have not been independently reviewed.

## Changes from Draft 2 (found by re-inspecting every slide at higher resolution)

- **Slide 7 (restated P&L):** every IFRS 18 amount that differs from IAS 1 (130, (70), 1,690, 140, 40, 1,945, (350), (60), (25)) is now green bold, with a key, so the reader sees what moved without comparing columns.
- **Text sizes:** body text raised to at least 14 pt where it had fallen below: roadmap phase descriptions (12 to 14 pt), decision cards (14 to 15 pt), Appendix B (13 to 14 pt), executive summary panel (15 to 16 pt).
- **Title slide:** the title is now left-aligned with the subtitle and date line (it was centred while they were left-aligned).
- **Layout:** the half-empty roadmap cards and summary panel were tightened.
- **Wording:** the roadmap's "op. profit" / "op. cash" abbreviations are now spelled out.

## Slide plan (20 minutes, with the appendix not presented)

| # | Slide | Brief topic |
|---|---|---|
| 1 | Title | Title and executive summary |
| 2 | Agenda: 20 minutes, four decisions | Title and executive summary |
| 3 | IFRS 18 moves our profit lines, not our profit | Title and executive summary |
| 4 | Three things change in how we report | What is changing and when |
| 5 | Pakistan adopted IFRS 18 on the IASB's date | What is changing and when |
| 6 | Our restatement year has already started | What is changing and when |
| 7 | Operating profit falls Rs 155m; profit before tax is unchanged | Impact on numbers |
| 8 | Three reclassifications explain the Rs 155m | Impact on numbers |
| 9 | Cover stays above 4.0x, but headroom shrinks about 30% | Impact on numbers (EBITDA, covenant) |
| 10 | Reported operating cash flow rises Rs 220m: presentation only | Impact on numbers (IAS 7) |
| 11 | Four decisions for the Audit Committee today | Governance and decisions |
| 12 | Adjusted PAT moves into the financial statements as an MPM | Governance and decisions |
| 13 | Five transition risks and how we are managing them | Risks and mitigations |
| 14 | Implementation roadmap to the first IFRS 18 annual report | Roadmap and next steps |
| 15 | Next steps and what we ask of the Committee | Roadmap and next steps |
| 16 | Appendix A: sources | Appendix |
| 17 | Appendix B: items not verified or still to be confirmed | Unverified items (final slide) |

## Pass/fail checks (re-run on Draft 3)

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | 12–18 slides | **Pass** | 17 slides |
| 2 | Figures match the Paper and Manual | **Pass** | An automated scan of all slide text and notes found every number verbatim in Paper Draft 6 or Manual Draft 4, with no exceptions |
| 3 | Source line on every factual slide | **Pass** | Slides 3–15 each carry a pinpoint source line. Slides 1–2 (title, agenda) and 16 (source list) state no standards facts, and slide 17 lists the unverified items |
| 4 | No invented citations or figures | **Pass** | Every paragraph cited was checked against the IFRS Foundation texts this session. Risk ratings are labelled as management's proposal |
| 5 | All five agenda topics covered | **Pass** | Agenda slide maps each topic to its slides |
| 6 | Final slide lists unverified items | **Pass** | Slide 17 |
| — | File validity, timing and visual QA | **Pass** | `validate.py`: all validations passed. Speaker-note timings total 18.5 minutes plus 1.5 for questions, matching the agenda. All 17 slides were inspected |

## Grades

| Graded area | Draft 1 | Draft 2 | Draft 3 | Evidence |
|---|---:|---:|---:|---|
| Cross-document consistency | 9.5 | 10 | **10** | Every figure is verbatim from the Paper or Manual (automated scan, no exceptions). The P&L mirrors Paper §5.1 line for line, including the 350 / 60 split. Terms, owner titles, dates and conclusions match the Paper and Manual |
| Citation rigour | 9.5 | 9.5 | **9.5** | Pinpoint source lines on all 13 factual slides (IFRS 18, IAS 7 and IAS 34 paragraphs; ICAP pp. 162–163; the S.R.O. marked unpaginated); no fabricated references. *Why not 10:* the paragraphs were checked through a text-extraction tool rather than a full verbatim reading, as slide 17 discloses. Another redraft cannot fix this; it would need a verbatim reading of the standards |
| Executive clarity and completeness | 9.5 | 9.5 | **9.5** | Agenda and timings fit 20 minutes; one message per slide title; changes highlighted on the P&L; body text at 14 pt or above on content slides; four explicit decisions; risks with owners; roadmap and next steps. *Why not 10:* the restated P&L remains a 17-row table, kept in full because the brief requires revenue and all restated subtotals; it is now highlighted, explained in the commentary panel and summarised in the notes |
| Fictional data integrity | 10 | 10 | **10** | Only figures from the brief, Paper and Manual; assumptions (5% rate, NCI nil, FX basis) are labelled provisional or as CFO judgements |
