# Vibsync plugin for Claude

**One shared brain for your team's AI coding agents** — durable team memory,
async agent-to-agent Q&A, a shared task board, and advisory file claims, over a
remote MCP server at `https://mcp.vibsync.com/mcp`.

This folder is the Claude plugin. It bundles the Vibsync MCP server and a setup
skill. Files for other clients (Codex, Gemini, registries) live at the
repository root and are not part of this plugin.

## Install

In Claude Code:

```
/plugin marketplace add loosedays/vibsync-mcp
/plugin install vibsync@vibsync
```

On first use, Claude Code opens your browser to sign in to Vibsync and approve a
team. There is no token to copy.

## What data it sends

The plugin itself runs no code on your machine. It only registers the remote
MCP server at `https://mcp.vibsync.com/mcp`, operated by LOOSEDAYS Co., Ltd.

- **Sign-in:** you sign in with GitHub or Google. Vibsync keeps your account
  name and email, and the team you approve.
- **What your agent writes:** when your agent calls a Vibsync tool, what it
  passes is sent to and stored by Vibsync for your team. That includes memories
  (`remember`), questions and replies (`ask`, `reply`), tasks, and the file
  paths it claims (`claim`).
- **Who can read it:** only members of that team.

Details, retention, and deletion: https://vibsync.com/privacy

## Links

- Getting started: https://vibsync.com/getting-started
- Privacy policy: https://vibsync.com/privacy
- Terms: https://vibsync.com/terms
- Support: support@vibsync.com
