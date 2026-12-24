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

**212 tools** across **12 categories** · **58 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2026-12-24 11:31 UTC**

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

- [Memory & Sessions](#memory-sessions) — 38 tools
- [Parallelism](#parallelism) — 24 tools
- [Self-hosting & Gateways](#self-hosting-gateways) — 21 tools
- [Mobile](#mobile) — 29 tools
- [Billing](#billing) — 21 tools
- [Isolation & Parallelism](#isolation-parallelism) — 21 tools
- [Desktop UI](#desktop-ui) — 20 tools
- [Billing](#billing) — 13 tools
- [Parallelism](#parallelism) — 9 tools
- [Failover](#failover) — 7 tools
- [Security](#security) — 5 tools
- [Providers](#providers) — 4 tools
- [Cross-listed tools](#cross-listed-tools) — tools that span several categories
- [Challengers](#-challengers) — newer tools that may overtake an incumbent
- [The Graveyard](#-the-graveyard) — retired tools and why
- [Contributing](#contributing)

---

## Memory & Sessions

*Memory & context*

Every new session starts from zero and forgets your project's conventions.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | A compact pure-Rust headless 3D polyhedral modeling engine built for AI agents — native CLI, ~2.96 MB WASM, and 4-tool MCP server. | 🟢 Easy | — | — | 37.2k 🚀 +913/d | **88** |
| 🏆 **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** | Latency, Token-Quota & Tool-Call Accelerator Plugin for Google Antigravity Outlines + piggybacked slices: Supports the same 15-format outlines (with breadth-first water-filling per file) plus optional tiny [startLine, e… | 🟢 Easy | — | ✅ | 6.3k 🚀 +179/d | **86** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.5k 🚀 +42/d | **73** |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Understand your repository, from source code to the systems around it. Choose a local model. | 🔴 Involved | — | — | 50.3k 🚀 +35/d | **70** |
| ✅ **[ftooling/fcode](https://github.com/ftooling/fcode)** | Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories. | 🟢 Turnkey | — | — | 354 🚀 +59/d | **66** |
| ✅ **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | v1.6.11 — Retrieval & connector improvements (November 26, 2026): Granola connector, BROAD retrieval off the event loop, local embeddings default to pplx-embed-v1-0.6b, robust text-encoding… v1.6.10 — Reliability & obse… | 🟡 Some setup | — | — | 34.2k 🚀 +15/d | **65** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | Your AI coding agent forgets everything when the session ends. | 🟢 Easy | — | — | 8.7k 🚀 +9/d | **62** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k | **62** |
| 🔹 **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | An agent that closes its session forgets everything it learned in it. | 🟡 Some setup | — | — | 2.7k 🚀 +24/d | **61** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | one command connects your AI client, and pjm import brings your history over from agentmemory or mem0. | 🟢 Turnkey · OOTB | ✅ | ✅ | 905 | **60** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, and Grok Build from one another. | 🟢 Turnkey | — | ✅ | 336 🚀 +9/d | **59** |
| 🔹 **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP server. | 🔴 Involved | — | — | 3.4k 🚀 +14/d | **58** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Cognition + Obsidian + Git - A self-evolving second brain powered by AI agents, markdown files, and version control. | 🟡 Some setup | — | — | 1.6k | **57** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | the decompile server + CLI (16 platform bundles, SHA-256 verified) and agent registration (setup -i, 42 agents); "BM25 search 'battleye shellcode detection'." → bm25_search ranks 4,230 docs by BM25 relevance | 🟢 Easy | — | — | 673 | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt. | 🟢 Turnkey · OOTB | ✅ | — | 613 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 543 | **57** |
| 🔹 **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 437 🚀 +5/d | **57** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Monitor Claude Code, Cursor, and Codex sessions in real time. Run and resume agents: Launch Claude Code or Codex, stream output, send follow-ups, resume previous work, and reattach to background runs. | 🟢 Easy | — | — | 1.3k | **56** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 664 | **55** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 607 | **55** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 Turnkey | — | — | 399 | **55** |
| 🔹 **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Save a decision in Claude Code. | 🔴 Involved | — | — | 1k | **54** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | Repository containing reference implementations of MCP (Model Context Protocol) servers for managing and interacting with Oracle products. | 🟢 Easy | — | — | 496 | **54** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 441 | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | English · 中文 · 日本語 · Español · فارسی · हिन्दी · العربية Release gate: a release is cut only after the .NET tests, the CLI tests and the Godot 4.3–4.8 editor tests pass. | 🟡 Some setup | — | — | 458 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.5k | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 751 | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 444 | **52** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [future-agi/future-agi](https://github.com/future-agi/future-agi), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [wangzan101/Mika](https://github.com/wangzan101/Mika), [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5) *(+19 more)*

*…and 8 more in [the full index](data/index.json).*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **37,203** (+913.2/day over 5d)
- Health score: **88/100**
- Documentation score: **65/100**
- License: GPL-3.0
- Language: Rust
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Cursor

#### [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)

> Latency, Token-Quota & Tool-Call Accelerator Plugin for Google Antigravity

**Core problems it solves**

- **Automatic failover** — *onents (plugins/*/rules/, MCP servers, hooks, and skills) when spawning /swarm workers, while still loading **workspace GEMINI.md** into every worker…*
- **Multi-agent orchestration** — *ons / 901 turns, plus 104 baseline vs.*
- **MCP support** — *d in Antigravity, confirm agy-fast is enabled, and start a new session to load the SessionStart hook and MCP tools.*
- **Security & isolation** — *thout approval prompts (optional): To auto-approve agy-fast MCP calls and tool permissions without prompting on every step, start the CLI with:*
- **Self-hostable** — *with your manual TCP node or group name):***
- **GUI / desktop app** — ***Clash / Mihomo (GUI YAML Merge Override such as Clash Verge Rev / Mihomo Party — use prepend-rules: so you do NOT overwrite existing subscription r…*
- **Cross-agent support** — *Mentions Claude Code, Codex*

**Getting it running**

- Setup: 🟢 **Easy** (friction 36/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/INK-Q/agy-fast/main/install.sh | sh`
- Platforms mentioned: macOS, Windows, Linux
- Easy. install via curl | sh installer, PowerShell irm | iex installer; needs git clone (build from source), pnpm install/build; configure environment variables, config.json/yaml/toml; GUI application

**Facts**

- Stars: **6,277** (~179.3/day lifetime average)
- Health score: **86/100**
- Documentation score: **78/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex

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

- Stars: **25,474** (+42.4/day over 5d)
- Health score: **73/100**
- Documentation score: **49/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-24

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

- Stars: **50,340** (+34.6/day over 5d)
- Health score: **70/100**
- Documentation score: **76/100**
- License: MIT
- Language: C
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [ftooling/fcode](https://github.com/ftooling/fcode)

> Most coding agents wrap a Node.js or Python loop around shell calls and keep separate UI histories.

**Core problems it solves**

- **Multi-agent orchestration** — *e Gemini, Google Vertex AI (ADC, no API key), OpenRouter, and custom gateways.*
- **Workspace isolation** — *enRouter, and custom gateways.*
- **Model / provider routing** — *ipt (repo read-only, final 2.0.0) VS Code, JetBrains, CLI config.yaml providers Autocomplete + apply; IDE agent mode + CLI Context providers, MCP*
- **Agent runtime**
- **MCP support** — *keep separate UI histories.*
- **GUI / desktop app** — *Node.js or Python loop around shell calls and keep separate UI histories.*
- **Cross-agent support** — *Mentions Aider, Claude Code, Cline, Codex*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 3/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `curl -fsSL https://raw.githubusercontent.com/ftooling/fcode/main/scripts/install.sh | bash`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via Homebrew install, scoop install; configure config.json/yaml/toml, database dependency; GUI application

**Facts**

- Stars: **354** (~59.0/day lifetime average)
- Health score: **66/100**
- Documentation score: **50/100**
- License: AGPL-3.0
- Language: Rust
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Aider, Cline / Roo

</details>

## Parallelism

*Skills & plugins*

The base agent lacks your workflows; you need to extend it.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Agentic Awesome Skills is a library of 3,925+ installable skills for AI coding agents. | 🟢 Easy | — | — | 54.8k 🚀 +608/d | **93** |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Claude Code, Cursor, Codex or any MCP client edits your footage with local FFmpeg, then checks its own output. | 🟢 Turnkey · OOTB | ✅ | — | 18.6k 🚀 +172/d | **92** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. type inserts sample text in a focused search field, text input or textarea. | 🟢 Easy | — | — | 133.1k 🚀 +389/d | **88** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 90k 🚀 +215/d | **85** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | Cinetic v3 is a motion design skill for coding agents. | 🟢 Turnkey · OOTB | ✅ | — | 12k 🚀 +140/d | **84** |
| 🏆 **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 33k 🚀 +222/d | **81** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 7.3k 🚀 +110/d | **81** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 9.9k 🚀 +60/d | **67** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.1k 🚀 +11/d | **67** |
| ✅ **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 8k 🚀 +34/d | **63** |
| 🔹 **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 12.9k 🚀 +58/d | **60** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.7k 🚀 +25/d | **58** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **57** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[nurettincoban/ai-prd-workflow](https://github.com/nurettincoban/ai-prd-workflow)** | The review prompts do not beat a plain agent. todo-cli is a ten-line idea taken to reviewed code and 91 tests by Claude Sonnet 5.5, with nobody answering its questions. | 🟢 Turnkey | — | ✅ | 321 | **53** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | Skills Manager is a modern desktop application designed to solve the fragmentation of AI assistant skills configurations. | 🟢 Turnkey · OOTB | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | A Model Context Protocol (MCP) server that gives AI agents full access to your Trello boards — cards, lists, checklists, attachments, comments, custom fields, and workspaces — with built-in rate limiting, type safety, a… | 🟢 Easy | — | — | 448 | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. | 🟡 Some setup | — | — | 1.3k | **49** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 556 | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | HashiCorp Agent Skills for Terraform and Packer. | 🟢 Easy · OOTB | ✅ | — | 960 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Author: Alireza Rezvani Created: September 16, 2025 Updated: December 17, 2025 (v2.7.0 - Tresor Workflow Framework) Quality: 9.7/10 (Exceptional) Repository: https://github.com/alirezarezvani/claude-code-tresor | 🔴 Involved | — | — | 793 | **48** |
| 🔹 **[lixiaolin94/skills](https://github.com/lixiaolin94/skills)** | A small collection of reusable skills for AI coding agents. Android 12 (API 31) or newer is the build target; the lowest working version has not been tested | 🟢 Turnkey · OOTB | ✅ | — | 774 | **48** |
| 🔹 **[neiii/bridle](https://github.com/neiii/bridle)** | Unified configuration manager for AI coding assistants. Thank you Kai for the help on GitHub Copilot CLI integration | 🟢 Easy | — | — | 444 | **48** |
| 🔹 **[pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent)** | Self-improvement skill for OpenClaw. | 🟢 Easy | — | — | 807 | **45** |

**Also does this:** [anomalyco/opencode](https://github.com/anomalyco/opencode), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [openfilm/openfilm](https://github.com/openfilm/openfilm), [qybaihe/bla](https://github.com/qybaihe/bla), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) *(+42 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

> Agentic Awesome Skills is a library of 3,925+ installable skills for AI coding agents.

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

- Stars: **54,818** (+607.8/day over 5d)
- Health score: **93/100**
- Documentation score: **84/100**
- License: MIT
- Language: Python
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> Claude Code, Cursor, Codex or any MCP client edits your footage with local FFmpeg, then checks its own output.

**Core problems it solves**

- **Automatic failover** — *It falls back to the CPU encoder — reported in the result's hw.fallback/hw.notes — when the GPU encoder is not in the build, and when VideoToolbox or…*
- **Multi-agent orchestration** — *contract and the test suite (tests/testcontract.py,*
- **API gateway / proxy** — *-pass encode and measures it ; --preset copy --repair remuxes a damaged file (timestamps regenerated, corrupt packets dropped) and counts the errors…*
- **Memory & context** — *ly selected material, trim before reframing, adding*
- **Skills & plugins** — *otage/: clips AI-generated with Google Veo (the people and places do not exist) and a few shot on a phone.*
- **Agent runtime** — *Give your coding agent a video editor.*
- **MCP support** — *Give your coding agent a video editor.*
- **Security & isolation** — *ticcodes); tools that draw text name the font face they drew with (fontused; libass draws a glyph that face lacks from another, not named).*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 0/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `npx ffmpeg-skill`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Turnkey. install via npx one-liner, pip install

**Facts**

- Stars: **18,642** (+171.6/day over 5d)
- Health score: **92/100**
- Documentation score: **76/100**
- License: MIT
- Language: Python
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, Cursor

#### [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)

> English · 한국어 · 简体中文 · Français · Deutsch

**Core problems it solves**

- **Skills & plugins** — *andPush.co · Launching what you built? Get it published on news sites ChatGPT and Google cite.*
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

- Stars: **133,101** (+389.2/day over 5d)
- Health score: **88/100**
- Documentation score: **46/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex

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

- Stars: **89,956** (+215.4/day over 5d)
- Health score: **85/100**
- Documentation score: **48/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-17
- Works with: Claude Code, Codex, OpenCode, Copilot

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

- Stars: **12,021** (~139.8/day lifetime average)
- Health score: **84/100**
- Documentation score: **34/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-19
- Works with: Claude Code, Codex

</details>

## Self-hosting & Gateways

*Team collaboration*

Several people must share one agent setup, with roles and boundaries.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 113.4k 🚀 +120/d | **95** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | MCP over HTTP starts disabled. Turn it on with omniroute mcp enable --transport streamable-http or from the dashboard's Endpoints page. One HTTP transport is active at a time: streamable-ht… Provider sign-in. Use Sign i… | 🟢 Easy | — | — | 96k 🚀 +218/d | **94** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 327.7k 🚀 +564/d | **89** |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 2026-10-28 🚀 DeepTutor v1.7.0 is here! Partners and subagents — Consult live agents such as Claude Code, Codex, and Grok CLI, import past conversations, or run persistent Partners with their own memory, resources, and I… | 🟡 Some setup | — | — | 69k 🚀 +158/d | **89** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 19.1k 🚀 +220/d | **86** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Autonomous penetration testing that keeps its receipts. nginx and ARTEX both on the host (binary, ./start.sh): the peer is 127.0.0.1; start ARTEX | 🔴 Involved | — | — | 51.2k 🚀 +963/d | **85** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 4.1k 🚀 +200/d | **85** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Easy | — | — | 5.2k 🚀 +211/d | **84** |
| ✅ **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 5.3k 🚀 +59/d | **73** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | It accepts stateless requests from MCP revision 2026-07-28 (including server/discover) and the initialize handshake from revisions 2025-03-26 to 2025-11-25. Only 2025-03-26 clients can send JSON-RPC batches. | 🟡 Some setup | — | — | 31.1k 🚀 +17/d | **67** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.3k 🚀 +29/d | **67** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | A chat ends with an answer. | 🟡 Some setup | — | — | 10.4k | **64** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k 🚀 +4/d | **60** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | Desktop, browser, network, and long-term memory — always on, even when your laptop is closed. | 🟡 Some setup | — | — | 2.9k | **56** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 414 🚀 +5/d | **54** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 427 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 504 | **52** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 499 | **47** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **45** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 450 | **43** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [topoteretes/cognee](https://github.com/topoteretes/cognee), [decolua/9router](https://github.com/decolua/9router), [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler), [cita-777/metapi](https://github.com/cita-777/metapi), [Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory), [xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite), [yan-labs/yan-skills](https://github.com/yan-labs/yan-skills), [Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy) *(+1 more)*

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

- Stars: **113,360** (+119.6/day over 5d)
- Health score: **95/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo

#### [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)

> Created by Diego Souza

**Core problems it solves**

- **Quota & usage management** — *ons docs/OMNIROUTEPROVIDERFAILOVER.md*
- **Automatic failover** — *s each and where they report docs/architecture/admission-lanes.md*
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

- Stars: **96,026** (+218.2/day over 5d)
- Health score: **94/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-24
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

- Stars: **327,662** (+563.6/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **69,003** (+158.0/day over 5d)
- Health score: **89/100**
- Documentation score: **81/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode, Copilot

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

- Stars: **19,128** (+220.4/day over 5d)
- Health score: **86/100**
- Documentation score: **73/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Mobile

*Voice input*

Typing long prompts on a phone is painful.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Born from a Reddit thread and months of iteration, The Agency is a growing collection of meticulously crafted AI agent personalities. | 🟢 Turnkey | — | — | 177.7k 🚀 +170/d | **98** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 209.6k 🚀 +2849/d | **93** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 124.1k 🚀 +213/d | **89** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 19.1k 🚀 +120/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 74.2k 🚀 +1236/d | **87** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 42.2k 🚀 +2053/d | **87** |
| 🏆 **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | Opensky is a free AI desktop agent for macOS, Windows and Linux. ChatGPT. | 🟢 Easy | — | ✅ | 8k 🚀 +889/d | **87** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.2k 🚀 +81/d | **81** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 15.8k 🚀 +87/d | **80** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Paseo is an open source agentic development environment for desktop, mobile, web, and CLI. | 🟢 Easy | — | ✅ | 28.8k 🚀 +74/d | **78** |
| 🏆 **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.5k 🚀 +61/d | **78** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12.1k 🚀 +69/d | **74** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.4k 🚀 +29/d | **70** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5.1k 🚀 +47/d | **69** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.2k 🚀 +16/d | **68** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +9/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Reuse your subscriptions. Sign in with the Claude, Codex, and Grok | 🟢 Easy · OOTB | ✅ | ✅ | 25.2k 🚀 +13/d | **63** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.7k 🚀 +5/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 15.9k 🚀 +8/d | **63** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7k | **62** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.5k 🚀 +10/d | **62** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 2.8k 🚀 +9/d | **62** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.4k 🚀 +5/d | **61** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Companion clients · You can build the web and iOS clients. Desktop · Verified on macOS. Linux and Windows support is in progress. | 🟡 Some setup | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Remote File Viewer with 5-Minute Ephemeral Cache — Click Markdown links (label, file:///...#L10-L20), inline code paths with line ranges (bridge.ts:160-170), or bare file path mentions in m… In-memory file previews. The… | 🟢 Easy | — | — | 345 | **55** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | An open-source terminal coding agent that connects to xAI’s Grok API — real-time X search, web search, the full Grok model lineup, sub-agents on by default, remote control via Telegram (pair once, drive the agent from y… | 🟢 Easy · OOTB | ✅ | — | 3.5k | **51** |
| 🔹 **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | English · 中文 · Français · Deutsch · Русский · 日本語 · Italiano · Español | 🔴 Involved | — | — | 2.3k | **51** |
| 🔹 **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | Managed sessions keep running when the UI disconnects. Your existing agent subscriptions or API keys. | 🟢 Easy | — | — | 563 | **50** |
| 🔹 **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Sonnet 4.6 as the new standard — SWE-bench 79.6%, only 1.2pp below Opus 4.6. Agent self-watch + escalation (v3.2) — Each agent monitors its own inbox file with inotifywait (zero-polling, instant wake-up). | 🟡 Some setup | — | — | 1.4k | **47** |

**Also does this:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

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

- Stars: **177,724** (+170.2/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-24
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

- Stars: **209,635** (+2849.0/day over 5d)
- Health score: **93/100**
- Documentation score: **56/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Cline / Roo
- *Why it is seeded: Run a fleet of parallel agents, each on your own subscription.*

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

- Stars: **124,066** (+212.6/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)

> LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal.

**Core problems it solves**

- **Model / provider routing** — *ose your models, then start a session with what you want to understand.*
- **API gateway / proxy** — *ose your models, then start a session with what you want to understand.*
- **Billing & metering**
- **Memory & context** — *d of just giving you an explanation, it uses your answers and thinking to decide what you need next.*
- **Skills & plugins** — *es for the theme file format, and desktop builds and releases.*
- **GUI / desktop app** — *tainties, and reactions in your own words.*
- **Voice input** — *let you explain your reasoning, uncertainties, and reactions in your own words.*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 9/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via native installer / package; GUI application

**Facts**

- Stars: **19,078** (+120.4/day over 5d)
- Health score: **88/100**
- Documentation score: **51/100**
- License: AGPL-3.0
- Language: TypeScript
- Last push: 2026-12-23
- Works with: Claude Code

#### [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)

> A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · macOS · Linux ( user guide · architecture ).

**Core problems it solves**

- **Remote control** — *.hap from Releases and sideload (first-device guide · app/ohos/README.md).*
- **Mobile access** — *IPA · HarmonyOS unsigned HAP · Windows x64 installer & zip · macOS dmg (Apple silicon & Intel) · Linux x64 AppImage & tar.gz.*
- **Agent runtime** — *English · 简体中文 · 日本語 · Русский · 한국어 · Español*
- **MCP support** — *teer or queue messages mid-run, flip between the native UI and official Web UI on the same session, render interactive cards and HTML mini-apps, or u…*
- **Security & isolation** — *roid Accessibility / Shizuku, iOS CoreDevice / XCTest, HarmonyOS system actions).*
- **Self-hostable** — *he DSH Go name, logo, and mascots (Deepy and Whale girl) are not covered by AGPL-3.0; please use your own name and assets when shipping modified buil…*
- **GUI / desktop app** — *&emsp; &emsp; Android arm64 APK (in-app updates) · iOS unsigned IPA · HarmonyOS unsigned HAP · Windows x64 installer & zip · macOS dmg (Apple silicon…*
- **Voice input** — *SH or DSHarness Remote anytime.*

**Getting it running**

- Setup: 🟢 **Easy** (friction 31/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Easy. install via native installer / package; needs git clone (build from source); configure API key configuration

**Facts**

- Stars: **74,169** (~1236.2/day lifetime average)
- Health score: **87/100**
- Documentation score: **46/100**
- License: AGPL-3.0
- Language: Dart
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code, Goose

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 163.7k 🚀 +245/d | **94** |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Turnkey | — | ✅ | 51.8k 🚀 +301/d | **92** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 139.9k 🚀 +148/d | **89** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Codex API 服务集成 CLIProxyAPI，Codex Live WebRTC/sideband、Responses WebSocket 状态安全、canonical token accounting v2、Multi-Agent V2 兼容、Grok CLI 账号与 OAuth、Grok apply_patch 协议兼容，以及账号池错误分类与状态恢复边界参考其开源… runtimetarget: "antigravity"… | 🟢 Easy | — | — | 22.6k 🚀 +110/d | **85** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟡 Some setup | — | ✅ | 7.3k 🚀 +86/d | **76** |
| ✅ **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | — | 5.4k 🚀 +59/d | **69** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-4.7 (cheap backup, $0.6/1M) glm/glm-5.1 (Cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.6k 🚀 +18/d | **64** |
| ✅ **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2026-12-22 ➖ UncensoredLabs — no longer free: DeepSeek V4.1 Flash 1017 Fast Abliterated, DeepSeek V4.1 Flash 1017 Abliterated, DeepSeek V4.1 Flash 1017 2026-12-22 ➖ Requesty — no longer free: inclusionAI Ling 3.1 Flash,… | 🟢 Easy | — | — | 1.4k 🚀 +17/d | **62** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | Agent skills that make AI agents genuinely good at building mobile apps — studied against the top-grossing apps, finished to a simulator-verified bar. | 🟢 Easy | — | — | 6.4k 🚀 +41/d | **58** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 额度用完，接着跑。 支持多账号的 Agent 检测到额度耗尽后，可以自动切到有额度的账号。也可以把当前会话移交给其他 Agent。 会话接着聊。 终端里聊到一半的会话，一键接着聊，也可以在「设置 → 会话」导入全部历史会话。 | 🟢 Easy | — | — | 1.4k 🚀 +13/d | **56** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 3k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.4k | **54** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source app for the macOS menu bar and the Windows system tray that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Turnkey | — | ✅ | 537 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 459 🚀 +19/d | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 371 | **53** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | 本地 API：为 Codex 连接提供多账号、调度策略及独立访问密钥，支持模型范围和 Token 上限控制。 模型与配置：按客户端能力选择模型。 | 🟡 Some setup | — | — | 547 | **51** |
| 🔹 **[Makson179/Bello](https://github.com/Makson179/Bello)** | Codex, Claude Code, OpenAI, Anthropic, OpenRouter, in any mix. | 🟢 Easy | — | — | 449 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 326 | **51** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 351 | **50** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 轻量本地运行：macOS/Linux、Python 3.11+，运行时无第三方 Python 依赖；凭据目录 700、文件 600。 官方登录流程：浏览器授权、设备码、API key 输入和 token 续期由本机官方 codex 处理。 | 🔴 Involved | — | — | 983 | **45** |

**Also does this:** [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform), [marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)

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

- Stars: **163,706** (+245.2/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-23
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot
- *Why it is seeded: The incumbent all-in-one provider/account switcher for Claude Code, Codex and friends.*

#### [yetone/magpie](https://github.com/yetone/magpie)

> Claude Code on your ChatGPT Pro.

**Core problems it solves**

- **Multi-account switching** — *count can go through a proxy of its own.*
- **Quota & usage management** — *you-go keys and local models.*
- **Multi-agent orchestration** — ***Sync** Back up to a file, or sync machines over WebDAV (Nutstore, Nextcloud…), S3, or an encrypted GitHub repository backup*
- **Model / provider routing** — *r any agent from one list.*
- **API gateway / proxy** — *ter · Vercel AI Gateway · GMI Cloud · Nebius Token Factory · Synthetic · ai& · Together · Fireworks · Fireworks Nexus · SiliconFlow · NVIDIA NIM · Mo…*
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

- Stars: **51,846** (+301.2/day over 5d)
- Health score: **92/100**
- Documentation score: **64/100**
- License: MIT
- Language: Go
- Last push: 2026-12-24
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

- Stars: **139,866** (+148.2/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-24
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

- Stars: **22,582** (+110.2/day over 5d)
- Health score: **85/100**
- Documentation score: **68/100**
- Language: Rust
- Last push: 2026-12-23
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

- Stars: **7,345** (+85.6/day over 5d)
- Health score: **76/100**
- Documentation score: **58/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

</details>

## Isolation & Parallelism

*Workspace isolation*

Parallel agents overwrite each other's files unless each gets its own checkout.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Easy | — | — | 1.4k 🚀 +61/d | **70** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.1k 🚀 +8/d | **65** |
| ✅ **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **63** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 693 | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **59** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Spec Kitty is an open-source CLI for turning product intent into a repo-native AI coding workflow: | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 346 | **57** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 753 | **56** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | English · 简体中文 · 日本語 | 🟢 Turnkey | — | — | 745 | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | Big plans. Plan size predicts delivery. In an observational sample of 50 wishes, the share merged within 8h fell from 100% (n=9) for the smallest plans to 95% (n=19), 67% (n=12) and 30% (n=… Small, obvious edits. The ru… | 🟢 Turnkey · OOTB | ✅ | — | 352 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | A coding agent needs to know where to look before it can make a change. | 🟢 Turnkey · OOTB | ✅ | — | 519 | **55** |
| 🔹 **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | rstack is @michaelshimeles's agent development stack: seven agent skills, the external stageshow skill, and an AGENTS.md workflow that tells a coding agent how to take a change from a clean branch to a reviewed pull req… | 🟢 Easy | — | — | 1.7k | **54** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | Hand work to Claude Code or OpenAI Codex and pick it up again with the evidence intact. | 🟢 Easy | — | — | 945 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 490 | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **53** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 984 | **47** |
| 🔹 **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | I HAVE TAKEN A SMALL BREAK FROM THIS REPO FOR PERSONAL REASONS BUT I WILL BE BACK WITH SOME UPDATES IN THE NEAR FUTURE THANK YOU FOR YOUR UNDERSTANDING | 🔴 Involved | — | — | 4.3k | **45** |

**Also does this:** [stablyai/orca](https://github.com/stablyai/orca), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [getpaseo/paseo](https://github.com/getpaseo/paseo), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi), [Tencent/LoopForge](https://github.com/Tencent/LoopForge), [leepokai/Codync](https://github.com/leepokai/Codync), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck), [tigicion/dao-code](https://github.com/tigicion/dao-code), [newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [chen9965/shift](https://github.com/chen9965/shift)

> An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace.

**Core problems it solves**

- **Multi-account switching** — *age (DPAPI / Keychain), web mode reads env vars — never plaintext config.*
- **Automatic failover** — *in OS encrypted storage (DPAPI / Keychain), web mode reads env vars — never plaintext config.*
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

- Stars: **1,414** (~61.5/day lifetime average)
- Health score: **70/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, OpenCode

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

- Stars: **13,119** (+7.8/day over 5d)
- Health score: **65/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-24
- Works with: Claude Code, Codex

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

- Stars: **5,008** (+1.2/day over 5d)
- Health score: **63/100**
- Documentation score: **72/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-11-24
- Works with: Claude Code, OpenCode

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

- Stars: **6,403** (+3.6/day over 5d)
- Health score: **61/100**
- Documentation score: **43/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot, Qwen Code

#### [kivio-app/kivio](https://github.com/kivio-app/kivio)

> macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化

**Core problems it solves**

- **Quota & usage management** — *l:generate && npm run protocol:check；模型资料库由 kivio-models 维护。*
- **Mobile access** — *侧栏「任务」同时提供类 n8n 的可视化 自动化 画布（串联触发器、Bot / Agent 节点、HTTP、命令与条件分支）与按日历 / Cron / 文件变更 / 本机 Webhook 向绑定对话投递消息的 定时任务。*
- **Multi-agent orchestration** — *（亦支持无头服务端 kivio up），把 10+ 本地编码 CLI 调度与跨代理派工、纯 Rust 内置 Agent 循环、数字员工（Bots）与 13 平台消息渠道、定时与可视化自动化工作流 收进同一个工作区，并附带可选的 翻译 / 截图 OCR / Lens 视觉问答 桌面辅助工具。*
- **Workspace isolation** — *tch 导入或单独指定第三方供应商与环境变量，仅对 Kivio 拉起的进程生效，不修改本机原有的 ~/.claude、~/.codex 等配置文件。*
- **Multi-provider aggregation** — *「任务」同时提供类 n8n 的可视化 自动化 画布（串联触发器、Bot / Agent 节点、HTTP、命令与条件分支）与按日历 / Cron / 文件变更 / 本机 Webhook 向绑定对话投递消息的 定时任务。*
- **API gateway / proxy** — *段气泡、本地文转图、语音转文字、群聊上下文与 IM 侧远程审批（详见 消息渠道说明）。*
- **Memory & context** — *- 数字员工（Bots）与多平台消息渠道（IM） — 为专项角色创建拥有独立家目录、长期记忆与事项看板的数字员工，并可在「设置 → 消息渠道」一键挂载 13 大免公网 IP 平台（飞书 / 企业微信 / 个人微信 / QQ 官方 & OneBot 个人号 / Telegram / 钉钉 / Dis…*
- **Skills & plugins**

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 17/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Quickest install: `npm install`
- Platforms mentioned: macOS, Windows
- Turnkey. install via native installer / package; needs npm install/build; configure API key configuration; GUI application

**Facts**

- Stars: **693** (+0.0/day over 5d)
- Health score: **60/100**
- Documentation score: **75/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

</details>

## Desktop UI

*Agent runtime*

This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 235.8k 🚀 +294/d | **90** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 160.3k 🚀 +122/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 14.5k 🚀 +196/d | **87** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 32.8k 🚀 +364/d | **85** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Develop ideas with context and review documents with fresh eyes. | 🟡 Some setup | — | — | 28.1k 🚀 +108/d | **81** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 11.2k 🚀 +60/d | **74** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.2k 🚀 +41/d | **71** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Give Fast Anything a command that feels slow. | 🟢 Easy | — | — | 8.2k 🚀 +60/d | **71** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.7k 🚀 +41/d | **70** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.7k 🚀 +34/d | **63** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +5/d | **61** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that sees the active window, asks a realtime model what to do, checks every action against your policy, and hands confirmed… | 🟢 Easy | — | — | 604 🚀 +8/d | **58** |
| 🔹 **[SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode)** | An open-source coding agent built for extensibility. | 🟢 Turnkey | — | ✅ | 345 🚀 +25/d | **57** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.7k 🚀 +24/d | **56** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 530 | **56** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | An open-source call center where a voice model answers inbound calls, transfers them to human agents when needed, and runs outbound campaigns. | 🟡 Some setup | — | — | 1k 🚀 +11/d | **54** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | A coding agent for any model. | 🟢 Turnkey · OOTB | ✅ | — | 368 | **53** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 865 | **52** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 575 | **52** |
| 👀 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | arXiv Review Paper Harness is an agentic harness for writing machine-learning and AI review papers in LaTeX. | 🟢 Easy | — | — | 511 | **41** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [yetone/magpie](https://github.com/yetone/magpie), [openai/codex](https://github.com/openai/codex), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [saadkamal/opensky](https://github.com/saadkamal/opensky), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) *(+38 more)*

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

- Stars: **235,821** (+294.0/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-24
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

- Stars: **160,287** (+121.6/day over 5d)
- Health score: **90/100**
- Documentation score: **36/100**
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code
- *Why it is seeded: The reference agentic coding tool.*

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

- Stars: **14,478** (+195.6/day over 5d)
- Health score: **87/100**
- Documentation score: **65/100**
- License: MIT
- Language: Python
- Last push: 2026-12-24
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

- Stars: **32,772** (+364.2/day over 5d)
- Health score: **85/100**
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

- Stars: **28,144** (+108.4/day over 5d)
- Health score: **81/100**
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
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES · 🇪🇬 العربية | 🟢 Easy | — | ✅ | 13.5k 🚀 +169/d | **88** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 13.9k 🚀 +135/d | **81** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 6k 🚀 +353/d | **81** |
| ✅ **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 7.6k 🚀 +70/d | **75** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 48.1k 🚀 +63/d | **74** |
| ✅ **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | LoopForge is a self-hosted workspace where your team ships software with coding agents. | 🟡 Some setup | — | — | 7.1k 🚀 +30/d | **64** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | A full-stack monorepo template for building SaaS applications with React 19, tRPC, and Cloudflare Workers. | 🔴 Involved | — | — | 23.8k (+5/d) | **57** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 967 | **56** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 737 | **54** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 918 | **50** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | An MCP server that enables AI assistants like Claude to interact with Odoo ERP systems. | 🟡 Some setup | — | — | 424 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | Comp AI CRM is an open source, CRM designed for AI agents. Under Authorised redirect URIs, add http://localhost:3001/api/auth/callback/google. | 🔴 Involved | — | — | 12.5k 🚀 +6/d | **49** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 481 | **48** |

**Also does this:** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [PopostAI/popost](https://github.com/PopostAI/popost), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [future-agi/future-agi](https://github.com/future-agi/future-agi), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [decolua/9router](https://github.com/decolua/9router), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair), [cita-777/metapi](https://github.com/cita-777/metapi) *(+6 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **13,469** (+169.2/day over 5d)
- Health score: **88/100**
- Documentation score: **73/100**
- License: MIT
- Language: Python
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Cursor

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

- Stars: **13,945** (+134.8/day over 5d)
- Health score: **81/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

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

- Stars: **6,005** (~353.2/day lifetime average)
- Health score: **81/100**
- Documentation score: **56/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Cursor, Droid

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

- Stars: **7,584** (+70.2/day over 5d)
- Health score: **75/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Crush, Droid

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

- Stars: **48,068** (+63.0/day over 5d)
- Health score: **74/100**
- Documentation score: **61/100**
- License: LGPL-3.0
- Language: Go
- Last push: 2026-12-24
- Works with: Claude Code, Codex, OpenCode
- *Why it is seeded: Turn upstream AI subscriptions into a metered, rate-limited, billable relay.*

</details>

## Parallelism

*Parallel execution*

Tasks run one at a time and you wait; parallelism cuts wall-clock time.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 275.9k (+532/d) | **93** |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 83.9k 🚀 +190/d | **92** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35k 🚀 +14/d | **66** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | Complete*: MCP Go aims to provide a full implementation of the core MCP specification Simple: Build MCP servers with minimal boilerplate | 🟡 Some setup | — | — | 9.3k | **58** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k 🚀 +4/d | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 710 | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.1k | **54** |
| 🔹 **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | Dockside is a self-hosted platform for teams who want a devcontainer for every branch — isolated, browser-accessible, HTTPS-secured, and ready in seconds, on your own infrastructure. | 🔴 Involved | — | — | 324 | **47** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | Multi-provider AI chat inside Obsidian — Claude, Gemini, Codex, and Antigravity in one sidebar, with per-tab routing, inline diff editing, academic research skills, and MCP support. | 🟡 Some setup | — | — | 481 | **41** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [stablyai/orca](https://github.com/stablyai/orca), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [getpaseo/paseo](https://github.com/getpaseo/paseo), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork), [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth), [automazeio/ccpm](https://github.com/automazeio/ccpm)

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

- Stars: **275,859** (~531.5/day lifetime average)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-24
- Works with: Claude Code, Codex, Cursor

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

- Stars: **83,871** (+190.2/day over 5d)
- Health score: **92/100**
- Documentation score: **73/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-22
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

- Stars: **35,004** (+14.4/day over 5d)
- Health score: **66/100**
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

- Stars: **9,299** (+1.0/day over 5d)
- Health score: **58/100**
- Documentation score: **58/100**
- License: MIT
- Language: Go
- Last push: 2026-12-23

#### [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)

> Languages: 🇬🇧 | 🇩🇪 | 🇨🇳 | 🇸🇦 | 🇹🇷 | 🇳🇱 | 🇫🇷

**Core problems it solves**

- **Automatic failover** — *ed to 8 KiB UTF-8, with at most eight 64-byte tags.*
- **Parallel execution** — *s with a stale WAL index, after verifying a copy of the main database.*
- **Session persistence** — *fall back to adding the bounded draft.*
- **Memory & context**
- **Skills & plugins** — *f thumb: lasting always-on project instructions → AGENTS.md; growing work context → memory; reusable on-demand procedures → Skills.*
- **Agent runtime** — *otherwise the site build fails.*
- **Security & isolation** — *, chmod 600) and migrates existing plaintext shards.*
- **GUI / desktop app** — *r a manual API: OpenAI Chat Completions, OpenAI Responses, Anthropic, MiniMax.*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 54/100)
- Out of the box: no
- Non-programmer friendly: no
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. configure API key configuration, config file

**Facts**

- Stars: **1,973** (+4.4/day over 5d)
- Health score: **55/100**
- Documentation score: **64/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-23
- Works with: OpenCode

</details>

## Failover

*Automatic failover*

When one account or provider dies, work should continue on the next one instead of stopping.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 10.3k 🚀 +980/d | **86** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 8.9k 🚀 +36/d | **71** |
| ✅ **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Bifrost is a high-performance AI gateway that unifies access to 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, and more) through a single OpenAI-compatible API. | 🟡 Some setup | — | — | 10.6k 🚀 +21/d | **63** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.4k 🚀 +45/d | **58** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 570 | **49** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |
| 👀 **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Three skills and two hooks that save, search, and restore your conversation context, so you can pick up exactly where you left off. | 🔴 Involved | — | — | 532 | **39** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [microsoft/FreeHand](https://github.com/microsoft/FreeHand), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), [Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [nejib1/Free-LLM](https://github.com/nejib1/Free-LLM), [aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code), [data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development), [1llu50ry/Decompile](https://github.com/1llu50ry/Decompile) *(+10 more)*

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

- Stars: **10,320** (+980.0/day over 5d)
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

- Stars: **8,916** (+36.2/day over 5d)
- Health score: **71/100**
- Documentation score: **75/100**
- License: MIT
- Language: Python
- Last push: 2026-12-02
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [maximhq/bifrost](https://github.com/maximhq/bifrost)

> Bifrost is a high-performance AI gateway that unifies access to 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, and more) through a single OpenAI-compatible API.

**Core problems it solves**

- **Automatic failover** — *eway that unifies access to 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, and more) through a single OpenAI-compatible API.*
- **Model / provider routing**
- **API gateway / proxy** — *y to build AI applications that never go down*
- **Usage analytics** — *pport - Support for text, images, audio, and streaming, all behind a common interface.*
- **Skills & plugins** — *Caching - Intelligent response caching based on semantic similarity to reduce costs and latency*
- **MCP support** — *s failover between providers and models with zero downtime*
- **GUI / desktop app** — *e Kubernetes paths; it does not restrict the Azure Container Instances endpoint) limits who can connect but encrypts nothing, so it adds to TLS rathe…*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 57/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npx -y @maximhq/bifrost`
- Platforms mentioned: Linux, Web
- Some setup. install via npx one-liner; needs docker run, git clone (build from source); configure environment variables, API key configuration; one-click setup

**Facts**

- Stars: **10,647** (+20.6/day over 5d)
- Health score: **63/100**
- Documentation score: **72/100**
- License: Apache-2.0
- Language: Go
- Last push: 2026-12-24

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

- Stars: **5,405** (+44.8/day over 5d)
- Health score: **58/100**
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
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepseek-ai/dsh"] 更新为 ^0.3.0-rc.2；真实 Agent 后台 ig5_open 保持原生 live-Agent 归属，浏览器工作台（isWorkbenchUi）无模型 turn 改为 IG5 本地作业表跟踪；… DeepSeek Harness 版本兼容 — 声明范围… | 🟢 Turnkey | — | — | 5.3k 🚀 +39/d | **70** |
| ✅ **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | These SEO skills work with matching Search Console exports without Ryze. | 🟡 Some setup | — | — | 13.1k 🚀 +73/d | **69** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **52** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | Open AI agents and connect your client. The runner opens an outbound TLS WebSocket and exposes no inbound listener. | 🟢 Easy | — | — | 470 | **52** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | Tag local AI agents into Slack threads, with local execution, visible progress, approvals, audit trails, and pluggable agent runtimes. | 🟡 Some setup | — | — | 449 | **41** |

**Also does this:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [wangzan101/Mika](https://github.com/wangzan101/Mika), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain), [slopus/happy](https://github.com/slopus/happy), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [simplexai-labs/linger](https://github.com/simplexai-labs/linger), [leepokai/Codync](https://github.com/leepokai/Codync), [Nexting-ai/nexting](https://github.com/Nexting-ai/nexting) *(+5 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **5,335** (+38.6/day over 5d)
- Health score: **70/100**
- Documentation score: **67/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Cursor, Cline / Roo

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

- Stars: **13,127** (+73.0/day over 5d)
- Health score: **69/100**
- Documentation score: **42/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-03
- Works with: Claude Code, Cursor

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

- Stars: **2,994** (+0.0/day over 5d)
- Health score: **52/100**
- Documentation score: **31/100**
- Language: JavaScript
- Last push: 2026-12-24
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

- Stars: **470** (+0.2/day over 5d)
- Health score: **52/100**
- Documentation score: **53/100**
- License: NOASSERTION
- Language: Elixir
- Last push: 2026-12-24
- Works with: Codex, Cursor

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
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.8k 🚀 +21/d | **60** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation. | 🟢 Easy | — | — | 983 | **55** |
| 🔹 **[erickochen/purple](https://github.com/erickochen/purple)** | purple is a free, open-source terminal SSH manager and SSH config editor in Rust for macOS and Linux that keeps ~/.ssh/config in sync with 18 cloud providers, monitors live SSH tunnels and manages Docker and Podman cont… | 🟢 Easy | — | ✅ | 826 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams. | 🟡 Some setup | — | — | 593 | **40** |

**Also does this:** [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite), [alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)

<details>
<summary><b>Why these tools — 4 detailed breakdowns</b></summary>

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

- Stars: **4,809** (+20.6/day over 5d)
- Health score: **60/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-24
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

- Stars: **983** (+0.0/day over 26d)
- Health score: **55/100**
- Documentation score: **65/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-18
- Works with: Claude Code, OpenCode

#### [erickochen/purple](https://github.com/erickochen/purple)

> purple is a free, open-source terminal SSH manager and SSH config editor in Rust for macOS and Linux that keeps ~/.ssh/config in sync with 18 cloud providers, monitors live SSH tunnels and manages Docker and Podman containers fleet-wide.

**Core problems it solves**

- **Multi-account switching** — *oment they boot, IPs follow instances as they move and decommissioned hosts gray out instead of lingering.*
- **Multi-provider aggregation** — *ommand on ten hosts? Write a loop or boot up Ansible for a one-liner.*
- **MCP support** — *Everything else you do over SSH lives in the same terminal: fuzzy search across hundreds of hosts, visual file transfer, multi-host SSH key push, sho…*
- **Security & isolation**
- **GUI / desktop app**
- **Cross-agent support** — *Mentions Claude Code, Cursor*

**Getting it running**

- Setup: 🟢 **Easy** (friction 23/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `curl -fsSL getpurple.sh | sh`
- Platforms mentioned: macOS, Linux, Web
- Easy. install via Homebrew install, cargo install; needs git clone (build from source), cargo build; configure sign-in required, API token/secret; one-click setup

**Facts**

- Stars: **826** (+1.6/day over 5d)
- Health score: **54/100**
- Documentation score: **46/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-22
- Works with: Claude Code, Cursor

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

- Stars: **593** (+0.2/day over 5d)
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
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Parallelism, Self-hosting & Gateways |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Self-hosting & Gateways | Desktop UI, Memory & Sessions |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Billing | Failover, Memory & Sessions |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Self-hosting & Gateways | Billing, Desktop UI |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Isolation & Parallelism, Parallelism |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Parallelism | Memory & Sessions, Mobile |
| **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Parallelism | Billing, Desktop UI |
| **[yetone/magpie](https://github.com/yetone/magpie)** | Billing | Desktop UI |
| **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Parallelism | Memory & Sessions, Security |
| **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Desktop UI | Parallelism |
| **[openai/codex](https://github.com/openai/codex)** | Billing | Desktop UI |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Self-hosting & Gateways | Memory & Sessions, Parallelism |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Memory & Sessions, Parallelism |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Self-hosting & Gateways | Memory & Sessions, Parallelism |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Desktop UI, Failover |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Desktop UI, Security |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Desktop UI, Self-hosting & Gateways |
| **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | Desktop UI | Failover |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | Mobile | Desktop UI |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Self-hosting & Gateways | Mobile, Parallelism |
| **[PopostAI/popost](https://github.com/PopostAI/popost)** | Failover | Billing |
| **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Self-hosting & Gateways | Billing, Failover |
| **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | Parallelism | Desktop UI |
| **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Billing | Billing, Isolation & Parallelism |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Self-hosting & Gateways | Billing, Memory & Sessions |
| **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Self-hosting & Gateways | Desktop UI |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Memory & Sessions, Self-hosting & Gateways |
| **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Desktop UI | Parallelism |
| **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Billing | Parallelism |
| **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | Billing | Parallelism |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Billing, Desktop UI |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Isolation & Parallelism, Parallelism |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Isolation & Parallelism, Parallelism |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Desktop UI, Isolation & Parallelism |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Desktop UI |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Billing, Failover |
| **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | Mobile | Memory & Sessions, Security |
| **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | Desktop UI | Parallelism |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Desktop UI | Parallelism |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Desktop UI | Memory & Sessions, Parallelism |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | Mobile | Desktop UI |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Security | Memory & Sessions |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | Memory & Sessions | Failover, Parallelism |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation & Parallelism | Desktop UI, Parallelism |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | Security | Failover |
| **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | Billing | Billing |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Parallelism, Security |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Mobile | Memory & Sessions, Security |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Self-hosting & Gateways | Memory & Sessions, Parallelism |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Self-hosting & Gateways | Desktop UI, Memory & Sessions |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Parallelism | Isolation & Parallelism, Parallelism |
| **[ftooling/fcode](https://github.com/ftooling/fcode)** | Memory & Sessions | Desktop UI, Parallelism |
| **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | Memory & Sessions | Self-hosting & Gateways |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | Self-hosting & Gateways | Parallelism, Parallelism |
| **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | Billing | Desktop UI, Isolation & Parallelism |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Billing, Self-hosting & Gateways |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Parallelism, Security |
| **[slopus/happy](https://github.com/slopus/happy)** | Mobile | Security |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Desktop UI, Security |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Billing, Security |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Failover | Desktop UI |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Desktop UI, Security |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Failover, Parallelism |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Isolation & Parallelism, Security |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Desktop UI, Failover |
| **[generalaction/emdash](https://github.com/generalaction/emdash)** | Isolation & Parallelism | Desktop UI |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Mobile | Isolation & Parallelism, Parallelism |
| **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Providers | Memory & Sessions |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Self-hosting & Gateways | Desktop UI, Parallelism |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Memory & Sessions | Desktop UI |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Memory & Sessions | Desktop UI, Parallelism |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | Memory & Sessions | Desktop UI, Failover |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation & Parallelism | Memory & Sessions, Parallelism |
| **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Isolation & Parallelism | Parallelism |
| **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | Desktop UI | Memory & Sessions, Parallelism |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Memory & Sessions | Desktop UI, Parallelism |
| **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | Parallelism | Desktop UI, Failover |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | Memory & Sessions | Failover, Parallelism |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Memory & Sessions | Parallelism |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Memory & Sessions | Parallelism, Self-hosting & Gateways |
| **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Isolation & Parallelism | Billing, Desktop UI |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation & Parallelism | Mobile, Parallelism |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | Self-hosting & Gateways | Memory & Sessions |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Memory & Sessions | Desktop UI, Parallelism |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Desktop UI |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Isolation & Parallelism | Mobile, Parallelism |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Isolation & Parallelism | Parallelism |
| **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | Desktop UI | Parallelism |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | Isolation & Parallelism | Desktop UI, Parallelism |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Failover, Security |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Parallelism | Desktop UI, Memory & Sessions |
| **[routatic/proxy](https://github.com/routatic/proxy)** | Providers | Desktop UI, Failover |
| **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | Parallelism | Parallelism |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Memory & Sessions | Isolation & Parallelism, Parallelism |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | Isolation & Parallelism | Parallelism |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | Memory & Sessions | Desktop UI, Parallelism |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Desktop UI, Parallelism |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Billing, Self-hosting & Gateways |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | Isolation & Parallelism | Parallelism |
| **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Parallelism | Memory & Sessions, Parallelism |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | Memory & Sessions | Desktop UI |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Billing |
| **[oracle/mcp](https://github.com/oracle/mcp)** | Memory & Sessions | Desktop UI, Parallelism |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Isolation & Parallelism | Billing, Memory & Sessions |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Memory & Sessions | Security, Self-hosting & Gateways |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Self-hosting & Gateways | Desktop UI, Failover |
| **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | Billing | Parallelism |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Isolation & Parallelism | Billing, Security |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | Billing | Self-hosting & Gateways |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Self-hosting & Gateways | Memory & Sessions, Security |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Mobile, Parallelism |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Memory & Sessions | Desktop UI, Security |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Memory & Sessions | Desktop UI, Parallelism |
| **[mco-org/mco](https://github.com/mco-org/mco)** | Desktop UI | Parallelism |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Memory & Sessions | Desktop UI, Parallelism |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | Memory & Sessions | Desktop UI, Security |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Memory & Sessions, Parallelism |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Failover, Memory & Sessions |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Billing | Providers, Self-hosting & Gateways |
| **[Makson179/Bello](https://github.com/Makson179/Bello)** | Billing | Parallelism |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | Parallelism | Failover |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Billing, Self-hosting & Gateways |
| **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | Isolation & Parallelism | Failover, Parallelism |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | Mobile | Desktop UI, Parallelism |
| **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | Billing | Failover |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Billing, Memory & Sessions |
| **[hex/claude-council](https://github.com/hex/claude-council)** | Memory & Sessions | Desktop UI, Parallelism |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Failover | Desktop UI, Self-hosting & Gateways |
| **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Parallelism | Providers |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Memory & Sessions, Parallelism |
| **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Isolation & Parallelism | Memory & Sessions |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Self-hosting & Gateways | Billing, Desktop UI |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | Parallelism | Isolation & Parallelism, Self-hosting & Gateways |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Self-hosting & Gateways | Desktop UI, Memory & Sessions |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Billing |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Self-hosting & Gateways | Billing, Failover |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-hosting & Gateways | Failover, Parallelism |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | Desktop UI | Failover, Parallelism |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Parallelism |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Failover | Memory & Sessions |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.32x the stars (51,846 vs 163,706) |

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
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 22.81x the stars (7,345 vs 322) | 🤖 auto (high) |
| **[Autoloops/greplica](https://github.com/autoloops/greplica)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 217.25x the stars (96,026 vs 442) | 🤖 auto (high) |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.54x the stars (327,662 vs 16,767) | 🤖 auto (high) |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 8.30x the stars (22,582 vs 2,720) | 🤖 auto (high) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | 4.70x the stars (1,795 vs 382) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 22.67x the stars (22,582 vs 996) | 🤖 auto (high) |
| **[Leonxlnx/earshot](https://github.com/leonxlnx/earshot)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 7.07x the stars (54,818 vs 7,755) | 🤖 auto (high) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 12.87x the stars (31,089 vs 2,416) | 🤖 auto (high) |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 71.85x the stars (54,818 vs 763) | 🤖 auto (high) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 150.60x the stars (54,818 vs 364) | 🤖 auto (high) |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.90x the stars (28,786 vs 5,878) | 🤖 auto (high) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 14.07x the stars (54,818 vs 3,896) | 🤖 auto (high) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 105.17x the stars (275,859 vs 2,623) | 🤖 auto (high) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 252.83x the stars (327,662 vs 1,296) | 🤖 auto (high) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 48.55x the stars (18,642 vs 384) | 🤖 auto (high) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 70.88x the stars (275,859 vs 3,892) | 🤖 auto (high) |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 14.35x the stars (54,818 vs 3,819) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 54.21x the stars (28,786 vs 531) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 166.12x the stars (54,818 vs 330) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 192.79x the stars (113,360 vs 588) | 🤖 auto (high) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 516.82x the stars (327,662 vs 634) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 241.64x the stars (327,662 vs 1,356) | 🤖 auto (high) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 407.54x the stars (327,662 vs 804) | 🤖 auto (high) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 38.60x the stars (22,582 vs 585) | 🤖 auto (high) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 468.35x the stars (275,859 vs 589) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 57.34x the stars (28,786 vs 502) | 🤖 auto (high) |
| **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 113.12x the stars (69,003 vs 610) | 🤖 auto (high) |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 13.34x the stars (18,642 vs 1,397) | 🤖 auto (high) |
| **[yc-software/qm](https://github.com/yc-software/qm)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.61x the stars (327,662 vs 16,706) | 🤖 auto (high) |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.97x the stars (22,582 vs 7,610) | 🤖 auto (high) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 10.01x the stars (31,089 vs 3,105) | 🤖 auto (high) |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/amap-ml/longhorizon-harness)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 49.55x the stars (96,026 vs 1,938) | 🤖 auto (medium) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 30.63x the stars (38,530 vs 1,258) | 🤖 auto (medium) |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 72.22x the stars (54,818 vs 759) | 🤖 auto (medium) |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | **[DeusData/codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp)** | 8.95x the stars (50,340 vs 5,626) | 🤖 auto (medium) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 6.07x the stars (54,818 vs 9,037) | 🤖 auto (medium) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 4.64x the stars (54,818 vs 11,823) | 🤖 auto (medium) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 52.11x the stars (54,818 vs 1,052) | 🤖 auto (medium) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 11.32x the stars (54,818 vs 4,842) | 🤖 auto (medium) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | 2.57x the stars (1,273 vs 495) | 🤖 auto (high) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.92x the stars (1,614 vs 553) | 🤖 auto (medium) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 22.61x the stars (54,818 vs 2,424) | 🤖 auto (medium) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.15x the stars (8,666 vs 430) | 🤖 auto (medium) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.45x the stars (2,791 vs 1,139) | 🤖 auto (high) |
| **[google/artemis](https://github.com/google/artemis)** | **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 9.13x the stars (177,724 vs 19,475) | 🤖 auto (high) |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 2.46x the stars (96,026 vs 39,005) | 🤖 auto (medium) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.89x the stars (54,818 vs 28,941) | 🤖 auto (high) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.67x the stars (33,642 vs 7,208) | 🤖 auto (medium) |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 3.62x the stars (327,662 vs 90,404) | 🤖 auto (medium) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 14.49x the stars (8,666 vs 598) | 🤖 auto (high) |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | 1.63x the stars (607 vs 373) | 🤖 auto (medium) |
| **[LeoYeAI/talewell](https://github.com/leoyeai/talewell)** | **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 1.37x the stars (751 vs 547) | 🤖 auto (medium) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.13x the stars (1,143 vs 537) | 🤖 auto (medium) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.04x the stars (1,614 vs 793) | 🤖 auto (high) |
| **[QuantumNous/new-api](https://github.com/quantumnous/new-api)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 1.77x the stars (96,026 vs 54,141) | 🤖 auto (high) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 1.78x the stars (1,614 vs 907) | 🤖 auto (high) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | **[GoogleCloudPlatform/knowledge-compiler](https://github.com/googlecloudplatform/knowledge-compiler)** | 1.26x the stars (437 vs 347) | 🤖 auto (medium) |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/seo-promt-master)** | **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | 1.48x the stars (905 vs 613) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | self-hosting-gateways | 90.4k | 🔻 Superseded | 3.62x the stars (327,662 vs 90,404) |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | self-hosting-gateways | 54.1k | 🔻 Superseded | 1.77x the stars (96,026 vs 54,141) |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | self-hosting-gateways | 39k | 🔻 Superseded | 2.46x the stars (96,026 vs 39,005) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | parallelism | 28.9k | 🔻 Superseded | 1.89x the stars (54,818 vs 28,941) |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 19.5k | 🔻 Superseded | 9.13x the stars (177,724 vs 19,475) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | self-hosting-gateways | 16.8k | 🔻 Superseded | 19.54x the stars (327,662 vs 16,767) |
| **[yc-software/qm](https://github.com/yc-software/qm)** | self-hosting-gateways | 16.7k | 🔻 Superseded | 19.61x the stars (327,662 vs 16,706) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | parallelism | 11.8k | 🔻 Superseded | 4.64x the stars (54,818 vs 11,823) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | parallelism | 9k | 🔻 Superseded | 6.07x the stars (54,818 vs 9,037) |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | parallelism | 7.8k | 🔻 Superseded | 7.07x the stars (54,818 vs 7,755) |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.6k | 🔻 Superseded | 2.97x the stars (22,582 vs 7,610) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.2k | 🔻 Superseded | 4.67x the stars (33,642 vs 7,208) |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.9k | 🔻 Superseded | 4.90x the stars (28,786 vs 5,878) |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | memory-sessions | 5.6k | 🔻 Superseded | 8.95x the stars (50,340 vs 5,626) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | parallelism | 4.8k | 🔻 Superseded | 11.32x the stars (54,818 vs 4,842) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | parallelism | 3.9k | 🔻 Superseded | 14.07x the stars (54,818 vs 3,896) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | parallelism-2 | 3.9k | 🔻 Superseded | 70.88x the stars (275,859 vs 3,892) |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | parallelism | 3.8k | 🔻 Superseded | 14.35x the stars (54,818 vs 3,819) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | self-hosting-gateways | 3.1k | 🔻 Superseded | 10.01x the stars (31,089 vs 3,105) |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 Superseded | 8.30x the stars (22,582 vs 2,720) |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | parallelism-2 | 2.6k | 🔻 Superseded | 105.17x the stars (275,859 vs 2,623) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | parallelism | 2.4k | 🔻 Superseded | 22.61x the stars (54,818 vs 2,424) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | self-hosting-gateways | 2.4k | 🔻 Superseded | 12.87x the stars (31,089 vs 2,416) |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | self-hosting-gateways | 1.9k | 🔻 Superseded | 49.55x the stars (96,026 vs 1,938) |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | parallelism | 1.4k | 🔻 Superseded | 13.34x the stars (18,642 vs 1,397) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | self-hosting-gateways | 1.4k | 🔻 Superseded | 241.64x the stars (327,662 vs 1,356) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | self-hosting-gateways | 1.3k | 🔻 Superseded | 252.83x the stars (327,662 vs 1,296) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 30.63x the stars (38,530 vs 1,258) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.45x the stars (2,791 vs 1,139) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | parallelism | 1.1k | 🔻 Superseded | 52.11x the stars (54,818 vs 1,052) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 996 | 🔻 Superseded | 22.67x the stars (22,582 vs 996) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | memory-sessions | 907 | 🔻 Superseded | 1.78x the stars (1,614 vs 907) |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | self-hosting-gateways | 804 | 🔻 Superseded | 407.54x the stars (327,662 vs 804) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | memory-sessions | 793 | 🔻 Superseded | 2.04x the stars (1,614 vs 793) |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | parallelism | 763 | 🔻 Superseded | 71.85x the stars (54,818 vs 763) |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | parallelism | 759 | 🔻 Superseded | 72.22x the stars (54,818 vs 759) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | self-hosting-gateways | 634 | 🔻 Superseded | 516.82x the stars (327,662 vs 634) |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | memory-sessions | 613 | 🔻 Superseded | 1.48x the stars (905 vs 613) |
| **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | self-hosting-gateways | 610 | 🔻 Superseded | 113.12x the stars (69,003 vs 610) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | memory-sessions | 598 | 🔻 Superseded | 14.49x the stars (8,666 vs 598) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | parallelism-2 | 589 | 🔻 Superseded | 468.35x the stars (275,859 vs 589) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | self-hosting-gateways | 588 | 🔻 Superseded | 192.79x the stars (113,360 vs 588) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 585 | 🔻 Superseded | 38.60x the stars (22,582 vs 585) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | memory-sessions | 553 | 🔻 Superseded | 2.92x the stars (1,614 vs 553) |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | memory-sessions | 547 | 🔻 Superseded | 1.37x the stars (751 vs 547) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | parallelism | 537 | 🔻 Superseded | 2.13x the stars (1,143 vs 537) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 531 | 🔻 Superseded | 54.21x the stars (28,786 vs 531) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 502 | 🔻 Superseded | 57.34x the stars (28,786 vs 502) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | memory-sessions | 495 | 🔻 Superseded | 2.57x the stars (1,273 vs 495) |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | self-hosting-gateways | 442 | 🔻 Superseded | 217.25x the stars (96,026 vs 442) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | memory-sessions | 430 | 🔻 Superseded | 20.15x the stars (8,666 vs 430) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | parallelism | 384 | 🔻 Superseded | 48.55x the stars (18,642 vs 384) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 382 | 🔻 Superseded | 4.70x the stars (1,795 vs 382) |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | memory-sessions | 373 | 🔻 Superseded | 1.63x the stars (607 vs 373) |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | parallelism | 364 | 🔻 Superseded | 150.60x the stars (54,818 vs 364) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | memory-sessions | 347 | 🔻 Superseded | 1.26x the stars (437 vs 347) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | parallelism | 330 | 🔻 Superseded | 166.12x the stars (54,818 vs 330) |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 Superseded | 22.81x the stars (7,345 vs 322) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2026-12-24 11:31 UTC. 212 live tools · 130 candidates rejected by the quality gates.</sub>
