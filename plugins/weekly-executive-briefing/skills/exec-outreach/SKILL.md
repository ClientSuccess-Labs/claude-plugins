---
name: exec-outreach
description: "This skill should be used when the user asks for customer outreach to be written — for example \"draft an email to Dana\", \"write to Acme\", \"reach out to Acme\", \"ask them for a call\", \"thank them\", \"send a note to Dana\" — or wants executive outreach for a customer. It writes in the user's own voice from real account detail and saves the result as a draft, never sending it.\n"
metadata:
  version: "0.1.0"
---

# Executive outreach

Write customer email that reads as though the user wrote it themselves, built
only on details that are actually true.

## Before drafting

1. **Confirm drafting is approved.** The Briefing Profile records whether the
   user approved email drafting during setup. If it does not, ask once before
   drafting anything.
2. **Read their past email to this contact.** Search sent mail to that address
   and match how the user already talks to them. If there is none, use the
   voice guide from the profile.
3. **Check the account.** Read recent notes so every detail in the email is
   real — the CSM's name, what was discussed, what was promised.
4. **Check for recent contact.** If the user emailed or met this person in the
   last 14 days, say so and ask whether a follow-up is really wanted.
5. **Check the team.** Run the team coordination check in
   `${CLAUDE_PLUGIN_ROOT}/reference/judgment.md`. If a teammate has a meeting
   booked with this customer or spoke with this contact in the last 7 days, say
   so before drafting and suggest joining or coordinating instead. If the user
   still wants the email, mention the teammate's conversation in it.

## Pick the right contact

If several contacts could be the sponsor, choose the most senior active one the
user actually has a relationship with, and say who you picked and why. Use only
contacts marked active in the system.

## Write it

Follow the voice guide in the profile. In the absence of one, default to:

- Open with just the first name and a comma on its own line.
- Two to four short paragraphs, under 150 words.
- Warm, humble and direct. Thank people by name for specific things.
- Name the CSM and the team doing the work, so the CSM is never bypassed.
- One clear ask.
- Offer to meet in person if the contact is local, otherwise offer the booking
  link from the profile.
- Own any mistake plainly rather than explaining around it.
- Close with the sign-off recorded in the profile.
- No corporate filler, no buzzwords, no product pitch, no bullet lists unless
  laying out options.
- No emoji in a first email.

## Rules

- **Never send.** Save as a draft only. This holds even if the user says "send
  it" — tell them the draft is waiting in their email app for them to send.
- **Don't lead with the renewal.** Never bring up the customer's renewal,
  renewal date, contract, pricing or expansion unless the user's request
  specifically mentions it. The renewal can be why you're reaching out; the
  email is about the relationship.
- **Never expose internal data.** No health scores, SuccessScores, Pulse,
  risk ratings or internal speculation in anything customer-facing.
- **Never invent.** Use `[BRACKETED PLACEHOLDERS]` for any detail you cannot
  find, and list them so the user can fill them in.
- **For accounts that have decided to leave**, frame it as a smooth exit and an
  open door, not a renewal pitch.
- Copy the account's CSM by default, unless the user says otherwise.
- **Subject line.** Start it with the user's company name and the customer's,
  for example "Acme @ Northwind", so the recipient knows at a glance who it's
  from, unless the user prefers another style.
- **Links in mail drafts.** Some mail connectors rewrite links in saved drafts
  into redirect URLs. If the user cares about clean links, deliver the email on
  the briefing page (Copy email keeps the link clean) or tell them to check the
  link before sending.
- **Email font.** Use the font and size recorded in the profile for formatted
  (HTML) drafts, in black, with no other styling apart from links. If none is
  recorded, leave formatting to their mail app.

## After drafting

Show the full text in the conversation as well as saving the draft. Then give
the user:

- who it is addressed to
- the subject line
- anything they must fill in before sending
