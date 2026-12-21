# Decisions Log

- Canonical repository: `Ahmed-Elfalah/mano-computer-educational-project`, branch `main`.
- Keep six registered primary lecture sources distinct; MRG is supplemental.
- Keep L08A and L08B separate; exclude `computer-architecture-lecture-8-plain.pdf`.
- Preserve source wording and examples, but label technical corrections separately.
- Teach in Egyptian Arabic and retain clear English exam-answer wording.
- Check source/destination bit widths and actual datapath for every transfer.
- Do not mix generalized 32-bit / 18-bit-address examples or 10+30 datapaths with Mano Basic Computer.
- Mano final format: I at bit 15, opcode at bits 14–12, lower field at bits 11–0.
- The 25 instructions are 7 Memory-Reference (D0–D6), 12 Register-Reference (D7,I=0), and 6 I/O (D7,I=1).
- Register-reference decode condition is r = D7 I' T3; I/O and Register-Reference operations execute at T3.
- SC is a 4-bit sequence counter; a 4-to-16 decoder produces T0–T15; clear SC at instruction completion.
- Skip instructions SPA/SNA/SZA/SZE increment PC when their conditions are true; they do not increment AC.
- For ADD, E is assigned Cout, including when Cout=0. In Q4(b), 1235+0002=1237, so E becomes 0.
- Preserve the exam's four conceptual instruction-cycle phases and map detailed Mano timing states separately.
- Keep source extraction, content design, technical verification, visual production and QA as staged checkpoints.
- Do not claim original source PDFs are uploaded to the repository unless binary upload is confirmed.
