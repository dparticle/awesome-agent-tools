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

**200 tools** across **12 categories** · **68 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2026-12-27 11:12 UTC**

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

- [Sessions](#sessions) — 30 tools
- [Mobile](#mobile) — 33 tools
- [Memory & Sessions](#memory-sessions) — 23 tools
- [Gateways](#gateways) — 17 tools
- [Isolation & Parallelism](#isolation-parallelism) — 24 tools
- [Billing](#billing) — 20 tools
- [Parallelism](#parallelism) — 17 tools
- [Billing](#billing) — 14 tools
- [Desktop UI](#desktop-ui) — 8 tools
- [Failover](#failover) — 7 tools
- [Security](#security) — 4 tools
- [Providers](#providers) — 3 tools
- [Cross-listed tools](#cross-listed-tools) — tools that span several categories
- [Challengers](#-challengers) — newer tools that may overtake an incumbent
- [The Graveyard](#-the-graveyard) — retired tools and why
- [Contributing](#contributing)

---

## Sessions

*Session persistence*

Closing the laptop or losing connection kills a long-running agent session.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 113.7k 🚀 +119/d | **95** |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 2026-10-28 🚀 DeepTutor v1.7.0 is here! Partners and subagents — Consult live agents such as Claude Code, Codex, and Grok CLI, import past conversations, or run persistent Partners with their own memory, resources, and I… | 🟡 Some setup | — | — | 69.4k 🚀 +141/d | **89** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | A compact pure-Rust headless 3D polyhedral modeling engine built for AI agents — native CLI, ~2.96 MB WASM, and 4-tool MCP server. | 🟢 Easy | — | — | 39.9k 🚀 +849/d | **88** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.6k 🚀 +47/d | **74** |
| ✅ **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | earshot makes sound effects for a coding agent, which cannot hear them. Understanding requests. | 🟡 Some setup | — | — | 7.9k 🚀 +62/d | **70** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | It accepts stateless requests from MCP revision 2026-07-28 (including server/discover) and the initialize handshake from revisions 2025-03-26 to 2025-11-25. Only 2025-03-26 clients can send JSON-RPC batches. | 🟡 Some setup | — | — | 31.1k 🚀 +18/d | **67** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k | **62** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | hand-edited files no longer break your memory, and pjm brief is faster. Small at session start: about 3,700 to 7,600 tokens, measured on nine real | 🟢 Turnkey · OOTB | ✅ | ✅ | 909 | **60** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | the decompile server + CLI (16 platform bundles, SHA-256 verified) and agent registration (setup -i, 42 agents); "BM25 search 'battleye shellcode detection'." → bm25_search ranks 4,230 docs by BM25 relevance | 🟢 Easy | — | — | 672 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 547 | **57** |
| 🔹 **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | An agent that closes its session forgets everything it learned in it. | 🟡 Some setup | — | — | 3k 🚀 +9/d | **56** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.6k 🚀 +20/d | **55** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 664 | **55** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 Turnkey | — | — | 399 | **55** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 607 | **54** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | Repository containing reference implementations of MCP (Model Context Protocol) servers for managing and interacting with Oracle products. | 🟢 Easy | — | — | 497 | **54** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 441 | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 443 | **52** |
| 🔹 **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | A Go platform for building AI agents: model calls, tools, sandboxed execution, and declarative graphs — assembled from YAML and owned by your process. | 🟢 Easy | — | — | 373 | **52** |
| 🔹 **[nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise)** | “Pause learning.” Resume with /vibe-wise:learn. | 🟢 Easy | — | ✅ | 4.6k | **51** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | A Model Context Protocol (MCP) server that gives AI agents full access to your Trello boards — cards, lists, checklists, attachments, comments, custom fields, and workspaces — with built-in rate limiting, type safety, a… | 🟢 Easy | — | — | 448 | **51** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Cross-IDE installers. Claude Code, OpenCode, Codex, GitHub Copilot, Augment Code capture observations; Cursor, Gemini CLI, Antigravity, IBM Bob are query-only (MCP search over memory captur… Web viewer. Read-only UI at… | 🟢 Turnkey · OOTB | ✅ | — | 682 | **50** |
| 🔹 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Plugin-first long-term memory for every agent platform. Corrections that stick. | 🟢 Easy | — | ✅ | 547 | **47** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Compress: Chunks are truncated to signatures + docstrings (or LLM-summarized if Ollama is running). | 🟡 Some setup | — | — | 476 | **47** |
| 🔹 **[GMaN1911/claude-cognitive](https://github.com/GMaN1911/claude-cognitive)** | WARM (0.25-0.8): Headers only - background awareness 1+ million line production codebase (3,200+ Python modules) | 🟡 Some setup | — | — | 450 | **46** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Multi-provider AI chat inside Obsidian — Claude, Gemini, Codex, and Antigravity in one sidebar, with per-tab routing, inline diff editing, academic research skills, and MCP support. | 🟡 Some setup | — | — | 482 | **41** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [wangzan101/Mika](https://github.com/wangzan101/Mika), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [ftooling/fcode](https://github.com/ftooling/fcode) *(+17 more)*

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

- Stars: **113,682** (+119.0/day over 5d)
- Health score: **95/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-27
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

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

- Stars: **69,397** (+140.8/day over 5d)
- Health score: **89/100**
- Documentation score: **81/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-26
- Works with: Claude Code, Codex, OpenCode, Copilot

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

- Stars: **39,919** (+848.6/day over 5d)
- Health score: **88/100**
- Documentation score: **65/100**
- License: GPL-3.0
- Language: Rust
- Last push: 2026-12-27
- Works with: Claude Code, Codex, Cursor

#### [lexmount/moli](https://github.com/lexmount/moli)

> media="(prefers-color-scheme: dark)" srcset="assets/moli-browser-banner-dark.jpg" media="(prefers-color-scheme: light)" srcset="assets/moli-browser-banner.jpg" src="assets/moli-browser-banner.jpg" alt="Moli Browser — Structure first.

**Core problems it solves**

- **MCP support** — *dpoint serves all three protocols: CDP, WebDriver Classic, and*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 6/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `curl --proto '=https' --tlsv1.2 -fsSL \`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via PowerShell irm | iex installer, native installer / package; configure sign-in required; GUI application

**Facts**

- Stars: **25,615** (+46.6/day over 5d)
- Health score: **74/100**
- Documentation score: **49/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-27

#### [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)

> earshot makes sound effects for a coding agent, which cannot hear them.

**Core problems it solves**

- **Skills & plugins** — *al Gemini critique (earshot llm, your own API key)*
- **Agent runtime**
- **MCP support** — *for agents such as Claude Code, which write the code of interfaces, games and films, and for the people*
- **Notifications** — *key for a tap, a page for next and*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 49/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx skills add Leonxlnx/earshot                                   # the agent skills`
- Platforms mentioned: Linux, Web
- Some setup. install via npx one-liner, pip install; needs git clone (build from source), create a Python venv; configure environment variables, API key configuration

**Facts**

- Stars: **7,948** (+62.2/day over 5d)
- Health score: **70/100**
- Documentation score: **57/100**
- License: MIT
- Language: Python
- Last push: 2026-12-19
- Works with: Claude Code

</details>

## Mobile

*Voice input*

Typing long prompts on a phone is painful.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | The Agency is free and MIT licensed, maintained by Michael Sitarzewski and a community of contributors. | 🟢 Turnkey | — | — | 178.3k 🚀 +208/d | **98** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 216.1k 🚀 +2453/d | **93** |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 276.6k 🚀 +241/d | **93** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 124.7k 🚀 +203/d | **89** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 44.9k 🚀 +1112/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 80.9k 🚀 +2249/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 19.7k 🚀 +195/d | **86** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 19.4k 🚀 +111/d | **86** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Automation: Use the CLI, the TypeScript SDK, or the MCP server. Any machine: Run agents on your laptop, a server at home, or the cloud. | 🟢 Easy | — | ✅ | 29k 🚀 +77/d | **79** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.4k 🚀 +68/d | **78** |
| ✅ **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 16k 🚀 +70/d | **77** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7.3k 🚀 +60/d | **74** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.6k 🚀 +34/d | **73** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5.3k 🚀 +52/d | **71** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12.2k 🚀 +42/d | **69** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.5k 🚀 +20/d | **68** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.3k 🚀 +18/d | **68** |
| ✅ **[callstack/agent-device](https://github.com/callstack/agent-device)** | "Implement the onboarding screen, run it on the iOS simulator and Android emulator, and attach screenshots." Agent Device: iOS & Android automation for AI agents | 🟢 Easy · OOTB | ✅ | ✅ | 5.9k 🚀 +12/d | **65** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.8k 🚀 +5/d | **63** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +8/d | **63** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Reuse your subscriptions. Sign in with the Claude, Codex, and Grok | 🟢 Easy · OOTB | ✅ | ✅ | 25.2k 🚀 +7/d | **62** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 15.9k 🚀 +6/d | **62** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.6k 🚀 +8/d | **62** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 2.8k 🚀 +9/d | **62** |
| ✅ **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Open in a browser on the host itself: run tarobot pair --browser, open the printed http://127.0.0.1: /#pair=... 1.11.5. | 🟢 Easy | — | — | 941 🚀 +22/d | **62** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.5k 🚀 +6/d | **61** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Open-Source Agentic Development Environment (ADE) & Native AI Coding Workbench 9 Built-in IM Channel Bridges: Connect Bots directly to Feishu / Lark (CardKit 2.0 streaming), DingTalk (Stream Mode AI Card), WeCom Intelli… | 🟢 Easy | — | — | 327 🚀 +7/d | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Companion clients · You can build the web and iOS clients. Desktop · Verified on macOS. Linux and Windows support is in progress. | 🟡 Some setup | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Remote File Viewer with 5-Minute Ephemeral Cache — Click Markdown links (label, file:///...#L10-L20), inline code paths with line ranges (bridge.ts:160-170), or bare file path mentions in m… In-memory file previews. The… | 🟢 Easy | — | — | 347 | **55** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | An open-source terminal coding agent that connects to xAI’s Grok API — real-time X search, web search, the full Grok model lineup, sub-agents on by default, remote control via Telegram (pair once, drive the agent from y… | 🟢 Easy · OOTB | ✅ | — | 3.5k | **51** |

**Also does this:** [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [golutra/golutra](https://github.com/golutra/golutra), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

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

- Stars: **178,307** (+207.6/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-27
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

- Stars: **216,071** (+2453.0/day over 5d)
- Health score: **93/100**
- Documentation score: **56/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-27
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

- Stars: **276,559** (+240.8/day over 5d)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-27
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

- Stars: **124,670** (+203.2/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-27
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

- Stars: **44,944** (+1111.8/day over 5d)
- Health score: **88/100**
- Documentation score: **69/100**
- License: MIT
- Language: Python
- Last push: 2026-12-27
- Works with: Claude Code, Codex, Cursor

</details>

## Memory & Sessions

*Skills & plugins*

The base agent lacks your workflows; you need to extend it.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Agentic Awesome Skills is a library of 3,978+ installable skills for AI coding agents. | 🟢 Easy | — | — | 55.3k 🚀 +267/d | **93** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. type inserts sample text in a focused search field, text input or textarea. | 🟢 Easy | — | — | 134k 🚀 +357/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | Cinetic Studio is a motion design skill for coding agents. | 🟢 Turnkey · OOTB | ✅ | — | 14k 🚀 +157/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 7.8k 🚀 +140/d | **84** |
| 🏆 **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 33.2k 🚀 +147/d | **81** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.1k 🚀 +8/d | **67** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 10.1k 🚀 +52/d | **65** |
| ✅ **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 8.1k 🚀 +31/d | **62** |
| 🔹 **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 13.1k 🚀 +66/d | **61** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.8k 🚀 +25/d | **58** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **57** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 714 | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.1k | **54** |
| 🔹 **[nurettincoban/ai-prd-workflow](https://github.com/nurettincoban/ai-prd-workflow)** | The review prompts do not beat a plain agent. todo-cli is a ten-line idea taken to reviewed code and 91 tests by Claude Sonnet 5.5, with nobody answering its questions. | 🟢 Turnkey | — | ✅ | 321 | **53** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | Skills Manager is a modern desktop application designed to solve the fragmentation of AI assistant skills configurations. | 🟢 Turnkey · OOTB | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. | 🟡 Some setup | — | — | 1.3k | **49** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 557 | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | HashiCorp Agent Skills for Terraform and Packer. | 🟢 Easy · OOTB | ✅ | — | 963 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Author: Alireza Rezvani Created: September 16, 2025 Updated: December 17, 2025 (v2.7.0 - Tresor Workflow Framework) Quality: 9.7/10 (Exceptional) Repository: https://github.com/alirezarezvani/claude-code-tresor | 🔴 Involved | — | — | 795 | **48** |
| 🔹 **[lixiaolin94/skills](https://github.com/lixiaolin94/skills)** | A small collection of reusable skills for AI coding agents. Android 12 (API 31) or newer is the build target; the lowest working version has not been tested | 🟢 Turnkey · OOTB | ✅ | — | 774 | **48** |
| 🔹 **[neiii/bridle](https://github.com/neiii/bridle)** | Unified configuration manager for AI coding assistants. Thank you Kai for the help on GitHub Copilot CLI integration | 🟢 Easy | — | — | 443 | **47** |
| 🔹 **[pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent)** | Self-improvement skill for OpenClaw. | 🟢 Easy | — | — | 807 | **45** |

**Also does this:** [anomalyco/opencode](https://github.com/anomalyco/opencode), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), [getpaseo/paseo](https://github.com/getpaseo/paseo), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler), [openfilm/openfilm](https://github.com/openfilm/openfilm), [qybaihe/bla](https://github.com/qybaihe/bla), [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) *(+28 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

> Agentic Awesome Skills is a library of 3,978+ installable skills for AI coding agents.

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

- Stars: **55,297** (+267.4/day over 5d)
- Health score: **93/100**
- Documentation score: **84/100**
- License: MIT
- Language: Python
- Last push: 2026-12-27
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

- Stars: **134,038** (+357.0/day over 5d)
- Health score: **88/100**
- Documentation score: **46/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-27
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

- Stars: **14,000** (~157.3/day lifetime average)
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

- Stars: **7,766** (+139.8/day over 5d)
- Health score: **84/100**
- Documentation score: **39/100**
- License: MIT
- Language: Python
- Last push: 2026-12-26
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

- Stars: **33,232** (+147.4/day over 5d)
- Health score: **81/100**
- Documentation score: **58/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-10-18
- Works with: Claude Code, Codex, OpenCode

</details>

## Gateways

*API gateway / proxy*

Client tools speak one protocol but the upstream speaks another, or you must hide keys.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Claude 5.6 models. Claude Opus 5.6 and Claude Sonnet 5.6 are available on Anthropic, Claude Code, Amazon Bedrock and Vertex AI. The default models stay the same. PR #23794 MCP over HTTP starts disabled. Turn it on with… | 🟢 Easy | — | — | 96.8k 🚀 +251/d | **94** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 330k 🚀 +689/d | **89** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Autonomous penetration testing that keeps its receipts. nginx and ARTEX both on the host (binary, ./start.sh): the peer is 127.0.0.1; start ARTEX | 🔴 Involved | — | — | 54.4k 🚀 +1016/d | **86** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 6.8k 🚀 +597/d | **86** |
| 🏆 **[future-agi/omega](https://github.com/future-agi/omega)** | Many agent frameworks are built around a single request and response: you prompt, the agent answers, and the process ends. | 🟡 Some setup | — | — | 6.4k 🚀 +378/d | **83** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Easy | — | — | 6k 🚀 +199/d | **83** |
| 🏆 **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 960 🚀 +106/d | **79** |
| ✅ **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 5.5k 🚀 +52/d | **72** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.4k 🚀 +26/d | **67** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | A chat ends with an answer. | 🟡 Some setup | — | — | 10.4k | **64** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k 🚀 +5/d | **60** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | Desktop, browser, network, and long-term memory — always on, even when your laptop is closed. | 🟡 Some setup | — | — | 2.9k | **56** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 426 🚀 +5/d | **54** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 428 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 504 | **52** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **45** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 451 | **38** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [nexu-io/open-design](https://github.com/nexu-io/open-design), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory), [decolua/9router](https://github.com/decolua/9router), [cita-777/metapi](https://github.com/cita-777/metapi), [Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite) *(+4 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **96,840** (+251.2/day over 5d)
- Health score: **94/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-27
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

- Stars: **330,025** (+689.2/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

> Autonomous penetration testing that keeps its receipts.

**Core problems it solves**

- **Automatic failover** — *nt providers; each intent*
- **Multi-agent orchestration** — *check and run ./scripts/verify.sh --security (CI runs this on every push and pull request)*
- **Workspace isolation**
- **Model / provider routing** — **LLM**: export ANTHROPICAPIKEY=sk-...*
- **API gateway / proxy**
- **Billing & metering**
- **Skills & plugins** — *e the Landlock upgrade steps.*
- **MCP support** — *y ARTEX's recording CA SPKI pin rather*

**Getting it running**

- Setup: 🔴 **Involved** (friction 75/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker compose up -d            # starts PostgreSQL, the panel and the runner`
- Platforms mentioned: macOS, Windows, Linux, Web
- Involved setup. install via Homebrew install; needs docker compose up, docker run; configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **54,354** (+1015.6/day over 5d)
- Health score: **86/100**
- Documentation score: **78/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-27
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

- Stars: **6,765** (+596.8/day over 5d)
- Health score: **86/100**
- Documentation score: **75/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-27

#### [future-agi/omega](https://github.com/future-agi/omega)

> Many agent frameworks are built around a single request and response: you prompt, the agent answers, and the process ends.

**Core problems it solves**

- **Automatic failover** — *- tau3 Banking Knowledge (776 eps, Policy-OS v6.4.1 multi-model ON arm — claude-opus-5-5 + claude-fable-5-2 skeptic + GPT-6.2 Astra failovers — under…*
- **Multi-agent orchestration** — *ways-on agents that wake on webhooks, Slack/WhatsApp events, schedules, and sleep-time memory dreaming, surviving crashes across hours, days, and wee…*
- **Workspace isolation** — *run conformance tests against real servers/engines/emulators and 9 hosted SaaS stores run against API test harnesses (store matrix).*
- **Model / provider routing** — *verified auto-updates + 1-command rollback:** standalone bundle installs that record or configure a release source — via scripts/install-remote.sh --…*
- **Billing & metering**
- **Memory & context** — *10) require opting into active reconstructive retrieval (reconstructive: true in packages/core/src/contexts.ts).*
- **Skills & plugins** — *y You build agents in code: Build in TypeScript*
- **Agent runtime** — *## Give your coding agent the docs via MCP*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm i -g @future-agi/omega`
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via npx one-liner, pip install; needs docker compose up, git clone (build from source); configure environment variables, config.json/yaml/toml; tutorial-style docs

**Facts**

- Stars: **6,428** (~378.1/day lifetime average)
- Health score: **83/100**
- Documentation score: **76/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-27
- Works with: Claude Code, Codex, OpenCode, Cursor, Aider

</details>

## Isolation & Parallelism

*Parallel execution*

Tasks run one at a time and you wait; parallelism cuts wall-clock time.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Behind it: Kajiyama, S. (2026). What Is Verification-Driven Coding? A Discipline for Not Trusting Generation. | 🟢 Turnkey · OOTB | ✅ | ✅ | 18.9k 🚀 +82/d | **80** |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Understand your repository, from source code to the systems around it. Choose a local model. | 🔴 Involved | — | — | 50.4k 🚀 +28/d | **68** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35k 🚀 +14/d | **66** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.2k 🚀 +12/d | **66** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **60** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 695 | **60** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Easy | — | — | 1.4k 🚀 +6/d | **59** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 780 🚀 +6/d | **57** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 348 | **57** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | A full-stack React template for multi-tenant SaaS with sign-in, organizations, and Stripe subscriptions. | 🔴 Involved | — | — | 23.8k (+5/d) | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | Big plans. Plan size predicts delivery. In an observational sample of 50 wishes, the share merged within 8h fell from 100% (n=9) for the smallest plans to 95% (n=19), 67% (n=12) and 30% (n=… Small, obvious edits. The ru… | 🟢 Turnkey · OOTB | ✅ | — | 352 | **56** |
| 🔹 **[golutra/golutra](https://github.com/golutra/golutra)** | CLI 兼容：golutra-agent、Claude Code、Antigravity CLI、Codex CLI、Grok CLI、PI、DeepSeek Harness、Hermes Agent、Gemini CLI、Cursor CLI、GitHub Copilot CLI、OpenCode、Qwen Code、OpenClaw，以及自定义 CLI DeepSeek Harness（命令 dsh-tui；官方 @deepsee… | 🟢 Easy | — | ✅ | 3.9k | **55** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | English · 简体中文 · 日本語 | 🟢 Turnkey | — | — | 747 | **55** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | A coding agent needs to know where to look before it can make a change. | 🟢 Turnkey · OOTB | ✅ | — | 519 | **55** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | Hand work to Claude Code or OpenAI Codex and pick it up again with the evidence intact. | 🟢 Easy | — | — | 947 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 490 | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **53** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 751 | **52** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 984 | **47** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [stablyai/orca](https://github.com/stablyai/orca), [affaan-m/ECC](https://github.com/affaan-m/ECC), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [callstack/agent-device](https://github.com/callstack/agent-device), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [leepokai/Codync](https://github.com/leepokai/Codync), [ftooling/fcode](https://github.com/ftooling/fcode), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) *(+12 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> You say what should change.

**Core problems it solves**

- **Parallel execution**
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 15/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npx ffmpeg-skill setup`
- Platforms mentioned: Windows, Web
- Turnkey. install via npx one-liner; configure environment variables; GUI application

**Facts**

- Stars: **18,887** (+81.6/day over 5d)
- Health score: **80/100**
- Documentation score: **51/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-27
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

- Stars: **50,404** (+28.2/day over 5d)
- Health score: **68/100**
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

- Stars: **35,042** (+14.0/day over 5d)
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

- Stars: **13,160** (+12.2/day over 5d)
- Health score: **66/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-27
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

- Stars: **6,411** (+3.6/day over 5d)
- Health score: **61/100**
- Documentation score: **43/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-27
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Qwen Code

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Turnkey | — | ✅ | 52.7k 🚀 +284/d | **92** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 140.2k 🚀 +121/d | **89** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Codex API 服务集成 CLIProxyAPI，Codex Live WebRTC/sideband、Responses WebSocket 状态安全、canonical token accounting v2、Multi-Agent V2 兼容、Grok CLI 账号与 OAuth、Grok apply_patch 协议兼容，以及账号池错误分类与状态恢复边界参考其开源… runtimetarget: "antigravity"… | 🟢 Easy | — | — | 22.8k 🚀 +91/d | **82** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟡 Some setup | — | ✅ | 7.5k 🚀 +66/d | **72** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepseek-ai/dsh"] 更新为 ^0.3.0-rc.2；真实 Agent 后台 ig5_open 保持原生 live-Agent 归属，浏览器工作台（isWorkbenchUi）无模型 turn 改为 IG5 本地作业表跟踪；… DeepSeek Harness 版本兼容 — 声明范围… | 🟢 Turnkey | — | — | 5.4k 🚀 +37/d | **69** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-4.7 (cheap backup, $0.6/1M) glm/glm-5.1 (Cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.7k 🚀 +19/d | **64** |
| ✅ **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | — | 5.5k 🚀 +32/d | **64** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2026-12-26 ➖ UncensoredLabs — no longer free: Mistral 5 Nano Abliterated, Qwen4 35B A3B Abliterated 2026-12-26 ➕ UncensoredLabs — free models added: Mistral 5 Nano Abliterated (free), Qwen4 35B A3B Abliterated (free) | 🟢 Easy | — | — | 1.5k 🚀 +10/d | **61** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 额度用完，接着跑。 支持多账号的 Agent 检测到额度耗尽后，可以自动切到有额度的账号。也可以把当前会话移交给其他 Agent。 会话接着聊。 终端里聊到一半的会话，一键接着聊，也可以在「设置 → 会话」导入全部历史会话。 | 🟢 Easy | — | — | 1.4k 🚀 +15/d | **57** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | Agent skills that make AI agents genuinely good at building mobile apps — studied against the top-grossing apps, finished to a simulator-verified bar. | 🟢 Easy | — | — | 6.5k 🚀 +23/d | **55** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 3k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.4k | **54** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source app for the macOS menu bar and the Windows system tray that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Turnkey | — | ✅ | 550 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 372 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 352 | **52** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | 本地 API：为 Codex 连接提供多账号、调度策略及独立访问密钥，支持模型范围和 Token 上限控制。 模型与配置：按客户端能力选择模型。 | 🟡 Some setup | — | — | 547 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 326 | **51** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 461 | **49** |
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

- Stars: **52,684** (+284.2/day over 5d)
- Health score: **92/100**
- Documentation score: **64/100**
- License: MIT
- Language: Go
- Last push: 2026-12-27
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

- Stars: **140,214** (+121.4/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-27
- Works with: Codex, Cursor
- *Why it is seeded: OpenAI's local coding agent.*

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

- Stars: **22,817** (+90.6/day over 5d)
- Health score: **82/100**
- Documentation score: **69/100**
- Language: Rust
- Last push: 2026-12-27
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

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

- Setup: 🟡 **Some setup** (friction 38/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. needs npm install/build; configure API key configuration; GUI application

**Facts**

- Stars: **7,454** (+65.6/day over 5d)
- Health score: **72/100**
- Documentation score: **58/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-26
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

- Stars: **5,400** (+36.8/day over 5d)
- Health score: **69/100**
- Documentation score: **67/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Cursor, Cline / Roo

</details>

## Parallelism

*Agent runtime*

This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | description: Native Rust desktop control for any AI model or coding agent on Linux, macOS, and Windows. | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.6k 🚀 +550/d | **89** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 160.6k 🚀 +105/d | **87** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 90.5k 🚀 +191/d | **83** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 33.7k 🚀 +370/d | **82** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Develop ideas with context and review documents with fresh eyes. | 🟡 Some setup | — | — | 28.4k 🚀 +104/d | **80** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 11.4k 🚀 +66/d | **75** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.3k 🚀 +48/d | **73** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Give Fast Anything a command that feels slow. | 🟢 Easy | — | — | 8.3k 🚀 +35/d | **66** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.7k 🚀 +26/d | **65** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +6/d | **61** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, and Grok Build from one another. | 🟢 Turnkey | — | ✅ | 347 🚀 +5/d | **58** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.8k 🚀 +25/d | **57** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Claude Codeは仕様駆動の夢を見ない (Speaker Deck, Japanese) Kiroの仕様書駆動開発プロセスをClaude Codeで徹底的に再現した (Zenn, Japanese) | 🟢 Easy | — | — | 3.8k | **55** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | A coding agent for any model. | 🟢 Turnkey · OOTB | ✅ | — | 368 | **53** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 578 | **52** |
| 👀 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | arXiv Review Paper Harness is an agentic harness for writing machine-learning and AI review papers in LaTeX. | 🟢 Easy | — | — | 512 | **41** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Does your coding agent spend 5 minutes just grepping around when you give it a complex task? | 🟡 Some setup | — | — | 442 | **41** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [future-agi/future-agi](https://github.com/future-agi/future-agi), [future-agi/omega](https://github.com/future-agi/omega), [nexu-io/opengame](https://github.com/nexu-io/opengame), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot), [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [generalaction/emdash](https://github.com/generalaction/emdash), [vstorm-co/agenticos](https://github.com/vstorm-co/agenticos) *(+15 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [lymvista/DeskDive](https://github.com/lymvista/DeskDive)

> description: Native Rust desktop control for any AI model or coding agent on Linux, macOS, and Windows.

**Core problems it solves**

- **Agent runtime** — *for any AI model or coding agent on Linux, macOS, and Windows.*
- **MCP support** — *ialog, and Stop responds in ~11 ms.*
- **Self-hostable** — *Launch an installed foreground agent from DeskDive**: configure agentshell across 14 named CLIs + custom (each CLI keeps its own auth and permissions…*
- **GUI / desktop app** — *5 roles OpenAI models only*
- **Cross-agent support** — *Mentions Claude Code, Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://deskdive.dev/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, cargo install; configure API key configuration; GUI application

**Facts**

- Stars: **6,598** (~549.8/day lifetime average)
- Health score: **89/100**
- Documentation score: **70/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-27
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

- Stars: **160,620** (+105.4/day over 5d)
- Health score: **87/100**
- Documentation score: **36/100**
- Language: TypeScript
- Last push: 2026-12-27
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

- Stars: **90,471** (+190.8/day over 5d)
- Health score: **83/100**
- Documentation score: **48/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-17
- Works with: Claude Code, Codex, OpenCode, Copilot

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

- Stars: **33,729** (+369.6/day over 5d)
- Health score: **82/100**
- Documentation score: **58/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-11-26
- Works with: Claude Code, Codex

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

- Stars: **28,407** (+103.8/day over 5d)
- Health score: **80/100**
- Documentation score: **44/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex

</details>

## Billing

*Billing & metering*

When several people share capacity, usage must be measured and charged accurately.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 164.3k 🚀 +239/d | **94** |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 84.3k 🚀 +154/d | **93** |
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES · 🇪🇬 العربية | 🟢 Easy | — | ✅ | 14.5k 🚀 +274/d | **88** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 6.9k 🚀 +335/d | **82** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 14.3k 🚀 +122/d | **81** |
| ✅ **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 7.8k 🚀 +77/d | **77** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 48.2k 🚀 +55/d | **72** |
| ✅ **[ftooling/fcode](https://github.com/ftooling/fcode)** | Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. | 🟢 Turnkey | — | — | 357 🚀 +40/d | **62** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 974 | **57** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 740 | **54** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 919 | **50** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | Open-source TypeScript runtime (Apache-2.0) for persistent AI agents: Hybrid memory and character files, pre-commit false-premise checks, and multi-agent teams under spend caps. | 🔴 Involved | — | — | 700 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | Comp AI CRM is an open source, CRM designed for AI agents. Under Authorised redirect URIs, add http://localhost:3001/api/auth/callback/google. | 🔴 Involved | — | — | 12.5k | **48** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 483 | **48** |

**Also does this:** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [PopostAI/popost](https://github.com/PopostAI/popost), [future-agi/future-agi](https://github.com/future-agi/future-agi), [future-agi/omega](https://github.com/future-agi/omega), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) *(+24 more)*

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

- Stars: **164,350** (+238.8/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-27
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

- Stars: **84,271** (+154.0/day over 5d)
- Health score: **93/100**
- Documentation score: **73/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-26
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

- Stars: **14,494** (+273.6/day over 5d)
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

- Stars: **6,905** (+335.0/day over 5d)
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

- Stars: **14,275** (+122.0/day over 5d)
- Health score: **81/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

</details>

## Desktop UI

*GUI / desktop app*

Terminal-only tools shut out people who do not live in a shell.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 236.7k 🚀 +301/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 14.8k 🚀 +138/d | **87** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | The IDE you know, rebuilt in Rust. | 🟢 Turnkey · OOTB | ✅ | — | 17.3k 🚀 +262/d | **85** |
| 🔹 **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.7k 🚀 +20/d | **61** |
| 🔹 **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MR Office is an AI office suite for real files: Word, Excel, PowerPoint and PDF, on the web and in a free desktop app, with an AI beside every document and live co-editing. | 🟢 Easy | — | ✅ | 4.5k 🚀 +20/d | **60** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 531 | **56** |
| 🔹 **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Run Claude Code, Codex, Kimi, OpenCode, Hermes and 22 other coding agents from each other from MCP. | 🟢 Easy | — | — | 415 | **55** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 868 | **52** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [stablyai/orca](https://github.com/stablyai/orca), [openai/codex](https://github.com/openai/codex), [lymvista/DeskDive](https://github.com/lymvista/DeskDive), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar), [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler), [nexu-io/opengame](https://github.com/nexu-io/opengame), [openfilm/openfilm](https://github.com/openfilm/openfilm) *(+28 more)*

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

- Stars: **236,738** (+300.8/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-27
- Works with: OpenCode
- *Why it is seeded: Open-source terminal agent with broad provider support.*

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

- Stars: **14,840** (+138.0/day over 5d)
- Health score: **87/100**
- Documentation score: **65/100**
- License: MIT
- Language: Python
- Last push: 2026-12-27
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot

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

- Stars: **17,296** (~262.1/day lifetime average)
- Health score: **85/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-27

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

- Stars: **8,709** (+20.0/day over 5d)
- Health score: **61/100**
- Documentation score: **64/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-16
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [XinaTian/MROffice](https://github.com/XinaTian/MROffice)

> MR Office is an AI office suite for real files: Word, Excel, PowerPoint and PDF, on the web and in a free desktop app, with an AI beside every document and live co-editing.

**Core problems it solves**

- **Memory & context** — *pace — ask about your files, notes and canvas and get answers that cite their sources; it drafts new documents, sheets and decks, and builds a small…*
- **MCP support** — *preadsheets, presentations, PDF and code in the browser, and an AI that edits real Word, Excel and PowerPoint files with you.*
- **Self-hostable** — *th 2.1 authorization server (PKCE, client ID metadata documents, dynamic registration): your app can sign people in with their MR Office account and…*
- **GUI / desktop app** — *ository publishes the source code of its editors: the same editors MR Office runs, which you can build, run and embed on your own.*
- **Cross-agent support** — *Mentions Codex, Copilot, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 36/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `npm install`
- Platforms mentioned: Linux, Web
- Easy. install via npx one-liner; needs npm install/build; configure config file, OAuth login flow; GUI application

**Facts**

- Stars: **4,527** (+20.0/day over 6d)
- Health score: **60/100**
- Documentation score: **44/100**
- License: AGPL-3.0
- Language: TypeScript
- Last push: 2026-12-23
- Works with: Codex, Cursor, Copilot

</details>

## Failover

*Automatic failover*

When one account or provider dies, work should continue on the next one instead of stopping.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 11.9k 🚀 +692/d | **86** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 9.1k 🚀 +53/d | **74** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Each hook is approved. Codex stores each approval as a trusted_hash under [hooks.state]. Approving them in an interactive codex session is expected to write these (inferred: the #345 check… Subagents get sharper context… | 🟡 Some setup | — | — | 5.6k | **60** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.5k 🚀 +27/d | **55** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 570 | **49** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |
| 👀 **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Three skills and two hooks that save, search, and restore your conversation context, so you can pick up exactly where you left off. | 🔴 Involved | — | — | 533 | **39** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [microsoft/FreeHand](https://github.com/microsoft/FreeHand), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [cloveric/tarobird](https://github.com/cloveric/tarobird), [nejib1/Free-LLM](https://github.com/nejib1/Free-LLM), [data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development), [1llu50ry/Decompile](https://github.com/1llu50ry/Decompile), [routatic/proxy](https://github.com/routatic/proxy) *(+5 more)*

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

- Stars: **11,926** (+692.2/day over 5d)
- Health score: **86/100**
- Documentation score: **45/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-27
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

- Stars: **9,085** (+52.8/day over 5d)
- Health score: **74/100**
- Documentation score: **75/100**
- License: MIT
- Language: Python
- Last push: 2026-12-02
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

- Stars: **5,635** (+3.8/day over 5d)
- Health score: **60/100**
- Documentation score: **81/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Copilot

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

- Stars: **5,504** (+27.2/day over 5d)
- Health score: **55/100**
- Documentation score: **25/100**
- License: MIT
- Language: Python
- Last push: 2026-12-14
- Works with: Claude Code, Codex

#### [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)

> One proxy.

**Core problems it solves**

- **Quota & usage management**
- **Automatic failover** — *cation providing universal /v1/chat/completions (OpenAI) and /v1/messages (Anthropic) endpoints*
- **Model / provider routing** — *LiteLLM-supported provider once.*
- **API gateway / proxy**
- **Quota sharing / splitting**
- **Usage analytics**
- **Skills & plugins**
- **Security & isolation**

**Getting it running**

- Setup: 🔴 **Involved** (friction 66/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run -d \`
- Platforms mentioned: macOS, Windows, Linux, Web
- Involved setup. install via pip install, native installer / package; needs docker compose up, docker run; configure environment variables, API key configuration; no-code positioning

**Facts**

- Stars: **570** (+0.6/day over 5d)
- Health score: **49/100**
- Documentation score: **70/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-02
- Works with: Claude Code, Gemini CLI, OpenCode, Cursor

</details>

## Security

*Security & isolation*

Agents run arbitrary code and hold credentials; blast radius must be contained.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **52** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | Open AI agents and connect your client. The runner opens an outbound TLS WebSocket and exposes no inbound listener. | 🟢 Easy | — | — | 470 | **52** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 499 | **47** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | Tag local AI agents into Slack threads, with local execution, visible progress, approvals, audit trails, and pluggable agent runtimes. | 🟡 Some setup | — | — | 449 | **41** |

**Also does this:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [getpaseo/paseo](https://github.com/getpaseo/paseo), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain), [slopus/happy](https://github.com/slopus/happy), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [Nexting-ai/nexting](https://github.com/Nexting-ai/nexting) *(+2 more)*

<details>
<summary><b>Why these tools — 4 detailed breakdowns</b></summary>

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

- Stars: **2,994** (+0.0/day over 8d)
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
- Last push: 2026-12-26
- Works with: Codex, Cursor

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

#### [linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)

> Tag local AI agents into Slack threads, with local execution, visible progress, approvals, audit trails, and pluggable agent runtimes.

**Core problems it solves**

- **Agent runtime** — *ead replies, DMs, slash commands, and approvals.*
- **MCP support** — *hooting.md - common issues*
- **Security & isolation** — *ned, scoped, sourced, and reused by every configured runtime.*
- **Cross-agent support** — *Mentions Claude Code, Codex, OpenCode*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 45/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm install`
- Platforms mentioned: Web
- Some setup. needs npm install/build; configure environment variables

**Facts**

- Stars: **449** (~2.5/day lifetime average)
- Health score: **41/100**
- Documentation score: **53/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-07-10
- Works with: Claude Code, Codex, OpenCode

</details>

## Providers

*Multi-provider aggregation*

Many subscriptions and API keys are scattered; you want one endpoint for all of them.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.8k 🚀 +9/d | **58** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation. | 🟢 Easy | — | — | 984 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams. | 🟡 Some setup | — | — | 593 | **40** |

**Also does this:** [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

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

- Stars: **4,835** (+9.4/day over 5d)
- Health score: **58/100**
- Documentation score: **65/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-27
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

- Stars: **593** (+0.4/day over 5d)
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
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Desktop UI, Gateways |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Sessions | Gateways, Parallelism |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Billing | Failover, Sessions |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Gateways | Billing, Parallelism |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Mobile | Isolation & Parallelism, Sessions |
| **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Memory & Sessions | Billing, Parallelism |
| **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Desktop UI | Memory & Sessions |
| **[openai/codex](https://github.com/openai/codex)** | Billing | Desktop UI |
| **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | Parallelism | Desktop UI |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Gateways | Isolation & Parallelism, Sessions |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Security, Sessions |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Sessions | Billing, Memory & Sessions |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Failover, Gateways |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Desktop UI, Security |
| **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | Desktop UI | Failover |
| **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Gateways | Billing, Failover |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Mobile | Billing, Gateways |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Billing, Failover |
| **[PopostAI/popost](https://github.com/PopostAI/popost)** | Failover | Billing |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Gateways | Billing, Parallelism |
| **[future-agi/omega](https://github.com/future-agi/omega)** | Gateways | Billing, Parallelism |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Parallelism | Desktop UI, Memory & Sessions |
| **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Gateways | Billing, Desktop UI |
| **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | Parallelism | Desktop UI |
| **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | Billing | Memory & Sessions |
| **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Billing | Billing, Isolation & Parallelism |
| **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Billing | Memory & Sessions |
| **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Parallelism | Desktop UI, Memory & Sessions |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Memory & Sessions, Security |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Gateways | Desktop UI, Memory & Sessions |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Gateways, Sessions |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Desktop UI, Parallelism |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Billing, Gateways |
| **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | Parallelism | Desktop UI, Memory & Sessions |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Desktop UI, Security |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Parallelism | Desktop UI, Memory & Sessions |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Billing, Isolation & Parallelism |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Failover |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Desktop UI, Parallelism |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Gateways, Security |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | Sessions | Memory & Sessions, Parallelism |
| **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | Mobile | Billing, Sessions |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Billing | Isolation & Parallelism, Sessions |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | Mobile | Parallelism |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Isolation & Parallelism | Memory & Sessions, Sessions |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Mobile | Isolation & Parallelism, Security |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Sessions | Billing, Gateways |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Gateways | Security, Sessions |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Parallelism | Desktop UI, Sessions |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | Gateways | Billing, Memory & Sessions |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Billing, Gateways |
| **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | Billing | Billing, Parallelism |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Desktop UI, Security |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Memory & Sessions, Security |
| **[slopus/happy](https://github.com/slopus/happy)** | Mobile | Desktop UI, Security |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Security, Sessions |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Failover, Isolation & Parallelism |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | Mobile | Failover, Memory & Sessions |
| **[ftooling/fcode](https://github.com/ftooling/fcode)** | Billing | Isolation & Parallelism, Sessions |
| **[generalaction/emdash](https://github.com/generalaction/emdash)** | Isolation & Parallelism | Desktop UI, Parallelism |
| **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Parallelism | Desktop UI |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Billing, Failover |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Mobile | Isolation & Parallelism, Memory & Sessions |
| **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | Desktop UI | Sessions |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Failover | Memory & Sessions, Sessions |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Gateways | Desktop UI, Parallelism |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Sessions | Desktop UI |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Providers | Billing, Sessions |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation & Parallelism | Memory & Sessions, Sessions |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Parallelism | Memory & Sessions, Sessions |
| **[flyhero/antumi](https://github.com/flyhero/antumi)** | Billing | Isolation & Parallelism |
| **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | Memory & Sessions | Desktop UI, Failover |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Desktop UI, Parallelism |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Isolation & Parallelism | Mobile, Parallelism |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | Sessions | Failover, Memory & Sessions |
| **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Isolation & Parallelism | Billing |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Isolation & Parallelism | Billing, Parallelism |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | Gateways | Isolation & Parallelism, Sessions |
| **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | Desktop UI | Isolation & Parallelism, Memory & Sessions |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | Isolation & Parallelism | Desktop UI, Memory & Sessions |
| **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | Mobile | Billing, Isolation & Parallelism |
| **[golutra/golutra](https://github.com/golutra/golutra)** | Isolation & Parallelism | Mobile, Sessions |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | Parallelism | Memory & Sessions |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Billing, Security |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Sessions | Desktop UI, Memory & Sessions |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Isolation & Parallelism | Desktop UI, Parallelism |
| **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | Memory & Sessions | Isolation & Parallelism |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | Isolation & Parallelism | Memory & Sessions |
| **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | Desktop UI | Parallelism, Sessions |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | Sessions | Desktop UI, Memory & Sessions |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Desktop UI, Parallelism |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Billing, Gateways |
| **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Memory & Sessions | Isolation & Parallelism, Sessions |
| **[routatic/proxy](https://github.com/routatic/proxy)** | Providers | Failover |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Billing, Parallelism |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Sessions | Isolation & Parallelism, Memory & Sessions |
| **[oracle/mcp](https://github.com/oracle/mcp)** | Sessions | Memory & Sessions, Parallelism |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Isolation & Parallelism | Billing, Sessions |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Sessions | Gateways, Parallelism |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Gateways | Desktop UI, Parallelism |
| **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | Billing | Memory & Sessions |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Isolation & Parallelism | Billing, Security |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Gateways | Billing, Sessions |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Mobile, Sessions |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Sessions | Failover, Security |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Isolation & Parallelism | Desktop UI, Sessions |
| **[mco-org/mco](https://github.com/mco-org/mco)** | Parallelism | Memory & Sessions |
| **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | Gateways | Isolation & Parallelism |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Sessions | Desktop UI, Memory & Sessions |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Billing, Sessions |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Isolation & Parallelism, Parallelism |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Billing, Failover |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Billing | Gateways, Providers |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | Sessions | Failover |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Billing, Gateways |
| **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | Isolation & Parallelism | Failover |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | Mobile | Desktop UI, Parallelism |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Failover | Billing, Gateways |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | Billing | Billing, Gateways |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Isolation & Parallelism, Sessions |
| **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Isolation & Parallelism | Sessions |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | Sessions | Memory & Sessions |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Security | Billing, Gateways |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Sessions | Desktop UI, Parallelism |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Billing |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Gateways | Billing, Parallelism |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | Parallelism | Failover, Memory & Sessions |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Sessions | Isolation & Parallelism, Parallelism |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Parallelism | Memory & Sessions |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Memory & Sessions |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Failover | Sessions |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Gateways | Isolation & Parallelism, Memory & Sessions |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.32x the stars (52,684 vs 164,350) |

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
| **[AVIDS2/memorix](https://github.com/avids2/memorix)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.30x the stars (69,397 vs 1,016) | 🤖 auto (high) |
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 23.15x the stars (7,454 vs 322) | 🤖 auto (high) |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.53x the stars (330,025 vs 16,896) | 🤖 auto (high) |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 8.37x the stars (22,817 vs 2,725) | 🤖 auto (high) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 91.73x the stars (35,042 vs 382) | 🤖 auto (high) |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 242.39x the stars (113,682 vs 469) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 22.77x the stars (22,817 vs 1,002) | 🤖 auto (high) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 12.85x the stars (31,142 vs 2,423) | 🤖 auto (high) |
| **[Pimzino/spec-workflow-mcp](https://github.com/pimzino/spec-workflow-mcp)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 76.68x the stars (330,025 vs 4,304) | 🤖 auto (high) |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 72.00x the stars (55,297 vs 768) | 🤖 auto (high) |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.26x the stars (69,397 vs 3,426) | 🤖 auto (high) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 151.91x the stars (55,297 vs 364) | 🤖 auto (high) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 14.15x the stars (55,297 vs 3,909) | 🤖 auto (high) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 254.06x the stars (330,025 vs 1,299) | 🤖 auto (high) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 144.38x the stars (55,297 vs 383) | 🤖 auto (high) |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 30.80x the stars (31,142 vs 1,011) | 🤖 auto (high) |
| **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 19.19x the stars (31,142 vs 1,623) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 54.32x the stars (29,008 vs 534) | 🤖 auto (high) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 62.91x the stars (31,142 vs 495) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 167.57x the stars (55,297 vs 330) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 164.41x the stars (96,840 vs 589) | 🤖 auto (high) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 519.72x the stars (330,025 vs 635) | 🤖 auto (high) |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 9.05x the stars (96,840 vs 10,697) | 🤖 auto (high) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 22.91x the stars (29,008 vs 1,266) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 187.20x the stars (330,025 vs 1,763) | 🤖 auto (high) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 409.46x the stars (330,025 vs 806) | 🤖 auto (high) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 38.80x the stars (22,817 vs 588) | 🤖 auto (high) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 34.26x the stars (31,142 vs 909) | 🤖 auto (high) |
| **[openJiuwen-ai/agent-memory](https://github.com/openjiuwen-ai/agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 85.55x the stars (31,142 vs 364) | 🤖 auto (high) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 3.08x the stars (1,816 vs 590) | 🤖 auto (high) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 87.40x the stars (69,397 vs 794) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[callstack/agent-device](https://github.com/callstack/agent-device)** | 11.77x the stars (5,907 vs 502) | 🤖 auto (high) |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 60.24x the stars (31,142 vs 517) | 🤖 auto (high) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 99.81x the stars (55,297 vs 554) | 🤖 auto (high) |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | **[milind-soni/OpenMausBot](https://github.com/milind-soni/openmausbot)** | 23.89x the stars (33,399 vs 1,398) | 🤖 auto (high) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 9.99x the stars (31,142 vs 3,116) | 🤖 auto (high) |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.98x the stars (22,817 vs 7,653) | 🤖 auto (high) |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 21.10x the stars (35,042 vs 1,661) | 🤖 auto (high) |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/amap-ml/longhorizon-harness)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 49.81x the stars (96,840 vs 1,944) | 🤖 auto (medium) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 277.48x the stars (96,840 vs 349) | 🤖 auto (medium) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 14.53x the stars (8,701 vs 599) | 🤖 auto (medium) |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 72.76x the stars (55,297 vs 760) | 🤖 auto (medium) |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/ryze-ai-adgent/open-seo-mcp-claude-skills)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 5.27x the stars (69,397 vs 13,178) | 🤖 auto (medium) |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 90.06x the stars (55,297 vs 614) | 🤖 auto (medium) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 6.03x the stars (55,297 vs 9,176) | 🤖 auto (medium) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 4.63x the stars (55,297 vs 11,939) | 🤖 auto (medium) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 52.56x the stars (55,297 vs 1,052) | 🤖 auto (medium) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 11.30x the stars (55,297 vs 4,894) | 🤖 auto (medium) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 22.80x the stars (55,297 vs 2,425) | 🤖 auto (medium) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.47x the stars (2,820 vs 1,142) | 🤖 auto (high) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.23x the stars (8,701 vs 430) | 🤖 auto (medium) |
| **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.45x the stars (22,817 vs 9,305) | 🤖 auto (high) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.40x the stars (780 vs 325) | 🤖 auto (high) |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 24.33x the stars (31,142 vs 1,280) | 🤖 auto (medium) |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 13.08x the stars (29,008 vs 2,218) | 🤖 auto (medium) |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 2.48x the stars (96,840 vs 39,096) | 🤖 auto (medium) |
| **[0xK3vin/MegaMemory](https://github.com/0xk3vin/megamemory)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 9.05x the stars (8,701 vs 961) | 🤖 auto (medium) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 4.99x the stars (44,944 vs 9,015) | 🤖 auto (medium) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.91x the stars (55,297 vs 29,007) | 🤖 auto (high) |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 3.63x the stars (330,025 vs 90,916) | 🤖 auto (medium) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.66x the stars (33,712 vs 7,229) | 🤖 auto (medium) |
| **[google/artemis](https://github.com/google/artemis)** | **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 9.00x the stars (178,307 vs 19,809) | 🤖 auto (high) |
| **[QuantumNous/new-api](https://github.com/quantumnous/new-api)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 1.78x the stars (96,840 vs 54,269) | 🤖 auto (high) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.13x the stars (1,144 vs 537) | 🤖 auto (medium) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 13.29x the stars (35,042 vs 2,636) | 🤖 auto (high) |
| **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 3.58x the stars (31,142 vs 8,701) | 🤖 auto (medium) |
| **[wshobson/agents](https://github.com/wshobson/agents)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.25x the stars (55,297 vs 44,154) | 🤖 auto (medium) |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/seo-promt-master)** | **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | 1.48x the stars (909 vs 616) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | gateways | 90.9k | 🔻 Superseded | 3.63x the stars (330,025 vs 90,916) |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | gateways | 54.3k | 🔻 Superseded | 1.78x the stars (96,840 vs 54,269) |
| **[wshobson/agents](https://github.com/wshobson/agents)** | memory-sessions | 44.2k | 🔻 Superseded | 1.25x the stars (55,297 vs 44,154) |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | gateways | 39.1k | 🔻 Superseded | 2.48x the stars (96,840 vs 39,096) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | memory-sessions | 29k | 🔻 Superseded | 1.91x the stars (55,297 vs 29,007) |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 19.8k | 🔻 Superseded | 9.00x the stars (178,307 vs 19,809) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 16.9k | 🔻 Superseded | 19.53x the stars (330,025 vs 16,896) |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | sessions | 13.2k | 🔻 Superseded | 5.27x the stars (69,397 vs 13,178) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | memory-sessions | 11.9k | 🔻 Superseded | 4.63x the stars (55,297 vs 11,939) |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | gateways | 10.7k | 🔻 Superseded | 9.05x the stars (96,840 vs 10,697) |
| **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | billing | 9.3k | 🔻 Superseded | 2.45x the stars (22,817 vs 9,305) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | memory-sessions | 9.2k | 🔻 Superseded | 6.03x the stars (55,297 vs 9,176) |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 9k | 🔻 Superseded | 4.99x the stars (44,944 vs 9,015) |
| **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | sessions | 8.7k | 🔻 Superseded | 3.58x the stars (31,142 vs 8,701) |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.7k | 🔻 Superseded | 2.98x the stars (22,817 vs 7,653) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.2k | 🔻 Superseded | 4.66x the stars (33,712 vs 7,229) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | memory-sessions | 4.9k | 🔻 Superseded | 11.30x the stars (55,297 vs 4,894) |
| **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | gateways | 4.3k | 🔻 Superseded | 76.68x the stars (330,025 vs 4,304) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | memory-sessions | 3.9k | 🔻 Superseded | 14.15x the stars (55,297 vs 3,909) |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | sessions | 3.4k | 🔻 Superseded | 20.26x the stars (69,397 vs 3,426) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | sessions | 3.1k | 🔻 Superseded | 9.99x the stars (31,142 vs 3,116) |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 Superseded | 8.37x the stars (22,817 vs 2,725) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | isolation-parallelism | 2.6k | 🔻 Superseded | 13.29x the stars (35,042 vs 2,636) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | memory-sessions | 2.4k | 🔻 Superseded | 22.80x the stars (55,297 vs 2,425) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | sessions | 2.4k | 🔻 Superseded | 12.85x the stars (31,142 vs 2,423) |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.2k | 🔻 Superseded | 13.08x the stars (29,008 vs 2,218) |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | gateways | 1.9k | 🔻 Superseded | 49.81x the stars (96,840 vs 1,944) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 1.8k | 🔻 Superseded | 187.20x the stars (330,025 vs 1,763) |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | isolation-parallelism | 1.7k | 🔻 Superseded | 21.10x the stars (35,042 vs 1,661) |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | sessions | 1.6k | 🔻 Superseded | 19.19x the stars (31,142 vs 1,623) |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | mobile | 1.4k | 🔻 Superseded | 23.89x the stars (33,399 vs 1,398) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | gateways | 1.3k | 🔻 Superseded | 254.06x the stars (330,025 vs 1,299) |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | sessions | 1.3k | 🔻 Superseded | 24.33x the stars (31,142 vs 1,280) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 22.91x the stars (29,008 vs 1,266) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.47x the stars (2,820 vs 1,142) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | memory-sessions | 1.1k | 🔻 Superseded | 52.56x the stars (55,297 vs 1,052) |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | sessions | 1k | 🔻 Superseded | 68.30x the stars (69,397 vs 1,016) |
| **[hex/claude-council](https://github.com/hex/claude-council)** | sessions | 1k | 🔻 Superseded | 30.80x the stars (31,142 vs 1,011) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 Superseded | 22.77x the stars (22,817 vs 1,002) |
| **[0xK3vin/MegaMemory](https://github.com/0xK3vin/MegaMemory)** | sessions | 961 | 🔻 Superseded | 9.05x the stars (8,701 vs 961) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | sessions | 909 | 🔻 Superseded | 34.26x the stars (31,142 vs 909) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | gateways | 806 | 🔻 Superseded | 409.46x the stars (330,025 vs 806) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | sessions | 794 | 🔻 Superseded | 87.40x the stars (69,397 vs 794) |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | memory-sessions | 768 | 🔻 Superseded | 72.00x the stars (55,297 vs 768) |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | memory-sessions | 760 | 🔻 Superseded | 72.76x the stars (55,297 vs 760) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | gateways | 635 | 🔻 Superseded | 519.72x the stars (330,025 vs 635) |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | sessions | 616 | 🔻 Superseded | 1.48x the stars (909 vs 616) |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | memory-sessions | 614 | 🔻 Superseded | 90.06x the stars (55,297 vs 614) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | sessions | 599 | 🔻 Superseded | 14.53x the stars (8,701 vs 599) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | isolation-parallelism | 590 | 🔻 Superseded | 3.08x the stars (1,816 vs 590) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 589 | 🔻 Superseded | 164.41x the stars (96,840 vs 589) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 588 | 🔻 Superseded | 38.80x the stars (22,817 vs 588) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | memory-sessions | 554 | 🔻 Superseded | 99.81x the stars (55,297 vs 554) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | memory-sessions | 537 | 🔻 Superseded | 2.13x the stars (1,144 vs 537) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 534 | 🔻 Superseded | 54.32x the stars (29,008 vs 534) |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | sessions | 517 | 🔻 Superseded | 60.24x the stars (31,142 vs 517) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 502 | 🔻 Superseded | 11.77x the stars (5,907 vs 502) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions | 495 | 🔻 Superseded | 62.91x the stars (31,142 vs 495) |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | sessions | 469 | 🔻 Superseded | 242.39x the stars (113,682 vs 469) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | sessions | 430 | 🔻 Superseded | 20.23x the stars (8,701 vs 430) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | memory-sessions | 383 | 🔻 Superseded | 144.38x the stars (55,297 vs 383) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 382 | 🔻 Superseded | 91.73x the stars (35,042 vs 382) |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | sessions | 364 | 🔻 Superseded | 85.55x the stars (31,142 vs 364) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | memory-sessions | 364 | 🔻 Superseded | 151.91x the stars (55,297 vs 364) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | gateways | 349 | 🔻 Superseded | 277.48x the stars (96,840 vs 349) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | memory-sessions | 330 | 🔻 Superseded | 167.57x the stars (55,297 vs 330) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | isolation-parallelism | 325 | 🔻 Superseded | 2.40x the stars (780 vs 325) |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 Superseded | 23.15x the stars (7,454 vs 322) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2026-12-27 11:12 UTC. 200 live tools · 132 candidates rejected by the quality gates.</sub>
