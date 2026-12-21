# Decisions Log

- Use the public repository `Ahmed-Elfalah/mano-computer-educational-project` on branch `main` (canonical GitHub owner name).
- Preserve all six registered source PDFs as distinct source identities; do not merge L08A and L08B.
- Register MRG (merged-lectures-notes-2026-12-20.pdf) as a supplemental 56-page scanned source, not as a replacement for the six original lecture identities.
- Exclude `computer-architecture-lecture-8-plain.pdf` per user request.
- Do not silently correct source material. Label source content, added teaching explanations, and technical review flags separately.
- Teach in Egyptian Arabic and retain clear English exam-answer wording.
- Verify every register transfer against source/destination widths and the actual datapath.
- Do not confuse generalized 32-bit / 18-bit-address examples or the 10+30 datapath with Mano Basic Computer.
- For Mano ADD, E is assigned the carry-out: E <- Cout, including when Cout=0. In Q4(b), 1235+0002=1237, so E becomes 0; do not repeat the incorrect “E no change” note from MRG p.47.
- Explain the five conceptual labels in MRG (Fetch, Decode, Read Effective Address, Execute, Write Back) alongside the Mano timing mapping T0/T1, T2, optional T3, and T4 onward. Preserve the four-step wording when answering the exam prompt.
- Maintain stage-by-stage checkpoints and document progress; do not skip ahead to the final PDF or video.
- Do not claim original PDFs are stored in this repository until their binary upload is confirmed.
