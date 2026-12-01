# Slaiky for your AI

[Slaiky](https://slaiky.xyz) is a team chat with channels, threads, canvases, lists and workflows. This repository holds what connects your AI to it: the address of Slaiky's MCP server, and the plugins for Claude and Google Antigravity.

Your AI acts as you. It catches you up on what your team said, searches messages and files, finds people, posts and replies under your name, and keeps canvases, lists and workflows up to date, only in the workspaces you pick.

[![Slaiky MCP connector](https://glama.ai/mcp/connectors/xyz.slaiky/slaiky/badges/score.svg)](https://glama.ai/mcp/connectors/xyz.slaiky/slaiky)

[Website](https://slaiky.xyz) · [Connect your AI (docs)](https://slaiky.xyz/docs/mcp) · [Every tool](https://slaiky.xyz/docs/reference/mcp) · [Download](https://slaiky.xyz/download) · [Pricing](https://slaiky.xyz/pricing)

## The server

```
https://app.slaiky.xyz/api/mcp
```

Streamable HTTP, with OAuth 2.1 and PKCE. There is no API key to copy: the client finds the sign-in on its own, you sign in to Slaiky in your browser, pick the workspaces and what your AI may do, and press **Allow**.

## Connect

**Claude** (web, desktop app or phone): add a custom connector and paste the address.

**Claude Code**, the server alone:

```sh
claude mcp add --transport http slaiky https://app.slaiky.xyz/api/mcp
```

Then type `/mcp` in Claude Code to sign in. Or install the plugin, which brings the server and two skills (a first look around, and catching you up):

```
/plugin install slaiky --marketplace Jonhvmp/slaiky-mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "slaiky": { "url": "https://app.slaiky.xyz/api/mcp" } } }
```

**VS Code** (`.vscode/mcp.json`):

```json
{ "servers": { "slaiky": { "type": "http", "url": "https://app.slaiky.xyz/api/mcp" } } }
```

**ChatGPT** (if your plan allows custom apps): add a custom MCP server and paste the address.

**Google Antigravity**: clone this repository and install the plugin folder. It brings the server, four skills and a rule that keeps the agent from posting anything you didn't ask for.

```sh
agy plugin install ./antigravity
```

**From inside Slaiky**: **Settings → Security → Connected apps** has a button for each of these, with the address filled in.

## What your AI can do

Seeing is always on. Everything else is yours to allow or not when you connect.

| You allow | Your AI can |
|---|---|
| See (always) | Search messages and files, read channels and threads, read files and see pictures, find people, read canvases, list workflows |
| Send messages | Post, reply in threads, send direct messages and files, react, edit and delete what it wrote, leave drafts for you to send |
| Edit canvases | Make a canvas or a page inside one, add to it, rename, archive or delete it |
| Read and change lists | Find lists and read their items; make lists, add and change items, fields and views |
| Run and build workflows | Start a workflow you may start; save one as a draft and publish it |
| Change channels | Make a channel, add or remove people, set its topic, rename or archive it, manage its tabs |

A tool you didn't allow isn't offered at all. The full list, with inputs: [MCP tools](https://slaiky.xyz/docs/reference/mcp).

## It acts as you

- It sees only the channels, conversations, canvases, lists and files you can see, in the workspaces you picked.
- What it writes carries your name, marked "via Claude" (or the app's name).
- Every tool follows the same rules as the app: your AI can rename a channel only if you could.
- Tools that change something are marked as changes, so your AI client can ask you first.
- You can remove it at any time in Slaiky: **Settings → Security → Connected apps**.

For a server or a script with nobody behind it, connect with an app's bot token instead: [Apps, bots and tokens](https://slaiky.xyz/docs/apps).

## In this repository

| Path | What it is |
|---|---|
| [`claude/`](claude) | The plugin for Claude and Claude Code: the server and two skills |
| [`antigravity/`](antigravity) | The plugin for Google Antigravity: the server, four skills and one rule |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) | Lets Claude Code install the plugin from this repository |
| [`server.json`](server.json) | The server's entry for MCP registries |

The plugins run no code on your computer. When your AI calls a Slaiky tool, the request goes over HTTPS to `app.slaiky.xyz` and the answer comes back to your AI. How Slaiky handles your data: [Privacy Policy](https://slaiky.xyz/privacy) · [Terms](https://slaiky.xyz/terms).

## Slaiky in your language

Slaiky and its website speak 50 languages.

[English (US)](https://slaiky.xyz) · [English (UK)](https://slaiky.xyz/en-gb) · [English (Australia)](https://slaiky.xyz/en-au) · [English (Canada)](https://slaiky.xyz/en-ca) · [Português (Brasil)](https://slaiky.xyz/pt-br) · [Português (Portugal)](https://slaiky.xyz/pt-pt) · [Español (España)](https://slaiky.xyz/es-es) · [Español (México)](https://slaiky.xyz/es-mx) · [Français](https://slaiky.xyz/fr) · [Français (Canada)](https://slaiky.xyz/fr-ca) · [Deutsch](https://slaiky.xyz/de) · [Italiano](https://slaiky.xyz/it) · [Nederlands](https://slaiky.xyz/nl) · [Català](https://slaiky.xyz/ca) · [Dansk](https://slaiky.xyz/da) · [Svenska](https://slaiky.xyz/sv) · [Norsk bokmål](https://slaiky.xyz/nb) · [Suomi](https://slaiky.xyz/fi) · [Polski](https://slaiky.xyz/pl) · [Čeština](https://slaiky.xyz/cs) · [Slovenčina](https://slaiky.xyz/sk) · [Slovenščina](https://slaiky.xyz/sl) · [Hrvatski](https://slaiky.xyz/hr) · [Magyar](https://slaiky.xyz/hu) · [Română](https://slaiky.xyz/ro) · [Ελληνικά](https://slaiky.xyz/el) · [Русский](https://slaiky.xyz/ru) · [Українська](https://slaiky.xyz/uk) · [Türkçe](https://slaiky.xyz/tr) · [العربية](https://slaiky.xyz/ar) · [עברית](https://slaiky.xyz/he) · [اردو](https://slaiky.xyz/ur) · [हिन्दी](https://slaiky.xyz/hi) · [বাংলা](https://slaiky.xyz/bn) · [ਪੰਜਾਬੀ](https://slaiky.xyz/pa) · [ગુજરાતી](https://slaiky.xyz/gu) · [मराठी](https://slaiky.xyz/mr) · [ଓଡ଼ିଆ](https://slaiky.xyz/or) · [தமிழ்](https://slaiky.xyz/ta) · [తెలుగు](https://slaiky.xyz/te) · [ಕನ್ನಡ](https://slaiky.xyz/kn) · [മലയാളം](https://slaiky.xyz/ml) · [ไทย](https://slaiky.xyz/th) · [Tiếng Việt](https://slaiky.xyz/vi) · [Bahasa Indonesia](https://slaiky.xyz/id) · [Bahasa Melayu](https://slaiky.xyz/ms) · [简体中文](https://slaiky.xyz/zh-hans) · [繁體中文](https://slaiky.xyz/zh-hant) · [日本語](https://slaiky.xyz/ja) · [한국어](https://slaiky.xyz/ko)

More: [About](https://slaiky.xyz/about) · [How Slaiky compares](https://slaiky.xyz/compare) · [News](https://slaiky.xyz/news) · [Blog](https://slaiky.xyz/blog) · [Developer docs](https://slaiky.xyz/docs)

## License

The files in this repository are under the [MIT License](LICENSE). Slaiky itself is not open source.
