# Supplemental Knowledge Extraction — merged notes

Source: `merged-lectures-notes-2026-12-20.pdf` (56 scanned pages). This is a targeted extraction of the portions relevant to Mano Basic Computer and the supplied final-exam trace, not a complete transcription.

## PDF pp. 14–16 — register and organization notes
- p.14 provides concise descriptions: IR holds the current instruction; DR holds data being processed; PC holds the next instruction address; AR holds a memory address; AC stores intermediate arithmetic/logic results.
- p.15 is headed “Mano's computer basic registers” but also introduces a proposed 10+30 datapath and a generic instruction-flow sketch. Treat this 10+30 datapath as a separate design example, not as the Mano 4096×16 organization.
- p.16 lists TR as 16-bit, INPR as 8-bit (one byte), and OUTR as 8-bit. It describes TR as temporary result storage and INPR/OUTR as input/output data registers.
- p.13 immediately before this section contains a different generalized 32-bit architecture (AR/PC 18-bit; DR/IR/AC 32-bit). Those values must not be copied into Mano Basic Computer study material.

## PDF pp. 37–41 — instruction execution
### Expanded conceptual sequence
The notes label five activities: Fetch → Decode → Read Effective Address → Execute → Write Back. For the Mano timing model, explain the mapping:
- Fetch: T0 and T1.
- Decode: T2.
- Read Effective Address: T3 only when indirect addressing requires it; for Direct addressing this step is skipped/no additional memory read.
- Execute: T4 onward, depending on instruction.
- Write Back: destination register update is part of the instruction's execution micro-operations in Mano's timing sequence; do not invent a separate universal write-back timing state.

### Explicit timing details
- T0: AR ← PC.
- T1: IR ← M[AR], PC ← PC + 1.
- T2: D0…D7 ← Decode IR(12–14); AR ← IR(0–11); I ← IR(15).
- T3: for indirect memory-reference instructions, AR ← M[AR]; otherwise no additional indirect address read.
- Example 1 (p.38–39) demonstrates indirect ADD and execution at T4/T5.
- Example 2 (p.40–41) demonstrates Direct AND: T3 does nothing because I=0; operand is read from M[AR] during execution.

## PDF pp. 43–48 — exact exam program
The handwritten Example 3 reproduces the supplied exam program and initial state. See [the Q4(b) source audit](../07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md) for the full checked trace, the exact memory table, and the ADD carry-flag correction.

## Teaching implications
1. Show the student's four exam-cycle stages using T0–T4+ and annotate the optional indirect-address operation at T3.
2. Do not force every instruction through an indirect read; Direct mode resolves the effective address from the address field already loaded into AR.
3. Separate instruction-level conceptual labels from the Mano control timing signals.
4. For ADD, explicitly assign E ← Cout, including when Cout=0.
5. Keep generalized 32-bit/10+30 diagrams visually separated from the Mano Basic Computer diagrams.
