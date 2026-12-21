# Project Status — checkpoint 01.7

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Branch: main; write access confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six primary lecture sources and 56-page supplemental scan inventoried. |
| 01 — Supplemental extraction | Complete | All 56/56 MRG pages visually reviewed and extracted into page-range knowledge-base files. |
| 01B — Primary lecture extraction | In progress | Six primary lecture PDFs remain to be extracted and reconciled; L05 has concept-level intake only. |
| 02 — Content architecture | Pending | Final sequence after primary-source reconciliation. |
| 03 — Technical verification | In progress (targeted) | Q4(b), instruction format, memory, bus, control timing, instruction classes, skip operations and programming examples reviewed; full course verification pending. |
| 04 — Visual design | Pending | Existing 16-page guide remains a draft. |
| 05 — Master reference PDF | Pending | Regenerate after primary-source extraction and technical verification. |
| 06 — Quality assurance | Pending | Academic and visual QA after regeneration. |
| 07 — Video script | Pending | Egyptian Arabic with English technical terms. |
| 08 — Video production | Pending | Storyboard, animation, recording and editing. |

## MRG supplemental extraction — complete
- Source: 56-page scanned/image-only merged notes.
- Visually reviewed: pp.1–56 (56/56).
- Knowledge-base files:
  - `02_KNOWLEDGE_BASE/MRG_Pages_01-12_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_17-20_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_21-36_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_37-48_Extraction.md`
  - `02_KNOWLEDGE_BASE/MRG_Pages_49-56_Extraction.md`
  - `02_KNOWLEDGE_BASE/Supplemental_Merged_Notes_2026-12-20.md`
  - `07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md`

## Newly extracted material (MRG pp.49–56)
- Assembly translation pipeline: Assembly source -> Assembler -> binary machine representation.
- Distinguish 25 executable hardware instructions (7 Memory-Reference + 12 Register-Reference + 6 I/O) from four assembler directives: ORG, END, HEX, DEC.
- Program skeleton: ORG, instruction sequence, HLT, data declarations, END.
- HLT is an executable stop instruction; END is an assembler directive.
- Hardwired CU uses fixed logic gates; Microprogrammed CU uses microinstructions/control memory (notes identify ROM).
- Sum program: LDA A; ADD B; STA F; HLT, with A=10, B=20 -> F=30.
- Subtraction program uses two's complement: LDA B; CMA; INC; ADD A; STA F; HLT. For A=10, B=20, 16-bit result is FFF6h (-10).
- Assembly source fields: Labels, Instructions, Comments (slash comment convention).
- Direct ADD XX vs indirect ADD XX I distinction revisited.
- XOR: X Y' + X' Y; De Morgan form permits implementation with AND and NOT/CMA.
- XNOR: X'Y' + XY; analogous AND/NOT construction.
- The XOR assembly listing in the extraction is explicitly marked as a derived teaching example, not a verbatim instructor solution; CMA is 16-bit bitwise complement.

## Existing targeted verification and corrections
- Mano memory: 4096×16; address width 12; word/instruction width 16.
- Final instruction format: bit 15 I, bits 14–12 opcode, bits 11–0 lower field.
- 2-bit bus / 8 registers: two 8×1 muxes with shared S2,S1,S0.
- TR 16-bit to PC 12-bit: PC<-TR(0–11).
- 25 instructions: 7 Memory-Reference (D0–D6), 12 Register-Reference (D7,I=0), 6 I/O (D7,I=1).
- SC is 4-bit; 4-to-16 decoder generates T0–T15.
- SPA/SNA/SZA/SZE increment PC, not AC.
- Q4(b) final state AC=EDC8, E=0; ADD assigns E<-Cout even when Cout=0.

## Primary lecture tracker
| Source | Pages | Extraction |
|---|---:|---|
| L05 | 4 | 4/4 concept-level; technical review pending |
| L07 | 7 | 0/7 |
| L08A | 3 | 0/3 |
| L08B | 6 | 0/6 |
| L09 | 4 | 0/4 |
| CU | 7 | 0/7 |
| **Primary total** | **31** | **4/31 concept-level** |

## Limitations
- MRG is supplemental, scanned; visual extraction is complete but technical claims still require primary-source reconciliation where noted.
- Primary lecture PDFs and Sheet 4 still require full extraction and cross-checking.
- No full course-wide technical verification or final guide regeneration has occurred.
- Original source PDFs are not uploaded to GitHub; filenames and hashes are recorded.
