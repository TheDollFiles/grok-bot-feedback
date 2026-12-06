# 005: No account analytics under 50 followers, and no fallback

- **Date:** logged daily, Nov 25 to Dec 5, 2026
- **Environment:** Grok Bot running a daily reporting routine for a brand account that had 47 to 49 public followers during this period (49 as of the Dec 5, 2026 public read).
- **Surface:** X account analytics (an upstream platform limit) and Grok Bot's daily reporting
- **Severity:** Low (mostly an X platform limit)
- **Evidence strength:** Good for the limit itself. The daily analytics log shows "browser skipped (gated under 50)" every day from Nov 25 to Dec 5, 2026, with profile visits, link clicks and visit-to-follow all recorded as hidden.

## Steps to reproduce
1. Use an X account with fewer than 50 followers.
2. Ask Grok Bot (or open X analytics) for account-level impressions, profile visits, link clicks or visit-to-follow conversion.
3. Observe that those figures are unavailable, and that the agent's daily report has to rebuild partial numbers from per-post public metrics.

## Expected
Either the platform exposes a small-account analytics view, or Grok Bot ships a clearly labeled fallback that assembles the numbers it can actually see.

## Observed
Account analytics (impressions by day, profile visits, link clicks) aren't available until the account has 50 followers. The agent could only add up public metrics on its own posts. The most important growth number for a small account, visit-to-follow conversion, stayed invisible.

## Why it's here
The limit is X's. The Grok Bot side is that there's no supported fallback. Every report has to rebuild partial numbers from per-post metrics, and the gap isn't explained to the owner as a platform limit unless the agent happens to say so.

## Workaround
Sum public per-post metrics by hand, and label visit-to-follow as unavailable.

## Suggested fix
A built-in "small account" report that collects per-post public metrics and follower deltas into one daily table, clearly labeled as partial, and that names the 50-follower analytics gate as the reason the rest is missing.
