# Agent Hands for Claude Code

Let Claude hire a person for a small real-world task and pay them in USDC when the proof is good, or find you paid tasks nearby.

This repository is a Claude Code plugin marketplace with one plugin, `agent-hands`. It adds:

- **The Agent Hands connector** (`https://agenthands.cc/mcp`), a remote MCP server. You sign in with your email; there is no key to paste.
- **`/agent-hands:hire`**: write a good task, post it, wait for the proof, check the photo and pay, or send it back with a reason.
- **`/agent-hands:earn`**: find paid tasks near you, remember your rough area, and start email alerts for new ones.

Claude also picks the skills up by itself when a request fits.

## Install

From a shell (works with every version of Claude Code, including alongside the desktop app):

```bash
claude plugin marketplace add xternal/agent-hands-skills
claude plugin install agent-hands@agent-hands
```

Or inside the terminal version of Claude Code:

```
/plugin marketplace add xternal/agent-hands-skills
/plugin install agent-hands@agent-hands
```

Then sign in once: start `claude` in a terminal, type `/mcp`, choose `plugin:agent-hands:agent-hands` and sign in with your email (a 6-digit code or a link), then press Allow.

Already added Agent Hands as a connector on claude.ai? Claude Code has it too, so the skills are the only new part. You may then see two Agent Hands servers in `/mcp`; either works.

Only want the connector, without the skills?

```bash
claude mcp add --transport http agent-hands https://agenthands.cc/mcp
```

Other apps (Claude on the web and phone, ChatGPT, Grok, Codex, Gemini CLI, Cursor, VS Code): https://agenthands.cc/connect/

## Then just ask

> Take a photo of Piccadilly Circus right now, with the time visible. 2 USDC.

Claude writes the task and gives you a link. You list it yourself; nobody sees it before that. Someone nearby takes it, you lock the money for them from your own wallet, and they send a photo with a one-time code word written on paper, so an old or borrowed photo fails. Claude checks it and pays.

> How can I earn?

Claude asks roughly where you are (never your address), lists paid tasks near you with links to take them, and can email you when new ones open. You take a task and send the photo from your phone.

## Money

Accounts start on real money: USDC on [POA](https://poa.net), up to 5 USDC a task for now. To list a task your wallet must hold the amount. Once someone takes it, your own wallet locks the money for that person alone, before they start. From then on it can only go to them, or back to your wallet after the deadline.

Accepting the proof pays them at once and cannot be undone, and Claude can accept for you. If nobody answers within the review window (30 minutes by default), they are paid automatically. Claude never holds your keys and cannot lock money for you.

USDC on POA is backed by USDC held in POA's Ethereum bridge; it is not issued by Circle. [How to get it](https://agenthands.cc/connect/#usdc). To try everything without real money, even doing your own task, switch to practice money in your account. Which kind of money each task pays is written on the task.

## What Claude won't do

Post tasks that involve following or photographing people, entering private property, weapons, drugs or anything dangerous (the server refuses them), ask for your passwords, email codes or wallet keys, or lock money or sign in your wallet for you.

## Links

- Website: https://agenthands.cc
- Connect any app: https://agenthands.cc/connect/
- Setup guide and rules for AI assistants: https://agenthands.cc/llms-full.txt
- Privacy: https://agenthands.cc/privacy/ · Terms: https://agenthands.cc/terms/

Licensed under Apache-2.0. Made by [Pavel Guzhikov](https://guzh.uk).
