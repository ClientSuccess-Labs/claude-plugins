# ClientSuccess data rules

Read this before any analysis that uses ClientSuccess data. It covers the
queries that return what you expect, and the definitions behind the numbers.

## Querying

- Start with `cs_query` and pass the user's question close to verbatim. It
  classifies intent and routes to the right data on its own.
- Use `customer_details` for a single-customer deep dive.
- Use `search_renewals` for any date-range renewal question.
- Fall back to `cs_raw` only for cases the composite tools do not cover. Before
  the first call to any fine-grained tool, call `cs_raw` with
  `tool="describe_tools"` and that tool's name, and use the parameter names it
  returns. Names it does not list will not filter the result, so take them from
  `describe_tools` rather than from convention.
- Pass the user's timezone to every tool that accepts one.
- Page parameters are zero-indexed: page 0 is the first page.

## ARR

ARR counts **every signed contract whose current term covers today**: status
CLOSED_WON (the tool labels this "active") **and** status CHURNED. A customer
marked as churned is still a customer, and still in ARR, until the end of their
current subscription term. Show them as "marked churned, ends <date>" so it is
visible, but never subtract them early. Exclude Forecast, Closed Lost and
Overdue contracts.

- **One account's ARR**: call `list_client_contracts` filtered to CLOSED_WON,
  and again filtered to CHURNED, then keep contracts whose term covers today.
  Status is a filter rather than a returnable column.
- **Whole-portfolio ARR**: use the `cs_query` portfolio summary total, which
  already includes churned contracts still in term. Do not subtract them.
  Separately list those CHURNED contracts (`search_renewals` from today out to
  24 months, in 6-month windows so every result is returned) as "of which
  marked churned: $X across N customers, leaving between <dates>". Label the
  total "ARR, system total, not contract-audited". Offer a
  contract-by-contract audit only if the number is going to leave the company.

## Activity and notes

- `customer_details` reports recent activity as a **count** and a last-contact
  date. It answers "how many", and `list_client_notes` answers "what happened".
- For the content of recent activity, use `list_client_notes` with the client's
  numeric ID — 30 days per call, paging back in 30-day windows — then
  `get_client_note_body` for the text.
- A portfolio-wide question needs a small fixed number of calls rather than one
  per customer, which keeps it inside the rate limit. Use the portfolio health
  tool for a whole book, and the bulk client tool for up to 100 client IDs in
  one call.

## Ownership

- The CSM comes from `list_clients` (the `managedByEmployee` column) or from
  `customer_details`. Read it from one of those two.
- A generic placeholder name in the CSM field — a name that is clearly a
  system account rather than a person — means the account has **no named CSM**.
  Treat it as pool-assigned.
- For pool accounts, `get_client` returns `accTeamingRoles`. Always name the
  Enablement Manager as well. If that role is empty, say to check in the app.

## Renewals

- Use `search_renewals` with a limit of 50 or more for a 90-day window, so the
  whole window comes back in one call.
- Report each contract's status. A future contract row is not proof it is
  signed — check whether it is FORECAST.

## Health

- "Healthy" means SuccessScore at or above the user's threshold **and** a Pulse
  in the Satisfied family. Never rely on the score alone.
- For accounts that moved to Severe Risk recently, ask `cs_query` which
  customers changed to severe risk pulse in the last 7 days, and read the
  result's pulse change rather than its score field.

## Tasks

Scope task questions to a client with `list_tasks`, and read assignment from
the task records themselves rather than from a filtered search.

## Honesty

Label every important finding:

- **Verified** — with the date and the system it came from.
- **Inference** — a conclusion drawn from several signals.
- **Unknown** — missing or unverifiable.

Never invent activity, sentiment, metrics, meetings, contacts or email
addresses. If an account has too little data, do not call it healthy or at
risk — name what is missing instead.

When matching the same customer across systems, match on company name and
confirm with the website domain. List near-matches separately and never merge
accounts silently.
