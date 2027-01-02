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

**227 tools** across **15 categories** · **44 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2027-01-02 11:32 UTC**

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

- [Desktop UI](#desktop-ui) — 40 tools
- [Mobile](#mobile) — 32 tools
- [Gateways](#gateways) — 26 tools
- [Memory & Sessions](#memory-sessions) — 24 tools
- [Isolation](#isolation) — 19 tools
- [Billing](#billing) — 17 tools
- [Agent Runtime & Desktop UI](#agent-runtime-desktop-ui) — 12 tools
- [Billing](#billing) — 11 tools
- [Model Routing](#model-routing) — 9 tools
- [Agent Runtime](#agent-runtime) — 8 tools
- [Parallelism](#parallelism) — 8 tools
- [Security](#security) — 6 tools
- [Analytics](#analytics) — 6 tools
- [Providers](#providers) — 5 tools
- [Accounts](#accounts) — 4 tools
- [Cross-listed tools](#cross-listed-tools) — tools that span several categories
- [Challengers](#-challengers) — newer tools that may overtake an incumbent
- [The Graveyard](#-the-graveyard) — retired tools and why
- [Contributing](#contributing)

---

## Desktop UI

*Skills & plugins*

The base agent lacks your workflows; you need to extend it.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | Small and portable. Native programs under 9 MB each, or 3 MB of WebAssembly for Node.js, browsers and edge workers. Reference: language and formats, command line, MCP, JavaScript and HTTP | 🟢 Turnkey | — | — | 44k 🚀 +618/d | **88** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. For foldout, link paper.css and defer paper.js. | 🟢 Easy | — | — | 136.4k 🚀 +400/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | Cinetic Studio is a motion design skill for coding agents. | 🟢 Turnkey · OOTB | ✅ | — | 17.5k 🚀 +515/d | **86** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 8.9k 🚀 +193/d | **84** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 91.8k 🚀 +208/d | **83** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Rust Anything records what a program does, replays the same inputs against Rust and shows you where the two differ. | 🟢 Easy | — | — | 19.2k 🚀 +106/d | **81** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 10.7k 🚀 +101/d | **75** |
| ✅ **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 33.7k 🚀 +82/d | **74** |
| ✅ **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Develop ideas with context and review documents with fresh eyes. | 🟡 Some setup | — | — | 28.9k 🚀 +70/d | **73** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.8k 🚀 +30/d | **71** |
| ✅ **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | Voice and private configuration: configure only when needed, or skip it; the legacy koubo entry point remains compatible. Image-tool integration: create a plan first, let the agent call the tools, then validate and coll… | 🟢 Turnkey · OOTB | ✅ | — | 9.4k 🚀 +36/d | **71** |
| ✅ **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | earshot makes sound effects for a coding agent, which cannot hear them. Understanding requests. | 🟡 Some setup | — | — | 8.4k 🚀 +78/d | **71** |
| ✅ **[wshobson/agents](https://github.com/wshobson/agents)** | New: A deterministic judge scored the Verified versions of two workflows. | 🟢 Easy | — | — | 44.4k 🚀 +31/d | **71** |
| ✅ **[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)** | Type /ps2 grandma outruns the cops in Claude Code and get a finished vertical animation. | 🟢 Easy | — | — | 5.2k 🚀 +83/d | **70** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.2k 🚀 +14/d | **68** |
| ✅ **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | Agent & scenario guides: Claude Code · OpenAI Codex · SaaS Landing Pages · Dashboards & Workspaces · Interactive Walkthrough 3-direction comparison (reproduces the hero above): | 🟢 Turnkey · OOTB | ✅ | — | 5k 🚀 +20/d | **64** |
| ✅ **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 13.5k 🚀 +70/d | **62** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 8.2k 🚀 +19/d | **60** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Each hook is approved. Codex stores each approval as a trusted_hash under [hooks.state]. Approving them in an interactive codex session is expected to write these (inferred: the #345 check… Subagents get sharper context… | 🟡 Some setup | — | — | 5.6k | **58** |
| 🔹 **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | A plugin marketplace and discovery platform for Claude Code. Discover MCP servers and community plugins | 🟡 Some setup | — | — | 3.9k | **57** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **57** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Monitor Claude Code, Cursor, and Codex sessions in real time. Run and resume agents: Launch Claude Code or Codex, stream output, send follow-ups, resume previous work, and reattach to background runs. | 🟢 Easy | — | — | 1.3k | **56** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Claude Codeは仕様駆動の夢を見ない (Speaker Deck, Japanese) Kiroの仕様書駆動開発プロセスをClaude Codeで徹底的に再現した (Zenn, Japanese) | 🟢 Easy | — | — | 3.8k | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.2k 🚀 +10/d | **55** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | the decompile server + CLI (16 platform bundles, SHA-256 verified) and agent registration (setup -i, 42 agents); "BM25 search 'battleye shellcode detection'." → bm25_search ranks 4,230 docs by BM25 relevance | 🟢 Easy | — | — | 680 | **55** |
| 🔹 **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | the current dotnet-skills CLI remains skill-first; repo-owned agents can evolve and ship on their own track. | 🟢 Easy | — | — | 541 | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 732 | **54** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | Skills Manager is a modern desktop application designed to solve the fragmentation of AI assistant skills configurations. | 🟢 Turnkey · OOTB | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | A Model Context Protocol (MCP) server that gives AI agents full access to your Trello boards — cards, lists, checklists, attachments, comments, custom fields, and workspaces — with built-in rate limiting, type safety, a… | 🟢 Easy | — | — | 448 | **51** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [anomalyco/opencode](https://github.com/anomalyco/opencode), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [openfilm/openfilm](https://github.com/openfilm/openfilm), [getpaseo/paseo](https://github.com/getpaseo/paseo), [future-agi/omega](https://github.com/future-agi/omega), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [deusyu/translate-book](https://github.com/deusyu/translate-book), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) *(+47 more)*

*…and 10 more in [the full index](data/index.json).*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)

> 3D modeling for AI agents.

**Core problems it solves**

- **MCP support** — *AI agents, including sandboxes without internet access*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 16/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y sculta-3d eval --out flange.glb --render flange.png <<'EOF'`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, curl | sh installer; needs npm install/build, cargo build

**Facts**

- Stars: **44,018** (+617.6/day over 5d)
- Health score: **88/100**
- Documentation score: **47/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-29
- Works with: Claude Code, Codex, Cursor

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

- Stars: **136,440** (+400.2/day over 5d)
- Health score: **88/100**
- Documentation score: **46/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-02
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

- Stars: **17,506** (+515.4/day over 5d)
- Health score: **86/100**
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

- Stars: **8,916** (+193.0/day over 5d)
- Health score: **84/100**
- Documentation score: **39/100**
- License: MIT
- Language: Python
- Last push: 2026-12-30
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **91,763** (+207.6/day over 5d)
- Health score: **83/100**
- Documentation score: **48/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-17
- Works with: Claude Code, Codex, OpenCode, Copilot

</details>

## Mobile

*Voice input*

Typing long prompts on a phone is painful.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | The Agency is free and MIT licensed, maintained by Michael Sitarzewski and a community of contributors. | 🟢 Turnkey | — | — | 179.6k 🚀 +204/d | **98** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 230.8k 🚀 +2350/d | **93** |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 278.9k 🚀 +419/d | **93** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 49k 🚀 +614/d | **89** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 126.3k 🚀 +284/d | **89** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 89.5k 🚀 +1338/d | **88** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 20.2k 🚀 +131/d | **88** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Automation: Use the CLI, the TypeScript SDK, or the MCP server. Any machine: Run agents on your laptop, a server at home, or the cloud. | 🟢 Easy | — | ✅ | 29.6k 🚀 +99/d | **83** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.9k 🚀 +94/d | **83** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 16.5k 🚀 +87/d | **80** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7.7k 🚀 +71/d | **76** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.8k 🚀 +56/d | **76** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 3.1k 🚀 +56/d | **72** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.8k 🚀 +23/d | **71** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12.4k 🚀 +39/d | **68** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5.5k 🚀 +35/d | **67** |
| ✅ **[callstack/agent-device](https://github.com/callstack/agent-device)** | "Implement the onboarding screen, run it on the iOS simulator and Android emulator, and attach screenshots." Agent Device: iOS & Android automation for AI agents | 🟢 Turnkey · OOTB | ✅ | ✅ | 6k 🚀 +13/d | **66** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.8k 🚀 +8/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Reuse your subscriptions. Sign in with the Claude, Codex, and Grok | 🟢 Easy · OOTB | ✅ | ✅ | 25.3k 🚀 +11/d | **63** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +6/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 16k 🚀 +6/d | **62** |
| 🔹 **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.6k 🚀 +9/d | **61** |
| 🔹 **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Open in a browser on the host itself: run tarobot pair --browser, open the printed http://127.0.0.1: /#pair=... 1.11.5. | 🟢 Easy | — | — | 1k 🚀 +17/d | **61** |
| 🔹 **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Your subscriptions, API keys, or local models. Multi-model Team Threads. | 🟢 Turnkey | — | ✅ | 533 | **58** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes your voice, asks a turn-based planning model what to do, checks every action against your policy, speaks th… | 🟢 Easy | — | — | 626 | **57** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Source-Available Agentic Development Environment (ADE) & Native AI Coding Workbench | 🟢 Easy | — | — | 343 | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Desktop · Verified on macOS. Linux and Windows support is in progress. Companion clients · Build the Web, iPhone and Android clients. | 🟡 Some setup | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Remote File Viewer with 5-Minute Ephemeral Cache — Click Markdown links (label, file:///...#L10-L20), inline code paths with line ranges (bridge.ts:160-170), or bare file path mentions in m… In-memory file previews. The… | 🟢 Easy | — | — | 350 | **55** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | An open-source terminal coding agent that connects to xAI’s Grok API — real-time X search, web search, the full Grok model lineup, sub-agents on by default, remote control via Telegram (pair once, drive the agent from y… | 🟢 Easy · OOTB | ✅ | — | 3.5k | **51** |
| 🔹 **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | English · 中文 · Français · Deutsch · Русский · 日本語 · Italiano · Español | 🔴 Involved | — | — | 2.3k | **51** |

**Also does this:** [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck), [h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

*…and 2 more in [the full index](data/index.json).*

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

- Stars: **179,600** (+204.4/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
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

- Stars: **230,802** (+2349.8/day over 5d)
- Health score: **93/100**
- Documentation score: **57/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Aider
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

- Stars: **278,929** (+418.8/day over 5d)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Cursor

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

- Stars: **49,006** (+614.4/day over 5d)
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

- Stars: **126,349** (+284.4/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Gateways

*Team collaboration*

Several people must share one agent setup, with roles and boundaries.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 114.4k 🚀 +119/d | **95** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | MCP over HTTP starts disabled. Turn it on with omniroute mcp enable --transport streamable-http or from the dashboard's Endpoints page. One HTTP transport is active at a time: streamable-ht… API key pages. Each API key… | 🟢 Easy | — | — | 99k 🚀 +371/d | **94** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 333.4k 🚀 +526/d | **89** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 8.7k 🚀 +305/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 21k 🚀 +222/d | **86** |
| 🏆 **[future-agi/omega](https://github.com/future-agi/omega)** | Many agent frameworks are built around a single request and response: you prompt, the agent answers, and the process ends. | 🟡 Some setup | — | — | 8.8k 🚀 +350/d | **83** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Easy | — | — | 6.7k 🚀 +97/d | **79** |
| 🏆 **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 6k 🚀 +84/d | **78** |
| ✅ **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Comprehensive API: Langfuse is frequently used to power bespoke AI engineering workflows while using the building blocks provided by Langfuse via the API. Topics (beta) continuously clusters production traces into named… | 🟢 Easy | — | ✅ | 39.3k 🚀 +31/d | **75** |
| ✅ **[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)** | NiubiGEO is an open-source GEO monitoring tool and AI visibility platform. GEO Library: AI Visibility Research (105 Brands) · Awesome GEO Benchmarks · Hugging Face Dataset (niubigeo/ai-visibility-benchmark-2026) · CERN… | 🟡 Some setup | — | — | 11.7k 🚀 +45/d | **69** |
| ✅ **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Set your client's base URL to http://localhost:3000/v1 for OpenAI-compatible clients and use the New API-issued key. Add a channel with your upstream API key, available models, and group assignment; run a channel test. | 🔴 Involved | — | — | 54.5k 🚀 +44/d | **67** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.5k 🚀 +27/d | **67** |
| ✅ **[vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network)** | The open-source client that lets AI agents work on vAPI. Payments go straight to the API. | 🟢 Easy · OOTB | ✅ | — | 6.9k 🚀 +25/d | **66** |
| ✅ **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 1.2k 🚀 +27/d | **64** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | A chat ends with an answer. | 🟡 Some setup | — | — | 10.4k | **63** |
| ✅ **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Bifrost is a high-performance AI gateway that unifies access to 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, and more) through a single OpenAI-compatible API. | 🟡 Some setup | — | — | 10.8k 🚀 +18/d | **63** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k 🚀 +5/d | **61** |
| 🔹 **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Persistent, symbol-linked memory and code intelligence for Claude Code, Codex, Cursor, and any MCP client. | 🟢 Easy | — | — | 416 🚀 +5/d | **57** |
| 🔹 **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Give Claude Code, Codex, OpenCode, or DeepSeek Harness a goal once. | 🟢 Easy | — | — | 1.9k | **54** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 448 | **54** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 432 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 503 | **52** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 569 | **51** |
| 🔹 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 453 | **48** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **45** |

**Also does this:** [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [Dodaios/Dodaios](https://github.com/Dodaios/Dodaios), [cita-777/metapi](https://github.com/cita-777/metapi), [Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory), [yan-labs/yan-skills](https://github.com/yan-labs/yan-skills), [Justin0504/Aegis](https://github.com/Justin0504/Aegis), [xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)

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

- Stars: **114,389** (+118.6/day over 5d)
- Health score: **95/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

#### [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

> Created by Diego Souza

**Core problems it solves**

- **Quota & usage management** — *ons docs/OMNIROUTEPROVIDERFAILOVER.md*
- **Automatic failover** — *de Code, Cline, Continue, Cursor, Aider, OpenCode and more*
- **Mobile access** — *ed runtime.** A best-effort compatibility path lets bun install -g omniroute start on bun:sqlite, without the same support guarantee.*
- **Multi-agent orchestration** — *overy filters, per-key model pinning, the Nadir router and the LLMLingua compression sidecar.*
- **Workspace isolation** — *te GitHub repository or rclone remote and restores it on another machine.*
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

- Stars: **99,031** (+370.8/day over 5d)
- Health score: **94/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-02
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

- Stars: **333,378** (+525.8/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **8,729** (+305.0/day over 5d)
- Health score: **87/100**
- Documentation score: **75/100**
- License: Apache-2.0
- Language: Python
- Last push: 2027-01-02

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

- Stars: **21,042** (+222.2/day over 5d)
- Health score: **86/100**
- Documentation score: **73/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Memory & Sessions

*Memory & context*

Every new session starts from zero and forgets your project's conventions.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | DeepTutor is an agent-native learning workspace where tutoring, research, and practice share one context. | 🔴 Involved | — | — | 70.3k 🚀 +139/d | **88** |
| ✅ **[NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)** | Open-source personal memory for AI agents. One long-term memory shared by Claude Code, Codex, Cursor, OpenClaw and more. | 🟡 Some setup | — | — | 14.7k (+28/d) | **65** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | Your AI coding agent forgets everything when the session ends. | 🟢 Easy | — | — | 8.8k 🚀 +17/d | **64** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Cognition + Obsidian + Git - A self-evolving second brain powered by AI agents, markdown files, and version control. | 🟡 Some setup | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt. | 🟢 Turnkey · OOTB | ✅ | — | 615 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 554 | **57** |
| 🔹 **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP server. | 🔴 Involved | — | — | 3.4k | **56** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 664 | **55** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 2.4.1 — Bing's new ai-training/ai-grounding controls (from 1 Feb 2027; noarchive/nocache stop counting after 1 Mar 2027) and Google-Extended's grounding role, carried through every doc, pro… 2.2.1 — what Google publishe… | 🟢 Easy | — | — | 619 | **54** |
| 🔹 **[memoket/memoket-kite](https://github.com/memoket/memoket-kite)** | Windows. The same memory runs natively on Windows, macOS and Linux. On Windows the Time limits. A local read has a 10-second deadline by default. When KITE detects a | 🟢 Easy | — | — | 376 🚀 +10/d | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 442 | **53** |
| 🔹 **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | Fusion merges the vector ranking (weight 1.7) with the hybrid ranking (weight 1), then adds small salience and recency boosts. Verifiable recall. | 🟢 Easy | — | — | 352 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.6k | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 442 | **52** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Cross-IDE installers. Claude Code, OpenCode, Codex, GitHub Copilot, Augment Code capture observations; Cursor, Gemini CLI, Antigravity, IBM Bob are query-only (MCP search over memory captur… Web viewer. Read-only UI at… | 🟢 Turnkey · OOTB | ✅ | — | 682 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 567 | **50** |
| 🔹 **[hex/claude-council](https://github.com/hex/claude-council)** | A Claude Code plugin that asks AI coding agents the same question in parallel. kill -0 to check a council run is still alive. | 🟡 Some setup | — | — | 1k | **49** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Compress: Chunks are truncated to signatures + docstrings (or LLM-summarized if Ollama is running). | 🟡 Some setup | — | — | 477 | **47** |
| 🔹 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | Internal API: Agent reads Slack and phone links via authenticated Nitro routes | 🔴 Involved | — | — | 519 | **46** |
| 👀 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Plugin-first long-term memory for every agent platform. Corrections that stick. | 🟢 Easy | — | ✅ | 548 | **42** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Does your coding agent spend 5 minutes just grepping around when you give it a complex task? | 🟡 Some setup | — | — | 443 | **41** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [future-agi/future-agi](https://github.com/future-agi/future-agi), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [riponcm/projectmem](https://github.com/riponcm/projectmem), [breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind), [ClickHouse/loom](https://github.com/ClickHouse/loom), [hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor) *(+10 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **70,320** (+139.2/day over 5d)
- Health score: **88/100**
- Documentation score: **76/100**
- License: Apache-2.0
- Language: Python
- Last push: 2027-01-02
- Works with: Claude Code, Codex, OpenCode, Copilot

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

- Stars: **14,706** (~28.2/day lifetime average)
- Health score: **65/100**
- Documentation score: **54/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Cursor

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

- Stars: **8,797** (+17.2/day over 5d)
- Health score: **64/100**
- Documentation score: **63/100**
- License: MIT
- Language: Go
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **1,635** (+2.2/day over 5d)
- Health score: **57/100**
- Documentation score: **73/100**
- License: MIT
- Language: Python
- Last push: 2026-12-28
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Droid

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

- Stars: **615** (+0.2/day over 5d)
- Health score: **57/100**
- Documentation score: **63/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

</details>

## Isolation

*Workspace isolation*

Parallel agents overwrite each other's files unless each gets its own checkout.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Understand your repository, from source code to the systems around it. Choose a local model. | 🔴 Involved | — | — | 50.6k 🚀 +25/d | **68** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.2k 🚀 +14/d | **67** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **60** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.5k | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **60** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Easy | — | — | 1.4k | **58** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, Grok Build, and Kiro CLI from one another. | 🟢 Turnkey | — | ✅ | 362 | **58** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | A full-stack React template for multi-tenant SaaS with sign-in, team workspaces, and Stripe subscriptions. | 🔴 Involved | — | — | 23.8k | **57** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 353 | **57** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 804 | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | Big plans. Plan size predicts delivery. In an observational sample of 50 wishes, the share merged within 8h fell from 100% (n=9) for the smallest plans to 95% (n=19), 67% (n=12) and 30% (n=… Small, obvious edits. The ru… | 🟢 Turnkey · OOTB | ✅ | — | 355 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | A coding agent needs to know where to look before it can make a change. | 🟢 Turnkey · OOTB | ✅ | — | 519 | **55** |
| 🔹 **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | rstack is @michaelshimeles's agent development stack: seven agent skills, the external stageshow skill, and an AGENTS.md workflow that tells a coding agent how to take a change from a clean branch to a reviewed pull req… | 🟢 Easy | — | — | 1.7k | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 751 | **52** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 606 | **52** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 987 | **47** |

**Also does this:** [stablyai/orca](https://github.com/stablyai/orca), [leepokai/Codync](https://github.com/leepokai/Codync), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [callstack/agent-device](https://github.com/callstack/agent-device), [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [marcusquinn/aidevops](https://github.com/marcusquinn/aidevops), [automazeio/ccpm](https://github.com/automazeio/ccpm), [crshdn/mission-control](https://github.com/crshdn/mission-control)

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

- Stars: **50,554** (+25.0/day over 5d)
- Health score: **68/100**
- Documentation score: **76/100**
- License: MIT
- Language: C
- Last push: 2027-01-02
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

- Stars: **13,244** (+14.2/day over 5d)
- Health score: **67/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-02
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

- Stars: **6,432** (+3.4/day over 5d)
- Health score: **61/100**
- Documentation score: **43/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Qwen Code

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

- Stars: **1,485** (+3.6/day over 5d)
- Health score: **60/100**
- Documentation score: **61/100**
- License: MIT
- Language: Go
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Easy | — | ✅ | 54.3k 🚀 +259/d | **90** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 🚀 通用 AI IDE 账号管理工具：支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli / CodeBuddy，多账号切换、配额监控、自动唤醒与多开实例管理。 | 🟢 Turnkey · OOTB | ✅ | ✅ | 23.2k 🚀 +50/d | **78** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟢 Easy · OOTB | ✅ | ✅ | 7.7k 🚀 +35/d | **70** |
| ✅ **[flyhero/antumi](https://github.com/flyhero/antumi)** | Agents are detected. On launch, Antumi finds the Claude Code, Codex and other CLIs already installed and signed in on your computer, and uses your existing accounts. No Antumi account is re… Keep going when quota runs o… | 🟢 Easy | — | ✅ | 1.7k 🚀 +49/d | **67** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-5.1 (Cheap backup, $0.6/1M) glm/glm-4.7 (cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.9k 🚀 +29/d | **66** |
| 🔹 **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | 让你的命令行 Agent 在后台自己接活、自己跟进到底；平时不烦你，遇到拿不准的事才发卡片找你拍板。 | 🟢 Easy | — | — | 7.7k 🚀 +11/d | **61** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2027-01-01 🆕 UncensoredAI — new free provider 2027-01-01 🆕 TokenRouter — new free provider | 🟢 Easy | — | — | 1.5k 🚀 +10/d | **61** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | — | 5.6k 🚀 +5/d | **59** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.4k | **55** |
| 🔹 **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Antigravity Manager is a desktop application for managing the Google accounts used by Antigravity clients (including Classic, Antigravity IDE and agy CLI). | 🟡 Some setup | — | — | 2.7k | **55** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source app for the macOS menu bar and the Windows system tray that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Turnkey | — | ✅ | 552 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 376 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 357 | **52** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 329 | **51** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 464 | **46** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 轻量本地运行：macOS/Linux、Python 3.11+，运行时无第三方 Python 依赖；凭据目录 700、文件 600。 官方登录流程：浏览器授权、设备码、API key 输入和 token 续期由本机官方 codex 处理。 | 🔴 Involved | — | — | 985 | **45** |

**Also does this:** [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform), [marcusquinn/aidevops](https://github.com/marcusquinn/aidevops), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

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

- Stars: **54,315** (+259.4/day over 5d)
- Health score: **90/100**
- Documentation score: **65/100**
- License: MIT
- Language: Go
- Last push: 2027-01-02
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

- Stars: **23,154** (+50.4/day over 5d)
- Health score: **78/100**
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

- Stars: **7,671** (+34.6/day over 5d)
- Health score: **70/100**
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

- Stars: **1,723** (+48.8/day over 5d)
- Health score: **67/100**
- Documentation score: **55/100**
- License: AGPL-3.0
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex

#### [decolua/9router](https://github.com/decolua/9router)

> Never stop coding.

**Core problems it solves**

- **Multi-account switching** — *uto-compress toolresult content, save 20-40% tokens per request*
- **Quota & usage management** — *Enable in Dashboard → Endpoint → Ponytail.*
- **Remote control**
- **Model / provider routing** — *> Mind the /v1 on embeddings.*
- **API gateway / proxy** — *repository package is private (9router-app), so source/Docker execution is the expected local development path.*
- **Billing & metering** — *tiers were discontinued in 2026*
- **Usage analytics** — *for compatibility/UI, but server runtime now prioritizes BASEURL/CLOUDURL.*
- **Self-hostable** — *openedai-speech, llama.cpp/llama-server,*

**Getting it running**

- Setup: 🔴 **Involved** (friction 73/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm install -g 9router`
- Platforms mentioned: Windows, Linux, Web
- Involved setup. install via global npm install; needs docker run, git clone (build from source); configure environment variables, API key configuration

**Facts**

- Stars: **33,873** (+29.2/day over 5d)
- Health score: **66/100**
- Documentation score: **71/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Agent Runtime & Desktop UI

*GUI / desktop app*

Terminal-only tools shut out people who do not live in a shell.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 238.8k 🚀 +347/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 15.7k 🚀 +150/d | **87** |
| 🏆 **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 13.1k 🚀 +326/d | **87** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | The IDE you know, rebuilt in Rust. | 🟢 Turnkey · OOTB | ✅ | — | 18.4k 🚀 +184/d | **85** |
| 🏆 **[t8y2/motty](https://github.com/t8y2/motty)** | macOS with Metal and Xcode command-line tools, Windows 10/11, or Linux with The MCP server is off by default, loopback-only and bearer-token protected. | 🟢 Easy | — | ✅ | 7.2k 🚀 +100/d | **84** |
| ✅ **[tonhowtf/omniget](https://github.com/tonhowtf/omniget)** | Videos, music, galleries, torrents and the courses you bought, from 1,000+ sites . | 🟢 Turnkey · OOTB | ✅ | — | 15.2k 🚀 +16/d | **67** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.8k 🚀 +17/d | **63** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +6/d | **61** |
| 🔹 **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.8k 🚀 +16/d | **60** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 536 | **56** |
| 🔹 **[ftooling/fcode](https://github.com/ftooling/fcode)** | fcode is an open source, local-first coding agent written in Rust. Small and fast. | 🟢 Turnkey · OOTB | ✅ | ✅ | 374 | **54** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 877 | **52** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [openai/codex](https://github.com/openai/codex), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [getpaseo/paseo](https://github.com/getpaseo/paseo), [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar), [nexu-io/opengame](https://github.com/nexu-io/opengame), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) *(+42 more)*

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

- Stars: **238,838** (+346.8/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2027-01-02
- Works with: OpenCode
- *Why it is seeded: Open-source terminal agent with broad provider support.*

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

- Stars: **15,713** (+150.0/day over 5d)
- Health score: **87/100**
- Documentation score: **66/100**
- License: MIT
- Language: Python
- Last push: 2027-01-02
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

- Stars: **13,133** (+325.8/day over 5d)
- Health score: **87/100**
- Documentation score: **47/100**
- License: MIT
- Language: JavaScript
- Last push: 2027-01-02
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

- Stars: **18,449** (+184.0/day over 5d)
- Health score: **85/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-02

#### [t8y2/motty](https://github.com/t8y2/motty)

> Motty is a desktop SSH client.

**Core problems it solves**

- **Automatic failover**
- **MCP support** — *o to Bing and URLs go to their sites; do not put private*
- **GUI / desktop app** — *ext is redacted by default, and*

**Getting it running**

- Setup: 🟢 **Easy** (friction 24/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `docker run -d --name motty \`
- Platforms mentioned: macOS, Windows, Linux, Web
- Easy. install via Homebrew install, scoop install; needs docker run, git clone (build from source); configure sign-in required; GUI application

**Facts**

- Stars: **7,210** (~100.1/day lifetime average)
- Health score: **84/100**
- Documentation score: **78/100**
- License: Apache-2.0
- Language: Go
- Last push: 2027-01-02

</details>

## Billing

*Billing & metering*

When several people share capacity, usage must be measured and charged accurately.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | description: Native Rust open-source alternative to OpenAI Skydive for Linux, macOS, and Windows. | 🟢 Turnkey | — | — | 7.7k 🚀 +172/d | **89** |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 14.5k 🚀 +432/d | **86** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 8.4k 🚀 +90/d | **79** |
| ✅ **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 14.8k 🚀 +93/d | **76** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 48.5k 🚀 +39/d | **69** |
| ✅ **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 1.1k 🚀 +30/d | **63** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 742 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 494 | **54** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | An MCP server that enables AI assistants like Claude to interact with Odoo ERP systems. | 🟡 Some setup | — | — | 428 | **51** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 925 | **49** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 486 | **48** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [future-agi/future-agi](https://github.com/future-agi/future-agi), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [decolua/9router](https://github.com/decolua/9router), [cita-777/metapi](https://github.com/cita-777/metapi), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite), [yan-labs/yan-skills](https://github.com/yan-labs/yan-skills), [seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **7,658** (+171.8/day over 5d)
- Health score: **89/100**
- Documentation score: **74/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **14,474** (+431.8/day over 5d)
- Health score: **86/100**
- Documentation score: **40/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-31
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

- Stars: **8,385** (+90.2/day over 5d)
- Health score: **79/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2027-01-02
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

- Stars: **14,838** (+93.2/day over 5d)
- Health score: **76/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

#### [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)

> AI API Gateway Platform for Subscription Quota Distribution

**Core problems it solves**

- **Multi-account switching** — *RS) with Codex CLI, add the following to the http block in your Nginx configuration:*
- **Automatic failover**
- **Multi-agent orchestration** — *targets and bridged to xAI HTTP/SSE Responses upstream*
- **Model / provider routing** — *.ai/v1 default are redirected to the subscription proxy at runtime.*
- **API gateway / proxy**
- **Billing & metering** — *tform designed to distribute and manage API quotas from AI product subscriptions.*
- **Usage analytics**
- **Security & isolation**

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -sSL https://raw.githubusercontent.com/Wei-Shaw/sub2api/main/deploy/install.sh | sudo bash`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Some setup. install via curl | sh installer, global npm install; needs docker compose up, git clone (build from source); configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **48,473** (+38.8/day over 5d)
- Health score: **69/100**
- Documentation score: **61/100**
- License: LGPL-3.0
- Language: Go
- Last push: 2027-01-02
- Works with: Claude Code, Codex, OpenCode
- *Why it is seeded: Turn upstream AI subscriptions into a metered, rate-limited, billable relay.*

</details>

## Model Routing

*Model / provider routing*

You want one agent to run on a different model or provider than its default.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 35.2k 🚀 +242/d | **82** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 9.4k 🚀 +51/d | **71** |
| 🔹 **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | These SEO skills work with matching Search Console exports without Ryze. | 🟡 Some setup | — | — | 13.2k 🚀 +11/d | **58** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | Repository containing reference implementations of MCP (Model Context Protocol) servers for managing and interacting with Oracle products. | 🟢 Easy | — | — | 501 | **54** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.6k 🚀 +19/d | **53** |
| 🔹 **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | Run an experimental ARC-AGI-3 harness from the ChatGPT UI. Bounded contrastive harness development: @metaharness/darwin/contrastive adds scoped proposals, actual probes, selective composition and metered experiment memo… | 🟡 Some setup | — | — | 804 | **53** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | A coding agent for any model. | 🟢 Turnkey · OOTB | ✅ | — | 370 | **51** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |
| 👀 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | arXiv Review Paper Harness is an agentic harness for writing machine-learning and AI review papers in LaTeX. | 🟢 Easy | — | — | 512 | **41** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [microsoft/FreeHand](https://github.com/microsoft/FreeHand), [PopostAI/popost](https://github.com/PopostAI/popost), [future-agi/omega](https://github.com/future-agi/omega), [QuantumNous/new-api](https://github.com/QuantumNous/new-api), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [maximhq/bifrost](https://github.com/maximhq/bifrost), [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) *(+23 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **35,243** (+241.8/day over 5d)
- Health score: **82/100**
- Documentation score: **58/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-11-26
- Works with: Claude Code, Codex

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

- Stars: **9,396** (+51.4/day over 5d)
- Health score: **71/100**
- Documentation score: **75/100**
- License: MIT
- Language: Python
- Last push: 2026-12-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **13,245** (+10.8/day over 5d)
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

- Stars: **501** (+0.6/day over 5d)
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

- Stars: **5,619** (+18.8/day over 5d)
- Health score: **53/100**
- Documentation score: **25/100**
- License: MIT
- Language: Python
- Last push: 2026-12-14
- Works with: Claude Code, Codex

</details>

## Agent Runtime

*Agent runtime*

This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 161.2k 🚀 +95/d | **85** |
| 🏆 **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Know why your code is slow, and whether your fix worked. | 🟢 Turnkey · OOTB | ✅ | — | 8.9k 🚀 +94/d | **80** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k 🚀 +5/d | **62** |
| 🔹 **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | Spec Workflow is an MCP server that makes your AI coding agent write a plan before it writes code. | 🟡 Some setup | — | — | 4.3k | **56** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.9k 🚀 +16/d | **55** |
| 🔹 **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Save a decision in Claude Code. | 🔴 Involved | — | — | 1k | **54** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.9k 🚀 +19/d | **52** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 579 | **52** |

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **161,244** (+94.6/day over 5d)
- Health score: **85/100**
- Documentation score: **36/100**
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code
- *Why it is seeded: The reference agentic coding tool.*

#### [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

> Know why your code is slow, and whether your fix worked.

**Core problems it solves**

- **Agent runtime**
- **MCP support** — *uns or two versions, and which commit did it.*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npm i -g @el4cteo/fast-anything`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via npx one-liner, native installer / package

**Facts**

- Stars: **8,865** (+94.4/day over 5d)
- Health score: **80/100**
- Documentation score: **42/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-01

#### [getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)

> A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects.

**Core problems it solves**

- **Agent runtime** — *T Node.js Xcode 16 macOS MCP Ask DeepWiki AgentAudit Security pkg.pr.new*
- **MCP support** — *A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects.*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 7/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `brew tap getsentry/xcodebuildmcp`
- Platforms mentioned: macOS, iOS
- Turnkey. install via npx one-liner, Homebrew install; needs npm install/build

**Facts**

- Stars: **6,719** (+4.8/day over 5d)
- Health score: **62/100**
- Documentation score: **48/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-30
- Works with: Claude Code, Codex, Cursor

#### [Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)

> Spec Workflow is an MCP server that makes your AI coding agent write a plan before it writes code.

**Core problems it solves**

- **Agent runtime**
- **MCP support** — *The task list follows the agent while it works: Search finds every spec, document, task and review with Ctrl+K: ## Install You need Node.js 26 or new…*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 42/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y @pimzino/spec-workflow-mcp@latest --dashboard`
- Platforms mentioned: Linux, Web
- Some setup. configure environment variables, sign-in required

**Facts**

- Stars: **4,304** (+0.2/day over 5d)
- Health score: **56/100**
- Documentation score: **52/100**
- License: GPL-3.0
- Language: TypeScript
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Cursor

#### [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)

> dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness.

**Core problems it solves**

- **Agent runtime** — *t Design: Towards a More Autonomous Agent System.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 36/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Linux, Web
- Easy. configure server/reverse-proxy setup

**Facts**

- Stars: **25,916** (+16.2/day over 5d)
- Health score: **55/100**
- Documentation score: **23/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-11-03

</details>

## Parallelism

*Parallel execution*

Tasks run one at a time and you wait; parallelism cuts wall-clock time.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 85.2k 🚀 +146/d | **93** |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Behind it: Kajiyama, S. (2026). What Is Verification-Driven Coding? A Discipline for Not Trusting Generation. | 🟢 Easy | — | — | 20.2k 🚀 +242/d | **86** |
| 🏆 **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | translate-book is an open-source Agent Skill and CLI toolkit for translating entire books with AI. | 🟢 Turnkey · OOTB | ✅ | — | 3.1k 🚀 +97/d | **80** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35.1k 🚀 +9/d | **65** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | Complete*: MCP Go aims to provide a full implementation of the core MCP specification Simple: Build MCP servers with minimal boilerplate | 🟡 Some setup | — | — | 9.3k | **58** |
| 🔹 **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | At startup — Only skill names and descriptions are loaded (~100 tokens each) One Implementation Loop — /implement runs the plan's tasks through a barriered code→eval retry loop on Claude Code's dynamic-workflow runtime | 🟢 Easy | — | — | 589 | **51** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Multi-provider AI chat inside Obsidian — Claude, Gemini, Codex, and Antigravity in one sidebar, with per-tab routing, inline diff editing, academic research skills, and MCP support. | 🟡 Some setup | — | — | 482 | **41** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [leepokai/Codync](https://github.com/leepokai/Codync), [Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo), [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork), [generalaction/emdash](https://github.com/generalaction/emdash), [kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [AIDotNet/Octopus](https://github.com/AIDotNet/Octopus), [cordum-io/cordum](https://github.com/cordum-io/cordum)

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

- Stars: **85,160** (+145.6/day over 5d)
- Health score: **93/100**
- Documentation score: **73/100**
- License: MIT
- Language: HTML
- Last push: 2027-01-01
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> You say what should change.

**Core problems it solves**

- **Parallel execution**
- **Skills & plugins**
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 21/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx ffmpeg-skill setup`
- Platforms mentioned: Windows, Linux, Web
- Easy. install via npx one-liner; configure environment variables, server/reverse-proxy setup; GUI application

**Facts**

- Stars: **20,198** (+241.8/day over 5d)
- Health score: **86/100**
- Documentation score: **54/100**
- License: NOASSERTION
- Language: Rust
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [deusyu/translate-book](https://github.com/deusyu/translate-book)

> translate-book is an open-source Agent Skill and CLI toolkit for translating entire books with AI.

**Core problems it solves**

- **Multi-agent orchestration**
- **Parallel execution**
- **Skills & plugins**
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 16/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx skills add deusyu/translate-book`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner

**Facts**

- Stars: **3,126** (+96.8/day over 5d)
- Health score: **80/100**
- Documentation score: **60/100**
- License: MIT
- Language: Python
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Cursor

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

- Stars: **35,108** (+9.2/day over 5d)
- Health score: **65/100**
- Documentation score: **63/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-11-05
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **9,307** (+0.2/day over 5d)
- Health score: **58/100**
- Documentation score: **58/100**
- License: MIT
- Language: Go
- Last push: 2027-01-02

</details>

## Security

*Security & isolation*

Agents run arbitrary code and hold credentials; blast radius must be contained.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 版本兼容 — 声明范围为 >=0.3.0-rc.2 <0.5.0-0（同时写入 engines.dsh 与可选 peerDependencies），已在真实 v0.4.0-rc.1 与 v0.3.0-rc.5 SDK 双版本通过全量验证，见 兼容记录 DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepse… | 🟢 Turnkey · OOTB | ✅ | ✅ | 5.5k 🚀 +16/d | **67** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **52** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | Open AI agents and connect your client. The runner opens an outbound TLS WebSocket and exposes no inbound listener. | 🟢 Easy | — | — | 470 | **52** |
| 🔹 **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | openJiuwen agent-memory (also known as Jiuwen Memory) is an open-source long-term memory system for AI agents, delivering persistent, searchable, and self-evolving memory across sessions. | 🟡 Some setup | — | — | 375 | **52** |
| 🔹 **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | The World's First Git for AI Agent Memory | 🔴 Involved | — | — | 640 | **51** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 499 | **47** |

**Also does this:** [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [vstorm-co/agenticos](https://github.com/vstorm-co/agenticos), [kivio-app/kivio](https://github.com/kivio-app/kivio), [pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow), [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem), [Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory), [labsai/EDDI](https://github.com/labsai/EDDI), [Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory) *(+2 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **5,502** (+16.0/day over 5d)
- Health score: **67/100**
- Documentation score: **67/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Cursor, Cline / Roo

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

- Stars: **2,999** (+1.0/day over 5d)
- Health score: **52/100**
- Documentation score: **31/100**
- Language: JavaScript
- Last push: 2026-12-27
- Works with: Claude Code, Codex, Cursor

#### [AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)

> Leave the agent working.

**Core problems it solves**

- **Remote control**
- **Agent runtime**
- **MCP support** — *is online in the console, then dispatch*
- **Security & isolation**
- **Cross-agent support** — *Mentions Codex, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 25/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://emisar.dev/install.sh \`
- Platforms mentioned: macOS, Linux, Web
- Easy. install via Homebrew install, native installer / package; configure OAuth login flow, database dependency

**Facts**

- Stars: **470** (+0.0/day over 5d)
- Health score: **52/100**
- Documentation score: **53/100**
- License: NOASSERTION
- Language: Elixir
- Last push: 2027-01-01
- Works with: Codex, Cursor

#### [openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)

> openJiuwen agent-memory (also known as Jiuwen Memory) is an open-source long-term memory system for AI agents, delivering persistent, searchable, and self-evolving memory across sessions.

**Core problems it solves**

- **Memory & context**
- **Agent runtime** — *nt-memory** (also known as Jiuwen Memory) is an open-source long-term memory system for AI agents, delivering persistent, searchable, and self-evolvi…*
- **MCP support** — *wen agents and WorkSwarm Work and Code sessions.*
- **Security & isolation** — *rch, PostgreSQL, or Neo4j) via YAML configuration without changing application code.*
- **GUI / desktop app** — *ne path; dev mode is enabled here for local testing):*
- **Cross-agent support** — *Mentions Codex, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 48/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -X POST http://127.0.0.1:8137/v1/add \`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via pip install, native installer / package; needs git clone (build from source), create a Python venv; configure API key configuration, config file; one-click setup

**Facts**

- Stars: **375** (+1.0/day over 5d)
- Health score: **52/100**
- Documentation score: **71/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-31
- Works with: Codex, Cursor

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

- Stars: **640** (+0.6/day over 5d)
- Health score: **51/100**
- Documentation score: **68/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2027-01-02
- Works with: Codex, Gemini CLI, Cursor

</details>

## Analytics

*Usage analytics*

You want to know where tokens and money actually went.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 8.8k 🚀 +289/d | **82** |
| ✅ **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | monetization-strategy — Brainstorm 3–5 monetization strategies with validation experiments market-segments — Identify 3–5 customer segments with demographics, JTBD, and product fit | 🟢 Easy | — | — | 29.2k 🚀 +23/d | **62** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | please update, then run pjm init --agent <client> once for each AI client. Small at session start: about 3,700 to 7,600 tokens, measured on nine real | 🟢 Turnkey | — | — | 913 | **59** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 Turnkey | — | — | 400 | **53** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **50** |
| 👀 **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Three skills and two hooks that save, search, and restore your conversation context, so you can pick up exactly where you left off. | 🔴 Involved | — | — | 533 | **39** |

**Also does this:** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [nexu-io/opengame](https://github.com/nexu-io/opengame), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), [langfuse/langfuse](https://github.com/langfuse/langfuse), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [decolua/9router](https://github.com/decolua/9router), [duriantaco/skylos](https://github.com/duriantaco/skylos), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub) *(+5 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **8,753** (+288.8/day over 5d)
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

- Stars: **29,177** (+23.2/day over 5d)
- Health score: **62/100**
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

- Stars: **913** (+0.4/day over 5d)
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

#### [crshdn/mission-control](https://github.com/crshdn/mission-control)

> Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated.

**Core problems it solves**

- **Multi-agent orchestration** — *nd ideation agents on what to look for, what matters, and what to ignore.*
- **Parallel execution** — *il the model's context window was exhausted and the agent stalled.*
- **Workspace isolation**
- **Model / provider routing**
- **Usage analytics** — *njected at dispatch as primary instructions*
- **Memory & context** — *pend across all tasks for a product*
- **Security & isolation** — *est external checks where GitHub supports it.*
- **Self-hostable** — *no trackers, no centralized data collection*

**Getting it running**

- Setup: 🔴 **Involved** (friction 67/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm install`
- Platforms mentioned: Linux, Web
- Involved setup. install via npx one-liner, global npm install; needs docker compose up, docker run; configure environment variables, API key configuration

**Facts**

- Stars: **2,169** (+0.0/day over 8d)
- Health score: **50/100**
- Documentation score: **73/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-01
- Works with: Droid

</details>

## Providers

*Multi-provider aggregation*

Many subscriptions and API keys are scattered; you want one endpoint for all of them.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 165.8k 🚀 +228/d | **94** |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.9k 🚀 +21/d | **60** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 705 | **60** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | 本地 API：为 Codex 连接提供多账号、调度策略及独立访问密钥，支持模型范围和 Token 上限控制。 模型与配置：按客户端能力选择模型。 | 🟡 Some setup | — | — | 547 | **51** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams. | 🟡 Some setup | — | — | 597 | **40** |

**Also does this:** [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)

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

- Stars: **165,792** (+228.4/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot
- *Why it is seeded: The incumbent all-in-one provider/account switcher for Claude Code, Codex and friends.*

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

- Stars: **4,941** (+20.8/day over 5d)
- Health score: **60/100**
- Documentation score: **65/100**
- License: Apache-2.0
- Language: Python
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Aider, Cline / Roo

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

- Stars: **705** (+2.0/day over 5d)
- Health score: **60/100**
- Documentation score: **75/100**
- License: MIT
- Language: Rust
- Last push: 2027-01-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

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
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 141.1k 🚀 +135/d | **89** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.5k 🚀 +28/d | **69** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.4k 🚀 +22/d | **69** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 3k | **55** |

**Also does this:** [stablyai/orca](https://github.com/stablyai/orca), [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth), [superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)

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

- Stars: **141,063** (+134.6/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-28
- Works with: Codex, Cursor
- *Why it is seeded: OpenAI's local coding agent.*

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
- Quickest install: `npx -y bla-agents@3.17.0 harden . --dry-run`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android
- Easy. install via npx one-liner; needs git clone (build from source), npm install/build; configure database dependency; one-click setup

**Facts**

- Stars: **9,512** (+27.6/day over 5d)
- Health score: **69/100**
- Documentation score: **81/100**
- License: MIT
- Language: TypeScript
- Last push: 2027-01-02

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

- Stars: **35,395** (+21.8/day over 5d)
- Health score: **69/100**
- Documentation score: **67/100**
- License: MIT
- Language: Python
- Last push: 2027-01-02
- Works with: Claude Code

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

- Stars: **2,967** (+0.8/day over 5d)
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
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Desktop UI, Parallelism |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Providers | Billing, Model Routing |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Gateways | Agent Runtime & Desktop UI, Analytics |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Accounts, Isolation |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Mobile | Desktop UI, Memory & Sessions |
| **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Agent Runtime & Desktop UI | Desktop UI |
| **[openai/codex](https://github.com/openai/codex)** | Accounts | Agent Runtime & Desktop UI |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | Billing | Agent Runtime & Desktop UI, Analytics |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Gateways | Desktop UI, Memory & Sessions |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Desktop UI, Memory & Sessions |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Agent Runtime & Desktop UI |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Billing, Model Routing |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Memory & Sessions | Desktop UI, Model Routing |
| **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | Agent Runtime & Desktop UI | Model Routing |
| **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | Agent Runtime & Desktop UI | Desktop UI |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Gateways | Billing, Memory & Sessions |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Gateways | Billing, Mobile |
| **[PopostAI/popost](https://github.com/PopostAI/popost)** | Billing | Model Routing |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Agent Runtime & Desktop UI, Desktop UI |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Gateways, Security |
| **[future-agi/omega](https://github.com/future-agi/omega)** | Gateways | Desktop UI, Model Routing |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Desktop UI | Agent Runtime & Desktop UI |
| **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | Model Routing | Agent Runtime & Desktop UI |
| **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | Analytics | Desktop UI |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Analytics, Gateways |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | Parallelism | Desktop UI |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Agent Runtime & Desktop UI, Analytics |
| **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Gateways | Agent Runtime & Desktop UI, Billing |
| **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Billing | Agent Runtime & Desktop UI, Billing |
| **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Billing | Analytics, Desktop UI |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Agent Runtime & Desktop UI, Security |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Gateways | Analytics, Desktop UI |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Isolation, Parallelism |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Analytics, Isolation |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Agent Runtime & Desktop UI, Analytics |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Analytics, Billing |
| **[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)** | Gateways | Parallelism |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Accounts | Agent Runtime & Desktop UI, Desktop UI |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Accounts | Desktop UI |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Isolation | Desktop UI, Memory & Sessions |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Security | Agent Runtime & Desktop UI, Desktop UI |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Gateways | Model Routing |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Gateways | Memory & Sessions, Security |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Gateways, Model Routing |
| **[flyhero/antumi](https://github.com/flyhero/antumi)** | Billing | Agent Runtime & Desktop UI |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Analytics, Billing |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | Mobile | Agent Runtime & Desktop UI, Isolation |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Parallelism | Desktop UI, Isolation |
| **[NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)** | Memory & Sessions | Desktop UI |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Agent Runtime & Desktop UI, Security |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Gateways | Agent Runtime & Desktop UI, Desktop UI |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | Gateways | Desktop UI, Parallelism |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Agent Runtime & Desktop UI | Desktop UI, Memory & Sessions |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Desktop UI, Model Routing |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Agent Runtime & Desktop UI, Analytics |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Isolation, Security |
| **[generalaction/emdash](https://github.com/generalaction/emdash)** | Isolation | Agent Runtime & Desktop UI, Parallelism |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Desktop UI, Memory & Sessions |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Agent Runtime & Desktop UI, Model Routing |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Gateways | Desktop UI, Security |
| **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Isolation | Desktop UI, Mobile |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Providers | Desktop UI, Security |
| **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | Billing | Analytics |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Analytics | Agent Runtime & Desktop UI, Memory & Sessions |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Desktop UI | Memory & Sessions, Model Routing |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation | Desktop UI, Security |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation | Agent Runtime & Desktop UI, Desktop UI |
| **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Mobile | Agent Runtime & Desktop UI, Gateways |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Isolation | Agent Runtime & Desktop UI, Desktop UI |
| **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Isolation | Analytics, Parallelism |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Memory & Sessions | Desktop UI, Model Routing |
| **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | Desktop UI | Agent Runtime & Desktop UI, Model Routing |
| **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Memory & Sessions | Desktop UI |
| **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Gateways | Desktop UI, Memory & Sessions |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation | Agent Runtime & Desktop UI, Mobile |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | Memory & Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Desktop UI | Agent Runtime & Desktop UI, Memory & Sessions |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Isolation | Mobile, Parallelism |
| **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | Agent Runtime & Desktop UI | Desktop UI |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | Isolation | Agent Runtime & Desktop UI, Desktop UI |
| **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Mobile | Agent Runtime & Desktop UI, Parallelism |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Billing, Gateways |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Billing | Agent Runtime & Desktop UI, Model Routing |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Model Routing |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Memory & Sessions | Agent Runtime & Desktop UI, Security |
| **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Desktop UI | Agent Runtime & Desktop UI, Memory & Sessions |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | Desktop UI | Agent Runtime & Desktop UI, Model Routing |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | Desktop UI | Agent Runtime & Desktop UI, Model Routing |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | Isolation | Analytics, Desktop UI |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Accounts, Agent Runtime & Desktop UI |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Agent Runtime | Agent Runtime & Desktop UI, Memory & Sessions |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Billing, Providers |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | Memory & Sessions | Agent Runtime & Desktop UI |
| **[oracle/mcp](https://github.com/oracle/mcp)** | Model Routing | Desktop UI |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Billing | Billing, Isolation |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[memoket/memoket-kite](https://github.com/memoket/memoket-kite)** | Memory & Sessions | Model Routing |
| **[ftooling/fcode](https://github.com/ftooling/fcode)** | Agent Runtime & Desktop UI | Desktop UI |
| **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | Billing | Desktop UI |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | Model Routing | Desktop UI |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Memory & Sessions | Gateways, Security |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Gateways | Memory & Sessions, Security |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | Analytics | Agent Runtime & Desktop UI, Desktop UI |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Accounts, Mobile |
| **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | Agent Runtime | Desktop UI |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | Isolation | Desktop UI |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Memory & Sessions | Model Routing, Security |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Isolation | Agent Runtime & Desktop UI, Memory & Sessions |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Isolation | Desktop UI, Memory & Sessions |
| **[mco-org/mco](https://github.com/mco-org/mco)** | Agent Runtime | Desktop UI |
| **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | Gateways | Parallelism |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Memory & Sessions | Agent Runtime & Desktop UI, Desktop UI |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | Security | Agent Runtime & Desktop UI, Memory & Sessions |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Analytics, Model Routing |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Accounts, Desktop UI |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Desktop UI, Model Routing |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | Parallelism | Desktop UI |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Gateways | Model Routing, Security |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Providers | Billing, Billing |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | Desktop UI | Model Routing |
| **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | Billing | Model Routing |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Billing, Gateways |
| **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | Parallelism | Isolation, Model Routing |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Analytics | Isolation, Security |
| **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Memory & Sessions | Agent Runtime & Desktop UI |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Memory & Sessions | Desktop UI |
| **[hex/claude-council](https://github.com/hex/claude-council)** | Memory & Sessions | Agent Runtime & Desktop UI, Desktop UI |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | Mobile | Agent Runtime & Desktop UI, Desktop UI |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Gateways | Desktop UI, Model Routing |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Desktop UI, Memory & Sessions |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Security | Analytics, Gateways |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | Billing | Gateways |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Gateways | Desktop UI, Memory & Sessions |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Agent Runtime & Desktop UI |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Gateways | Analytics, Billing |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Memory & Sessions | Desktop UI |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | Model Routing | Desktop UI |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Memory & Sessions | Desktop UI |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Desktop UI, Memory & Sessions |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Analytics | Memory & Sessions, Model Routing |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.33x the stars (54,315 vs 165,792) |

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
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.33x the stars (333,378 vs 17,249) | 🤖 auto (high) |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 4.90x the stars (1,833 vs 374) | 🤖 auto (high) |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 234.40x the stars (114,389 vs 488) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 7.54x the stars (7,671 vs 1,018) | 🤖 auto (high) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | 3.58x the stars (1,301 vs 363) | 🤖 auto (high) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 255.27x the stars (333,378 vs 1,306) | 🤖 auto (high) |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 100.03x the stars (70,320 vs 703) | 🤖 auto (high) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | 14.71x the stars (5,647 vs 384) | 🤖 auto (high) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 71.58x the stars (278,929 vs 3,897) | 🤖 auto (high) |
| **[google/artemis](https://github.com/google/artemis)** | **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 8.99x the stars (179,600 vs 19,980) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 55.21x the stars (29,595 vs 536) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | 3.93x the stars (1,301 vs 331) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 193.22x the stars (114,389 vs 592) | 🤖 auto (high) |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | 19.49x the stars (13,133 vs 674) | 🤖 auto (high) |
| **[linxidnju/OpenTag](https://github.com/linxidnju/opentag)** | **[Minglink/dsh-infinite-gen-5](https://github.com/minglink/dsh-infinite-gen-5)** | 12.25x the stars (5,502 vs 449) | 🤖 auto (high) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 23.14x the stars (29,595 vs 1,279) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 142.77x the stars (333,378 vs 2,335) | 🤖 auto (high) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 407.05x the stars (333,378 vs 819) | 🤖 auto (high) |
| **[routatic/proxy](https://github.com/routatic/proxy)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 168.66x the stars (165,792 vs 983) | 🤖 auto (high) |
| **[samvallad33/vestige](https://github.com/samvallad33/vestige)** | **[Minglink/dsh-infinite-gen-5](https://github.com/minglink/dsh-infinite-gen-5)** | 8.25x the stars (5,502 vs 667) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[callstack/agent-device](https://github.com/callstack/agent-device)** | 11.86x the stars (5,976 vs 504) | 🤖 auto (high) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 5.71x the stars (17,522 vs 3,071) | 🤖 auto (high) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.67x the stars (33,873 vs 7,259) | 🤖 auto (medium) |
| **[gotempsh/temps](https://github.com/gotempsh/temps)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 92.10x the stars (114,389 vs 1,242) | 🤖 auto (medium) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 14.59x the stars (8,797 vs 603) | 🤖 auto (medium) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 7.19x the stars (17,522 vs 2,437) | 🤖 auto (medium) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.71x the stars (3,110 vs 1,149) | 🤖 auto (high) |
| **[0xK3vin/MegaMemory](https://github.com/0xk3vin/megamemory)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 9.14x the stars (8,797 vs 962) | 🤖 auto (medium) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.35x the stars (70,320 vs 3,146) | 🤖 auto (medium) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | 2.62x the stars (1,301 vs 497) | 🤖 auto (high) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[nejib1/Free-LLM](https://github.com/nejib1/free-llm)** | 2.59x the stars (1,537 vs 593) | 🤖 auto (high) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.47x the stars (804 vs 325) | 🤖 auto (high) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.46x the stars (8,797 vs 430) | 🤖 auto (medium) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.11x the stars (804 vs 381) | 🤖 auto (high) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 2.11x the stars (1,168 vs 554) | 🤖 auto (high) |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 12.53x the stars (29,595 vs 2,362) | 🤖 auto (medium) |
| **[SethGammon/Citadel](https://github.com/sethgammon/citadel)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 1.94x the stars (1,833 vs 947) | 🤖 auto (high) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 4.72x the stars (49,006 vs 10,380) | 🤖 auto (medium) |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 2.25x the stars (70,320 vs 31,242) | 🤖 auto (medium) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 1.79x the stars (1,635 vs 913) | 🤖 auto (high) |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.50x the stars (1,168 vs 779) | 🤖 auto (medium) |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.54x the stars (1,168 vs 760) | 🤖 auto (medium) |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 3.61x the stars (333,378 vs 92,375) | 🤖 auto (medium) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | 1.57x the stars (19,182 vs 12,235) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | gateways | 92.4k | 🔻 Superseded | 3.61x the stars (333,378 vs 92,375) |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | memory-sessions | 31.2k | 🔻 Superseded | 2.25x the stars (70,320 vs 31,242) |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 20k | 🔻 Superseded | 8.99x the stars (179,600 vs 19,980) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 17.2k | 🔻 Superseded | 19.33x the stars (333,378 vs 17,249) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | desktop-ui | 12.2k | 🔻 Superseded | 1.57x the stars (19,182 vs 12,235) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 10.4k | 🔻 Superseded | 4.72x the stars (49,006 vs 10,380) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.3k | 🔻 Superseded | 4.67x the stars (33,873 vs 7,259) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | mobile | 3.9k | 🔻 Superseded | 71.58x the stars (278,929 vs 3,897) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | memory-sessions | 3.1k | 🔻 Superseded | 22.35x the stars (70,320 vs 3,146) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | gateways | 3.1k | 🔻 Superseded | 5.71x the stars (17,522 vs 3,071) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | gateways | 2.4k | 🔻 Superseded | 7.19x the stars (17,522 vs 2,437) |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.4k | 🔻 Superseded | 12.53x the stars (29,595 vs 2,362) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 2.3k | 🔻 Superseded | 142.77x the stars (333,378 vs 2,335) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | gateways | 1.3k | 🔻 Superseded | 255.27x the stars (333,378 vs 1,306) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 23.14x the stars (29,595 vs 1,279) |
| **[gotempsh/temps](https://github.com/gotempsh/temps)** | gateways | 1.2k | 🔻 Superseded | 92.10x the stars (114,389 vs 1,242) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.71x the stars (3,110 vs 1,149) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 Superseded | 7.54x the stars (7,671 vs 1,018) |
| **[routatic/proxy](https://github.com/routatic/proxy)** | providers | 983 | 🔻 Superseded | 168.66x the stars (165,792 vs 983) |
| **[0xK3vin/MegaMemory](https://github.com/0xK3vin/MegaMemory)** | memory-sessions | 962 | 🔻 Superseded | 9.14x the stars (8,797 vs 962) |
| **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | isolation | 947 | 🔻 Superseded | 1.94x the stars (1,833 vs 947) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | memory-sessions | 913 | 🔻 Superseded | 1.79x the stars (1,635 vs 913) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | gateways | 819 | 🔻 Superseded | 407.05x the stars (333,378 vs 819) |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | desktop-ui | 779 | 🔻 Superseded | 1.50x the stars (1,168 vs 779) |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | desktop-ui | 760 | 🔻 Superseded | 1.54x the stars (1,168 vs 760) |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | memory-sessions | 703 | 🔻 Superseded | 100.03x the stars (70,320 vs 703) |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | agent-runtime-desktop-ui | 674 | 🔻 Superseded | 19.49x the stars (13,133 vs 674) |
| **[samvallad33/vestige](https://github.com/samvallad33/vestige)** | security | 667 | 🔻 Superseded | 8.25x the stars (5,502 vs 667) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | memory-sessions | 603 | 🔻 Superseded | 14.59x the stars (8,797 vs 603) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 593 | 🔻 Superseded | 2.59x the stars (1,537 vs 593) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 592 | 🔻 Superseded | 193.22x the stars (114,389 vs 592) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | desktop-ui | 554 | 🔻 Superseded | 2.11x the stars (1,168 vs 554) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 536 | 🔻 Superseded | 55.21x the stars (29,595 vs 536) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 504 | 🔻 Superseded | 11.86x the stars (5,976 vs 504) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | desktop-ui | 497 | 🔻 Superseded | 2.62x the stars (1,301 vs 497) |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways | 488 | 🔻 Superseded | 234.40x the stars (114,389 vs 488) |
| **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | security | 449 | 🔻 Superseded | 12.25x the stars (5,502 vs 449) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | memory-sessions | 430 | 🔻 Superseded | 20.46x the stars (8,797 vs 430) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | desktop-ui | 384 | 🔻 Superseded | 14.71x the stars (5,647 vs 384) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation | 381 | 🔻 Superseded | 2.11x the stars (804 vs 381) |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | isolation | 374 | 🔻 Superseded | 4.90x the stars (1,833 vs 374) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | desktop-ui | 363 | 🔻 Superseded | 3.58x the stars (1,301 vs 363) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | desktop-ui | 331 | 🔻 Superseded | 3.93x the stars (1,301 vs 331) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | isolation | 325 | 🔻 Superseded | 2.47x the stars (804 vs 325) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2027-01-02 11:32 UTC. 227 live tools · 129 candidates rejected by the quality gates.</sub>
