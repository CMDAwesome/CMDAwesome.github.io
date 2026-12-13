---
layout: essay
type: essay
title: "Keep the Version That Worked"
date: 2026-12-12
published: true
labels:
  - Software Engineering
  - Agile
  - Git
---

In osu!, a slider is a path you follow to the rhythm of a song. I’ve wanted to make a slider that starts with a readable shape and bends a little more each time the pattern comes back. The hard part is figuring out whether the later shape still makes sense when you’re playing at speed. If I change the path, the timing, and the preview settings all at once, I might like the result without knowing which change made it better. Working on Mānoa Carpool gave me three ways to approach that problem: make each experiment small enough to finish, keep enough history to run it again, and make it clear what another person can pick up.

## Give the experiment a finish line

Agile project management means planning work in small pieces, checking what actually happened, and adjusting the next piece instead of treating the first plan as final. Issue-driven project management is a way to put that into practice. Each piece has an issue that says what needs to change, who is doing it, and how the team will tell when it is done. The issue also gives the branch and its review somewhere to point back to.

On Carpool, [the mobile testing issue](https://github.com/manoa-carpool/manoa-carpool/issues/164) was a concrete piece of work. We could name the devices we wanted to cover and check whether the tests ran, instead of leaving the task as “make it work on phones.” The tests still had limits: a page fitting on a phone did not prove that every action on it felt good. That distinction matters for my slider experiment too. I’d make one issue for a single bend on a single phrase. I’d keep the timing fixed, record the original and the variation, and compare them at full speed. I could then decide whether to keep that bend, tone it down, or try a different one. I don’t need to plan the entire map to do that first test.

## Keep enough history to try it again

Configuration management is keeping track of the files, versions, and settings that make up a working version of a project, so someone can recreate it or go back to it later. On Carpool, a useful test result belongs to a specific version of the app and its test configuration. If the branch changes after the test passes, I can’t assume the new combination passed too. That gives a Git commit more meaning than just a point in the history: it tells me what the result actually applies to.

For the slider, I’d save the original map and the settings used to preview it before making a variation. Then I’d put the variation on a branch with a note about what changed. If a later bend looks worse, I can return to the last working shape without guessing which slider points I moved. It would also give someone else enough information to compare the same two versions and tell me where they lost track of the path. I’d keep that process light: one issue, two versions, and a short note about what I saw at full speed.

## Make the handoff visible

Open-source software development is a way for people to work together on code they can inspect, with changes proposed and reviewed in the open. Before Carpool, I thought more about getting my own branch working than about what the next person needed to pick it up. During the UI redesign, I could finish a branch and still spend time waiting for work it depended on. I couldn’t always ask a teammate directly in that moment. If I kept adding to the branch while I waited, there was more for someone else to review and a bigger chance that my changes overlapped theirs.

Next time I’d put the handoff in the issue: what’s ready to review, what it’s waiting on, and which parts of the code I’m changing. I’d keep new experiments on a separate branch and leave the review branch alone unless I found something that had to be fixed before it could merge. That gives me somewhere to keep working without making the next person review a moving target.

I could use the same approach if I make an osu! map with someone else. If they’re adjusting the timing and I’m trying new slider shapes, I’d agree on which phrase I’m touching, tell them which version is ready to play, and keep experiments separate until we’re both ready to combine them. They shouldn’t have to wait for me to be online to know which version to try.

Before I change the next part of a map, I want to be able to answer three questions: what am I testing, can I get back to the version that worked, and does anyone else know what’s ready? Those questions are useful even when there’s no website to deploy.

## ai help

ChatGPT helped draft this essay from my project notes and our conversation, and checked it against the assignment criteria.
