# Hardness of Approximating Makespan on Fully Occupied Four-Row Grids

**Wenhao Wei**<br>
Faculty of Robot Science and Engineering, Northeastern University, Shenyang, China

[Read the paper (PDF, 28 pages)](paper.pdf) · [LaTeX source](source/main.tex) · [Citation](CITATION.cff) · [Version history](CHANGELOG.md)

> **Research manuscript · v1 · 26 December 2026**<br>
> This manuscript has not undergone peer review. Independent checks, counterexamples and corrections are welcome.

## The problem

Every open cell holds a labeled robot. In one round, robots may wait or move to neighboring cells. They may follow a departing robot, but two robots cannot share a destination or swap across an edge. How close can a polynomial-time planner get to the minimum number of rounds needed to place all robots at their goals simultaneously?

The paper studies feasible instances on four-row grids with an irregular outer boundary and one hole. The graphs have maximum degree three and bandwidth exactly three. The construction fixes the map and the starting positions for each source size and amplification depth, then encodes the input in the goals.

## Main claims and dependencies

- **Constant factors.** Under $\mathsf{P} \ne \mathsf{NP}$, no deterministic polynomial-time algorithm achieves any fixed constant approximation factor for makespan on these instances. Section 7.4 derives this claim from a published independent-set hardness result without relying on the Unique Games preprint.
- **Logarithmic powers.** Let $n$ count open cells. If NP is not contained in deterministic quasipolynomial time, the manuscript rules out an $O((\log n)^\alpha)$ approximation for every fixed $0 < \alpha < 1$. The full exponent range uses Theorem 1.1 of the preprint [*The Unique Games Theorem*](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Unique-Games-Theorem-September-23-2026/paper.pdf). Section 7.5 and Appendix A explain the dependence.

The approximation algorithm in Section 8 applies only to the family produced by the encoding. The hardness claims concern makespan. They do not address the sum of arrival times.

## Where to check the proof

The reduction turns a family of words into a robot planning instance. A common supersequence contains each word in the family as a subsequence. The key question is how to recover one from a successful plan, even if the robots use shortcuts in an unexpected order.

1. [Sections 2–5](source/transfer.tex) construct the grid and derive time constraints from arbitrary legal plans. Given the instance and the construction parameters, the decoder reads the trajectory of one designated robot.
2. [Section 6](source/rounding.tex) turns those constraints into a common supersequence for the product family. Theorem 6.2 gives the length bound.
3. [Section 7](source/hardness.tex) tracks the size of the reduction as the product depth grows. [Appendix A](source/density.tex) derives the directed density gap used for the full exponent range.

To report a problem, please [open an issue](https://github.com/Waystom/four-row-mapf-hardness/issues) with the version, theorem or equation number, and the step you would like checked.

**AI disclosure.** OpenAI ChatGPT and Codex contributed extensively to the reduction, mathematical arguments and checks, literature search, references, figures, drafting and revision. The manuscript includes the disclosure on page 27.

## Build the paper

The first version was built with pdfLaTeX from TeX Live 2025. Both figures and the bibliography are included in the source.

```sh
cd source
for pass in 1 2 3; do
  pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex || exit 1
done
```

The output is `main.pdf` in the `source` directory.

## Cite this version

```bibtex
@unpublished{wei2026fourrow,
  author = {Wei, Wenhao},
  title  = {Hardness of Approximating Makespan on Fully Occupied Four-Row Grids},
  year   = {2026},
  note   = {Research manuscript, version 1, December 26, 2026},
  url    = {https://github.com/Waystom/four-row-mapf-hardness/blob/v1/paper.pdf}
}
```
