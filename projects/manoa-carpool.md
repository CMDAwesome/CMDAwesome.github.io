---
layout: project
type: project
image: img/manoa-carpool/profile-page.png
title: "Mānoa Carpool"
date: 2026-12-12
published: true
labels:
  - Next.js
  - React
  - TypeScript
  - Playwright
  - GitHub Actions
  - Team Project
summary: "A ride-matching web app for the UH Mānoa community that my four-person team built as our ICS 314 final project."
---

<figure class="figure">
  <a href="../img/manoa-carpool/profile-page.png"><img src="../img/manoa-carpool/profile-page.png" alt="The Mānoa Carpool Profile page for a seeded sample user, showing a driver pass with points and rating, Rider and Driver profile tabs, an avatar picker, and a settings list." class="img-fluid border rounded"></a>
  <figcaption class="figure-caption">The Profile page I built in <a href="https://github.com/manoa-carpool/manoa-carpool/issues/190">issue #190</a>, signed in as a seeded sample account. Screenshot by the Mānoa Carpool team, taken December 10, 2026 from a local build for the <a href="https://manoa-carpool.github.io/">project page</a>. The page was restyled again in the later redesign.</figcaption>
</figure>

## Sharing rides to campus

Getting to UH Mānoa can mean an expensive parking pass or a long bus ride, while many students drive to campus alone from the same neighborhoods. Mānoa Carpool is a web app that helps those students find each other. Everyone signs up with a UH email address. Drivers post where they are going, when they leave, and how many seats are open. Riders search for a ride going their way and request a seat. Drivers earn points for confirmed rides and appear on a leaderboard. Once a seat is accepted, a trip card walks the driver and rider from pickup to drop-off with a pickup code and location sharing that is on only during the ride.

Our team of four built it over three milestones as the final project for ICS 314 in fall 2026: [Aaron Mundanilkunathil](https://github.com/A-Mundanilkunathil), [Donald Sanchez](https://github.com/donaldsanchez11), [Samuel Mattis](https://github.com/smattis96734), and me. The app uses Next.js, React, TypeScript, React-Bootstrap, PostgreSQL with Prisma, and Leaflet maps, and it is deployed on Vercel. Every task was a GitHub issue with its own branch, and we waited for a GitHub Actions check that ran lint, a production build, and Playwright tests to pass before merging a branch.

## My contributions

According to the repository history on December 18, 2026, I wrote 160 of the 267 non-merge commits on `main`. Most of my work fell into four areas:

- **Profile page ([#190](https://github.com/manoa-carpool/manoa-carpool/issues/190)).** The Profile link originally opened the course template's Change Password page. I built a real `/profile` page with a rider pass showing points, rating, rides given and taken, and home area; Rider and Driver tabs for editing your name, home area, and car; and a settings list. I added a server action that lets users edit only their own profile, restyled Change Password to match, and wrote Playwright tests for the page.
- **Phone layouts in CI ([#164](https://github.com/manoa-carpool/manoa-carpool/issues/164)).** Since the app is meant for phones, I added Playwright projects that emulate an iPhone 15 (WebKit) and a Pixel 7 (Chromium). CI runs the page availability tests on both and fails if any page scrolls sideways. These are browser emulations of phone screens, not tests on physical phones. The physical-phone feedback came from the team's separate car test with UH students, which is described on the [project page](https://manoa-carpool.github.io/#community-feedback).
- **Effort tracking ([#182](https://github.com/manoa-carpool/manoa-carpool/issues/182), [#183](https://github.com/manoa-carpool/manoa-carpool/issues/183)).** I wrote a GitHub Actions workflow that keeps an effort tracker issue up to date from our issue logs, and a script that generates the course's effort report spreadsheet and CSV files from the same data instead of copying about 150 issues by hand.
- **UI redesign ([#143](https://github.com/manoa-carpool/manoa-carpool/issues/143), [#229](https://github.com/manoa-carpool/manoa-carpool/issues/229)).** I did an earlier design pass on My Rides, Leaderboard, Profile, and Admin. Near the end of the project, I worked through a clickable prototype of simpler Find a Ride, Offer a Ride, ride, and My Rides flows, then built that redesign into the app, including a tab bar for phones.

I used AI coding tools heavily on this project, especially for the redesign. My essay [What I Still Had to Know After Asking AI]({{ '/essays/what-i-still-had-to-know-after-asking-ai.html' | relative_url }}) describes which tools I used and what I still had to check myself.

## What I learned

The biggest lesson wasn't technical. During the redesign, I could finish a branch and still not move the team forward, because my work depended on what teammates were doing and they needed to know which version to look at. Finishing my part wasn't the same as handing it off. Now I try to say plainly what is ready, what is blocked, and who owns the next step. I also learned that adding more changes to a branch while it is under review makes the handoff harder, because the version people are reviewing keeps moving. I wrote more about this in [A Good Dish Isn't a Whole Meal]({{ '/essays/keep-the-version-that-worked.html' | relative_url }}).

The phone tests taught me to be specific about what a check covers. A passing run tells us that pages don't scroll sideways on two emulated screens. It doesn't tell us that the app works on every phone or that it is easy to use in a car. Effort tracking taught me something similar about estimates: my five-hour estimate for the redesign was for a prototype, and the job grew into a production change. I wrote about that in [The Estimate Was for the Prototype]({{ '/essays/the-estimate-was-for-the-prototype.html' | relative_url }}).

## Learn more

- Project page with the user guide and developer guide: [manoa-carpool.github.io](https://manoa-carpool.github.io/)
- GitHub organization: [github.com/manoa-carpool](https://github.com/manoa-carpool)
- Source code: [manoa-carpool/manoa-carpool](https://github.com/manoa-carpool/manoa-carpool)
