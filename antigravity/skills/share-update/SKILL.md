---
name: share-update
description: Use this when the person asks to tell the team, post an update, or share in Slaiky what changed in the code, such as a fix, a finished feature, a branch ready for review or a release.
---

Write a short update about the work and post it in Slaiky only after the person approves the exact text.

1. Gather the facts from this session and the repository: what changed and why, how it was checked (tests, a manual run), and what is left. `git log` and `git diff` of the current branch are fair sources. Don't claim a test passed or a release went out unless you saw it.
2. Find where it goes. If they named a channel, use it. If the work came from a conversation in Slaiky, find it with `search_messages` and answer in that thread with `reply_in_thread`, so the update lands next to the question. Otherwise ask which channel.
3. Draft it for teammates, not for a log:
   - one opening line with the outcome ("The sign-up form now keeps what you typed after an error");
   - two to four short lines on what changed, how it was checked, and what's next or what reviewers should look at;
   - links to the pull request or issue when there are any; no file dumps, stack traces or secrets.
4. Show the exact text and the destination, and wait for a yes. Apply their edits and show it again if they change it.
5. Post with `post_message` or `reply_in_thread`, then give them the message link (`get_app_link`).
