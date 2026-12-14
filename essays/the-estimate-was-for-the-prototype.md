---
layout: essay
type: essay
title: "The Estimate Was for the Prototype"
date: 2026-12-12
published: true
labels:
  - Mānoa Carpool
  - Project Management
  - Effort Estimation
---

## When five hours stopped being five hours

I estimated five hours for the Mānoa Carpool redesign in [issue #229](https://github.com/manoa-carpool/manoa-carpool/issues/229). Five hours was my judgment call based on similar UI work, not a calculation from past time logs. I made the estimate before I started, when the task was still a prototype and handoff. I expected the first few AI passes to be close enough. Instead I kept finding components that overlapped, a visual hierarchy that didn’t make clear what to look at first, and a workflow that still didn’t meet my standards. I had to point out those problems and review the next pass, then do it again. I started with a broad prompt to make the ride flow feel more like Uber. The first mockups came back quickly. The later prompts took longer because I had to explain the whole workflow, what I wanted the interface to look like, and where the previous version fell short. I also had the model audit revisions against reference screenshots. That review was part of the job I hadn’t pictured when I made the estimate.

The work eventually became getting the redesign into the actual app. The final log was 11 hours and 52 minutes, and the prototype went through 26 versions along the way. I had estimated for a few passes, not for that much iteration. The estimate still gave me a baseline. It made it easier to see that the job I finished was bigger than the job I had estimated.

I used a different basis for the [effort report generator](https://github.com/manoa-carpool/manoa-carpool/issues/183). I estimated an hour because we already had a parser from [issue #182](https://github.com/manoa-carpool/manoa-carpool/issues/182). What remained was wiring the data into the workbook and checking the output. I logged 15 minutes: 10 coding and five non-coding. That doesn’t tell me an hour was a bad estimate every time or that AI saved exactly 45 minutes. Comparing the 60-minute estimate with the 15 minutes I logged gave me a rule for future estimates: check what I can reuse, then estimate the new integration and testing separately.

## What the clock captured

For #229, I reconstructed active work from timestamps in my desktop session transcripts, treating gaps longer than 30 minutes as breaks. I logged 11 hours and 37 minutes of coding and 15 minutes of non-coding, excluding time spent just waiting for CI. About two hours of laptop work had no transcript available, so I estimated that portion. I trust the recorded desktop intervals more than the laptop estimate, and I wouldn’t treat the total as exact to the minute.

For the [UI audit](https://github.com/manoa-carpool/manoa-carpool/issues/129), I entered a 10-minute estimate after the work had already started. I later reconstructed 35 minutes from commits: 28 coding and seven non-coding. A later commit had no separate start time, so I left that time out instead of guessing. Those numbers are useful as a record of the activity I could reconstruct, but they don’t make that issue a clean test of estimating before starting.

Tracking actual effort helped me decide where to count work that overlapped between two issues. I logged one coding hour under [the profile page](https://github.com/manoa-carpool/manoa-carpool/issues/190) and three under [the earlier UI pass (#143)](https://github.com/manoa-carpool/manoa-carpool/issues/143), so I didn’t count the same work twice. That earlier pass came before the prototype-to-production work in #229.

## What I’d do differently

Next time I’d put the estimate in the issue before starting, and write down what counts as done. On a task like #229, I’d keep the original prototype estimate and make a new estimate when the goal changes to a production release. I’d also stop after the first few passes and re-estimate if I was still seeing the same layout and workflow problems. That gives the team both numbers and a reason for the change. I’d also log start and stop times on whichever machine I’m using so I don’t have to reconstruct the work from commits later.

## AI help

I used Claude Opus 5.5 for most UI changes, GPT 6.2 Sol for most testing and audits, and Gemini Neon for most planning. The #229 issue log also lists GPT 6.3 Astra for the pre-merge audit. The log records all 11 hours and 37 minutes of coding as AI-assisted, plus three of the 15 non-coding minutes. Those are portions of the total, not extra hours.

For effort tracking, I used OpenAI’s ChatGPT to record the split described above. A representative version of my request is: “Log one coding hour on #190 and three on #143.” I supplied the allocation. I kept the split ChatGPT recorded after checking that the GitHub issues matched my request: one coding hour on #190 and about three on #143. I didn’t record the exact model for that exchange or time prompting, generation, and verification separately.

ChatGPT helped draft this essay from my issue logs and notes.
