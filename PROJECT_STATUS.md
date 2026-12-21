# Project Status — checkpoint 01.6

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Branch: main; write access confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six primary lecture sources and 56-page supplemental scan inventoried. |
| 01 — Knowledge extraction | In progress | MRG visually extracted pp.1–48 (48/56). Remaining pp.49–56; primary lecture PDFs still require full page-by-page extraction. |
| 02 — Content architecture | Pending | Final sequence after primary-source reconciliation. |
| 03 — Technical verification | In progress (targeted) | Q4(b), instruction format, memory, bus, control timing, instruction classes and skip operations reviewed; full course verification pending. |
| 04 — Visual design | Pending | Existing 16-page guide remains a draft. |
| 05 — Master reference PDF | Pending | Regenerate after extraction and technical verification. |
| 06 — Quality assurance | Pending | Academic and visual QA after regeneration. |
| 07 — Video script | Pending | Egyptian Arabic with English technical terms. |
| 08 — Video production | Pending | Storyboard, animation, recording and editing. |

## MRG supplemental extraction
- 56 pages, scanned/image-only.
- Visually extracted: pp.1–48 (48/56).
- Remaining: pp.49–56 (8 pages).
- Knowledge-base files:
  - `02_KNOWLEDGE_BASE/MRG_Pages_01-12_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_17-20_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_21-36_Extraction.md`
  - `02_KNOWLEDGE_BASE/Supplemental_Merged_Notes_2026-12-20.md`
  - `07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md`

## Newly verified material (MRG pp.21–36)
- Direct ADD example at instruction address 20, operand address 320: T0 AR<-PC; T1 IR<-M[AR], PC++; T2 decode/address; DR<-M[AR]; AC<-AC+DR.
- 25 instruction classes: 7 Memory-Reference (D0–D6), 12 Register-Reference (D7,I=0), 6 I/O (D7,I=1).
- Hardwired CU combines opcode decoder outputs, I, timing signals, status conditions and control gates.
- SC is 4-bit; 4-to-16 decoder generates T0–T15. Final instruction microoperation clears SC to return to T0.
- Fetch/decode: T0 AR<-PC; T1 IR<-M[AR], PC<-PC+1; T2 AR<-IR(0–11), D0–D7<-Decode IR(12–14), I<-IR(15).
- Register-reference condition r=D7 I' T3; I/O and Register-Reference execute at T3; memory-reference execution uses T4+ as needed, with optional indirect EA resolution at T3.
- Register-reference operations and encodings CLA 7800, CLE 7400, CMA 7200, CME 7100, CIR 7080, CIL 7040, INC 7020, SPA 7010, SNA 7008, SZA 7004, SZE 7002, HLT 7001 extracted.
- Critical handwritten error corrected: conditional skip instructions increment PC, not AC.
- CMA example p.36: AC=9257 -> 6DA8, E unchanged.

## Existing verified distinctions
- Mano memory: 4096×16; address width 12; word/instruction width 16.
- Final instruction format: bit 15 I, bits 14–12 opcode, bits 11–0 lower field.
- 2-bit bus / 8 registers: two 8×1 muxes with shared S2,S1,S0.
- TR 16-bit to PC 12-bit: PC<-TR(0–11).
- Q4(b) final state AC=EDC8, E=0; ADD must assign E<-Cout.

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
- MRG is scanned; extraction is visual and page-specific.
- Primary lecture PDFs still require page-by-page extraction and cross-checking.
- No full course-wide technical verification or final guide regeneration has occurred.
- Original PDFs are not uploaded to GitHub; metadata and hashes are recorded.
