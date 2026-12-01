---
name: catch-up
description: Use this when the person asks what they missed, what happened in their team chat, or for a summary of a Slaiky channel or thread.
---

Catch the person up on their Slaiky team chat, briefly and accurately.

1. Pick the channels. If they named one, use it. Otherwise call `list_channels` and start with the ones they are in that look most active; ask before reading more than five.
2. Read with `read_channel` (recent messages). When a message has many replies, open it with `read_thread`. To find a topic across channels, use `search_messages` (it understands `in:#channel`, `from:@person`, `has:file` and `has:link`).
3. Answer per channel: decisions, open questions and anything addressed to them first, then the rest in a few short lines. Name who said what, and keep each message's `{id:…}` only when they may want to reply to it or react.
4. End with an offer to act on it, such as replying in a thread, reacting, or turning open items into a canvas. Don't act until they say yes.

Say plainly when a channel had nothing new, or when you couldn't read it. Never fill gaps with guesses.
