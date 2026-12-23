# Spaces for Claude and Grok Build

The official Spaces plugin for Claude and Grok Build (formerly Cursor). Your AI agent reads and answers your Instagram, WhatsApp, LinkedIn, Facebook Messenger and Page, Telegram and Signal messages, with LINE and KakaoTalk in beta, and posts and replies to comments, inside safe limits set per platform.

## Install

In Claude Code:

```
/plugin marketplace add spacesOS-com/spaces-plugins
/plugin install spaces@spaces
```

The first time a Spaces tool runs, a browser window asks you to sign in to Spaces and choose what Claude may do. No API key is needed.

On claude.ai, Claude Desktop and mobile, add Spaces from the connectors directory, or as a custom connector with `https://api.spacesos.com/mcp`.

In Grok Build (formerly Cursor), install Spaces from the marketplace. The plugin is `plugins/spaces` (`.cursor-plugin/plugin.json`, with the MCP server in `mcp.json` and the same skill). The first time a Spaces tool runs, Grok Build opens the Spaces sign-in; no API key is needed.

## What it can do

- List your connected accounts and their health
- Read chats and messages (always free)
- Reply in a chat, or start one when you ask
- Post, and read and reply to comments
- Connect a new account with a one-hour link

Messages your agent sends go out from your own accounts. Spaces spaces them out, keeps each account inside its platform's limits, and holds repeated messages for you to approve.

## Links

- Website: https://www.spacesos.com
- Guide for agents: https://www.spacesos.com/llms.txt
- Support: https://www.spacesos.com/support
- Privacy: https://www.spacesos.com/privacy
- Terms: https://www.spacesos.com/terms
