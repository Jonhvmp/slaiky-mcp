---
name: team-context
description: Use this when the person is working on a bug, feature, review or decision and wants to know what their team already said about it in Slaiky, or asks you to check the team chat before changing code.
---

Bring what the team already said in Slaiky into the work at hand, so nobody repeats a discussion or undoes a decision.

1. Pick search words from the work itself: the error message, the feature or component name, the issue or pull request number, the branch name. Ask the person only if none of these exist.
2. Call `search_messages` with two or three short queries, not one long one. Narrow with `in:#channel` or `from:@person` when they named a channel or someone. Use `search_files` when they mention a document, screenshot or log someone shared.
3. Open the messages that matter with `read_thread` (most decisions are in the replies). Read a few messages around a hit with `read_channel` when the thread is short.
4. Answer in this order, each point with who said it and when:
   - what was decided, and any constraint the change must respect;
   - what was already tried, and what happened;
   - open questions, and who is waiting on an answer.
5. Then go back to the work. If what you found changes the plan, say how before you change code.

If nothing turns up, say so in one line and continue. Don't post anything unless they ask.
