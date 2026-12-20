# Detailed proofs for Appendices A–H

Lizi Guo, Alexander Kolpakov and Fangting Zheng

*Dimension bounds for finite-volume hyperbolic Coxeter polytopes*

[Read the detailed proofs (PDF)](Detailed-appendices.pdf) · [Download the LaTeX source](Detailed-appendices.tex) · [Verification code, data and certificates](https://github.com/GeoTopChristy/CoxeterDimBound)

This companion contains the full mathematical appendices. Lettered references are internal. Numerical references to sections, results, equations and tables retain the numbering of the main paper, which is distributed separately.

| Appendix | PDF page | Content | Verification files |
| --- | ---: | --- | --- |
| A | 2 | Lannér and quasi-Lannér diagrams | [Input tables](https://github.com/GeoTopChristy/CoxeterDimBound/tree/e62f75c70099f1cfea315871f10e6ac839b3c90f/supplementary/edge/tables) |
| B | 4 | Extension test for the edge weights | [Edge checks](https://github.com/GeoTopChristy/CoxeterDimBound/tree/e62f75c70099f1cfea315871f10e6ac839b3c90f/supplementary/edge) |
| C | 4 | Planar angles and tree supports | [Vertex calculations](https://github.com/GeoTopChristy/CoxeterDimBound/tree/e62f75c70099f1cfea315871f10e6ac839b3c90f/supplementary/vertex) and [tree certificates](https://github.com/GeoTopChristy/CoxeterDimBound/tree/e62f75c70099f1cfea315871f10e6ac839b3c90f/supplementary/tree) |
| D | 5 | Computational verification of Part III | [Commands and scope](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/second/CHECKS.md) |
| E | 6 | Ideal vertex links | [Case index](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/partIII/STATUS.md) |
| F | 21 | Connected finite vertex diagrams | [Case index](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/partIII/STATUS.md) |
| G | 38 | Disconnected diagrams and component bounds | [Case index](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/partIII/STATUS.md) |
| H | 58 | Final disconnected cases | [Case index](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/partIII/STATUS.md) |

The mathematical arguments specify the hypotheses and justify the case divisions. The programs verify the finite calculations under these hypotheses. For reproducibility the table links to [revision `e62f75c`](https://github.com/GeoTopChristy/CoxeterDimBound/tree/e62f75c70099f1cfea315871f10e6ac839b3c90f) of the verification repository. Its [Part III guide](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/partIII/README.md) and [second implementation](https://github.com/GeoTopChristy/CoxeterDimBound/blob/e62f75c70099f1cfea315871f10e6ac839b3c90f/second/README.md) describe the two verification procedures.

## Building the appendices

The LaTeX source includes all diagrams and references. With TeX Live installed, run the following command until the references stabilize.

```sh
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error Detailed-appendices.tex
```
