<div align="center">

<img src="docs/assets/icon.png" width="96" alt="Coday" />

# Coday

### Keep your editor. Use your own models.

**Built with Devin in mind, with support for Cursor, Windsurf, Kiro and VS Code.**
Connect an OpenAI- or Claude-compatible API without editing each IDE by hand. Chat, completion, Agent and tool calls keep working as usual.

[![Release](https://img.shields.io/github/v/release/HyperClockUp/Coday?style=flat-square&color=2f6bff)](https://github.com/HyperClockUp/Coday/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/HyperClockUp/Coday/total?style=flat-square&color=22c55e)](https://github.com/HyperClockUp/Coday/releases)
[![Stars](https://img.shields.io/github/stars/HyperClockUp/Coday?style=flat-square&color=f59e0b)](https://github.com/HyperClockUp/Coday/stargazers)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2B-0078d4?style=flat-square)
![BYOK](https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Claude-8b5cf6?style=flat-square)

**[Download the latest build](https://github.com/HyperClockUp/Coday/releases/latest)** · [Quick start](#quick-start) · [Features](#features) · [FAQ](#faq) · [Product site](https://coday.tokenflow.run/) · [简体中文](./README.md)

<br />

<img src="docs/assets/home.png" alt="Coday dashboard showing connection status, IDE controls, usage and shortcuts" width="360" />

</div>

---

## Sound familiar?

- You are mid-task in Devin and the quota notice appears
- You want a model you like better, but the editor hardcodes its own
- You already have an API key, a relay or a company gateway, yet the editor only talks to its own endpoint
- You rotate between three or four editors and redo prompts and rules in each one

**Coday handles these steps in one place.** It runs a small local proxy on your computer that catches the editor's AI requests, converts them to the format the selected API expects, and forwards them to the upstream you choose.
Nothing changes on the editor side: chat, completion, Agent and tool calls all keep working.

```
Devin    ┐
Cursor   ├──>  Coday (local transparent proxy)  ──>  OpenAI-compatible / Claude / self-hosted
Windsurf │      protocol conversion / model injection / multi-source routing
Kiro     ┘
```

## Why use Coday

| | Editor's own model | Hand-edit base_url | **Coday** |
|---|---|---|---|
| Editor config changes | none | required | **none** |
| Protocol conversion | none | on you | **local, automatic** |
| Automatic multi-source failover | no | no | **yes** |
| Per-editor persona | no | no | **yes** |
| Shared project rules across editors | no | no | **yes** |
| Remote-SSH scenarios | limited | limited | **supported (Linux remote)** |
| Request-level visibility | no | packet capture | **built-in console** |

## Features

### Devin tools in one place
More than traffic takeover. Everything Devin-related lives in one panel:

| Feature | What it does |
|---|---|
| Fast Context | Uses your existing local Devin sign-in to search your codebase; no separate setup needed |
| Devin Tab completion | Uses Devin official Tab completion with your own account |
| CLI prompt rewriting | Length-preserving rewrite of the system prompt in local Devin CLI / Devin Local / ACP, with AGENTS.md injection and one-click rollback |
| Devin localization | Simplified Chinese UI, applied across four layers, restorable in one click |

Other editors are supported too, see below.

### One-switch takeover
Flip a switch and Coday takes over Devin, Cursor, Windsurf, Kiro and VS Code (GitHub Copilot). It detects each protocol's differences and converts them, so chat, completion, Agent and tool calls keep working. No `base_url` to hand-edit.

<p align="center">
  <img src="docs/assets/demo-takeover.gif" alt="One-switch takeover across editors" width="700" />
</p>

### Bring your own models and APIs
Enter an API endpoint and key, then sync the available model list. Rename models, tag prices, add custom entries. Works with any OpenAI-compatible or Anthropic-protocol endpoint; switch the active source anytime.

<p align="center">
  <img src="docs/assets/models.webp" alt="Relay config: model list, model test, multi-source failover and prompt caching" width="440" />
</p>

### Multi-source failover
If the current source is rate-limited, errors out or is unreachable, Coday switches to the next available source and your conversation keeps going. Off by default, opt-in.

### Keep project rules when you switch editors
Coday can read project rule files used by different editors, so you do not need to copy the same project guidance into each one:

`.windsurfrules` · `.cursor/rules/` · `.kiro/steering/` · `CLAUDE.md` · `.devin/`

### Use a different prompt for each editor
Set a system prompt per editor, with two modes:

- **Replace**: swap the editor's own prompt for yours (tool calls, working directory and other essentials are preserved)
- **Append**: add your content after the editor's existing prompt

Restore the default anytime.

### Remote SSH development
With Remote-SSH the language server and the AI traffic run on the remote host, out of a local proxy's reach. Coday uses an SSH tunnel to bring those requests back to your computer, so routing and model injection still apply. Linux remotes supported.

### See requests and usage
The built-in console shows request records, usage, certificate status and connection diagnostics. You can see whether the relay is actually working and what each request cost.

### Small things that matter
- A dedicated image-generation source
- Global reasoning-effort control
- Per-editor status-bar identity and quota display
- Built-in MCP server management, coding pet and scratch notes
- Bilingual UI, dark theme, system tray, launch on startup, automatic update check

## Quick start

1. Download and install the latest build from [Releases](https://github.com/HyperClockUp/Coday/releases/latest)
2. Open Coday, pick a built-in source or enter your own endpoint and key
3. Click Connect. The first run installs a local CA certificate and sets up interception
4. Open Devin (or Cursor / Windsurf / Kiro / VS Code) and use it as usual

That is the whole setup. From then on, the editor's AI requests go through the source you selected.

## FAQ

**Where do my requests go?**
They pass through Coday on your computer, are converted, and are forwarded to the API source you selected in the UI (a built-in source or your own endpoint). If you are sensitive about data flow, use your own endpoint.

**Why does it install a CA certificate?**
Editor AI traffic is HTTPS. Coday needs a local CA certificate to process requests on your computer, convert the API format and forward them. The certificate is used locally only and can be inspected or removed in the system certificate manager.

**Which models and APIs are supported?**
OpenAI-compatible APIs (Chat Completions or Responses) and the Claude (Anthropic) protocol are supported. A specific model must also be available from your API service.

**Does it support macOS / Linux?**
The client is Windows 10 x64 or later only for now; remote development supports Linux remote hosts.

**What if my editor cannot connect after installation?**
Check the certificate and interception status on the built-in diagnostics page. You can also disconnect Coday and restore the original network path. If the issue remains, open an Issue.

## What's new

### v0.8.7
- Antigravity is now generally available, with built-in sign-in and customizable account identity.
- Choose the model's reasoning strength and chat mode, view your plan name, and manage Model Quota.
- Fixed routing issues and reduced interface motion.

### v0.8.2
- **One-click Devin sign-in**: built-in OAuth flow, no more copying a session token by hand
- **Official Devin web search**: runs on the Devin account already in your pool, so no third-party search key
- **Fusion presets**: pair two existing models as Lead + Sidekick; the pair appears as a single Fusion row in the model picker, with its own effort level and thinking switch on each side
- **Source cards**: enable/disable and sync buttons on every source in the upstream rail, no more detour through the centre-pane menu
- **Devin Local path fix**: the ACP agent now gets Git Bash at the front of `acp.agentEnv.Path`, so `bash` no longer lands on the Windows WSL launcher (an agent-written `E:\` path used to become `/mnt/e/` and fail), and disconnecting removes the injected `Path` again; the diagnostics panel now reports which `bash` the exec face resolves to
- Localization panel, Stash cloud sync, desktop-pet step reveal and liquid-glass spec restored
- Devin localization injection, Devin Local remote and the IDE install chain
- Unified remote interception across IDEs plus IP-drift correction

Fixes:
- Relay model sync compatibility, pager pinning, and model-prefix saves no longer fail
- Release notes no longer reuse hard-coded prose from an older version

### v0.8.1
- Window corner radius aligned with the system radius, no more gaps at the corners
- Fixed the loading arc animation
- Unified liquid-glass visuals; palette reduced to brand blue plus semantic colors
- Hardened installer, updated minisign signature and auto-update manifest

### v0.7.18
- Desktop pet shows in-progress step and plan progress
- Fixed the Devin Fast Context Unleash toggle

### v0.7.17
- Fast Context hooked into Devin CLI prompt rewriting

### v0.7.16
- Fixed Kiro text turns being treated as truncated and retried repeatedly
- grok-4.x now uses OpenAI Chat Completions per model protocol
- Upstream errors are now visible in the conversation

<details>
<summary>Earlier releases</summary>

### v0.7.5
- **Prompt caching across protocols**: fixed Devin / Windsurf multi-turn cache misses across Anthropic, OpenAI Chat Completions and OpenAI Responses
- **CA serial matching**: prevents a stale same-named CA from breaking IDE connections
- Improved Chinese web-search relevance

Full history: [Releases](https://github.com/HyperClockUp/Coday/releases).

</details>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=HyperClockUp/Coday&type=Date)](https://star-history.com/#HyperClockUp/Coday&Date)

If Coday saved you an afternoon of config wrangling, a **Star** is the best way to say thanks. It is also how the next person stuck on the same problem finds this repo.

## Feedback

Questions, feature requests or just a chat: scan to join the QQ group, or open an [Issue](https://github.com/HyperClockUp/Coday/issues).

<img src="docs/assets/qq-group.jpg" alt="QQ Feedback Group" width="200" />

## License

Proprietary. All rights reserved.
