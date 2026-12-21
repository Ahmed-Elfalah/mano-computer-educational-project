# Next Steps

## Stage 01 — Knowledge extraction
1. Continue MRG visual extraction with pages 17–36, then 49–56.
2. Extract L07 page by page, preserving its generalized architecture example separately from Mano's datapath.
3. Extract L08A and L08B separately.
4. Extract L09 and its ADD example at address 20 / operand address 320.
5. Extract the Control Unit & Instructions source, including decoder, sequence counter, timing and flowchart.
6. Consolidate Sheet 4 and relevant study-discussion questions.
7. Update the tracker after each batch; do not mark technical verification complete.

## Stage 03 — targeted verification
- Verify Mano register widths and 4096×16 memory organization against the primary course sources.
- Verify the 25-instruction classification, opcode decode, Direct/Indirect path and instruction-cycle flowchart.
- Verify common-bus diagrams: mux count equals bus width; 2-bit bus connecting 8 registers uses two 8×1 muxes with three shared select lines.
- Recheck all Q4(b) micro-operations and trace. The ADD carry correction (E <- Cout = 0) is mandatory.
- Reconcile the four conceptual stages (Fetch, Decode, Execute, Write Back) with Mano's detailed timing sequence.

## Then
- Stage 02: finalize the teaching sequence after extraction is complete.
- Stage 03: resolve all source conflicts against actual diagrams.
- Regenerate the 16-page A4 Landscape guide only after source-grounded content is stable.
- Produce editable source and PDF; render every page and complete academic/layout QA before release.
