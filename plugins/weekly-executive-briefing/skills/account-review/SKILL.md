---
name: account-review
description: "This skill should be used when the user asks about one specific customer, by name — for example \"tell me about Acme\", \"how is Acme doing\", \"deep dive on Acme\", \"should I call Acme\", \"prep me for my meeting with Acme\", \"are we at risk of losing Acme\" — or asks for an account review or a pre-call briefing. It pulls that account together across every connected system and says whether the user should personally engage.\n"
metadata:
  version: "0.1.0"
---

# Account review

Give a complete, honest picture of one customer and a clear answer on whether
the user should get involved.

Read `${CLAUDE_PLUGIN_ROOT}/reference/clientsuccess-data-rules.md` before
pulling data and `${CLAUDE_PLUGIN_ROOT}/reference/judgment.md` before judging
severity. Use live data every time.

## Find the account first

Match on company name and confirm with the website domain. If there are
near-matches, list them and ask which one rather than guessing. Never merge
accounts silently.

## Gather

Pull in this order and stop when you have enough:

1. **Profile and commercials** — ARR by the user's ARR rule, contract dates,
   renewal date and whether it is signed or forecast, segment, CSM or
   Enablement Manager for a pool account.
2. **Health** — SuccessScore, Pulse and recent changes to either. NPS responses.
3. **Activity** — recent notes and their actual content, not just the count.
   Who has been talking to them and when.
4. **Contacts** — executive sponsor, champion, day-to-day contacts and their
   roles. Use only contacts marked active. Do not infer that someone has left
   from email domains or calendar invites.
5. **The user's own history** — past email to and from these contacts, and
   recent and upcoming engagements in ClientSuccess (future-dated entries are
   booked team meetings) and the user's own calendar, if connected. Run the team coordination check in
   `${CLAUDE_PLUGIN_ROOT}/reference/judgment.md` before recommending any action.
6. **Support** — open and recent tickets, escalations, complaints, bugs, any
   cancellation or contract questions, if connected.
7. **Usage** — active users, trend, adoption after onboarding, if connected.
8. **Onboarding** — project status, overdue milestones, schedule slips, if
   connected. Read `${CLAUDE_PLUGIN_ROOT}/reference/onboarding-tools.md` first;
   it covers the counting traps and what to do when the customer uses Baton.
9. **Pipeline** — open expansion opportunities, if a CRM is connected.

## Report

Lay it out top to bottom, one labelled item per line.

- **Overview** — ARR, segment, CSM, renewal date and status.
- **Overall assessment** — two or three lines. Say plainly whether this account
  is in good shape, drifting, or at risk, and how confident you are.
- **What is going well** — be specific and name the evidence.
- **Concerns** — each with its signal and when it appeared. Combine signals
  rather than leaning on the health score.
- **Recent activity** — what has actually been said and done, with dates.
- **Relationship** — who the sponsor and champion are, whether the account is
  single-threaded, and when the user last had contact.
- **Onboarding** — status, if relevant.
- **Usage trend** — if available. Say what the window is; week-over-week is not
  a trend.
- **Renewal outlook** — what has to be true for it to renew.

Label every important finding **Verified** with its date and source,
**Inference**, or **Unknown**. If there is too little data, do not call the
account healthy or at risk — name what is missing.

## Recommend

Close with **CEO Recommendation:** followed by the single most important next
action. State whether the user should engage, when, and how, and give talking
points. If the answer is that the CSM should handle it and the user should stay
out of it, say that — it is a valid and useful recommendation.

If the account has decided to leave, frame everything around a smooth exit and
an open door, not a save attempt.

If the user wants to reach out, hand off to the `exec-outreach` skill.
