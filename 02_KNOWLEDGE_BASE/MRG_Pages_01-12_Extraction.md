# Supplemental Knowledge Extraction — MRG pages 1–12

Source: merged-lectures-notes-2026-12-20.pdf. This records visual extraction of pages 1–12 from the 56-page scan. Page numbers below refer to PDF page numbers.

## Pages 1–4 — Lecture 5: Common buses
### p.1 — bus overview
- The page lists common-bus questions, including an n-bit bus connecting 2^n registers, a 3-bit bus connecting 4 registers, and a 2-bit bus connecting 8 registers.
- The diagram at the bottom is an 8-bit common bus connected to four registers; each register has a Load control.
- Distinguish the bus data width from the number of registers being selected.

### p.2 — multiplexer structure
- The common-bus implementation is based on multiplexers.
- The diagram shows one multiplexer per bus bit; corresponding bit positions from the registers feed the muxes.
- The selected register is determined by shared select lines.

### p.3–4 — 2-bit bus connecting 8 registers
- 8 registers require 3 select bits because 2^3 = 8.
- A 2-bit-wide bus has two data lines, so the implementation uses two 8-to-1, 1-bit multiplexers (one for each bus bit).
- Both multiplexers share the same three select signals S2,S1,S0.
- Each of the eight registers in the example contains two bits; the two muxes select the corresponding bit from the selected register.
- A selected source appearing on the bus is not automatically loaded into every register. Destination register loading is controlled separately by its Load signal.
- Important formula: for N source registers, select-line count = log2(N) when N is a power of two; for bus width W, use W parallel 8-to-1 muxes for this example.

## Pages 5–7 — Lecture 8: general instruction concepts and Mano format transition
### p.5 — program and memory segments
- Introduces Code, Data, Stack and Heap segments as a general program-memory organization concept.
- Processor registers are discussed separately from memory segments.
- Treat as general background, not as a required part of Mano's fixed basic-computer instruction format.

### p.6 — generalized two-operand instruction format
- Shows a generic format with opcode, first operand (memory address), and second operand (register address).
- This is a general architecture illustration; it is not the final Mano Basic Computer 16-bit format.
- Do not teach a second register-address operand as part of Mano's 16-bit instruction.

### p.7 — Mano Basic Computer sizing and preliminary format
- Explicitly states Mano memory as 4096 × 16: 2^12 words, each 16 bits.
- The page then sketches an early simplified format with a 4-bit opcode and 12-bit address field. This is a preliminary representation and conflicts with the later, more precise Mano format on pp.10–11.
- Preserve this as a development step in the notes, not as the final encoding students should use in the exam.

## Pages 8–11 — instruction cycle, registers, and addressing
### p.8 — four conceptual stages
The lecture explicitly names four stages:
1. Fetch
2. Decode
3. Execute
4. Write Back

The sketch uses PC, IR, DR and AC to show the instruction/operand/result path. It illustrates the general idea of fetching an instruction, decoding its opcode/address, reading an operand into DR, processing it, and storing the result in AC. For the exam answer, retain these four stage names. Explain that in Mano's detailed timing model, the execute and result-storage/write-back microoperations are instruction-dependent and may span multiple timing states.

### p.9 — register definitions
- IR: temporarily holds the instruction currently being executed; control logic decodes it.
- DR: temporarily holds data currently being processed.
- PC: holds the memory address of the next instruction to be executed.
- AR: holds a memory address and acts as a pointer to a memory location.
- AC: stores intermediate results of arithmetic and logical operations.
- These are functional definitions; widths must be supplied from the Mano Basic Computer specification, not inferred from this page.

### p.10 — instruction format and mode bit
- Shows bit 15 as the mode bit, bits 14–12 as opcode, and bits 11–0 as the address field.
- Mode I=0 denotes Direct; I=1 denotes Indirect for memory-reference instructions.
- The lower 12-bit field is interpreted as the address field in this instruction class.
- This is the correct final Mano field split to use in the guide.

### p.11 — Direct vs. Indirect
- Direct: address field itself is the effective address; one memory read is needed to obtain the operand.
- Indirect: address field points to a memory word whose low 12 bits contain the effective address; this adds a pointer read before reading the operand.
- The page's comparison summarizes one memory access for Direct and two for Indirect (for obtaining the operand, excluding instruction fetch).
- Explain the distinction carefully: the extra read resolves the effective address; it is not yet the actual operand read.

## p.12 — Mano memory sizing vs. generalized example
- The page explicitly notes Mano memory size = 4096 × 16, address width = 12 bits, and word/instruction width = 16 bits.
- The lower half begins a separate generalized example: 256K words × 32 bits with 64 registers, requiring a different instruction format and register sizing. Keep this example separate from Mano Basic Computer.
- The Mano memory sizing is consistent with the exam's 12-bit address field and 16-bit instruction/data word.

## Teaching corrections and design decisions
1. The four-stage Fetch / Decode / Execute / Write Back framing on p.8 should be used for the exam's conceptual question; add Mano timing states as detail rather than replacing the requested four stages with five labels.
2. Use the final Mano instruction format: bit 15 = I, bits 14–12 = 3-bit opcode, bits 11–0 = 12-bit address/function field. Do not reproduce the preliminary 4-bit opcode sketch on p.7 as final.
3. For 2-bit bus / 8 registers, draw exactly two 8×1 muxes, each producing one bus bit, with shared S2,S1,S0 select lines.
4. Distinguish source selection onto a common bus from loading a destination register; a bus selection alone does not perform a register transfer.
5. Keep generic Code/Data/Stack/Heap and two-operand formats separate from the Mano-specific architecture.
