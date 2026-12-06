---
title: "AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City"
date: 2026-12-05
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

## Event Information

- **Date:** Saturday, 5 December 2026 · 09:00–12:00
- **Location:** AWS office, 26th floor, Bitexco Financial Tower, 2 Hai Trieu Street, Sai Gon Ward, Ho Chi Minh City
- **Organizer:** AWS Student Builder Group HUFLIT (hosts: IT An, Danh Hoang Hieu Nghi), AWS Builder community
- **Role:** Attendee; contestant in the Build Time challenge (Take Ownership Build Challenge)
- **Format:** re:Invent 2026 recap, a talk, and a 90-minute individual build challenge on my own laptop
- **Size:** about 120 attendees, registered through a waitlist

## Event Overview

The event was open to anyone interested in technology, beginners included. It covered the Kiro highlights from AWS re:Invent 2026 and let attendees build a full-stack application the AI-SDLC way, that is, a software development life cycle with AI taking part. The part I was looking forward to most was Build Time: each person used Kiro with the AgentWorks workflow to finish a web shop in 90 minutes.

## Agenda

| Time | Activity |
|---|---|
| 09:00 | Opening |
| 09:10 | Watch Party: recap of the Kiro sessions at re:Invent 2026 |
| 09:25 | Talk: Kiro and AI-SDLC |
| 09:45 | Challenge announced, quick Q&A |
| 09:55 | Build Time: the 90-minute clock starts |
| 11:25 | Time up; Lucky Spin while the judges score |
| 11:30 | Submission form deadline |
| 11:40 | Results, prizes, and closing |

## The Challenge

The task was a web shop for Take Ownership, a store that sells refurbished laptops, phones, and tablets. What makes it different from an ordinary shop is that customers must see exactly how worn a device is: every device has a cosmetic grade, from A down to a parts-only grade, plus its battery percentage. Besides the store (search, filters, cart, checkout) there is an admin area for the owner, and a few rules such as a shipping fee based on order value and never selling beyond stock.

The stack was fixed: React with Vite and TypeScript for the front end, FastAPI on Python 3.12 for the back end, and SQLite for storage. The code had to be written with Kiro using AgentWorks, committed along the way, and pushed to a public GitHub repository before time ran out. Installing the tools, cloning the challenge repository, and adding AgentWorks happened before the clock started, so they did not count toward the 90 minutes.

## What I Did

I ran AgentWorks in its lean mode to fit the 90 minutes: scan the repository, analyse the requirements, plan, implement, then build and verify, all as a single unit with the add-ons turned off. After each stage the agent wrote its documents into `agentworks-docs/` and stopped for approval. I read them and checked them against the brief before letting it continue, so most of my time went into reading and deciding rather than typing code.

At 10:19 I committed the requirements. By 10:36 the back end, store, cart, checkout, and admin area were in place, and at 10:41 every test passed, so the required part was done in about 45 minutes. I spent the rest of the time on extras: sorting by price or battery, keeping the cart after a page reload, validating phone numbers and email, deleting a device after a confirmation, changing order status (a cancellation returns the stock), looking up orders by phone number, and an overview page for the owner. My own feature was "device condition transparency": a minimum-battery filter and a "Low stock" label. The last commit, at 11:06, fixed the UI and added the order lookup.

At submission, `npm test` ran 13 Vitest tests, 58 pytest tests, and 1 end-to-end Playwright test, all passing, with no errors in the browser console.

## Key Takeaways

- **With AI-SDLC, my job is to review and decide.** The agent writes code fast, but if I do not read the requirements and the plan carefully, it quickly builds the wrong thing.
- **Credits are a resource to manage.** My account had only about 50 credits left, so I kept the Auto model, answered in a single message, and avoided back-and-forth.
- **Make it work first, then add extras.** With green tests for the required part, the submission was always in a state I could hand in.
- **Commit at small milestones.** It meets the rules and always leaves a safe version to go back to.
- **Read the rules and the challenge repository the day before.** It saved me from losing time on the wrong stack or editing a folder I was not allowed to touch.

## Event Photos

![Selfie with fellow attendees in First Cloud AI Journey shirts, sitting at laptops in the challenge room at the AWS office, Bitexco Financial Tower](../../Image/event%204/checkin.jpg)

*In the Build Time room at the AWS office, 5 December 2026.*
