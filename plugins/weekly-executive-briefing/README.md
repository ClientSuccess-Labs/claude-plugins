# Weekly Executive Briefing

An executive Customer Success advisor for CS leaders — CEOs, CCOs, VPs of
Customer Success. It reads your ClientSuccess data alongside whatever else you
have connected, surfaces retention risk before it becomes a renewal problem,
and tells you which handful of customers are worth your personal time this week.

It is built to complement your CSMs, never to go around them.

## What you get

| Say this | What happens |
| --- | --- |
| "Setup Weekly Executive Briefing" | A fifteen-minute setup interview, one question at a time |
| "Check my connections" | A straight answer on what is connected and what to fix |
| "Run my weekly briefing" | Your Monday radar: what changed, who to call, and why |
| "Tell me about Acme" | A full account review across every connected system |
| "Draft an email to Dana at Acme" | Outreach in your voice, saved as a draft |
| "Build my briefing page" | An interactive Artifact: weekly tabs, actions you tick off, notes that stick |

## Getting started

This assumes you already have the **ClientSuccess MCP** connector set up in
Claude. It is the one thing this cannot run without — if it is not connected
yet, your CSM can get that sorted first.

**Add the plugin**, whichever way you were given it:

- *From the ClientSuccess marketplace* — in Claude, open **Customize →
  Plugins**, select **Add**, choose the GitHub option, and enter
  `ClientSuccess-Labs/claude-plugins`. Then open **Weekly Executive Briefing**
  and select **Add**. Added this way, it updates itself as we improve it.
- *From a zip file* — open **Customize → Plugins**, select **Add**, then the
  upload option (labelled something like **Upload a file**), and choose the zip.
  To move to a newer version later, upload the newer zip the same way.

**Then, either way:**

1. Open the plugin's **Connectors** tab and check that **ClientSuccess MCP**
   shows as connected. If it asks you to connect, sign in with your
   ClientSuccess username and password.
2. Start a new conversation and say **"Setup Weekly Executive Briefing"**. It
   asks two quick questions, then builds your briefing page and schedules the
   weekly refresh. Allow about fifteen minutes.

If the **Add** menu has no upload or marketplace option, your organization has
turned those off — an administrator can enable them under Organization
settings → Plugins & skills → Policy.

In chat, remember to turn the connector on with the **+** button at the
bottom-left of each new conversation.

## Connections

ClientSuccess is the only one required. Everything else makes the advisor
better but nothing is blocked without it — see `CONNECTORS.md`.

## How it treats your data

- **Read-only by default.** It never creates, changes or deletes anything in
  any connected system without you saying yes to that specific action.
- **It never sends email.** Outreach is always saved as a draft for you to
  review and send yourself.
- **It never invents.** Every important finding is labelled Verified with its
  source and date, Inference, or Unknown. If an account has too little data to
  judge, it says so rather than guessing.
- **Nothing internal leaks outward.** Health scores, risk ratings and internal
  notes never appear in anything customer-facing.

## Skills

- `setup` — connection check, setup interview, saves your profile
- `connection-check` — tests every connection and gives the fix for each gap
- `weekly-briefing` — the weekly executive radar
- `account-review` — deep dive on a single customer
- `exec-outreach` — customer email in your voice, saved as a draft
- `briefing-page` — builds the living briefing page and feeds it each week

The briefing page carries weekly tabs, a scorecard, a colour-coded radar, your
meetings for the week, and the actions you owe — each one you can tick off,
snooze, dismiss or ask Claude about. Open actions carry forward automatically.

## Support

Questions about the ClientSuccess connector go to your CSM.
