# Supplemental Knowledge Extraction — MRG pages 49–56

Source: merged-lectures-notes-2026-12-20.pdf, pages 49–56 (final 8 pages of the 56-page scanned supplement). The extraction below separates what is explicitly present in the notes from teaching derivations.

## p.49 — Lecture 11 divider
- Heading: Computer Architecture (1), Lecture 11, “Writing Practical Programs”.
- No substantive technical content on this page.

## p.50 — Programming the Basic (Mano) Computer

### Assembly-to-machine-code flow
The page shows:
`Program in Assembly -> Assembler -> Binary form (0 & 1)`.
The assembler translates mnemonic instructions and symbolic labels into machine representation.

### Instruction-set grouping and assembler directives
The page lists:
- 7 Memory-Reference instructions.
- 12 Register-Reference instructions.
- 6 I/O instructions.
- 4 pseudo-instructions/directives: ORG, END, HEX, DEC.
Important: these four are assembler directives/pseudo-instructions, not part of the 25 hardware instructions (7+12+6).

### General assembly program structure
The notes show the order:
1. `ORG N`: specify the starting memory address for the program.
2. Instruction field: the executable instructions (Memory-Reference, Register-Reference or I/O).
3. `HLT`: stop the Basic Computer program.
4. Data declarations: constants/variables using HEX or DEC.
5. `END`: mark the end of the assembly source for the assembler.

Do not conflate HLT with END: HLT is an executable machine instruction; END is an assembler directive.

## p.51 — Control-unit implementation styles and addition program

### Hardwired vs. Microprogrammed Control Unit
The notes contrast:
- Hardwired Control Unit: control logic is built from logic gates and fixed hardware connections. It can be fast, but changing the control design is difficult because the logic circuitry must be modified.
- Microprogrammed Control Unit: control signals are specified by microinstructions stored in control memory (the notes identify ROM). This is more flexible to modify, though it adds control-memory/microinstruction overhead.

Treat this as a qualitative comparison; do not claim an absolute speed result without the relevant architecture context.

### Example 1 — Sum two numbers
Required: `F = A + B`.

Source program:
```asm
ORG 100
LDA A
ADD B
STA F
HLT
A, DEC 10
B, DEC 20
F, DEC 0
END
```

Meaning:
- LDA A: load M[A] into AC.
- ADD B: AC <- AC + M[B].
- STA F: store AC into M[F].
- HLT: stop.
- A, B and F are memory labels/data declarations.
Expected decimal result for the supplied values: F=30.

## p.52 — HLT/END and instruction semantics
- HLT marks the end of execution: it stops the running Basic Computer program; data declarations may follow it in the assembly source.
- END marks the end of the assembly source/program input for the assembler.
- LDA loads the operand value from the referenced memory location into AC; it does not load the address itself into AC.
- ADD adds the value in the referenced memory location to the current AC contents; the sum is retained in AC.
- STA stores the current AC contents into the memory location named by its address field.

## p.53 — Example 2: subtraction by two's complement
Required: `F = A - B`.

The notes explain that the Basic Computer instruction set does not provide a direct SUB instruction in the listed memory-reference group. The subtraction is implemented by two's complement:
`A - B = A + (B' + 1)`.

Source program:
```asm
ORG 100
LDA B
CMA
INC
ADD A
STA F
HLT
A, DEC 10
B, DEC 20
F, DEC 0
END
```

Operational interpretation:
1. LDA B: AC <- M[B].
2. CMA: AC <- AC' (one's complement).
3. INC: AC <- AC+1, producing two's complement of B.
4. ADD A: AC <- AC + M[A].
5. STA F: store result.
For A=10 and B=20, the 16-bit two's-complement result represents -10 (FFF6h).

## p.54 — Three fields of an assembly program
The notes divide an assembly source into:
1. Labels field: symbolic names for memory locations or data; labels are used to refer to operands and are followed by a comma in the examples (e.g. `A,`).
2. Instruction field: assembler instruction/mnemonic and its operand, e.g. `ORG 100`, `LDA A`, `ADD B`.
3. Comments field: explanatory text, introduced by a slash `/` in the examples.

Teaching note: assembler syntax conventions can vary slightly; retain the course's exact field order and slash-comment convention for the exam.

## p.55 — Instruction types and logical-operation introduction
- The notes distinguish instructions that operate on one register (examples: CMA, INC; Register-Reference) from Memory-Reference instructions that use an address operand (examples: AND, ADD).
- `ADD XX`: Direct addressing; the address field identifies the operand memory location.
- `ADD XX I`: Indirect addressing; the address field points to a memory word that contains the Effective Address of the operand.
- The page introduces programming logic operations and starts Example 3.

Do not read the suffix I as an extra opcode; it is the addressing-mode bit.

## p.56 — XOR and XNOR using available Mano operations

### XOR derivation in the source
The page gives:
`F = X XOR Y = X Y' + X' Y`.
It then applies De Morgan's law:
`F = ((X Y')' . (X' Y)')'`.
This expresses XOR using AND and NOT operations, which can be implemented using Mano's AND (Memory-Reference) and CMA (Register-Reference) instructions, with intermediate values stored in memory.

### Derived implementation (teaching derivation; not a verbatim source program)
Assume X and Y are 16-bit bit-vectors and labels `N1`, `N2` are temporary memory words. Compute the complemented product terms (NAND terms), then AND them and complement:
```asm
ORG 100
LDA X
CMA
AND Y
CMA
STA N1
LDA Y
CMA
AND X
CMA
STA N2
LDA N1
AND N2
CMA
STA F
HLT
X,   HEX 0000
Y,   HEX 0000
N1,  HEX 0000
N2,  HEX 0000
F,   HEX 0000
END
```
Why it works:
- N1 = (X' AND Y)'.
- N2 = (Y' AND X)'.
- F = (N1 AND N2)' = X'Y + XY' = X XOR Y.
The exact values of X and Y are supplied as 16-bit HEX data. For single-bit Boolean examples, all other bits should be zero.

### XNOR note in the source
The page also gives:
`X XNOR Y = X'Y' + XY`.
It can be implemented analogously with AND and NOT (CMA), using two temporary NAND terms:
- N1 = (X AND Y)'.
- N2 = (X' AND Y')'.
- F = (N1 AND N2)'.

### Important implementation caveat
CMA complements all 16 bits of AC, not a single abstract Boolean bit. Explain this as 16-bit bitwise logic; when the exercise models single-bit variables, use a consistent bit placement/mask. The assembly listing above is a derived pattern and should be checked against the exact data representation required by the instructor before using it as a model answer.

## Teaching/QA decisions from final pages
1. Include assembler flow and distinguish machine instructions from pseudo-instructions.
2. Make HLT vs END a high-priority exam distinction.
3. Teach Labels / Instructions / Comments fields with a fully annotated program.
4. Use the sum and subtraction examples to teach LDA, ADD, STA, CMA and INC in program context.
5. Explain subtraction through two's complement, not a nonexistent SUB mnemonic.
6. Introduce Boolean program synthesis only after the student understands AND, CMA, LDA, STA and temporary memory.
7. Label any XOR/XNOR assembly listing as a teaching derivation unless an exact instructor solution is supplied.
8. MRG supplemental extraction is now complete for all 56 pages; primary lecture PDFs and course-sheet sources still require full page-by-page reconciliation.
