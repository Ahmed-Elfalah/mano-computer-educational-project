# Project Status — checkpoint 01.9

## Repository
- Canonical repository: https://github.com/Ahmed-Elfalah/mano-computer-educational-project
- Branch: main; write access confirmed.

## Stage progress
| Stage | Status | Evidence / notes |
|---|---|---|
| 00 — Project setup and source intake | Complete | Six primary lecture sources and 56-page supplemental scan inventoried. |
| 01 — Supplemental extraction | Complete | MRG 56/56 pages visually extracted. |
| 01B — Primary lecture extraction | In progress | L05 4/4 and L07 7/7 visually extracted (11/31 pages); L08A, L08B, L09 and CU remain. |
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
| L08A | 3 | 0/3 |
| L08B | 6 | 0/6 |
| L09 | 4 | 0/4 |
| CU — Control Unit & Instructions | 7 | 0/7 |
| **Total** | **31** | **11/31 pages visually extracted** |

### L05 findings
- W-bit bus with N source registers: W parallel N×1 muxes.
- Mux count equals bus width; select-line count = ceil(log2 N); select lines are shared.
- Destination Load is independent of source selection.
- 3-bit / 4-register: three 4×1 muxes, two select lines.
- 2-bit / 8-register: two 8×1 muxes, three select lines.
- p.2 has an ambiguous extra selector mark; use two selector bits for four mux inputs.

### L07 findings
- Four conceptual phases: Fetch, Decode, Execute, Write Back.
- IR, DR, PC, AR and AC roles recorded.
- Direct uses the address field as EA; Indirect follows a pointer to obtain EA.
- The one-vs-two memory-access comparison concerns operand resolution/access; instruction fetch is common to both.
- L07 pp.5–6 contain a separate 256K×32 / 64-register architecture example (32-bit instruction, 18-bit address, 7-bit opcode, 6-bit register field). Do not mix it with Mano Basic Computer.
- Use Mano-specific sizes for Mano answers: AC 16, AR 12, DR 16, IR 16, PC 12.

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
- L08A/L08B/L09/CU and Sheet 4 still need extraction and reconciliation.
- No full course-wide technical verification or final guide regeneration has occurred.
- Original source PDFs are not uploaded to GitHub; filenames and hashes are recorded.
