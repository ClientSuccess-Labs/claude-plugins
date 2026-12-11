# Briefing page specification

`page-template.html`, beside this file, is the page. Publish it with the
`CONFIG` block filled in. Do not rewrite the page from scratch — the template
is a working, tested design, and rebuilding it loses the behaviour below.

The page is built **once**. Each week's briefing is then written into its
database as data. The page itself is not republished.

## Capabilities to declare

```
capabilities: {
  db: {},
  user: {},
  sample: {},
  mcp: { servers: [
    { server: "THEIR CS CONNECTOR DISPLAY NAME", tools: ["cs_raw"] },
    { server: "THEIR MAIL CONNECTOR DISPLAY NAME",
      tools: ["create_draft", "search_threads", "get_thread"] }
  ]}
}
```

`server` must be the connector's **display name exactly as it appears in that
person's Claude** — not the name in this plugin. Confirm it during setup; a
wrong name fails at runtime with `server_not_connected`. If they have no mail
connector, leave that entry out entirely rather than guessing; an entry with an
empty `tools` array is refused at publish.

Every capability degrades on its own. The page already handles each one
resolving `null`: without `db` it shows a signed-out message, without `sample`
the Ask Claude buttons disappear, without `mcp` the lookups and draft-saving
disappear while everything else keeps working.

## Two things that must be set by hand

**The page title.** The artifact is named from the `<title>` tag in the HTML,
not from the title passed at publish — the tag always wins. Set that tag to the
same value as `CONFIG.title` before publishing, or every page ends up named
"Weekly Briefing".

**No self-references in CONFIG.** Every value in the CONFIG block is a literal.
A value that reads another CONFIG field throws before the page renders, and the
whole page goes blank. Check the block constructs before publishing.

## Filling CONFIG

Every field comes from the Briefing Profile. The ones that matter most:

- `ownerName` / `ownerFirstName` — decides which actions count as theirs rather
  than a CSM's. Wrong here and the "Your actions" section is empty.
- `ownerEmail` — used to pick their own messages out of a mail thread.
- `teamOwners` — the names in the add-an-action dropdown.
- `teamEmails` — lowercased name to email, used to BCC the account's CSM on a
  draft. Leave it empty rather than guessing addresses.
- `csServer` / `mailServer` — the connector display names, as above.
- `voiceGuide` — how they write, captured during setup.
- `signature` — their signature block, only if their mail app leaves it off pasted drafts (Apple Mail does); otherwise empty.
- `emailFont` / `emailFontSize` — the font and size they prefer for emails,
  asked during setup, used when an email is copied or saved as a draft. Default
  is the system font at 14px.
- `introTemplate` — optional. If they have a form of words they reuse for
  introducing themselves to a new sponsor, put it here and it is followed
  exactly. Leave empty otherwise.

## Database shape

Two collections.

**weeks** — one document per briefing

```
weekOf       "2026-10-26"          the Monday, and the sort key
label        "Week of Oct 26"
runDate      when it was generated
coverage     "142 accounts evaluated · no support connector"
isTest       true only for a trial run
scorecard    [ { label, value, note, trend: "up" | "down" } ]
bottomLine   [ "line", "line" ]
sections     [ { title, hint, items: [ { account, tag, arr, owner,
                 renewal, text } ] } ]
meetings     [ { account, when, title, attendees, arr, owner, host, prep: [ ] } ]
             host = who from the user's side is in the meeting (the user, a CSM, or both).
             Include the team's customer meetings, not just the user's.
execTouches  [ { account, segment, arr, owner, lastTouch, renewal, text } ]
```

`sections[].title` drives the colour of each Radar category. Use these exact
titles where they apply, so the colours mean something: Severe risk, Churn
risk, Recurring issues, Relationship changes, Adoption, Renewals at risk,
Wins, Growth, Already leaving.

**actions** — one document per thing to do, id `weekOf-account-slug`

```
weekOf, account, text, owner, priority ("P1".."P4"), category, why, note
status        "open" | "done" | "dropped"
createdAt, completedAt, droppedAt
snoozedUntil, snoozedAt
suggestDone   true to show "Looks done", with evidence
evidence      what makes it look done
updates       [ { text, at, ask } ]   the person's own notes
coordination  one line: team touchpoints last 14 days and next 21 days (see judgment.md)
claude        { text, at, request, to, drafted }
draft         subject line, once saved to their mail drafts
```

`owner` decides where an action appears. An owner starting with their name is
theirs; anything else is a CSM follow-up.

## What the page already does

Do not rebuild these; they exist in the template.

- Weekly tabs plus an All actions tab, with open counts.
- A scorecard with trend notes.
- Radar categories as collapsible sections, colour-coded by title.
- This week's meetings, each with prep lines.
- Overdue executive touches against their cadence.
- Actions with: tick to complete, snooze for one to three weeks or to next
  month, dismiss, undo, and a "Looks done" suggestion with its evidence.
- Open actions carried forward from earlier weeks onto the newest tab.
- An update thread per action, keeping the last thirty.
- Ask Claude per action, which can look up the account's contacts in the CS
  platform and search their own sent mail, then write a reply or an email in
  their voice and save it as a draft.
- Filters by status and owner, and a form to add an action by hand.
- Read-only handling for viewers who cannot write.

## Writing rules

- Never rebuild the page to add a week. Write a `weeks` document and the
  week's `actions` documents.
- Never overwrite `updates`, `note`, `status` or `snoozedUntil` on an existing
  action. Those are the person's own record.
- An action that is still open does not need recreating next week — it carries
  forward on its own.
- Set `suggestDone` with `evidence` when something looks finished. Never mark
  it done yourself.
- The page must render against an empty database.
