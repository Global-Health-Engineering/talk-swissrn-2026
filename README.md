# talk-swissrn-2026

Short talk at the annual meeting of the Swiss Reproducibility Network, Thursday 10 December 2026, Lugano. Lars Schöbitz, Global Health Engineering, ETH Zurich.

## Status

First draft of 28 November 2026, charts and the list of the year updated on 3 December 2026, photos placed on 4 December 2026, rebuilt after my review on 6 December 2026 (12 slides, `slides/review.md`), a slide on my AI toolstack added on 7 December 2026 (13 slides), my final review and a timed run worked in on 8 December 2026, slide 9 changed from the claim to one question on 9 December 2026. The open points are at the end of `outline.md`.

## Files

- `outline.md`: my notes for the talk, the decisions and the slide plan. The deck is built from it.
- `slides/deck.qmd`: the slides, a Quarto revealjs deck. The two charts are drawn in the deck from `data/commits.csv`.
- `data/commits.csv`: my commits per day and hour, a copy of the commits dataset of my aboutme package (described in `outline.md`).

- `prompts/`: the prompts behind the commits that Claude assisted, one file per prompt. A commit names its prompts in the `Prompts:` lines of its message.

## Render

`quarto render slides/deck.qmd` writes `slides/deck.html`, which is not tracked.
