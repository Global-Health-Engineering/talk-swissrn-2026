# Outline: SwissRN annual meeting 2026 talk

Talk at the annual meeting of the Swiss Reproducibility Network, Thursday 10 December 2026, Lugano. About 5 minutes. The talk reports on the year, makes one claim and leaves the room with open questions.

How this file works: my own words come first, in a quote block. Words in [square brackets] are readings I am not sure of. Below sit the decisions and the slide plan. Lines that start with TODO are still open and are mine to answer. The deck in `slides/deck.qmd` is built from this file.

## Lars's notes, 26 November 2026

> My talk for Swiss Reproducibility Network. This is what I did the first three months of the year. You can see here, beautiful beach, sunshine, I didn't work, I was off, unpaid leave. Best decision I've made in 15 years since I've started work.
>
> When I come back, the rest of the year: Claude Code, agents, GitHub, a lot of this supported by the Swiss Reproducibility Network. I'll spare you the details. We've hosted this many workshops, I've been to these many conferences, I've talked here and there.
>
> But what's left for me, and I think for this audience to take away, and the bigger questions I have are around declaring AI use in research. How do we do this? How do we address reproducibility today when it's basically possible, but still we don't have the foundations of people doing it? How do we stay away from drowning ourselves in more work and outputs than we can humanly handle? AI [speeds up] so well the amount of outputs that is being created by different people. We see collapsing peer-reviewed journal systems under the pressure of too many submissions, no peer reviewers. How do we address that? How do we bring more focus on the data, because the data and documentation is the only thing that matters when we [are actually writing] papers with agents. They can reproducibly do so.
>
> I think these are all topics that are relevant to anyone, but I know at this conference there's people in the room that think about this more, have more time to think about this openly, and what I would love to do is bring these together, and maybe next year we can report on something that we have come up with within the Swiss Reproducibility Network, whether that's at ETH itself or more generally through conferences that we have proposed for 2028, for example this one with Gorka and the African and Global Federation of Reproducibility Networks.
>
> That's the direction I'm taking, that's what I wanted to share and I'm looking forward to speaking to you. Unfortunately I have to leave early to be home in time, but we'll stay in touch.

## Decisions of 28 November 2026

- The claim the talk is built around: when agents write the analysis and the paper, the data and its documentation are the only parts left for us to get right, and they are the parts we reward least.
- The report on the year is one slide with a list, shown and not read out.
- A Quarto revealjs deck of 8 slides, in the form of the EnhanceR deck.
- The leave was three months in spring (February to April 2026), so the opening line is "this is what I did for three months this year".
- The two charts of my annual review go in: my commits by weekday and hour before the leave and since July. The shift of my work hours is what the talk is about.

## Decisions of 3 December 2026

- The slot is 5 minutes.
- I returned to work in May, so the leave of February to April stands.
- The second chart runs up to the day of the data (3 December 2026), five months since July.
- The commit counts come from the commits dataset of my aboutme package, where a script documents how they are counted. With that count the numbers are 344 commits before the leave and 2,142 since July, five times the commits per month (the first draft said 180, 1,644 and nine times).
- The list on slide 4 names Git for Scientists, Agents for Scientists, FAIR by doing and the talks, workshops and conferences. FAIRqual is not on it. I retracted the talk at FORRT AI in Metascience, so it is not on the list either.
- The fairqual repositories stay in the commit counts.

## Slide plan

| Slide | Time | What is on it | What I say |
|---|---|---|---|
| 1 | 0:00 | The beach photo, name, event | Three months off, best decision in 15 years |
| 2 | 0:40 | Chart: October 2025 to January 2026, 344 commits | Office hours, Monday to Thursday |
| 3 | 1:10 | Chart: July to 3 December 2026, 2,142 commits | Five times the commits per month, almost a third outside 07:00 to 18:00, part of it agents in my name |
| 4 | 2:00 | List of the year's workshops and talks, thanks to SwissRN | I spare you the details |
| 5 | 2:30 | The claim, then "They are the parts we reward least" | Agents write the paper; the data is what is left for us |
| 6 | 3:20 | Three questions, one per click | AI disclosure, who reviews all of this, why the foundations are missing |
| 7 | 4:30 | Next year an answer from this network; conference proposed for September 2028 | The invitation |
| 8 | 5:10 | The beach again: "I have to leave early to be home in time." | The exit line |

## The data behind the charts

`data/commits.csv` is a copy of the commits dataset of my aboutme package (`data-raw/commits.csv` there): the number of my commits per day and hour, with the weekday (1 is Monday), in the local time of each commit, on all branches of my local clones of the ETH work organisations (openwashdata, Global-Health-Engineering, fairqual and the course organisations). The script `data-raw/commits.R` of the package documents how they are counted. Commits that agents made in my name in unattended runs carry the time the agent ran.

The deck sets the periods: before the leave is October 2025 to January 2026, since July is July 2026 to the last day in the data. To bring the charts up to date, run `data-raw/commits.R` in aboutme, copy the file here and render the deck.

## Open

- TODO the beach photo for slides 1 and 8, as `slides/img/beach.jpg`.
- TODO slide 4: is "a proposal for a training programme for ETH researchers" the right line for FAIR by doing?
- TODO the wording on the 2028 conference: may it be named in this room before the venue has decided?
- TODO are slides shown from my laptop?
- TODO is the exit line true on the day (leaving early)?
