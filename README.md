# ALGOBRIDGE-0007: FastTree absorbs MAFFT

This Harbor task asks an agent to add a bounded, native progressive multiple
sequence aligner to FastTree 2.2.0.  The reference workflow is locked MAFFT
followed by locked FastTree; the candidate phase runs only the modified
FastTree source tree.

Status: **authoring**.  The interface and source revisions are locked.  Oracle,
negative-control calibration, formal Harbor trials, and acceptance evidence
will be recorded before the task is marked accepted.

## Locked scope

- 2 to 32 DNA or protein sequences in unaligned FASTA.
- Global affine-gap pairwise dynamic programming.
- Deterministic UPGMA guide-tree construction.
- Progressive profile/profile sum-of-pairs alignment.
- A FastTree `--align-small` interface that emits the alignment and guide tree,
  then continues through the ordinary FastTree tree-building pipeline.
- No FFT acceleration or iterative refinement.

The verifier compares the candidate against `MAFFT -> FastTree`, checks
alignment homology and final-tree splits/branches, and enforces sequence,
shape, guide-tree, and permutation invariants in an isolated no-network
verifier container.

See [instruction.md](instruction.md) for the exact agent contract and
[source-lock.json](source-lock.json) for immutable upstream identities.

