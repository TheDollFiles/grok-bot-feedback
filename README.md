# grok-bot-feedback

## Evidence and offline retests

These eight reports describe what I observed as an operator. Some incidents involve upstream platform limits. The evidence varies by report, and the observations alone cannot establish the root cause.

For 006–008, I have narrative accounts without published raw logs or screenshots. Report 008 extends 002. These proposed retests use synthetic examples and do not establish that the original incidents recur.

- [006 · Detect a wrong channel or expired session](https://github.com/TheDollFiles/tdf-newsroom/blob/main/docs/retests/006-session-drift.md)
- [007 · Stop at a phone verification prompt](https://github.com/TheDollFiles/tdf-newsroom/blob/main/docs/retests/007-thumbnail-verification.md)
- [008 · Recognize when usage cannot be attributed to one job](https://github.com/TheDollFiles/tdf-newsroom/blob/main/docs/retests/008-usage-attribution.md)

[Run the offline decision benchmark](https://github.com/TheDollFiles/tdf-newsroom#run-the-demos) to score these and five other newsroom decisions without credentials or API calls.

Problems I've hit running a small publication on Grok Bot, written up so someone can reproduce them. I'm a nontechnical founder, not an engineer, so these come from the operator side: what I asked for, what I expected, what happened, and what it cost the business.

Each issue has a clear expected-vs-observed gap. Issues 001 to 005 were filed on December 6, 2026. Issues 006 to 008 come from multi-platform audiovisual publishing work between December 6 and December 18, 2026 and are written up in [GROK-BOT-FIELD-REPORT.md](GROK-BOT-FIELD-REPORT.md).

## Issues 001 to 005 (December 6, 2026)

| # | Issue | Surface | Severity | Evidence |
|---|---|---|---|---|
| [001](issues/001-x-draft-card-refuses-media.md) | X post draft card can't carry media | X plugin, create_posts approval card | Medium | Host message recorded at the time; no screenshot |
| [002](issues/002-usage-meter-attribution.md) | Usage dashboard attributes usage to Grok Bot, and support can't confirm it | Usage dashboard, support | Medium | Two support tickets (Nov 26, 2026), summarized with no ticket or account identifiers |
| [003](issues/003-encoded-event-misdecoding.md) | Encoded DM event bodies are easy to mis-decode | X plugin, chat events | Low to Medium | A saved transcript of decoded events shows a consistent stray-byte pattern |
| [004](issues/004-x-plugin-needed-reconnect.md) | X connection silently needed a reconnect | X plugin connection | Low to Medium | Dated line in the daily analytics log; the error text itself wasn't saved |
| [005](issues/005-x-analytics-unavailable-under-50.md) | No account analytics under 50 followers, and no fallback | X analytics (upstream) plus Grok Bot reporting | Low | Daily log entries, Nov 25 to Dec 5, 2026 |

## Issues 006 to 008 (December 6 to 18, 2026)

| # | Issue | Surface | Severity | Write-up |
|---|---|---|---|---|
| 006 | Browser automation session drift and multi-channel account switching | Box browser automation across Meta Business Suite, TikTok Studio and YouTube Studio | Medium | [GROK-BOT-FIELD-REPORT.md: Issue 006](GROK-BOT-FIELD-REPORT.md#issue-006-browser-automation-session-drift--multi-channel-account-switching) |
| 007 | Phone-verification prompt on YouTube Studio custom thumbnail uploads | Browser automation on YouTube Studio | Medium to High | [GROK-BOT-FIELD-REPORT.md: Issue 007](GROK-BOT-FIELD-REPORT.md#issue-007-silent-security-prompt-risk-on-youtube-studio-custom-thumbnail-uploads) |
| 008 | Usage-pool predictability for solo operators running multi-platform operations | Shared weekly usage pool across Grok Bot, Grok Build and Grok apps (extends 002) | Medium | [GROK-BOT-FIELD-REPORT.md: Issue 008](GROK-BOT-FIELD-REPORT.md#issue-008-usage-pool-predictability-for-solo-operators-running-multi-platform-ops) |

Not Grok Bot bugs, but real friction around it: [third-party-platform-friction.md](third-party-platform-friction.md).

Severity scale: **High** = can put wrong information in front of the owner or the public. **Medium** = blocks a task or costs real time, with a workaround. **Low** = annoying, easy workaround, or mostly upstream.

I dropped two earlier reports (a truncated write_to_file parse, and a computer-use feed transcription) because the evidence was too thin to file honestly. If I can reproduce them later, I'll add them then.

Everything here is sanitized: no account ids, tokens, private messages, ticket numbers or personal details.

Licensed under MIT, copyright The Doll Files.
