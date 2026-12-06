# 002: Usage dashboard attributes usage to Grok Bot, and support can't confirm it

- **Date:** Nov 26, 2026
- **Environment:** A paid plan that, as support described it, pools usage across Grok, Grok Bot and Cursor under one subscription. The owner was trying to decide which Grok Bot work to cut in order to stay under a weekly limit.
- **Surface:** account usage dashboard and support
- **Severity:** Medium
- **Evidence strength:** Moderate. Two support tickets were opened the same day. This is a summary of the outcome only. Ticket numbers, account identifiers and correspondence are not included.

## Steps to reproduce
1. Open the usage dashboard during a week when Grok Bot has been used heavily (research, briefs, packaging, scheduled routines).
2. Read the product breakdown. In this case, the dashboard attributed a majority of a weekly usage limit to Grok Bot.
3. Ask support which tasks, bots or routines produced that number, and whether the Grok Bot label can be confirmed.

## Expected
If the dashboard names a product, the owner can drill into what used it: per bot, per routine, per day. Support should be able to confirm the same breakdown the dashboard shows.

## Observed
The dashboard labeled a majority of a weekly limit as Grok Bot. Support explained that the plan now pools usage across Grok, Grok Bot and Cursor. They could not give a task-level or product-level breakdown, and they could not confirm that the attributed share actually came from Grok Bot, even though that is what the dashboard said. They said they would pass the labeling issue along as product feedback.

## Impact
I couldn't tell which routines to pause to stay under the limit, which is the decision the dashboard is supposed to support. For a nontechnical operator running several agents and scheduled reports, a product label with no breakdown behind it is not usable.

## Workaround
Pause routines one at a time and watch the meter.

## Suggested fix
Add a per-bot and per-routine usage breakdown, and make the dashboard label match what support can actually confirm. If usage is pooled, say so on the dashboard instead of attributing a share that can't be verified.
