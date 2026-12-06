# 003: Encoded DM event bodies are easy to mis-decode

- **Date:** Dec 3, 2026
- **Environment:** Grok Bot with the X plugin connected. A read-only pull of a brand account's support DM threads, written to a local transcript the same day. Nothing was sent or marked read.
- **Surface:** X plugin chat events (`encoded_event` bodies)
- **Severity:** Low to Medium
- **Evidence strength:** Moderate. A saved transcript of the decoded events shows the same pattern on multiple messages. The raw encoded bodies were not kept, so a second decode from the original bytes can't be re-run from here. The pattern is consistent enough to file; it still needs a clean reproduction against a current plugin response.

## Steps to reproduce
1. Call the X plugin to list events on a DM conversation that has a mix of plain text, links and attachments.
2. Decode each `encoded_event` body to recover the message text, using a naive or undocumented decode (treating the body as text, or skipping a documented helper if none is provided).
3. Compare the decoded first characters against the messages as they appear in the X app.

## Expected
Plain message text, or a documented format plus a decoded text field on each event. The first character of the message should match what the sender typed.

## Observed
The body needs a custom decode. In the Dec 3 transcript, several messages start with a stray letter or digit fused to the first word, or to the start of a URL. Other events decoded as repeated key-material blobs rather than the message text. That is consistent with a length or field-type byte (and, in some cases, a whole binary field) being read as text.

No raw message text, keys, URLs or identifiers from that transcript are reproduced here.

## Impact
Small corruption in quoted text is easy to miss and hard to trust. In an evidence file, quotes need to be exact. An agent that cites a mis-decoded line can put a slightly wrong sentence in front of the owner, or in a support follow-up.

## Workaround
Use a plain-text field where the plugin provides one. Mark decoded quotes as decoded, and spot-check them against the app before anyone relies on the wording.

## Suggested fix
Return a decoded `text` field next to the encoded body, and document the encoding. If a body can't be decoded cleanly, return an error or a flag instead of a string that looks like text.
