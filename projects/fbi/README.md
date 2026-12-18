# FBI project page

This static page presents the ICLR 2027 manuscript of [Train for Many, Update with One](https://arxiv.org/abs/2610.17735).
The GAE project stylesheet supplies the shared visual design, and the portfolio theme and reveal scripts are reused.

## Figures

| Local asset | Source |
| --- | --- |
| `../../img/publications/fbi-overview.png` | Figure 1 of arXiv v1 |
| `img/maze-hard-coverage.svg` | Figure 2(a) of the ICLR 2027 manuscript |
| `img/math-coverage.svg` | Figure 2(b) of the ICLR 2027 manuscript |
| `img/maze-hard-recovery.png` | Figure 5 of the ICLR 2027 manuscript |

The coverage panels were extracted as vector figures from the manuscript with PyMuPDF's `page.get_svg_image(text_as_path=True)`.
The recovery figure was extracted from the manuscript as a 288 dpi PNG.
White backgrounds preserve the original plot contrast in both themes.
The overview figure from arXiv v1 is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Results

The recursive reasoning table reproduces selected coverage columns from Table 1 for methods with reported values in those columns, with other unreported entries shown as dashes.
The mathematical reasoning table reproduces the central values from Table 2, and the one-GPU training resource table reproduces Table 9.
The page distinguishes candidate coverage from selected accuracy, and evaluation K from the training target.
The failure-recovery figure conditions on each method’s first-candidate failures on one Maze-Hard seed.
Training resources are measured per update in the matched one-GPU Maze-Hard benchmark.
The resource comparison is rendered in HTML/CSS, with JavaScript deriving absolute labels and relative bar lengths directly from Table 9's HTML values.
The reported mean Pass@10 values, 91.3% for FBI and 91.0% for Direct-10, come from Figure 4(c) and are displayed separately from resource usage.
The matched-budget mathematical reasoning comparison uses Table 12.
Method equations are written in LaTeX and rendered by the locally hosted KaTeX 0.19.0 distribution and its bundled fonts in `../../lib/katex/`.
The renderer emits visual HTML and accessible MathML, so the visible equations do not depend on native browser MathML layout or an external math CDN.
The expandable details summarize the surrogate and EMA diagnostics in Table 14 and the weighting ablations in Tables 15–17.

Run the browser checks from the repository root using the instructions in `tests/README.md`.
