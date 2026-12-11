---
name: briefing-page
description: "This skill should be used when the user wants their weekly briefing as a page they can come back to rather than text in a chat — for example \"build my briefing page\", \"make this an artifact\", \"where's my dashboard\", \"I want to track these actions\", \"can I share this with my team\" — and whenever a weekly briefing needs to be written into an existing briefing page. It builds the page once and then writes each week into it as data.\n"
metadata:
  version: "0.1.0"
---

# Briefing page

Give the user a living page instead of a chat message: weekly tabs, a
scorecard, the actions they owe, and somewhere to record what they did. Built
once, then fed each week.

Read `${CLAUDE_PLUGIN_ROOT}/skills/briefing-page/references/page-spec.md`
before building or updating it, and build from
`${CLAUDE_PLUGIN_ROOT}/skills/briefing-page/references/page-template.html`.

The template is a working page, not a sketch. Publish it with its `CONFIG`
block filled in from the user's profile. Do not write a page from scratch and
do not redesign it — everything below the CONFIG block is already built and
tested, and rewriting it loses the snooze, carry-forward, update threads and
account lookups.

## Decide which job this is

**A page exists and a new briefing has been produced** — write the week into
the page's database. Do **not** rebuild or republish the page. Rebuilding costs
far more and risks discarding notes and completed actions the user has added.

**No page exists yet** — build it.

Before building, check whether they already have one, because a second page
splits their history in two. But be strict about what counts, and never let
this check become a reason to finish without a page.

A page counts as theirs only if it is actually one of these: it holds `weeks`
and `actions` collections and was built from this template. A title that merely
sounds like a briefing is not enough — people name artifacts all sorts of
things, and skipping the build because of a name is how someone ends up with
nothing.

When something plausible turns up, name it and ask rather than adopting it
silently: "It looks like you already have one — is this the page you want me to
keep updating, or would you like a fresh one?" If they say it is not the right
one, or they are unsure, build a new one. Two pages are a nuisance they can
delete; no page is a failed setup.

## Building it, the first time

1. Confirm the user wants it — unless `setup` is already running, which asks
   this itself. Never ask twice. Call it an interactive Artifact, not just a
   page — that is the word they will recognise. In one line, what it gives
   them that a chat message does not: it keeps every week, it remembers what
   they ticked off and wrote, and they can share it with their team.
2. **Get the connector display names right.** Take them from the connection
   check if one has already run, or from `setup` if it is running — only ask
   if neither has them. They are what their ClientSuccess connector and their
   mail connector are called in their own Claude, under Customize then
   Connectors. These go into `CONFIG.csServer` and
   `CONFIG.mailServer` and into the `mcp` capability declaration, and they must
   match exactly. A wrong name fails silently at runtime. If they have no mail
   connector, leave it out rather than guessing.
3. **Run a weekly briefing before building anything.** The page is born with
   that week in it or it is not finished. A page with no week looks broken to
   someone who has never seen it working. If `setup` already ran one, use that
   — do not run it twice.
4. Build with whatever else is known. `voiceGuide`, `bookingLink`,
   `introTemplate` and `teamEmails` all have working fallbacks when empty, so a
   missing answer is never a reason to delay the build — fill them in later and
   update the Artifact then. The fields that must be right at build time are
   `ownerName`, `ownerFirstName`, `csServer` and `mailServer`.
5. Copy the template, fill in every `CONFIG` field from the profile, and set
   the `<title>` tag to match `CONFIG.title` — the artifact takes its name
   from that tag, not from the title given at publish. Then publish it with
   the capabilities the specification lists.
6. Write the first week into `weeks`, and its actions into `actions`.
7. **Verify before you hand it over.** Read both collections back. If `weeks`
   is empty, the build is not done — write the week and check again. Say in one
   line what you confirmed: the week label and the number of actions.
8. Give the user the link and tell them, briefly: it is private until they
   share it, their notes save as they type, and it fills up week by week.

## Feeding it each week

After a weekly briefing is produced:

1. Write the week's document into `weeks`, keyed by that Monday's date.
2. Write each recommended action into `actions`.
3. Leave every existing action alone. Actions the user marked done stay done,
   and notes they wrote are theirs — never overwrite a `note` field.
4. Carry open actions from previous weeks forward rather than recreating them.
   An action that is still open does not need a duplicate.
5. Tell the user the page is updated and what changed, in one or two lines.

## Reading it back

The user's own notes and completed actions are the best evidence of what
actually happened. Before writing a new week:

- Read the open actions and see which ones the user marked done, dismissed or
  snoozed. A snoozed action is not a dropped one — leave it alone until its
  date passes.
- Read their update threads. If an update says they spoke to someone, treat
  that as contact having happened, and do not recommend the same call again.
- Suggest, never auto-complete, an action that looks finished: set
  `suggestDone` with the `evidence` that prompted it, and let the user confirm.

## Scheduling it

The recurring weekly run is set up by the `setup` skill, which covers the
naming, the Project it attaches to, the approval mode it needs to run
unattended, and the exact instruction the task carries. Follow that rather than
arranging it here, so there is one description of it and not two.

If the Artifact is built outside setup and has no weekly run yet, say so and
offer to set one up — then use the `setup` skill's Step 4 to do it.

## Rules

- Never rebuild the page to add a week. Write data.
- Never put internal scores or risk ratings into anything the page would show
  in a customer-facing draft.
- The page must render correctly against an empty database.
- If the user shares the page with their team at Viewer level, those people
  can read but not tick actions. Mention it if they ask about sharing.
