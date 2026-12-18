# Stage 01.1 — Lecture 5: Computer Buses

Status: page-level concept extraction complete (4/4 pages); formal technical review and diagram design pending.
Source ID: L05. Original: `computer-architecture-lecture-5-2026-10-20-labelled-6b420416.pdf` (20 October 2026). See SOURCE_REGISTER.md for identity and hash. This is a working extraction, not the final reference or a verbatim transcript.

## 1. Source content, page by page

### L05 p.1 — Bus structure and questions
- Heading: Computer Buses.
- Question asks about an m-bit bus connecting 2^n registers; show the general structure.
- Draw detailed connections of a 3-bit bus connecting 4 registers and a 2-bit bus connecting 8 registers.
- Explain the importance and types of buses in the computer system.
- Notes distinguish Hardwired Buses and Common Bus.
- Diagram shows R1–R4, selector, load controls, common data path; labels b31 through b0 occur on the source side; an 8-bit bus appears at the bottom. Preserve distinction between total source bits and output bus width. The drawing needs clean reconstruction, not a literal reproduction of every line.

### L05 p.2 — Common bus using multiplexers
- Diagram labels MUX0, MUX1, MUX2, MUX3, shared S0/S1/S2, bit positions b0–b3 and a 4-bit common bus.
- Notes link register width to bus width and number of multiplexers.
- Number of registers determines the number of inputs on each multiplexer.
- Some wires/register outlines are incomplete or faint; do not infer missing source connections as if they were drawn.

### L05 p.3 — Example 2: A 2-bit bus connecting 8 registers
- Each register contains 2 bits (for this equal-width design).
- Number of MUX = 2; number of data bus lines = 2.
- 8 = 2^3, hence n = 3; total register count = 8.
- Each MUX has 8 inputs and 3 selector lines (8×1).

### L05 p.4 — Detailed drawing for example 2
- Two 8×1 MUX blocks, one for bit 1 and one for bit 0.
- Registers labeled with bit pairs a1/a0 through h1/h0; each shown with a load control.
- Both MUX blocks receive S0, S1, S2 and supply the 2-bit common data bus.
- Output data path returns to register inputs; a load control selects which destination register accepts the bus value.

## 2. General rule — derived from source examples
For 2^n equal-width registers of m bits in a MUX-based common bus:

| Quantity | Value |
|---|---|
| Register count | 2^n |
| Register width | m bits |
| Data bus width | m bits |
| Number of MUX | m |
| MUX size | 2^n × 1 |
| Shared selector count | n |

Each MUX corresponds to a bit position and receives that bit from every register. Sharing the selector lines makes every MUX choose the same source register. This is a derived explanation for the reference, not a verbatim quote.

## 3. Worked examples — source vs derivation

| Example | Register count | Width | Number of MUX | MUX size | Select lines | Source status |
|---|---:|---:|---:|---|---:|---|
| 3-bit / 4 registers | 4 | 3 | 3 | 4×1 | 2 | Question p.1; calculation derived |
| 2-bit / 8 registers | 8 | 2 | 2 | 8×1 | 3 | Worked p.3 and drawn p.4 |
| 8-bit / 4 registers | 4 | 8 | 8 | 4×1 | 2 | p.1 drawing; values derived under equal-width MUX design |

The 4-bit example on p.2 suggests four MUX blocks with three selectors. An eight-input MUX arrangement is consistent with those selectors, but incomplete wiring means the exact depicted source count should not be treated as confirmed from the image alone.

## 4. Teaching notes — added, to be technically reviewed
- Explain the bus as a shared data path, not a storage register.
- Selector picks the source; LD picks the destination. Distinguish those roles.
- One selected source can feed multiple enabled destinations in the same clock interval if the datapath permits it.
- A bus width does not universally imply all connected registers have that width; Mano uses a 16-bit bus with registers of different widths. For example, PC and AR are 12-bit, so check actual source/destination widths separately. This is a cross-lecture note, not a claim from L05 alone.
- For equal-width examples: 4×3 bits means 12 source bit connections distributed across 3 MUX, not a 12-bit output bus.
- The source lists hardwired and common buses but does not fully develop a comparative explanation. Any additional comparison must be marked explanatory and reviewed before publication.

## 5. Exam answer wording — newly drafted, not verbatim
A common bus is a shared set of lines used to transfer data between registers. An m-bit common bus connecting 2^n registers can be constructed using m multiplexers. Each multiplexer has 2^n input lines and one output line. All multiplexers share n selection lines.

Example 1: A 3-bit bus connecting 4 registers requires three 4×1 multiplexers and two shared selection lines.

Example 2: A 2-bit bus connecting 8 registers requires two 8×1 multiplexers and three shared selection lines.

## 6. Diagram backlog
- V-L05-01: General m-bit bus connecting 2^n registers; show selector and LD roles.
- V-L05-02: Detailed 3-bit / four-register circuit; draw bit-specific paths.
- V-L05-03: Detailed 2-bit / eight-register circuit, labeled bit 0 and bit 1; source p.4.
- V-L05-04: Compare dedicated point-to-point data paths with a shared bus. Mark as explanatory extension.
- V-L05-05: Optional eight-bit/four-register source example and the distinction between input count and output width.

## 7. Pending review flags
- Verify meaning of the b31–b0 markings on p.1 against intended source grouping; do not label them as a 32-bit output bus.
- Reconstruct p.2 without falsely claiming the incomplete drawing shows all sources.
- Use consistent selector order S_(n-1)...S_0; validate against each example.
- Clarify that LD is a destination enable and not an additional selector bit.
- Keep L05 general equal-width assumptions separate from the actual Mano datapath.

## 8. Coverage
- [x] All four source pages inspected at concept level.
- [x] Questions, examples, formulas and diagram requirements recorded.
- [ ] Independent technical verification (Stage 03).
- [ ] Final diagrams (Stage 04).
- [ ] Inclusion in master reference (Stage 05).
