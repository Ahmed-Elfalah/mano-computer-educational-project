# Mano Computer Architecture — Educational Project

A source-grounded learning and teaching project covering the supplied Computer Architecture lectures, Sheet 4, solved examples, diagrams, an editable reference guide, PDF and educational video.

## Project rules
- Six individually registered lecture sources are primary; MRG is supplemental.
- Preserve source terminology and examples; label teaching additions and technical corrections.
- Keep both Lecture 8 files separate; exclude `computer-architecture-lecture-8-plain.pdf`.
- Do not mix generalized 32-bit or 10+30 datapaths with Mano Basic Computer.
- Final Mano format: bit 15 I, bits 14–12 opcode, bits 11–0 lower field.
- ADD assigns E <- Cout, even when zero; skip conditions increment PC, not AC.
- Distinguish hardware instructions from assembler directives; HLT is an instruction and END is a directive.
- Separate bus select, destination Load, memory control and ALU function.
- Teach in Egyptian Arabic with concise English exam wording.

## Current status
All 56 supplemental MRG pages have been extracted. Primary L05 and L07 are also extracted (11/31 pages). See [L05 Computer Buses](02_KNOWLEDGE_BASE/L05_Computer_Buses_Extraction.md), [L07 Instruction Cycle](02_KNOWLEDGE_BASE/L07_Instruction_Cycle_Extraction.md), [MRG final pages](02_KNOWLEDGE_BASE/MRG_Pages_49-56_Extraction.md), and [PROJECT_STATUS.md](PROJECT_STATUS.md). Remaining primary lectures and Sheet 4 require page-by-page extraction and technical reconciliation before final editable guide/PDF regeneration.

## Planned stages
00 Setup → 01 Supplemental extraction (complete) → 01B Primary lecture extraction → 02 Content architecture → 03 Technical verification → 04 Visual design → 05 Master PDF → 06 QA → 07 Video script → 08 Production.

Original source PDFs are not uploaded to GitHub; source filenames and hashes are recorded.
