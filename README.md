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

**232 tools** across **13 categories** · **39 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2026-12-31 12:22 UTC**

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

- [Desktop UI](#desktop-ui) — 42 tools
- [Mobile](#mobile) — 33 tools
- [Gateways](#gateways) — 26 tools
- [Agent Runtime](#agent-runtime) — 22 tools
- [Billing](#billing) — 20 tools
- [Isolation & Parallelism](#isolation-parallelism) — 17 tools
- [Sessions](#sessions) — 16 tools
- [Agent Runtime & Desktop UI](#agent-runtime-desktop-ui) — 16 tools
- [Billing](#billing) — 10 tools
- [Analytics](#analytics) — 7 tools
- [Model Routing](#model-routing) — 9 tools
- [Parallelism](#parallelism) — 9 tools
- [Providers](#providers) — 5 tools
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
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | Small and portable. Native programs under 9 MB each, or 3 MB of WebAssembly for Node.js, browsers and edge workers. Reference: language and formats, command line, MCP, JavaScript and HTTP | 🟢 Turnkey | — | — | 42.9k 🚀 +788/d | **88** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. For foldout, link paper.css and defer paper.js. | 🟢 Easy | — | — | 135.7k 🚀 +405/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | Cinetic Studio is a motion design skill for coding agents. | 🟢 Turnkey · OOTB | ✅ | — | 16.7k 🚀 +674/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 8.6k 🚀 +195/d | **84** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 91.5k 🚀 +232/d | **83** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Develop ideas with context and review documents with fresh eyes. | 🟡 Some setup | — | — | 28.8k 🚀 +92/d | **78** |
| ✅ **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 33.6k 🚀 +92/d | **76** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 10.5k 🚀 +89/d | **73** |
| ✅ **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | Voice and private configuration: configure only when needed, or skip it; the legacy koubo entry point remains compatible. Image-tool integration: create a plan first, let the agent call the tools, then validate and coll… | 🟢 Turnkey · OOTB | ✅ | — | 9.3k 🚀 +44/d | **73** |
| ✅ **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | earshot makes sound effects for a coding agent, which cannot hear them. Understanding requests. | 🟡 Some setup | — | — | 8.3k 🚀 +80/d | **72** |
| ✅ **[wshobson/agents](https://github.com/wshobson/agents)** | New: A deterministic judge scored the Verified versions of two workflows. | 🟢 Easy | — | — | 44.3k 🚀 +36/d | **72** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.8k 🚀 +34/d | **71** |
| ✅ **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | antislop is a rulebook an AI coding agent reads when a task generates, edits, or reviews UI, web pages, user-facing copy, or code comments. | 🟢 Turnkey | — | — | 12.2k 🚀 +50/d | **71** |
| ✅ **[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)** | Type /ps2 grandma outruns the cops in Claude Code and get a finished vertical animation. | 🟢 Easy | — | — | 4.7k 🚀 +78/d | **69** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.2k 🚀 +12/d | **68** |
| ✅ **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | Agent & scenario guides: Claude Code · OpenAI Codex · SaaS Landing Pages · Dashboards & Workspaces · Interactive Walkthrough 3-direction comparison (reproduces the hero above): | 🟢 Turnkey · OOTB | ✅ | — | 5k 🚀 +25/d | **65** |
| ✅ **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 13.4k 🚀 +73/d | **63** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 8.2k 🚀 +24/d | **61** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Each hook is approved. Codex stores each approval as a trusted_hash under [hooks.state]. Approving them in an interactive codex session is expected to write these (inferred: the #345 check… Subagents get sharper context… | 🟡 Some setup | — | — | 5.6k | **58** |
| 🔹 **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | A plugin marketplace and discovery platform for Claude Code. Discover MCP servers and community plugins | 🟡 Some setup | — | — | 3.9k | **57** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **56** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Claude Codeは仕様駆動の夢を見ない (Speaker Deck, Japanese) Kiroの仕様書駆動開発プロセスをClaude Codeで徹底的に再現した (Zenn, Japanese) | 🟢 Easy | — | — | 3.8k | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.2k 🚀 +9/d | **55** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | the decompile server + CLI (16 platform bundles, SHA-256 verified) and agent registration (setup -i, 42 agents); "BM25 search 'battleye shellcode detection'." → bm25_search ranks 4,230 docs by BM25 relevance | 🟢 Easy | — | — | 678 | **55** |
| 🔹 **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | the current dotnet-skills CLI remains skill-first; repo-owned agents can evolve and ship on their own track. | 🟢 Easy | — | — | 540 | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 724 | **54** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.8k 🚀 +21/d | **53** |
| 🔹 **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | /prepare-pr runs the checks and drafts the pull request. /full-review reviews the change. | 🟢 Easy | — | — | 363 | **52** |
| 🔹 **[nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise)** | “Pause learning.” Resume with /vibe-wise:learn. | 🟢 Easy | — | ✅ | 4.6k | **51** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [anomalyco/opencode](https://github.com/anomalyco/opencode), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [openfilm/openfilm](https://github.com/openfilm/openfilm), [getpaseo/paseo](https://github.com/getpaseo/paseo), [future-agi/omega](https://github.com/future-agi/omega), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), [deusyu/translate-book](https://github.com/deusyu/translate-book), [langfuse/langfuse](https://github.com/langfuse/langfuse), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler) *(+42 more)*

*…and 12 more in [the full index](data/index.json).*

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

- Stars: **42,891** (+787.6/day over 5d)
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

- Stars: **135,737** (+404.6/day over 5d)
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

- Stars: **16,679** (+673.8/day over 5d)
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

- Stars: **8,590** (+195.4/day over 5d)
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

- Stars: **91,473** (+231.6/day over 5d)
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
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | The Agency is free and MIT licensed, maintained by Michael Sitarzewski and a community of contributors. | 🟢 Turnkey | — | — | 179.2k 🚀 +217/d | **98** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Claude 5.6 models. Claude Opus 5.6 and Claude Sonnet 5.6 are available on Anthropic, Claude Code, Amazon Bedrock and Vertex AI. The default models stay the same. PR #23794 MCP over HTTP starts disabled. Turn it on with… | 🟢 Easy | — | — | 98.2k 🚀 +336/d | **94** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 227.6k 🚀 +2649/d | **93** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 48.1k 🚀 +812/d | **89** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 125.8k 🚀 +273/d | **89** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 20k 🚀 +138/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 86.8k 🚀 +1578/d | **87** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Automation: Use the CLI, the TypeScript SDK, or the MCP server. Any machine: Run agents on your laptop, a server at home, or the cloud. | 🟢 Easy | — | ✅ | 29.5k 🚀 +108/d | **85** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.8k 🚀 +82/d | **81** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 16.3k 🚀 +73/d | **78** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7.6k 🚀 +75/d | **77** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.6k 🚀 +38/d | **72** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.7k 🚀 +29/d | **72** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 3.1k 🚀 +51/d | **71** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12.4k 🚀 +42/d | **69** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5.4k 🚀 +41/d | **69** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.8k 🚀 +9/d | **64** |
| ✅ **[callstack/agent-device](https://github.com/callstack/agent-device)** | "Implement the onboarding screen, run it on the iOS simulator and Android emulator, and attach screenshots." Agent Device: iOS & Android automation for AI agents | 🟢 Easy · OOTB | ✅ | ✅ | 6k 🚀 +11/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Reuse your subscriptions. Sign in with the Claude, Codex, and Grok | 🟢 Easy · OOTB | ✅ | ✅ | 25.2k 🚀 +10/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 16k 🚀 +7/d | **63** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +8/d | **63** |
| 🔹 **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.6k 🚀 +9/d | **61** |
| 🔹 **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Open in a browser on the host itself: run tarobot pair --browser, open the printed http://127.0.0.1: /#pair=... 1.11.5. | 🟢 Easy | — | — | 1k 🚀 +18/d | **61** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.5k 🚀 +4/d | **60** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 803 🚀 +10/d | **58** |
| 🔹 **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Your subscriptions, API keys, or local models. Multi-model Team Threads. | 🟢 Turnkey | — | ✅ | 530 | **58** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that transcribes your voice, asks a turn-based planning model what to do, checks every action against your policy, speaks th… | 🟢 Easy | — | — | 624 | **57** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Source-Available Agentic Development Environment (ADE) & Native AI Coding Workbench | 🟢 Easy | — | — | 342 | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Companion clients · You can build the web and iOS clients. Desktop · Verified on macOS. Linux and Windows support is in progress. | 🟡 Some setup | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Remote File Viewer with 5-Minute Ephemeral Cache — Click Markdown links (label, file:///...#L10-L20), inline code paths with line ranges (bridge.ts:160-170), or bare file path mentions in m… In-memory file previews. The… | 🟢 Easy | — | — | 349 | **55** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)

*…and 3 more in [the full index](data/index.json).*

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

- Stars: **179,248** (+217.4/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-29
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

- Stars: **98,243** (+336.4/day over 5d)
- Health score: **94/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-31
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

- Stars: **227,555** (+2649.4/day over 5d)
- Health score: **93/100**
- Documentation score: **57/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-31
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

- Stars: **48,064** (+812.4/day over 5d)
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

- Stars: **125,849** (+273.0/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Gateways

*Team collaboration*

Several people must share one agent setup, with roles and boundaries.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 114.2k 🚀 +127/d | **95** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 332.5k 🚀 +645/d | **89** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | nginx and ARTEX both on the host (binary, ./start.sh): the peer is 127.0.0.1; start ARTEX Recording MITM proxy (:8788) with a generated CA: every Bash/HTTP tool call is traced, and | 🔴 Involved | — | — | 60.5k 🚀 +1452/d | **87** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 8.4k 🚀 +461/d | **86** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Easy | — | — | 6.7k 🚀 +135/d | **84** |
| 🏆 **[future-agi/omega](https://github.com/future-agi/omega)** | Many agent frameworks are built around a single request and response: you prompt, the agent answers, and the process ends. | 🟡 Some setup | — | — | 8.3k 🚀 +397/d | **83** |
| 🏆 **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 6k 🚀 +104/d | **82** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Rust Anything records what a program does, replays the same inputs against Rust and shows you where the two differ. | 🟢 Easy | — | — | 19k 🚀 +105/d | **81** |
| 🏆 **[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)** | NiubiGEO is an open-source GEO monitoring tool and AI visibility platform. GEO Library: AI Visibility Research (105 Brands) · Awesome GEO Benchmarks · Hugging Face Dataset (niubigeo/ai-visibility-benchmark-2026) · CERN… | 🟡 Some setup | — | — | 11.6k 🚀 +98/d | **80** |
| ✅ **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Comprehensive API: Langfuse is frequently used to power bespoke AI engineering workflows while using the building blocks provided by Langfuse via the API. Topics (beta) continuously clusters production traces into named… | 🟢 Easy | — | ✅ | 39.3k 🚀 +38/d | **76** |
| ✅ **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 1.2k 🚀 +86/d | **76** |
| ✅ **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Set your client's base URL to http://localhost:3000/v1 for OpenAI-compatible clients and use the New API-issued key. Add a channel with your upstream API key, available models, and group assignment; run a channel test. | 🔴 Involved | — | — | 54.5k 🚀 +49/d | **68** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.5k 🚀 +29/d | **67** |
| ✅ **[vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network)** | The open-source client that lets AI agents work on vAPI. Payments go straight to the API. | 🟢 Easy · OOTB | ✅ | — | 6.9k 🚀 +26/d | **66** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | A chat ends with an answer. | 🟡 Some setup | — | — | 10.4k | **63** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k 🚀 +6/d | **61** |
| 🔹 **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Give Claude Code, Codex, OpenCode, or DeepSeek Harness a goal once. | 🟢 Easy | — | — | 1.9k | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | Desktop, browser, network, and long-term memory — always on, even when your laptop is closed. | 🟡 Some setup | — | — | 2.9k | **56** |
| 🔹 **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Persistent, symbol-linked memory and code intelligence for Claude Code, Codex, Cursor, and any MCP client. | 🟡 Some setup | — | — | 414 🚀 +5/d | **56** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 440 | **54** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 432 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 503 | **52** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 569 | **51** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 499 | **47** |
| 🔹 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 452 | **47** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **45** |

**Also does this:** [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi), [kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)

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

- Stars: **114,217** (+127.0/day over 5d)
- Health score: **95/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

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

- Stars: **332,477** (+644.8/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **60,476** (+1452.4/day over 5d)
- Health score: **87/100**
- Documentation score: **83/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-31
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

- Stars: **8,398** (+460.8/day over 5d)
- Health score: **86/100**
- Documentation score: **75/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-31

#### [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)

> The open-source, AI-native screen recorder.

**Core problems it solves**

- **Automatic failover** — *i@latest setup --on-device*
- **Mobile access**
- **Model / provider routing** — *he Gemini CLI extension with the same /watch command, generated from the Claude watch skill.*
- **API gateway / proxy** — *he Gemini CLI extension with the same /watch command, generated from the Claude watch skill.*
- **Billing & metering** — *Then show your AI agent how it's done: record your screen, talk it through, press Enter, and Claude Code opens with the recording and gets to work.*
- **Agent runtime** — *ew, if you have it With winget, which asks you to accept its terms With apt, dnf or pacman, which asks for your password*
- **MCP support** — *dex, or only the Clipy skill with --skill-only.*
- **Self-hostable**

**Getting it running**

- Setup: 🟢 **Easy** (friction 35/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y @clipy/cli@latest setup`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Easy. install via npx one-liner, Homebrew install; needs git clone (build from source), pnpm install/build; configure config file, sign-in required; one-click setup

**Facts**

- Stars: **6,661** (+134.8/day over 5d)
- Health score: **84/100**
- Documentation score: **65/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-28
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor

</details>

## Agent Runtime

*Memory & context*

Every new session starts from zero and forgets your project's conventions.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | DeepTutor is an agent-native learning workspace where tutoring, research, and practice share one context. | 🔴 Involved | — | — | 70.1k 🚀 +170/d | **88** |
| ✅ **[NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)** | Open-source personal memory for AI agents. One long-term memory shared by Claude Code, Codex, Cursor, OpenClaw and more. | 🟡 Some setup | — | — | 14.7k (+28/d) | **65** |
| 🔹 **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.8k 🚀 +18/d | **60** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Cognition + Obsidian + Git - A self-evolving second brain powered by AI agents, markdown files, and version control. | 🟡 Some setup | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt. | 🟢 Turnkey · OOTB | ✅ | — | 615 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 553 | **57** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.6k 🚀 +15/d | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 665 | **55** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 2.4.1 — Bing's new ai-training/ai-grounding controls (from 1 Feb 2027; noarchive/nocache stop counting after 1 Mar 2027) and Google-Extended's grounding role, carried through every doc, pro… 2.2.1 — what Google publishe… | 🟢 Easy | — | — | 619 | **55** |
| 🔹 **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | Decomposed retrieval evaluation: ARES (NAACL 2024), RAGChecker (2024) Memory and knowledge-base poisoning: AgentPoison (NeurIPS 2024), PoisonedRAG (USENIX Security 2025) | 🟢 Easy · OOTB | ✅ | — | 430 | **55** |
| 🔹 **[0xK3vin/MegaMemory](https://github.com/0xK3vin/MegaMemory)** | An MCP server that lets your coding agent build and query a graph of concepts, architecture, and decisions — so it remembers across sessions. | 🟢 Easy | — | — | 962 | **53** |
| 🔹 **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | Fusion merges the vector ranking (weight 1.7) with the hybrid ranking (weight 1), then adds small salience and recency boosts. Verifiable recall. | 🟢 Easy | — | — | 351 | **53** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 443 | **52** |
| 🔹 **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | openJiuwen agent-memory (also known as Jiuwen Memory) is an open-source long-term memory system for AI agents, delivering persistent, searchable, and self-evolving memory across sessions. | 🟡 Some setup | — | — | 375 | **52** |
| 🔹 **[memoket/memoket-kite](https://github.com/memoket/memoket-kite)** | Windows. The same memory runs natively on Windows, macOS and Linux. On Windows the Time limits. A local read has a 10-second deadline by default. When KITE detects a | 🟢 Easy | — | — | 366 | **52** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Cross-IDE installers. Claude Code, OpenCode, Codex, GitHub Copilot, Augment Code capture observations; Cursor, Gemini CLI, Antigravity, IBM Bob are query-only (MCP search over memory captur… Web viewer. Read-only UI at… | 🟢 Turnkey · OOTB | ✅ | — | 682 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 565 | **49** |
| 🔹 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Plugin-first long-term memory for every agent platform. Corrections that stick. | 🟢 Easy | — | ✅ | 548 | **47** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | Tag local AI agents into Slack threads, with local execution, visible progress, approvals, audit trails, and pluggable agent runtimes. | 🟡 Some setup | — | — | 449 | **41** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Does your coding agent spend 5 minutes just grepping around when you give it a complex task? | 🟡 Some setup | — | — | 443 | **41** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [future-agi/future-agi](https://github.com/future-agi/future-agi), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram), [duriantaco/skylos](https://github.com/duriantaco/skylos), [vstorm-co/agenticos](https://github.com/vstorm-co/agenticos) *(+15 more)*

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

- Stars: **70,129** (+170.2/day over 5d)
- Health score: **88/100**
- Documentation score: **76/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-31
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

- Stars: **14,702** (~28.3/day lifetime average)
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

- Stars: **8,791** (+18.4/day over 5d)
- Health score: **60/100**
- Documentation score: **64/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-16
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

- Stars: **1,634** (+2.6/day over 5d)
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

- Stars: **615** (+0.4/day over 5d)
- Health score: **57/100**
- Documentation score: **63/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Easy | — | ✅ | 53.9k 🚀 +299/d | **90** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 140.8k 🚀 +139/d | **89** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 🚀 通用 AI IDE 账号管理工具：支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli / CodeBuddy，多账号切换、配额监控、自动唤醒与多开实例管理。 | 🟢 Turnkey · OOTB | ✅ | ✅ | 23.1k 🚀 +68/d | **81** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟢 Easy · OOTB | ✅ | ✅ | 7.6k 🚀 +33/d | **69** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 版本兼容 — 声明范围为 >=0.3.0-rc.2 <0.5.0-0（同时写入 engines.dsh 与可选 peerDependencies），已在真实 v0.4.0-rc.1 与 v0.3.0-rc.5 SDK 双版本通过全量验证，见 兼容记录 DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepse… | 🟢 Turnkey · OOTB | ✅ | ✅ | 5.5k 🚀 +21/d | **68** |
| ✅ **[flyhero/antumi](https://github.com/flyhero/antumi)** | Agents are detected. On launch, Antumi finds the Claude Code, Codex and other CLIs already installed and signed in on your computer, and uses your existing accounts. No Antumi account is re… Keep going when quota runs o… | 🟢 Easy | — | ✅ | 1.7k 🚀 +50/d | **67** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-5.1 (Cheap backup, $0.6/1M) glm/glm-4.7 (cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.8k 🚀 +23/d | **65** |
| ✅ **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | 让你的命令行 Agent 在后台自己接活、自己跟进到底；平时不烦你，遇到拿不准的事才发卡片找你拍板。 | 🟢 Easy | — | — | 7.7k 🚀 +18/d | **63** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2026-12-30 🆕 Anti-Refusal — new free provider 2026-12-27 ⛔ CheapLLM — free tier ended | 🟢 Easy | — | — | 1.5k 🚀 +11/d | **61** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | — | 5.6k 🚀 +5/d | **59** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.4k | **55** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 3k | **55** |
| 🔹 **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Antigravity Manager is a desktop application for managing the Google accounts used by Antigravity clients (including Classic, Antigravity IDE and agy CLI). | 🟡 Some setup | — | — | 2.7k | **55** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source app for the macOS menu bar and the Windows system tray that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Turnkey | — | ✅ | 552 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 375 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 357 | **52** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 328 | **51** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 463 | **49** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 轻量本地运行：macOS/Linux、Python 3.11+，运行时无第三方 Python 依赖；凭据目录 700、文件 600。 官方登录流程：浏览器授权、设备码、API key 输入和 token 续期由本机官方 codex 处理。 | 🔴 Involved | — | — | 984 | **45** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [chen9965/shift](https://github.com/chen9965/shift), [yanstd888/9routerx](https://github.com/yanstd888/9routerx), [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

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

- Stars: **53,942** (+298.8/day over 5d)
- Health score: **90/100**
- Documentation score: **65/100**
- License: MIT
- Language: Go
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot
- *Why it is seeded: One place for every agent's model; pools accounts and reroutes models.*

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

- Stars: **140,803** (+138.6/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-28
- Works with: Codex, Cursor
- *Why it is seeded: OpenAI's local coding agent.*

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

- Stars: **23,100** (+68.0/day over 5d)
- Health score: **81/100**
- Documentation score: **69/100**
- Language: Rust
- Last push: 2026-12-30
- Works with: Claude Code, Codex, Cursor, Copilot

#### [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)

> 13 种界面语言：支持简体中文、繁體中文、English、Français、日本語、한국어、Deutsch、Español、Русский、Tiếng Việt、Português (BR)、Türkçe 与 ไทย，覆盖侧栏、菜单、弹窗、设置与 Swarm 面板，不改动聊天正文与代码块；支持本地 custom-i18n.json 自定义词典热重载。

**Core problems it solves**

- **Multi-account switching** — *CSS；扩展原生搜索以匹配历史对话正文、代码块和终端命令；右侧概览解析任务步骤、展示进度条、子智能体状态与当前额度，并在后台会话完成时显示任务栏未读计数。*
- **Quota & usage management** — *ertools 管理页（也可从标题栏快捷浮窗打开），汇总桌面端与 agy CLI 用量，支持 16 种显示币种实时汇率与中文 万/亿 单位；可选通过共享目录或 SSH 汇总多台设备的统计数据，不同步聊天正文。*
- **Automatic failover** — *），顶部可选显示当前项目与 Git 分支栏（Beta）。*
- **Remote control** — *名或重打包的 Antigravity.app，不再仅按文件名匹配 (PR #786)*
- **Multi-agent orchestration** — *y-powertools 平级并排安装在 ~/.gemini/config/plugins/ 下（不修改本体文件），为自定义注入根节点添加 data-agy-ext-root 标记并只读复用主题 CSS 变量与供应商元数据；完成后可通过 Pull Request 在 plugins/registr…*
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

- Stars: **7,600** (+33.0/day over 5d)
- Health score: **69/100**
- Documentation score: **59/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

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

- Stars: **5,476** (+20.8/day over 5d)
- Health score: **68/100**
- Documentation score: **67/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Cursor, Cline / Roo

</details>

## Isolation & Parallelism

*Workspace isolation*

Parallel agents overwrite each other's files unless each gets its own checkout.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** | Latency, Token-Quota & Tool-Call Accelerator Plugin for Google Antigravity Small vs. multi-file tasks: On tiny 1–2 file tasks (5–6 tool calls), the rules intentionally stay on zero-check readfile and single native tools… | 🟢 Easy | — | ✅ | 6.6k 🚀 +56/d | **74** |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Understand your repository, from source code to the systems around it. Choose a local model. | 🔴 Involved | — | — | 50.5k 🚀 +26/d | **68** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.2k 🚀 +13/d | **66** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **60** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Easy | — | — | 1.4k | **58** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | A full-stack React template for multi-tenant SaaS with sign-in, team workspaces, and Stripe subscriptions. | 🔴 Involved | — | — | 23.8k | **57** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 353 | **57** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | English · 简体中文 · 日本語 | 🟢 Turnkey | — | — | 751 | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | Big plans. Plan size predicts delivery. In an observational sample of 50 wishes, the share merged within 8h fell from 100% (n=9) for the smallest plans to 95% (n=19), 67% (n=12) and 30% (n=… Small, obvious edits. The ru… | 🟢 Turnkey · OOTB | ✅ | — | 355 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | A coding agent needs to know where to look before it can make a change. | 🟢 Turnkey · OOTB | ✅ | — | 518 | **55** |
| 🔹 **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | rstack is @michaelshimeles's agent development stack: seven agent skills, the external stageshow skill, and an AGENTS.md workflow that tells a coding agent how to take a change from a clean branch to a reviewed pull req… | 🟢 Easy | — | — | 1.7k | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 493 | **54** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 606 | **53** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 986 | **45** |

**Also does this:** [stablyai/orca](https://github.com/stablyai/orca), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [leepokai/Codync](https://github.com/leepokai/Codync), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [callstack/agent-device](https://github.com/callstack/agent-device), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck), [modu-ai/moai-adk](https://github.com/modu-ai/moai-adk), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [AIDotNet/Octopus](https://github.com/AIDotNet/Octopus), [crshdn/mission-control](https://github.com/crshdn/mission-control), [automazeio/ccpm](https://github.com/automazeio/ccpm)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)

> Latency, Token-Quota & Tool-Call Accelerator Plugin for Google Antigravity

**Core problems it solves**

- **Automatic failover** — *omponents (plugins/*/rules/, MCP servers, hooks, and skills) when spawning /swarm workers, while still loading **workspace GEMINI.md** into every wor…*
- **Multi-agent orchestration** — *ons / 901 turns, plus 104 baseline vs.*
- **Workspace isolation** — *- *Desktop 2.0 session-level "Review Changes" drawer, per-step inline diffs & checkpoints (important trade-off, especially in Worktree mode):* Becaus…*
- **MCP support** — *d in Antigravity, confirm agy-fast is enabled, and start a new session to load the SessionStart hook and MCP tools.*
- **Security & isolation** — *thout approval prompts (optional): To auto-approve agy-fast MCP calls and tool permissions without prompting on every step, start the CLI with:*
- **Self-hostable** — *c-TCP-Node with your manual TCP node or group name):*
- **GUI / desktop app** — *Clash / Mihomo (GUI YAML Merge Override such as Clash Verge Rev / Mihomo Party — use prepend-rules: so you do NOT overwrite existing subscription rul…*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 36/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux
- Easy. install via curl | sh installer, PowerShell irm | iex installer; needs git clone (build from source), pnpm install/build; configure environment variables, config.json/yaml/toml; GUI application

**Facts**

- Stars: **6,643** (+56.4/day over 5d)
- Health score: **74/100**
- Documentation score: **78/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-26
- Works with: Claude Code, Codex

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

- Stars: **50,516** (+26.4/day over 5d)
- Health score: **68/100**
- Documentation score: **76/100**
- License: MIT
- Language: C
- Last push: 2026-12-27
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

- Stars: **13,214** (+13.0/day over 5d)
- Health score: **66/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-31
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

- Stars: **6,426** (+3.6/day over 5d)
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

- Stars: **5,009** (+0.0/day over 5d)
- Health score: **60/100**
- Documentation score: **72/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-11-24
- Works with: Claude Code, OpenCode

</details>

## Sessions

*Session persistence*

Closing the laptop or losing connection kills a long-running agent session.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 278.5k 🚀 +430/d | **93** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 20.8k 🚀 +248/d | **86** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.4k 🚀 +25/d | **70** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Docker Sandboxes can run Claude Code or Codex with the sbx/agentmemory kit. Docker Hub offers a standalone server image. | 🟡 Some setup | — | — | 31.2k 🚀 +17/d | **66** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.8k 🚀 +20/d | **64** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | Your AI coding agent forgets everything when the session ends. | 🟢 Easy | — | — | 8.8k 🚀 +16/d | **63** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, Grok Build, and Kiro CLI from one another. | 🟢 Turnkey | — | ✅ | 358 | **58** |
| 🔹 **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP server. | 🔴 Involved | — | — | 3.4k 🚀 +4/d | **56** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Monitor Claude Code, Cursor, and Codex sessions in real time. Run and resume agents: Launch Claude Code or Codex, stream output, send follow-ups, resume previous work, and reattach to background runs. | 🟢 Easy | — | — | 1.3k | **56** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k | **55** |
| 🔹 **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Run Claude Code, Codex, Kimi, OpenCode, Hermes and 22 other coding agents from each other from MCP. | 🟢 Easy | — | — | 418 | **55** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 442 | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[hex/claude-council](https://github.com/hex/claude-council)** | A Claude Code plugin that asks AI coding agents the same question in parallel. kill -0 to check a council run is still alive. | 🟡 Some setup | — | — | 1k | **49** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 👀 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | Internal API: Agent reads Slack and phone links via authenticated Nitro routes | 🔴 Involved | — | — | 518 | **42** |

**Also does this:** [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl), [breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind), [icodehq/icode-dive](https://github.com/icodehq/icode-dive), [ai-driven-dev/framework](https://github.com/ai-driven-dev/framework) *(+17 more)*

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

- Stars: **278,479** (+430.2/day over 5d)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Cursor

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

- Stars: **20,754** (+248.2/day over 5d)
- Health score: **86/100**
- Documentation score: **73/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **35,362** (+25.0/day over 5d)
- Health score: **70/100**
- Documentation score: **67/100**
- License: MIT
- Language: Python
- Last push: 2026-12-31
- Works with: Claude Code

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

- Stars: **31,211** (+17.4/day over 5d)
- Health score: **66/100**
- Documentation score: **73/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-31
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

- Stars: **9,812** (+19.6/day over 5d)
- Health score: **64/100**
- Documentation score: **66/100**
- License: MIT
- Language: Python
- Last push: 2026-12-18
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Droid

</details>

## Agent Runtime & Desktop UI

*Agent runtime*

This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 238.2k 🚀 +342/d | **90** |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | description: Native Rust open-source alternative to OpenAI Skydive for Linux, macOS, and Windows. | 🟢 Turnkey · OOTB | ✅ | ✅ | 7.4k 🚀 +194/d | **89** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 161.1k 🚀 +111/d | **88** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 15.5k 🚀 +152/d | **87** |
| 🏆 **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 12.7k 🚀 +271/d | **87** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | The IDE you know, rebuilt in Rust. | 🟢 Turnkey · OOTB | ✅ | — | 18.3k 🚀 +215/d | **85** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.5k 🚀 +34/d | **70** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k 🚀 +5/d | **62** |
| ✅ **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +8/d | **62** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.9k 🚀 +22/d | **56** |
| 🔹 **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | Spec Workflow is an MCP server that makes your AI coding agent write a plan before it writes code. | 🟢 Easy | — | — | 4.3k | **56** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 534 | **56** |
| 🔹 **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Save a decision in Claude Code. | 🔴 Involved | — | — | 1k | **54** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 875 | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 752 | **52** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 579 | **52** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [nexu-io/open-design](https://github.com/nexu-io/open-design), [stablyai/orca](https://github.com/stablyai/orca), [openai/codex](https://github.com/openai/codex), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [getpaseo/paseo](https://github.com/getpaseo/paseo), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar), [nexu-io/opengame](https://github.com/nexu-io/opengame) *(+52 more)*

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

- Stars: **238,182** (+342.2/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-31
- Works with: OpenCode
- *Why it is seeded: Open-source terminal agent with broad provider support.*

#### [lymvista/DeskDive](https://github.com/lymvista/DeskDive)

> description: Native Rust open-source alternative to OpenAI Skydive for Linux, macOS, and Windows.

**Core problems it solves**

- **Agent runtime** — *pen-source alternative to OpenAI Skydive for Linux, macOS, and Windows.*
- **MCP support** — *Signing status: SECURITY.md*
- **Self-hostable** — *Launch an installed foreground agent from DeskDive**: configure agentshell across 14 named CLIs + custom (each CLI keeps its own auth and permissions…*
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://deskdive.dev/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via npx one-liner, cargo install; GUI application

**Facts**

- Stars: **7,412** (+194.2/day over 5d)
- Health score: **89/100**
- Documentation score: **70/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-29
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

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

- Stars: **161,071** (+111.4/day over 5d)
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

- Stars: **15,497** (+152.4/day over 5d)
- Health score: **87/100**
- Documentation score: **66/100**
- License: MIT
- Language: Python
- Last push: 2026-12-31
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

- Stars: **12,697** (+270.6/day over 5d)
- Health score: **87/100**
- Documentation score: **47/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-31
- Works with: Claude Code, Codex

</details>

## Billing

*Billing & metering*

When several people share capacity, usage must be measured and charged accurately.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 84.9k 🚀 +167/d | **93** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 8.2k 🚀 +94/d | **80** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 14.7k 🚀 +102/d | **78** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Find what's slow, test a fix in a private copy and prove the time saved, with the diff and the memory cost. | 🟡 Some setup | — | — | 8.7k 🚀 +86/d | **74** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 48.4k 🚀 +53/d | **72** |
| ✅ **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 1.1k 🚀 +28/d | **62** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 740 | **54** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | An MCP server that enables AI assistants like Claude to interact with Odoo ERP systems. | 🟡 Some setup | — | — | 428 | **51** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 925 | **50** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 486 | **48** |

**Also does this:** [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [nejib1/Free-LLM](https://github.com/nejib1/Free-LLM), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [cita-777/metapi](https://github.com/cita-777/metapi), [LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite), [yan-labs/yan-skills](https://github.com/yan-labs/yan-skills), [Justin0504/Aegis](https://github.com/Justin0504/Aegis), [seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)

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

- Stars: **84,946** (+166.6/day over 5d)
- Health score: **93/100**
- Documentation score: **73/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-30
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

- Stars: **8,245** (+94.0/day over 5d)
- Health score: **80/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-31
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

- Stars: **14,680** (+102.0/day over 5d)
- Health score: **78/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

#### [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

> Find what's slow, test a fix in a private copy and prove the time saved, with the diff and the memory cost.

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

- Stars: **8,735** (+86.4/day over 5d)
- Health score: **74/100**
- Documentation score: **46/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-30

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

- Stars: **48,439** (+52.8/day over 5d)
- Health score: **72/100**
- Documentation score: **61/100**
- License: LGPL-3.0
- Language: Go
- Last push: 2026-12-31
- Works with: Claude Code, Codex, OpenCode
- *Why it is seeded: Turn upstream AI subscriptions into a metered, rate-limited, billable relay.*

</details>

## Analytics

*Usage analytics*

You want to know where tokens and money actually went.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 165.5k 🚀 +261/d | **94** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 8.1k 🚀 +314/d | **82** |
| ✅ **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | monetization-strategy — Brainstorm 3–5 monetization strategies with validation experiments market-segments — Identify 3–5 customer segments with demographics, JTBD, and product fit | 🟢 Easy | — | — | 29.1k 🚀 +34/d | **65** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | please update, then run pjm init --agent <client> once for each AI client. Small at session start: about 3,700 to 7,600 tokens, measured on nine real | 🟢 Turnkey | — | — | 913 | **59** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 Turnkey | — | — | 400 | **55** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **53** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Compress: Chunks are truncated to signatures + docstrings (or LLM-summarized if Ollama is running). | 🟡 Some setup | — | — | 475 | **47** |

**Also does this:** [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop), [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter), [h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0), [labsai/EDDI](https://github.com/labsai/EDDI), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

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

- Stars: **165,474** (+261.4/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-31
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

- Stars: **8,148** (+314.0/day over 5d)
- Health score: **82/100**
- Documentation score: **56/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-31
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

- Stars: **29,146** (+33.8/day over 5d)
- Health score: **65/100**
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

- Stars: **913** (+1.2/day over 5d)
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
- Health score: **55/100**
- Documentation score: **64/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode, Cursor, Aider

</details>

## Model Routing

*Model / provider routing*

You want one agent to run on a different model or provider than its default.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 13.9k 🚀 +494/d | **86** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 34.8k 🚀 +278/d | **82** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 9.3k 🚀 +54/d | **75** |
| 🔹 **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | These SEO skills work with matching Search Console exports without Ryze. | 🟡 Some setup | — | — | 13.2k 🚀 +14/d | **59** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.6k 🚀 +22/d | **54** |
| 🔹 **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | Run an experimental ARC-AGI-3 harness from the ChatGPT UI. Bounded contrastive harness development: @metaharness/darwin/contrastive adds scoped proposals, actual probes, selective composition and metered experiment memo… | 🟡 Some setup | — | — | 800 | **53** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | Repository containing reference implementations of MCP (Model Context Protocol) servers for managing and interacting with Oracle products. | 🟢 Easy | — | — | 500 | **52** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |
| 👀 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | arXiv Review Paper Harness is an agentic harness for writing machine-learning and AI review papers in LaTeX. | 🟢 Easy | — | — | 512 | **41** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [affaan-m/ECC](https://github.com/affaan-m/ECC), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [future-agi/future-agi](https://github.com/future-agi/future-agi), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [future-agi/omega](https://github.com/future-agi/omega), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) *(+27 more)*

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

- Stars: **13,906** (+494.0/day over 5d)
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

- Stars: **34,827** (+278.4/day over 5d)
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

- Stars: **9,294** (+54.2/day over 5d)
- Health score: **75/100**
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
- **Security & isolation**
- **Cross-agent support** — *Mentions Claude Code, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 50/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: Linux
- Some setup. needs git clone (build from source); configure sign-in required; one-click setup

**Facts**

- Stars: **13,232** (+13.8/day over 5d)
- Health score: **59/100**
- Documentation score: **42/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-30
- Works with: Claude Code, Cursor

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

- Stars: **5,584** (+21.8/day over 5d)
- Health score: **54/100**
- Documentation score: **25/100**
- License: MIT
- Language: Python
- Last push: 2026-12-14
- Works with: Claude Code, Codex

</details>

## Parallelism

*Parallel execution*

Tasks run one at a time and you wait; parallelism cuts wall-clock time.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Behind it: Kajiyama, S. (2026). What Is Verification-Driven Coding? A Discipline for Not Trusting Generation. | 🟢 Easy | — | — | 19.5k 🚀 +152/d | **86** |
| 🏆 **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | translate-book is an open-source Agent Skill and CLI toolkit for translating entire books with AI. | 🟢 Turnkey · OOTB | ✅ | — | 3.1k 🚀 +88/d | **78** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35.1k 🚀 +13/d | **66** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | Complete*: MCP Go aims to provide a full implementation of the core MCP specification Simple: Build MCP servers with minimal boilerplate | 🟡 Some setup | — | — | 9.3k | **58** |
| 🔹 **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | A self-hosted search gateway for AI agents and AI clients. Client API compatibility: v0.3.1 includes the first SearXNG, Exa, Tavily, Search1API and Firecrawl single-page adapters. | 🔴 Involved | — | — | 1.3k | **53** |
| 🔹 **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | At startup — Only skill names and descriptions are loaded (~100 tokens each) One Implementation Loop — /implement runs the plan's tasks through a barriered code→eval retry loop on Claude Code's dynamic-workflow runtime | 🟢 Easy | — | — | 589 | **51** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Multi-provider AI chat inside Obsidian — Claude, Gemini, Codex, and Antigravity in one sidebar, with per-tab routing, inline diff editing, academic research skills, and MCP support. | 🟡 Some setup | — | — | 482 | **41** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [yetone/magpie](https://github.com/yetone/magpie), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [decolua/9router](https://github.com/decolua/9router), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit), [Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager), [Nexting-ai/nexting](https://github.com/Nexting-ai/nexting), [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth), [Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory) *(+2 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **19,535** (+152.2/day over 5d)
- Health score: **86/100**
- Documentation score: **52/100**
- License: NOASSERTION
- Language: Rust
- Last push: 2026-12-31
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [deusyu/translate-book](https://github.com/deusyu/translate-book)

> translate-book is an open-source Agent Skill and CLI toolkit for translating entire books with AI.

**Core problems it solves**

- **Multi-agent orchestration** — *anslation is ready, open the file ending in bilingual.html in journeytranslated/.*
- **Parallel execution** — *lation is ready, open the file ending in bilingual.html in journeytranslated/.*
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

- Stars: **3,071** (+87.8/day over 5d)
- Health score: **78/100**
- Documentation score: **60/100**
- License: MIT
- Language: Python
- Last push: 2026-12-31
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

- Stars: **35,099** (+13.4/day over 5d)
- Health score: **66/100**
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
- Last push: 2026-12-28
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
- Last push: 2026-12-31

</details>

## Providers

*Multi-provider aggregation*

Many subscriptions and API keys are scattered; you want one endpoint for all of them.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 704 | **60** |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.9k 🚀 +7/d | **58** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation. | 🟢 Easy | — | — | 984 | **54** |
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

- Stars: **704** (+2.0/day over 5d)
- Health score: **60/100**
- Documentation score: **75/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-31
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

- Stars: **4,861** (+6.6/day over 5d)
- Health score: **58/100**
- Documentation score: **65/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-31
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

- Stars: **597** (+0.6/day over 5d)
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
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Agent Runtime, Agent Runtime & Desktop UI |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Gateways | Agent Runtime & Desktop UI, Desktop UI |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Analytics | Billing, Model Routing |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Mobile | Agent Runtime, Model Routing |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Agent Runtime & Desktop UI, Isolation & Parallelism |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Sessions | Mobile, Parallelism |
| **[yetone/magpie](https://github.com/yetone/magpie)** | Billing | Parallelism |
| **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Agent Runtime & Desktop UI | Desktop UI |
| **[openai/codex](https://github.com/openai/codex)** | Billing | Agent Runtime & Desktop UI |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Gateways | Model Routing, Sessions |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Desktop UI, Sessions |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Agent Runtime & Desktop UI |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Agent Runtime | Model Routing, Sessions |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Agent Runtime, Agent Runtime & Desktop UI |
| **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Gateways | Billing, Model Routing |
| **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | Agent Runtime & Desktop UI | Desktop UI |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Sessions | Gateways, Mobile |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Gateways | Agent Runtime, Model Routing |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Agent Runtime & Desktop UI, Desktop UI |
| **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Gateways | Agent Runtime & Desktop UI, Model Routing |
| **[future-agi/omega](https://github.com/future-agi/omega)** | Gateways | Desktop UI, Model Routing |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Desktop UI | Agent Runtime & Desktop UI |
| **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | Model Routing | Agent Runtime & Desktop UI |
| **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | Analytics | Desktop UI |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Agent Runtime, Sessions |
| **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Gateways | Desktop UI |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Agent Runtime & Desktop UI |
| **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Billing | Desktop UI |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Agent Runtime & Desktop UI, Parallelism |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | Parallelism | Desktop UI |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Model Routing, Sessions |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Gateways | Agent Runtime & Desktop UI, Desktop UI |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Gateways | Agent Runtime & Desktop UI, Desktop UI |
| **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** | Isolation & Parallelism | Model Routing |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Billing, Model Routing |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Agent Runtime & Desktop UI, Isolation & Parallelism |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Agent Runtime & Desktop UI | Desktop UI |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Sessions | Desktop UI |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Isolation & Parallelism, Model Routing |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Model Routing, Parallelism |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Billing | Gateways, Sessions |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Gateways | Model Routing |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Isolation & Parallelism | Agent Runtime, Desktop UI |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Gateways | Agent Runtime, Agent Runtime & Desktop UI |
| **[flyhero/antumi](https://github.com/flyhero/antumi)** | Billing | Agent Runtime & Desktop UI |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Parallelism | Desktop UI, Gateways |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Sessions | Agent Runtime, Agent Runtime & Desktop UI |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | Desktop UI | Agent Runtime & Desktop UI |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Parallelism |
| **[NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)** | Agent Runtime | Agent Runtime & Desktop UI, Desktop UI |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Sessions | Agent Runtime & Desktop UI, Desktop UI |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Agent Runtime, Agent Runtime & Desktop UI |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | Mobile | Agent Runtime & Desktop UI, Isolation & Parallelism |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | Gateways | Agent Runtime & Desktop UI, Desktop UI |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | Billing | Analytics |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Analytics, Sessions |
| **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | Sessions | Agent Runtime, Agent Runtime & Desktop UI |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Desktop UI, Model Routing |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Agent Runtime, Agent Runtime & Desktop UI |
| **[generalaction/emdash](https://github.com/generalaction/emdash)** | Isolation & Parallelism | Agent Runtime & Desktop UI |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Desktop UI, Sessions |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Billing, Model Routing |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Gateways | Agent Runtime, Agent Runtime & Desktop UI |
| **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Mobile | Desktop UI, Model Routing |
| **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Agent Runtime | Agent Runtime & Desktop UI |
| **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | Isolation & Parallelism | Sessions |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | Parallelism | Isolation & Parallelism |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Providers | Agent Runtime & Desktop UI, Desktop UI |
| **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | Billing | Billing, Parallelism |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Analytics | Agent Runtime, Agent Runtime & Desktop UI |
| **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Providers | Analytics |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Desktop UI | Agent Runtime, Sessions |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation & Parallelism | Agent Runtime, Desktop UI |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation & Parallelism | Billing, Desktop UI |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Mobile | Agent Runtime & Desktop UI, Isolation & Parallelism |
| **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Mobile | Agent Runtime & Desktop UI, Model Routing |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Sessions | Agent Runtime & Desktop UI, Desktop UI |
| **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Isolation & Parallelism | Gateways, Parallelism |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Gateways | Model Routing |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Agent Runtime | Agent Runtime & Desktop UI, Desktop UI |
| **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | Mobile | Desktop UI, Sessions |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Agent Runtime | Desktop UI, Sessions |
| **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Agent Runtime | Agent Runtime & Desktop UI |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation & Parallelism | Analytics, Mobile |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | Sessions | Agent Runtime, Agent Runtime & Desktop UI |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | Gateways | Agent Runtime & Desktop UI, Sessions |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Sessions | Agent Runtime & Desktop UI, Desktop UI |
| **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | Desktop UI | Agent Runtime & Desktop UI |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Isolation & Parallelism | Desktop UI |
| **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | Agent Runtime & Desktop UI | Desktop UI |
| **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | Gateways | Desktop UI, Sessions |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | Isolation & Parallelism | Agent Runtime & Desktop UI, Desktop UI |
| **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Mobile | Isolation & Parallelism, Model Routing |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Billing, Model Routing |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Billing | Model Routing, Parallelism |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Model Routing, Parallelism |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Sessions | Agent Runtime, Agent Runtime & Desktop UI |
| **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Desktop UI | Agent Runtime, Agent Runtime & Desktop UI |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | Desktop UI | Agent Runtime & Desktop UI, Sessions |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | Agent Runtime | Agent Runtime & Desktop UI |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | Isolation & Parallelism | Desktop UI |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | Agent Runtime | Agent Runtime & Desktop UI |
| **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Sessions | Agent Runtime & Desktop UI, Model Routing |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | Analytics | Agent Runtime & Desktop UI, Desktop UI |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Model Routing, Parallelism |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | Isolation & Parallelism | Desktop UI |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Agent Runtime & Desktop UI | Agent Runtime |
| **[routatic/proxy](https://github.com/routatic/proxy)** | Providers | Model Routing |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Agent Runtime, Providers |
| **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Billing | Agent Runtime & Desktop UI, Sessions |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Isolation & Parallelism | Model Routing, Sessions |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Sessions | Agent Runtime, Model Routing |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Gateways | Billing, Model Routing |
| **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | Billing | Desktop UI |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Analytics | Agent Runtime, Isolation & Parallelism |
| **[0xK3vin/MegaMemory](https://github.com/0xK3vin/MegaMemory)** | Agent Runtime | Agent Runtime & Desktop UI, Sessions |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | Model Routing | Desktop UI |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Isolation & Parallelism | Agent Runtime & Desktop UI, Desktop UI |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Gateways | Analytics, Sessions |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Analytics, Parallelism |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | Agent Runtime | Agent Runtime & Desktop UI, Sessions |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Agent Runtime | Model Routing, Parallelism |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Agent Runtime & Desktop UI | Agent Runtime, Desktop UI |
| **[mco-org/mco](https://github.com/mco-org/mco)** | Agent Runtime & Desktop UI | Desktop UI |
| **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | Gateways | Model Routing |
| **[oracle/mcp](https://github.com/oracle/mcp)** | Model Routing | Agent Runtime, Desktop UI |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Agent Runtime | Agent Runtime & Desktop UI, Desktop UI |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | Agent Runtime | Agent Runtime & Desktop UI |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Agent Runtime & Desktop UI, Parallelism |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Desktop UI, Sessions |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Billing, Model Routing |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | Parallelism | Desktop UI, Sessions |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Gateways | Billing, Model Routing |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Providers | Billing, Billing |
| **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | Billing | Model Routing |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Billing, Sessions |
| **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | Parallelism | Isolation & Parallelism, Model Routing |
| **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Agent Runtime | Agent Runtime & Desktop UI, Sessions |
| **[hex/claude-council](https://github.com/hex/claude-council)** | Sessions | Agent Runtime, Agent Runtime & Desktop UI |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Agent Runtime | Agent Runtime & Desktop UI, Desktop UI |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | Billing | Parallelism |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | Desktop UI | Agent Runtime & Desktop UI, Sessions |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Desktop UI, Sessions |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Agent Runtime | Agent Runtime & Desktop UI, Desktop UI |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Gateways | Billing, Model Routing |
| **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Analytics | Sessions |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Gateways | Desktop UI, Sessions |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Sessions | Agent Runtime, Agent Runtime & Desktop UI |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Model Routing |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Gateways | Billing, Model Routing |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | Sessions | Agent Runtime & Desktop UI |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | Model Routing | Desktop UI |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Agent Runtime | Agent Runtime & Desktop UI, Desktop UI |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Agent Runtime, Sessions |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.33x the stars (53,942 vs 165,474) |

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
| **[AndrewDryga/emisar](https://github.com/andrewdryga/emisar)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 62.73x the stars (29,481 vs 470) | 🤖 auto (high) |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.34x the stars (332,477 vs 17,187) | 🤖 auto (high) |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 309.88x the stars (165,474 vs 534) | 🤖 auto (high) |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 4.89x the stars (1,830 vs 374) | 🤖 auto (high) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[chen9965/shift](https://github.com/chen9965/shift)** | 3.73x the stars (1,420 vs 381) | 🤖 auto (high) |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 237.95x the stars (114,217 vs 480) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 7.47x the stars (7,600 vs 1,017) | 🤖 auto (high) |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 99.90x the stars (70,129 vs 702) | 🤖 auto (high) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | 14.69x the stars (5,640 vs 384) | 🤖 auto (high) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 71.46x the stars (278,479 vs 3,897) | 🤖 auto (high) |
| **[google/artemis](https://github.com/google/artemis)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 4.93x the stars (98,243 vs 19,947) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 55.00x the stars (29,481 vs 536) | 🤖 auto (high) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[microsoft/TokenEconomizer](https://github.com/microsoft/tokeneconomizer)** | 19.74x the stars (9,812 vs 497) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | 7.35x the stars (2,426 vs 330) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 193.92x the stars (114,217 vs 589) | 🤖 auto (high) |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | 18.81x the stars (12,697 vs 675) | 🤖 auto (high) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 519.50x the stars (332,477 vs 640) | 🤖 auto (high) |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 15.35x the stars (165,474 vs 10,777) | 🤖 auto (high) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 23.09x the stars (29,481 vs 1,277) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 152.44x the stars (332,477 vs 2,181) | 🤖 auto (high) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 406.45x the stars (332,477 vs 818) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[callstack/agent-device](https://github.com/callstack/agent-device)** | 11.88x the stars (5,953 vs 501) | 🤖 auto (high) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 7.18x the stars (17,469 vs 2,432) | 🤖 auto (medium) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.68x the stars (3,069 vs 1,145) | 🤖 auto (high) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.36x the stars (70,129 vs 3,137) | 🤖 auto (medium) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[nejib1/Free-LLM](https://github.com/nejib1/free-llm)** | 2.56x the stars (1,516 vs 592) | 🤖 auto (high) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 107.70x the stars (332,477 vs 3,087) | 🤖 auto (medium) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.47x the stars (803 vs 325) | 🤖 auto (high) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.66x the stars (33,808 vs 7,255) | 🤖 auto (medium) |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 12.80x the stars (29,481 vs 2,304) | 🤖 auto (medium) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 2.08x the stars (1,152 vs 554) | 🤖 auto (high) |
| **[SethGammon/Citadel](https://github.com/sethgammon/citadel)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 1.93x the stars (1,830 vs 947) | 🤖 auto (high) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 4.77x the stars (48,064 vs 10,069) | 🤖 auto (medium) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 1.79x the stars (1,634 vs 912) | 🤖 auto (high) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.71x the stars (1,634 vs 603) | 🤖 auto (medium) |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 3.62x the stars (332,477 vs 91,903) | 🤖 auto (medium) |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.49x the stars (1,152 vs 775) | 🤖 auto (medium) |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.52x the stars (1,152 vs 760) | 🤖 auto (medium) |
| **[BennyKok/omg.dev](https://github.com/bennykok/omg.dev)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 1.42x the stars (803 vs 566) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | gateways | 91.9k | 🔻 Superseded | 3.62x the stars (332,477 vs 91,903) |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 19.9k | 🔻 Superseded | 4.93x the stars (98,243 vs 19,947) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 17.2k | 🔻 Superseded | 19.34x the stars (332,477 vs 17,187) |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | analytics | 10.8k | 🔻 Superseded | 15.35x the stars (165,474 vs 10,777) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 10.1k | 🔻 Superseded | 4.77x the stars (48,064 vs 10,069) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.3k | 🔻 Superseded | 4.66x the stars (33,808 vs 7,255) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | sessions | 3.9k | 🔻 Superseded | 71.46x the stars (278,479 vs 3,897) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | agent-runtime | 3.1k | 🔻 Superseded | 22.36x the stars (70,129 vs 3,137) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | gateways | 3.1k | 🔻 Superseded | 107.70x the stars (332,477 vs 3,087) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | gateways | 2.4k | 🔻 Superseded | 7.18x the stars (17,469 vs 2,432) |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.3k | 🔻 Superseded | 12.80x the stars (29,481 vs 2,304) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 2.2k | 🔻 Superseded | 152.44x the stars (332,477 vs 2,181) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 23.09x the stars (29,481 vs 1,277) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.68x the stars (3,069 vs 1,145) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 Superseded | 7.47x the stars (7,600 vs 1,017) |
| **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | isolation-parallelism | 947 | 🔻 Superseded | 1.93x the stars (1,830 vs 947) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | agent-runtime | 912 | 🔻 Superseded | 1.79x the stars (1,634 vs 912) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | gateways | 818 | 🔻 Superseded | 406.45x the stars (332,477 vs 818) |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | desktop-ui | 775 | 🔻 Superseded | 1.49x the stars (1,152 vs 775) |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | desktop-ui | 760 | 🔻 Superseded | 1.52x the stars (1,152 vs 760) |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | agent-runtime | 702 | 🔻 Superseded | 99.90x the stars (70,129 vs 702) |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | agent-runtime-desktop-ui | 675 | 🔻 Superseded | 18.81x the stars (12,697 vs 675) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | gateways | 640 | 🔻 Superseded | 519.50x the stars (332,477 vs 640) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | agent-runtime | 603 | 🔻 Superseded | 2.71x the stars (1,634 vs 603) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 592 | 🔻 Superseded | 2.56x the stars (1,516 vs 592) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 589 | 🔻 Superseded | 193.92x the stars (114,217 vs 589) |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | mobile | 566 | 🔻 Superseded | 1.42x the stars (803 vs 566) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | desktop-ui | 554 | 🔻 Superseded | 2.08x the stars (1,152 vs 554) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 536 | 🔻 Superseded | 55.00x the stars (29,481 vs 536) |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | analytics | 534 | 🔻 Superseded | 309.88x the stars (165,474 vs 534) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 501 | 🔻 Superseded | 11.88x the stars (5,953 vs 501) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions | 497 | 🔻 Superseded | 19.74x the stars (9,812 vs 497) |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways | 480 | 🔻 Superseded | 237.95x the stars (114,217 vs 480) |
| **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | mobile | 470 | 🔻 Superseded | 62.73x the stars (29,481 vs 470) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | desktop-ui | 384 | 🔻 Superseded | 14.69x the stars (5,640 vs 384) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 381 | 🔻 Superseded | 3.73x the stars (1,420 vs 381) |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | isolation-parallelism | 374 | 🔻 Superseded | 4.89x the stars (1,830 vs 374) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | desktop-ui | 330 | 🔻 Superseded | 7.35x the stars (2,426 vs 330) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | mobile | 325 | 🔻 Superseded | 2.47x the stars (803 vs 325) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2026-12-31 12:22 UTC. 232 live tools · 129 candidates rejected by the quality gates.</sub>
