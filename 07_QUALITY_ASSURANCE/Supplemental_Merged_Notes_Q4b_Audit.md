# Supplemental Source Audit — merged lecture notes (2026-12-20)

Status: intake and targeted technical comparison completed; full page-by-page transcription of all 56 scanned pages remains pending.

## Source identity
- User-supplied file: `merged-lectures-notes-2026-12-20.pdf`
- Length: 56 pages; approximately 25.7 MB; scanned/image-based (no embedded selectable text).
- SHA-256: `532bbf6818c25b118b08c8ed3293a04ab64e25b2db8646e60504e1a314080cf5`
- This is supplemental study material and a worked-example source. It does not replace the six individually registered lecture sources.

## Relevant page map (PDF page numbers)
| Pages | Observed content | Use in project |
|---|---|---|
| 13 | A 32-bit/generalized computer instruction format and register-size table (AR/PC 18-bit; DR/IR/AC 32-bit) | Explicitly NOT Mano Basic Computer widths. Keep separate as a generalized architecture example. |
| 14 | CPU register definitions for IR, DR, PC, AR, AC | Useful short definitions; still cross-check Mano register widths against the Basic Computer model. |
| 15–16 | Lecture 8 notes dated 17 Nov 2026: 10+30 datapath, instruction flow, TR 16-bit, INPR/OUTR 8-bit | Distinguish this generalized proposed datapath from Mano Basic Computer; TR/INPR details are useful. |
| 37–39 | Lecture 8 solved example 1: fetch, decode, effective-address read, execute, write-back; ADD example | Confirms fetch T0/T1, decode T2, indirect effective-address step T3, execute T4/T5. |
| 40–41 | Direct AND example; Direct mode has no extra indirect memory read at T3 | Use to contrast Direct vs Indirect. |
| 43 | Example 3 program table with PC=20, AC=A334, E=0; memory values matching the exam problem | Direct source match for Q4(b). |
| 44–45 | CIL, LDA Indirect, INC, SZE, BUN, ADD steps | Core evidence for the first half of Q4(b). |
| 46–48 | Full Mano example and continuation through CMA, indirect BUN, direct BUN, HLT | Core evidence for the second half of Q4(b); contains a carry-flag explanation error noted below. |

## Q4(b) source comparison
The source's Example 3 (PDF p.43) matches the exam data:
- Initial state: PC=20, AC=A334, E=0.
- Program words: 20:7040, 21:A222, 22:7020, 23:7002, 24:4026, 25:7001, 26:1555, 27:7200, 28:C557, 29:4025, 30:7008, 31:7200.
- Data: 222:0556, 555:0002, 556:1234, 557:0029.

The checked execution trace is:
1. 20 / 7040 CIL -> AC=4668, E=1.
2. 21 / A222 LDA indirect -> M[222]=0556, then M[556]=1234 -> AC=1234, E remains 1.
3. 22 / 7020 INC -> AC=1235, E remains 1.
4. 23 / 7002 SZE -> E=1, so no skip; PC is not incremented by SZE.
5. 24 / 4026 BUN direct -> PC=026; address 25 (HLT) is bypassed.
6. 26 / 1555 ADD direct -> DR=M[555]=0002; AC=1235+0002=1237; Cout=0, therefore E <- 0.
7. 27 / 7200 CMA -> AC=EDC8; E remains 0.
8. 28 / C557 BUN indirect -> M[557]=0029; PC=029.
9. 29 / 4025 BUN direct -> PC=025.
10. 25 / 7001 HLT -> S=0; execution stops. Addresses 30 and 31 do not execute.
Final: AC=EDC8, E=0.

## Confirmed correction required
On PDF p.47, the handwritten note after ADD says there is no carry and therefore “E no change”; p.48 consequently carries E=1 forward. This is inconsistent with the Mano ADD micro-operation:
`D1T5: AC <- AC + DR, E <- Cout, SC <- 0`.
Since 1235 + 0002 = 1237 with no 16-bit carry, Cout=0 and E must be overwritten with 0. Do not reproduce the source's “E no change” statement. Preserve the explicit correction and explain that E is assigned Cout even when Cout=0.

## Other interpretation safeguards
- PDF p.13 uses a generalized 32-bit architecture with an 18-bit address field; do not use its register sizes for Mano Basic Computer.
- PDF pp.15–16 show a separate 10+30 proposed datapath and list TR=16-bit, INPR=8-bit, OUTR=8-bit. Do not merge its 10+30 datapath with the Mano 4096x16 organization.
- PDF pp.37–41 describe the instructional flow as Fetch, Decode, Read Effective Address, Execute, Write Back. At Mano timing level this maps to T0/T1 fetch, T2 decode, optional T3 indirect address resolution, then execution T4 onward. Direct addressing does not need the extra indirect read at T3.
- Keep the user's requested four-step exam framing distinct from the expanded five-label explanatory sequence in these notes; explain the correspondence instead of silently changing the exam wording.
- The PDF is image-only. Page mapping and targeted visual checks are complete for the cited pages; the remaining pages still need detailed extraction and review.

## Verification status
- Q4(b) arithmetic and control-flow independently recalculated.
- Source agreement: CIL, LDA indirect, INC, SZE, both BUN operations, CMA, and HLT.
- Source disagreement corrected: ADD carry-flag update.
- Not yet completed: full 56-page extraction, all remaining course topics, final guide regeneration, rendering QA, and release.
