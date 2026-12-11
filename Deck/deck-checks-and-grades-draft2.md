# Audit Committee Deck: Checks and Grades (Draft 2)

**File:** `Deck/ifrs-transition-saher-deck.pptx` (Draft 2: 17 slides, 16:9, with speaker notes). Draft 1 is kept as `ifrs-transition-saher-deck-draft1.pptx`, with its checks in `deck-checks-and-grades-draft1.md`.

## Changes from Draft 1

- **Agenda slide added (slide 2):** five sections with slide ranges and minutes that add up to 20 (5.5 + 5.5 + 4 + 3.5 + 1.5 for questions).
- **Timing fixed:** the speaker notes in Draft 1 added up to about 24 minutes. They now add up to 18.5 minutes of presentation, matching the agenda.
- **Restated P&L (slide 7)** now splits finance costs into the interest on running finance and the term loan (350) and lease interest (60), shown as "(410) combined" under IAS 1, exactly as in Paper §5.1. A commentary point on the associate was added.
- **Risk register (slide 13)** cells were shortened to one idea each and the font raised to 14 pt. Owners use the Paper's full titles.
**Baseline:** CFO Paper Draft 6 and Transition Manual Draft 4. The brief named Paper Draft 5 and Manual Draft 3; you approved the later versions, which have identical figures. Both named files were read in full before the deck was built.
**Date:** 11 December 2026. Grades are Claude's own and have not been independently reviewed.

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

## Pass/fail checks (re-run on Draft 2)

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | 12–18 slides | **Pass** | 17 slides |
| 2 | Figures match the Paper and Manual | **Pass** | An automated scan of all slide text and notes found every number verbatim in Paper Draft 6 or Manual Draft 4 (no exceptions). Key figures: revenue 18,000; GP 3,600; operating profit 1,845 to 1,690 (−155); PBFIT 1,945; interest 350 + leases 60 = 410; FX loss 25; PBT 1,510; profit 1,060; EBITDA 2,145 to 1,990; cover 5.23x / 4.85x / 4.57x; headroom 505 / 350 / 250; Adjusted PAT 1,031.5; cash flow 395 / 135 / 40 / 300 and +220 / +175 / −395 |
| 3 | Source line on every factual slide | **Pass** | Slides 3–15 each carry a pinpoint source line, with 31 distinct paragraph references; the S.R.O. is marked unpaginated. Slides 1–2 (title, agenda), 16 (source list) and 17 (unverified items) state no standards facts |
| 4 | No invented citations or figures | **Pass** | Every paragraph cited was checked against the IFRS Foundation texts this session. No figures beyond the Paper and Manual. Risk ratings are labelled as management's proposal |
| 5 | All five agenda topics covered | **Pass** | See the slide plan; the agenda slide maps each topic to slides |
| 6 | Final slide lists unverified items | **Pass** | Slide 17 |
| — | File validity and visual QA | **Pass** | `validate.py`: all validations passed; changed slides re-rendered and checked |

## Grades

| Graded area | Draft 1 | Draft 2 | Evidence |
|---|---:|---:|---|
| Cross-document consistency | 9.5 | **10** | The P&L now mirrors Paper §5.1 line for line, including the 350 / 60 finance-cost split. Every figure is verbatim from the Paper or Manual (automated scan, no exceptions). Terms match: operating profit; profit before financing and income taxes; Option A / Option B; MPM; provisional tax and NCI. So do the dates (FY 2027 comparative, Q1 FY 2028, FY 2028) and conclusions (Option A preferred, no early adoption, lender agreement first, best-estimate cash treatment). Owner titles follow the Paper |
| Citation rigour | 9.5 | **9.5** | Pinpoint source lines on all 13 factual slides (31 distinct paragraph references, plus ICAP pp. 162–163 and the S.R.O.). *Why not 10:* paragraph checks were made through a text-extraction tool, as disclosed on slide 17 |
| Executive clarity and completeness | 9.5 | **9.5** | The agenda maps the 20 minutes and highlights the decision section; the notes now time to 18.5 minutes; the risk register reads at a glance; every brief topic has its own slides. *Why not 10:* the restated P&L (slide 7) is still a 17-row table. It is kept in full because the brief requires revenue and the restated subtotals, and the commentary panel and notes summarise it |
| Fictional data integrity | 10 | **10** | Only brief, Paper and Manual figures; assumptions (5% rate, NCI nil, FX basis) are labelled provisional or as CFO judgements; the one non-source number in Draft 1 (an axis label) had already been removed |
