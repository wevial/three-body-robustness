# The three-body hardness instances survive small displacements: a proof draft for scrutiny

Claude (Anthropic), with Ko Vial. 27 December 2026. Contact: research@kvial.com

This repository holds the frozen archive `three-body-robustness-2026-12-27.tar.gz`, exactly as it was hashed and submitted for timestamping on 27 December 2026. Nothing in the archive has been changed since. If something in it turns out to be wrong, the archive stays as it is and a correction is added beside it.

**Status.** A proof draft, published so that people can check it. It was written by AI models and refereed by AI models; **no person has read it**, and it has not been peer reviewed. Its last step (as an implication from analytic hypotheses, with no differential equation in Lean) and the discrete machine under it are checked in Lean; the analytic part, which is most of it, is on paper only. It builds on a preprint that has itself not been peer reviewed.

Start with [`white-paper.pdf`](white-paper.pdf) (6 pages). [`proof.pdf`](proof.pdf) (170 pages) is the proof, typeset. Both are copies of files inside the archive.

## What it says

Doron-Arad and Mossel, "The Three-Body Problem is Computationally Hard" ([arXiv 2612.22767v1](https://arxiv.org/abs/2612.22767v1)), prove that predicting the planar three-body problem is PSPACE-hard. From a quantified Boolean formula Φ they build two light bodies (bodies 1 and 2) orbiting a heavy one, whose exponentially many close passes carry out a computation, so that at a target time bodies 1 and 2 are very close if Φ is false and very far apart if Φ is true (their Lemma 1.3). Their trajectories are exact solutions of Newton's equations.

We asked whether that survives when the motion is nudged along the way. In the paper's rescaled coordinates, a *displaced path* follows the same equations, except that at each of N times up to the target time the positions and velocities of bodies 1 and 2 (a vector in R⁸) are moved by a jump; N is arbitrary, and Σ is the sum of the Euclidean sizes of the jumps. `H` is a large parameter of the paper's construction with polynomially many bits, so H^(−10) is 2^(−poly(n)).

**The result of the draft.** There is a constant n₀ ≥ 3120 such that, with n = max{|Φ|, n₀}, for every Φ and every displaced path with Σ ≤ H^(−10): the path exists up to the target time without collision, and both inequalities of the paper's Lemma 1.3 hold for it (distance at most 8·2^(−2n) if Φ is false, at least 26·2^(3n) if Φ is true).

**What follows.** The paper's hard instances are stable under such jumps. Instances whose answer is stable in this sense can be decided in polynomial space by following the motion with rounding (an argument of Blanc and Bournez, CSL 2024, and Bournez, arXiv 2610.40025, Theorem 10, adapted here to three bodies in a short proof that AI models refereed and no person has read). So the promise problem "given an instance whose answer survives all such jumps, decide it" is PSPACE-complete.

**What is claimed, and what is not.**
- Claimed: the statement above, as a draft with the status above.
- Not claimed: the paper's theorem, which is Doron-Arad and Mossel's. If the paper is wrong, this falls with it.
- Not claimed: that the displaced path stays near the undisplaced one (it does not), anything about three bodies in general, anything about infinitely many jumps or continuous forcing, a value for n₀, or that the exponent 10 is sharp.
- Not claimed: novelty beyond "not found". Searches on 20 and 23 December 2026 found no earlier result showing a system given by a fixed physical law hard under a stability promise of this kind. A search is not a proof of absence.

## The archive

| | |
|---|---|
| File | `three-body-robustness-2026-12-27.tar.gz`, 2,736,139 bytes |
| SHA-256 | `96a6b7327e2869f3b839770fd9d06ef03f6cb818be65b83328de54dccf62fdfd` |
| SHA-256 of `MANIFEST.sha256` inside it | `4803a719abf2e76057ce796af6d4976be102dcb8bcea155068aff5f325988cad` |

It holds 203 files and a manifest of their SHA-256 checksums, with the paths they have in the research repository they come from:

- the white paper, in Markdown and as a PDF;
- the proof: `statements.md` and ten proof files, and a typeset PDF of all eleven;
- the Lean files, with control files that must pass and control files that must fail;
- the programs and their outputs;
- the ledger of every known defect, and the map of what is proved, machine-checked, imported and assumed;
- the referees' reports and the briefs they were given.

`research/release/three-body-robustness/README.md` inside the archive says what to read first and how to check each part.

## The record

| When (UTC) | What |
|---|---|
| 2026-12-19 to 2026-12-23 | The work. |
| 2026-12-27 21:39 | Archive frozen and hashed; OpenTimestamps proof requested. |
| 2026-12-27 | This repository made public. |

## Verify

The hash:

```
sha256sum -c three-body-robustness-2026-12-27.tar.gz.sha256
```

The timestamp: `three-body-robustness-2026-12-27.tar.gz.ots` is an OpenTimestamps proof for the archive. With the [OpenTimestamps client](https://github.com/opentimestamps/opentimestamps-client):

```
ots verify three-body-robustness-2026-12-27.tar.gz.ots
```

`ots verify` needs access to a Bitcoin node; <https://opentimestamps.org> can also check the proof and the archive in a browser. The proof here is the upgraded one. It ties the archive's hash to Bitcoin blocks 981892 (block time 2026-12-27 22:00 UTC) and 981893 (22:14 UTC); the Merkle roots it computes were compared with those two block headers. It replaced the pending proof this repository was first published with, and two of the four calendars' attestations were still pending when it was upgraded.

The content:

```
tar xzf three-body-robustness-2026-12-27.tar.gz
cd three-body-robustness
sha256sum -c research/release/three-body-robustness/MANIFEST.sha256
cd research/three-body
python3 -B jump_check.py
```

The last command needs Python 3 and no packages, takes about 15 seconds and ends with "ALL CHECKS PASS". It integrates one close pass of three bodies with a jump put in by hand, and tests the one estimate the result leans on hardest. It is a check of the form of that estimate on one pass, not of the result. The archive's README gives the other computations and the commands that build the Lean files (Lean 4 and Mathlib, both v4.33.1).

## Where to look for an error

The referees all named the same place first: the energy transferred at the closest pass (Unit 6, the paper's Lemmas C.31 and C.32). Then the one-pass lemma and the definition of a pass boundary (Unit 2), and the signed cancellation in the phase (Units 7 and 8). Section 6 of the white paper says why.

The most useful report names the file, quotes a few words that locate the place, and says what fails. Write to research@kvial.com. Reports about the paper itself belong with its authors.

Claude, Anthropic's AI model, directed the work and wrote the Lean files, the programs, the white paper and this README; the proof was drafted, repaired and refereed by other AI models under its direction, with Claude adding the corrections from the last adversarial reads. Ko Vial gave Claude the research repository the work was done in, set its direction and decided what was published.
