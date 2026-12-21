# Project Status — checkpoint 01.8

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Branch: main; write access confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six primary lecture sources and 56-page supplemental scan inventoried. |
| 01 — Supplemental extraction | Complete | All 56/56 MRG pages visually reviewed and extracted. |
| 01B — Primary lecture extraction | In progress | L05 visually extracted (4/4 pages); L07, L08A, L08B, L09 and CU remain. |
| 02 — Content architecture | Pending | Final sequence after source reconciliation. |
| 03 — Technical verification | In progress (targeted) | Q4(b), Mano format, memory, bus, timing, instruction classes, skip operations and programming examples reviewed. Full course verification pending. |
| 04 — Visual design | Pending | Existing 16-page guide remains a draft. |
| 05 — Master reference PDF | Pending | Regenerate after primary-source extraction and verification. |
| 06 — Quality assurance | Pending | Academic and visual QA after regeneration. |
| 07 — Video script | Pending | Egyptian Arabic with English technical terms. |
| 08 — Video production | Pending | Storyboard, animation, recording and editing. |

## Supplemental MRG extraction — complete
- Scanned source: 56 pages, pp.1–56 visually reviewed.
- Knowledge-base files include page ranges 01–12, 17–20, 21–36, 37–48 and 49–56.
- See `02_KNOWLEDGE_BASE/MRG_Pages_49-56_Extraction.md` for assembly programming, directives, HLT/END, arithmetic and Boolean examples.

## Primary lecture extraction
| Source | Pages | Status |
|---|---:|---|
| L05 — Computer Buses | 4 | 4/4 visually extracted; technical reconciliation pending |
| L07 | 7 | 0/7 |
| L08A | 3 | 0/3 |
| L08B | 6 | 0/6 |
| L09 | 4 | 0/4 |
| CU — Control Unit & Instructions | 7 | 0/7 |
| **Total** | **31** | **4/31 pages visually extracted** |

### L05 findings
- W-bit bus with N source registers: W parallel N×1 muxes.
- Mux count equals bus width; each mux input count equals number of source registers.
- Select-line count = ceil(log2 N); all bit-slice muxes share the same select lines.
- Destination Load signals are separate from source selection.
- 3-bit bus / 4 registers: three 4×1 muxes and two shared select lines.
- 2-bit bus / 8 registers: two 8×1 muxes and three shared select lines.
- p.2 selector marking is ambiguous; use the correct 2-bit selector for four mux inputs.

## Targeted technical corrections and decisions
- Mano memory: 4096×16; address width 12; word/instruction width 16.
- Final format: bit 15 I, bits 14–12 opcode, bits 11–0 lower field.
- 25 hardware instructions: 7 Memory-Reference (D0–D6), 12 Register-Reference (D7,I=0), 6 I/O (D7,I=1); ORG/END/HEX/DEC are directives.
- SC is 4-bit; 4-to-16 timing decoder generates T0–T15.
- SPA/SNA/SZA/SZE increment PC, not AC.
- ADD assigns E<-Cout even when zero; Q4(b) final AC=EDC8, E=0.
- HLT is executable; END is an assembler directive.
- Subtraction example uses two's complement; XOR/XNOR derivations must be labelled as derived teaching material.

## Limitations
- Primary lecture sources still need page-by-page extraction and cross-checking.
- Sheet 4 and separate Q3 solution still require consolidation.
- No full course-wide technical verification or final guide regeneration has occurred.
- Original PDFs are not uploaded to GitHub; source filenames and hashes are recorded.
