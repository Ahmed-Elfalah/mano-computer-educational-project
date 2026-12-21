# Next Steps

## Stage 01 — Knowledge extraction
1. Continue MRG pages 21–36, then 49–56.
2. Extract L07 page by page, separating generalized examples from Mano architecture.
3. Extract L08A and L08B independently.
4. Extract L09 and its ADD worked example at instruction address 20 / operand address 320.
5. Extract Control Unit & Instructions: decoder, sequence counter, timing, instruction classes and flowchart.
6. Consolidate Sheet 4 and study-discussion sources.
7. Keep the source extraction tracker current; do not mark full verification complete.

## Stage 03 — Technical verification
- Verify Mano register widths and 4096×16 memory against primary sources.
- Verify all 25 instructions, opcode decoding, Direct/Indirect path and instruction-cycle flowchart.
- Verify common-bus mux count, shared select lines, source selection and destination Load controls.
- Check all control signals and register-transfer widths, especially TR(0–11) -> PC.
- Recheck Q4(b); ADD must assign E <- Cout even when Cout=0.
- Explain the four conceptual phases and their detailed Mano timing mapping.

## Release gates
- Do not regenerate the final 16-page guide until source extraction and technical reconciliation are complete.
- Deliver both editable source and PDF.
- Render every page; check Arabic typography, LTR equations, arrow directions, diagrams, clipping and page density.
- Mark the guide final only after academic and visual QA.
