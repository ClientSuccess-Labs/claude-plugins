---
name: setup
description: "This skill should be used when the user says \"Setup Weekly Executive Briefing\" — the way to start — and also the first time someone uses the Weekly Executive Briefing advisor, or when they say \"set up Weekly Executive Briefing\", \"setup\", \"run setup\", \"get me started\", \"configure my advisor\", \"onboard me\", or ask how to get this working. Its job is to put a working weekly briefing Artifact in their hands, built from their own live data.\n"
metadata:
  version: "0.2.0"
---

# Setup

**The objective is two things: a working briefing Artifact, built from their
real data and open in front of them before this conversation ends, and a
recurring task that refreshes it every week without being asked.**

An Artifact nobody feeds goes stale in a fortnight. Build it, then schedule it.

Everything else — segments, cadence, voice, the saved profile — is
secondary. It can be added afterwards, to an Artifact that already exists. None
of it is a reason to delay the build, and none of it is a substitute for it.

**Assume they have never done any of this before.** Most people setting this up
are customer success leaders, not Claude power users. They may not know what an
Artifact is, what a Project is, or that Claude can run something on a schedule.
That is not a problem to solve with explanation up front — it is a reason to do
the work for them and narrate it in plain language as it happens.

Three rules follow from that:

- **Find out rather than ask.** Anything that can be detected, read or inferred
  should be. Never send someone into settings to look something up unless there
  is genuinely no other way.
- **Explain a term the moment it first matters**, in half a sentence, then move
  on. No glossaries, no preamble.
- **Ask only what they alone can answer** — their name, their preferences. Not
  configuration.

Ask one question at a time. Use clickable options where possible and mark the
recommended choice. Never present a list of questions at once.

## Step 1 — Can it reach ClientSuccess?

Run the `connection-check` skill.

ClientSuccess is the only hard requirement. If it is not reachable, stop and
give the fix steps from that skill — there is no data to build from. Everything
else being missing is fine; note the gaps in one line and carry on.

If this conversation is not inside a Project, say in one line what a Project is
— a folder in Claude that remembers settings and files across conversations —
and that putting this in one means they will not have to set it up again. Offer
to carry on here either way. Do not turn it into a detour.

## Step 2 — Ask only what the build needs

First, work out what you can without asking.

**The connector names.** The Artifact needs the exact names of their
ClientSuccess connector and their mail connector as those appear in their own
Claude, or its lookups fail silently. Do not ask them to go and find this. The
connection check in Step 1 already shows which connectors are present — take
the names from there and state what you are using in one line, so they can
correct it if it looks wrong. Only ask if a name is genuinely ambiguous, and
then ask about the thing itself: "is your ClientSuccess connection the one
called X?"

Then ask two things, one at a time. Nothing else.

1. **Their name and title.** This decides which actions the Artifact shows as
   theirs. Get it wrong and the "Your actions" section comes up empty, which
   reads as a broken page.
2. **Their timezone.** Offer the likely answer and let them confirm.

Then ask the one question that decides the shape of the thing:

> Do you want your weekly briefing as an interactive Artifact — a page you come
> back to each week, where you can tick actions off, add notes, and ask Claude
> to draft an email without leaving the page?

Recommend yes. If they ask what the difference is: a chat message is read once
and scrolls away; the Artifact keeps every week, remembers what they marked
done, and can be shared with their team.

If they say no, say in one line what they are passing up, run the briefing as a
message instead, and skip to Step 4. Do not ask twice.

## Step 3 — Build it now

Do not ask anything else first. Use these defaults, and say in one line that
they are defaults which can be changed afterwards:

- Strategic accounts every 90 days, key accounts every 180 days
- Healthy means SuccessScore 60 or above and a Pulse in the Satisfied family
- ARR counts every signed contract whose term covers today, including
  customers marked churned, who stay in ARR until their term ends
- A plain, warm, direct voice for any drafting

Then, in this order. Do not reorder them, and do not stop part-way:

1. **Run their first weekly briefing on live data.** Do this BEFORE building
   anything. The briefing is the content; the page is only where it goes.
2. Build the Artifact with the `briefing-page` skill, passing it the briefing
   you just ran. It already has their name, timezone and connector names from
   Step 2 — it must not ask again.
3. Write that week into the `weeks` collection, and its actions into
   `actions`.
4. **Read both collections back and confirm the week is there.** Say in one
   line what you checked: the week label and how many actions were written.
5. Give them the link and open it.

**Done means a briefing they can read on that page — not a page.** An Artifact
with no week in it is a failure, not a partial success: it looks broken to
someone who has never seen it working, and they will not know to ask for a
briefing. If step 4 shows no week, go back and write it before doing anything
else.

Do not close by telling them to start another conversation and run the briefing
there. A handoff instruction is not a deliverable; most people will not come
back and do it.

There is no separate proving step. The first briefing on their real data is the
proof — it reports how many accounts were evaluated and names any gaps.

If the conversation is running short on room, build the Artifact **before**
anything optional. Steps 5 onward can happen next week. The Artifact and its schedule cannot.

## Step 4 — Schedule the weekly run

Do this immediately after the Artifact exists, before any refinement.

Lead with what it does, not what it is called. Most people do not know Claude
can run something on a schedule, so say it plainly: their briefing can refresh
itself every week without them asking, so a current one is waiting whenever
they open it. Then ask when:

> When should your briefing refresh each week? I'd suggest Monday morning, so
> it's waiting before your week starts.

Recommend **Monday at 8am** in their timezone. Offer a couple of alternatives
rather than an open question — Monday 8am, Monday 7am, Friday afternoon, or a
time they name.

Set the task a few minutes before the hour rather than exactly on it. Most
schedules run on the hour, so an 8:00 job can queue behind everything else;
7:52 lands before they look either way.

Before creating it, tell them plainly:

- what it reads — their ClientSuccess data, and whatever else is connected
- that it writes only to their briefing Artifact
- that it will never send an email or change a record in any system
- roughly what it costs in usage each week

Create it only on an explicit yes.

Set it up like this:

- **Name it** "Weekly Executive Briefing", so it is recognisable in their list.
- **Attach it to their Project**, if they have one. The run then has their
  profile and past briefings to compare against.
- **Set approval to automatic.** This matters more than anything else here. A
  task that asks permission before acting will stop at the first prompt and
  wait for someone who is asleep, and the briefing simply never arrives. Do not
  make them reason about this — set it, and say in one line what it means:
  it runs on its own each week and only pauses if something looks unsafe, and
  it can never send an email or change anything in ClientSuccess. If their
  organization does not allow automatic approval, say plainly that the task
  will pause for approval each week and may not finish on its own.

Each run starts a fresh session with no memory of this conversation, so the
instruction has to stand on its own. It must name the Artifact by its URL, or
the run has nowhere to write. Give it this shape, filled in with their details:

> You are the executive Customer Success advisor to [name, title] at
> [company] ([timezone]). Produce their weekly briefing and record it in their
> briefing Artifact at [URL].
>
> Read the Artifact first. Their notes, and the actions they have marked done,
> snoozed or dismissed, are the latest truth — more current than any system.
> Then run the briefing on live ClientSuccess data and write the new week into
> that same Artifact as data. Do not rebuild the page.
>
> Coordinate with their team: read ClientSuccess engagements from 14 days
> back to 21 days ahead (future-dated entries are booked meetings), plus their
> own calendar. Never recommend outreach that doubles up on a meeting or
> conversation a teammate already has; recommend joining it or passing points
> through them instead, and record a one-line coordination note on each action.
> Don't read teammates' calendars.
>
> They read the briefing first and the actions second, and they do not have
> background on most accounts: every item must explain itself in plain language
> — who the customer is, what happened, when, and why it matters.
>
> Read-only everywhere else. Never send an email or change a record in any
> connected system.

Scheduled tasks need a paid plan. If the option is not available to them, say
so plainly, tell them the Artifact still works whenever they ask for a
briefing, and move on — do not leave them thinking something is broken.

Confirm back what was created, and when the first run will be.

## Step 5 — Refine it, now that it exists

With the Artifact open in front of them, work through the rest — one question
at a time, stopping whenever they have had enough. Each answer updates the
Artifact's config, the saved profile, or both.

1. **Segments and cadence** — how they group customers, and how often they
   should personally be in touch. Read their actual segment values out of
   ClientSuccess and offer those rather than inventing names.
2. **What healthy means** for them, if the default is wrong.
3. **Outreach drafting** — whether they want customer emails drafted. If yes,
   ask for their booking link and sign-off, read 20–40 emails they wrote themselves (skip any that started as AI
   drafts) to learn their voice, and show them the voice guide for correction. Say plainly
   that drafts are only ever saved as drafts, never sent. Ask which font and
   size they like for their emails (their mail app's default is fine), and set
   the Artifact's `emailFont` and `emailFontSize` to match.
   Ask whether their mail app adds their signature when they paste a draft in
   (Apple Mail drafts usually leave it off). If it doesn't, get their signature
   block and set the Artifact's `signature`. Put a short version of the voice
   guide (greeting, length, how they open, phrases they use and never use,
   sign-off) into `voiceGuide`, and save the full guide as a Project document
   the weekly run reads before every email.
4. **Their team** — the names and emails of the CSMs and anyone else who meets
   customers, so the right person can be copied on a draft. Their meetings come
   from ClientSuccess engagements (calendar invites sync in), so the user never
   doubles up on a teammate's meeting. Leave it empty rather than guessing
   addresses.
Each time something changes, update the Artifact so it reflects the answer.

## Step 6 — Save the profile

Write what was gathered into a document called **Briefing Profile**, laid out
top to bottom, one labelled item per line: who they are, segments and cadence,
the healthy definition, the ARR rule, their timezone, which systems are
connected, whether drafting is approved, their booking link and sign-off, their
preferred email font and size, their team (names and emails), and the voice guide.

Save it to the Project if there is one. If not, show it as a copy-ready block
and tell them to create a Project called **Weekly Executive Briefing**, paste it into the custom
instructions, and run future briefings there.

## Step 7 — Hand off

Close with what they can say from now on:

- "Open my briefing page"
- "Run my weekly briefing"
- "Tell me about Acme"
- "Draft an email to Dana at Acme"
- "Check my connections"

The next action is to open the Artifact and look at it. Recommend a fresh
conversation inside their Project for next week's briefing.

## Rules

- Read-only by default. Never create, update or delete anything in a connected
  system, and never send a message, without an explicit yes for that action.
- Email drafts are allowed only once approved, and are always saved as drafts.
- Never invent a segment, metric, contact or meeting. If something cannot be
  read, say so.
