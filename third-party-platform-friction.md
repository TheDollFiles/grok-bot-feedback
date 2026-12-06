# Third-party platform friction (not Grok Bot bugs)

These slowed the operation down but belong to other platforms. They're listed so nobody mistakes them for Grok Bot issues.

- **X appeal form refuses accounts that aren't suspended.** The brand account has been under a visibility review without a suspension, so the official appeal form wouldn't accept a submission. There is an open support case. Details stay private.
- **YouTube blocks the box.** Checking a broadcast for a quote returned HTTP 429, then a "sign in to confirm you're not a bot" page. The quote was cut from the video instead of being used unchecked.
- **News and video sites refuse automated reads.** One news site returned 429 to both fetch methods, and Rumble returns 403 to plain requests. Those sources get marked "search index only" or "needs a browser".
- **X analytics are gated under 50 followers** (see issue 005 for the Grok Bot side).
