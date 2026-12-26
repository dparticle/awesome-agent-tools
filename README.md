<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Awesome Agent Tools

> **Building an "AGI" out of the tools we already have.** No single agent is enough — one hits its quota, one cannot be reached from your phone, one forgets your project. This is the curated, continuously-verified map of the tools that patch those gaps, and of which ones have been overtaken.

**[中文说明](README.zh-CN.md)** · [Methodology](docs/METHODOLOGY.md) · [Elimination rules](docs/SUPERSEDE.md) · [Capability taxonomy](docs/TAXONOMY.md) · [Machine-readable index](data/index.json)

[![Tools](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdparticle%2Fawesome-agent-tools%2Fmain%2Fdata%2Findex.json&query=%24.counts.tools&label=tools&color=blue)](data/index.json)
[![Categories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdparticle%2Fawesome-agent-tools%2Fmain%2Fdata%2Findex.json&query=%24.counts.categories&label=categories&color=informational)](data/index.json)
[![Retired](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdparticle%2Fawesome-agent-tools%2Fmain%2Fdata%2Findex.json&query=%24.counts.retired&label=retired&color=critical)](data/graveyard.json)
[![Daily crawl](https://img.shields.io/badge/crawl-daily%20via%20GitHub%20Actions-2ea44f?logo=githubactions&logoColor=white)](.github/workflows/daily.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**196 tools** across **12 categories** · **74 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2026-12-26 11:01 UTC**

---

## How to read this list

Every entry was scored from its **README**, not its tagline. The columns mean something specific:

| Column | Meaning |
| --- | --- |
| **Setup** | 🟢 turnkey (installer or one-liner) · 🟡 needs config or a dependency · 🔴 expects you to build/self-host a stack |
| **OOTB** | Works after install with no source build, no server and at most trivial configuration. |
| **Non-dev** | A GUI or an explicit no-code story, and no server stack to run. ✅ means a non-programmer has a realistic path in. |
| **Stars** | Total stars, with observed stars/day where we have history. 🚀 marks a fast riser. |
| **Score** | 0-100 health score: popularity, momentum, maintenance, docs and accessibility. See [METHODOLOGY](docs/METHODOLOGY.md). |

**Tiers:** 🏆 Flagship · ✅ Recommended · 🔹 Notable · 👀 Watchlist

---

## Contents

- [Mobile](#mobile) — 35 tools
- [Sessions](#sessions) — 23 tools
- [Gateways](#gateways) — 18 tools
- [Memory & Sessions](#memory-sessions) — 21 tools
- [Isolation & Parallelism](#isolation-parallelism) — 24 tools
- [Billing](#billing) — 19 tools
- [Billing](#billing) — 15 tools
- [Parallelism](#parallelism) — 13 tools
- [Desktop UI](#desktop-ui) — 11 tools
- [Failover](#failover) — 8 tools
- [Security](#security) — 6 tools
- [Providers](#providers) — 3 tools
- [Cross-listed tools](#cross-listed-tools) — tools that span several categories
- [Challengers](#-challengers) — newer tools that may overtake an incumbent
- [The Graveyard](#-the-graveyard) — retired tools and why
- [Contributing](#contributing)

---

## Mobile

*Voice input*

Typing long prompts on a phone is painful.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Born from a Reddit thread and months of iteration, The Agency is a growing collection of meticulously crafted AI agent personalities. | 🟢 Turnkey | — | — | 178.2k 🚀 +209/d | **98** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 214.3k 🚀 +2670/d | **93** |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 276.3k 🚀 +254/d | **93** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 124.5k 🚀 +210/d | **89** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 44k 🚀 +1304/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 78.9k 🚀 +1273/d | **87** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 19.3k 🚀 +114/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 19.5k 🚀 +202/d | **86** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Paseo is an open source agentic development environment for desktop, mobile, web, and CLI. | 🟢 Easy | — | ✅ | 28.9k 🚀 +79/d | **79** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 16k 🚀 +79/d | **79** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.3k 🚀 +69/d | **78** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.6k 🚀 +42/d | **74** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12.2k 🚀 +53/d | **71** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5.2k 🚀 +56/d | **71** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.5k 🚀 +24/d | **69** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.2k 🚀 +17/d | **68** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7.2k 🚀 +24/d | **66** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +8/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Reuse your subscriptions. Sign in with the Claude, Codex, and Grok | 🟢 Easy · OOTB | ✅ | ✅ | 25.2k 🚀 +9/d | **63** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.8k 🚀 +5/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 15.9k 🚀 +5/d | **62** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.6k 🚀 +8/d | **62** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 2.8k 🚀 +10/d | **62** |
| ✅ **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Open in a browser on the host itself: run tarobot pair --browser, open the printed http://127.0.0.1: /#pair=... 1.11.5. | 🟢 Easy | — | — | 936 🚀 +23/d | **62** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.5k 🚀 +5/d | **61** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes your voice, asks a turn-based planning model what to do, checks every action against your policy, speaks th… | 🟢 Easy | — | — | 610 🚀 +7/d | **58** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 755 | **56** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Open-Source Agentic Development Environment (ADE) & Native AI Coding Workbench 9 Built-in IM Channel Bridges: Connect Bots directly to Feishu / Lark (CardKit 2.0 streaming), DingTalk (Stream Mode AI Card), WeCom Intelli… | 🟢 Easy | — | — | 325 🚀 +7/d | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Companion clients · You can build the web and iOS clients. Desktop · Verified on macOS. Linux and Windows support is in progress. | 🟡 Some setup | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Remote File Viewer with 5-Minute Ephemeral Cache — Click Markdown links (label, file:///...#L10-L20), inline code paths with line ranges (bridge.ts:160-170), or bare file path mentions in m… In-memory file previews. The… | 🟢 Easy | — | — | 345 | **55** |

**Also does this:** [golutra/golutra](https://github.com/golutra/golutra), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

*…and 5 more in [the full index](data/index.json).*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

> Born from a Reddit thread and months of iteration, The Agency is a growing collection of meticulously crafted AI agent personalities.

**Core problems it solves**

- **Multi-account switching** — *ll social strategy, multi-platform campaigns*
- **Automatic failover** — *atform Engineer API gateways & platforms Gateway design, versioning, rate limiting, developer portals*
- **Mobile access** — *rn web apps, pixel-perfect UIs, Core Web Vitals optimization*
- **Multi-agent orchestration** — *h agent becomes a skill in ~/.gemini/config/skills/agency- /.*
- **Parallel execution** — *plete example where 8 agents (Product Trend Researcher, Backend Architect, Brand Guardian, Growth Hacker, Support Responder, UX Researcher, Project S…*
- **API gateway / proxy** — *allocation, rightsizing, unit economics, budget & anomaly control*
- **Billing & metering** — *efronts Catalog, payments, checkout, orders on Drupal 10/11*
- **Memory & context**

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 1/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `brew install --cask msitarzewski/agency-agents/agency-agents`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Turnkey. install via Homebrew install, download a release binary; configure OAuth login flow, database dependency; no-code positioning

**Facts**

- Stars: **178,161** (+208.8/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [stablyai/orca](https://github.com/stablyai/orca)

> Open source.

**Core problems it solves**

- **Multi-account switching** — *- **Dictation**: press a shortcut and talk.*
- **Remote control** — *S Apple Silicon · macOS Intel · Windows (.exe) · Linux AppImage · All builds*
- **Mobile access**
- **Multi-agent orchestration**
- **Parallel execution** — *Docs → ### Git Integration Draft commit messages and pull requests from the diff, then send failing checks or PR review comments back to an agent to…*
- **Workspace isolation** — *lits the work, starts worker agents in their own workspaces, and brings their results back to you.*
- **Agent runtime** — *e desktop apps and external browsers.*
- **Self-hostable** — *rivacy & telemetry docs for what anonymous usage data Orca collects and how to opt out.*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `brew install --cask stablyai/orca/orca`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Turnkey. install via Homebrew install, native installer / package; GUI application

**Facts**

- Stars: **214,308** (+2669.8/day over 5d)
- Health score: **93/100**
- Documentation score: **56/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo
- *Why it is seeded: Run a fleet of parallel agents, each on your own subscription.*

#### [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills.

**Core problems it solves**

- **Remote control**
- **Mobile access**
- **Multi-agent orchestration** — *mations Built-in cron scheduler with delivery to any platform.*
- **Parallel execution** — *in cron scheduler with delivery to any platform.*
- **Model / provider routing** — *at logs you in via OAuth, sets Nous as your provider, and turns on the Tool Gateway.*
- **Session persistence** — *nRouter, OpenAI, your own endpoint, and many others.*
- **Memory & context** — *Command approval, DM pairing, container isolation*
- **Skills & plugins** — *y Telegram, Discord, Slack, WhatsApp, Signal, Home Assistant*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 15/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://hermesagent.com/install.sh | bash`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Turnkey. install via winget install, curl | sh installer; configure environment variables, config file; no-code positioning

**Facts**

- Stars: **276,328** (+253.8/day over 5d)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Cursor

#### [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

> Open-source orchestration for teams of AI agents.

**Core problems it solves**

- **Remote control**
- **Mobile access**
- **Multi-agent orchestration** — *people use to manage AI agents for work.*
- **Workspace isolation** — *ounded recovery handles supported failures and surfaces cases that need human action.*
- **Model / provider routing**
- **Usage analytics** — *hard-stops, and agent pause/resume/terminate.*
- **Session persistence**
- **Memory & context**

**Getting it running**

- Setup: 🟡 **Some setup** (friction 45/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx paperclipai@latest onboard --yes`
- Platforms mentioned: Linux, Web
- Some setup. install via npx one-liner; needs git clone (build from source), pnpm install/build; configure environment variables, config file; GUI application

**Facts**

- Stars: **124,484** (+209.6/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)

> Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine.

**Core problems it solves**

- **Automatic failover** — *uit and reopen Freefall, since macOS applies the permission only to a new launch.*
- **Model / provider routing** — *and in the app), and which models answer, then lists what to fix in plain words, with the exact System Settings page to open:*
- **API gateway / proxy**
- **Skills & plugins** — *se assets at https://github.com/walidboulanouar/freefall/releases, the one-line installer from https://walidboulanouar.github.io/freefall (the instal…*
- **Agent runtime** — *ans steps on your real screen and shows where it would act, and clicks nothing.*
- **MCP support** — *Every action logs observation, transport, inference, dispatch, app response and feedback time to local JSONL.*
- **Self-hostable** — *deepseek: DeepSeek Chat Completions, streamed with thinking off, e.g.*
- **GUI / desktop app** — *2026) ships for Mac, Windows and Linux.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 39/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via pip install, curl | sh installer; needs git clone (build from source), cmake build; configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **44,002** (+1303.6/day over 5d)
- Health score: **88/100**
- Documentation score: **69/100**
- License: MIT
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Cursor

</details>

## Sessions

*Session persistence*

Closing the laptop or losing connection kills a long-running agent session.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 2026-10-28 🚀 DeepTutor v1.7.0 is here! Partners and subagents — Consult live agents such as Claude Code, Codex, and Grok CLI, import past conversations, or run persistent Partners with their own memory, resources, and I… | 🟡 Some setup | — | — | 69.3k 🚀 +150/d | **89** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | It accepts stateless requests from MCP revision 2026-07-28 (including server/discover) and the initialize handshake from revisions 2025-03-26 to 2025-11-25. Only 2025-03-26 clients can send JSON-RPC batches. | 🟡 Some setup | — | — | 31.1k 🚀 +17/d | **67** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.3k 🚀 +23/d | **66** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt. | 🟢 Turnkey · OOTB | ✅ | — | 613 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 546 | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | Desktop, browser, network, and long-term memory — always on, even when your laptop is closed. | 🟡 Some setup | — | — | 2.9k | **56** |
| 🔹 **[golutra/golutra](https://github.com/golutra/golutra)** | CLI 兼容：golutra-agent、Claude Code、Antigravity CLI、Codex CLI、Grok CLI、PI、DeepSeek Harness、Hermes Agent、Gemini CLI、Cursor CLI、GitHub Copilot CLI、OpenCode、Qwen Code、OpenClaw，以及自定义 CLI DeepSeek Harness（命令 dsh-tui；官方 @deepsee… | 🟢 Easy | — | ✅ | 3.9k | **55** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 664 | **55** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 607 | **55** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 441 | **54** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.5k 🚀 +9/d | **53** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 2.4.1 — Bing's new ai-training/ai-grounding controls (from 1 Feb 2027; noarchive/nocache stop counting after 1 Mar 2027) and Google-Extended's grounding role, carried through every doc, pro… 2.2.1 — what Google publishe… | 🟢 Easy | — | — | 614 | **53** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 427 | **53** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 444 | **52** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Cross-IDE installers. Claude Code, OpenCode, Codex, GitHub Copilot, Augment Code capture observations; Cursor, Gemini CLI, Antigravity, IBM Bob are query-only (MCP search over memory captur… Web viewer. Read-only UI at… | 🟢 Turnkey · OOTB | ✅ | — | 681 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 556 | **49** |
| 🔹 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Plugin-first long-term memory for every agent platform. Corrections that stick. | 🟢 Easy | — | ✅ | 547 | **47** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Compress: Chunks are truncated to signatures + docstrings (or LLM-summarized if Ollama is running). | 🟡 Some setup | — | — | 476 | **47** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 450 | **38** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [future-agi/future-agi](https://github.com/future-agi/future-agi), [solo-agent/solo](https://github.com/solo-agent/solo)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

> 2026-10-28 🚀 DeepTutor v1.7.0 is here!

**Core problems it solves**

- **Multi-account switching** — *v1.5.8 — Memory: a real heap ceiling for the dev server, source installs serve a production build, bounded LLM client and index caches, and a keep-al…*
- **Automatic failover** — *new speech, media, search, and parsing providers.*
- **Multi-agent orchestration** — *ld versioned libraries with LlamaIndex, PageIndex, GraphRAG, or LightRAG, connect external knowledge sources, and learn beside documents, video, and…*
- **Workspace isolation** — *icy, adds an adaptive profile, and supports revocable device credentials with expiry and daily limits; authorized guardians can view reports, approve…*
- **Model / provider routing** — *Docker CORS recovery, DISABLESSLVERIFY across SDK providers, safer code-block citations, and optional Matrix E2EE add-on.*
- **Billing & metering** — *engine, visible truncation, and unfiltered provider choices.*
- **Usage analytics** — *Its searchable navigator links to independent pages: Personal covers Workspaces, Data migration, Appearance, and Usage statistics; Learning & convers…*
- **Session persistence** — *arer streaming conversations, persistent usage accounting, and recoverable archives with explicit permanent deletion.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run --rm --name deeptutor \`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via pip install, native installer / package; needs docker run, git clone (build from source); configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **69,278** (+150.2/day over 5d)
- Health score: **89/100**
- Documentation score: **81/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Copilot

#### [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)

> Save a decision in Claude Code and recall it in Codex.

**Core problems it solves**

- **Quota & usage management**
- **Multi-agent orchestration** — *er's current pricing before enabling it.*
- **Model / provider routing**
- **API gateway / proxy** — *UTOCOMPRESS=true; it can make a request for each captured observation, so check your provider's current pricing before enabling it.*
- **Billing & metering**
- **Session persistence** — *s and lessons searchable from the agent you are using now.*
- **Memory & context** — *changed, only new ones need summarizing.*
- **Skills & plugins** — *Memory is listed in the OpenAI plugin directory.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 41/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y @agentmemory/agentmemory@latest`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via npx one-liner, global npm install; needs docker run, git clone (build from source); configure environment variables, API key configuration; no code needed

**Facts**

- Stars: **31,124** (+17.2/day over 5d)
- Health score: **67/100**
- Documentation score: **73/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)

> Website: aimemory.sh

**Core problems it solves**

- **Workspace isolation** — *box/queue plus the on-start "you have mail" notice.*
- **Model / provider routing**
- **API gateway / proxy**
- **Memory & context** — *> Long-term memory for AI coding agents.*
- **Skills & plugins** — *IHOME when backing up or restoring a relocated Gemini CLI*
- **Agent runtime** — *> Long-term memory for AI coding agents.*
- **MCP support** — *--features management-ui and start serve --transport http*
- **Security & isolation**

**Getting it running**

- Setup: 🟡 **Some setup** (friction 46/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://github.com/akitaonrails/ai-memory/releases/latest/download/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Android, Web
- Some setup. install via Homebrew install, scoop install; needs docker run, git clone (build from source); configure environment variables, config.json/yaml/toml

**Facts**

- Stars: **17,324** (+22.6/day over 5d)
- Health score: **66/100**
- Documentation score: **71/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-25
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)

> Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt.

**Core problems it solves**

- **Multi-agent orchestration** — *d-context:00-onboard First time, or unsure what to do next.*
- **Memory & context** — *strator:01-sdlc chains them for you.*
- **Skills & plugins**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 16/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx @ai-driven-dev/cli@latest setup`
- Turnkey. install via npx one-liner

**Facts**

- Stars: **613** (+0.2/day over 5d)
- Health score: **57/100**
- Documentation score: **63/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

#### [scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)

> Local-first, source-backed long-term memory for AI coding and desktop assistants.

**Core problems it solves**

- **Workspace isolation** — *s and timed recording pauses*
- **Memory & context** — *Across 2,094 strictly sealed blind questions on three public benchmarks, single-pass automatic recall beats Naive RAG Top-6 by +23.5pp on MemoryAgent…*
- **GUI / desktop app** — *current drops to 0.0% on the synthetic dev gate, negated distractors stay at 0.0%, and strict causal timestamps (occurredat ...*

**Getting it running**

- Setup: 🟢 **Easy** (friction 22/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Platforms mentioned: Web
- Easy. install via pip install; configure database dependency

**Facts**

- Stars: **546** (+0.6/day over 5d)
- Health score: **57/100**
- Documentation score: **69/100**
- License: MIT
- Language: Python
- Last push: 2026-12-24

</details>

## Gateways

*API gateway / proxy*

Client tools speak one protocol but the upstream speaks another, or you must hide keys.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 113.6k 🚀 +121/d | **95** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Claude 5.6 models. Claude Opus 5.6 and Claude Sonnet 5.6 are available on Anthropic, Claude Code, Amazon Bedrock and Vertex AI. The default models stay the same. PR #23794 MCP over HTTP starts disabled. Turn it on with… | 🟢 Easy | — | — | 96.6k 🚀 +242/d | **94** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 329.3k 🚀 +653/d | **89** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | A compact pure-Rust headless 3D polyhedral modeling engine built for AI agents — native CLI, ~2.96 MB WASM, and 4-tool MCP server. | 🟢 Easy | — | — | 39k 🚀 +842/d | **88** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 6.1k 🚀 +476/d | **86** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Autonomous penetration testing that keeps its receipts. nginx and ARTEX both on the host (binary, ./start.sh): the peer is 127.0.0.1; start ARTEX | 🔴 Involved | — | — | 53.2k 🚀 +994/d | **85** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Easy | — | — | 6k 🚀 +265/d | **84** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.6k 🚀 +52/d | **75** |
| ✅ **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 5.4k 🚀 +63/d | **74** |
| ✅ **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 760 🚀 +68/d | **71** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k | **62** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k | **60** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | hand-edited files no longer break your memory, and pjm brief is faster. Small at session start: about 3,700 to 7,600 tokens, measured on nine real | 🟢 Turnkey · OOTB | ✅ | ✅ | 907 | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | Complete*: MCP Go aims to provide a full implementation of the core MCP specification Simple: Build MCP servers with minimal boilerplate | 🟡 Some setup | — | — | 9.3k | **58** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 422 🚀 +6/d | **54** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 504 | **52** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | Open AI agents and connect your client. The runner opens an outbound TLS WebSocket and exposes no inbound listener. | 🟢 Easy | — | — | 470 | **52** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **45** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [yetone/magpie](https://github.com/yetone/magpie), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [nexu-io/opengame](https://github.com/nexu-io/opengame), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) *(+19 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [nexu-io/open-design](https://github.com/nexu-io/open-design)

> OpenDesign is the 1st collaborative AI design agent workspace.

**Core problems it solves**

- **Mobile access** — *read your DESIGN.md and render in a sandboxed iframe.*
- **Model / provider routing** — ***No CLI installed?** The BYOK proxy at POST /api/proxy/{anthropic,openai,azure,google,ollama,senseaudio}/stream gives you the same loop (no process…*
- **API gateway / proxy** — *udio}/stream gives you the same loop (no process spawn) — paste baseUrl + apiKey + model, with presets for OpenAI, Atlas Cloud, Anthropic, Azure Open…*
- **Quota sharing / splitting**
- **Session persistence** — *e runtime adapters** for agents that OD launches directly.*
- **Skills & plugins** — *euse it for your next release, campaign, or update.*
- **Agent runtime** — *the generated project, then reuse it for your next release, campaign, or update.*
- **MCP support** — *next release, campaign, or update.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 29/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://open-design.ai/install.sh | sh -s <agent>`
- Platforms mentioned: macOS, Windows, Linux, iOS, Web
- Easy. install via npx one-liner, curl | sh installer; needs docker compose up, git clone (build from source); configure database dependency, database migration; one-click setup

**Facts**

- Stars: **113,582** (+121.2/day over 5d)
- Health score: **95/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

#### [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

> Created by Diego Souza

**Core problems it solves**

- **Quota & usage management** — *ons docs/OMNIROUTEPROVIDERFAILOVER.md*
- **Automatic failover** — *de Code, Cline, Continue, Cursor, Aider, OpenCode and more*
- **Mobile access** — *ed runtime.** A best-effort compatibility path lets bun install -g omniroute start on bun:sqlite, without the same support guarantee.*
- **Multi-agent orchestration** — *overy filters, per-key model pinning, the Nadir router and the LLMLingua compression sidecar.*
- **Workspace isolation** — *th The smallest reliable development loop for a PR docs/ops/CONTRIBUTIONGOLDENPATH.md*
- **Model / provider routing** — *ns also need a signed-in Copilot plan.*
- **API gateway / proxy** — *ps with an invite code get $50 more (checked 2026-11-28; free server, expect higher latency — best for testing, not production).*
- **Billing & metering** — *ded and reported docs/guides/COSTTRACKING.md*

**Getting it running**

- Setup: 🟢 **Easy** (friction 32/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl http://localhost:20128/v1/chat/completions \`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Easy. install via Homebrew install, global npm install; needs docker run, npm install/build; configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **96,561** (+242.0/day over 5d)
- Health score: **94/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [affaan-m/ECC](https://github.com/affaan-m/ECC)

> Use the guided setup or native plugin commands.

**Core problems it solves**

- **Automatic failover**
- **Multi-agent orchestration** — *the #plugins/devin suffix:*
- **Parallel execution**
- **Workspace isolation**
- **Model / provider routing** — *shims such as /tdd and /eval live in legacy-command-shims/ for explicit opt-in only.*
- **API gateway / proxy** — *eway remaps model names, configure that in Claude Code rather than in ECC.*
- **Session persistence** — *ions/ecc/, applyTo: globs)*
- **Memory & context** — *r debugging, before continuing feature work*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx ecc-universal@2.2.3 setup`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via npx one-liner, bunx one-liner; needs git clone (build from source), npm install/build; configure environment variables, API key configuration; GUI application

**Facts**

- Stars: **329,253** (+652.8/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)

> A compact pure-Rust headless 3D polyhedral modeling engine built for AI agents — native CLI, ~2.96 MB WASM, and 4-tool MCP server.

**Core problems it solves**

- **Agent runtime**
- **MCP support** — *ea, volume / sizex/y/z, deterministic features(part) geometric fact extraction (planes, bores/bosses, symmetry, min/p01/med wall thickness — cached l…*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 31/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y sculta-3d eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via npx one-liner, curl | sh installer; needs git clone (build from source), npm install/build; configure API token/secret

**Facts**

- Stars: **38,953** (+842.4/day over 5d)
- Health score: **88/100**
- Documentation score: **65/100**
- License: GPL-3.0
- Language: Rust
- Last push: 2026-12-25
- Works with: Claude Code, Codex, Cursor

#### [future-agi/future-agi](https://github.com/future-agi/future-agi)

> Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable.

**Core problems it solves**

- **Automatic failover** — *us any OpenAI-compatible provider, including models you host yourself.*
- **Model / provider routing** — *random search, and compare every trial with a diff.*
- **API gateway / proxy** — *random search, and compare every trial with a diff.*
- **Billing & metering**
- **Memory & context** — *for every model · Routing and fallbacks · Guardrails · Caching · Keys and budgets · Logs and analytics · Shadow experiments · MCP and A2A*
- **Agent runtime** — *eai/vercel, @traceai/mastra*
- **MCP support** — *allbacks · Guardrails · Caching · Keys and budgets · Logs and analytics · Shadow experiments · MCP and A2A*
- **Security & isolation** — *: use Future AGI from your editor or coding agent, for example to find and fix failing traces without leaving it.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 29/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `pip install -U "fi-instrumentation-otel>=1.5.0" traceai-openai openai`
- Platforms mentioned: Linux, Web
- Easy. install via pip install, native installer / package; needs git clone (build from source), npm install/build; configure API key configuration, sign-in required; no-code positioning

**Facts**

- Stars: **6,094** (+475.6/day over 5d)
- Health score: **86/100**
- Documentation score: **75/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-26

</details>

## Memory & Sessions

*Skills & plugins*

The base agent lacks your workflows; you need to extend it.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Agentic Awesome Skills is a library of 3,967+ installable skills for AI coding agents. | 🟢 Easy | — | — | 55.1k 🚀 +391/d | **93** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. type inserts sample text in a focused search field, text input or textarea. | 🟢 Easy | — | — | 133.7k 🚀 +367/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | Cinetic v3 is a motion design skill for coding agents. | 🟢 Turnkey · OOTB | ✅ | — | 13.3k 🚀 +151/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 7.6k 🚀 +125/d | **83** |
| 🏆 **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 33.1k 🚀 +189/d | **81** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.1k 🚀 +8/d | **67** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 10k 🚀 +55/d | **66** |
| ✅ **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 8k 🚀 +33/d | **63** |
| 🔹 **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 13k 🚀 +61/d | **60** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.7k 🚀 +25/d | **58** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **57** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 712 | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.1k | **54** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | Skills Manager is a modern desktop application designed to solve the fragmentation of AI assistant skills configurations. | 🟢 Turnkey · OOTB | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. | 🟡 Some setup | — | — | 1.3k | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | HashiCorp Agent Skills for Terraform and Packer. | 🟢 Easy · OOTB | ✅ | — | 962 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Author: Alireza Rezvani Created: September 16, 2025 Updated: December 17, 2025 (v2.7.0 - Tresor Workflow Framework) Quality: 9.7/10 (Exceptional) Repository: https://github.com/alirezarezvani/claude-code-tresor | 🔴 Involved | — | — | 794 | **48** |
| 🔹 **[lixiaolin94/skills](https://github.com/lixiaolin94/skills)** | A small collection of reusable skills for AI coding agents. Android 12 (API 31) or newer is the build target; the lowest working version has not been tested | 🟢 Turnkey · OOTB | ✅ | — | 774 | **48** |
| 🔹 **[neiii/bridle](https://github.com/neiii/bridle)** | Unified configuration manager for AI coding assistants. Thank you Kai for the help on GitHub Copilot CLI integration | 🟢 Easy | — | — | 443 | **47** |
| 🔹 **[pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent)** | Self-improvement skill for OpenClaw. | 🟢 Easy | — | — | 807 | **45** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [anomalyco/opencode](https://github.com/anomalyco/opencode), [affaan-m/ECC](https://github.com/affaan-m/ECC), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), [openfilm/openfilm](https://github.com/openfilm/openfilm), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [qybaihe/bla](https://github.com/qybaihe/bla), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) *(+31 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

> Agentic Awesome Skills is a library of 3,967+ installable skills for AI coding agents.

**Core problems it solves**

- **Mobile access** — *digest-pinned 0.1.7 archive byte-identical to commit a8818c3 with self-update disabled before first use (MIT-0).*
- **Multi-agent orchestration** — *ity, and mobile attack surfaces (MIT, docs-only — helper scripts, commands, engine, and research assets not bundled).*
- **Model / provider routing** — *ommerce, travel, jobs, local business, and structured web data workflows.*
- **Billing & metering** — *macswarm/ios-agent-kit**: Source for ios-build-and-test.*
- **Usage analytics** — *-focused Claude agent skills (MIT).*
- **Memory & context** — *tomic, interlinked knowledge stores with explicit hygiene, provenance, expiry, and secret-handling boundaries (MIT).*
- **Skills & plugins** — *# Agentic Awesome Skills AI Skills & AAS Core*
- **Agent runtime** — *# Agentic Awesome Skills AI Skills & AAS Core*

**Getting it running**

- Setup: 🟢 **Easy** (friction 23/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Easy. install via npx one-liner, pip install; needs npm install/build; configure API key configuration, OAuth login flow; one-click setup

**Facts**

- Stars: **55,124** (+391.0/day over 5d)
- Health score: **93/100**
- Documentation score: **84/100**
- License: MIT
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

> English · 한국어 · 简体中文 · Français · Deutsch

**Core problems it solves**

- **Skills & plugins** — *at skills/taste-skill/SKILL.md there.*
- **Agent runtime** — *English · 한국어 · 简体中文 · Français · Deutsch*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 31/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`
- Platforms mentioned: Windows, Linux, Web
- Easy. install via npx one-liner; needs git clone (build from source); configure API key configuration

**Facts**

- Stars: **133,714** (+366.8/day over 5d)
- Health score: **88/100**
- Documentation score: **46/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex

#### [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinetic v3 is a motion design skill for coding agents.

**Core problems it solves**

- **Skills & plugins** — *Watch with sound · 60 seconds · 1080p60 ·*
- **Agent runtime** — *Watch with sound · 60 seconds · 1080p60 ·*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx skills add Leonxlnx/cinetic --skill cinetic-studio`
- Turnkey. install via npx one-liner, pip install

**Facts**

- Stars: **13,310** (~151.2/day lifetime average)
- Health score: **85/100**
- Documentation score: **34/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-19
- Works with: Claude Code, Codex

#### [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)

> Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3.

**Core problems it solves**

- **Skills & plugins** — *ft, with skills on the right.*
- **Agent runtime** — *Give your coding agent **28 Blender skills** and **45 headless tools** to build scenes, animate, render and verify exports in **Blender 5.2 LTS and 5…*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 16/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx @el4cteo/blender-skills --project . --agent cursor --skills blender-core,blender-asset-qa`
- Turnkey. install via npx one-liner

**Facts**

- Stars: **7,613** (+124.8/day over 5d)
- Health score: **83/100**
- Documentation score: **39/100**
- License: MIT
- Language: Python
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)

> Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept.

**Core problems it solves**

- **Skills & plugins** — *ill folders, so that SKILL.md ends up at /anatomy/SKILL.md.*
- **Cross-agent support** — *Mentions Claude Code, Codex, OpenCode*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 40/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add wheresryan22/anatomy -g`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via npx one-liner; needs git clone (build from source), npm install/build; configure config.json/yaml/toml

**Facts**

- Stars: **33,148** (+189.4/day over 5d)
- Health score: **81/100**
- Documentation score: **58/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-10-18
- Works with: Claude Code, Codex, OpenCode

</details>

## Isolation & Parallelism

*Parallel execution*

Tasks run one at a time and you wait; parallelism cuts wall-clock time.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Behind it: Kajiyama, S. (2026). What Is Verification-Driven Coding? A Discipline for Not Trusting Generation. | 🟢 Easy · OOTB | ✅ | — | 18.8k 🚀 +102/d | **82** |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Understand your repository, from source code to the systems around it. Choose a local model. | 🔴 Involved | — | — | 50.4k 🚀 +32/d | **69** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35k 🚀 +14/d | **66** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.1k 🚀 +12/d | **66** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **60** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 694 | **60** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Easy | — | — | 1.4k 🚀 +6/d | **59** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Spec Kitty is an open-source CLI for turning product intent into a repo-native AI coding workflow: | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 347 | **57** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | A full-stack React template for multi-tenant SaaS with sign-in, organizations, and Stripe subscriptions. | 🔴 Involved | — | — | 23.7k (+5/d) | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | Big plans. Plan size predicts delivery. In an observational sample of 50 wishes, the share merged within 8h fell from 100% (n=9) for the smallest plans to 95% (n=19), 67% (n=12) and 30% (n=… Small, obvious edits. The ru… | 🟢 Turnkey · OOTB | ✅ | — | 352 | **56** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | English · 简体中文 · 日本語 | 🟢 Turnkey | — | — | 746 | **55** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | A coding agent needs to know where to look before it can make a change. | 🟢 Turnkey · OOTB | ✅ | — | 519 | **55** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | Hand work to Claude Code or OpenAI Codex and pick it up again with the evidence intact. | 🟢 Easy | — | — | 947 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 490 | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **53** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 751 | **52** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 984 | **47** |
| 🔹 **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | Dockside is a self-hosted platform for teams who want a devcontainer for every branch — isolated, browser-accessible, HTTPS-secured, and ready in seconds, on your own infrastructure. | 🔴 Involved | — | — | 325 | **47** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [stablyai/orca](https://github.com/stablyai/orca), [affaan-m/ECC](https://github.com/affaan-m/ECC), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [getpaseo/paseo](https://github.com/getpaseo/paseo), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork), [ftooling/fcode](https://github.com/ftooling/fcode), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [leepokai/Codync](https://github.com/leepokai/Codync) *(+15 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> You say what should change.

**Core problems it solves**

- **Parallel execution**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 22/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx ffmpeg-skill setup`
- Platforms mentioned: Windows, Web
- Easy. install via npx one-liner; configure environment variables

**Facts**

- Stars: **18,774** (+102.4/day over 5d)
- Health score: **82/100**
- Documentation score: **42/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)

> Understand your repository, from source code to the systems around it.

**Core problems it solves**

- **Multi-account switching** — *debase-memory-mcp install --hooks to re-enable them, or inspect the current preference with codebase-memory-mcp config get installhooks.*
- **Automatic failover** — *d without contacting support; and every teammate needs git lfs install; without it their checkout leaves a pointer file where the artifact should be,…*
- **Multi-agent orchestration** — *y and fail-open: it does not replace or block the requested tool call.*
- **Workspace isolation** — *oo, set config set watchnongit true (default false, read when the daemon starts): they are then checked on the same cadence with a file-tree scan tha…*
- **Memory & context** — *Understand your repository, from source code to the systems around it.*
- **Skills & plugins** — *- - .tar.gz (macOS/Linux) or .zip (Windows)*
- **Agent runtime** — *codebase-memory-mcp- - .tar.gz (macOS/Linux) or .zip (Windows)*
- **MCP support** — *# codebase-memory-mcp: local code intelligence for AI agents via MCP*

**Getting it running**

- Setup: 🔴 **Involved** (friction 64/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash`
- Platforms mentioned: macOS, Windows, Linux, Web
- Involved setup. install via pip install, curl | sh installer; needs kubectl apply, helm install; configure environment variables, config file

**Facts**

- Stars: **50,384** (+32.4/day over 5d)
- Health score: **69/100**
- Documentation score: **76/100**
- License: MIT
- Language: C
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)

> 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors!

**Core problems it solves**

- **Remote control** — *, docx, pdf, xlsx, mermaid, and more.*
- **Multi-agent orchestration** — *tasks, and delegates to **Teammate** agents via a built-in Team MCP Server.*
- **Parallel execution** — *results immediately without switching apps*
- **Workspace isolation** — *AionUi coordinates the team*
- **API gateway / proxy** — *tforms** — DeepSeek, MiniMax, Novita, OpenRouter, SiliconFlow, xAI, Ark (Volcengine), Poe*
- **Skills & plugins** — *eate and manage your own assistants and skills.*
- **Agent runtime** — *sable Excel (.xlsx/.xlsm/.csv)*
- **MCP support** — *- **No CLI tools to install** — the agent engine is built in - **No complex setup** — paste any API key to get started - **Full agent capabilities**…*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 2/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `brew install aionui`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via Homebrew install, download a release binary; configure API key configuration, sign-in required; one-click setup

**Facts**

- Stars: **35,032** (+13.8/day over 5d)
- Health score: **66/100**
- Documentation score: **63/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-11-05
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)

> (renders "CRATES.IO: INVALID").

**Core problems it solves**

- **Parallel execution** — *r worktree** — hashport template filter gives each worktree a unique port*
- **Workspace isolation** — *llent, and the biggest help is folks posting problems they perceive.*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `brew install worktrunk && wt config shell install`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via Homebrew install, winget install

**Facts**

- Stars: **13,149** (+11.8/day over 5d)
- Health score: **66/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-26
- Works with: Claude Code, Codex

#### [generalaction/emdash](https://github.com/generalaction/emdash)

> Emdash Classic is the open-source desktop app for running coding agents in parallel.

**Core problems it solves**

- **Parallel execution**
- **Workspace isolation**
- **Agent runtime** — *wnload · Docs · Releases · Discord · Contributing*
- **Self-hostable** — *Looking to run coding agents with your team, on your own infrastructure or in the cloud? See Emdash.*
- **GUI / desktop app**
- **Notifications**
- **Cross-agent support** — *Mentions Amp, Claude Code, Codex, Copilot*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 6/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via Homebrew install, native installer / package; configure database dependency; GUI application

**Facts**

- Stars: **6,408** (+4.0/day over 5d)
- Health score: **61/100**
- Documentation score: **43/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Qwen Code

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Turnkey | — | ✅ | 52.4k 🚀 +301/d | **92** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Codex API 服务集成 CLIProxyAPI，Codex Live WebRTC/sideband、Responses WebSocket 状态安全、canonical token accounting v2、Multi-Agent V2 兼容、Grok CLI 账号与 OAuth、Grok apply_patch 协议兼容，以及账号池错误分类与状态恢复边界参考其开源… runtimetarget: "antigravity"… | 🟢 Easy | — | — | 22.8k 🚀 +105/d | **85** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟡 Some setup | — | ✅ | 7.4k 🚀 +76/d | **74** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepseek-ai/dsh"] 更新为 ^0.3.0-rc.2；真实 Agent 后台 ig5_open 保持原生 live-Agent 归属，浏览器工作台（isWorkbenchUi）无模型 turn 改为 IG5 本地作业表跟踪；… DeepSeek Harness 版本兼容 — 声明范围… | 🟢 Turnkey | — | — | 5.4k 🚀 +36/d | **69** |
| ✅ **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | — | 5.5k 🚀 +43/d | **66** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-4.7 (cheap backup, $0.6/1M) glm/glm-5.1 (Cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.7k 🚀 +20/d | **64** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2026-12-22 ➖ Requesty — no longer free: inclusionAI Ling 3.1 Flash, Meta Muse Glimmer 30B, Mistral Leanstral 1.5 +1 more 2026-12-22 ➖ OpenRouter — no longer free: Inkling 2 Small, Particle-1, Ling 3.2 Flash +4 more | 🟢 Easy | — | — | 1.5k 🚀 +12/d | **61** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | Agent skills that make AI agents genuinely good at building mobile apps — studied against the top-grossing apps, finished to a simulator-verified bar. | 🟢 Easy | — | — | 6.5k 🚀 +38/d | **58** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 额度用完，接着跑。 支持多账号的 Agent 检测到额度耗尽后，可以自动切到有额度的账号。也可以把当前会话移交给其他 Agent。 会话接着聊。 终端里聊到一半的会话，一键接着聊，也可以在「设置 → 会话」导入全部历史会话。 | 🟢 Easy | — | — | 1.4k 🚀 +16/d | **57** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 3k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.3k | **54** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source app for the macOS menu bar and the Windows system tray that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Turnkey | — | ✅ | 540 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 460 🚀 +18/d | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 371 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 352 | **52** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | 本地 API：为 Codex 连接提供多账号、调度策略及独立访问密钥，支持模型范围和 Token 上限控制。 模型与配置：按客户端能力选择模型。 | 🟡 Some setup | — | — | 547 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 326 | **51** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 轻量本地运行：macOS/Linux、Python 3.11+，运行时无第三方 Python 依赖；凭据目录 700、文件 600。 官方登录流程：浏览器授权、设备码、API key 输入和 token 续期由本机官方 codex 处理。 | 🔴 Involved | — | — | 983 | **45** |

**Also does this:** [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [yetone/magpie](https://github.com/yetone/magpie)

> Claude Code on your ChatGPT Pro.

**Core problems it solves**

- **Multi-account switching** — *count can go through a proxy of its own.*
- **Quota & usage management** — *you-go keys and local models.*
- **Multi-agent orchestration** — ***Sync** Back up to a file, or sync machines over WebDAV (Nutstore, Nextcloud…), S3, or an encrypted GitHub repository backup*
- **Model / provider routing** — *r any agent from one list.*
- **API gateway / proxy** — *· Cloudflare Workers AI · GMI Cloud · Nebius Token Factory · Synthetic · ai& · Together · Fireworks · Fireworks Nexus · SiliconFlow · NVIDIA NIM · Mo…*
- **MCP support** — *ers it as a provider to every other agent.*
- **GUI / desktop app** — *f you use more than one agent, more than one provider, or more than one account.*
- **Cross-agent support** — *Mentions Claude Code, Cline, Codex, Copilot*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 11/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://usemagpie.ai/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via go install, curl | sh installer; configure API key configuration, config file; one-click setup

**Facts**

- Stars: **52,448** (+300.8/day over 5d)
- Health score: **92/100**
- Documentation score: **64/100**
- License: MIT
- Language: Go
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot
- *Why it is seeded: One place for every agent's model; pools accounts and reroutes models.*

#### [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)

> English · Portuguese (BR) · 한국어 · 简体中文

**Core problems it solves**

- **Multi-account switching** — *dy、CodeBuddy CN、Qoder、Qoder CN、Trae、TraeWork、Trae CN、TraeWork CN、Zed、ZCode、T3 Code、Orca 和 WorkBuddy AI，并支持多账号多实例并行运行。*
- **Quota & usage management** — *Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy、CodeBuddy CN、Qoder、Qoder CN、Trae、TraeWork、Trae CN、TraeWork CN、Zed、ZCode、T3 Code、Orca 和 WorkBuddy AI，并…*
- **Automatic failover** — *aude CLI 与 Claude Desktop Gateway 第三方供应商预设、模型映射，以及从会话 JSONL 汇总真实用量的方向参考：CC Switch*
- **Multi-agent orchestration**
- **Parallel execution** — *E 账号管理工具，目前支持 Antigravity IDE、Codex、GitHub Copilot、Windsurf、Kiro、Cursor、Grok CLI、CodeBuddy、CodeBuddy CN、Qoder、Qoder CN、Trae、TraeWork、Trae CN、TraeWork…*
- **Workspace isolation**
- **Model / provider routing** — *Codex API 服务**：在 **Grok CLI** 页面完成 OAuth 授权，再打开 **Codex → API 服务 → 添加账号**，按 **Grok** 筛选、勾选账号并保存。*
- **Multi-provider aggregation** — *어 · 🇧🇷 Português · 🇷🇺 Русский · 🇹🇷 Türkçe · 🇵🇱 Polski · 🇨🇿 Čeština · 🇸🇦 العربية · 🇻🇳 Tiếng Việt · 🇮🇩 Bahasa Indonesia*

**Getting it running**

- Setup: 🟢 **Easy** (friction 32/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `brew tap jlcodes99/cockpit-tools https://github.com/jlcodes99/cockpit-tools`
- Platforms mentioned: macOS, Windows, Linux
- Easy. install via Homebrew install, native installer / package; needs npm install/build; configure API key configuration, config.json/yaml/toml; GUI application

**Facts**

- Stars: **22,760** (+104.8/day over 5d)
- Health score: **85/100**
- Documentation score: **69/100**
- Language: Rust
- Last push: 2026-12-25
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

#### [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)

> 13 种界面语言：支持简体中文、繁體中文、English、Français、日本語、한국어、Deutsch、Español、Русский、Tiếng Việt、Português (BR)、Türkçe 与 ไทย，覆盖侧栏、菜单、弹窗、设置与 Swarm 面板，不改动聊天正文与代码块；支持本地 custom-i18n.json 自定义词典热重载。

**Core problems it solves**

- **Multi-account switching** — *CSS；扩展原生搜索以匹配历史对话正文、代码块和终端命令；右侧概览解析任务步骤、展示进度条、子智能体状态与当前额度，并在后台会话完成时显示任务栏未读计数。*
- **Quota & usage management** — *ertools 管理页（也可从标题栏快捷浮窗打开），汇总桌面端与 agy CLI 用量，支持 16 种显示币种实时汇率与中文 万/亿 单位；可选通过共享目录或 SSH 汇总多台设备的统计数据，不同步聊天正文。*
- **Automatic failover** — *），顶部可选显示当前项目与 Git 分支栏（Beta）。*
- **Remote control** — *名或重打包的 Antigravity.app，不再仅按文件名匹配 (PR #786)*
- **Multi-agent orchestration** — *外部子智能体修改文件时面板显示 (+0 -0) 的问题，改为从本地会话记录还原真实增删行数与改动差异；无法获取行数时显示操作类型，不再误报 (+0 -0)*
- **Workspace isolation**
- **Model / provider routing** — *配置 HTTP 或 SOCKS5 代理（无需全局 TUN），支持自动检测本机代理、连通性测试以及 Windows 桌面直启快捷方式。*
- **Quota sharing / splitting**

**Getting it running**

- Setup: 🟡 **Some setup** (friction 38/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. needs npm install/build; configure API key configuration; GUI application

**Facts**

- Stars: **7,435** (+75.6/day over 5d)
- Health score: **74/100**
- Documentation score: **58/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-25
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

#### [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)

> 一核四端 · 全自动 AI 开源逆向工程工作台

**Core problems it solves**

- **Quota & usage management** — *Electron UI/IPC 或多进程链可直接用 ig5appobserve 采集真实进程血缘与输出。*
- **Mobile access**
- **Multi-agent orchestration** — *截中指令断点）；Electron UI/IPC 或多进程链可直接用 ig5appobserve 采集真实进程血缘与输出。*
- **Workspace isolation** — *- **支柱 4 · OS 级 Unicorn 沙箱 + 桌面 Frida + Windows PE-sieve** — ig5emulate(mode="osemulate") 构建真实 Windows TEB/PEB/LDR + 导出表与 45+ Win32 API 沙箱及 Linux ELF…*
- **API gateway / proxy** — */汇编联动（Split ASM）、ImHex 风格多进制字节检视器、节段熵光谱条（Entropy Ribbon）与 Unpack Studio 交互面板*
- **Quota sharing / splitting** — *、dsh-tool-registry-native、ToolsService.getAll 与 sessionProjections.getProjections。*
- **Session persistence**
- **MCP support** — *无限五代（Infinite Gen 5 / IG5，仓库 dsh-infinite-gen-5） 是一套面向 DeepSeek Harness（DSH）、Claude Code、Google Antigravity（反重力）、OpenAI Codex CLI 及任意标准 MCP 客户端的全栈开源逆…*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 14/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, iOS, Android
- Turnkey. install via native installer / package; configure config.json/yaml/toml, database dependency; GUI application

**Facts**

- Stars: **5,372** (+36.0/day over 5d)
- Health score: **69/100**
- Documentation score: **67/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Cursor, Cline / Roo

#### [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)

> One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects

**Core problems it solves**

- **Multi-account switching** — *nd Supported Export Tools*
- **Quota & usage management**
- **Model / provider routing** — *and edit API keys across sites from one place.*
- **Billing & metering**
- **Usage analytics** — *lti-account scheduled polling, smart retry, and reward tracking*
- **Self-hostable** — *- **Self-hosted admin backends & AI gateways**: OmniRoute, CLIProxyAPI, New API, Magpie, Sub2API, gpt-load, AxonHub, Claude Code Hub, Octopus, Veloer…*
- **Notifications** — *API compatibility before configuring your client.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor, Gemini CLI*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 47/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Linux, Android, Web
- Some setup. configure API key configuration, sign-in required; one-click setup

**Facts**

- Stars: **5,535** (+42.8/day over 5d)
- Health score: **66/100**
- Documentation score: **65/100**
- License: AGPL-3.0
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Cline / Roo

</details>

## Billing

*Billing & metering*

When several people share capacity, usage must be measured and charged accurately.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 164.2k 🚀 +250/d | **94** |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 84.1k 🚀 +158/d | **92** |
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES · 🇪🇬 العربية | 🟢 Easy | — | ✅ | 14.2k 🚀 +243/d | **88** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 6.6k 🚀 +368/d | **82** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 14.2k 🚀 +128/d | **81** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 7.8k 🚀 +82/d | **78** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 48.2k 🚀 +63/d | **74** |
| ✅ **[ftooling/fcode](https://github.com/ftooling/fcode)** | Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. | 🟢 Turnkey | — | — | 354 🚀 +44/d | **63** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 970 | **56** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 738 | **54** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 919 | **50** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | Open-source TypeScript runtime (Apache-2.0) for persistent AI agents: Hybrid memory and character files, pre-commit false-premise checks, and multi-agent teams under spend caps. | 🔴 Involved | — | — | 700 | **50** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | An MCP server that enables AI assistants like Claude to interact with Odoo ERP systems. | 🟡 Some setup | — | — | 425 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | Comp AI CRM is an open source, CRM designed for AI agents. Under Authorised redirect URIs, add http://localhost:3001/api/auth/callback/google. | 🔴 Involved | — | — | 12.5k | **48** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 483 | **48** |

**Also does this:** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [PopostAI/popost](https://github.com/PopostAI/popost), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [wangzan101/Mika](https://github.com/wangzan101/Mika), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [decolua/9router](https://github.com/decolua/9router) *(+12 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

> Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files.

**Core problems it solves**

- **Multi-account switching** — *- **Accounts (Beta)** — Sign in to multiple accounts across Claude, GitHub Copilot, ChatGPT, xAI (Grok), Kimi Code, Antigravity, WorkBuddy, CodeBuddy…*
- **Automatic failover** — *ools and Claude Desktop, so nothing you had configured is lost.*
- **Parallel execution**
- **Model / provider routing** — *- **Third-party providers for Claude Desktop** — Connect directly to Anthropic-compatible endpoints; for non-Claude models, choose "Model Mapping" to…*
- **Multi-provider aggregation** — *### The All-in-One Manager for Claude Code, Claude Desktop, Codex, Gemini CLI, Grok Build, OpenCode, OpenClaw, Hermes Agent, Pi, MiniMax Code, Kimi C…*
- **API gateway / proxy** — *and it reconnects the next time CC Switch starts.*
- **Billing & metering** — *ch turn did, which files changed, and which step failed, all at a glance*
- **Usage analytics** — *can also be enabled or disabled all at once per tool; providers, MCP servers, and prompts are edited full-page in the content area, and you're warned…*

**Getting it running**

- Setup: 🟢 **Easy** (friction 23/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `brew install --cask cc-switch`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via Homebrew install, native installer / package; configure environment variables, config file; one-click setup

**Facts**

- Stars: **164,167** (+250.0/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot
- *Why it is seeded: The incumbent all-in-one provider/account switcher for Claude Code, Codex and friends.*

#### [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand.

**Core problems it solves**

- **Parallel execution** — *board a brand once, save the result as a named profile, then add a .diagram-design marker containing profile: to each client project.*
- **Billing & metering** — *ram and problem investigation; Timeline covers route strip.*
- **Skills & plugins** — *skills/diagram-design/SKILL.md, and installs the whole skill (references/, assets/, scripts/) into every host root you select, including Cursor's:*
- **MCP support** — *arding can update references/style-guide.md; profile commands can read and save profiles under ~/.diagram-design/profiles/; and a project can contain…*
- **Team collaboration**
- **Cross-agent support** — *Mentions Amp, Claude Code, Cline, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 27/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add cathrynlavery/diagram-design`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via npx one-liner, pip install; needs git clone (build from source); configure OAuth login flow, database dependency; beginner-friendly

**Facts**

- Stars: **84,113** (+157.6/day over 5d)
- Health score: **92/100**
- Documentation score: **73/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)

> 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES · 🇪🇬 العربية

**Core problems it solves**

- **Billing & metering** — *hinese AI models—generate animated and stick-figure clips with Seedance (from $0.028/s at 480p) or MiniMax H3, plus DeepSeek, GLM, Kimi, and Qwen.*
- **MCP support** — *roduct ads? Drop in a reference or idea: top AI video models, one subscription, consistent characters.*
- **Self-hostable** — *with reusable assets; precise timeline pacing, layout control, and easy local fine-tuning.*
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 29/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Platforms mentioned: Linux, Web
- Easy. configure environment variables; GUI application

**Facts**

- Stars: **14,165** (+242.8/day over 5d)
- Health score: **88/100**
- Documentation score: **73/100**
- License: MIT
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Cursor

#### [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)

> 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES

**Core problems it solves**

- **Multi-agent orchestration**
- **Billing & metering**
- **Usage analytics** — *one research idea take five shapes and feed the next edition.*
- **Agent runtime** — *eo models (Sora/Runway) or Remotion/Manim?*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 39/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add doorlessai/explainer-video`
- Platforms mentioned: macOS, Linux
- Some setup. install via npx one-liner; needs git clone (build from source), npm install/build; configure database dependency, server/reverse-proxy setup; tutorial-style docs

**Facts**

- Stars: **6,578** (+368.0/day over 5d)
- Health score: **82/100**
- Documentation score: **56/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Cursor, Droid

#### [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)

> 244 pixel art effects and animations, every one a small piece of code.

**Core problems it solves**

- **Billing & metering** — *iming is plain data: read slash.act, or meta.pixelfx.act in a sprite sheet's*
- **Skills & plugins** — *e) gives you each part drawn on its own.*
- **Agent runtime**

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 16/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npm i -g @patchgg/cli      # or: curl -fsSL https://patch.gg/install.sh | sh`
- Platforms mentioned: Windows, Web
- Turnkey. install via curl | sh installer

**Facts**

- Stars: **14,170** (+127.8/day over 5d)
- Health score: **81/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

</details>

## Parallelism

*Agent runtime*

This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | Give any AI model or coding agent native desktop eyes and hands on Linux, macOS, and Windows. | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.4k 🚀 +586/d | **89** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 160.5k 🚀 +109/d | **88** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 90.3k 🚀 +204/d | **83** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Develop ideas with context and review documents with fresh eyes. | 🟡 Some setup | — | — | 28.3k 🚀 +104/d | **80** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 11.3k 🚀 +64/d | **75** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.3k 🚀 +46/d | **72** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.7k 🚀 +31/d | **68** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Give Fast Anything a command that feels slow. | 🟢 Easy | — | — | 8.3k 🚀 +37/d | **66** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, and Grok Build from one another. | 🟢 Turnkey | — | ✅ | 344 🚀 +6/d | **58** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.8k 🚀 +27/d | **57** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Claude Codeは仕様駆動の夢を見ない (Speaker Deck, Japanese) Kiroの仕様書駆動開発プロセスをClaude Codeで徹底的に再現した (Zenn, Japanese) | 🟢 Easy | — | — | 3.8k | **55** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 576 | **52** |
| 🔹 **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | An advanced Distributed Automation Platform for high-concurrency account registration and full-lifecycle inventory management. | 🟡 Some setup | — | — | 1.4k | **49** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [stablyai/orca](https://github.com/stablyai/orca), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [anomalyco/opencode](https://github.com/anomalyco/opencode), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi), [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain), [slopus/happy](https://github.com/slopus/happy), [leepokai/Codync](https://github.com/leepokai/Codync), [generalaction/emdash](https://github.com/generalaction/emdash) *(+20 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [lymvista/DeskDive](https://github.com/lymvista/DeskDive)

> Give any AI model or coding agent native desktop eyes and hands on Linux, macOS, and Windows.

**Core problems it solves**

- **Agent runtime** — *rectly to MIT-SHM, ScreenShot2, ScreenCaptureKit, and Win32 with click-through HUD overlays and zero CUDA required by default.*
- **MCP support** — *Shot2, ScreenCaptureKit, and Win32 with click-through HUD overlays and zero CUDA required by default.*
- **Self-hostable** — *re agentshell across 14 named CLIs + custom (each CLI keeps its own auth and permissions; dsh has no connect dsh command and works as a preset or man…*
- **GUI / desktop app** — *5 roles OpenAI models only*
- **Cross-agent support** — *Mentions Claude Code, Cline, Codex, Copilot*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://deskdive.dev/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, cargo install; configure API key configuration; GUI application

**Facts**

- Stars: **6,441** (~585.5/day lifetime average)
- Health score: **89/100**
- Documentation score: **71/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-25
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

#### [anthropics/claude-code](https://github.com/anthropics/claude-code)

> Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands.

**Core problems it solves**

- **Agent runtime** — *Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, e…*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://claude.ai/install.sh | bash`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via Homebrew install, winget install; needs npm install/build

**Facts**

- Stars: **160,514** (+109.2/day over 5d)
- Health score: **88/100**
- Documentation score: **36/100**
- Language: TypeScript
- Last push: 2026-12-25
- Works with: Claude Code
- *Why it is seeded: The reference agentic coding tool.*

#### [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

> A coding-agent skill that turns your agent into a security auditor.

**Core problems it solves**

- **Multi-agent orchestration** — *dit also needs a sandbox for target code, described below.*
- **Skills & plugins** — *ild your own vulnerability harness.*
- **Agent runtime** — *t proof: the default audit runs no code.*
- **GUI / desktop app** — *tor-spend hunting classes*
- **Notifications** — *LOUD-AND-DEPLOYMENT.md IAM, infrastructure-as-code, container, serverless, ingress, and runtime-configuration hunting classes*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, OpenCode*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 56/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Windows, Linux, Web
- Some setup. needs git clone (build from source); configure database dependency, database migration; no-code positioning

**Facts**

- Stars: **90,315** (+204.4/day over 5d)
- Health score: **83/100**
- Documentation score: **48/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-17
- Works with: Claude Code, Codex, OpenCode, Copilot

#### [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)

> Develop ideas with context and review documents with fresh eyes.

**Core problems it solves**

- **Multi-agent orchestration** — *t the corresponding specialist in the skill picker.*
- **Agent runtime** — *l request review later found that a chart had lost its standard actions and that the code changed a protected stylesheet.*
- **Notifications** — *ifference, you decide whether to update the document or the code.*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 39/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Web
- Some setup. needs npm install/build

**Facts**

- Stars: **28,317** (+103.8/day over 5d)
- Health score: **80/100**
- Documentation score: **44/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex

#### [openfilm/openfilm](https://github.com/openfilm/openfilm)

> OpenFilm turns any coding agent into a video agent, with editors to change anything it makes.

**Core problems it solves**

- **Skills & plugins** — *d ffmpeg), then ask for a film:*
- **Agent runtime**
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 9/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npx skills add openfilm/openfilm`
- Platforms mentioned: macOS, Windows, Web
- Turnkey. install via npx one-liner; GUI application

**Facts**

- Stars: **11,344** (+63.8/day over 5d)
- Health score: **75/100**
- Documentation score: **47/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex

</details>

## Desktop UI

*GUI / desktop app*

Terminal-only tools shut out people who do not live in a shell.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 236.5k 🚀 +306/d | **90** |
| 🏆 **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | Push you to apply below 4.0/5. It will tell you not to. You can override it, and it will say so. Without an AI CLI: standalone Gemini, Ollama and OpenAI-compatible scripts evaluate a JD on their own. | 🟡 Some setup | — | — | 90.7k 🚀 +189/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 14.7k 🚀 +154/d | **87** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 33.4k 🚀 +385/d | **85** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | The IDE you know, rebuilt in Rust. | 🟢 Turnkey · OOTB | ✅ | — | 17.2k 🚀 +265/d | **85** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.7k 🚀 +25/d | **62** |
| 🔹 **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MR Office is an AI office suite for real files: Word, Excel, PowerPoint and PDF, on the web and in a free desktop app, with an AI beside every document and live co-editing. | 🟢 Easy | — | ✅ | 4.5k 🚀 +24/d | **61** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 530 | **56** |
| 🔹 **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Run Claude Code, Codex, Kimi, OpenCode, Hermes and 22 other coding agents from each other from MCP. | 🟢 Easy | — | — | 415 | **55** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | An open-source call center where a voice model answers inbound calls, transfers them to human agents when needed, and runs outbound campaigns. | 🟡 Some setup | — | — | 1.1k 🚀 +10/d | **53** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 867 | **52** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [yetone/magpie](https://github.com/yetone/magpie), [openai/codex](https://github.com/openai/codex), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [nexu-io/opengame](https://github.com/nexu-io/opengame) *(+31 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [anomalyco/opencode](https://github.com/anomalyco/opencode)

> curl -fsSL https://opencode.ai/v2/install | bash

**Core problems it solves**

- **Multi-agent orchestration** — *alysis and code exploration*
- **Agent runtime** — *The open source AI coding agent.*
- **GUI / desktop app**

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://opencode.ai/v2/install | bash`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via Homebrew install, curl | sh installer; GUI application

**Facts**

- Stars: **236,471** (+306.2/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-26
- Works with: OpenCode
- *Why it is seeded: Open-source terminal agent with broad provider support.*

#### [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)

> So I built the filter I&nbsp;needed.

**Core problems it solves**

- **Model / provider routing** — *says the same in longer words.*
- **API gateway / proxy** — *says the same in longer words.*
- **Skills & plugins** — *d seeded reminders (followup-cadence.mjs, followup-seed.mjs); turn them off with follow_ups.enabled: false in config/profile.yml; employer reply clas…*
- **GUI / desktop app** — *terminal dashboard lets you browse your pipeline visually:*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor, OpenCode*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 49/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx @santifer/career-ops init`
- Platforms mentioned: Windows, Linux, Web
- Some setup. install via npx one-liner, native installer / package; needs git clone (build from source), npm install/build; configure environment variables, config file

**Facts**

- Stars: **90,727** (+188.8/day over 5d)
- Health score: **90/100**
- Documentation score: **74/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Cursor

#### [microsoft/FreeHand](https://github.com/microsoft/FreeHand)

> An agent harness that leaves the decisions to the model.

**Core problems it solves**

- **Model / provider routing**
- **Skills & plugins**
- **MCP support** — *ner or VM: docs/container.md.*
- **GUI / desktop app** — *ades a uv installation there.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Gemini CLI*

**Getting it running**

- Setup: 🟢 **Easy** (friction 33/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via pip install, curl | sh installer; needs git clone (build from source), npm install/build; configure environment variables, API key configuration; GUI application

**Facts**

- Stars: **14,735** (+154.0/day over 5d)
- Health score: **87/100**
- Documentation score: **65/100**
- License: MIT
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot

#### [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)

> 99 film styles for your coding agent.

**Core problems it solves**

- **Model / provider routing** — *e Opus 5.5, apart from two styles contributed from outside: Memphis Diorama by @EianLu and Crayon World 3D by @2nd1st.*
- **Agent runtime**
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 44/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Linux
- Some setup. needs git clone (build from source); GUI application

**Facts**

- Stars: **33,435** (+385.0/day over 5d)
- Health score: **85/100**
- Documentation score: **58/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-11-26
- Works with: Claude Code, Codex

#### [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)

> The IDE you know, rebuilt in Rust.

**Core problems it solves**

- **GUI / desktop app** — *https://github.com/user-attachments/assets/234dd54c-1255-4b3a-b35c-533d78d737c0 OpenIDEA brings the IntelliJ IDEA way of working — its keymap, its to…*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 15/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `brew install --cask l0ng-ai/tap/openidea`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via Homebrew install; configure database dependency; no-code positioning

**Facts**

- Stars: **17,229** (~265.1/day lifetime average)
- Health score: **85/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-26

</details>

## Failover

*Automatic failover*

When one account or provider dies, work should continue on the next one instead of stopping.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 140.1k 🚀 +129/d | **89** |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 11.4k 🚀 +747/d | **86** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 9k 🚀 +45/d | **73** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +5/d | **61** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Each hook is approved. Codex stores each approval as a trusted_hash under [hooks.state]. Approving them in an interactive codex session is expected to write these (inferred: the #345 check… Subagents get sharper context… | 🟡 Some setup | — | — | 5.6k | **60** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.5k 🚀 +27/d | **55** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 570 | **49** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops), [microsoft/FreeHand](https://github.com/microsoft/FreeHand), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [cloveric/tarobird](https://github.com/cloveric/tarobird), [nejib1/Free-LLM](https://github.com/nejib1/Free-LLM), [data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development) *(+6 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [openai/codex](https://github.com/openai/codex)

> If you want Codex in your code editor (VS Code, Cursor, Windsurf), install in your IDE.

**Core problems it solves**

- **Multi-account switching** — *inux-musl), so you likely want to rename it to codex after extracting it.*
- **Automatic failover** — *the following on Mac or Linux to install Codex CLI:*
- **Agent runtime** — *Codex CLI is a coding agent from OpenAI that runs locally on your computer.*
- **GUI / desktop app** — *Codex CLI is a coding agent from OpenAI that runs locally on your computer.*
- **Cross-agent support** — *Mentions Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 12/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://chatgpt.com/codex/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via Homebrew install, curl | sh installer; needs npm install/build; configure API key configuration, sign-in required; GUI application

**Facts**

- Stars: **140,110** (+129.0/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-26
- Works with: Codex, Cursor
- *Why it is seeded: OpenAI's local coding agent.*

#### [PopostAI/popost](https://github.com/PopostAI/popost)

> Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy.

**Core problems it solves**

- **Automatic failover** — *I agents, including Codex, Claude Code (CC), DSH, and WorkBuddy.*
- **Model / provider routing** — *written permission from CLIPCAT AI LTD.*
- **Billing & metering**
- **Skills & plugins** — *WorkBuddy, DSH, Gemini CLI, Cursor, OpenCode, Qwen Code, Kimi Code, Copilot CLI, Kiro, Trae, Qoder, Antigravity, Hermes and more.*
- **Self-hostable**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 15/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npm install -g popost && popost install — help me install Popost and remake viral content.`
- Platforms mentioned: Linux, Web
- Turnkey. install via global npm install, native installer / package; needs npm install/build; configure API key configuration; one-click setup

**Facts**

- Stars: **11,436** (+747.2/day over 5d)
- Health score: **86/100**
- Documentation score: **45/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)

> An agent skill that finds where a photo was taken — and shows its work.

**Core problems it solves**

- **Automatic failover** — *the complete skill folder, including data/ and the helper modules in scripts/.*
- **Skills & plugins** — *dard Agent Skill: one folder holding SKILL.md, scripts/, references/ and data/.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add Oldcircle/geo-sleuth`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, uvx one-liner; needs git clone (build from source)

**Facts**

- Stars: **9,023** (+44.8/day over 5d)
- Health score: **73/100**
- Documentation score: **75/100**
- License: MIT
- Language: Python
- Last push: 2026-12-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)

> English · 简体中文 · 日本語

**Core problems it solves**

- **Automatic failover** — *mands and access to secrets such as SSH keys and .env files before the tool call runs.*
- **Agent runtime** — *tallation, configuration, reference material, guides, and the security model.*
- **GUI / desktop app** — *ks secret access to SSH keys, .env files, ~/.aws, and coding-CLI credentials, from the shell and from the agent's file tools.*
- **Cross-agent support** — *Mentions Amp, Claude Code, Codex, Copilot*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 15/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npx -y cc-safety-net@latest install`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via npx one-liner; configure config file; GUI application

**Facts**

- Stars: **2,294** (+5.2/day over 5d)
- Health score: **61/100**
- Documentation score: **57/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)

> 🌐 English | 日本語 | 中文 | 한국어

**Core problems it solves**

- **Automatic failover** — *r goals (the ShardMind wizard does this for you).*
- **Multi-agent orchestration** — */scripts/ and the commands in .claude/commands/ are agent-agnostic — pure Markdown, TypeScript, and shell with no SDK dependencies.*
- **Memory & context**
- **Skills & plugins** — *A custom skill in .claude/skills/qmd/ that teaches the agent to use QMD semantic search proactively — before reading files, before creating notes (to…*
- **Agent runtime** — *erything still works — the agent falls back to grep and the Obsidian CLI, and the MCP server entry is skipped with a harmless warning.*
- **MCP support** — *en the conversation touches a listed topic.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 58/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm install -g shardmind`
- Platforms mentioned: Windows, Linux, iOS, Web
- Some setup. install via global npm install; needs git clone (build from source), npm install/build; configure config.json/yaml/toml, database dependency

**Facts**

- Stars: **5,635** (+3.6/day over 5d)
- Health score: **60/100**
- Documentation score: **81/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Copilot

</details>

## Security

*Security & isolation*

Agents run arbitrary code and hold credentials; blast radius must be contained.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | A chat ends with an answer. | 🟡 Some setup | — | — | 10.4k | **64** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **52** |
| 🔹 **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | The World's First Git for AI Agent Memory | 🔴 Involved | — | — | 635 | **51** |
| 🔹 **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | aide, AI+IDE. Self-hosted AI workspace for developers and engineers. Bring your own models, work with local or SSH projects, and automate coding and project workflows with AI agents, plugins, skills, and MCP. Keep your… | 🟡 Some setup | — | — | 611 | **50** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 499 | **47** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | Tag local AI agents into Slack threads, with local execution, visible progress, approvals, audit trails, and pluggable agent runtimes. | 🟡 Some setup | — | — | 449 | **41** |

**Also does this:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [future-agi/future-agi](https://github.com/future-agi/future-agi), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [getpaseo/paseo](https://github.com/getpaseo/paseo), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [Nexting-ai/nexting](https://github.com/Nexting-ai/nexting), [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote), [crshdn/mission-control](https://github.com/crshdn/mission-control), [labsai/EDDI](https://github.com/labsai/EDDI) *(+5 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)

> A chat ends with an answer.

**Core problems it solves**

- **Mobile access**
- **Multi-agent orchestration** — *ide a team workspace and adds what they don't have: issues that flow from request to execution to sign-off, independent AI review, plugin review and…*
- **Parallel execution** — *The requester and the assignee or their agent A request goes to a colleague, their agent does the work, the requester signs off*
- **Billing & metering** — *ose requests to its operator.*
- **Skills & plugins** — *it it for review and publish it to the team catalog.*
- **Agent runtime** — *sn't stay in one person's chat history.*
- **Security & isolation** — *and adds the layer they don't have: one shared issue pool from request to sign-off, acceptance criteria built into every issue, an independent AI rev…*
- **Self-hostable** — *Runners and skills are not a general-purpose sandbox: actual isolation depends on the harness and your environment.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 42/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via native installer / package; needs git clone (build from source); configure API key configuration, sign-in required; GUI application

**Facts**

- Stars: **10,359** (+2.6/day over 18d)
- Health score: **64/100**
- Documentation score: **85/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-26
- Works with: Codex, OpenCode, Qwen Code

#### [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)

> Pro Workflow gives Claude Code a searchable record of your coding decisions.

**Core problems it solves**

- **Memory & context**
- **Security & isolation**
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 40/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add rohitg00/pro-workflow --skill session-handoff --agent codex`
- Platforms mentioned: Linux
- Some setup. install via npx one-liner; needs git clone (build from source), npm install/build; configure database dependency

**Facts**

- Stars: **2,994** (+0.0/day over 7d)
- Health score: **52/100**
- Documentation score: **31/100**
- Language: JavaScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Cursor

#### [matrixorigin/memoria](https://github.com/matrixorigin/memoria)

> The World's First Git for AI Agent Memory

**Core problems it solves**

- **Workspace isolation**
- **Memory & context**
- **MCP support** — *rences, facts, and decisions persist across sessions*
- **Security & isolation**
- **Self-hostable** — *conversation and start a new one with hermes.*
- **Cross-agent support** — *Mentions Codex, Cursor, Gemini CLI*

**Getting it running**

- Setup: 🔴 **Involved** (friction 63/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -sSL https://raw.githubusercontent.com/matrixorigin/Memoria/main/scripts/install.sh | bash`
- Platforms mentioned: Linux
- Involved setup. install via curl | sh installer; needs docker compose up, kubectl apply; configure API key configuration, sign-in required; one-click setup

**Facts**

- Stars: **635** (+0.8/day over 5d)
- Health score: **51/100**
- Documentation score: **68/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-26
- Works with: Codex, Gemini CLI, Cursor

#### [skyelan1999/aide](https://github.com/skyelan1999/aide)

> aide.

**Core problems it solves**

- **Workspace isolation** — *用插件扩展专业能力；开发者从 AGENTS.md 和开发流程进入。*
- **Skills & plugins** — *文件与资料 本地与 SSH/SFTP 工作区、引用的可见/只读/可写控制、Markdown 编辑与历史、可解析文档和图片附件*
- **Security & isolation** — *### AI + IDE：把项目、模型、工具与执行过程放进同一个工作台。*
- **Self-hostable**
- **Team collaboration**
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Linux
- Some setup. needs git clone (build from source); configure API key configuration

**Facts**

- Stars: **611** (+0.4/day over 5d)
- Health score: **50/100**
- Documentation score: **58/100**
- License: MIT
- Language: Go
- Last push: 2026-12-26
- Works with: Claude Code, Codex

#### [Justin0504/Aegis](https://github.com/Justin0504/Aegis)

> Every tool call.

**Core problems it solves**

- **Model / provider routing** — *type, same decision merger, same audit / sink / transparency-log fan-out as built-ins.*
- **Billing & metering**
- **Usage analytics** — *day behavioral profile per agent*
- **MCP support** — *row and the call itself one click away.*
- **Security & isolation** — *AEGIS is the missing layer: a pre-execution firewall that sits between your agent and its tools, classifies every call in real time, enforces policie…*
- **Self-hostable** — *Engineers Develop Tools to Audit and Monitor AI Agents (Aug 2026)*
- **Team collaboration** — *nce) via OpenAI/Anthropic/Gemini*
- **GUI / desktop app**

**Getting it running**

- Setup: 🟡 **Some setup** (friction 44/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://aegistraces.com/install | sh`
- Platforms mentioned: macOS, Windows, Linux
- Some setup. install via pip install, curl | sh installer; needs docker compose up, kubectl apply; configure environment variables, API key configuration; no code needed

**Facts**

- Stars: **499** (~1.7/day lifetime average)
- Health score: **47/100**
- Documentation score: **59/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-10-31
- Works with: Claude Code

</details>

## Providers

*Multi-provider aggregation*

Many subscriptions and API keys are scattered; you want one endpoint for all of them.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.8k 🚀 +23/d | **61** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation. | 🟢 Easy | — | — | 984 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams. | 🟡 Some setup | — | — | 594 | **40** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

<details>
<summary><b>Why these tools — 3 detailed breakdowns</b></summary>

#### [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)

> The unified interface for agent harnesses.

**Core problems it solves**

- **Model / provider routing** — *These credentials sign you into the Console.*
- **Multi-provider aggregation** — *The unified interface for agent harnesses.*
- **Session persistence** — *s, retrieve results, and switch harnesses through one API.*
- **MCP support** — *u can tap an answer or reply in your own words.*
- **Self-hostable** — *h a browsable copy at /v1/docs.*
- **Cross-agent support** — *Mentions Aider, Claude Code, Cline, Codex*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run -d --name harnessrouter \`
- Platforms mentioned: Web
- Some setup. needs docker run; configure API key configuration, sign-in required

**Facts**

- Stars: **4,828** (+23.2/day over 5d)
- Health score: **61/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Aider, Cline / Roo

#### [routatic/proxy](https://github.com/routatic/proxy)

> route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation.

**Core problems it solves**

- **Automatic failover** — *Routing** — Configurable routing for streaming requests (see CONFIGURATION.md)*
- **Model / provider routing** — *enCode Go, OpenCode Zen, AWS Bedrock, or OpenRouter from a single config*
- **Multi-provider aggregation** — *ng Claude/GPT/Gemini access without multiple API keys*
- **GUI / desktop app** — *ch config file for changes and reload automatically*
- **Cross-agent support** — *Mentions Claude Code, OpenCode*

**Getting it running**

- Setup: 🟢 **Easy** (friction 33/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `brew tap routatic/tap && brew install routatic-proxy`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via Homebrew install; configure environment variables, config file; GUI application

**Facts**

- Stars: **984** (+0.0/day over 5d)
- Health score: **54/100**
- Documentation score: **65/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-18
- Works with: Claude Code, OpenCode

#### [solo-agent/solo](https://github.com/solo-agent/solo)

> Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams.

**Core problems it solves**

- **Multi-agent orchestration** — *agent with a supported backend.*
- **Multi-provider aggregation**
- **Memory & context**
- **Agent runtime**
- **Team collaboration** — *I agents stop feeling like command-line tools and start working like human teammates.*
- **Cross-agent support** — *Mentions Claude Code, Codex, OpenCode*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 51/100)
- Out of the box: no
- Non-programmer friendly: no
- Some setup. needs git clone (build from source)

**Facts**

- Stars: **594** (+0.6/day over 5d)
- Health score: **40/100**
- Documentation score: **48/100**
- License: MIT
- Language: Go
- Last push: 2026-09-13
- Works with: Claude Code, Codex, OpenCode

</details>

---

## Cross-listed tools

These tools solve problems in more than one area, so they appear under several headings. Each is described in full only under its primary category.

| Tool | Primary | Also listed under |
| --- | --- | --- |
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Gateways, Parallelism |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Gateways | Desktop UI, Memory & Sessions |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Billing | Failover, Providers |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Gateways | Billing, Desktop UI |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Isolation & Parallelism, Parallelism |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Mobile | Isolation & Parallelism, Sessions |
| **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Memory & Sessions | Billing, Parallelism |
| **[yetone/magpie](https://github.com/yetone/magpie)** | Billing | Desktop UI, Gateways |
| **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Desktop UI | Memory & Sessions, Parallelism |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | Desktop UI | Failover |
| **[openai/codex](https://github.com/openai/codex)** | Failover | Desktop UI |
| **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | Parallelism | Desktop UI, Gateways |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Gateways | Isolation & Parallelism, Memory & Sessions |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Security, Sessions |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Sessions | Billing, Security |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Desktop UI, Gateways |
| **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | Billing | Gateways |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Desktop UI, Gateways |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Billing, Desktop UI |
| **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | Desktop UI | Failover |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Mobile | Gateways, Sessions |
| **[PopostAI/popost](https://github.com/PopostAI/popost)** | Failover | Billing |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Gateways | Security, Sessions |
| **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Gateways | Billing, Failover |
| **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Billing | Billing, Isolation & Parallelism |
| **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Gateways | Desktop UI, Security |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Parallelism | Desktop UI, Memory & Sessions |
| **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | Billing | Memory & Sessions, Parallelism |
| **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Billing | Memory & Sessions |
| **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Parallelism | Memory & Sessions |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Isolation & Parallelism, Security |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Billing, Gateways |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Desktop UI, Gateways |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Desktop UI, Gateways |
| **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | Parallelism | Desktop UI, Memory & Sessions |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Desktop UI, Failover |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Billing, Desktop UI |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Isolation & Parallelism, Memory & Sessions |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Parallelism | Desktop UI, Memory & Sessions |
| **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | Mobile | Billing |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Failover, Security |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Gateways | Memory & Sessions, Parallelism |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | Mobile | Desktop UI |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Billing | Gateways, Isolation & Parallelism |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Parallelism | Desktop UI, Memory & Sessions |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Mobile | Isolation & Parallelism, Memory & Sessions |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Sessions | Gateways, Security |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Desktop UI, Failover |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Sessions | Desktop UI, Gateways |
| **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | Billing | Billing |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | Security | Isolation & Parallelism, Memory & Sessions |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Billing, Gateways |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Memory & Sessions, Parallelism |
| **[slopus/happy](https://github.com/slopus/happy)** | Mobile | Parallelism |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Desktop UI, Failover |
| **[ftooling/fcode](https://github.com/ftooling/fcode)** | Billing | Desktop UI, Isolation & Parallelism |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Billing, Security |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Failover, Isolation & Parallelism |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Isolation & Parallelism, Parallelism |
| **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Mobile | Desktop UI, Failover |
| **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Providers | Gateways |
| **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | Desktop UI | Gateways |
| **[generalaction/emdash](https://github.com/generalaction/emdash)** | Isolation & Parallelism | Desktop UI, Parallelism |
| **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Failover | Desktop UI |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Failover, Gateways |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Mobile | Isolation & Parallelism, Memory & Sessions |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Failover | Memory & Sessions, Parallelism |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Gateways | Desktop UI, Parallelism |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Gateways | Desktop UI |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | Mobile | Desktop UI, Parallelism |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Parallelism | Desktop UI, Memory & Sessions |
| **[flyhero/antumi](https://github.com/flyhero/antumi)** | Billing | Isolation & Parallelism |
| **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | Memory & Sessions | Failover, Parallelism |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Sessions | Memory & Sessions |
| **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Isolation & Parallelism | Billing, Desktop UI |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Isolation & Parallelism | Billing, Desktop UI |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | Sessions | Gateways, Isolation & Parallelism |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Gateways, Parallelism |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Mobile | Isolation & Parallelism, Parallelism |
| **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | Desktop UI | Isolation & Parallelism, Parallelism |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | Isolation & Parallelism | Gateways, Memory & Sessions |
| **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[golutra/golutra](https://github.com/golutra/golutra)** | Sessions | Isolation & Parallelism, Mobile |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Parallelism | Memory & Sessions |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Gateways, Security |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Sessions | Desktop UI, Memory & Sessions |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | Memory & Sessions | Isolation & Parallelism |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Sessions | Isolation & Parallelism, Memory & Sessions |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Desktop UI | Memory & Sessions, Parallelism |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Desktop UI, Security |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Billing, Gateways |
| **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Memory & Sessions | Isolation & Parallelism, Parallelism |
| **[routatic/proxy](https://github.com/routatic/proxy)** | Providers | Desktop UI, Failover |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Billing, Parallelism |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Isolation & Parallelism | Billing, Memory & Sessions |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Sessions | Gateways, Parallelism |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Gateways | Desktop UI, Failover |
| **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | Billing | Memory & Sessions |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Isolation & Parallelism | Billing, Security |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | Sessions | Desktop UI |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | Billing | Gateways |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Sessions | Gateways, Security |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Billing, Mobile |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Sessions | Desktop UI, Failover |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[mco-org/mco](https://github.com/mco-org/mco)** | Parallelism | Memory & Sessions |
| **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | Gateways | Isolation & Parallelism, Security |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Sessions | Desktop UI, Memory & Sessions |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Billing, Desktop UI |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Isolation & Parallelism, Parallelism |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Billing, Failover |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | Security | Gateways |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Billing | Gateways, Providers |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Gateways, Isolation & Parallelism |
| **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | Isolation & Parallelism | Failover, Security |
| **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | Billing | Failover |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | Parallelism | Memory & Sessions |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Failover | Billing, Gateways |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Sessions | Memory & Sessions |
| **[trycompai/crm](https://github.com/trycompai/crm)** | Billing | Gateways |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Isolation & Parallelism, Parallelism |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Sessions | Memory & Sessions |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Security | Billing, Gateways |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | Isolation & Parallelism | Security |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Sessions | Desktop UI, Memory & Sessions |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Security |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Gateways | Billing, Security |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Parallelism, Sessions |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Sessions | Isolation & Parallelism, Memory & Sessions |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.32x the stars (52,448 vs 164,167) |

<details><summary><b>yetone/magpie vs farion1231/cc-switch</b></summary>

Both manage multiple accounts and providers for Claude Code and Codex, and magpie additionally routes other models through the same agent loop.

**Not covered:** Automatic failover, Billing & metering, Memory & context, Parallel execution, Multi-provider aggregation, Session persistence, Skills & plugins, Usage analytics

</details>

---

## 🪦 The Graveyard

There is always a dark horse. When a newer tool covers **every** capability of an incumbent, matches its traction and is no harder to set up, the incumbent is retired here rather than quietly left in the list. Full rules: [docs/SUPERSEDE.md](docs/SUPERSEDE.md).

### Recorded eliminations

| Retired | Replaced by | Why it lost | Source |
| --- | --- | --- | --- |
| **[AVIDS2/memorix](https://github.com/avids2/memorix)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 324.07x the stars (329,253 vs 1,016) | 🤖 auto (high) |
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 23.09x the stars (7,435 vs 322) | 🤖 auto (high) |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.53x the stars (329,253 vs 16,859) | 🤖 auto (high) |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 8.35x the stars (22,760 vs 2,726) | 🤖 auto (high) |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 129.98x the stars (69,278 vs 533) | 🤖 auto (high) |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 4.87x the stars (1,815 vs 373) | 🤖 auto (high) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 91.71x the stars (35,032 vs 382) | 🤖 auto (high) |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 243.74x the stars (113,582 vs 466) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 22.76x the stars (22,760 vs 1,000) | 🤖 auto (high) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 12.85x the stars (31,124 vs 2,422) | 🤖 auto (high) |
| **[Pimzino/spec-workflow-mcp](https://github.com/pimzino/spec-workflow-mcp)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 76.52x the stars (329,253 vs 4,303) | 🤖 auto (high) |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/ryze-ai-adgent/open-seo-mcp-claude-skills)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 7.34x the stars (96,561 vs 13,163) | 🤖 auto (high) |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 71.78x the stars (55,124 vs 768) | 🤖 auto (high) |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.26x the stars (69,278 vs 3,420) | 🤖 auto (high) |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-skill)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 107.87x the stars (55,124 vs 511) | 🤖 auto (high) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 151.44x the stars (55,124 vs 364) | 🤖 auto (high) |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.91x the stars (28,943 vs 5,899) | 🤖 auto (high) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 14.13x the stars (55,124 vs 3,901) | 🤖 auto (high) |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 215.54x the stars (96,561 vs 448) | 🤖 auto (high) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 253.66x the stars (329,253 vs 1,298) | 🤖 auto (high) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 143.93x the stars (55,124 vs 383) | 🤖 auto (high) |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 30.82x the stars (31,124 vs 1,010) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 54.30x the stars (28,943 vs 533) | 🤖 auto (high) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 62.88x the stars (31,124 vs 495) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 167.04x the stars (55,124 vs 330) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 192.84x the stars (113,582 vs 589) | 🤖 auto (high) |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 9.04x the stars (96,561 vs 10,678) | 🤖 auto (high) |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 21.13x the stars (35,032 vs 1,658) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 195.17x the stars (329,253 vs 1,687) | 🤖 auto (high) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 38.66x the stars (31,124 vs 805) | 🤖 auto (high) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 38.77x the stars (22,760 vs 587) | 🤖 auto (high) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 34.24x the stars (31,124 vs 909) | 🤖 auto (high) |
| **[openJiuwen-ai/agent-memory](https://github.com/openjiuwen-ai/agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 85.51x the stars (31,124 vs 364) | 🤖 auto (high) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 3.08x the stars (1,815 vs 590) | 🤖 auto (high) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 415.20x the stars (329,253 vs 793) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 57.54x the stars (28,943 vs 503) | 🤖 auto (high) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 32.01x the stars (96,561 vs 3,017) | 🤖 auto (high) |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 60.32x the stars (31,124 vs 516) | 🤖 auto (high) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 10.01x the stars (31,124 vs 3,110) | 🤖 auto (high) |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.98x the stars (22,760 vs 7,634) | 🤖 auto (high) |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/amap-ml/longhorizon-harness)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 49.72x the stars (96,561 vs 1,942) | 🤖 auto (medium) |
| **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 19.20x the stars (31,124 vs 1,621) | 🤖 auto (high) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 14.51x the stars (8,693 vs 599) | 🤖 auto (medium) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 30.51x the stars (38,594 vs 1,265) | 🤖 auto (medium) |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 72.53x the stars (55,124 vs 760) | 🤖 auto (medium) |
| **[Autoloops/greplica](https://github.com/autoloops/greplica)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 70.42x the stars (31,124 vs 442) | 🤖 auto (medium) |
| **[oracle/mcp](https://github.com/oracle/mcp)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 194.29x the stars (96,561 vs 497) | 🤖 auto (medium) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 56.18x the stars (31,124 vs 554) | 🤖 auto (medium) |
| **[Leonxlnx/earshot](https://github.com/leonxlnx/earshot)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 12.26x the stars (96,561 vs 7,878) | 🤖 auto (high) |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 97.92x the stars (39,069 vs 399) | 🤖 auto (medium) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 6.04x the stars (55,124 vs 9,125) | 🤖 auto (medium) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 4.63x the stars (55,124 vs 11,898) | 🤖 auto (medium) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 52.40x the stars (55,124 vs 1,052) | 🤖 auto (medium) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 11.32x the stars (55,124 vs 4,870) | 🤖 auto (medium) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 22.74x the stars (55,124 vs 2,424) | 🤖 auto (medium) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.46x the stars (2,812 vs 1,141) | 🤖 auto (high) |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/decompile)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 143.48x the stars (96,561 vs 673) | 🤖 auto (medium) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.22x the stars (8,693 vs 430) | 🤖 auto (medium) |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 683.10x the stars (329,253 vs 482) | 🤖 auto (medium) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 89.69x the stars (31,124 vs 347) | 🤖 auto (medium) |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 24.32x the stars (31,124 vs 1,280) | 🤖 auto (medium) |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 13.22x the stars (28,943 vs 2,190) | 🤖 auto (medium) |
| **[google/artemis](https://github.com/google/artemis)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 4.90x the stars (96,561 vs 19,698) | 🤖 auto (high) |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 2.47x the stars (96,561 vs 39,069) | 🤖 auto (medium) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.90x the stars (55,124 vs 28,977) | 🤖 auto (high) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.67x the stars (33,691 vs 7,221) | 🤖 auto (medium) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.13x the stars (1,143 vs 537) | 🤖 auto (medium) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 13.31x the stars (35,032 vs 2,632) | 🤖 auto (high) |
| **[INK-Q/agy-fast](https://github.com/ink-q/agy-fast)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 15.18x the stars (96,561 vs 6,361) | 🤖 auto (high) |
| **[QuantumNous/new-api](https://github.com/quantumnous/new-api)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 1.78x the stars (96,561 vs 54,242) | 🤖 auto (high) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 5.09x the stars (44,002 vs 8,648) | 🤖 auto (medium) |
| **[BennyKok/omg.dev](https://github.com/bennykok/omg.dev)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 1.34x the stars (755 vs 563) | 🤖 auto (medium) |
| **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 3.58x the stars (31,124 vs 8,693) | 🤖 auto (medium) |
| **[wshobson/agents](https://github.com/wshobson/agents)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.25x the stars (55,124 vs 44,124) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | gateways | 54.2k | 🔻 Superseded | 1.78x the stars (96,561 vs 54,242) |
| **[wshobson/agents](https://github.com/wshobson/agents)** | memory-sessions | 44.1k | 🔻 Superseded | 1.25x the stars (55,124 vs 44,124) |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | gateways | 39.1k | 🔻 Superseded | 2.47x the stars (96,561 vs 39,069) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | memory-sessions | 29k | 🔻 Superseded | 1.90x the stars (55,124 vs 28,977) |
| **[google/artemis](https://github.com/google/artemis)** | gateways | 19.7k | 🔻 Superseded | 4.90x the stars (96,561 vs 19,698) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 16.9k | 🔻 Superseded | 19.53x the stars (329,253 vs 16,859) |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | gateways | 13.2k | 🔻 Superseded | 7.34x the stars (96,561 vs 13,163) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | memory-sessions | 11.9k | 🔻 Superseded | 4.63x the stars (55,124 vs 11,898) |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | gateways | 10.7k | 🔻 Superseded | 9.04x the stars (96,561 vs 10,678) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | memory-sessions | 9.1k | 🔻 Superseded | 6.04x the stars (55,124 vs 9,125) |
| **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | sessions | 8.7k | 🔻 Superseded | 3.58x the stars (31,124 vs 8,693) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 8.6k | 🔻 Superseded | 5.09x the stars (44,002 vs 8,648) |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | gateways | 7.9k | 🔻 Superseded | 12.26x the stars (96,561 vs 7,878) |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.6k | 🔻 Superseded | 2.98x the stars (22,760 vs 7,634) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.2k | 🔻 Superseded | 4.67x the stars (33,691 vs 7,221) |
| **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** | gateways | 6.4k | 🔻 Superseded | 15.18x the stars (96,561 vs 6,361) |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.9k | 🔻 Superseded | 4.91x the stars (28,943 vs 5,899) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | memory-sessions | 4.9k | 🔻 Superseded | 11.32x the stars (55,124 vs 4,870) |
| **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | gateways | 4.3k | 🔻 Superseded | 76.52x the stars (329,253 vs 4,303) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | memory-sessions | 3.9k | 🔻 Superseded | 14.13x the stars (55,124 vs 3,901) |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | sessions | 3.4k | 🔻 Superseded | 20.26x the stars (69,278 vs 3,420) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | sessions | 3.1k | 🔻 Superseded | 10.01x the stars (31,124 vs 3,110) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | gateways | 3k | 🔻 Superseded | 32.01x the stars (96,561 vs 3,017) |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 Superseded | 8.35x the stars (22,760 vs 2,726) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | isolation-parallelism | 2.6k | 🔻 Superseded | 13.31x the stars (35,032 vs 2,632) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | memory-sessions | 2.4k | 🔻 Superseded | 22.74x the stars (55,124 vs 2,424) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | sessions | 2.4k | 🔻 Superseded | 12.85x the stars (31,124 vs 2,422) |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.2k | 🔻 Superseded | 13.22x the stars (28,943 vs 2,190) |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | gateways | 1.9k | 🔻 Superseded | 49.72x the stars (96,561 vs 1,942) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 1.7k | 🔻 Superseded | 195.17x the stars (329,253 vs 1,687) |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | isolation-parallelism | 1.7k | 🔻 Superseded | 21.13x the stars (35,032 vs 1,658) |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | sessions | 1.6k | 🔻 Superseded | 19.20x the stars (31,124 vs 1,621) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | gateways | 1.3k | 🔻 Superseded | 253.66x the stars (329,253 vs 1,298) |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | sessions | 1.3k | 🔻 Superseded | 24.32x the stars (31,124 vs 1,280) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 30.51x the stars (38,594 vs 1,265) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.46x the stars (2,812 vs 1,141) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | memory-sessions | 1.1k | 🔻 Superseded | 52.40x the stars (55,124 vs 1,052) |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | gateways | 1k | 🔻 Superseded | 324.07x the stars (329,253 vs 1,016) |
| **[hex/claude-council](https://github.com/hex/claude-council)** | sessions | 1k | 🔻 Superseded | 30.82x the stars (31,124 vs 1,010) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 Superseded | 22.76x the stars (22,760 vs 1,000) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | sessions | 909 | 🔻 Superseded | 34.24x the stars (31,124 vs 909) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | sessions | 805 | 🔻 Superseded | 38.66x the stars (31,124 vs 805) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | gateways | 793 | 🔻 Superseded | 415.20x the stars (329,253 vs 793) |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | memory-sessions | 768 | 🔻 Superseded | 71.78x the stars (55,124 vs 768) |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | memory-sessions | 760 | 🔻 Superseded | 72.53x the stars (55,124 vs 760) |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | gateways | 673 | 🔻 Superseded | 143.48x the stars (96,561 vs 673) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | sessions | 599 | 🔻 Superseded | 14.51x the stars (8,693 vs 599) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | isolation-parallelism | 590 | 🔻 Superseded | 3.08x the stars (1,815 vs 590) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 589 | 🔻 Superseded | 192.84x the stars (113,582 vs 589) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 587 | 🔻 Superseded | 38.77x the stars (22,760 vs 587) |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | mobile | 563 | 🔻 Superseded | 1.34x the stars (755 vs 563) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | sessions | 554 | 🔻 Superseded | 56.18x the stars (31,124 vs 554) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | memory-sessions | 537 | 🔻 Superseded | 2.13x the stars (1,143 vs 537) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 533 | 🔻 Superseded | 54.30x the stars (28,943 vs 533) |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | sessions | 533 | 🔻 Superseded | 129.98x the stars (69,278 vs 533) |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | sessions | 516 | 🔻 Superseded | 60.32x the stars (31,124 vs 516) |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | memory-sessions | 511 | 🔻 Superseded | 107.87x the stars (55,124 vs 511) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 503 | 🔻 Superseded | 57.54x the stars (28,943 vs 503) |
| **[oracle/mcp](https://github.com/oracle/mcp)** | gateways | 497 | 🔻 Superseded | 194.29x the stars (96,561 vs 497) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions | 495 | 🔻 Superseded | 62.88x the stars (31,124 vs 495) |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | gateways | 482 | 🔻 Superseded | 683.10x the stars (329,253 vs 482) |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways | 466 | 🔻 Superseded | 243.74x the stars (113,582 vs 466) |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | gateways | 448 | 🔻 Superseded | 215.54x the stars (96,561 vs 448) |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | sessions | 442 | 🔻 Superseded | 70.42x the stars (31,124 vs 442) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | sessions | 430 | 🔻 Superseded | 20.22x the stars (8,693 vs 430) |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | gateways | 399 | 🔻 Superseded | 97.92x the stars (39,069 vs 399) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | memory-sessions | 383 | 🔻 Superseded | 143.93x the stars (55,124 vs 383) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 382 | 🔻 Superseded | 91.71x the stars (35,032 vs 382) |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | isolation-parallelism | 373 | 🔻 Superseded | 4.87x the stars (1,815 vs 373) |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | sessions | 364 | 🔻 Superseded | 85.51x the stars (31,124 vs 364) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | memory-sessions | 364 | 🔻 Superseded | 151.44x the stars (55,124 vs 364) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | sessions | 347 | 🔻 Superseded | 89.69x the stars (31,124 vs 347) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | memory-sessions | 330 | 🔻 Superseded | 167.04x the stars (55,124 vs 330) |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 Superseded | 23.09x the stars (7,435 vs 322) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2026-12-26 11:01 UTC. 196 live tools · 130 candidates rejected by the quality gates.</sub>
