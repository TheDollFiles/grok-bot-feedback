# grok-bot-feedback

Problems I've hit running a small publication on Grok Bot, written up so someone can reproduce them. I'm a nontechnical founder, not an engineer, so these come from the operator side: what I asked for, what I expected, what happened, and what it cost the business.

The three issues that matter most for a product team are at the top. Each has a clear expected-vs-observed gap. Weaker or mostly upstream items follow.

| # | Issue | Surface | Severity | Evidence |
|---|---|---|---|---|
| [001](issues/001-x-draft-card-refuses-media.md) | X post draft card can't carry media | X plugin, create_posts approval card | Medium | Host message recorded at the time; no screenshot |
| [002](issues/002-usage-meter-attribution.md) | Usage dashboard attributes usage to Grok Bot, and support can't confirm it | Usage dashboard, support | Medium | Two support tickets (Nov 26, 2026), summarized with no ticket or account identifiers |
| [003](issues/003-encoded-event-misdecoding.md) | Encoded DM event bodies are easy to mis-decode | X plugin, chat events | Low to Medium | A saved transcript of decoded events shows a consistent stray-byte pattern |
| [004](issues/004-x-plugin-needed-reconnect.md) | X connection silently needed a reconnect | X plugin connection | Low to Medium | Dated line in the daily analytics log; the error text itself wasn't saved |
| [005](issues/005-x-analytics-unavailable-under-50.md) | No account analytics under 50 followers, and no fallback | X analytics (upstream) plus Grok Bot reporting | Low | Daily log entries, Nov 25 to Dec 5, 2026 |

Not Grok Bot bugs, but real friction around it: [third-party-platform-friction.md](third-party-platform-friction.md).

Severity scale: **High** = can put wrong information in front of the owner or the public. **Medium** = blocks a task or costs real time, with a workaround. **Low** = annoying, easy workaround, or mostly upstream.

I dropped two earlier reports (a truncated write_to_file parse, and a computer-use feed transcription) because the evidence was too thin to file honestly. If I can reproduce them later, I'll add them then.

Everything here is sanitized: no account ids, tokens, private messages, ticket numbers or personal details.

Licensed under MIT, copyright The Doll Files.
