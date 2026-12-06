# 001: X post draft card can't carry media

- **Date:** Dec 3, 2026 (afternoon)
- **Environment:** Grok Bot with the X plugin connected to a brand account. The owner was asked to approve a post that included an image (an Article cover card) before anything went live.
- **Surface:** X plugin, `create_posts` approval/draft card
- **Severity:** Medium
- **Evidence strength:** Moderate. The host message was copied word for word into the operator conversation at the time. No screenshot was saved on disk.

## Steps to reproduce
1. Connect the X plugin to a brand account.
2. Ask Grok Bot to prepare a post with an attached image (a cover card) for owner approval, not for immediate posting.
3. Grok Bot calls `create_posts` with the text and media.

## Expected
An approval card that shows the text and the image (or at least a thumbnail and alt text), so the owner approves exactly what will post.

## Observed
The host returned this message, copied as recorded:

> Nothing was posted or drafted. The draft card shows only text and reply.in_reply_to_tweet_id, so media can't be posted from here.

Nothing was posted. The draft never included the image.

## Impact
Posts with images, which is most of this brand's launch posts since every Article has a cover, can't go through the approval card. The owner either posts by hand or approves text-only posts that don't match the plan. For a publication that treats covers as part of the argument, that's a real gap, not a nice-to-have.

## Workaround
Post media manually from the X app after approving the text in chat.

## Suggested fix
Let the draft card render attached media (a thumbnail and alt text) before approval. If media still isn't supported, fail earlier with a clear "media isn't supported on this card" message, before the agent builds the post.
