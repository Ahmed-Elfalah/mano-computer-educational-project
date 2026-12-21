# Project Status — checkpoint 01.4

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Default branch: main
- Write access: confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six lecture sources inventoried; 56-page supplemental merged scan registered. |
| 01 — Knowledge extraction | In progress | MRG visually extracted for pp.1–16 and pp.37–48. Remaining MRG pages 17–36 and 49–56; six individually registered lecture PDFs still require page-by-page extraction. |
| 02 — Content architecture | Pending | Sequence to be finalized after source reconciliation. |
| 03 — Technical verification | In progress (targeted) | Q4(b) recalculated; ADD carry-flag correction recorded. Common-bus and instruction-format interpretation notes recorded. Full course verification pending. |
| 04 — Visual design | Pending | Existing 16-page guide remains a draft; diagrams to be regenerated after verification. |
| 05 — Master reference PDF | Pending | Do not call existing draft source-verified. |
| 06 — Quality assurance | Pending | Academic, completeness, rendering and layout QA after regeneration. |
| 07 — Video script | Pending | Egyptian Arabic with English technical terms. |
| 08 — Video production | Pending | Storyboard, animation, recording and editing. |

## Supplemental merged source extraction
- MRG: 56 pages, scanned/image-only.
- Visually extracted: pp.1–16 and pp.37–48 (28 pages total).
- Remaining: pp.17–36 and pp.49–56 (28 pages).
- Extraction files:
  - `02_KNOWLEDGE_BASE/MRG_Pages_01-12_Extraction.md`
  - `02_KNOWLEDGE_BASE/Supplemental_Merged_Notes_2026-12-20.md`
  - `07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md`

## Important verified distinctions
- Mano memory: 4096 × 16; address width 12 bits; word/instruction width 16 bits.
- Final Mano format: I bit at bit 15, opcode bits 14–12, lower 12 bits at 11–0.
- MRG p.7 shows a preliminary 4-bit opcode sketch; do not use as the final Mano format.
- MRG p.8 uses the exam's four conceptual phases: Fetch, Decode, Execute, Write Back.
- MRG pp.10–11 explain Direct vs. Indirect; the latter requires an extra pointer read to resolve the effective address.
- For the 2-bit bus connecting 8 two-bit registers, use two 8×1 muxes sharing S2,S1,S0.
- MRG p.47's ADD note is wrong: E <- Cout; with Cout=0, E becomes 0.

## Course source tracker
| Source | Pages | Current extraction |
|---|---:|---|
| L05 | 4 | 4/4 concept-level; technical review pending |
| L07 | 7 | 0/7 |
| L08A | 3 | 0/3 |
| L08B | 6 | 0/6 |
| L09 | 4 | 0/4 |
| CU | 7 | 0/7 |
| MRG supplemental | 56 | Targeted visual extraction 28/56 |
| **Registered lecture total** | **31** | **4/31 concept-level** |

## Current limitations
- MRG is image-only; only the listed pages have been visually extracted.
- Six primary lecture PDFs have not yet been fully extracted and cross-checked.
- No full course-wide technical verification has been completed.
- Original source PDFs remain external; repository records metadata and hashes, not their binaries.
- Regenerate the 16-page A4 Landscape guide only after source reconciliation and technical verification.
