# Primary Lecture Extraction — L05: Computer Buses

Source: `computer-architecture-lecture-5-2026-10-20-labelled-6b420416.pdf` (4 pages). Pages visually inspected.

## p.1 — Common bus and general bus structure
The page introduces:
- An n-bit bus connecting registers.
- A common bus shared by multiple registers.
- Questions about the detailed structure of a 3-bit bus connecting 4 registers and a 2-bit bus connecting 8 registers.
- Bus importance and types (hardwired buses and common bus are noted).

The diagram shows a common bus connected to four registers, with separate Load controls. A selected register drives the bus; the destination register is loaded only when its Load signal is asserted. The drawn bus is 32 bits wide and the register slices are illustrated as four 8-bit portions (R1 through R4). This is an illustrative 4-register/8-bit-register bus, not the 2-bit/8-register case.

## p.2 — 4-bit common bus example
The page sketches a 4-bit common bus connecting four registers.
- Number of source registers: 4.
- Register width / common-bus width: 4 bits.
- One 4-to-1 multiplexer is needed for each bus bit.
- Therefore total multiplexers = 4, each is 4×1.
- Number of select bits = log2(4) = 2 (S1,S0), selecting one of four source registers.
- The destination register's Load signal is separate from the source selection.

The handwritten sketch has an ambiguous extra selector marking; the mathematically and architecturally correct select width for four inputs is two bits.

## p.3 — 2-bit bus connecting 8 registers (dimension derivation)
The page explicitly states:
- A 2-bit bus means every register contains 2 bits.
- Number of multiplexers = 2 (one mux for each bus bit).
- Number of data lines in the bus = 2.
- Eight registers means 8 = 2^3, so three select lines are required.
- Each mux has 8 inputs and one output: 8×1.
- Each mux uses three select inputs.

## p.4 — Detailed 2-bit / 8-register structure
The circuit shows two parallel 8×1 multiplexers:
- MUX for bit 1 selects one of the eight registers' bit-1 outputs.
- MUX for bit 0 selects the corresponding bit-0 output.
- Both muxes share the same S2,S1,S0 selector lines, ensuring both bits come from the same selected source register.
- The two mux outputs form the 2-bit common data bus.
- Eight separate destination Load controls determine which register captures the bus value.

## General design rules derived from the lecture
For N source registers, each W bits wide, a W-bit common bus can be built with:
- W multiplexers in parallel.
- Each multiplexer is N×1.
- Select-line count = ceil(log2 N) (exactly log2 N when N is a power of two).
- All W multiplexers share the same select lines.
- Destination Load control is independent of source selection.

## Exam-ready structures
### 3-bit bus connecting 4 registers
- 3 multiplexers, each 4×1.
- Two shared select lines: S1,S0.
- Each mux handles one bit position (bit 2, bit 1, bit 0).
- Outputs combine to form the 3-bit bus.
- Separate Load signal for each destination register.

### 2-bit bus connecting 8 registers
- 2 multiplexers, each 8×1.
- Three shared select lines: S2,S1,S0.
- One mux selects bit 1; the other selects bit 0.
- Both outputs form the 2-bit bus.
- Separate Load signal for each destination register.

## QA cautions
1. Do not confuse bus width with number of registers: bus width determines the number of parallel muxes; register count determines each mux's input count.
2. The number of muxes equals the bus width, not the register count.
3. Select lines are shared across all bit-slice muxes.
4. Source selection does not automatically load a destination; the destination Load signal must be asserted.
5. For four source registers, two select bits are sufficient; do not copy the unclear extra selector mark in the handwritten p.2 sketch.
