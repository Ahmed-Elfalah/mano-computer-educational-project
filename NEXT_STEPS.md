# Next Steps

## Stage 01 — Knowledge extraction
1. Finish MRG pages 49–56; pages 1–48 are now visually extracted.
2. Extract L07 page by page, separating generalized examples from Mano Basic Computer.
3. Extract L08A and L08B independently.
4. Extract L09 and its ADD worked example at instruction address 20 / operand address 320.
5. Extract Control Unit & Instructions, especially opcode/function decoding, timing, and flowchart.
6. Consolidate Sheet 4 and study-discussion sources.
7. Keep source tracker current; do not mark full verification complete.

## Stage 03 — Technical verification
- Verify Mano register widths and 4096×16 memory against primary sources.
- Verify all 25 instructions, opcode decoding, Direct/Indirect path and instruction-cycle flowchart.
- Verify common-bus mux count, shared select lines, source selection and destination Load controls.
- Verify SC/timing decoder, control signals, and register-transfer widths.
- Verify register-reference instruction encodings and operations; all skip conditions must increment PC, not AC.
- Recheck Q4(b); ADD must assign E <- Cout even when Cout=0.
- Reconcile four conceptual phases with detailed Mano timing.

## Release gates
- Do not regenerate final guide until source extraction and technical reconciliation are complete.
- Deliver editable source and PDF.
- Render every page; check Arabic typography, LTR equations, arrow directions, diagrams, clipping and page density.
- Mark final only after academic and visual QA.
