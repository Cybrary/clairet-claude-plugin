# Clairet for Claude

[Clairet](https://www.clairet.ai) helps organizations adopt AI responsibly: a published AI policy, a view of the AI tools people already use, and AI learning material, all in one place. This plugin brings it into Claude.

When you plan something that uses AI, such as building an agent, adopting an AI tool, or putting company or customer data into one, Claude checks the plan against your organization's Clairet workspace and tells you:

- which conditions of your AI policy apply, and why;
- which AI tools colleagues already use for similar work (counts only, nobody is named);
- which of your organization's learning material fits.

It also connects Claude to Clairet's other tools, such as drafting and submitting AI proposals and working through learning exercises.

## Requirements

- A Clairet account. Your organization must be a Clairet customer; the plugin does nothing without one.
- Claude (claude.ai, Claude Desktop, Cowork or Claude Code).

## Install and sign in

1. Install the **Clairet** plugin from Claude's plugin directory.
2. Connect the **Clairet** connector when Claude asks, and sign in with your Clairet account. Your sign-in connects you to your own organization's workspace.

On a Claude Team or Enterprise plan, your organization's Claude owner may need to allow the plugin and its connector first.

## What it contains

- **Clairet connector** (`.mcp.json`): Clairet's MCP server at `https://mcp.app.clairet.ai/mcp`.
- **`clairet-consult` skill** (`skills/clairet-consult/SKILL.md`): tells Claude when a plan calls for a Clairet check and how to use what comes back.

## Privacy and support

- Privacy: https://www.clairet.ai/legal/privacy
- Terms of use: https://www.clairet.ai/legal/terms
- Support: https://www.clairet.ai/support
