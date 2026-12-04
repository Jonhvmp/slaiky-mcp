# Slaiky for Claude

Slaiky is a team chat with channels, threads, canvases, lists and workflows. This plugin connects Claude to your Slaiky workspaces, so Claude can catch you up on what your team said, search messages and files, find people, post messages and replies as you, add reactions, read and update canvases and lists, and start your team's workflows.

## Install

In Claude, add Slaiky from the plugin directory. In Claude Code:

```
/plugin install slaiky --marketplace Jonhvmp/slaiky-mcp
```

## How it works

The plugin has two parts:

- **The Slaiky server** (`.mcp.json`): Slaiky's remote MCP server at `https://app.slaiky.xyz/api/mcp`. The first time Claude uses it, you sign in to Slaiky in your browser (OAuth 2.1 with PKCE), pick the workspaces Claude may use and choose what it may do: read, send messages, edit canvases or lists, change channels, run or edit workflows. No API key is stored in the plugin or on your computer.
- **Two skills** (`skills/`): `get-started` shows where Claude can act and offers a first step; `catch-up` sums up channels and threads without guessing.

## What it can see and do

- It acts as you. It sees only the channels, conversations, canvases, lists and files you can see in the workspaces you picked.
- What it writes carries your name, marked "via Claude".
- It can edit or delete only your own messages, and it changes canvases, lists, channels and workflows only where Slaiky's rules let you.
- It can't change workspace settings, billing or security, and it can't invite people to a workspace.
- You can remove it at any time in Slaiky: Settings → Security → Connected apps.

## Data

The plugin runs no code on your computer. When Claude calls a Slaiky tool, the request (for example a search, or the text of a message you asked it to post) goes over HTTPS to `app.slaiky.xyz`, and the answer (messages, people, canvases) comes back to Claude. Nothing is sent anywhere else. How Slaiky handles your data: https://slaiky.xyz/privacy

## Try it

- "What did my team talk about in Slaiky today?"
- "Show me #general and draft a reply to the last question."
- "Who is writing the launch announcement? Search Slaiky."
- "Update the launch checklist canvas with what we decided."

Docs: https://slaiky.xyz/docs/mcp · Terms: https://slaiky.xyz/terms · Support: https://slaiky.xyz/privacy
