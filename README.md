# Checkout

A Claude skill system that turns each day into one honest, dated record of your own life, then reads those records back at the week and the month to tell you the truth about where your time and energy actually went. It's meant to be advocacy, not just another productivity manager to keep up with.

Most tools log what you did. A log is worthless in a week. This **weeds instead of logs**: it keeps only decisions and their reasoning, open loops, and one honest thing worth learning, and cuts everything else. Over time the files become a corpus any future session can search, so you stop re-explaining your own life to your own tools.

Two skills:

- **`checkout`** is the ritual. Daily, it pulls what actually happened from wherever you work, asks you three questions no tool can answer, weeds it into one dated file, and refreshes a living open-loops list. Weekly, it looks across the days for the patterns a single day can't show. Monthly, it climbs one altitude higher and measures the month against what you said actually matters.
- **`onboarding`** sets it up once, in a real conversation. It builds the Drive structure, interviews you, seeds the open-loops list with what's already hanging in your life (owed, owing, aging), and shapes the checkout around your answers.

## The design: fixed skeleton, personal everything else

Two rules, and they pull in opposite directions on purpose.

**The skeleton never changes.** Every install gets the same five Drive folders with the same names and the same dated, append-only file conventions. That rigidity is what makes the corpus queryable, portable, and comparable across months. It is the part that has to stay boring.

**Everything inside it is yours.** The system makes no assumptions about your life. It doesn't assume you run multiple businesses, or one. It doesn't assume you use any particular tool. Onboarding asks what your work is made of and what you work in, and the checkout takes its entire shape from your answers. One job and a calendar? The checkout is a clean, simple read of your day. Five ventures across seven connected tools? It pulls all seven and groups by lane. Same skeleton, completely different checkout.

**The floor is almost nothing.** The only requirement is Google Drive, which holds the corpus. With zero other connectors, checkout still works: it runs on your answers to the human questions plus anything you paste in. Every connector you add makes the auto-pull richer, but the synthesis, not the pull, is the product.

## The part that makes it different

Every checkout tool optimizes output. This one is built to **advocate for you, not just optimize you.**

Onboarding ends with a short interview no productivity tool asks. What are you actually protecting. What does failure cost the people closest to you. What are you chasing, and how will you know you've arrived. Then the two that give the system teeth:

- **What you are willing to pay** to get there, in every currency, not just money. Time, sleep, presence at home, health, other opportunities.
- **What you will not pay, ever.** The line you don't cross even if crossing it would work.

Those answers are stored as named fields. When a weekly rollup sees you spent three weeks of family time and a wrecked sleep pattern chasing a goal, and your own onboarding said family presence is the line, the system puts that in front of you plainly instead of cheering the output. You pre-authorize it to hold your own line. That's the difference between a tool that tracks you and one that looks out for you.

## If you already have a Context Portfolio

If you've filled out a [Context Portfolio](https://contextportfolio.ai), onboarding takes it instead of making you answer the mechanical questions again. Upload the files and it maps your lanes, your tools, your constraints, and your named skill gap straight out of them, then shows you what it inferred for one-tap correction.

It will still run the advocacy interview live, on purpose. The Context Portfolio is built to help AI serve your work, and it's excellent at that: role, projects, tools, communication style. What it doesn't capture is what the work is *for*, what you'll spend to get there, and how you want your body and your family time defended from your own ambition. No imported file carries that, so that part is always done in conversation.

## Install

1. Add both skills to your Claude account (`checkout/` and `onboarding/`).
2. Make sure the Google Drive connector is on. Connect anything else you work in; the system will use whatever it finds.
3. Say **"set me up"** and have the conversation.
4. From then on: **"checkout"** at the end of a day, **"weekly rollup"** to close a week, **"monthly wrap"** to close a month. If who you are shifts, say **"refresh my identity"** and redo just the interview.

## The skeleton

Onboarding creates this once. Same for everyone. Every file is dated and append-only; nothing is ever overwritten, so the newest date is always current.

```
Context/
  Daily/               one YYYY-MM-DD.md per day
  Weekly/              one rollup per week
  Monthly/             one wrap per month
  Loops/               the living open-loops list, dated
  Operating System/    identity.md + dated config files
```

Folders are resolved by name, never by hardcoded ID, so the corpus is portable and survives you reorganizing your Drive.

## Honest scope

This repo is the **write side**: the record and the rollups. A morning check-in that reads the corpus and plans the day forward is the natural companion, and the file structure is designed so one can be built on top without changing anything here.

## What I would improve next

- Retrieval slows as the corpus grows. Next version indexes the dated files so a monthly, or an eventual yearly, can query across the whole span without reading every file.
- The `price` and `line` fields are checked at the weekly and monthly altitude. They should also be able to interrupt a single daily checkout when one day obviously crosses a stated line, instead of waiting for the pattern to accumulate.
- Manual-source tools (anything without a connector) come in through a guided paste step today. Structured importers for the most common ones would cut that friction.

## Privacy

Your context lives entirely in your own Google Drive. This repo ships empty scaffolding and the logic that fills it. It contains none of my data and collects none of yours.
