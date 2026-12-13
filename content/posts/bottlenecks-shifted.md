---
title: Bottlenecks, shifted
date: 2026-12-11
tags: [AI, research management]
summary: An agent cut a week of work on highlight slides to two days, and moved the work from doing the task to planning and reviewing it.
---

I have long wanted to put together a highlight slide for each of over 100 researchers in our Helmholtz AI network: one recent paper, one slide.
Think of it as our own small version of the [State of AI report](https://www.stateof.ai/) by Nathan Benaich, which I look forward to reading every year.
By hand, that is a full week of work, if not more.
That's a lot of time for something not strictly required, only useful.
With agentic AI making a leap around mid-2026, it became possible, and instructive.
An agent did the searching, the reading and the first drafts, overnight, as a scheduled task.
The time I spent finding papers was zero, and the whole job took me two days instead of five.

The work did not disappear.
It moved, from doing the task to planning it and reviewing it.

## Day one: planning by experiment

The first day went into planning and prototyping, and most of it was experimentation.
I built the workflow up step by step and ran each step on a small sample before scaling up.
The first question was which model to use.
Haiku and Sonnet were not good enough (I mostly work with Claude): they missed the right papers or gave up too easily on researchers' output that was hard to find.
Opus found the right papers and kept looking.
Then came other refinements, e.g. the conventions of each field.
In some, authors are listed alphabetically, so a name on a paper says little about who did the work.
In medicine and biology, the first and last authors carry the credit, and that rule is simple to give to an agent.
I could plan this quickly only because I already knew these differences.
Without that knowledge, the prototyping would have taken far longer, or the problem could have gone unnoticed.

## Day two: review

A little less than a day went into review.
Some limits were legal, not technical: copyright stopped the agent from lifting the figures I wanted on the slides.
Some papers were only available as an abstract.
The tool had already found the link, so getting the full text was usually quick.
Other cases needed judgement: a paper from 2025 when I had asked for 2026 highlights, or a commentary or overview article instead of original work.
About a third of the slides needed changes, either a switch to the backup paper the agent had suggested or a change after the researcher's feedback.

That feedback brought the one surprise.
When we asked researchers to name their recent highlight paper, very few replied.
When we sent each of them our suggestion and asked them to confirm it, the response rate went from 7% to 70%.
A suggestion to confirm or to correct is easier than answering on a blank page.

## What it means

Overall, I was astonished by the results.
We can build expert-level tools for real tasks in research management today.
But expertise is needed at both ends of the process, and that changes how we plan for AI.

- **Capacity is set by the expert:** the agents are now good enough to fully support a trained, experienced manager. The limit is that manager's time for planning and review, so capacity plans should count reviewer hours.
- **Planning and reviewing are one skill:** the edge cases I found while prototyping (e.g. author order, article type, publication year) became my review checklist. Both ends draw on the same experience and attention.
- **Cheap work invites more work:** in 1865, William Jevons observed that more efficient steam engines led Britain to burn more coal ([the Jevons paradox](https://en.wikipedia.org/wiki/Jevons_paradox)). Once the search costs nothing, someone will ask for highlights every quarter instead of every year, and each round brings its own review.

The bottleneck moved, and it will move again.
Before you speed up one step, [map the whole process](https://ai-for-rma.eu/recipes/07-map-the-process/).

## Open questions

- **Training junior staff:** juniors used to learn the conventions of each field by doing the legwork that has now gone. How do they build the judgement they need to review? They could review a sample and compare their verdicts with a senior colleague's, join the prototyping where the edge cases surface, or do one round by hand each year. Training is investing.
- **Review fatigue:** does attention hold at slide 90 of 100, or do reviewers start to wave things through? Do human and agentic biases compound? Will we drown in shiny output no one is capable or willing to review?
- **Expectations of my team:** with the right tools, my team and colleagues can do much more, and at a higher quality. How should that change what I expect of them? It starts with choosing the right work for AI, and with encouraging, incentivising and [recognising](/posts/credit-given/) what everyone does with it.

Two days instead of five, and both of them needed an expert.
Maybe we can become what we aspired to be and do in the first place.
