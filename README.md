# Mano Computer Architecture — Educational Project

A source-grounded learning and teaching project covering the supplied Computer Architecture lectures, Sheet 4, solved examples, diagrams, a detailed reference PDF, and an educational video.

## Project rules
- Six individually registered lecture sources are primary; MRG is supplemental.
- Preserve source terminology and examples; label teaching additions and technical corrections.
- Keep both Lecture 8 files separate; exclude `computer-architecture-lecture-8-plain.pdf`.
- Do not mix generalized 32-bit or 10+30 datapaths with Mano Basic Computer.
- Final Mano format: bit 15 I, bits 14–12 opcode, bits 11–0 lower field.
- ADD assigns E <- Cout, even when zero.
- Skip conditions increment PC, not AC.
- Distinguish hardware instructions from assembler directives; HLT is an instruction and END is a directive.
- Separate bus select, destination Load, memory control and ALU function.
- Teach in Egyptian Arabic with concise English exam wording.

## Current status
All 56 pages of the supplemental MRG scan have been visually extracted. See [MRG pages 49–56](02_KNOWLEDGE_BASE/MRG_Pages_49-56_Extraction.md), [MRG pages 21–36](02_KNOWLEDGE_BASE/MRG_Pages_21-36_Extraction.md), [the Q4(b) audit](07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md), and [PROJECT_STATUS.md](PROJECT_STATUS.md). The next stage is page-by-page extraction and reconciliation of the six primary lecture PDFs and Sheet 4. The final editable guide and PDF remain pending full technical verification.

## Planned stages
00 Setup → 01 Supplemental extraction (complete) → 01B Primary lecture extraction → 02 Content architecture → 03 Technical verification → 04 Visual design → 05 Master PDF → 06 QA → 07 Video script → 08 Production.

Original source PDFs are not uploaded to GitHub; filenames and hashes are recorded.
