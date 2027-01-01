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

**236 tools** across **15 categories** · **36 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2027-01-01 12:51 UTC**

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
- [Desktop UI](#desktop-ui) — 36 tools
- [Agent Runtime & Desktop UI](#agent-runtime-desktop-ui) — 24 tools
- [Gateways](#gateways) — 21 tools
- [Billing](#billing) — 18 tools
- [Model Routing](#model-routing) — 16 tools
- [Isolation & Parallelism](#isolation-parallelism) — 15 tools
- [Sessions](#sessions) — 12 tools
- [Billing](#billing) — 13 tools
- [Parallelism](#parallelism) — 9 tools
- [Gateways](#gateways) — 12 tools
- [Model Routing](#model-routing) — 9 tools
- [Analytics](#analytics) — 7 tools
- [Providers](#providers) — 5 tools
- [Accounts](#accounts) — 4 tools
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
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | The Agency is free and MIT licensed, maintained by Michael Sitarzewski and a community of contributors. | 🟢 Turnkey | — | — | 179.4k 🚀 +217/d | **98** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Claude 5.6 models. Claude Opus 5.6 and Claude Sonnet 5.6 are available on Anthropic, Claude Code, Amazon Bedrock and Vertex AI. The default models stay the same. PR #23794 MCP over HTTP starts disabled. Turn it on with… | 🟢 Easy | — | — | 98.6k 🚀 +352/d | **94** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 229.1k 🚀 +2612/d | **93** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 48.5k 🚀 +717/d | **89** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 126.1k 🚀 +281/d | **89** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | Small and portable. Native programs under 9 MB each, or 3 MB of WebAssembly for Node.js, browsers and edge workers. Reference: language and formats, command line, MCP, JavaScript and HTTP | 🟢 Turnkey | — | — | 43.4k 🚀 +695/d | **88** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 20.1k 🚀 +143/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 88.2k 🚀 +1445/d | **87** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Automation: Use the CLI, the TypeScript SDK, or the MCP server. Any machine: Run agents on your laptop, a server at home, or the cloud. | 🟢 Easy | — | ✅ | 29.5k 🚀 +106/d | **85** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.8k 🚀 +87/d | **82** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 16.4k 🚀 +79/d | **79** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7.6k 🚀 +73/d | **76** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.7k 🚀 +46/d | **74** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 3.1k 🚀 +57/d | **72** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.8k 🚀 +32/d | **71** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.8k 🚀 +26/d | **71** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12.4k 🚀 +40/d | **69** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5.5k 🚀 +40/d | **68** |
| ✅ **[callstack/agent-device](https://github.com/callstack/agent-device)** | "Implement the onboarding screen, run it on the iOS simulator and Android emulator, and attach screenshots." Agent Device: iOS & Android automation for AI agents | 🟢 Easy · OOTB | ✅ | ✅ | 6k 🚀 +11/d | **65** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.8k 🚀 +8/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Reuse your subscriptions. Sign in with the Claude, Codex, and Grok | 🟢 Easy · OOTB | ✅ | ✅ | 25.3k 🚀 +9/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 16k 🚀 +7/d | **63** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +7/d | **63** |
| 🔹 **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.6k 🚀 +10/d | **61** |
| 🔹 **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Open in a browser on the host itself: run tarobot pair --browser, open the printed http://127.0.0.1: /#pair=... 1.11.5. | 🟢 Easy | — | — | 1k 🚀 +18/d | **61** |
| 🔹 **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Your subscriptions, API keys, or local models. Multi-model Team Threads. | 🟢 Turnkey | — | ✅ | 532 | **58** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes your voice, asks a turn-based planning model what to do, checks every action against your policy, speaks th… | 🟢 Easy | — | — | 626 | **57** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Source-Available Agentic Development Environment (ADE) & Native AI Coding Workbench | 🟢 Easy | — | — | 343 | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Companion clients · You can build the web and iOS clients. Desktop · Verified on macOS. Linux and Windows support is in progress. | 🟡 Some setup | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Remote File Viewer with 5-Minute Ephemeral Cache — Click Markdown links (label, file:///...#L10-L20), inline code paths with line ranges (bridge.ts:160-170), or bare file path mentions in m… In-memory file previews. The… | 🟢 Easy | — | — | 350 | **55** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)

*…and 5 more in [the full index](data/index.json).*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

> The Agency is free and MIT licensed, maintained by Michael Sitarzewski and a community of contributors.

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

- Stars: **179,390** (+216.6/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **98,602** (+352.4/day over 5d)
- Health score: **94/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [stablyai/orca](https://github.com/stablyai/orca)

> Open source.

**Core problems it solves**

- **Multi-account switching** — *- **Dictation**: press a shortcut and talk.*
- **Remote control** — *OS Apple Silicon · macOS Intel · Windows (.exe) · Linux AppImage · All builds*
- **Mobile access** — *sktop — macOS, Windows, Linux*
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

- Stars: **229,133** (+2612.4/day over 5d)
- Health score: **93/100**
- Documentation score: **57/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Aider
- *Why it is seeded: Run a fleet of parallel agents, each on your own subscription.*

#### [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)

> Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine.

**Core problems it solves**

- **Automatic failover** — *uit and reopen Freefall, since macOS applies the permission only to a new launch.*
- **Model / provider routing** — *and in the app), and which models answer, then lists what to fix in plain words, with the exact System Settings page to open:*
- **API gateway / proxy** — *openai/gpt-6.1-terra, or openai:gpt-6.1-terra with a direct OpenAI key).*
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

- Stars: **48,529** (+717.0/day over 5d)
- Health score: **89/100**
- Documentation score: **69/100**
- License: MIT
- Language: Python
- Last push: 2026-12-30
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

- Stars: **126,073** (+280.6/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Desktop UI

*Skills & plugins*

The base agent lacks your workflows; you need to extend it.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. For foldout, link paper.css and defer paper.js. | 🟢 Easy | — | — | 136.1k 🚀 +414/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | Cinetic Studio is a motion design skill for coding agents. | 🟢 Turnkey · OOTB | ✅ | — | 17.2k 🚀 +632/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 8.8k 🚀 +200/d | **84** |
| ✅ **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 33.7k 🚀 +89/d | **75** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 10.6k 🚀 +96/d | **74** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 9.4k 🚀 +53/d | **74** |
| ✅ **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | Voice and private configuration: configure only when needed, or skip it; the legacy koubo entry point remains compatible. Image-tool integration: create a plan first, let the agent call the tools, then validate and coll… | 🟢 Turnkey · OOTB | ✅ | — | 9.4k 🚀 +40/d | **72** |
| ✅ **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | earshot makes sound effects for a coding agent, which cannot hear them. Understanding requests. | 🟡 Some setup | — | — | 8.4k 🚀 +83/d | **72** |
| ✅ **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | antislop is a rulebook an AI coding agent reads when a task generates, edits, or reviews UI, web pages, user-facing copy, or code comments. | 🟢 Turnkey | — | — | 12.2k 🚀 +47/d | **71** |
| ✅ **[wshobson/agents](https://github.com/wshobson/agents)** | New: A deterministic judge scored the Verified versions of two workflows. | 🟢 Easy | — | — | 44.3k 🚀 +35/d | **71** |
| ✅ **[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)** | Type /ps2 grandma outruns the cops in Claude Code and get a finished vertical animation. | 🟢 Easy | — | — | 4.9k 🚀 +80/d | **69** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.2k 🚀 +14/d | **68** |
| ✅ **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | Agent & scenario guides: Claude Code · OpenAI Codex · SaaS Landing Pages · Dashboards & Workspaces · Interactive Walkthrough 3-direction comparison (reproduces the hero above): | 🟢 Turnkey · OOTB | ✅ | — | 5k 🚀 +23/d | **65** |
| ✅ **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 13.4k 🚀 +74/d | **63** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 8.2k 🚀 +22/d | **61** |
| 🔹 **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | A plugin marketplace and discovery platform for Claude Code. Discover MCP servers and community plugins | 🟡 Some setup | — | — | 3.9k | **57** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **57** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Claude Codeは仕様駆動の夢を見ない (Speaker Deck, Japanese) Kiroの仕様書駆動開発プロセスをClaude Codeで徹底的に再現した (Zenn, Japanese) | 🟢 Easy | — | — | 3.8k | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | the current dotnet-skills CLI remains skill-first; repo-owned agents can evolve and ship on their own track. | 🟢 Easy | — | — | 541 | **55** |
| 🔹 **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | English · 繁體中文 · 简体中文 · 日本語 · 한국어 | 🟢 Easy | — | — | 777 | **54** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.8k 🚀 +19/d | **52** |
| 🔹 **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | /prepare-pr runs the checks and drafts the pull request. /full-review reviews the change. | 🟢 Easy | — | — | 363 | **52** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | Skills Manager is a modern desktop application designed to solve the fragmentation of AI assistant skills configurations. | 🟢 Turnkey · OOTB | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | A Model Context Protocol (MCP) server that gives AI agents full access to your Trello boards — cards, lists, checklists, attachments, comments, custom fields, and workspaces — with built-in rate limiting, type safety, a… | 🟢 Easy | — | — | 448 | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. | 🟡 Some setup | — | — | 1.3k | **50** |
| 🔹 **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | An advanced Distributed Automation Platform for high-concurrency account registration and full-lifecycle inventory management. | 🟡 Some setup | — | — | 1.4k | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | HashiCorp Agent Skills for Terraform and Packer. | 🟢 Easy · OOTB | ✅ | — | 966 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Author: Alireza Rezvani Created: September 16, 2025 Updated: December 17, 2025 (v2.7.0 - Tresor Workflow Framework) Quality: 9.7/10 (Exceptional) Repository: https://github.com/alirezarezvani/claude-code-tresor | 🔴 Involved | — | — | 797 | **48** |
| 🔹 **[lixiaolin94/skills](https://github.com/lixiaolin94/skills)** | A small collection of reusable skills for AI coding agents. Android 12 (API 31) or newer is the build target; the lowest working version has not been tested | 🟢 Turnkey · OOTB | ✅ | — | 775 | **48** |

**Also does this:** [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [future-agi/omega](https://github.com/future-agi/omega), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything), [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi), [phuryn/pm-skills](https://github.com/phuryn/pm-skills), [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) *(+15 more)*

*…and 6 more in [the full index](data/index.json).*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **136,107** (+413.8/day over 5d)
- Health score: **88/100**
- Documentation score: **46/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-28
- Works with: Claude Code, Codex

#### [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinetic Studio is a motion design skill for coding agents.

**Core problems it solves**

- **Skills & plugins** — *Watch with sound · 40 seconds · 1080p60 ·*
- **Agent runtime** — *Watch with sound · 40 seconds · 1080p60 ·*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx skills add Leonxlnx/cinetic --skill cinetic-studio`
- Platforms mentioned: Linux, Web
- Turnkey. install via npx one-liner, pip install

**Facts**

- Stars: **17,158** (+631.6/day over 5d)
- Health score: **85/100**
- Documentation score: **36/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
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

- Stars: **8,767** (+200.2/day over 5d)
- Health score: **84/100**
- Documentation score: **39/100**
- License: MIT
- Language: Python
- Last push: 2026-12-30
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

- Stars: **33,677** (+89.0/day over 5d)
- Health score: **75/100**
- Documentation score: **58/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-10-18
- Works with: Claude Code, Codex, OpenCode

#### [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)

> Website: designway.md/logo

**Core problems it solves**

- **Skills & plugins** — *# Logo Design Skill for Claude & AI Agents*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 51/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Linux, Web
- Some setup. needs git clone (build from source)

**Facts**

- Stars: **10,557** (+96.0/day over 5d)
- Health score: **74/100**
- Documentation score: **51/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-07
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Agent Runtime & Desktop UI

*Memory & context*

Every new session starts from zero and forgets your project's conventions.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Understand your repository, from source code to the systems around it. Choose a local model. | 🔴 Involved | — | — | 50.5k 🚀 +26/d | **68** |
| ✅ **[NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)** | Open-source personal memory for AI agents. One long-term memory shared by Claude Code, Codex, Cursor, OpenClaw and more. | 🟡 Some setup | — | — | 14.7k (+28/d) | **65** |
| 🔹 **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.8k 🚀 +19/d | **60** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **60** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Cognition + Obsidian + Git - A self-evolving second brain powered by AI agents, markdown files, and version control. | 🟡 Some setup | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt. | 🟢 Turnkey · OOTB | ✅ | — | 615 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 553 | **57** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | the decompile server + CLI (16 platform bundles, SHA-256 verified) and agent registration (setup -i, 42 agents); "BM25 search 'battleye shellcode detection'." → bm25_search ranks 4,230 docs by BM25 relevance | 🟢 Easy | — | — | 680 | **56** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 665 | **55** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 2.4.1 — Bing's new ai-training/ai-grounding controls (from 1 Feb 2027; noarchive/nocache stop counting after 1 Mar 2027) and Google-Extended's grounding role, carried through every doc, pro… 2.2.1 — what Google publishe… | 🟢 Easy | — | — | 619 | **54** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 606 | **53** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 442 | **53** |
| 🔹 **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | Fusion merges the vector ranking (weight 1.7) with the hybrid ranking (weight 1), then adds small salience and recency boosts. Verifiable recall. | 🟢 Easy | — | — | 351 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.6k 🚀 +4/d | **52** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 752 | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 442 | **52** |
| 🔹 **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | openJiuwen agent-memory (also known as Jiuwen Memory) is an open-source long-term memory system for AI agents, delivering persistent, searchable, and self-evolving memory across sessions. | 🟡 Some setup | — | — | 375 | **52** |
| 🔹 **[memoket/memoket-kite](https://github.com/memoket/memoket-kite)** | Windows. The same memory runs natively on Windows, macOS and Linux. On Windows the Time limits. A local read has a 10-second deadline by default. When KITE detects a | 🟢 Easy | — | — | 372 | **52** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Cross-IDE installers. Claude Code, OpenCode, Codex, GitHub Copilot, Augment Code capture observations; Cursor, Gemini CLI, Antigravity, IBM Bob are query-only (MCP search over memory captur… Web viewer. Read-only UI at… | 🟢 Turnkey · OOTB | ✅ | — | 682 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 567 | **50** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Does your coding agent spend 5 minutes just grepping around when you give it a complex task? | 🟡 Some setup | — | — | 443 | **41** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [affaan-m/ECC](https://github.com/affaan-m/ECC), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [future-agi/future-agi](https://github.com/future-agi/future-agi), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory), [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) *(+25 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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
- Involved setup. install via pip install, Homebrew install; needs kubectl apply, helm install; configure environment variables, .env file

**Facts**

- Stars: **50,533** (+25.8/day over 5d)
- Health score: **68/100**
- Documentation score: **76/100**
- License: MIT
- Language: C
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)

> Across Sessions.

**Core problems it solves**

- **Memory & context** — *existing knowledge as preferences, decisions, and experience evolve.*
- **Skills & plugins** — *emU handles the memory infrastructure.*
- **Agent runtime** — *intain character backgrounds, narrative decisions, and writing preferences across drafts.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 42/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Linux
- Some setup. configure database dependency, database migration

**Facts**

- Stars: **14,702** (~28.2/day lifetime average)
- Health score: **65/100**
- Documentation score: **54/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Cursor

#### [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)

> See how your app actually fits together.

**Core problems it solves**

- **Memory & context** — *en frontend and backend (even across repos), and outside services A polished diagram in one of 10 types (architecture, sequence, ERD…) or a one-page…*
- **GUI / desktop app** — *p, or ask for a new one to be traced.*
- **Notifications** — *a step-by-step walkthrough.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 27/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Linux, Web
- Easy. configure sign-in required, database dependency; no-code positioning

**Facts**

- Stars: **8,802** (+18.6/day over 5d)
- Health score: **60/100**
- Documentation score: **64/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-16
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)

> AI agents that learn YOUR coding patterns and generate matching code every time.

**Core problems it solves**

- **Multi-agent orchestration**
- **Workspace isolation** — *engineer, code-reviewer, external-scout)*
- **Memory & context**
- **Cross-agent support** — *Mentions Claude Code, OpenCode*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/darrenhinde/OpenAgentsControl/main/install.sh | bash -s developer`
- Turnkey. install via curl | sh installer, native installer / package; tutorial-style docs

**Facts**

- Stars: **5,010** (+0.0/day over 5d)
- Health score: **60/100**
- Documentation score: **72/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-11-24
- Works with: Claude Code, OpenCode

#### [huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)

> Cognition + Obsidian + Git - A self-evolving second brain powered by AI agents, markdown files, and version control.

**Core problems it solves**

- **Multi-agent orchestration** — *deep dive - comprehensive analysis for board prep, retros, and strategic planning*
- **Model / provider routing** — *Kiro, Gemini CLI, OpenAI Codex, and Obsidian.*
- **Memory & context** — *orm a complete product management lifecycle: **Research** (/auto-research) → **PRD** (/generate-prd) → **Stories** (/create-user-story) → Development…*
- **Skills & plugins** — *> **PM Workflow:** These skills form a complete product management lifecycle: **Research** (/auto-research) → **PRD** (/generate-prd) → **Stories** (…*
- **Agent runtime**
- **MCP support** — *ger, Engineering Lead, Engineer, Designer, Founder, Marketer - or create your own from the template.*
- **Team collaboration** — *ntenance, context bill, safety hooks, skill quality policy~~ (shipped in v3.18)*
- **GUI / desktop app** — *n skills, configurable vault location~~ (shipped in v3.8 to v3.17)*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 43/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add huytieu/COG-second-brain`
- Platforms mentioned: macOS, Windows, Linux, iOS, Web
- Some setup. install via npx one-liner; needs git clone (build from source); configure config.json/yaml/toml, database dependency

**Facts**

- Stars: **1,635** (+2.4/day over 5d)
- Health score: **57/100**
- Documentation score: **73/100**
- License: MIT
- Language: Python
- Last push: 2026-12-28
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Droid

</details>

## Gateways

*Team collaboration*

Several people must share one agent setup, with roles and boundaries.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 332.9k 🚀 +573/d | **89** |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | DeepTutor is an agent-native learning workspace where tutoring, research, and practice share one context. | 🔴 Involved | — | — | 70.2k 🚀 +165/d | **88** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | nginx and ARTEX both on the host (binary, ./start.sh): the peer is 127.0.0.1; start ARTEX Recording MITM proxy (:8788) with a generated CA: every Bash/HTTP tool call is traced, and | 🔴 Involved | — | — | 61.4k 🚀 +1407/d | **87** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 8.6k 🚀 +358/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 20.9k 🚀 +244/d | **86** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Easy | — | — | 6.7k 🚀 +132/d | **84** |
| 🏆 **[future-agi/omega](https://github.com/future-agi/omega)** | Many agent frameworks are built around a single request and response: you prompt, the agent answers, and the process ends. | 🟡 Some setup | — | — | 8.5k 🚀 +419/d | **83** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Rust Anything records what a program does, replays the same inputs against Rust and shows you where the two differ. | 🟢 Easy | — | — | 19.1k 🚀 +104/d | **81** |
| 🏆 **[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)** | NiubiGEO is an open-source GEO monitoring tool and AI visibility platform. GEO Library: AI Visibility Research (105 Brands) · Awesome GEO Benchmarks · Hugging Face Dataset (niubigeo/ai-visibility-benchmark-2026) · CERN… | 🟡 Some setup | — | — | 11.7k 🚀 +98/d | **80** |
| ✅ **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Comprehensive API: Langfuse is frequently used to power bespoke AI engineering workflows while using the building blocks provided by Langfuse via the API. Topics (beta) continuously clusters production traces into named… | 🟢 Easy | — | ✅ | 39.3k 🚀 +36/d | **76** |
| ✅ **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 1.2k 🚀 +51/d | **69** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.5k 🚀 +27/d | **67** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | A chat ends with an answer. | 🟡 Some setup | — | — | 10.4k | **63** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k 🚀 +6/d | **61** |
| 🔹 **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Persistent, symbol-linked memory and code intelligence for Claude Code, Codex, Cursor, and any MCP client. | 🟢 Easy | — | — | 415 🚀 +5/d | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | Desktop, browser, network, and long-term memory — always on, even when your laptop is closed. | 🟡 Some setup | — | — | 2.9k | **56** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 432 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 503 | **52** |
| 🔹 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 453 | **48** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 499 | **47** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **45** |

**Also does this:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [getpaseo/paseo](https://github.com/getpaseo/paseo), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [QuantumNous/new-api](https://github.com/QuantumNous/new-api), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory), [duriantaco/skylos](https://github.com/duriantaco/skylos), [cloveric/tarobird](https://github.com/cloveric/tarobird), [AIDotNet/Octopus](https://github.com/AIDotNet/Octopus), [cita-777/metapi](https://github.com/cita-777/metapi) *(+6 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **332,891** (+573.2/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)

> DeepTutor is an agent-native learning workspace where tutoring, research, and practice share one context.

**Core problems it solves**

- **Multi-account switching** — *02 v1.5.8 — Memory: a real heap ceiling for the dev server, source installs serve a production build, bounded LLM client and index caches, and a keep…*
- **Automatic failover** — *bute EduHub skills by pull request, and use new speech, media, search, and parsing providers.*
- **Multi-agent orchestration**
- **Model / provider routing** — *e Docker CORS recovery, DISABLESSLVERIFY across SDK providers, safer code-block citations, and optional Matrix E2EE add-on.*
- **Billing & metering** — *g engine, visible truncation, and unfiltered provider choices.*
- **Session persistence** — *learer streaming conversations, persistent usage accounting, and recoverable archives with explicit permanent deletion.*
- **Memory & context** — *Chinese, and book creation no longer times out.*
- **Skills & plugins** — *o any registry that speaks the format becomes a source for your library.*

**Getting it running**

- Setup: 🔴 **Involved** (friction 61/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run --rm --name deeptutor \`
- Platforms mentioned: macOS, Windows, Linux, Web
- Involved setup. install via pip install; needs docker run, git clone (build from source); configure environment variables, OAuth login flow

**Facts**

- Stars: **70,221** (+164.8/day over 5d)
- Health score: **88/100**
- Documentation score: **76/100**
- License: Apache-2.0
- Language: Python
- Last push: 2027-01-01
- Works with: Claude Code, Codex, OpenCode, Copilot

#### [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

> English · Bahasa Indonesia · Deutsch · 简体中文

**Core problems it solves**

- **Automatic failover** — *nt providers; each intent*
- **Multi-agent orchestration** — *check and run ./scripts/verify.sh --security (CI runs this on every push and pull request)*
- **Workspace isolation**
- **Model / provider routing** — **LLM**: export ANTHROPICAPIKEY=sk-...*
- **API gateway / proxy**
- **Billing & metering**
- **Skills & plugins** — *he Landlock upgrade steps.*
- **MCP support** — *y ARTEX's recording CA SPKI pin rather*

**Getting it running**

- Setup: 🔴 **Involved** (friction 75/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker compose up -d            # starts PostgreSQL, the panel and the runner`
- Platforms mentioned: macOS, Windows, Linux, Web
- Involved setup. install via Homebrew install; needs docker compose up, docker run; configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **61,389** (+1407.0/day over 5d)
- Health score: **87/100**
- Documentation score: **83/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2027-01-01
- Works with: Cursor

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

- Stars: **8,555** (+358.0/day over 5d)
- Health score: **87/100**
- Documentation score: **75/100**
- License: Apache-2.0
- Language: Python
- Last push: 2027-01-01

#### [openbot-hub/openbot](https://github.com/openbot-hub/openbot)

> Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace.

**Core problems it solves**

- **Remote control**
- **Mobile access** — *municates with local CLI processes*
- **Workspace isolation** — *codex:doctor checks the CLI version, App Server handshake, and ChatGPT login without starting a model turn.*
- **Model / provider routing** — *ter and gives it only to the local CLI.*
- **API gateway / proxy** — *to .openbot-build/workspace-only-smoke/.*
- **Billing & metering** — *uild fails until it matches.*
- **Session persistence** — *ta-dir keeps the store in that directory*
- **Skills & plugins** — *r separately through the marketplace.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 48/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/openbot-hub/openbot/main/scripts/install-server.sh | sudo bash`
- Platforms mentioned: macOS, Windows, Linux, iOS, Web
- Some setup. install via curl | sh installer, native installer / package; needs docker run, git clone (build from source); configure API key configuration, config.json/yaml/toml; GUI application

**Facts**

- Stars: **20,900** (+243.8/day over 5d)
- Health score: **86/100**
- Documentation score: **73/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Easy | — | ✅ | 54.1k 🚀 +293/d | **90** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 🚀 通用 AI IDE 账号管理工具：支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli / CodeBuddy，多账号切换、配额监控、自动唤醒与多开实例管理。 | 🟢 Turnkey · OOTB | ✅ | ✅ | 23.1k 🚀 +63/d | **80** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟢 Easy · OOTB | ✅ | ✅ | 7.6k 🚀 +32/d | **69** |
| ✅ **[flyhero/antumi](https://github.com/flyhero/antumi)** | Agents are detected. On launch, Antumi finds the Claude Code, Codex and other CLIs already installed and signed in on your computer, and uses your existing accounts. No Antumi account is re… Keep going when quota runs o… | 🟢 Easy | — | ✅ | 1.7k 🚀 +53/d | **68** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 版本兼容 — 声明范围为 >=0.3.0-rc.2 <0.5.0-0（同时写入 engines.dsh 与可选 peerDependencies），已在真实 v0.4.0-rc.1 与 v0.3.0-rc.5 SDK 双版本通过全量验证，见 兼容记录 DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepse… | 🟢 Turnkey · OOTB | ✅ | ✅ | 5.5k 🚀 +17/d | **67** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-5.1 (Cheap backup, $0.6/1M) glm/glm-4.7 (cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.8k 🚀 +26/d | **65** |
| ✅ **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | 让你的命令行 Agent 在后台自己接活、自己跟进到底；平时不烦你，遇到拿不准的事才发卡片找你拍板。 | 🟢 Easy | — | — | 7.7k 🚀 +15/d | **62** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2026-12-31 ➖ SuperToken — no longer free: MiniMax M2.7 (shared key), GLM 5.3 Flash (shared key), DeepSeek V4 Flash 0731 (shared key) +6 more 2027-01-01 🆕 TokenRouter — new free provider | 🟢 Easy | — | — | 1.5k 🚀 +11/d | **61** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | — | 5.6k 🚀 +6/d | **59** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.4k | **55** |
| 🔹 **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Antigravity Manager is a desktop application for managing the Google accounts used by Antigravity clients (including Classic, Antigravity IDE and agy CLI). | 🟡 Some setup | — | — | 2.7k | **55** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source app for the macOS menu bar and the Windows system tray that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Turnkey | — | ✅ | 552 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 375 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 357 | **52** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 328 | **51** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 463 | **46** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 轻量本地运行：macOS/Linux、Python 3.11+，运行时无第三方 Python 依赖；凭据目录 700、文件 600。 官方登录流程：浏览器授权、设备码、API key 输入和 token 续期由本机官方 codex 处理。 | 🔴 Involved | — | — | 984 | **45** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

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
- **MCP support** — *odel or provider, so the agent never sees the error.*
- **GUI / desktop app** — *f you use more than one agent, more than one provider, or more than one account.*
- **Cross-agent support** — *Mentions Claude Code, Cline, Codex, Copilot*

**Getting it running**

- Setup: 🟢 **Easy** (friction 29/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://usemagpie.ai/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via curl | sh installer; needs git clone (build from source); configure API key configuration, config file; one-click setup

**Facts**

- Stars: **54,147** (+292.6/day over 5d)
- Health score: **90/100**
- Documentation score: **65/100**
- License: MIT
- Language: Go
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot
- *Why it is seeded: One place for every agent's model; pools accounts and reroutes models.*

#### [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)

> 🚀 通用 AI IDE 账号管理工具：支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli / CodeBuddy，多账号切换、配额监控、自动唤醒与多开实例管理。

**Core problems it solves**

- **Multi-account switching**
- **Quota & usage management** — *Desktop (仅 macOS) · WorkBuddy · WorkBuddy AI (macOS 和 Windows) · MiniMax Code*
- **Automatic failover** — *aude CLI 与 Claude Desktop Gateway 第三方供应商预设、模型映射，以及从会话 JSONL 汇总真实用量的方向参考：CC Switch*
- **Multi-agent orchestration**
- **API gateway / proxy** — *avity 账号切号逻辑参考：Antigravity-Manager*
- **Billing & metering**
- **MCP support**
- **GUI / desktop app** — *uth、Grok apply_patch 协议兼容，以及账号池错误分类与状态恢复边界参考其开源实现：router-for-me/CLIProxyAPI（MIT）*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 6/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `brew tap jlcodes99/cockpit-tools https://github.com/jlcodes99/cockpit-tools`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via Homebrew install, native installer / package; configure OAuth login flow; GUI application

**Facts**

- Stars: **23,130** (+62.6/day over 5d)
- Health score: **80/100**
- Documentation score: **69/100**
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Cursor, Copilot

#### [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)

> 13 种界面语言：支持简体中文、繁體中文、English、Français、日本語、한국어、Deutsch、Español、Русский、Tiếng Việt、Português (BR)、Türkçe 与 ไทย，覆盖侧栏、菜单、弹窗、设置与 Swarm 面板，不改动聊天正文与代码块；支持本地 custom-i18n.json 自定义词典热重载。

**Core problems it solves**

- **Multi-account switching** — *CSS；扩展原生搜索以匹配历史对话正文、代码块和终端命令；右侧概览解析任务步骤、展示进度条、子智能体状态与当前额度，并在后台会话完成时显示任务栏未读计数。*
- **Quota & usage management** — *ertools 管理页（也可从标题栏快捷浮窗打开），汇总桌面端与 agy CLI 用量，支持 16 种显示币种实时汇率与中文 万/亿 单位；可选通过共享目录或 SSH 汇总多台设备的统计数据，不同步聊天正文。*
- **Automatic failover** — *），顶部可选显示当前项目与 Git 分支栏（Beta）。*
- **Remote control** — *名或重打包的 Antigravity.app，不再仅按文件名匹配 (PR #786)*
- **Multi-agent orchestration** — *- macos 修复 macOS 和 Linux 上自动重启时，可能把刚打开的新窗口一起关掉的问题 (#934)*
- **Workspace isolation**
- **Model / provider routing** — *配置 HTTP 或 SOCKS5 代理（无需全局 TUN），支持自动检测本机代理、连通性测试以及 Windows 桌面直启快捷方式。*
- **Quota sharing / splitting**

**Getting it running**

- Setup: 🟢 **Easy** (friction 24/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via native installer / package; needs npm install/build; configure API key configuration; GUI application

**Facts**

- Stars: **7,615** (+32.2/day over 5d)
- Health score: **69/100**
- Documentation score: **59/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

#### [flyhero/antumi](https://github.com/flyhero/antumi)

> Build in parallel.

**Core problems it solves**

- **Multi-account switching** — *hu, Lark, DingTalk, WeCom or Discord.*
- **Quota & usage management**
- **Mobile access** — *tester checks the result.*
- **Agent runtime**
- **Self-hostable** — *provals, tasks awaiting review, saved agents and routines*
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 20/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Easy. install via native installer / package; needs git clone (build from source), pnpm install/build; one-click setup

**Facts**

- Stars: **1,710** (+52.8/day over 5d)
- Health score: **68/100**
- Documentation score: **55/100**
- License: AGPL-3.0
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex

#### [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)

> 一核四端 · 全自动 AI 开源逆向工程工作台

**Core problems it solves**

- **Quota & usage management** — *Electron UI/IPC 或多进程链可直接用 ig5appobserve 采集真实进程血缘与输出。*
- **Mobile access** — *ux_x64_runtime.mjs 从本机 Ghidra 12.1.4 + Python 3.12（pyghidra/JPype）+ JDK 21+ 组装 runtimes/linux-x64；不支持 x64dbg 与 Windows 专属原生内核。*
- **Multi-agent orchestration** — *截中指令断点）；Electron UI/IPC 或多进程链可直接用 ig5appobserve 采集真实进程血缘与输出。*
- **Workspace isolation**
- **API gateway / proxy** — */汇编联动（Split ASM）、ImHex 风格多进制字节检视器、节段熵光谱条（Entropy Ribbon）与 Unpack Studio 交互面板*
- **Quota sharing / splitting** — *标签专业工作台（双栏伪代码/ASM、ImHex 检视、熵光谱条、Unpack Studio）；Scoped Agent 按需展开工具面保持 94%–97% KV Prefix Cache；/ig5-data 192 项 dbRevision LRU 缓存与 /ig5-jobs 自适应降频；原生 o…*
- **Session persistence**
- **Agent runtime** — *macOS 用户亦可通过仓库根目录 bash ./install.sh --targets all 一键配置 Lite Core 五宿主）。*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 8/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, iOS, Android
- Turnkey. install via native installer / package; configure config.json/yaml/toml; GUI application

**Facts**

- Stars: **5,487** (+17.4/day over 5d)
- Health score: **67/100**
- Documentation score: **67/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Cursor, Cline / Roo

</details>

## Model Routing

*Agent runtime*

This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 238.5k 🚀 +351/d | **90** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 161.2k 🚀 +109/d | **88** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 15.6k 🚀 +148/d | **87** |
| 🏆 **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 12.9k 🚀 +305/d | **87** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | The IDE you know, rebuilt in Rust. | 🟢 Turnkey · OOTB | ✅ | — | 18.4k 🚀 +220/d | **85** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 91.6k 🚀 +223/d | **83** |
| ✅ **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Develop ideas with context and review documents with fresh eyes. | 🟡 Some setup | — | — | 28.8k 🚀 +82/d | **76** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k 🚀 +5/d | **62** |
| ✅ **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +8/d | **62** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.9k 🚀 +22/d | **56** |
| 🔹 **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | Spec Workflow is an MCP server that makes your AI coding agent write a plan before it writes code. | 🟡 Some setup | — | — | 4.3k | **56** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 535 | **56** |
| 🔹 **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Save a decision in Claude Code. | 🔴 Involved | — | — | 1k | **54** |
| 🔹 **[samvallad33/vestige](https://github.com/samvallad33/vestige)** | Stop AI coding agents from forgetting your rules, breaking old fixes, or running destructive commands. | 🟢 Easy | — | — | 667 | **53** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 877 | **52** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 579 | **52** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [stablyai/orca](https://github.com/stablyai/orca), [openai/codex](https://github.com/openai/codex), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [getpaseo/paseo](https://github.com/getpaseo/paseo), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar), [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything), [nexu-io/opengame](https://github.com/nexu-io/opengame), [Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo) *(+48 more)*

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

- Stars: **238,493** (+351.0/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2027-01-01
- Works with: OpenCode
- *Why it is seeded: Open-source terminal agent with broad provider support.*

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

- Stars: **161,167** (+109.4/day over 5d)
- Health score: **88/100**
- Documentation score: **36/100**
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code
- *Why it is seeded: The reference agentic coding tool.*

#### [microsoft/FreeHand](https://github.com/microsoft/FreeHand)

> An agent harness that leaves the decisions to the model.

**Core problems it solves**

- **Model / provider routing**
- **Skills & plugins**
- **MCP support** — *ner or VM: docs/container.md.*
- **GUI / desktop app** — *and itself, see Development.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Gemini CLI*

**Getting it running**

- Setup: 🟢 **Easy** (friction 33/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via pip install, curl | sh installer; needs git clone (build from source), npm install/build; configure environment variables, API key configuration; GUI application

**Facts**

- Stars: **15,578** (+147.6/day over 5d)
- Health score: **87/100**
- Documentation score: **66/100**
- License: MIT
- Language: Python
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot

#### [openfilm/openfilm](https://github.com/openfilm/openfilm)

> OpenFilm turns any coding agent into a video agent, with editors to change anything it makes.

**Core problems it solves**

- **Skills & plugins** — *t opens projects, reads the*
- **Agent runtime**
- **MCP support** — *e is nothing to install: Settings → MCP has the sentence to send your agent,*
- **GUI / desktop app** — *Code or Codex if you already use them.*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 9/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npx skills add openfilm/openfilm`
- Platforms mentioned: macOS, Windows, Web
- Turnkey. install via npx one-liner; GUI application

**Facts**

- Stars: **12,927** (+304.6/day over 5d)
- Health score: **87/100**
- Documentation score: **47/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-01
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
- Platforms mentioned: macOS, Windows, Linux, iOS, Android
- Turnkey. install via Homebrew install; configure database dependency; no-code positioning

**Facts**

- Stars: **18,394** (+219.6/day over 5d)
- Health score: **85/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-01

</details>

## Isolation & Parallelism

*Workspace isolation*

Parallel agents overwrite each other's files unless each gets its own checkout.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.2k 🚀 +14/d | **67** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.5k | **60** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Easy | — | — | 1.4k | **58** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, Grok Build, and Kiro CLI from one another. | 🟢 Turnkey | — | ✅ | 361 | **58** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 803 🚀 +5/d | **57** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 353 | **57** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | English · 简体中文 · 日本語 | 🟢 Turnkey | — | — | 752 | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | Big plans. Plan size predicts delivery. In an observational sample of 50 wishes, the share merged within 8h fell from 100% (n=9) for the smallest plans to 95% (n=19), 67% (n=12) and 30% (n=… Small, obvious edits. The ru… | 🟢 Turnkey · OOTB | ✅ | — | 355 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | A coding agent needs to know where to look before it can make a change. | 🟢 Turnkey · OOTB | ✅ | — | 518 | **55** |
| 🔹 **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | rstack is @michaelshimeles's agent development stack: seven agent skills, the external stageshow skill, and an AGENTS.md workflow that tells a coding agent how to take a change from a clean branch to a reviewed pull req… | 🟢 Easy | — | — | 1.7k | **54** |
| 🔹 **[ftooling/fcode](https://github.com/ftooling/fcode)** | fcode is an open source, local-first coding agent written in Rust. Small and fast. | 🟢 Turnkey · OOTB | ✅ | ✅ | 373 | **54** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 986 | **47** |

**Also does this:** [leepokai/Codync](https://github.com/leepokai/Codync), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [callstack/agent-device](https://github.com/callstack/agent-device), [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk), [kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit), [marcusquinn/aidevops](https://github.com/marcusquinn/aidevops), [tigicion/dao-code](https://github.com/tigicion/dao-code), [automazeio/ccpm](https://github.com/automazeio/ccpm), [crshdn/mission-control](https://github.com/crshdn/mission-control)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **13,229** (+13.8/day over 5d)
- Health score: **67/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-01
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

- Stars: **6,428** (+3.4/day over 5d)
- Health score: **61/100**
- Documentation score: **43/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Qwen Code

#### [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)

> Run many AI agent harnesses side by side, jump between them, and hand work from one to another.

**Core problems it solves**

- **Remote control**
- **Mobile access**
- **Multi-agent orchestration** — *and hand work from one to another.*
- **Workspace isolation** — *o report a vulnerability, follow SECURITY.md.*
- **Usage analytics** — *ups, search, forking, archive*
- **Skills & plugins** — *urity before you open the web UI beyond 127.0.0.1.*
- **MCP support** — *gent-deck remote add puts an SSH host's sessions next to your local ones; agent-deck web serves them all in a browser, with an optional phone layout.*
- **GUI / desktop app** — *i, Pi and more, each in its own tmux session, all in one list.*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 4/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/asheshgoplani/agent-deck/main/install.sh | bash`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via Homebrew install, go install; configure server/reverse-proxy setup

**Facts**

- Stars: **1,481** (+4.2/day over 5d)
- Health score: **60/100**
- Documentation score: **61/100**
- License: MIT
- Language: Go
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)

> Live site: psantanna.com/claude-code-my-workflow

**Core problems it solves**

- **Multi-agent orchestration** — *e first, then run ./scripts/validate-setup.sh — it reports exactly what's missing with install links.*
- **Parallel execution** — *ee / methods-referee / editor — manuscript peer-review pipeline (/review-paper --peer)*
- **Workspace isolation** — *e under permissions (Claude Code ≥ 2.1.314): Claude's file tools then refuse writes outside the working directories and every write to a Claude Code…*
- **Model / provider routing** — *Composition** — prompt-cache TTL (5-min default on API keys; on Claude subscriptions **1 hour for the main conversation but 5 minutes for subagents**…*
- **Memory & context**
- **Skills & plugins** — *(now also a tab in the ChatGPT desktop app) or Antigravity?** Start with AGENTS.md.*
- **MCP support** — *1.283 — on earlier versions, on Pro, Max, and Team since 2026-08-14 — and available on Bedrock / Google Cloud / Foundry without an opt-in flag), Bypa…*
- **Security & isolation** — *e/hooks/ or .githooks/ any more; blockWritesOutsideWorkingDirectories still refuses file-tool writes to the settings files.*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 8/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via pip install, Homebrew install; needs git clone (build from source); configure server/reverse-proxy setup; beginner-friendly

**Facts**

- Stars: **1,831** (+3.0/day over 5d)
- Health score: **58/100**
- Documentation score: **76/100**
- License: MIT
- Language: HTML
- Last push: 2026-11-07
- Works with: Claude Code, Codex

#### [chen9965/shift](https://github.com/chen9965/shift)

> An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace.

**Core problems it solves**

- **Multi-account switching** — *age (DPAPI / Keychain), web mode reads env vars — never plaintext config.*
- **Automatic failover** — *v0.4.0 · Run shiftconnections before starting work.*
- **Multi-agent orchestration** — *t setup), local web launcher & OS integrations*
- **Parallel execution** — *hen you need local files.*
- **Workspace isolation** — *Arena edits, select the original Git repository root on a branch with at least one commit and a clean working tree.*
- **Usage analytics**
- **Skills & plugins** — *e HTML diagnostics rendered directly in chat*
- **Agent runtime** — *Shift · One bug, competing patches, independent tests.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 30/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add chen9965/shift`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via npx one-liner, native installer / package; needs git clone (build from source), npm install/build; configure environment variables, database dependency; GUI application

**Facts**

- Stars: **1,420** (+0.8/day over 8d)
- Health score: **58/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-29
- Works with: Claude Code, Codex, OpenCode

</details>

## Sessions

*Session persistence*

Closing the laptop or losing connection kills a long-running agent session.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 114.3k 🚀 +123/d | **95** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Docker Sandboxes can run Claude Code or Codex with the sbx/agentmemory kit. Docker Hub offers a standalone server image. | 🟡 Some setup | — | — | 31.2k 🚀 +17/d | **66** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.8k 🚀 +19/d | **64** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | Your AI coding agent forgets everything when the session ends. | 🟢 Easy | — | — | 8.8k 🚀 +16/d | **63** |
| 🔹 **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP server. | 🔴 Involved | — | — | 3.4k | **56** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Monitor Claude Code, Cursor, and Codex sessions in real time. Run and resume agents: Launch Claude Code or Codex, stream output, send follow-ups, resume previous work, and reattach to background runs. | 🟢 Easy | — | — | 1.3k | **56** |
| 🔹 **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Run Claude Code, Codex, Kimi, OpenCode, Hermes and 22 other coding agents from each other from MCP. | 🟢 Easy | — | — | 420 | **55** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | Open-source TypeScript runtime (Apache-2.0) for persistent AI agents with batched hybrid memory, pooled local ONNX reranking, verified conversation history, and multi-agent teams. | 🔴 Involved | — | — | 702 | **50** |
| 🔹 **[hex/claude-council](https://github.com/hex/claude-council)** | A Claude Code plugin that asks AI coding agents the same question in parallel. kill -0 to check a council run is still alive. | 🟡 Some setup | — | — | 1k | **49** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 👀 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | Internal API: Agent reads Slack and phone links via authenticated Nitro routes | 🔴 Involved | — | — | 519 | **42** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl), [keli-wen/cospan](https://github.com/keli-wen/cospan), [ai-driven-dev/framework](https://github.com/ai-driven-dev/framework), [ClickHouse/loom](https://github.com/ClickHouse/loom) *(+15 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [nexu-io/open-design](https://github.com/nexu-io/open-design)

> OpenDesign is the 1st collaborative AI design agent workspace.

**Core problems it solves**

- **Mobile access** — *read your DESIGN.md and render in a sandboxed iframe.*
- **Model / provider routing** — *No CLI installed? The BYOK proxy at POST /api/proxy/{anthropic,openai,azure,google,ollama,senseaudio}/stream gives you the same loop (no process spaw…*
- **API gateway / proxy** — *udio}/stream gives you the same loop (no process spawn) — paste baseUrl + apiKey + model, with presets for OpenAI, Atlas Cloud, Anthropic, Azure Open…*
- **Quota sharing / splitting**
- **Session persistence** — *ive runtime adapters for agents that OD launches directly.*
- **Skills & plugins** — *reuse it for your next release, campaign, or update.*
- **Agent runtime** — *the generated project, then reuse it for your next release, campaign, or update.*
- **MCP support** — *r next release, campaign, or update.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 29/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://open-design.ai/install.sh | sh -s <agent>`
- Platforms mentioned: macOS, Windows, Linux, iOS, Web
- Easy. install via npx one-liner, curl | sh installer; needs docker compose up, git clone (build from source); configure database dependency, database migration; one-click setup

**Facts**

- Stars: **114,297** (+123.0/day over 5d)
- Health score: **95/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

#### [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)

> Save a decision in Claude Code.

**Core problems it solves**

- **Session persistence** — *he counts · Inspect the configurations · Reproduce the comparison*
- **Memory & context** — *a token budget and follow it back to the source.*
- **Skills & plugins**
- **Agent runtime** — *Persistent, local-first memory for coding agents.*
- **MCP support** — *scored the same search results at different cutoffs to see which sources survived.*
- **Security & isolation** — *eneration; retain observations and memories*
- **Self-hostable** — *ombines keyword matches with graph results when available.*
- **Cross-agent support** — *Mentions Aider, Claude Code, Cline, Codex*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 51/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y @agentmemory/agentmemory@latest`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. needs npm install/build; configure database dependency, database migration

**Facts**

- Stars: **31,229** (+17.4/day over 5d)
- Health score: **66/100**
- Documentation score: **73/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Aider

#### [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)

> Aaron J.

**Core problems it solves**

- **Multi-agent orchestration** — *-stuck notice reaching a person is not.*
- **Session persistence**
- **Agent runtime** — *# TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents*
- **MCP support** — *Agent Tool pruning leaves out Written to --- --- --- Claude Code single tools .claude/settings.local.json Codex capability packages .codex/config.tom…*
- **Security & isolation** — *in did here, only if you choose Share (Feedback)*
- **GUI / desktop app** — *priced from the usage Droid writes beside each log.*
- **Notifications** — *s reply Esc in the final reply Ctrl+C*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 36/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via npx one-liner; needs git clone (build from source); configure environment variables, config.json/yaml/toml; GUI application

**Facts**

- Stars: **9,825** (+19.4/day over 5d)
- Health score: **64/100**
- Documentation score: **66/100**
- License: MIT
- Language: Python
- Last push: 2026-12-18
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Droid

#### [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)

> Your AI coding agent forgets everything when the session ends.

**Core problems it solves**

- **Session persistence** — *ns, discoveries, accomplished work, next steps, and relevant files.*
- **Memory & context**
- **Agent runtime**
- **MCP support** — *-response failures remain safely blocked with distinct diagnostics; read-only and non-Engram calls are unaffected.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 34/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `brew install gentleman-programming/tap/engram`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via Homebrew install; configure environment variables, database dependency

**Facts**

- Stars: **8,783** (+16.4/day over 5d)
- Health score: **63/100**
- Documentation score: **63/100**
- License: MIT
- Language: Go
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)

> A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP server.

**Core problems it solves**

- **Automatic failover**
- **Multi-agent orchestration** — *ns this session's prior receipt does not yet match the newly written index—it is not an error and requires no further aocimaintain.*
- **Model / provider routing** — *CP host, such as Codex, Claude Code, Cursor, or OpenCode.*
- **Session persistence**
- **Memory & context** — *isting authoritative assets and require no graph database, vector database, or remote graph service.*
- **Agent runtime** — *AOCI-CODE logo — AI-Oriented Cognition Infrastructure*
- **MCP support** — *AOCI-CODE logo — AI-Oriented Cognition Infrastructure*
- **GUI / desktop app** — *ou only need a direct build, run:*

**Getting it running**

- Setup: 🔴 **Involved** (friction 73/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, Web
- Involved setup. install via native installer / package; needs git clone (build from source), make build; configure environment variables, config.json/yaml/toml

**Facts**

- Stars: **3,444** (+3.6/day over 5d)
- Health score: **56/100**
- Documentation score: **77/100**
- License: NOASSERTION
- Language: Go
- Last push: 2027-01-01
- Works with: Claude Code, Codex, OpenCode, Cursor

</details>

## Billing

*Billing & metering*

When several people share capacity, usage must be measured and charged accurately.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 85.1k 🚀 +157/d | **93** |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | description: Native Rust open-source alternative to OpenAI Skydive for Linux, macOS, and Windows. | 🟢 Turnkey | — | — | 7.5k 🚀 +186/d | **89** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 8.3k 🚀 +96/d | **81** |
| ✅ **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 14.8k 🚀 +95/d | **76** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Fast Anything is an open-source profiler and code optimizer for developers and AI coding agents. | 🟡 Some setup | — | — | 8.8k 🚀 +90/d | **75** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 48.5k 🚀 +49/d | **71** |
| ✅ **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 1.1k 🚀 +29/d | **62** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | A full-stack React template for multi-tenant SaaS with sign-in, team workspaces, and Stripe subscriptions. | 🔴 Involved | — | — | 23.8k | **57** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 741 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 493 | **54** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | An MCP server that enables AI assistants like Claude to interact with Odoo ERP systems. | 🟡 Some setup | — | — | 428 | **51** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 925 | **49** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 486 | **48** |

**Also does this:** [future-agi/future-agi](https://github.com/future-agi/future-agi), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork), [AIDotNet/Octopus](https://github.com/AIDotNet/Octopus), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite), [Justin0504/Aegis](https://github.com/Justin0504/Aegis), [seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand.

**Core problems it solves**

- **Parallel execution** — *board a brand once, save the result as a named profile, then add a .diagram-design marker containing profile: to each client project.*
- **Billing & metering** — *; Timeline covers route strip; Unit Grid covers punch card.*
- **Skills & plugins** — *skills/diagram-design/SKILL.md, and installs the whole skill (references/, assets/, scripts/) into every host root you select, including Cursor's:*
- **MCP support** — *arding can update references/style-guide.md; profile commands can read and save profiles under ~/.diagram-design/profiles/; and a project can contain…*
- **Team collaboration**
- **GUI / desktop app** — *ette and fonts so every diagram after this one matches your site)*
- **Cross-agent support** — *Mentions Amp, Claude Code, Cline, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 20/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add cathrynlavery/diagram-design`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via npx one-liner, pip install; needs git clone (build from source); configure OAuth login flow, database dependency; beginner-friendly

**Facts**

- Stars: **85,055** (+156.8/day over 5d)
- Health score: **93/100**
- Documentation score: **73/100**
- License: MIT
- Language: HTML
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [lymvista/DeskDive](https://github.com/lymvista/DeskDive)

> description: Native Rust open-source alternative to OpenAI Skydive for Linux, macOS, and Windows.

**Core problems it solves**

- **Model / provider routing** — *ve voice and vision models, local or cloud.*
- **API gateway / proxy** — *ve voice and vision models, local or cloud.*
- **Billing & metering** — *and real-environment verification summary*
- **Agent runtime** — *ding agent subscription, connect real-time voice or vision models, and stop instantly with one binary under 25 MiB.*
- **MCP support** — *Releases and deskdive.dev.*
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 3/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://deskdive.dev/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, cargo install; configure sign-in required, database dependency; GUI application

**Facts**

- Stars: **7,526** (+185.6/day over 5d)
- Health score: **89/100**
- Documentation score: **74/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [nexu-io/opengame](https://github.com/nexu-io/opengame)

> English · 简体中文 · 日本語

**Core problems it solves**

- **Model / provider routing** — *AAA-grade 3D & shader ambition with **Claude Fable 5.2**, **Opus**, **Codex**, and **Gemini**.*
- **Billing & metering** — *scrapers to deliver three final parcels in 90 seconds.*
- **Agent runtime** — *API-key setup required — open **OpenDesign Game Studio** to create, remix, playtest, and publish games and media directly with the hosted **Super Age…*
- **MCP support** — *d ship 3D mini-games or playable ads in your browser.*
- **Self-hostable** — *enDesign Game Studio** to create, remix, playtest, and publish games and media directly with the hosted **Super Agent** in your browser.*
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Crush, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 23/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame`
- Platforms mentioned: Linux, Web
- Easy. install via npx one-liner; needs npm install/build; configure config file, server/reverse-proxy setup; one-click setup

**Facts**

- Stars: **8,307** (+95.6/day over 5d)
- Health score: **81/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Crush, Droid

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

- Stars: **14,752** (+95.4/day over 5d)
- Health score: **76/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

#### [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

> Fast Anything is an open-source profiler and code optimizer for developers and AI coding agents.

**Core problems it solves**

- **Billing & metering** — *Build from source and run the invoice example From the 4.5 checkout, with Rust 1.101+ and a native linker installed, run the following commands.*
- **Agent runtime**
- **MCP support** — *vidence is inconclusive, Fast Anything can finish without a winner.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 39/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm install --global @el4cteo/fast-anything`
- Platforms mentioned: Windows, Linux
- Some setup. needs npm install/build

**Facts**

- Stars: **8,789** (+90.4/day over 5d)
- Health score: **75/100**
- Documentation score: **46/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-31

</details>

## Parallelism

*Parallel execution*

Tasks run one at a time and you wait; parallelism cuts wall-clock time.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 278.7k 🚀 +422/d | **93** |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Behind it: Kajiyama, S. (2026). What Is Verification-Driven Coding? A Discipline for Not Trusting Generation. | 🟢 Easy | — | — | 20k 🚀 +215/d | **86** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35.1k 🚀 +13/d | **65** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | Complete*: MCP Go aims to provide a full implementation of the core MCP specification Simple: Build MCP servers with minimal boilerplate | 🟡 Some setup | — | — | 9.3k | **58** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.2k 🚀 +11/d | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 731 | **54** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Multi-provider AI chat inside Obsidian — Claude, Gemini, Codex, and Antigravity in one sidebar, with per-tab routing, inline diff editing, academic research skills, and MCP support. | 🟡 Some setup | — | — | 482 | **41** |

**Also does this:** [stablyai/orca](https://github.com/stablyai/orca), [leepokai/Codync](https://github.com/leepokai/Codync), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [callstack/agent-device](https://github.com/callstack/agent-device), [slopus/happy](https://github.com/slopus/happy), [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck), [pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli), [BennyKok/omg.dev](https://github.com/BennyKok/omg.dev) *(+1 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **278,671** (+422.4/day over 5d)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Cursor

#### [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> You say what should change.

**Core problems it solves**

- **Parallel execution**
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 21/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx ffmpeg-skill setup`
- Platforms mentioned: Windows, Web
- Easy. install via npx one-liner; configure environment variables, server/reverse-proxy setup; GUI application

**Facts**

- Stars: **19,962** (+215.0/day over 5d)
- Health score: **86/100**
- Documentation score: **53/100**
- License: NOASSERTION
- Language: Rust
- Last push: 2027-01-01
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

- Stars: **35,106** (+12.8/day over 5d)
- Health score: **65/100**
- Documentation score: **63/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-11-05
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)

> MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger.

**Core problems it solves**

- **Parallel execution** — *ide Claude Code, and merges parallel sessions' work safely once — NeXT-Flow: Work in parallel.*
- **Workspace isolation** — *. The problem is familiar: verification you cannot check, authors reviewing their own work, and parallel sessions colliding.*
- **Model / provider routing**

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://adk.mo.ai.kr/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via curl | sh installer, PowerShell irm | iex installer

**Facts**

- Stars: **1,285** (+0.4/day over 5d)
- Health score: **60/100**
- Documentation score: **65/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code

#### [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)

> Discuss the SDK on Discord

**Core problems it solves**

- **Quota & usage management** — *nously (without task parameter) or asynchronously (with task parameter):*
- **Parallel execution** — *sends task status notifications on completion*
- **MCP support** — *tation of the Model Context Protocol (MCP), enabling seamless integration between LLM applications and external data sources and tools.*
- **Notifications** — *calls tool with task parameter*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 48/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Web
- Some setup. configure OAuth login flow, database dependency

**Facts**

- Stars: **9,308** (+0.6/day over 5d)
- Health score: **58/100**
- Documentation score: **58/100**
- License: MIT
- Language: Go
- Last push: 2027-01-01

</details>

## Gateways

*API gateway / proxy*

Client tools speak one protocol but the upstream speaks another, or you must hide keys.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | Push you to apply below 4.0/5. It will tell you not to. You can override it, and it will say so. Without an AI CLI: standalone Gemini, Ollama and OpenAI-compatible scripts evaluate a JD on their own. | 🟡 Some setup | — | — | 92.1k 🚀 +242/d | **90** |
| 🏆 **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 6k 🚀 +106/d | **83** |
| ✅ **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Set your client's base URL to http://localhost:3000/v1 for OpenAI-compatible clients and use the New API-issued key. Add a channel with your upstream API key, available models, and group assignment; run a channel test. | 🔴 Involved | — | — | 54.5k 🚀 +49/d | **68** |
| ✅ **[tonhowtf/omniget](https://github.com/tonhowtf/omniget)** | Videos, music, galleries, torrents and the courses you bought, from 1,000+ sites . | 🟢 Turnkey · OOTB | ✅ | — | 15.2k 🚀 +16/d | **67** |
| ✅ **[vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network)** | The open-source client that lets AI agents work on vAPI. Payments go straight to the API. | 🟢 Easy · OOTB | ✅ | — | 6.9k 🚀 +25/d | **66** |
| ✅ **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Bifrost is a high-performance AI gateway that unifies access to 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, and more) through a single OpenAI-compatible API. | 🟡 Some setup | — | — | 10.8k 🚀 +19/d | **63** |
| 🔹 **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | An agent that closes its session forgets everything it learned in it. | 🟡 Some setup | — | — | 3.1k 🚀 +5/d | **56** |
| 🔹 **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Give Claude Code, Codex, OpenCode, or DeepSeek Harness a goal once. | 🟢 Easy | — | — | 1.9k | **54** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 443 | **54** |
| 🔹 **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | A self-hosted search gateway for AI agents and AI clients. Client API compatibility: v0.3.1 includes the first SearXNG, Exa, Tavily, Search1API and Firecrawl single-page adapters. | 🔴 Involved | — | — | 1.3k | **53** |
| 🔹 **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | Mnemon helps agents remember decisions across sessions, find the conversation behind a decision and follow how it changed. | 🔴 Involved | — | — | 818 | **52** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 569 | **51** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [decolua/9router](https://github.com/decolua/9router), [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop), [seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **92,125** (+241.8/day over 5d)
- Health score: **90/100**
- Documentation score: **77/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-01
- Works with: Claude Code, Codex, OpenCode, Cursor

#### [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)

> 20 AI testers on 20 different phones, in parallel, on GitHub's free runners.

**Core problems it solves**

- **API gateway / proxy** — *en one table of goals, scores and issues (how).*
- **Skills & plugins** — *esters runs persona testers in desktop and phone browsers from Claude Code, and turns each path into a Playwright test.*
- **GUI / desktop app** — *flow here stays free, open source and complete.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 30/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Linux, iOS, Android, Web
- Easy. No setup signals found in the README.

**Facts**

- Stars: **6,000** (+106.2/day over 5d)
- Health score: **83/100**
- Documentation score: **74/100**
- License: MIT
- Language: Python
- Last push: 2027-01-01
- Works with: Claude Code

#### [QuantumNous/new-api](https://github.com/QuantumNous/new-api)

> An AI gateway for models, applications, and agents

**Core problems it solves**

- **Model / provider routing**
- **API gateway / proxy** — *gure container variables in Compose's environment or envfile; copying .env.example alone does not inject variables into the container.*
- **Usage analytics** — *DeepSeek, Qwen, and other compatible services.*
- **Skills & plugins** — *plugin installation states, usage, prices, and costs shown below are simulated data.*
- **Security & isolation** — *Asynchronous tasks Extend image, video, and other task APIs with JavaScript plugins, including task status and output retrieval Web console Configure…*
- **Self-hostable**
- **GUI / desktop app** — *pgrade, run docker compose up -d --timeout 180 new-api to give the old container up to three minutes to finish active requests and write pending batc…*

**Getting it running**

- Setup: 🔴 **Involved** (friction 100/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run --name new-api -d --restart unless-stopped \`
- Platforms mentioned: Windows, Linux, Web
- Involved setup. needs docker compose up, docker run; configure API key configuration, OAuth login flow; GUI application

**Facts**

- Stars: **54,515** (+49.2/day over 5d)
- Health score: **68/100**
- Documentation score: **75/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2027-01-01

#### [tonhowtf/omniget](https://github.com/tonhowtf/omniget)

> Videos, music, galleries, torrents and the courses you bought, from 1,000+ sites .

**Core problems it solves**

- **API gateway / proxy**
- **Agent runtime** — *A free, open source downloader for Windows, macOS and Linux.*
- **MCP support** — *i CLI, Cursor or any agent that runs commands:*
- **GUI / desktop app** — *and a cleaner that shows its plan before it runs.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor, Gemini CLI*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 8/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via native installer / package; configure server/reverse-proxy setup; one-click setup

**Facts**

- Stars: **15,177** (+15.9/day over 42d)
- Health score: **67/100**
- Documentation score: **53/100**
- License: GPL-3.0
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor

#### [vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network)

> The open-source client that lets AI agents work on vAPI.

**Core problems it solves**

- **API gateway / proxy** — *ols; find work, deliver it and get paid from USDC escrow.*
- **MCP support** — *t that lets AI agents work on vAPI.*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 22/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npm i -g vapi-network`
- Platforms mentioned: Linux
- Easy. install via npx one-liner; configure API key configuration

**Facts**

- Stars: **6,902** (+25.2/day over 23d)
- Health score: **66/100**
- Documentation score: **52/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex

</details>

## Model Routing

*Model / provider routing*

You want one agent to run on a different model or provider than its default.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 14.2k 🚀 +453/d | **86** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 35k 🚀 +254/d | **82** |
| 🔹 **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | These SEO skills work with matching Search Console exports without Ryze. | 🟡 Some setup | — | — | 13.2k 🚀 +13/d | **58** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | Repository containing reference implementations of MCP (Model Context Protocol) servers for managing and interacting with Oracle products. | 🟢 Easy | — | — | 500 | **54** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.6k 🚀 +19/d | **53** |
| 🔹 **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | Run an experimental ARC-AGI-3 harness from the ChatGPT UI. Bounded contrastive harness development: @metaharness/darwin/contrastive adds scoped proposals, actual probes, selective composition and metered experiment memo… | 🟡 Some setup | — | — | 800 | **53** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | A coding agent for any model. | 🟢 Turnkey · OOTB | ✅ | — | 370 | **51** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |
| 👀 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | arXiv Review Paper Harness is an agentic harness for writing machine-learning and AI review papers in LaTeX. | 🟢 Easy | — | — | 512 | **41** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [microsoft/FreeHand](https://github.com/microsoft/FreeHand), [future-agi/omega](https://github.com/future-agi/omega), [langfuse/langfuse](https://github.com/langfuse/langfuse), [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth), [QuantumNous/new-api](https://github.com/QuantumNous/new-api) *(+24 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **14,189** (+452.6/day over 5d)
- Health score: **86/100**
- Documentation score: **40/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **35,001** (+254.4/day over 5d)
- Health score: **82/100**
- Documentation score: **58/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-11-26
- Works with: Claude Code, Codex

#### [Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)

> These SEO skills work with matching Search Console exports without Ryze.

**Core problems it solves**

- **Model / provider routing**
- **Skills & plugins** — *Ryze AI - Open SEO MCP Skills: MIT-licensed SEO and GEO skills for Claude with hosted MCP*
- **MCP support** — *Ryze AI - Open SEO MCP Skills: MIT-licensed SEO and GEO skills for Claude with hosted MCP*
- **Cross-agent support** — *Mentions Claude Code, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 50/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Linux
- Some setup. needs git clone (build from source); configure sign-in required; one-click setup

**Facts**

- Stars: **13,242** (+12.8/day over 5d)
- Health score: **58/100**
- Documentation score: **42/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-31
- Works with: Claude Code, Cursor

#### [oracle/mcp](https://github.com/oracle/mcp)

> Repository containing reference implementations of MCP (Model Context Protocol) servers for managing and interacting with Oracle products.

**Core problems it solves**

- **Multi-agent orchestration**
- **Model / provider routing** — *CLI-backed option when you specifically need OCI CLI commands:*
- **Agent runtime** — *phost configuration json file that you made above*
- **MCP support** — *# Oracle MCP Server Repository*
- **Security & isolation**
- **Cross-agent support** — *Mentions Cline, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 28/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `uvx oracle.oci-cloud-mcp-server@latest`
- Platforms mentioned: macOS, Windows, Linux
- Easy. install via npx one-liner, uvx one-liner; configure API key configuration, config file

**Facts**

- Stars: **500** (+0.6/day over 5d)
- Health score: **54/100**
- Documentation score: **61/100**
- License: UPL-1.0
- Language: Python
- Last push: 2026-12-31
- Works with: Cursor, Cline / Roo

#### [t3dotgg/tstack](https://github.com/t3dotgg/tstack)

> The agent skills I use every day, cleaned up so anyone can use them.

**Core problems it solves**

- **Automatic failover**
- **Multi-agent orchestration** — *abysit-pr, modernize, and catch-up use leaving-pr-comments.*
- **Model / provider routing** — *dernize, and catch-up use leaving-pr-comments.*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 51/100)
- Out of the box: no
- Non-programmer friendly: no
- Some setup. needs git clone (build from source)

**Facts**

- Stars: **5,600** (+19.2/day over 5d)
- Health score: **53/100**
- Documentation score: **25/100**
- License: MIT
- Language: Python
- Last push: 2026-12-14
- Works with: Claude Code, Codex

</details>

## Analytics

*Usage analytics*

You want to know where tokens and money actually went.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 165.6k 🚀 +256/d | **94** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 8.4k 🚀 +304/d | **82** |
| ✅ **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | monetization-strategy — Brainstorm 3–5 monetization strategies with validation experiments market-segments — Identify 3–5 customer segments with demographics, JTBD, and product fit | 🟢 Easy | — | — | 29.2k 🚀 +30/d | **64** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | please update, then run pjm init --agent <client> once for each AI client. Small at session start: about 3,700 to 7,600 tokens, measured on nine real | 🟢 Turnkey | — | — | 913 | **59** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 Turnkey | — | — | 400 | **53** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **50** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Compress: Chunks are truncated to signatures + docstrings (or LLM-summarized if Ollama is running). | 🟡 Some setup | — | — | 476 | **47** |

**Also does this:** [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop), [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [farion1231/cc-switch](https://github.com/farion1231/cc-switch)

> Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files.

**Core problems it solves**

- **Multi-account switching** — *- **Accounts (Beta)** — Sign in to multiple accounts across Claude, GitHub Copilot, ChatGPT, xAI (Grok), Kimi Code, Antigravity, WorkBuddy, WorkBuddy…*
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

- Stars: **165,631** (+256.2/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot
- *Why it is seeded: The incumbent all-in-one provider/account switcher for Claude Code, Codex and friends.*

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

- Stars: **8,425** (+304.0/day over 5d)
- Health score: **82/100**
- Documentation score: **56/100**
- License: MIT
- Language: HTML
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Cursor, Droid

#### [phuryn/pm-skills](https://github.com/phuryn/pm-skills)

> Designed for Claude Code and Cowork.

**Core problems it solves**

- **Usage analytics** — *gles that differentiate us from Notion*
- **Skills & plugins** — *edge), you can force loading skills with /plugin-name:skill-name or /skill-name (Claude will add the prefix).*
- **Notifications** — *framework should I use for a 50-item backlog?*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor, Gemini CLI*

**Getting it running**

- Setup: 🟢 **Easy** (friction 27/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Windows, Linux
- Easy. install via native installer / package; configure database dependency, database migration; beginner-friendly

**Facts**

- Stars: **29,159** (+30.4/day over 5d)
- Health score: **64/100**
- Documentation score: **53/100**
- License: MIT
- Last push: 2026-11-08
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor

#### [riponcm/projectmem](https://github.com/riponcm/projectmem)

> please update, then run pjm init --agent <client> once for each AI client.

**Core problems it solves**

- **Model / provider routing**
- **Usage analytics** — *ooks, or the edit hook for an agent*
- **Memory & context** — *es the Memory-as-Governance framing, memory that acts on the*
- **Agent runtime** — *projectmem: memory for AI coding agents*
- **MCP support** — *it hook that shows a file's lessons before*
- **GUI / desktop app** — *x also the edit hook that shows a file's lessons before*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `pipx install projectmem          # or: pip install projectmem`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via pip install; configure config.json/yaml/toml, database dependency; no-code positioning

**Facts**

- Stars: **913** (+0.8/day over 5d)
- Health score: **59/100**
- Documentation score: **68/100**
- License: MIT
- Language: Python
- Last push: 2026-12-30
- Works with: Claude Code, Codex, Cursor

#### [mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)

> English | 简体中文 | 繁體中文 | 廣東話 | 日本語 | 한국어 | Español | Bahasa Indonesia | Italiano | Português | Türkçe | Tiếng Việt | ไทย

**Core problems it solves**

- **Usage analytics** — *es and expanded related work section (Kiji Inspector, Safe-SAIL, CC-Delta, MCP Threat Modeling)*
- **Skills & plugins** — *the connected client lists with the server you expected.*
- **Agent runtime**
- **MCP support** — *nd every module, how they connect, and where to look before making any claim about the code.*
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Aider, Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 18/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm install -g @mcpware/cross-code-organizer`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, global npm install; needs npm install/build; configure config file, database migration; one-click setup

**Facts**

- Stars: **400** (+0.2/day over 5d)
- Health score: **53/100**
- Documentation score: **64/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode, Cursor, Aider

</details>

## Providers

*Multi-provider aggregation*

Many subscriptions and API keys are scattered; you want one endpoint for all of them.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 704 | **60** |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.9k 🚀 +13/d | **59** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation. | 🟢 Easy | — | — | 983 | **54** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | 本地 API：为 Codex 连接提供多账号、调度策略及独立访问密钥，支持模型范围和 Token 上限控制。 模型与配置：按客户端能力选择模型。 | 🟡 Some setup | — | — | 547 | **51** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams. | 🟡 Some setup | — | — | 597 | **40** |

**Also does this:** [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [kivio-app/kivio](https://github.com/kivio-app/kivio)

> macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化

**Core problems it solves**

- **Quota & usage management** — *l:generate && npm run protocol:check；模型资料库由 kivio-models 维护。*
- **Mobile access** — *gent 节点、HTTP、命令与条件分支）与按日历 / Cron / 文件变更 / 本机 Webhook 向绑定对话投递消息的 定时任务。*
- **Multi-agent orchestration** — *（亦支持无头服务端 kivio up），把 10+ 本地编码 CLI 调度与跨代理派工、纯 Rust 内置 Agent 循环、数字员工（Bots）与 13 平台消息渠道、定时与可视化自动化工作流 收进同一个工作区，并附带可选的 翻译 / 截图 OCR / Lens 视觉问答 桌面辅助工具。*
- **Workspace isolation** — *tch 导入或单独指定第三方供应商与环境变量，仅对 Kivio 拉起的进程生效，不修改本机原有的 ~/.claude、~/.codex 等配置文件。*
- **Multi-provider aggregation** — *t 节点、HTTP、命令与条件分支）与按日历 / Cron / 文件变更 / 本机 Webhook 向绑定对话投递消息的 定时任务。*
- **API gateway / proxy** — *段气泡、本地文转图、语音转文字、群聊上下文与 IM 侧远程审批（详见 消息渠道说明）。*
- **Memory & context** — *- 数字员工（Bots）与多平台消息渠道（IM） — 为专项角色创建拥有独立家目录、长期记忆与事项看板的数字员工，并可在「设置 → 消息渠道」一键挂载 13 大免公网 IP 平台（飞书 / 企业微信 / 个人微信 / QQ 官方 & OneBot 个人号 / Telegram / 钉钉 / Dis…*
- **Skills & plugins** — *可按需启用宿主机内置远程网页网关或无头服务 kivio up，通过局域网、Tailscale、SSH 隧道或 Kivio Link（支持官方托管与 kivio-app/kivio-link Docker 配对码自建）在多台电脑与手机端统一管理项目、对话、Bot 与待处理事项。*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 17/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npm install`
- Platforms mentioned: macOS, Windows
- Turnkey. install via native installer / package; needs npm install/build; configure API key configuration; GUI application

**Facts**

- Stars: **704** (+1.8/day over 5d)
- Health score: **60/100**
- Documentation score: **75/100**
- License: MIT
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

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

- Stars: **4,901** (+13.2/day over 5d)
- Health score: **59/100**
- Documentation score: **65/100**
- License: Apache-2.0
- Language: Python
- Last push: 2027-01-01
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

- Stars: **983** (+0.0/day over 8d)
- Health score: **54/100**
- Documentation score: **65/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-18
- Works with: Claude Code, OpenCode

#### [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

> 简体中文 · English · 版本下载 · 问题反馈

**Core problems it solves**

- **Multi-account switching** — *Desktop 可在客户端内登录，也可选择 API / 第三方连接进入原生 Code / Cowork。*
- **Quota & usage management** — *Responses 的 imagegeneration 工具，两种上游路径独立。*
- **Workspace isolation**
- **Multi-provider aggregation**
- **API gateway / proxy** — *载，不携带 API 密钥或继承环境代理，限制访问其他私有地址，并校验大小与格式；下载需要代理的网络应使用 Base64 返回。*
- **Billing & metering** — *CLI 实例时，自动补齐本机 ~/.codex/skills 中的个人技能入口，已有实例和会话副本同样适用。*
- **Agent runtime**
- **MCP support** — *它与本地 API 的图片编辑、流式转发能力范围不同。*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 45/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx electron-builder --mac --arm64 --publish never`
- Platforms mentioned: macOS, Windows, Linux
- Some setup. install via npx one-liner; needs git clone (build from source), npm install/build; configure API key configuration, OAuth login flow; GUI application

**Facts**

- Stars: **547** (+0.0/day over 5d)
- Health score: **51/100**
- Documentation score: **58/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-25
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **597** (+0.8/day over 5d)
- Health score: **40/100**
- Documentation score: **48/100**
- License: MIT
- Language: Go
- Last push: 2026-09-13
- Works with: Claude Code, Codex, OpenCode

</details>

## Accounts

*Multi-account switching*

One subscription's quota runs out; you need to rotate between several accounts without re-logging-in by hand.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 140.9k 🚀 +143/d | **89** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.4k 🚀 +24/d | **70** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.5k 🚀 +32/d | **69** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 3k | **55** |

**Also does this:** [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [decolua/9router](https://github.com/decolua/9router), [cita-777/metapi](https://github.com/cita-777/metapi), [Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager), [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth), [shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)

<details>
<summary><b>Why these tools — 4 detailed breakdowns</b></summary>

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

- Stars: **140,930** (+143.2/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-28
- Works with: Codex, Cursor
- *Why it is seeded: OpenAI's local coding agent.*

#### [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)

> Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods

**Core problems it solves**

- **Multi-account switching**
- **Remote control** — *versations in a mobile-friendly UI at localhost:9876*
- **Multi-agent orchestration** — *e session per account for cleaner IP isolation.*
- **Workspace isolation** — *ndition Docs sweep, build-test-fix, adversarial review*
- **Session persistence** — *pl marketplace Champion Kit*
- **Skills & plugins** — *alidator and scanned by NVIDIA SkillSpector.*
- **MCP support** — *open the conversation browser from another device, forward the port over SSH: ssh -L 9876:localhost:9876 .*
- **Security & isolation** — *Timeouts, permissions, status lines*

**Getting it running**

- Setup: 🟢 **Easy** (friction 28/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx claude-code-templates@latest`
- Platforms mentioned: Linux, Web
- Easy. install via npx one-liner; configure database dependency, server/reverse-proxy setup

**Facts**

- Stars: **35,379** (+23.8/day over 5d)
- Health score: **70/100**
- Documentation score: **67/100**
- License: MIT
- Language: Python
- Last push: 2027-01-01
- Works with: Claude Code

#### [qybaihe/bla](https://github.com/qybaihe/bla)

> English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Roman Urdu · Română

**Core problems it solves**

- **Multi-account switching**
- **Multi-agent orchestration** — *Your host agent orchestrates BLA's MCP tools (blaweaveplan → source-level logic weaving & string encryption → blaverifyweave → blaharden → blaverify)…*
- **Agent runtime** — *s, integrity coverage, and nextSteps, then run your project's own tests against the promoted build before releasing.*
- **MCP support** — *The open-source Counter-REA Blue Defense MCP & CLI that protects your own software releases against AI reverse-engineering agents (morluto/rea, auton…*
- **GUI / desktop app** — *Breakers)** Targets analyzer limits such as primitive-candidates, alias-selections, the ASAR header budget, WASM interface representation, SQLite col…*

**Getting it running**

- Setup: 🟢 **Easy** (friction 35/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y bla-agents@3.16.0 harden . --dry-run`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android
- Easy. install via npx one-liner; needs git clone (build from source), npm install/build; configure database dependency; one-click setup

**Facts**

- Stars: **9,488** (+32.0/day over 5d)
- Health score: **69/100**
- Documentation score: **81/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-30

#### [Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)

> codex-auth is a command-line tool for switching Codex accounts.

**Core problems it solves**

- **Multi-account switching** — *nction MenuComplete to your profile.*
- **GUI / desktop app** — *napshot from hours ago instead of your latest state.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 21/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `npm install -g @loongphy/codex-auth`
- Easy. install via npx one-liner, global npm install; needs npm install/build; configure environment variables, sign-in required; GUI application

**Facts**

- Stars: **2,966** (+1.2/day over 5d)
- Health score: **55/100**
- Documentation score: **38/100**
- License: MIT
- Language: Zig
- Last push: 2026-12-03
- Works with: Codex

</details>

---

## Cross-listed tools

These tools solve problems in more than one area, so they appear under several headings. Each is described in full only under its primary category.

| Tool | Primary | Also listed under |
| --- | --- | --- |
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Sessions | Gateways, Model Routing |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Analytics | Billing, Model Routing |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Model Routing, Parallelism |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Parallelism | Mobile, Sessions |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | Gateways | Model Routing |
| **[openai/codex](https://github.com/openai/codex)** | Accounts | Model Routing |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Model Routing, Model Routing |
| **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | Billing | Model Routing |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Gateways | Agent Runtime & Desktop UI, Sessions |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Gateways, Sessions |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Model Routing |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Gateways | Agent Runtime & Desktop UI, Sessions |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Gateways, Model Routing |
| **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Gateways | Desktop UI, Model Routing |
| **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | Model Routing | Model Routing |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Gateways | Agent Runtime & Desktop UI, Billing |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Gateways | Billing, Mobile |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Gateways, Model Routing |
| **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Gateways | Billing, Model Routing |
| **[future-agi/omega](https://github.com/future-agi/omega)** | Gateways | Desktop UI, Model Routing |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Model Routing | Desktop UI |
| **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | Model Routing | Model Routing |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Agent Runtime & Desktop UI, Desktop UI |
| **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Gateways | Desktop UI, Model Routing |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Model Routing |
| **[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)** | Gateways | Model Routing |
| **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Billing | Accounts |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Gateways, Model Routing |
| **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Model Routing | Desktop UI |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Agent Runtime & Desktop UI, Gateways |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Gateways | Model Routing, Model Routing |
| **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | Desktop UI | Model Routing |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | Desktop UI | Model Routing |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Isolation & Parallelism, Parallelism |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Billing, Gateways |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Gateways, Isolation & Parallelism |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Accounts | Desktop UI, Sessions |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Accounts | Model Routing |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Accounts, Model Routing |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Gateways | Desktop UI, Model Routing |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Gateways | Gateways, Model Routing |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Agent Runtime & Desktop UI | Accounts, Desktop UI |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Gateways, Parallelism |
| **[flyhero/antumi](https://github.com/flyhero/antumi)** | Billing | Model Routing |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Billing | Model Routing, Sessions |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[tonhowtf/omniget](https://github.com/tonhowtf/omniget)** | Gateways | Model Routing |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Sessions | Agent Runtime & Desktop UI, Gateways |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Parallelism | Desktop UI, Model Routing |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Accounts, Gateways |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | Mobile | Isolation & Parallelism, Parallelism |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | Analytics | Desktop UI |
| **[slopus/happy](https://github.com/slopus/happy)** | Mobile | Model Routing, Parallelism |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | Gateways | Billing, Parallelism |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Agent Runtime & Desktop UI, Sessions |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Gateways | Model Routing |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Agent Runtime & Desktop UI, Desktop UI |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | Billing | Analytics, Gateways |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Gateways, Model Routing |
| **[generalaction/emdash](https://github.com/generalaction/emdash)** | Isolation & Parallelism | Model Routing |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Parallelism, Sessions |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Model Routing, Model Routing |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Mobile | Gateways, Model Routing |
| **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Agent Runtime & Desktop UI | Model Routing |
| **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | Agent Runtime & Desktop UI | Sessions |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Isolation & Parallelism | Mobile, Parallelism |
| **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | Parallelism | Isolation & Parallelism |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Providers | Agent Runtime & Desktop UI, Model Routing |
| **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Providers | Analytics |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Analytics | Model Routing |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation & Parallelism | Agent Runtime & Desktop UI, Parallelism |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation & Parallelism | Desktop UI, Model Routing |
| **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Mobile | Model Routing, Model Routing |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Isolation & Parallelism | Model Routing, Sessions |
| **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Billing | Isolation & Parallelism |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | Desktop UI | Model Routing |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Agent Runtime & Desktop UI | Desktop UI, Model Routing |
| **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | Desktop UI | Model Routing, Model Routing |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Isolation & Parallelism | Mobile, Parallelism |
| **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | Mobile | Model Routing, Model Routing |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Agent Runtime & Desktop UI | Desktop UI, Sessions |
| **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Gateways | Agent Runtime & Desktop UI, Sessions |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation & Parallelism | Mobile, Model Routing |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | Gateways | Agent Runtime & Desktop UI, Sessions |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Sessions | Desktop UI, Model Routing |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Isolation & Parallelism | Desktop UI, Model Routing |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | Agent Runtime & Desktop UI | Desktop UI, Model Routing |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | Isolation & Parallelism | Desktop UI, Model Routing |
| **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Mobile | Billing, Gateways |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Accounts, Gateways |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Billing | Accounts, Model Routing |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Gateways, Model Routing |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Agent Runtime & Desktop UI | Model Routing, Sessions |
| **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Parallelism | Agent Runtime & Desktop UI, Desktop UI |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | Desktop UI | Model Routing |
| **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Accounts, Model Routing |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Gateways | Gateways, Model Routing |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | Isolation & Parallelism | Desktop UI |
| **[routatic/proxy](https://github.com/routatic/proxy)** | Providers | Model Routing |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Model Routing, Providers |
| **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | Parallelism | Desktop UI |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | Agent Runtime & Desktop UI | Model Routing |
| **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Billing | Agent Runtime & Desktop UI, Sessions |
| **[oracle/mcp](https://github.com/oracle/mcp)** | Model Routing | Agent Runtime & Desktop UI |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Billing | Agent Runtime & Desktop UI, Isolation & Parallelism |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Gateways | Gateways, Model Routing |
| **[ftooling/fcode](https://github.com/ftooling/fcode)** | Isolation & Parallelism | Model Routing |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | Model Routing | Desktop UI |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Agent Runtime & Desktop UI | Isolation & Parallelism, Model Routing |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Agent Runtime & Desktop UI | Gateways, Sessions |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Gateways | Agent Runtime & Desktop UI, Sessions |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | Analytics | Model Routing |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Accounts, Analytics |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | Agent Runtime & Desktop UI | Sessions |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Agent Runtime & Desktop UI | Model Routing |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Agent Runtime & Desktop UI | Model Routing |
| **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | Gateways | Agent Runtime & Desktop UI, Desktop UI |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Agent Runtime & Desktop UI | Model Routing, Sessions |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | Agent Runtime & Desktop UI | Model Routing |
| **[memoket/memoket-kite](https://github.com/memoket/memoket-kite)** | Agent Runtime & Desktop UI | Model Routing |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | Desktop UI | Model Routing |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Model Routing |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Parallelism, Sessions |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Desktop UI, Model Routing |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Gateways | Billing, Model Routing |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Providers | Billing, Billing |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | Desktop UI | Model Routing |
| **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | Billing | Desktop UI, Model Routing |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Agent Runtime & Desktop UI, Sessions |
| **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | Parallelism | Gateways, Isolation & Parallelism |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Analytics | Agent Runtime & Desktop UI, Isolation & Parallelism |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | Sessions | Agent Runtime & Desktop UI |
| **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Agent Runtime & Desktop UI | Sessions |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | Desktop UI | Agent Runtime & Desktop UI |
| **[hex/claude-council](https://github.com/hex/claude-council)** | Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | Mobile | Model Routing, Parallelism |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | Desktop UI | Agent Runtime & Desktop UI, Sessions |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Parallelism, Sessions |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Gateways | Billing, Model Routing |
| **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Analytics | Sessions |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Accounts, Gateways |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Gateways | Billing, Gateways |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | Sessions | Model Routing |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Parallelism | Desktop UI |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Agent Runtime & Desktop UI, Sessions |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | Desktop UI | Agent Runtime & Desktop UI, Sessions |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.33x the stars (54,147 vs 165,631) |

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
| **[AndrewDryga/emisar](https://github.com/andrewdryga/emisar)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 62.71x the stars (29,537 vs 471) | 🤖 auto (high) |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.34x the stars (332,891 vs 17,212) | 🤖 auto (high) |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 310.75x the stars (165,631 vs 533) | 🤖 auto (high) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 92.14x the stars (35,106 vs 381) | 🤖 auto (high) |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 81.31x the stars (39,274 vs 483) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 7.48x the stars (7,615 vs 1,018) | 🤖 auto (high) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 71.49x the stars (278,671 vs 3,898) | 🤖 auto (high) |
| **[google/artemis](https://github.com/google/artemis)** | **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 8.98x the stars (179,390 vs 19,968) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 55.11x the stars (29,537 vs 536) | 🤖 auto (high) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[microsoft/TokenEconomizer](https://github.com/microsoft/tokeneconomizer)** | 19.77x the stars (9,825 vs 497) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 3.48x the stars (1,147 vs 330) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 66.45x the stars (39,274 vs 591) | 🤖 auto (high) |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | 19.18x the stars (12,927 vs 674) | 🤖 auto (high) |
| **[linxidnju/OpenTag](https://github.com/linxidnju/opentag)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 65.78x the stars (29,537 vs 449) | 🤖 auto (high) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 520.14x the stars (332,891 vs 640) | 🤖 auto (high) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 23.09x the stars (29,537 vs 1,279) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 147.30x the stars (332,891 vs 2,260) | 🤖 auto (high) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 473.13x the stars (278,671 vs 589) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[callstack/agent-device](https://github.com/callstack/agent-device)** | 11.83x the stars (5,963 vs 504) | 🤖 auto (high) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.67x the stars (33,842 vs 7,254) | 🤖 auto (medium) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 89.81x the stars (278,671 vs 3,103) | 🤖 auto (high) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 7.19x the stars (17,498 vs 2,434) | 🤖 auto (medium) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.71x the stars (3,103 vs 1,146) | 🤖 auto (high) |
| **[0xK3vin/MegaMemory](https://github.com/0xk3vin/megamemory)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 9.12x the stars (8,783 vs 963) | 🤖 auto (medium) |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | **[DeusData/codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp)** | 8.95x the stars (50,533 vs 5,644) | 🤖 auto (medium) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.36x the stars (70,221 vs 3,141) | 🤖 auto (medium) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.95x the stars (1,635 vs 554) | 🤖 auto (medium) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[nejib1/Free-LLM](https://github.com/nejib1/free-llm)** | 2.58x the stars (1,528 vs 592) | 🤖 auto (high) |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 12.63x the stars (29,537 vs 2,339) | 🤖 auto (medium) |
| **[SethGammon/Citadel](https://github.com/sethgammon/citadel)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 1.93x the stars (1,831 vs 947) | 🤖 auto (high) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 4.75x the stars (48,529 vs 10,227) | 🤖 auto (medium) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.71x the stars (1,635 vs 603) | 🤖 auto (medium) |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | 1.62x the stars (606 vs 374) | 🤖 auto (medium) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 1.79x the stars (1,635 vs 913) | 🤖 auto (high) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | 1.41x the stars (606 vs 430) | 🤖 auto (medium) |
| **[LeoYeAI/talewell](https://github.com/leoyeai/talewell)** | **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 1.37x the stars (752 vs 548) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 20k | 🔻 Superseded | 8.98x the stars (179,390 vs 19,968) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 17.2k | 🔻 Superseded | 19.34x the stars (332,891 vs 17,212) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 10.2k | 🔻 Superseded | 4.75x the stars (48,529 vs 10,227) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.3k | 🔻 Superseded | 4.67x the stars (33,842 vs 7,254) |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | agent-runtime-desktop-ui | 5.6k | 🔻 Superseded | 8.95x the stars (50,533 vs 5,644) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | parallelism | 3.9k | 🔻 Superseded | 71.49x the stars (278,671 vs 3,898) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | gateways | 3.1k | 🔻 Superseded | 22.36x the stars (70,221 vs 3,141) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | parallelism | 3.1k | 🔻 Superseded | 89.81x the stars (278,671 vs 3,103) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | gateways | 2.4k | 🔻 Superseded | 7.19x the stars (17,498 vs 2,434) |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.3k | 🔻 Superseded | 12.63x the stars (29,537 vs 2,339) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 2.3k | 🔻 Superseded | 147.30x the stars (332,891 vs 2,260) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 23.09x the stars (29,537 vs 1,279) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.71x the stars (3,103 vs 1,146) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 Superseded | 7.48x the stars (7,615 vs 1,018) |
| **[0xK3vin/MegaMemory](https://github.com/0xK3vin/MegaMemory)** | sessions | 963 | 🔻 Superseded | 9.12x the stars (8,783 vs 963) |
| **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | isolation-parallelism | 947 | 🔻 Superseded | 1.93x the stars (1,831 vs 947) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | agent-runtime-desktop-ui | 913 | 🔻 Superseded | 1.79x the stars (1,635 vs 913) |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | model-routing | 674 | 🔻 Superseded | 19.18x the stars (12,927 vs 674) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | gateways | 640 | 🔻 Superseded | 520.14x the stars (332,891 vs 640) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | agent-runtime-desktop-ui | 603 | 🔻 Superseded | 2.71x the stars (1,635 vs 603) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 592 | 🔻 Superseded | 2.58x the stars (1,528 vs 592) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 591 | 🔻 Superseded | 66.45x the stars (39,274 vs 591) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | parallelism | 589 | 🔻 Superseded | 473.13x the stars (278,671 vs 589) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | agent-runtime-desktop-ui | 554 | 🔻 Superseded | 2.95x the stars (1,635 vs 554) |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | agent-runtime-desktop-ui | 548 | 🔻 Superseded | 1.37x the stars (752 vs 548) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 536 | 🔻 Superseded | 55.11x the stars (29,537 vs 536) |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | analytics | 533 | 🔻 Superseded | 310.75x the stars (165,631 vs 533) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 504 | 🔻 Superseded | 11.83x the stars (5,963 vs 504) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions | 497 | 🔻 Superseded | 19.77x the stars (9,825 vs 497) |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways | 483 | 🔻 Superseded | 81.31x the stars (39,274 vs 483) |
| **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | mobile | 471 | 🔻 Superseded | 62.71x the stars (29,537 vs 471) |
| **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | mobile | 449 | 🔻 Superseded | 65.78x the stars (29,537 vs 449) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | agent-runtime-desktop-ui | 430 | 🔻 Superseded | 1.41x the stars (606 vs 430) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | parallelism | 381 | 🔻 Superseded | 92.14x the stars (35,106 vs 381) |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | agent-runtime-desktop-ui | 374 | 🔻 Superseded | 1.62x the stars (606 vs 374) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | desktop-ui | 330 | 🔻 Superseded | 3.48x the stars (1,147 vs 330) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2027-01-01 12:51 UTC. 236 live tools · 128 candidates rejected by the quality gates.</sub>
