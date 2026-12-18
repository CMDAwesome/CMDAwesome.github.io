---
layout: essay
type: essay
title: "How Many Times Do I Have to Write the Same Test?"
date: 2026-12-03
published: true
labels:
  - Design Patterns
  - Playwright
  - Testing
---

## Checking if a page is there

For Mānoa Carpool, we needed to check that people could open different pages depending on whether they were signed in. That sounds pretty simple. Open Find a Ride, look for the heading, and make sure the page is actually there. Then do it for My Rides, the leaderboard, and a bunch of other pages. At some point the steps start looking so similar that it’s hard to tell which parts of the test are actually different.

I think that’s where design patterns start to make sense. A design pattern is a reusable way to organize code around a problem that keeps coming up. You still have to decide what belongs where. For us, the question was whether the test needed to know how to find everything on a page, or whether the page object could know that for it.

## What does the test need to know?

In our Playwright tests, we use the Page Object Model. The `BasePage` class knows how to go to a page and check whether its heading is visible. It has no idea what that heading should say. `FindRidePage` supplies the `/rides` path and the “Find a Ride” heading. It also knows which fields to fill and which button to click when someone searches for a ride. The test can ask for a search without spelling out all those details again.

The part I like is how this reads in the availability test:

```ts
const target = make(page);
await target.goto();
await target.isDisplayed();
```

Here, `make` is a small function that creates whichever page object we’re checking. The test can do the same steps for the leaderboard as it does for Find a Ride. If the Find a Ride heading changes, the locator belongs to that page object, so that’s where I’d look first.

## Then I tried it on a phone

A page can load on a phone and still be too wide for the screen. When I added mobile checks for an emulated iPhone 15 and Pixel 7, I could keep the same list of pages and add a check for sideways scrolling. The [availability test in the Carpool repo](https://github.com/manoa-carpool/manoa-carpool/blob/1138e5b/tests/availability.spec.ts) shows how the checks fit together. I didn’t need to rewrite how the test gets to each page. I did still need to decide what counted as a mobile problem, and a page fitting the screen doesn’t tell me whether someone can actually find a ride on it. That still needs a test that does the search.

I don’t think I would start every small project by making a base class. If I only had one page to test, I’d probably write the test directly. On Carpool, the repetition made it pretty clear what the pages had in common. Once that part was in one place, it was easier to see what I still needed to test.

## AI assistance

ChatGPT helped with the essay.
