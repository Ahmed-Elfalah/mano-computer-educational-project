# Supplemental Knowledge Extraction — MRG pages 17–20

Source: merged-lectures-notes-2026-12-20.pdf. These pages continue the hardware/control-signal worked examples begun in the lecture notes. Page numbers refer to the PDF.

## p.17 — decode a control table into transfers
The example gives four control rows with bus select S2S1S0, destination Load, memory control and ALU operation:
1. Bus select 111, LD(IR)=1, Memory Read=1: memory word at M[AR] is placed on the bus and loaded into IR, i.e. IR <- M[AR].
2. Bus select 110, LD(PC)=1: TR is selected onto the bus and the low 12 bits are loaded into PC, i.e. PC <- TR(0–11). The note explicitly explains the width difference: TR is 16 bits while PC is 12 bits, so only bits 0–11 transfer.
3. Bus select 100, LD(DR)=1, Memory Write=1: AC is selected onto the bus; DR <- AC and M[AR] <- AC are shown as concurrent destinations/actions.
4. Bus select 000 with ALU operation ADD and LD(AC)=1: the ALU adds its two inputs (DR and AC) and loads the result into AC, i.e. AC <- AC + DR.

## p.18 — bus and ALU behavior
- Bus code 100 selects AC. With LD(DR)=1 and Memory Write=1, the source describes AC being copied to DR and written to M[AR].
- Bus code 000 selects the ALU result path; the ALU adds AC and DR and LD(AC)=1 stores the sum in AC.
- Distinguish the selected bus source from the ALU's internal input paths. The bus selector does not itself perform the addition; the ALU control and destination Load signal are also required.

## p.19 — derive control signals from requested transfers
The page asks for control settings for:
- AR <- PC
- IR <- M[AR]
- M[AR] <- TR
- AC <- DR, DR <- AC (exchange-style request)

Recorded settings:
1. AR <- PC: selector 010 (PC source), LD(AR)=1.
2. IR <- M[AR]: selector 111, Memory Read=1, LD(IR)=1.
3. M[AR] <- TR: selector 110, Memory Write=1; no register destination Load is needed for the memory write.
4. Exchange-style case begins with AC on the bus (selector 100), LD(DR)=1, and ALU/transfer path used to load AC from DR. Treat the exact concurrency/ALU control as a diagram-dependent point to verify against the original datapath before presenting it as a general simultaneous exchange.

## p.20 — TR to memory and exchange discussion
- TR source is selected with bus code 110; Memory Write=1 writes the selected TR value to M[AR].
- The page's exchange discussion selects AC with bus code 100, enables LD(AC) and LD(DR), and uses the ALU/transfer path to move the DR value into AC while AC is copied to DR.
- Teaching caution: do not imply a single common bus can carry AC and DR as two independent sources in the same instant. Explain the datapath's separate ALU input path and the timing/control assumptions. Verify against the actual course hardware figure before making a generalized claim.

## Width and control lessons
- TR is 16-bit; PC is 12-bit; PC <- TR(0–11) is a 12-bit transfer. Do not transfer TR(15–0) into PC.
- A memory write uses the selected source on the bus plus Memory Write=1; it does not require loading a CPU register.
- Register loading is controlled by the destination's LD signal.
- ALU operations require an ALU function selection in addition to choosing/feeding operands and asserting the destination Load.
- The bus selector table in the course context must be preserved exactly; verify selector encodings against the primary lecture's table before final publication.
