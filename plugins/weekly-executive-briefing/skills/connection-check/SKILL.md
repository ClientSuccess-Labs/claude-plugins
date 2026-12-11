---
name: connection-check
description: "This skill should be used when the user asks to \"check my connections\", \"which tools are connected\", \"is ClientSuccess connected\", \"why can't you see my data\", \"run a connection check\", \"what's missing\", or when any other Weekly Executive Briefing skill fails because a system could not be reached. It tests each connector with one real call and reports exactly what is working, what is missing, and the next step for each gap.\n"
metadata:
  version: "0.1.0"
---

# Connection check

Report which systems this advisor can actually reach right now, and give the
user a specific next step for every gap. Never guess. A connector appearing in
the tool list is not proof it works — prove each one with a real call.

## Step 1 — Identify what is available

Scan the available tools for each category below. A category is **Present** if
tools for it are loaded or loadable in this session, **Absent** otherwise.

| Category | What it powers | Required? |
| --- | --- | --- |
| ClientSuccess | Accounts, ARR, contracts, renewals, health, CSMs, notes, NPS | **Required** |
| Email | Reading past contact with a customer; drafting outreach | Strongly recommended |
| Calendar | Upcoming and recent customer meetings | Strongly recommended |
| Support | Tickets, complaints, bugs, cancellation questions | Optional |
| CRM | Expansion pipeline, account owners, contract signers | Optional |
| Product analytics | Active users, adoption, usage drops | Optional |
| Onboarding | Implementation status, slipping milestones | Optional |
| Team chat | Escalations and account chatter | Optional |
| Call recordings | What customers actually said on calls | Optional |

## Step 2 — Prove each one with a real call

For every category marked Present, make exactly **one** cheap read call. Do not
make more than one call per category — this check must stay fast and cheap.

- **ClientSuccess**: `cs_query` with the question `how many active customers do we have?`
- **Email**: search sent mail, limit 1
- **Calendar**: list events for the next 7 days
- **Support**: search conversations, limit 1
- **CRM**: fetch the organization or account record, limit 1
- **Product analytics**: fetch the workspace health summary
- **Onboarding**: fetch the portfolio or project summary
- **Team chat**: search for any message, limit 1
- **Call recordings**: list recent recordings, limit 1

Classify each result:

- **Working** — the call returned data.
- **Connected but empty** — the call succeeded and returned nothing. The
  connection is fine; the data may not be there yet. Say which.
- **Needs sign-in** — the call failed with an authorization, permission, or
  token error.
- **Not connected** — no tools for that category exist in this session.

## Step 3 — Report

Lay the result out top to bottom, one line per system. Use a plain status word
and no jargon:

```
ClientSuccess      Working — 142 active customers
Email              Working
Calendar           Working
Support            Not connected
CRM                Needs sign-in
Product analytics  Not connected
Onboarding         Not connected
```

Then state in one sentence what the advisor can and cannot do with what is
working. Be concrete: "I can run the full weekly briefing, but I can't see
support tickets, so complaints won't show up as an early warning."

## Step 4 — Give the next step for each gap

For every system that is not Working, give the fix as short numbered steps.
Use these, and never invent a different path:

**If ClientSuccess is Not connected:**

1. Open **Customize → Plugins** in Claude and open the **Weekly Executive Briefing** plugin.
2. Open its **Connectors** tab and add **ClientSuccess MCP**, then select **Connect**.
3. Sign in with your ClientSuccess username and password.

**If ClientSuccess shows Needs sign-in or fails to authorize:**

1. Confirm a ClientSuccess Admin at your company has turned the connector on, under
   **Global Settings → Apps & Integrations → ClientSuccess MCP Server**, and
   accepted the terms.
2. The ClientSuccess MCP server is in Labs beta, so your tenant may also need to be
   enabled by ClientSuccess. If the toggle is missing, contact your CSM.
3. Then return to the plugin's **Connectors** tab and select **Connect**.

**If ClientSuccess is connected on the account but still unreachable in this chat:**

State this explicitly, because it is the single most common cause and it is
easy to miss:

1. Select the **+** button at the bottom-left of the chat.
2. Choose **Connectors**.
3. Turn on **ClientSuccess MCP**.

Note that this has to be done in each new conversation.

**If another system is Not connected:**

1. Open **Customize → Connectors** in Claude.
2. Add the connector for that tool and sign in.

Tell the user what each missing connector would add, in one sentence, so they
can decide whether it is worth it. Do not push them to connect everything.

**On Team and Enterprise plans**: if the user cannot add a connector themselves,
say that an Owner of their Claude workspace has to add it for the organization
first, after which each person signs in with their own account.

## Step 5 — Close

End with the single most useful next action. If ClientSuccess is Working and
setup has not been run yet, recommend running setup. If everything needed is
Working, recommend running the weekly briefing.

Never report a system as working without having proved it in this session, and
never fabricate a count, a customer name, or a status to fill the report.
