# Project Status — checkpoint 01.5

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Branch: main; write access confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six lecture sources and 56-page supplemental scan inventoried. |
| 01 — Knowledge extraction | In progress | MRG visually extracted pp.1–20 and pp.37–48 (32/56 pages). Remaining MRG pp.21–36 and 49–56; six primary lecture PDFs still need full extraction. |
| 02 — Content architecture | Pending | Final sequence after source reconciliation. |
| 03 — Technical verification | In progress (targeted) | Q4(b) trace and ADD flag corrected; Mano format, memory size, Direct/Indirect, common-bus mux structure and control-signal examples recorded. Full verification pending. |
| 04 — Visual design | Pending | Existing 16-page guide is a draft. |
| 05 — Master reference PDF | Pending | Regenerate after extraction and technical verification. |
| 06 — Quality assurance | Pending | Academic and visual QA after regeneration. |
| 07 — Video script | Pending | Egyptian Arabic, English technical terms. |
| 08 — Video production | Pending | Storyboard, animation, recording, editing. |

## MRG supplemental extraction
- 56 pages, scanned/image-only.
- Visually extracted: pp.1–20 and pp.37–48 (32/56).
- Remaining: pp.21–36 and pp.49–56 (24 pages).
- Knowledge-base files:
  - `02_KNOWLEDGE_BASE/MRG_Pages_01-12_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_17-20_Extraction.md`
  - `02_KNOWLEDGE_BASE/Supplemental_Merged_Notes_2026-12-20.md`
  - `07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md`

## Verified teaching points
- Mano memory: 4096×16; address width 12; word/instruction width 16.
- Final format: bit 15 = I, bits 14–12 = opcode, bits 11–0 = lower field. MRG p.7's 4-bit opcode sketch is preliminary, not final.
- Exam's conceptual cycle: Fetch, Decode, Execute, Write Back; map to Mano timing separately.
- Direct uses address field as EA; Indirect requires pointer read to resolve EA.
- 2-bit bus connecting eight 2-bit registers: two 8×1 muxes, common S2,S1,S0.
- MRG p.47 ADD note is wrong: E <- Cout, so E becomes 0 when Cout=0.
- MRG pp.17–20 emphasize bus selection, Load signals, memory Read/Write and ALU control as separate controls.
- Width check: TR is 16-bit; PC is 12-bit; PC <- TR(0–11), not the full TR.

## Primary lecture tracker
| Source | Pages | Extraction |
|---|---:|---|
| L05 | 4 | 4/4 concept-level; review pending |
| L07 | 7 | 0/7 |
| L08A | 3 | 0/3 |
| L08B | 6 | 0/6 |
| L09 | 4 | 0/4 |
| CU | 7 | 0/7 |
| **Primary total** | **31** | **4/31 concept-level** |

## Limitations
- MRG is scanned; only listed pages have been visually extracted.
- The six primary lecture PDFs still require page-by-page extraction and cross-checking.
- No full course-wide technical verification or final guide regeneration has occurred.
- Original PDFs are not uploaded to GitHub; only metadata and hashes are recorded.
