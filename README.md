# Mano Computer Architecture — Educational Project

A source-grounded learning and teaching project covering the supplied Computer Architecture lectures, Sheet 4, solved examples, diagrams, a detailed reference PDF, and an educational video.

## Project rules
- Treat the six individually registered lecture sources as the primary course sources; MRG is supplemental.
- Preserve source terminology, examples, and organization; clearly label explanations added for teaching.
- Keep the two Lecture 8 files separate (different dates and topics).
- Exclude `computer-architecture-lecture-8-plain.pdf` as requested.
- Verify register widths, datapaths, selector values, timing signals, and transfer directions before publishing.
- Never mix generalized 32-bit / 18-bit-address examples or the 10+30 datapath with Mano Basic Computer.
- For ADD, E is assigned Cout even when it is zero.
- Teach in Egyptian Arabic, with concise English exam-answer wording where useful.
- Record progress and decisions in the project logs.

## Current status
Stage 00 is complete. Stage 01 is in progress. Targeted extraction and Q4(b) verification against the 56-page supplemental scan are recorded in [the knowledge base](02_KNOWLEDGE_BASE/Supplemental_Merged_Notes_2026-12-20.md) and [the QA audit](07_QUALITY_ASSURANCE/Supplemental_Merged_Notes_Q4b_Audit.md). The full extraction, cross-source review, and regeneration of the existing 16-page guide are not complete. See [PROJECT_STATUS.md](PROJECT_STATUS.md) and [SOURCE_REGISTER.md](SOURCE_REGISTER.md).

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

Original lecture PDFs are not yet uploaded to this repository; the source register records filenames, page counts, and SHA-256 hashes.
