# Source Register — Stage 00

Six replacement lecture sources were inventoried. Full page-by-page extraction and technical verification are still pending.

| ID | Filename | Pages | Scope | SHA-256 |
|---|---|---:|---|---|
| L05 | `computer-architecture-lecture-5-2026-10-20-labelled-6b420416.pdf` | 4 | Common bus, multiplexers, 3-bit/4-register and 2-bit/8-register examples | `5d97f96422ae0334bbc038593cf92179f03d57eced0ab3d9583e355bd6e82b9a` |
| L07 | `computer-architecture-lecture-7-labelled-b386ba8f.pdf` | 7 | Instruction cycle, register definitions, direct/indirect, 256K × 32 with 64 registers example | `24afbf320f68aeb426e495225d4d3901ebe03827cca11dc2ef0f917db827e169` |
| L08A | `computer-architecture-lecture-8-2026-10-27-labelled-28d6b5e4.pdf` | 3 | Programs, memory segments, preliminary instruction formats and memory sizing | `1d63d7e35de0f1391aec990d2ab0a1d0263bc7814dbb0de222cea3ce1a6820ee` |
| L08B | `computer-architecture-lecture-8-2026-11-17-labelled-5dbcd611.pdf` | 6 | Mano registers, 10+30 data path, control signal examples including exchange | `5870927f29fa111bd88ec1aa06236d445252ccf87b3c22f123b02dd5ff11b191` |
| L09 | `computer-architecture-lecture-9-2026-11-24-labelled-af3babd0.pdf` | 4 | Full ADD example at instruction address 20 and operand address 320, instruction classes | `ea8cb58610fa9f864669ea8434a3f2128fea2d1ed35466eb5466cc1ddabdb8f6` |
| CU | `computer-architecture-control-unit-and-instructions-labelled-fb6f523f.pdf` | 7 | Control logic, decoders, sequence counter, timing, flowchart | `65bc48cd191e5996f9b17f61604f407fba0068df5a7a8a1cc461847fb4ac16b2` |
| MRG | `merged-lectures-notes-2026-12-20.pdf` | 56 | Supplemental scanned notes; register definitions, instruction cycle, worked Mano examples, exact Q4(b) program | `532bbf6818c25b118b08c8ed3293a04ab64e25b2db8646e60504e1a314080cf5` |

## Supplemental material
- MRG is a 56-page scanned/image-only PDF supplied on 21 Dec 2026. Targeted visual review completed for pp.13–16 and pp.37–48; full extraction remains pending.
- Sheet 4, a separate Question 3 solution, lecture diagram screenshots, and the study discussion.
- Excluded by user request: `computer-architecture-lecture-8-plain.pdf`. Never use it as a source.

## Review flags
- L08A and L08B share a lecture number but have different dates and topics; keep both distinct.
- L07 pp. 5–6 and MRG p.13 contain generalized 32-bit architecture examples, not Mano Basic Computer register widths.
- MRG pp.15–16 show a separate 10+30 datapath; do not merge it with Mano's 4096×16 organization.
- L08A p. 3: preliminary 4-bit operation field vs final mode + 3-bit opcode; explain progression rather than silently equating them.
- CU pp. 5–6: handwritten selector values appear inconsistent with L09 p. 3 and the Mano bus diagram. Verify T0=010, T1=111, T2=101 for the non-interrupt instruction cycle.
- L09 pp. 1–2 and L08B p. 1 use operand address 320; earlier teaching examples used 328. Keep source example separate from practice examples.
- MRG p.47 incorrectly says E does not change after ADD with no carry. Mano ADD specifies E <- Cout; in Q4(b), Cout=0, so E must become 0.

## Extraction policy
For each source, preserve source wording, examples, diagram structure, and level of detail. Clearly separate source content, teaching explanations, and technical corrections.
