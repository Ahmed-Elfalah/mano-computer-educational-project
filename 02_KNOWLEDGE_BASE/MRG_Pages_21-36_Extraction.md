# Supplemental Knowledge Extraction — MRG pages 21–36

Source: merged-lectures-notes-2026-12-20.pdf (56-page scanned source). This extraction is based on visual inspection of PDF pages 21–36.

## PDF pp.21–23 — Worked Direct ADD and control-signal table

### Worked instruction at address 20
- Initial instruction location: PC=20.
- Memory[20] contains an ADD instruction with address field 320 (the handwritten example depicts ADD M[320]).
- The required operation is AC <- AC + M[320].
- The lecture explicitly walks through:
  1. AR <- PC (T0): select instruction address 20.
  2. IR <- M[AR], PC <- PC+1 (T1): fetch instruction; PC advances to 21.
  3. Decode (T2): opcode identifies ADD; AR receives IR(0–11), i.e. 320.
  4. DR <- M[AR]: read operand from memory location 320.
  5. ADD AC,DR: ALU adds DR to AC; result is retained in AC.
- The conceptual diagram labels Fetch, Decode, Read Operand, Execute and Write Back. This is an expanded explanation of the four-stage exam framing, not a replacement for it.

### Control table on p.23
The table records these control settings:
| Register transfer / operation | S2 S1 S0 | Destination / control |
|---|---|---|
| AR <- PC | 010 | LD(AR)=1 |
| IR <- M[AR] | 111 | Read=1, LD(IR)=1 |
| AR <- IR(0–11) | 101 | LD(AR)=1 |
| DR <- M[AR] | 111 | Read=1, LD(DR)=1 |
| AC <- AC + DR | 000 | ALU=ADD, LD(AC)=1 |

Keep the bus selection, memory Read, ALU function and destination Load as distinct control dimensions.

## PDF p.24 — Classification of the 25 Mano instructions
The lecture explicitly divides the 25 instructions into:
- 7 Memory-Reference instructions (opcode D0 through D6; count is seven because both endpoints are included).
- 12 Register-Reference instructions (opcode D7 with I=0).
- 6 I/O instructions (opcode D7 with I=1).
Total = 7 + 12 + 6 = 25.

Memory-reference opcode mapping shown:
- 000 AND
- 001 ADD
- 010 LDA
- 011 STA
- 100 BUN
- 101 BSA
- 110 ISZ

Register-reference and I/O instructions use the special D7 decode; the I bit separates the two classes.

## PDF pp.25–30 — Hardwired Control Unit and instruction timing

### Control-unit purpose (p.25)
- The datapath requires coordinated control signals such as Clear, Load, Write, Read, Increment and bus select S2,S1,S0.
- The Control Unit generates these signals so the required microoperations happen at the correct time.
- The instruction's IR fields and timing signals are inputs to the control logic.

### Opcode decoder (p.26)
- IR(12–14) feeds a 3-to-8 decoder, generating D0–D7.
- IR(15) is the I mode bit.
- D0–D6 identify Memory-Reference instructions.
- D7 is a special class: I=0 selects Register-Reference; I=1 selects I/O.
- IR(0–11) contains the address or function field, depending on instruction class.

### Microoperations and sequence counter (p.27)
- An instruction is carried out through one or more microoperations.
- A complex instruction such as ADD requires multiple timing steps: operand transfer into DR, then ALU addition into AC.
- SC is a 4-bit Sequence Counter; a 4-to-16 decoder produces timing signals T0–T15.
- The control logic combines decoded opcode, I, timing signals and status conditions to generate datapath control signals.

### SC progression (p.28)
- SC increments to advance through timing states.
- At the final timing state for an instruction, SC is cleared (SC <- 0), returning the next instruction to T0.
- A microoperation may be completed in one timing state; multiple independent control actions may occur together if the hardware supports them.
- The note's key distinction: completion is signaled by clearing SC, not by assuming every instruction uses the same number of timing states.

### Fetch and decode timing (pp.28–30)
- T0: AR <- PC.
- T1: IR <- M[AR], PC <- PC+1.
- T2: AR <- IR(0–11), D0–D7 <- Decode IR(12–14), I <- IR(15).
- The p.29–30 bus-control discussion gives:
  - T0: select PC on bus (010), LD(AR)=1.
  - T1: select memory output on bus (111), Memory Read=1, LD(IR)=1, INC(PC)=1.
  - T2: select IR field path (101), LD(AR)=1; opcode decode and I capture occur in parallel.
- Do not confuse the T2 source-bus selector with the decoder output D0–D7.

## PDF p.31 — Complete high-level instruction-cycle flowchart
After T0/T1 Fetch and T2 Decode:
1. If D7=1 and I=0: Register-Reference instruction; execute at T3.
2. If D7=1 and I=1: I/O instruction; execute at T3.
3. If D7=0 (D7'=1): Memory-Reference instruction.
   - If I=0 (Direct): AR already contains the Effective Address; no indirect address-read step is needed. Proceed to instruction execution.
   - If I=1 (Indirect): at T3, AR <- M[AR](0–11) to resolve the Effective Address; then execute the memory-reference instruction.
4. At instruction completion, return to the next fetch cycle (SC is cleared as required by the instruction).

This branch structure must be shown explicitly in the final flowchart; opcode D7 is not an ordinary indirect memory-reference instruction.

## PDF pp.32–36 — Register-Reference instructions and example

### Timing class distinction (p.32)
- Register-Reference and I/O instructions execute in one instruction-specific timing state at T3 after Fetch and Decode.
- Memory-Reference instructions may require additional timing states (T4, T5, etc.) for operand access and execution; Indirect addressing also uses T3 to resolve EA.

### Register-reference condition (p.33)
- Register-Reference decode condition: r = D7 I' T3.
- The function field is IR(0–11), with function bits B0–B11.
- Examples:
  - CLA = rB11 = 7800h: AC <- 0.
  - CLE = rB10 = 7400h: E <- 0.
  - CMA = rB9 = 7200h: AC <- AC' (one's complement).

### Remaining register-reference operations (pp.34–35)
- CME = rB8 = 7100h: E <- E'.
- CIR = rB7 = 7080h: circular right shift through E; AC(15) <- E, E <- AC(0), and AC shifts right.
- CIL = rB6 = 7040h: circular left shift through E; AC(0) <- E, E <- AC(15), and AC shifts left.
- INC = rB5 = 7020h: AC <- AC + 1.
- SPA = rB4 = 7010h: if AC(15)=0 (AC nonnegative), skip next instruction by PC <- PC+1.
- SNA = rB3 = 7008h: if AC(15)=1 (AC negative), skip next instruction by PC <- PC+1.
- SZA = rB2 = 7004h: if AC=0, skip next instruction by PC <- PC+1.
- SZE = rB1 = 7002h: if E=0, skip next instruction by PC <- PC+1.
- HLT = rB0 = 7001h: S <- 0; halt execution. SC is cleared as part of the completion/stop behavior.

### Critical source corrections (pp.34–35)
The handwritten notes incorrectly write AC <- AC+1 in the conditional Skip descriptions for SPA/SNA/SZA/SZE. The Mano Basic Computer behavior is to increment PC, not AC, when the condition is true. Preserve the exact exam convention:
- SPA: If AC(15)=0 then PC <- PC+1.
- SNA: If AC(15)=1 then PC <- PC+1.
- SZA: If AC=0 then PC <- PC+1.
- SZE: If E=0 then PC <- PC+1.
Do not copy the handwritten AC-target typo into teaching material.

### CMA worked example (p.36)
- Initial values shown: AC=9257h, PC=20, M[20]=7200h, E=0.
- Fetch: T0 AR<-PC=20; T1 IR<-M[AR]=7200, PC<-21.
- Decode: T2 identifies D7=1 and I=0; function field selects B9 (CMA).
- Execute: rB9 at T3 complements AC.
- One's complement of 9257h is 6DA8h, so AC=6DA8h. E remains 0.

## Teaching and QA decisions
1. Preserve the four conceptual exam phases (Fetch, Decode, Execute, Write Back) and explain the operand/effective-address substeps inside Execute.
2. In diagrams, show the timing labels T0, T1, T2, optional indirect T3, then instruction-specific T3 or T4+ paths.
3. Make the 3-to-8 opcode decoder and 4-to-16 timing decoder separate blocks.
4. Distinguish D7 classification (Register-Reference vs I/O) from D0–D6 Memory-Reference classification.
5. Explicitly show skip operations changing PC, never AC.
6. Clearly label the p.21–23 ADD example as a separate practice example (PC=20, operand address 320), not the user's Q4(b) program.
7. Keep source notes and corrections visibly distinguished in the final guide.
