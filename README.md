# Mano Computer Architecture — Educational Project

A source-grounded learning and teaching project covering the supplied Computer Architecture lectures, Sheet 4, solved examples, diagrams, a detailed reference PDF, and an educational video.

## Project rules
- Treat the six individually registered lecture sources as primary; MRG is supplemental.
- Preserve source terminology, examples, and organization; label added teaching explanations and technical corrections.
- Keep the two Lecture 8 files separate.
- Exclude `computer-architecture-lecture-8-plain.pdf` per user request.
- Verify register widths, datapaths, selector values, timing signals, and transfer directions before publishing.
- Never mix generalized 32-bit / 18-bit-address examples or 10+30 datapaths with Mano Basic Computer.
- Use final Mano format: I bit + 3-bit opcode + 12-bit lower field; the preliminary 4-bit sketch is not final.
- For ADD, E is assigned Cout even when zero.
- Teach in Egyptian Arabic with concise English exam-answer wording.
- Record progress and decisions in the project logs.

## Current status
Stage 00 is complete; Stage 01 is in progress. Targeted extraction from the 56-page supplemental scan covers pp.1–16 and pp.37–48. See [the pages 1–12 extraction](02_KNOWLEDGE_BASE/MRG_Pages_01-12_Extraction.md), [the Q4(b) source audit](07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md), and [PROJECT_STATUS.md](PROJECT_STATUS.md). Full extraction, primary-lecture reconciliation, technical verification and regeneration of the 16-page guide remain pending.

## Planned stages
00 Project setup → 01 Knowledge extraction → 02 Content architecture → 03 Technical verification → 04 Visual design → 05 Master reference PDF → 06 Quality assurance → 07 Video script → 08 Video production.

## Repository structure
- `02_KNOWLEDGE_BASE/` — lecture-by-lecture extraction.
- `07_QUALITY_ASSURANCE/` — source audits and verification evidence.
- `PROJECT_STATUS.md` — current checkpoint.
- `SOURCE_REGISTER.md` — source inventory and review flags.
- `DECISIONS.md` — approved project rules and decisions.
- `NEXT_STEPS.md` — immediate work queue.
- `CHANGELOG.md` — checkpoint history.

Original source PDFs are not uploaded to this repository; metadata and hashes are recorded.
