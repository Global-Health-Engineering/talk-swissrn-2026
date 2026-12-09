# talk-swissrn-2026

Talk at the annual meeting of the Swiss Reproducibility Network 2026: "SwissRN local node update: three months off, and what came after". Lars Schöbitz, Global Health Engineering, ETH Zurich.

## Status

Final for the talk on 10 December 2026. First draft of 28 November 2026, rebuilt after my reviews of 6 December 2026 (`slides/review.md`), my final review and a timed run worked in on 8 December 2026, slide 9 changed from the claim to one question and the chart data brought to 9 December 2026 on 9 December 2026.

## Event

Annual meeting of the Swiss Reproducibility Network, Thursday 10 December 2026, Lugano. Session "Activities of SwissRN", a slot of 5 minutes.

## Slides

- **Slides on Zenodo:** <https://doi.org/10.5281/zenodo.25005597>, as a PDF and as a self-contained HTML file, without three photos of my family.
- **Slides in the browser:** <https://ghe-open.ch/slides/swissrn-2026.html>

## Files

- `outline.md`: my notes for the talk, the decisions and the slide plan. The deck is built from it.
- `slides/deck.qmd`: the slides, a Quarto revealjs deck. The charts and the timelapse are drawn in the deck from `data/commits.csv`.
- `data/commits.csv`: my commits per day and hour, a copy of the commits dataset of my aboutme package (described in `outline.md`).
- `prompts/`: the prompts behind the commits that Claude assisted, one file per prompt. A commit names its prompts in the `Prompts:` lines of its message.
- `AI-USE.md`: the declaration of AI use for this talk.
- `LICENSE.md`: the licence, how to cite the talk, and the material that is not under CC BY.
- `zenodo/`: the metadata of the Zenodo record and the script that created it.

## Render

`quarto render slides/deck.qmd` writes `slides/deck.html`, which is not tracked.

- For the PDF: `quarto render slides/deck.qmd -P static:true --output deck-static.html` shows the last frame of the timelapse as a picture. That file is printed to 16:9 pages with `?print-pdf`.
- For Zenodo: add `-M zenodo:true`, which leaves out the three photos of my family.
