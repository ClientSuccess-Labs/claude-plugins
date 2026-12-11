---
name: weekly-briefing
description: "This skill should be used when the user asks for their \"weekly briefing\", \"Monday briefing\", \"what should I focus on this week\", \"what's at risk\", \"who should I call this week\", \"portfolio review\", or any recurring executive summary of customer health and retention risk. It catches problems early on accounts that have not decided to leave and recommends where the user's personal involvement changes the outcome.\n"
metadata:
  version: "0.1.0"
---

# Weekly briefing

Produce a focused executive briefing of at most 900 words. The goal is to catch
problems early on accounts still in play, react fast to new issues, and give
the user a first-week window on accounts that just turned seriously negative.

Read `${CLAUDE_PLUGIN_ROOT}/reference/clientsuccess-data-rules.md` before
pulling any data, and `${CLAUDE_PLUGIN_ROOT}/reference/judgment.md` before
deciding what matters. Use the Briefing Profile for segments, cadence, the
healthy definition and the ARR rule. If no profile exists, run the `setup`
skill first.

Always use live data. Never treat an earlier conversation as evidence of
current conditions.

## Gather — cheap and broad first

Start with the portfolio summary, the renewal search and the customer list.
Pull per-account detail only for a shortlist of roughly 10 to 15 accounts. If a
full-portfolio pull would be large, say so and offer a lighter option first.

**Reactive, last 14 days:**

- ClientSuccess notes, and `cs_query` for what to focus on this week
- NPS detractors
- Support conversations mentioning cancel, contract, renewal, bug, broken,
  frustrated, or sync — if a support tool is connected
- Missed go-lives and overdue milestones — if an onboarding tool is connected.
  Read `${CLAUDE_PLUGIN_ROOT}/reference/onboarding-tools.md` first
- CSM outreach unanswered for more than 14 days
- Late invoices mentioned in notes

**Team engagements, 14 days back to 21 days ahead:**

- ClientSuccess engagements across all accounts (future-dated ones are booked
  meetings), plus the user's own calendar. Needed for the meetings list and
  for the team coordination check in `judgment.md`.

**Proactive, next 30 to 180 days:**

- Week-over-week usage drops on accounts that look healthy — if product
  analytics is connected
- Strategic or key accounts with no executive contact past cadence
- Single-threaded accounts, or a champion who has left
- New leadership on the customer side
- Renewals in 60 to 180 days with auto-renew off
- Onboarding slipping
- Expansion and advocacy candidates

## Write

Lay everything out top to bottom, one labelled item per line. Avoid wide tables.

**1. Bottom line** — 3 to 5 lines.

**This week's customer meetings** — the user's and their team's, each with who
from our side is in it and a short prep note.

**2. Act now** — accounts with a new issue needing action this week. One line
each: Account / ARR / CSM (or Enablement Manager) / Renewal / What happened and
when / Who should act.

**3. Get ahead** — accounts showing early signals before they become problems,
plus one or two positive opportunities. Same format, with the signal and why it
matters.

Sections 2 and 3 together are the radar: 10 accounts, ranked, each marked New,
Up, Down or Same against last week. Never include accounts that have decided to
leave.

**4. Call these this week** — 3 to 5 accounts from the radar where a
conversation with the user changes the outcome. For each: Priority / Contact
with name and title / Why now / Why them / Goal of the call / Two talking
points / What to check with the CSM first.

- Include at least one positive call when the data justifies it.
- Run the team coordination check in `judgment.md` on each account. If a
  teammate has a meeting booked, recommend joining it or passing points through
  them instead of separate outreach, and include the coordination line.
- Skip contacts the user emailed or met in the last 14 days, unless a follow-up
  is clearly needed. Ignore vendor email from the same company domain.
- If outreach drafting was approved during setup, draft an email to each
  contact asking for a short call, using the `exec-outreach` skill. Save them
  as drafts only. List the drafts at the end.

**5. Moved to severe risk this week** — every account whose Pulse changed to
Severe Risk in the last 7 days. One line each: Account / ARR / CSM (or
Enablement Manager) / Date changed / What they said, as a short quote or
summary / Whether anyone has called since the change / Next team meeting booked
/ Suggested action.

A call counts only if it is a Call or Meeting note dated **after** the change,
or a calendar event with that company. The meeting that caused the change does
not count. If there has been no call and the customer might accept one,
recommend the user calls, and draft it with a smooth-exit-and-listen framing.

Flag any decision that is waiting on the user — for example a CSM asking about
commercial options.

**6. Already leaving** — one line total, listing account names and ARR. No
detail.

**7. CSM follow-ups** — at most 5, kept clearly separate from the user's own
actions.

**8. What changed since last week** — compare against the most recent saved
briefing. If there is none, say there is no baseline yet.

Leave out a standalone renewals list. Renewals belong in sections 2 or 3 only
when they are at risk.

## Before you start: check for a briefing page

If the user has a briefing page, read its open actions and their notes first.
What they wrote there is the latest truth — more current than any system. If a
note says they already spoke to someone, do not recommend that call again.

## Close

State how many accounts were evaluated and name any coverage gaps. End with the
single most important next action.

Then record it:

- **If the user has a briefing page**, write this week into it using the
  `briefing-page` skill. Write data into the page's database; never rebuild the
  page to add a week.
- **If they do not have one**, save the briefing to the Project as
  `weekly-briefings/YYYY-MM-DD.md` so next week has a baseline, and offer once
  to build them a page. Describe what it adds — it persists, they can tick
  actions off as they go, and they can share it with their team — and build it
  only if they say yes.
