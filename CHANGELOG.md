# Changelog

## 2026-12-21 — Checkpoint 01.6
- Extracted MRG pp.21–36 into `MRG_Pages_21-36_Extraction.md`.
- Documented worked Direct ADD (instruction 20 / operand 320), its microoperations and control table.
- Recorded 7+12+6 instruction classification, 3:8 opcode decoder, 4:16 timing decoder and SC behavior.
- Extracted instruction-cycle branch flowchart and Register-Reference instruction encodings.
- Corrected handwritten Skip-operation errors: SPA/SNA/SZA/SZE increment PC, not AC.
- Added CMA worked example: 9257h -> 6DA8h.
- Updated project status and next steps. MRG pages 1–48 visually reviewed; pp.49–56 remain.

## 2026-12-21 — Checkpoint 01.5
- Extracted MRG pp.17–20: bus selection, Load, memory Read/Write and ALU controls.
- Recorded width-checked PC <- TR(0–11).
- Flagged exchange example for datapath/timing verification.

## 2026-12-21 — Checkpoint 01.4
- Extracted MRG pp.1–12: common bus, Mano memory, final instruction format, four-stage cycle and Direct/Indirect.

## 2026-12-21 — Checkpoint 01.3
- Extracted MRG pp.13–16 and pp.37–48; recalculated Q4(b).
- Corrected ADD carry behavior: E <- Cout, Cout=0 therefore E=0.
- Separated generalized 32-bit and 10+30 examples from Mano Basic Computer.

## 2026-12-18 — Checkpoint 01.2
- Verified GitHub repository and write access; initialized project documentation.

## Checkpoint 01.1
- Inventoried six primary lecture sources; recorded hashes and scope; completed L05 concept-level intake.
