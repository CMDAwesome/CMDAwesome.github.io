---
layout: essay
type: essay
title: "A Good Dish Isn't a Whole Meal"
date: 2026-12-12
published: true
labels:
  - Software Engineering
  - Agile
  - Git
  - Configuration Management
---

If everyone brings dessert and rice to a potluck, you can end up with really good dessert and really good rice, and still not have much of a meal. You want a mix. Someone brings the meat, someone else does a side, and people have room to decide what they want to make. But if I get excited and make the best version of a dish nobody needs, the party doesn’t get much better. That’s how I started thinking about my work on Mānoa Carpool. I could finish my part and still make things harder for the team if it wasn’t clear how my work fit with everyone else’s.

<figure>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/cd/Korean_potluck.jpg/960px-Korean_potluck.jpg" alt="A potluck table with trays of Korean barbecue and side dishes." width="960" height="651" style="display:block;width:100%;max-width:760px;height:auto;" decoding="async" referrerpolicy="no-referrer">
  <figcaption><a href="https://commons.wikimedia.org/wiki/File:Korean_potluck.jpg">Korean potluck</a> by Freedom4U, via Wikimedia Commons (<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>).</figcaption>
</figure>

## Agree on what needs doing

Agile project management means planning in small pieces, checking where things stand, and adjusting the next piece when the situation changes. Issue-driven project management is a way to put that into practice: give each piece of work an issue, name who owns it, agree on what counts as done, and track its progress. That’s how we planned work on Carpool. On the [mobile testing issue](https://github.com/manoa-carpool/manoa-carpool/issues/164), that meant naming the devices we wanted to cover and checking that the tests passed on both, instead of saying “make it work on phones.”

That difference matters when a task changes hands. If the issue names the devices and the behavior to check, the next person has something they can verify. If it just says “make it work,” they have to guess what I meant by “work.” I can still change the plan after we learn something new, but the issue gives me a place to explain what changed and why.

The mobile issue also spelled out what the test was supposed to catch. We used Playwright, an automated browser-testing tool, to emulate an iPhone 15 and a Pixel 7 and check that the page didn’t scroll sideways. That narrowed the job to something we could run again after a change. A pass didn’t tell us that every screen worked on every physical phone, and it didn’t tell us whether the app felt easy to use. It told us that the layout met one specific condition on those two setups. That was a much better starting point for deciding what to test next.

Earlier in the semester, I wrote that I wanted to get better at [turning interests into reliable projects]({{ '/essays/one-field-many-possibilities.html' | relative_url }}). I used to think mostly about whether I could make something work myself. On Carpool, I also had to think about what someone else would need in order to pick it up. For the mobile issue, knowing what counted as a pass meant a teammate didn’t have to agree with my taste in layouts to review the change. We had a particular behavior to check together.

For a potluck, I’d agree on who’s covering the main dish, sides, and dessert before anyone puts a lot of time into cooking. I wouldn’t tell everyone exactly what recipe to use. I’d give people room to do their thing while making sure the meal as a whole makes sense. If plans change and nobody can cover the main dish, that’s a reason to check in and change the plan, even if everyone else is already making something good.

## Keep a clear version of the plan

Configuration management means keeping track of the files, versions, and settings that make up a working version of a project. Git, a version control tool that records changes to a project’s files, helped us do that on Carpool. A passing test tells me something about the specific commit and test setup that ran. If the code changes afterward, I can’t assume the new version passed too.

The potluck version is one shared list that shows what people are actually bringing. If I’m considering another dish, I can try the recipe without quietly changing what everyone expects from me. If I decide to swap, I’d update the list so nobody is relying on an old version of the plan. The same principle applies to code: I want room to experiment, but the team needs to know what version is ready to rely on.

A branch is a place to collect changes without immediately changing the version everyone else is using. A commit records one specific version of those changes. That distinction helps when someone tells me the branch passed a test: if I’ve added changes since the test ran, I can point them to the commit that passed instead of asking them to trust everything currently on the branch. It’s the same reason I wouldn’t treat a draft menu and the list we agreed to shop from as interchangeable.

## Make the handoff visible

An issue can tell the team when something is ready to review, and Git can tell them exactly which version to look at. GitHub gave us a place for both, but it didn’t automatically make us good at coordinating. During the user interface redesign, I could finish a branch and still be waiting on a teammate’s work. I couldn’t always message them right then. It was easy to get antsy and keep changing things, but that meant more for everyone else to review, and more chances for our work to overlap.

The part I underestimated was that being done on my end didn’t mean someone else could pick up the work. If I kept adding changes while I waited, the version I wanted them to review kept moving. A short handoff note would give them one stable version to look at and make it clear whether I needed a review or was still waiting on something else.

Next time I’d leave a note on the issue about what’s ready, what’s blocked, and which parts I’m changing. If I want to keep experimenting, I’d do it on a separate branch and leave the version someone is reviewing alone unless a fix really needs to go in. It’s like telling the group what dish I’ve committed to bring before I start trying extra recipes. I can put as much effort as I want into an experiment without making everyone else plan around it.

If I were leaving that handoff today, I’d separate what someone can try now from what I’d like to change later. I’d also say if their work needs to land before mine. That would give a teammate a reason to review now or a reason to wait, instead of leaving them to infer it from the latest update.

I don’t think the answer is to write a long status report every time I touch a branch. If the change is small and nobody is waiting on it, that would be more work than it’s worth. I’d put more detail into the handoff when somebody else needs to act on it. In that case, saying what they can review and naming the version saves them from opening the branch just to figure out what changed.

## Use both ideas outside a web app

I’d use both ideas on a non-web project too. Say a teammate and I were building a command-line tool that organizes a folder of photos. I’d put the first useful feature in its own issue: show where files would go without moving them. We’d agree on who owns it and test it on a folder of sample files before planning the next feature. When that version is ready, I’d label the tested revision and save the test files and settings with it, so my teammate can reproduce the result. If I want to try a different naming scheme, I can experiment on another branch while the tested version stays the same.

The point of the first issue would be to agree on what counts as done: the preview shows the proposed destinations and leaves the sample files alone. The point of recording the revision would be to show which version met that check. If a later version moves a file unexpectedly, we could rerun the same check on the earlier version and see whether the behavior changed. I’d want both pieces of information before asking someone else to use it.

I’d keep the first test folder small: a couple of photos with different names and two files with the same name in different folders. The second case is the one I’d discuss with my teammate before building the move feature. Do we want the tool to rename, skip, or ask? We could settle that in the issue, keep the sample input with the tested version, and have a way to tell if a later change broke our decision.

The thing I didn’t expect to learn from GitHub was how much the quality of my own work depended on the handoff. I still want to make the best thing I can. I also want to make sure it’s something the group actually needs and that people know when they can count on it.

## ChatGPT Review

ChatGPT drafted, edited, and checked this essay against the assignment criteria using my Carpool notes and the potluck analogy I described. Claude Opus reviewed an earlier draft. Claude Opus 5.5 and Gemini 4 Neon independently checked the essay against the assignment before the final edits.
