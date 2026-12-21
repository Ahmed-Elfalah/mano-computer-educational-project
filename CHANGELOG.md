# Changelog

## 2026-12-21 — Checkpoint 01.5
- Extracted MRG pp.17–20 into `MRG_Pages_17-20_Extraction.md`.
- Documented bus select, register Load, Memory Read/Write and ALU controls as distinct control dimensions.
- Recorded the 16-bit TR to 12-bit PC transfer as PC <- TR(0–11).
- Flagged the exchange example for datapath/timing verification rather than generalizing a single-bus simultaneous-source assumption.
- Updated project status, next steps and extraction count: 32/56 MRG pages visually reviewed (pp.1–20 and 37–48).

## 2026-12-21 — Checkpoint 01.4
- Visually extracted MRG pp.1–12.
- Recorded 2-bit bus / 8-register mux structure, Mano 4096×16 memory, final instruction format, four conceptual instruction-cycle stages, and Direct/Indirect behavior.
- Flagged the preliminary 4-bit opcode sketch on p.7 as non-final.

## 2026-12-21 — Checkpoint 01.3
- Registered the 56-page scanned supplemental source.
- Extracted MRG pp.13–16 and pp.37–48; independently recalculated Q4(b).
- Corrected ADD carry behavior: E <- Cout, Cout=0 therefore E=0.
- Separated generalized 32-bit and 10+30 datapaths from Mano Basic Computer.

## 2026-12-18 — Checkpoint 01.2
- Verified GitHub repository and write access; initialized documentation and source register.

## Checkpoint 01.1 — local intake
- Inventoried six replacement lecture sources (31 pages total); recorded hashes and scope.
- Completed L05 concept-level extraction; other primary lectures pending.
