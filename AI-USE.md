# Use of AI tools in this talk

Draft of 9 December 2026, written by Claude Code from the history of this repository, for Lars to correct.

## Tool

Claude Code (Anthropic), run on the speaker's laptop in several sessions between 28 November and 9 December 2026.

## What the speaker did

- The idea and the argument of the talk: the three months of leave, the shift of his working hours since July, the question on slide 9 and the two points that follow from it.
- His notes of 26 November 2026, which stand word for word at the top of [outline.md](outline.md), and his answers to the open points.
- Three written reviews of the deck, slide by slide, on 6 December 2026 ([slides/review.md](slides/review.md)), and a final review on 8 December 2026.
- A timed run of the talk on 8 December 2026. After it he said what to cut and what to keep.
- Every decision on content: which slides stay, move or go, which numbers are shown, which pieces of work stand on the timeline, and what is said on each slide.
- The photos of the beach and of his family, which are his own.

## What Claude Code did

- **The outline as a file.** It wrote the speaker's notes into `outline.md` and added the decisions, the changes after each review and the slide plan below his words. His words stand in a quote block.
- **The deck.** All code of the deck, [slides/deck.qmd](slides/deck.qmd) and [slides/deck.scss](slides/deck.scss), built from the outline and revised on the speaker's instructions.
- **The charts.** The R code of the three charts and of the timelapse in the deck. The counts come from the commits dataset of the speaker's aboutme package; a copy is in `data/commits.csv`.
- **The speaker notes.** First versions from the outline, then rewritten after the timed run to the wording the speaker used.
- **Checks.** Rendering, screenshots of every slide, the links on the slides, and the numbers in the speaker notes against the slides.
- **Publishing.** The PDF, the version without the family photos for Zenodo, the script in `zenodo/`, the licence file and this declaration.

## What this means for the slides

- No step of rendering the slides calls an AI tool. The deck is rebuilt from the sources with R and Quarto.
- Every number on a chart slide is computed from `data/commits.csv` when the deck is rendered, and so are the numbers in the speaker notes of these slides.
- The words spoken in the talk are the speaker's.

## Record

Each commit that Claude Code wrote carries the line `Assisted-by: Claude` with the model in its message, so the history of this repository shows which changes came from the agent: <https://github.com/Global-Health-Engineering/talk-swissrn-2026/commits/main>. The prompts behind these commits are kept in [prompts/](prompts/), one file per prompt, and a commit names its prompts in the `Prompts:` lines of its message.
