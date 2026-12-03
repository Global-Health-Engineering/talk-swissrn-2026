# talk-swissrn-2026

Short talk at the annual meeting of the Swiss Reproducibility Network, Thursday 10 December 2026, Lugano. Lars Schöbitz, Global Health Engineering, ETH Zurich.

## Status

First draft of 28 November 2026, charts and slide 4 updated on 3 December 2026. The beach photo and four points in `outline.md` are open.

## Files

- `outline.md`: my notes for the talk, the decisions and the slide plan. The deck is built from it.
- `slides/deck.qmd`: the slides, a Quarto revealjs deck. The two charts are drawn in the deck from `data/commits.csv`.
- `data/commits.csv`: my commits per day and hour, a copy of the commits dataset of my aboutme package (described in `outline.md`).

- `prompts/`: the prompts behind the commits that Claude assisted, one file per prompt. A commit names its prompts in the `Prompts:` lines of its message.

## Render

`quarto render slides/deck.qmd` writes `slides/deck.html`, which is not tracked.
