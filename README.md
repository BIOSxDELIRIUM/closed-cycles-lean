# The cycle with 14 vertices has no closed labeling, in Lean 4

A closed labeling of the cycle C_n gives distinct elements of GF(2^d) to its vertices so that the sums along the edges are again exactly these elements. R. E. Jamison and D. Zheng settled all lengths except n = 14 in 1992 (On closed cycles in GF(2^d), Zbl 0794.05116). The mathematical account and an independent check in Python are in [records-and-proofs/closed-cycles](https://github.com/BIOSxDELIRIUM/records-and-proofs/tree/main/closed-cycles).

The proof was found and formalised by Claude Opus 5.6 for the BIOS × Delirium Research Lab; Ernest Fadeev is responsible for this repository. No mathematician has refereed the result.

Lean v4.36.0, Mathlib v4.36.0. Zero `sorry`, zero custom axioms, and zero `native_decide` in `Solution.lean` and all proof modules (`ClosedCycles/`). `Challenge.lean` is the Lean `comparator` problem-statement stub and intentionally contains `sorry`; it is never imported by `Solution.lean` or `tools/Axioms.lean`.

    lake exe cache get
    lake build                           # two minutes on four threads
    lake env lean tools/Axioms.lean      # propext, Classical.choice, Quot.sound

## Proof

A set `F` of index sets with a sum of labels different from 0 is one number with 2^14 bits. At the start `F` contains the sets with
one or two elements, the symmetric differences of two edges, and the complements of all these; this uses that the labels, and the
sums along the edges, are distinct and not 0, and that the sum of all labels is 0 (`Start.lean`). A step asks which label is the
sum along an edge, or along which edge a label is the sum. Every answer says that the sum over some set `r` is 0, and then
`F + r` can be added to `F`. A branch ends when `F` excludes all answers to a question. `Check.lean` proves this search correct;
the kernel carries it out in `Part1.lean` to `Part8.lean` and `All.lean`: 124,701 nodes, no symmetry is used. The questions to ask are
written by `tools/generate.py` and are not trusted.
