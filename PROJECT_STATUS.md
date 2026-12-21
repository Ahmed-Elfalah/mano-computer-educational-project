# Project Status — checkpoint 02.0

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Branch: main; write access confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six primary lecture sources and 56-page supplemental scan inventoried. |
| 01 — Supplemental extraction | Complete | MRG 56/56 pages visually extracted. |
| 01B — Primary lecture extraction | In progress / source blocked | L05 4/4 and L07 7/7 extracted (11/31). L08A and L08B source PDFs are listed in SOURCE_REGISTER but their file contents are not currently accessible from the Library search results; page-level extraction is paused rather than guessed. |
| 02 — Content architecture | Pending | Final sequence after source reconciliation. |
| 03 — Technical verification | In progress (targeted) | Q4(b), Mano format, memory, bus, cycle, Direct/Indirect, instruction classes, skip operations and assembly examples reviewed. Full course verification pending. |
| 04 — Visual design | Pending | Existing 16-page guide remains a draft. |
| 05 — Master reference PDF | Pending | Regenerate after primary-source extraction and verification. |
| 06 — Quality assurance | Pending | Academic and visual QA after regeneration. |
| 07 — Video script | Pending | Egyptian Arabic with English technical terms. |
| 08 — Video production | Pending | Storyboard, animation, recording and editing. |

## Supplemental MRG extraction
- Complete: all 56/56 pages visually reviewed.
- See `02_KNOWLEDGE_BASE/MRG_Pages_49-56_Extraction.md` for Assembly programming, directives, HLT/END, arithmetic and Boolean operations.

## Primary lecture extraction
| Source | Pages | Status |
|---|---:|---|
| L05 — Computer Buses | 4 | 4/4 visually extracted |
| L07 — Instruction Cycle | 7 | 7/7 visually extracted |
| L08A | 3 | Registered; source PDF must be reattached for visual extraction |
| L08B | 6 | Registered; source PDF must be reattached for visual extraction |
| L09 | 4 | Pending |
| CU — Control Unit & Instructions | 7 | Pending |
| **Total** | **31** | **11/31 pages visually extracted** |

## Source-access blocker — L08A/L08B
SOURCE_REGISTER records:
- L08A: `computer-architecture-lecture-8-2026-10-27-labelled-28d6b5e4.pdf` (3 pages), scope: programs, memory segments, preliminary instruction formats and memory sizing.
- L08B: `computer-architecture-lecture-8-2026-11-17-labelled-5dbcd611.pdf` (6 pages), scope: Mano registers, 10+30 data path, control-signal examples including exchange.
- Their filenames and SHA-256 hashes are preserved in `SOURCE_REGISTER.md`.
- Current Library search did not return either original PDF. The source contents must be reattached before page-by-page transcription, diagram review or technical reconciliation.
- No content has been fabricated from the filename/scope metadata.

## Targeted technical decisions
- Mano memory: 4096×16.
- Mano instruction format: I bit 15, opcode bits 14–12, lower field bits 11–0.
- 25 instructions: 7 Memory-Reference, 12 Register-Reference, 6 I/O; ORG/END/HEX/DEC are directives.
- SC is 4-bit; 4-to-16 timing decoder produces T0–T15.
- SPA/SNA/SZA/SZE increment PC, not AC.
- ADD assigns E<-Cout even when zero; Q4(b) final AC=EDC8, E=0.
- HLT is executable; END is assembler directive.
- Subtraction uses two's complement; XOR/XNOR assembly is derived teaching material and CMA complements all 16 bits.

## Limitations
- L08A/L08B original PDFs are needed to continue accurate primary-source extraction.
- L09/CU and Sheet 4 still need extraction and reconciliation.
- No full course-wide technical verification or final guide regeneration has occurred.
- Original source PDFs are not uploaded to GitHub; filenames and hashes are recorded.
