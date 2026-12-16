# A Hand Proof of Rao’s Classification of Convex Pentagon Tiles

**David G.L. Wang**

[Read the manuscript (PDF)](manuscript/PentagonTile.pdf) · [LaTeX source](manuscript/PentagonTile.tex) · [BibTeX database](manuscript/PentagonTile.bib)

Michaël Rao gave the first proof that every strictly convex pentagon that tiles the plane belongs to one of the fifteen known families. His [2017 proof](https://arxiv.org/abs/1708.00274) used a computer-assisted search. This manuscript gives a proof by hand of the completeness of the list.

## Building the manuscript

Keep `PentagonTile.tex` and `PentagonTile.bib` together. From the `manuscript` directory, run

```sh
latexmk -xelatex PentagonTile.tex
```
