---
layout: essay
type: essay
title: "What I Still Had to Know After Asking AI"
date: 2026-12-12
published: true
labels:
  - Artificial Intelligence
  - Software Engineering
  - Mānoa Carpool
---

## I. Introduction

AI can make it easier to get unstuck in a programming class, but a convincing answer can hide what I still don’t understand. Software engineering adds another question: how do I know the result is safe to build on? For most of my TypeScript work, I wanted to write the code myself and have AI check it. On Mānoa Carpool, I was more willing to let a coding agent make the first pass. I used ChatGPT for explanations, review, and writing help, and Claude Opus 5.5, GPT‑6.2 Sol, and Gemini Neon through T3 Code for project work. Most of my UI changes were with Opus, most of my tests and audits were with Sol, and most of my planning was with Neon. In both cases I got more out of it when I understood what I was looking at. I could tell the model what it had missed instead of asking it to try again without saying why.

In my [earlier TypeScript essay]({{ '/essays/typescript-under-pressure.html' | relative_url }}), I wrote that I liked being able to catch a type mistake right away. An AI explanation doesn’t give me that same kind of feedback. It can suggest why something might be wrong, but I still need to run the code or check the instructions. I like being able to use both, especially when I have an idea of what I expect to happen and can check it myself.

<figure>
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/ce/Debugging_my_code.jpg/960px-Debugging_my_code.jpg" alt="A laptop displaying a software dependency error beside a coffee cup and a stuffed monkey." width="960" height="720" style="display:block;width:100%;max-width:680px;height:auto;" decoding="async" referrerpolicy="no-referrer">
  <figcaption>A concrete error gives you something to check. Illustrative photo: <a href="https://commons.wikimedia.org/wiki/File:Debugging_my_code.jpg">Debugging my code</a> by Kokul Jose, via Wikimedia Commons (<a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>).</figcaption>
</figure>

## II. Personal experience with AI

The prompts below are representative paraphrases unless marked as quotes.

1. **Experience quizzes.** I tried to write my own solution first, then asked AI to check it against the instructions. One example was [E20, Functional Programming Part 3](https://courses.ics.hawaii.edu/ics314f26/morea/typescript-3/experience-functional-programming-3.html), which used UH degree records. The task was to group the records by campus, calculate campus totals, and find the highest one. My general request was to compare my code with each requirement and flag anything I missed. For E20, that meant looking beyond whether I got the expected number and checking whether I used array methods instead of `for` or `while` loops, as the exercise required. I don’t remember which line the AI flagged, if any. What helped was using the instructions as a checklist for my own review.
2. **Practice quizzes.** When practicing TypeScript functions, I used AI to get examples and counterexamples before trying the code myself. I cared more about whether I could explain when an approach worked than about reproducing the model’s exact code. My aim was to understand why I’d use one approach over another before trying it myself. The examples saved me time getting unstuck, but recognizing an approach in an explanation wasn’t the same as being able to write it on my own.
3. **Quizzes.** On the graded TypeScript quizzes, I tried to implement most of the work myself. My request was usually some version of: compare my solution against each instruction and flag anything I missed. Unlike practice, where I wanted a worked example or counterexample, here I wanted a second pass on code I’d already written. Small misses mattered for these quizzes, so the useful part was checking details against what the question actually asked. I wouldn’t have wanted to rely on a response that looked right if I couldn’t explain the code myself.
4. **Essays.** For my design-patterns essay, I asked ChatGPT to “write in the same prose as my other essays.” It helped draft an explanation of Carpool’s Playwright page objects. That gave me a starting point. The feedback on that essay was a reminder that sounding like my other writing wasn’t the goal. I needed to name the patterns and show where they appeared in the project. Those are two different jobs: asking whether a paragraph reads naturally, and asking whether a reader could find the example I’m talking about.
5. **Final project.** I used AI to iterate on the [Carpool redesign](https://github.com/manoa-carpool/manoa-carpool/issues/229). I started by asking for a ride flow that felt more like Uber. The first mockups came back quickly and gave me something concrete to react to. Later I had to describe the whole workflow and ask the model to audit the revisions against screenshots for issues like overlap and unclear visual hierarchy. The repeated layout and workflow fixes, and the shift from prototype to production, turned my five-hour estimate into nearly twelve hours of logged work.
6. **Learning a concept or tutorial.** While practicing with the [Longest Common Prefix problem]({{ '/projects/longest-common-prefix.html' | relative_url }}), I asked for a walkthrough instead of a finished answer. I wanted to understand why the comparison could stop as soon as the strings disagreed. Getting one step to try was more useful to me than seeing a full solution before I’d worked out that step. The hint helped me get started, but it would have been easy to skip the reasoning if I’d asked for the entire answer.
7. **Answering a question in class or Discord.** I didn’t use AI to post answers in class or on Discord. I used it privately for small coding questions I didn’t want to stop the instructor to ask. It was more like looking something up with the option to ask a follow-up. The downside is that I didn’t get a classmate’s explanation or an instructor’s correction.
8. **Asking or answering a smart question.** I didn’t use AI to draft a smart question for public posting. My goal was to understand the technical detail for myself. In private, giving the model a specific comparison and asking for a counterexample got me further than asking which method was better. The tradeoff was that I didn’t get another person’s perspective the way I might have in Discord.
9. **Coding examples.** I asked for small TypeScript examples and counterexamples. A representative version is: show a case where using a map makes sense and a case where a straightforward array search is enough. Seeing both was more useful than looking at an isolated syntax example. I still had to decide whether the example matched the shape of the problem I was solving.
10. **Explaining code.** I asked, in effect, where Carpool documents its database fields and variables. AI pointed me to the Prisma schema for fields and relationships and to the configuration for the connection variable names. It helped me find where to look. I’d still use the actual schema and configuration to settle anything the explanation got wrong.
11. **Writing code.** I used AI on the [effort-report generator](https://github.com/manoa-carpool/manoa-carpool/issues/183). The request, in substance, was to reuse the existing issue parser and turn its output into an effort workbook. That gave me a working starting point quickly, but a successful run didn’t prove it had pulled data from every board. The output itself still needed to be checked.
12. **Documenting code.** For the database handoff I asked the agent to find the variables and turn the result into a prompt I could give a teammate. It made the handoff more concrete by pointing to the code and the variable names, without putting credentials in the draft. This was a handoff draft, not an edit to the shared docs. It saved time finding what my teammate would need, but the schema was still the source to check before anyone published a change.
13. **Quality assurance.** I used AI to review Carpool changes and checks. One representative request was to verify whether the exact commit had passed CI and whether the branch still matched the version of main it had been tested against. That check mattered because a green result can belong to an earlier version. I still wanted the actual run as evidence.
14. **Other uses.** I used ChatGPT to help straighten out overlapping effort logs. I supplied the split of one coding hour for the Profile work and three for the redesign, then asked it to record the split. That took bookkeeping off my plate. It couldn’t reconstruct a reliable time split without my input.

## III. Impact on learning and understanding

A language model can produce a plausible explanation without running a compiler or seeing a test result. That’s why I treated its output as something to check. Knowing some TypeScript made it easier to see what AI had missed and to give it a better next prompt. The same was true for design. If I could point to which components overlapped or why a workflow felt wrong, I could ask for a specific change. If I didn’t know what I was looking at, I could accept something that appeared finished without knowing whether it worked. Overall, AI helped me learn when I used it to probe a choice I’d already made. I got less out of it when I took an explanation at face value. Writing the first version myself was practice in making those judgments.

In my [essay about asking better questions]({{ '/essays/give-people-something-to-debug.html' | relative_url }}), I argued that you should tell someone what happened, what you expected, and what you’ve tried. I think that works with AI for the same practical reason. If I just say the layout looks wrong, the model has to guess what I care about. If I can point to overlapping elements or explain that a rider can’t tell where to go next, I’ve given myself and the model something we can check in the next version.

## IV. Practical applications outside ICS 314

I used ChatGPT for linear algebra too, but I wanted it to ask one question at a time and give me room to answer before helping. A variation with one changed assumption is a better check of my understanding than rereading a worked example that looks familiar. I’d use that same setup when learning an unfamiliar codebase outside class: ask AI for an example, then try a related task without help and verify it against the code or tests. A quick explanation helped me get oriented in linear algebra, and having to answer the next question myself was a better check of whether I understood it. I couldn’t get that check by just reading another worked solution.

The linear algebra example is useful to me because it exposes a kind of false confidence. If I see a worked example, the steps can make sense as I read them. That’s different from recognizing, on a new problem, that I should use the same idea at all. I’d want the follow-up question to change one assumption and leave the method unnamed. Otherwise I might just be repeating the explanation I was given.

## V. Challenges and opportunities

The redesign showed me how much time review can take. It wasn’t always one big error. It was a string of small design choices that still needed someone to notice and explain them. The effort workbook taught me a similar lesson: one run produced a workbook while skipping board data it couldn’t read. Next time I’d ask the agent to show both what it verified and what it couldn’t check.

For the workbook, that would mean checking which boards were included, rather than using the existence of the file as the test. For a layout change, I’d choose one thing to inspect before starting another round: whether the controls overlap at a narrow screen width, for example. The check should be small enough that I know what a pass means. If it passes, I can go on to the next problem without asking the agent to redesign everything again. A class could teach this directly by having students review an AI-generated patch and build one test for a specific claim it makes. Showing the test would make the reasoning visible even when the code came from a tool.

## VI. Comparative analysis

Class gave me a sequence of exercises and a reason to try the same skill without help. AI made it easier to stay with a problem when I got stuck, because I could ask for a small hint instead of stopping. But reading a good explanation feels easier than remembering the approach later. I’d use both by trying the problem first, taking a hint if needed, then checking what stuck on a fresh problem without AI. On project work, a first draft matters more, but I still need to understand enough to review it.

Timed exercises are one place where I’d change when AI enters the process. When I wrote about them earlier in the semester, I liked the challenge but found it stressful to work against the clock. A short hint during practice can keep me moving. If I always take the hint at the same point, though, I don’t learn whether I can get through that part at test pace. A second attempt without the hint would tell me more than either attempt alone.

## VII. Future considerations

As coding agents get better at taking a broad request and turning it into a working first pass, I think it’ll get harder to tell what the student understood by looking at the finished code. I’d make the difference between AI-assisted practice and unassisted follow-up explicit. For a learning exercise, have students explain a step or solve a variation without the tool. For a team project, have them explain one suggestion they changed or rejected and point to the check that informed that decision.

## VIII. Conclusion

I’d keep using AI in software engineering. When I’m learning, I want it to leave me a step I can try. When I’m building, I want it to leave me a result I can check. Either way, understanding the code myself makes the tool more useful, because I can tell it what to fix and judge whether the next version actually fixes it. In future courses, I’d keep AI in the workflow and grade the student’s explanation and verification separately from what the tool produced.

**AI assistance:** ChatGPT drafted, edited, and checked this essay against the course instructions using my notes and our conversations. Claude Opus independently reviewed a draft against the assignment.
