# Outline: SwissRN annual meeting 2026 talk

Talk at the annual meeting of the Swiss Reproducibility Network, Thursday 10 December 2026, Lugano. A slot of 5 minutes. The talk reports on the year, makes one claim and leaves the room with open questions.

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
- The list on slide 4 (slide 5 since 4 December) names Git for Scientists, Agents for Scientists, FAIR by doing and the talks, workshops and conferences. FAIRqual is not on it. I retracted the talk at FORRT AI in Metascience, so it is not on the list either.
- The fairqual repositories stay in the commit counts.

## Decisions of 4 December 2026

- The photos are in. Slide 1 is the empty beach, a new slide 2 shows two photos side by side (a child walking on the beach, a child building a nest in the sand), and the last slide shows the children lying in the sand next to the exit line.
- The deck has 9 slides. The opening words are split over slides 1 and 2, 20 seconds each, so the length of the talk stays the same.
- The deck uses copies of the photos in `slides/img/`, made smaller and with the camera and location details taken out.

## Decisions of 6 December 2026

- FAIR by doing on slide 5: a proposal for a training programme for ETH researchers, where Git and agents are learned by publishing FAIR data, in two sessions of four hours. It is the long form of the rawtoweb workshop, which has 75 minutes. rawtoweb is not named on the slide; the link is in the speaker notes.
- Slide 8 names the 2028 conference and, more important, the people and networks behind the application: Josiline Chigwada for the African Reproducibility Network, Gorka Fraga González for the Swiss Reproducibility Network, Elizabeth Tilley and me for ETH Zurich.
- Checked against the co-applicants form of the application: Elizabeth Tilley is the main applicant, the three co-applicants are me, Josiline Chigwada and Gorka Fraga González (his surname is written with the accent). The Global Federation of Reproducibility Networks is not an applicant; the application names it once, as a channel for promotion through the Swiss Reproducibility Network.
- No exit line on the last slide. Slide 9 is the photo alone, and I close in my own words.
- The original photos are deleted from this folder. The deck keeps the smaller copies in `slides/img/`, without camera and location details.

## Changes after my review of 6 December 2026

My review per slide is in `slides/review.md`. What it led to:

- The deck has 12 slides.
- Title slide: a title ("Three months off, and what came after"), larger text and the line "Report of the SwissRN Local Node ETH Zurich".
- Slide 2 has the title "Activities: February, March, April".
- The charts: an empty week comes first (Monday to Sunday, 24 hours, the weekend set apart). The hours run from 0 to 24 along the bottom, one square per hour. The dashed line is the outline of my working hours: Monday, Tuesday and Thursday 8 to 17, Wednesday 8 to 12, Friday off. A chart for May and June 2026 sits between the two others.
- The colour of a square now shows the commits per month in that hour of the week, on one scale for all three charts. Before, it showed the share of the period's commits, which made the chart since July look pale next to the one dark Thursday square of the first period.
- The share "outside the working hours" is counted against the dashed outline (before: before 07:00 or after 18:00).
- The list of the year is a timeline from July 2026 to January 2027 with rows for writing, proposals, talks and workshops. The workshops are the base row. Work with a public page carries a link that opens in a new tab. The two blog posts and the proposals (AGUASAN, FAIR by doing, SDSC, openwashdata 2028) are on it.
- The claim sits on the photo of the pink elephants (photo by avansear on Unsplash, <https://unsplash.com/photos/neon-elephant-signs-for-games-prizes-NU_05vnWjBM>, credited on the slide).
- The three points after the claim: how do we keep track of what is human (with the blog post of July), getting data sharing right matters more than ever (with the blog post of October), what makes an agent's work reproducible.
- The invitation is split: one slide on the node work at ETH in 2027, one on the conference with partners, topics and what comes next.
- Confirmed on 6 December: Thursday was the teaching day of the openwashdata course (ds4owd) in 2025, which is why Thursday stands out before the leave. FAIR by doing was submitted to the FAIR Coalition of ETH Zurich; the proposal is open, brings all the workshops together and can become an offer in another proposal. The line on slide 11 stays: decision in February 2027, about 80 percent of the funding open. Emmanuel Boakye is on slide 11 as keynote speaker; the co-applicants are me, Josiline Chigwada and Gorka Fraga González.
- The last slide is a thank you slide with my details, a QR code to my newsletter bitz and the photo of the children on the right.

## Changes after my second review of 6 December 2026

- Title slide: two boxes, the title in the sky and the details at the bottom, so the beach stays visible.
- Slide 3 is "A week" and shows the outline of my working hours. The outline is a bold line on all charts.
- Chart colours: an hour without commits keeps the colour of the empty week, hours with commits run from a light to a dark purple.
- The titles of slides 4 and 5 fit on one line.
- Timeline: larger text, one box per piece of work, the blog post of October in October only. The funding and support statement of Git for Scientists stands at the bottom.
- Slide 8 is the photo alone; I say the claim.
- Slide 9 has no title. The first point also links my slides for the Data Stewardship Network, the second links washr, pkgreview and the guide.
- Slide 10: the last sentence is gone.

## Changes after my third review of 6 December 2026

- Chart slides: no small print. One subtitle under the title gives the share outside my working hours, in the same place on every chart slide, and the source line reads "Source: commits dataset of my aboutme package".
- May and June 2026: I also worked on Wednesday afternoon, so the outline of that chart is a full box from Monday to Thursday.
- Agents: a count of 6 December over my clones finds a Claude trailer on about three quarters of my commits since July (about four in five outside my working hours). The number is in the speaker notes only, since the commits dataset has no column for it yet.
- The timeline has no title and larger text.
- Slide 9 has two points; the one on agents and reproducibility is gone.
- Slide 11: the 80 percent is gone. The line reads "Proposal to Congressi Stefano Franscini", with a link, "Decision in February 2027, then we look for funding."

## Changes of 7 December 2026

- A new slide 7, "My AI toolstack", after the chart since July: Claude Code by Anthropic, the terminal, Remote Control from my phone and iPad, recording and local transcription, and llm-wiki as my second brain, linked to Andrej Karpathy's LLM Wiki gist (<https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f>). The llm-wiki repository is private, so the slide links the gist only.
- The deck has 13 slides. The slides from the timeline on move one number up, and the slide numbers in the sections above are the ones of their day.
- The slide plan adds 20 seconds for the new slide and ends at 5:50 for a slot of 5 minutes. The run-throughs decide what gets shorter.

## Changes of 8 December 2026

- Title slide: the large title is "SwissRN local node update", with "Three months off, and what came after" as the subtitle. Global Health Engineering carries a link.
- Chart slides: the source line names the aboutme package without a link, as long as the package is not public.
- Slide 6: the dates of the timelapse stand on the line of the subtitle, at the right.
- Slide 7 is a timeline of my toolstack, the month in front of each tool, one row per click: Claude Code (March 2025), the commit skill (May 2026, linked), the daily review skill (June 2026), llm-wiki (June 2026), capture from my phone and the agent backlog (October 2026). Remote Control and the row on recording are gone; phone capture covers them.
- Slide 10 has the title "These keep me thinking".
- Slide 12: "Monte Verità" on a line of its own, the proposal line at the top, the reproducibility networks marked in purple. I have a line of my own with the Swiss Reproducibility Network; Elizabeth Tilley stands without a network.

## Changes after my timed run of 8 December 2026

The run took 5:25 for a slot of 5 minutes. What it led to:

- The claim is back on slide 9, on the photo. Without it on the slide I leave it out.
- Slide 7: a few words per click, not a sentence per row.
- Slide 8: no counting of blog posts, proposals, talks and workshops.
- Slide 6: I keep the sentence on less time at my desk and more time with people, and leave out why I am up at four in the morning.
- Slide 5: the number of commits is in the title and is not said.
- The speaker notes hold my words from the run, with the numbers of the slides (four months before the leave, 55 percent of my commits, the blog post of July, one proposal with the Swiss Data Science Center).
- The slide plan below ends at 4:25.

## Changes of 9 December 2026

- Slide 9 carries one question in place of the claim: "When agents write our proposals & papers, what is left for us?" The box is centred on the photo at the same height. The two points of slide 10 are what follows from it.
- The chart data runs to 9 December 2026. Slide 6 reads 2,431 commits and 56 percent outside my working hours (before: 2,142 and 55 percent, with data to 3 December). The numbers of slides 4 and 5 stay at 344 and 246.

## Slide plan

| Slide | Time | What is on it | What I say |
|----|----|----|----|
| 1 | 0:00 | The beach photo with title, name and event | Thanks, who I am, the first three months I was off |
| 2 | 0:10 | Activities: February, March, April. Two photos | The best decision of my work life |
| 3 | 0:20 | The empty week with the outline of my working hours | Monday to Sunday, midnight to midnight, my work week |
| 4 | 0:35 | Chart: October 2025 to January 2026, 344 commits | Four months before the leave, already with Claude |
| 5 | 0:55 | Chart: May to June 2026, 246 commits | Strict about my working hours |
| 6 | 1:07 | Timelapse: July to 9 December 2026, 2,431 commits | 56 percent of my commits outside my working hours; less time at my desk, more time with people |
| 7 | 1:47 | My AI toolstack as a timeline, one row per click | A few words per click |
| 8 | 2:12 | Timeline of the year, thanks to SwissRN | I spare you the details |
| 9 | 2:37 | The photo of the pink elephants with the question | The question, read from the slide |
| 10 | 2:57 | These keep me thinking: two points, one per click | What is human, data sharing |
| 11 | 3:42 | 2027: the local node at ETH | Connect the ETH researchers on reproducibility and agentic AI |
| 12 | 3:52 | September 2028: the conference, proposal, partners, topics | The proposal, the conference, the networks |
| 13 | 4:17 | Thank you, details, QR code, photo | Back to the beach |
| End | 4:25 | | |

## The data behind the charts

`data/commits.csv` is a copy of the commits dataset of my aboutme package (`data-raw/commits.csv` there): the number of my commits per day and hour, with the weekday (1 is Monday), in the local time of each commit, on all branches of my local clones of the ETH work organisations (openwashdata, Global-Health-Engineering, fairqual and the course organisations). The script `data-raw/commits.R` of the package documents how they are counted. Commits that agents made in my name in unattended runs carry the time the agent ran.

The deck sets the periods: before the leave is October 2025 to January 2026, since July is July 2026 to the last day in the data. To bring the charts up to date, run `data-raw/commits.R` in aboutme, copy the file here and render the deck.

## Open

- TODO are slides shown from my laptop?
- TODO a second timed run on the notes of 8 December; the first took 5:25.
- TODO slide 6: add a column for assisted commits to the commits dataset in aboutme, so the share of commits with agents can go on the slide from code.
- TODO the source line of the chart slides names the aboutme package without a link (8 December). The link to https://larnsce.github.io/aboutme/ comes back once the package is public.
