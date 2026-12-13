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

For most of my TypeScript work, I wanted to write the code myself and have AI check it. On Mānoa Carpool, I was more willing to let a coding agent make the first pass. I used ChatGPT for explanations, review, and writing help, and coding agents through T3 Code for project work. In both cases I got more out of it when I understood what I was looking at. I could tell the model what it had missed instead of asking it to try again without saying why.

## II. Personal experience with AI

The prompts below are representative paraphrases unless marked as quotes.

1. **Experience quizzes.** I tried to write my own solution first, then asked AI to check it against the instructions. One example was [E20, Functional Programming Part 3](https://courses.ics.hawaii.edu/ics314f26/morea/typescript-3/experience-functional-programming-3.html), which used UH degree records. The task was to group the records by campus, calculate campus totals, and find the highest one. My general request was to compare my code with each requirement and flag anything I missed. For E20, that meant looking beyond whether I got the expected number and checking whether my code followed the required approach. I still had to read the code to decide whether the AI’s feedback was right.
2. **Practice quizzes.** I used the same review approach when practicing TypeScript functions. A representative request was to show an example and a counterexample for a map-based approach versus searching an array. That made the choice easier to think through, but understanding the example didn’t replace writing my own version.
3. **Quizzes.** On the graded TypeScript quizzes, I tried to implement most of the work myself and then asked AI to compare it closely with the instructions. Small misses mattered for these quizzes, so the useful part was checking details against what the question actually asked. I wouldn’t have wanted to rely on a response that looked right if I couldn’t explain the code myself.
4. **Essays.** For my design-patterns essay, I asked ChatGPT to “write in the same prose as my other essays.” It helped draft an explanation of Carpool's Playwright page objects. That gave me a starting point, but writing something that sounded like my other essays didn’t check the submission or cover every part of the rubric.
5. **Final project.** I used AI to iterate on the Carpool redesign. I started by asking for a ride flow that felt more like Uber. The first mockups came back quickly and gave me something concrete to react to. Later I had to describe the whole workflow and ask the model to audit the revisions against screenshots for issues like overlap and unclear visual hierarchy. The repeated layout and workflow fixes, and the shift from prototype to production, turned my five-hour estimate into nearly twelve hours of logged work.
6. **Learning a concept or tutorial.** For Common Prefix, I asked for a walkthrough instead of a finished answer. I wanted to understand why the comparison could stop as soon as the strings disagreed. Getting one step to try was more useful to me than seeing a full solution before I’d worked out that step.
7. **Answering a question in class or Discord.** I didn’t share these AI-assisted answers directly. I used them privately to understand the topic, especially for small coding questions I didn’t want to stop the instructor to ask. It was more like looking something up with the option to ask a follow-up than asking AI to speak for me.
8. **Asking or answering a smart question.** I didn’t post these questions publicly. I did get better answers in private when I gave the model a specific comparison and asked for a counterexample, instead of just asking which method was better. The tradeoff was that I didn’t get another person’s perspective the way I might have in Discord.
9. **Coding examples.** I asked for small TypeScript examples and counterexamples. A representative version is: show a case where using a map makes sense and a case where a straightforward array search is enough. Seeing both was more useful than looking at an isolated syntax example. I still had to decide whether the example matched the shape of the problem I was solving.
10. **Explaining code.** When I asked about Carpool’s database documentation, AI pointed me to the Prisma schema for fields and relationships and to the configuration for the connection variable names. It helped me find where to look. I’d still use the actual schema and configuration to settle anything the explanation got wrong.
11. **Writing code.** I used AI on the effort-report generator. The task was to turn issue data into a workbook using a parser we already had. That gave me a working starting point quickly, but a successful run didn’t prove it had pulled data from every board. The output itself still needed to be checked.
12. **Documenting code.** For the database handoff I asked the agent to find the variables and “turn it into a prompt that I can give to Sam.” It made the handoff more concrete by pointing to the code and the variable names, without putting credentials in the draft. I kept it as a draft rather than having it replace the shared docs.
13. **Quality assurance.** I used AI to review Carpool changes and checks. One representative request was to verify whether the exact commit had passed CI and whether the branch still matched the version of main it had been tested against. This caught a distinction I cared about: a green result can belong to an earlier version. I still wanted the actual run as evidence.
14. **Other uses.** I used ChatGPT to help straighten out overlapping effort logs. I supplied the split of one coding hour for the Profile work and three for the redesign, then asked it to record the split. That took bookkeeping off my plate. It couldn’t reconstruct a reliable time split without my input.

## III. Impact on learning and understanding

Knowing some TypeScript made it easier to see what AI had missed and to give it a better next prompt. The same was true for design. If I could point to which components overlapped or why a workflow felt wrong, I could ask for a specific change. If I didn’t know what I was looking at, I could accept something that appeared finished without knowing whether it worked. Writing the first version myself was practice in making those judgments.

## IV. Practical applications outside ICS 314

I used ChatGPT for linear algebra too, but I wanted it to ask one question at a time and give me room to answer before helping. A variation with one changed assumption is a better check of my understanding than rereading a worked example that looks familiar. That use is different from asking an agent to implement a feature, but in both cases I want a way to check the result without taking its word for it.

## V. Challenges and opportunities

The redesign showed me how much time review can take. It wasn’t always one big error. It was a string of small design choices that still needed someone to notice and explain them. The effort workbook taught me a similar lesson: the export could run successfully even if it skipped board data it couldn’t read. Next time I’d ask the agent to show both what it verified and what it couldn’t check.

## VI. Traditional and AI-assisted learning

Class gave me a sequence of exercises and a reason to try the same skill without help. AI was useful when I wanted an example at the exact point where I got stuck. I’d use both by trying the problem first, getting a small hint if I need it, and coming back to a fresh version afterward. On project work, a first draft matters more, but I still need to understand enough to review it.

## VII. Future considerations

I’d like future courses to make that distinction explicit. For a learning exercise, ask me to explain a step or solve a variation after the assistance is gone. For a team project, ask me to explain one AI suggestion I changed or rejected and show how I checked it. Those would both tell you something the generated output alone can’t.

## VIII. Conclusion

I’d keep using AI in software engineering. When I’m learning, I want it to leave me a step I can try. When I’m building, I want it to leave me a result I can check. Either way, understanding the code myself makes the tool more useful, because I can tell it what to fix and judge whether the next version actually fixes it.

**ai help:** ChatGPT helped draft and organize this essay from my notes and our conversations and checked it against the course instructions.
