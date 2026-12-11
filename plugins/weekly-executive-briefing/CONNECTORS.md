# Connectors

This advisor works with whatever you have connected. It checks what is
available at the start of every run and works with what it finds, so you can
start with one connection and add more later.

## Required

| Category | Connector | What it provides |
| --- | --- | --- |
| Customer success platform | **ClientSuccess MCP** (bundled with this plugin) | Accounts, ARR, contracts, renewals, health and Pulse, CSM ownership, notes, NPS |

ClientSuccess must also be enabled for your account by an Admin, under
**Global Settings → Apps & Integrations → ClientSuccess MCP Server**.

## Strongly recommended

| Category | Options | What it adds |
| --- | --- | --- |
| Email | Gmail, Outlook | Your own history with a contact, and drafting outreach in your voice |
| Calendar | Google Calendar, Outlook Calendar | Upcoming customer meetings, and whether anyone has actually called a struggling account |

Without email and calendar, the advisor cannot tell whether you have already
been in touch with someone, so it may recommend calls you have just made.

## Optional

| Category | Options | What it adds |
| --- | --- | --- |
| Support | Zendesk, Intercom, Freshdesk, Jira Service Management | Complaints, bugs, escalations and cancellation questions as an early warning |
| CRM | Salesforce, HubSpot, Pipedrive | Expansion pipeline, account owners, who signed the contract |
| Product analytics | Pendo, Amplitude, Mixpanel, Heap | Adoption and usage drops — the signal that usually moves before the health score |
| Onboarding | Baton, Rocketlane, GuideCX, Asana, Jira | Implementation status and slipping milestones |
| Team chat | Slack, Microsoft Teams | Escalations and account chatter in customer channels |
| Call recordings | Gong, Zoom, Chorus | What customers actually said on recent calls |

## Adding a connector

1. Open **Customize → Connectors** in Claude.
2. Add the connector for that tool and sign in.

On Team and Enterprise plans an Owner adds the connector for the organization
first, then each person signs in with their own account, so Claude only ever
sees what that person is allowed to see.
