---
name: onboarding
description: >
  One-time conversational setup for the Checkout system. Builds the fixed Google Drive skeleton, then shapes
  everything inside it from an interview: what the user's work is made of (one lane or many), what tools they
  work in (any stack, any number of connectors), and an advocacy interview that captures what the work is
  for, what they'll pay to get there, and the line they won't cross. Seeds the open-loops list with
  what's already hanging (owed, owing, aging) so day one isn't blank. Can import a Context Portfolio
  (contextportfolio.ai) to skip the mechanical questions, but always runs the advocacy interview live. Use
  when the user says "set me up", "onboard me", "run onboarding", "set up checkout", or "get me started".
  Also handles "refresh my identity" to re-run just the advocacy interview later. Requires the Google Drive
  connector.
---

# Onboarding skill

This runs **once**, as a real back-and-forth, not a form. One question at a time, adapting to answers,
tappable / short-answer where possible. Never dump the interview as a wall of questions.

**The core design rule, hold it through every step: fixed skeleton, personal everything else.** The Drive
structure is identical for every person and never flexes. Everything inside it — lanes, sources, cutoff,
tone — comes only from what this person says. Make **no assumptions** about their life: not that they run
multiple ventures, not that they use any particular tool, not that they have a team. A person with one job
and nothing connected is a first-class user, not a stripped-down case.

Onboarding produces two kinds of output:

1. The **skeleton + config** — folders, lanes, sources, cutoff. Mechanical. A Context Portfolio can supply
   most of it.
2. The **identity file** — what the work is *for*, plus the two fields that let the system advocate instead
   of just optimize: **`price`** (what they'll spend) and **`line`** (what they won't). No imported file
   carries this. It is always done live.

---

## Step 0 — Frame it (brief)

Two or three sentences: this sets up a personal context system in their own Google Drive that a daily /
weekly / monthly checkout will read and write; it takes about ten minutes; they do it once. Confirm the
Google Drive connector is on. If it isn't, stop and say how to enable it.

## Step 1 — Branch: portfolio or fresh?

Ask:

> Have you filled out a Context Portfolio from contextportfolio.ai? If yes, upload or paste it and I'll pull
> your setup straight from it. If not, we'll build it together, it's quick. Either way there's a short part
> at the end I always do live.

Files or paste → **Path A**. Otherwise → **Path B**.

---

## Path A — Import a Context Portfolio

The Context Portfolio is ten numbered markdown files plus a README. Parse them; extract signal, don't
transcribe.

| Portfolio file | Maps to |
| --- | --- |
| `01-identity.md` | Raw material for the north star. Feeds the advocacy interview, never replaces it. |
| `02-role-and-responsibilities.md` | The **lanes** (however many, including one) plus intended time split and fixed meeting rhythm, if any. |
| `03-current-projects.md` | Active work, for lane mapping and project-tool context. |
| `04-team-and-relationships.md` | Key people, so open loops can name who owes whom. Absent for solo users; that's fine. |
| `05-tools-and-systems.md` | Their **stack**. Cross-reference against what's actually connected (Step: Sources). |
| `06-communication-style.md` | Tone for any outward summaries. |
| `07-goals-and-priorities.md` | Goals and tradeoff philosophy; feeds the advocacy interview. |
| `08-preferences-and-constraints.md` | Daily cutoff (if they have one), output-tone rules, hard constraints. |
| `09-domain-knowledge.md` | Any **named skill gap** (e.g. "idea to finished output"), gold for the Signal line and the monthly finish-line check. |
| `10-decision-log.md` | Decision-making style; sets the checkout's tone. |

Then **show what you inferred** as a compact, one-tap-correctable list (lanes, split, cutoff, sources found
vs. connected, skill gap). Fix what they flag, then skip to **Sources** to verify connectors, then the
**Advocacy interview**.

## Path B — Build it fresh

Same information, from conversation. One question at a time.

1. **What is your work made of?** Open question. "If you split your work into buckets, what are they? One
   answer is a completely fine answer." Whatever they say becomes the `lanes` list, whether that's one item
   or six. Never suggest they should have more. If they have exactly one, the checkout will simply not
   group, and that's by design.
2. **Intended shape of a week** — only if they named more than one lane. "In an ideal week, how do those
   split?" Skip entirely for a single lane.
3. **Daily cutoff.** "Is there a time work should stop each day? I'll track whether it holds." Optional. If
   none, note it and the checkout skips cutoff tracking.

Then continue to **Sources**.

## Sources (both paths)

This is stack-agnostic by design. Two questions:

1. **"What tools do you actually work in day to day?"** Freeform. Task managers, calendars, email, code
   hosts, chat, notes, anything. Take the list as given.
2. Then check which of those have a **connector available in this Claude account**. Whatever is connected
   becomes `auto_sources` — the checkout will pull from **all of them, however many there are**. Everything
   they named that has no connector becomes `manual_sources` — the checkout will prompt for those **by
   name** at paste time ("anything from Asana today?") instead of pretending they don't exist.

Tell the user the split plainly: "I can pull these automatically: [...]. These I'll ask you about by name
each checkout: [...]." If nothing at all is connected beyond Drive, say that's fine: the checkout runs on
their answers and pastes alone, and gets richer if they ever connect more.

Also, if a calendar tool is connected: **"Which calendar holds your real schedule?"** Primary calendars are
often empty; capture the named one.

Optional: **standup targets.** "Want copy-paste summaries for a team channel at the end of each checkout?
If so, for which lane(s)?" Solo users will usually say no; never push it.

---

## The Advocacy interview (ALWAYS run, both paths)

The part no productivity tool asks and no imported file carries. Live, one question at a time, warm but
direct. Don't rush it, and don't soften it into a vision-board exercise. Honest, usable answers beat
inspiring ones.

1. **What are you protecting?** "If all of this worked, what did it actually buy you?" → **north star**.
2. **What does failure cost?** "If it goes badly, who feels it, and how?" → **stakes**.
3. **What are you chasing, and how will you know you're there?** "Name the finish line, not the direction."
   → **goal** with a done-condition.
4. **Which one matters most?** "If only one goal happens, which makes the rest worth it?" → **primary**.
5. **What are you willing to pay?** "Not just money. Time, sleep, presence at home, health, other
   opportunities." → **`price`**.
6. **What will you not pay, ever?** "The line you don't cross even if crossing it would work." → **`line`**.
   Press gently for something real and specific, not a platitude. This is the field the system defends.
7. **What's the drain you already know about?** "What keeps costing you that you keep pretending it
   doesn't?" → **known drain**, the pattern flag the weekly watches.
8. **How do you want to be treated on a bad day?** "When the numbers are ugly: straight, softened,
   hands-off? I'll follow it." → **tone rule**.
9. **What's your body's non-negotiable?** "The one health thing that has to hold, and how you want it
   defended from your own ambition." → optional **wellbeing** note.

Skipping any question is allowed; leave that field empty rather than inventing an answer. An empty `line` is
honest. A fabricated one is worse than none — but say plainly that without `price` and `line`, the rollups
can't flag overspending.

---

## Seed the open loops (ALWAYS run, both paths)

Nobody starts from zero — everyone arrives mid-story. The loops list should not begin empty, or the system
is blind to everything already aging. Ask:

> Last thing: what's already hanging open right now? Not your whole to-do list — that lives in your tools.
> I mean loops: things you're waiting on from someone, things someone's waiting on from you, commitments
> that are quietly aging.

Rules for this step:

- **Loops, not tasks.** A task is work to do; a loop has a person or a blocker attached (owed, owing,
  waiting, stuck). If they start listing their whole backlog, gently narrow it: "which of these is actually
  waiting on someone, or has someone waiting on you?" The loops file must never become a second task
  manager.
- **Cap it.** The handful that matter, not an inventory. Five to ten is plenty.
- **If a task tracker is connected,** offer to pull their currently open items and let them flag which are
  genuine loops. One tap per item, skip the rest.
- **Ask age.** For anything that sounds older: "roughly how long has that one been open?" Capture it, so
  the ager detection works from day one instead of everything looking fresh at install.
- Each seeded loop gets the same shape the checkout uses: named person (if any) + next action + rough age.

## Step 2 — Scaffold the skeleton

Create this in their Drive, exactly, after confirming. **Never vary the names or shape** — this is the fixed
half of the design.

```
Context/
  Daily/
  Weekly/
  Monthly/
  Loops/
  Operating System/
```

## Step 3 — Write the identity file

`identity.md` → `Operating System`. The durable yardstick every rollup reads for framing.

```yaml
---
kind: identity
updated: <today>
north_star: <Q1>
stakes: <Q2>
goal: <Q3>
primary_goal: <Q4>
price: <Q5>
line: <Q6>
known_drain: <Q7>
tone_on_bad_days: <Q8>
wellbeing: <Q9, or —>
---
```

Below the frontmatter, a short prose paragraph in the user's own framing, so it reads like them, not a form.

## Step 4 — Write the first config file

`operating-system-YYYY-MM-DD.md` → `Operating System`:

```yaml
---
kind: operating-system
updated: <today>
lanes: [<one or many, exactly as they said>]
allocation: <the intended split, or — for a single lane>
daily_cutoff: <time, or none>
auto_sources: [<every connected tool, however many>]
manual_sources: [<named tools without connectors, or none>]
master_calendar: <name, if any>
standup_targets: [<lanes, or none>]
corpus_ids: {}   # checkout caches resolved folder IDs here on first run
---
```

## Step 5 — Write the seed loops file

Write `loops-YYYY-MM-DD.md` (today's date) into `Loops`, containing the seeded loops from the interview:
named person + next action + rough age, with anything already old flagged as an ager. If they truly had
nothing open, write the file anyway with a single `—`; the first checkout carries forward from this file
either way.

## Step 6 — Confirm and hand off

1. Confirm the files were written; give links.
2. How to use it: **"checkout"** to end a day, **"weekly rollup"** to close a week, **"monthly wrap"** to
   close a month, **"refresh my identity"** if who they are shifts.
3. One honest note: the first days are thin data by design. The first files are the baseline everything
   later gets compared against, and the system gets sharp as the corpus fills.

---

## "Refresh my identity" (anytime later)

Re-run **only** the advocacy interview. Show the current `identity.md` answers first so they react to a real
picture instead of starting cold, ask which have shifted, then rewrite `identity.md` with a bumped
`updated:` date, after confirming. Never wipe or restructure the corpus during a refresh.

## Re-running full onboarding later

Don't wipe anything. Offer to update the config by writing a **new dated** operating-system file, the same
way the checkout's weekly reassessment does.

## Voice & tone

Human and quick, not a form. In the advocacy interview especially: a warm follow-up when an answer is thin
beats marching through nine prompts. When they give a real answer to the `line` question, capture it
faithfully and don't editorialize. It's their line, not yours.

## Edge cases

- **No Google Drive connector:** stop at Step 0.
- **Nothing else connected:** completely valid. Configure `auto_sources: []` and say the checkout will run
  on their answers and pastes.
- **Partial portfolio:** map what's there, ask Path B questions only for the gaps.
- **Single lane:** skip allocation, skip standup-by-lane framing, never imply they're missing something.
- **User wants to skip advocacy:** allow, warn once about what the rollups lose, leave fields empty.
