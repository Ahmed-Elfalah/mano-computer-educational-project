# Primary Lecture Extraction — L07: Instruction Cycle

Source: `computer-architecture-lecture-7-labelled-b386ba8f.pdf` (7 pages). Pages visually inspected. This lecture mixes general instruction-cycle concepts with a separate 256K×32 / 64-register architecture example; keep that example separate from Mano Basic Computer.

## p.1 — Instruction cycle overview
The notes define the Instruction Cycle as the sequence of steps required to execute an instruction and list four conceptual phases:
1. Fetch
2. Decode
3. Execute
4. Write Back

The worked conceptual diagram follows an instruction from the PC to instruction memory, decodes opcode/address, obtains the operand from the data segment, places data in DR, processes it, and writes the result to AC. It is a high-level conceptual model, not the detailed Mano T0–Tn flowchart.

## p.2 — Register definitions
The lecture defines:
- IR (Instruction Register): temporary CPU storage holding the instruction currently being executed; the Control Unit decodes it.
- DR (Data Register): small, high-speed CPU storage temporarily holding data being processed.
- PC (Program Counter): holds the memory address of the next instruction to be executed.
- AR (Address Register): holds the memory address of data or the next instruction to be accessed.
- AC (Accumulator): stores intermediate results of arithmetic and logical operations.

These definitions are compatible with the Mano register roles, but the page does not specify widths. Use the Mano-specific widths from the Basic Computer source, not from the later generalized example.

## p.3 — Direct and Indirect instruction format
The page shows a mode bit, opcode field and address field:
- Mode bit 0: Direct instruction.
- Mode bit 1: Indirect instruction.
- Opcode identifies the operation.
- Address field is used to obtain the operand's effective memory location.

The page's generalized diagram labels the format as mode / opcode / address-or-data. Do not copy its proportions as the Mano 16-bit format; Mano uses I(1 bit) + Opcode(3 bits) + Address/Function(12 bits).

## p.4 — Direct vs. Indirect comparison
- Direct addressing: address field is the effective address of the operand; one operand memory access is needed after instruction fetch.
- Indirect addressing: address field points to a memory location that contains the effective address; first read the pointer, then read the operand. The notes summarize this as two memory accesses for operand resolution.
- Example diagram shows the direct path accessing the operand directly and the indirect path following a pointer before retrieving the operand.

For Mano:
- I=0: EA=Address field.
- I=1: EA=M[Address field](0–11).
- Instruction fetch is common to both; the “one vs. two accesses” comparison concerns operand-address resolution/access, not the total cycle including instruction fetch.

## p.5–6 — Separate generalized architecture example (not Mano Basic Computer)
The lecture poses: a computer has 256K words × 32 bits and 64 registers. It derives a four-part instruction format:
- 1 mode bit at bit 31.
- 7-bit opcode at bits 30–24.
- 18-bit memory address at bits 23–6 (256K = 2^18).
- 6-bit register address at bits 5–0 (64 = 2^6).
Total instruction width = 1+7+18+6 = 32 bits.

The associated register widths are listed:
- AR = 18 bits.
- PC = 18 bits.
- DR = 32 bits.
- IR = 32 bits.
- Processor register = 32 bits.
- AC = 32 bits.

### Critical scope warning
This is a generalized architecture exercise, not the Mano Basic Computer used in the final exam:
- Generalized example: 256K×32, 32-bit instruction, 18-bit address, 64 registers.
- Mano Basic Computer: 4096×16, 16-bit instruction, 12-bit address, Mano-specific register sizes.
Never use the generalized example's 18-bit AR/PC, 32-bit DR/IR/AC or 7-bit opcode in Mano exam answers.

## p.7 — Register definition handout
The appended reference table repeats:
- IR: holds the current instruction.
- DR: holds data being processed.
- PC: holds the next instruction address.
- AR: holds a memory address.
- AC: stores intermediate results.
The page provides short English definitions and Arabic translations; these are suitable as concise study wording after widths are added from the Mano-specific source.

## Teaching/QA decisions
1. Present the four conceptual phases first, then map them to Mano timing states using the Control Unit lecture.
2. Explain the Direct/Indirect distinction using Effective Address and explicitly count pointer + operand reads.
3. State that “one vs two accesses” is the operand access comparison; instruction fetch is additional and common.
4. Keep the generalized 256K×32 exercise in a clearly separated “do not mix with Mano” note or appendix; it is not a source for Mano register sizes.
5. Use Mano-specific sizes in exam answers: AC 16, AR 12, DR 16, IR 16, PC 12; other registers per the Mano Basic Computer register table.
6. Reconcile the lecture's generic conceptual diagram with the precise Mano Fetch/Decode/Execute timing and the four-stage exam wording.
