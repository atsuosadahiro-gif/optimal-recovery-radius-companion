# When two states cease to suffice in optimal recovery with an unknown noise radius

Atsuo Sadahiro · [ORCID](https://orcid.org/0009-0007-0245-0426) · Verification package v1.0.0 · 27 December 2026

[Hexagon 2612.08513v1](https://hexagonmath.org/2612.08513v1)

For a specified six-dimensional input and a neighborhood of its Gram matrices, the paper studies a threshold where the minimum number of states witnessing the optimal recovery factor changes between two and three. The certificates apply to the inputs and bounds in the paper.

## Reproduce the tables

Extract the companion ZIP and run the following from its root with Python 3.10 or later. Only the standard library is required. Keep assertions enabled.

```sh
sha256sum -c SHA256SUMS
cd anc
python3 -I -S verify.py
```

The script uses a temporary directory and compares four regenerated CSV files byte for byte with anc/expected. The final line should read “All four checks passed and all four CSV files match.”

## Additional checks

From anc, run the following commands to check table bounds, the stationary point, rejection of deliberately invalid inputs and an alternative positive-definiteness test.

```sh
python3 -I -S audit/tables.py
python3 -I -S audit/roots.py
python3 -I -S audit/negative.py
python3 -I -S audit/alternate.py
```

REJECT messages from negative.py are expected. The alternative test shares the interval construction with the main implementation. The logs directory contains the outputs of the release checks under Python 3.12.16. These internal checks do not constitute independent review.

## Source and attribution

The submitted main.tex and all 13 ancillary files are unchanged. To typeset the manuscript, run `pdflatex -no-shell-escape main.tex` twice from the archive root with a LaTeX distribution including TikZ.

ChatGPT (OpenAI) generated most of the text and assisted with mathematical derivations, Python verification scripts, numerical checks and LaTeX editing.

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
