# Changelog

## 2026-12-21 — Checkpoint 01.4
- Visually extracted MRG pages 1–12 and added `MRG_Pages_01-12_Extraction.md`.
- Recorded the 2-bit bus / 8-register implementation: two 8×1 muxes, shared three select lines, separate destination Load control.
- Recorded Mano memory organization 4096×16 and the final instruction format I | 3-bit opcode | 12-bit field.
- Flagged the preliminary 4-bit opcode sketch on MRG p.7 as non-final.
- Preserved the exam's four conceptual instruction-cycle stages (Fetch, Decode, Execute, Write Back) and mapped them to detailed Mano timing separately.
- Updated project status and next steps. Targeted MRG extraction now covers pp.1–16 and pp.37–48; full extraction remains pending.

## 2026-12-21 — Checkpoint 01.3
- Registered supplemental 56-page scanned source MRG with SHA-256 and page count.
- Visually inspected MRG pp.13–16 and pp.37–48; added targeted knowledge extraction.
- Matched MRG Example 3 (pp.43–48) to the exact Q4(b) program and independently recalculated the trace.
- Identified and documented the source error at p.47: ADD must overwrite E with Cout; Cout=0, so E=0.
- Flagged generalized 32-bit register widths (p.13) and 10+30 datapath (pp.15–16) to prevent confusion with Mano Basic Computer.

## 2026-12-18 — Checkpoint 01.2
- Verified the public GitHub repository and write permissions.
- Initialized repository documentation and source register.
- Added the existing L05 concept-level extraction.
- Recorded that original PDFs are not yet uploaded and technical verification remains pending.

## Checkpoint 01.1 — local intake
- Inventoried six replacement lecture sources (31 pages total).
- Recorded filenames, page counts, SHA-256 hashes, scope, and review flags.
- Completed concept-level L05 extraction (4/4 pages); other lectures remain pending.
