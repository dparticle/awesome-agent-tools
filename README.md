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

**203 tools** across **12 categories** · **69 retired** into the [graveyard](#-the-graveyard) · last rebuilt **2026-12-22 11:38 UTC**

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

- [Parallelism](#parallelism) — 31 tools
- [Memory & Sessions](#memory-sessions) — 27 tools
- [Mobile](#mobile) — 33 tools
- [Self-hosting & Gateways](#self-hosting-gateways) — 25 tools
- [Billing](#billing) — 22 tools
- [Isolation & Parallelism](#isolation-parallelism) — 17 tools
- [Desktop UI](#desktop-ui) — 17 tools
- [Billing](#billing) — 12 tools
- [Failover](#failover) — 7 tools
- [Analytics](#analytics) — 4 tools
- [Providers](#providers) — 4 tools
- [Security](#security) — 4 tools
- [Cross-listed tools](#cross-listed-tools) — tools that span several categories
- [Challengers](#-challengers) — newer tools that may overtake an incumbent
- [The Graveyard](#-the-graveyard) — retired tools and why
- [Contributing](#contributing)

---

## Parallelism

*Skills & plugins*

The base agent lacks your workflows; you need to extend it.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Claude Code, Cursor, Codex or any MCP client edits your footage with local FFmpeg, then checks its own output. | 🟢 Turnkey · OOTB | ✅ | — | 18.5k 🚀 +224/d | **92** |
| 🏆 **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Agentic Awesome Skills is a library of 3,899+ installable skills for AI coding agents. | 🟢 Easy | — | — | 54k 🚀 +463/d | **92** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natur… | 🟢 Turnkey · OOTB | ✅ | — | 160.1k 🚀 +119/d | **89** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | tap clicks or taps the center of one visible target, scrolling it into view if needed. type inserts sample text in a focused search field, text input or textarea. | 🟢 Easy | — | — | 132.3k 🚀 +468/d | **88** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | A coding-agent skill that turns your agent into a security auditor. A full audit of a medium repository takes about 1-2.5 hours and $17-51 at effort medium; a small one 20-40 minutes. | 🟡 Some setup | — | — | 89.5k 🚀 +221/d | **85** |
| 🏆 **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | Ask Claude for a figure that explains a technical idea, and Anatomy has it invent a physical thing whose working is the concept. | 🟡 Some setup | — | — | 32.5k 🚀 +160/d | **81** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | Give your coding agent 28 Blender skills and 45 headless tools to build scenes, animate, render and verify exports in Blender 5.2 LTS and 5.3. | 🟢 Turnkey · OOTB | ✅ | — | 7.1k 🚀 +94/d | **78** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm turns any coding agent into a video agent, with editors to change anything it makes. | 🟢 Turnkey · OOTB | ✅ | ✅ | 11.1k 🚀 +44/d | **71** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | A reference library of 1,400+ real-world SVG logos, each visually classified by mark type, technique, | 🟡 Some setup | — | — | 9.8k 🚀 +62/d | **67** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | Your agent writes code, then forgets everything. | 🟢 Turnkey · OOTB | ✅ | — | 10.1k 🚀 +11/d | **67** |
| ✅ **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | Style bleed. The five reports share 57 class names, 13 of which mean different things in different reports (.copy, .kpis, .badge, .chip…), so every selector gets a scope prefix Asset paths. Each report's images are rela… | 🟢 Easy | — | — | 7.9k 🚀 +29/d | **62** |
| 🔹 **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. | 🔴 Involved | — | — | 12.7k 🚀 +55/d | **59** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Unified orchestration across coding agents — call Codex, Claude Code, Antigravity, DeepSeek Harness, and Grok Build from one another. | 🟢 Turnkey | — | ✅ | 323 🚀 +9/d | **59** |
| 🔹 **[KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills)** | 280+ open-source agent skills that take Claude Code, Codex, Cursor, Gemini CLI, Copilot or any Agent Skills harness from the research question to the accepted paper: literature, hypotheses, experimental design, analysis… | 🟢 Turnkey | — | — | 321 | **59** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | An agent skill for building premium, scroll-driven websites, with a real design standard. | 🟢 Easy | — | — | 6.6k 🚀 +26/d | **58** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | The best source for Power BI AI skills and agentic development resources in one marketplace | 🟢 Easy | — | — | 1.1k | **57** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. | 🟢 Easy | — | — | 25.7k 🚀 +18/d | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | Intent Solutions is a Claude Partner Network Select Services Partner. By job to be done — tonsofskills.com/cowork, curated bundles as one-click downloads. | 🟢 Easy | — | — | 3k | **55** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | Monitor Claude Code, Cursor, and Codex sessions in real time. Run and resume agents: Launch Claude Code or Codex, stream output, send follow-ups, resume previous work, and reattach to background runs. | 🟢 Easy | — | — | 1.3k | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | A collection of Claude Code skills for academic research. Python 3.8 or later. No extra packages. | 🟢 Turnkey | — | ✅ | 707 | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | Game Dev Agentic Skills (GDAS) - agent library for Godot 4.7+ and Bevy 0.20+ Godot 4.7 Director's Cut: Full library upgrade to Godot 4.7+ - AreaLight3D, HDR output, Asset Store, built-in virtual joystick, and a version… | 🟢 Easy | — | — | 1.1k | **54** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO is a lightweight, CLI-first orchestration layer for AI coding agents. | 🟢 Turnkey | — | — | 574 | **52** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | Skills Manager is a modern desktop application designed to solve the fragmentation of AI assistant skills configurations. | 🟢 Turnkey · OOTB | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. | 🟡 Some setup | — | — | 1.3k | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | HashiCorp Agent Skills for Terraform and Packer. | 🟢 Easy · OOTB | ✅ | — | 959 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Author: Alireza Rezvani Created: September 16, 2025 Updated: December 17, 2025 (v2.7.0 - Tresor Workflow Framework) Quality: 9.7/10 (Exceptional) Repository: https://github.com/alirezarezvani/claude-code-tresor | 🔴 Involved | — | — | 793 | **48** |
| 🔹 **[lixiaolin94/skills](https://github.com/lixiaolin94/skills)** | A small collection of reusable skills for AI coding agents. Android 12 (API 31) or newer is the build target; the lowest working version has not been tested | 🟢 Turnkey · OOTB | ✅ | — | 773 | **48** |
| 🔹 **[nurettincoban/ai-prd-workflow](https://github.com/nurettincoban/ai-prd-workflow)** | Idea or existing code → verified PRD → features → rules → sequenced RFCs → reviewed, tested code | 🟢 Easy | — | — | 321 | **48** |
| 🔹 **[neiii/bridle](https://github.com/neiii/bridle)** | Unified configuration manager for AI coding assistants. Thank you Kai for the help on GitHub Copilot CLI integration | 🟢 Easy | — | — | 443 | **47** |
| 🔹 **[GMaN1911/claude-cognitive](https://github.com/GMaN1911/claude-cognitive)** | WARM (0.25-0.8): Headers only - background awareness 1+ million line production codebase (3,200+ Python modules) | 🟡 Some setup | — | — | 449 | **46** |

**Also does this:** [nexu-io/open-design](https://github.com/nexu-io/open-design), [stablyai/orca](https://github.com/stablyai/orca), [anomalyco/opencode](https://github.com/anomalyco/opencode), [affaan-m/ECC](https://github.com/affaan-m/ECC), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video), [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [langfuse/langfuse](https://github.com/langfuse/langfuse), [chen9965/shift](https://github.com/chen9965/shift), [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) *(+35 more)*

*…and 1 more in [the full index](data/index.json).*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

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

- Stars: **18,479** (+224.2/day over 5d)
- Health score: **92/100**
- Documentation score: **76/100**
- License: MIT
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, Cursor

#### [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

> Agentic Awesome Skills is a library of 3,899+ installable skills for AI coding agents.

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

- Stars: **53,960** (+463.4/day over 5d)
- Health score: **92/100**
- Documentation score: **76/100**
- License: MIT
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **160,093** (+118.6/day over 5d)
- Health score: **89/100**
- Documentation score: **36/100**
- Language: TypeScript
- Last push: 2026-12-22
- Works with: Claude Code
- *Why it is seeded: The reference agentic coding tool.*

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

- Stars: **132,253** (+468.3/day over 48d)
- Health score: **88/100**
- Documentation score: **46/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-22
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

- Stars: **89,517** (+221.4/day over 5d)
- Health score: **85/100**
- Documentation score: **48/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-17
- Works with: Claude Code, Codex, OpenCode, Copilot

</details>

## Memory & Sessions

*Memory & context*

Every new session starts from zero and forgets your project's conventions.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 2026-10-28 🚀 DeepTutor v1.7.0 is here! Partners and subagents — Consult live agents such as Claude Code, Codex, and Grok CLI, import past conversations, or run persistent Partners with their own memory, resources, and I… | 🟡 Some setup | — | — | 68.7k 🚀 +142/d | **89** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Investigate Claude Code, Codex, OpenCode 2 (aimemoryusagecalls), and Trim MCP tool context across any client with the 12-tool core profile | 🟡 Some setup | — | — | 17.2k 🚀 +32/d | **68** |
| ✅ **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | v1.6.11 — Retrieval & connector improvements (November 26, 2026): Granola connector, BROAD retrieval off the event loop, local embeddings default to pplx-embed-v1-0.6b, robust text-encoding… v1.6.10 — Reliability & obse… | 🟡 Some setup | — | — | 34.1k 🚀 +16/d | **66** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | Your AI coding agent forgets everything when the session ends. | 🟢 Easy | — | — | 8.6k 🚀 +10/d | **62** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Cognition + Obsidian + Git - A self-evolving second brain powered by AI agents, markdown files, and version control. | 🟡 Some setup | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Unify engineering teams around standardized workflows and shared best practices, across modern stacks and legacy systems, while reducing technical debt. | 🟢 Turnkey · OOTB | ✅ | — | 612 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | Local-first, source-backed long-term memory for AI coding and desktop assistants. | 🟢 Easy · OOTB | ✅ | — | 543 | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | Desktop, browser, network, and long-term memory — always on, even when your laptop is closed. | 🟡 Some setup | — | — | 2.9k | **56** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | In later sessions, relevant memories are injected into context (see chatMessage / compaction settings). Embeddings: 12+ local embedding models on CPU (no GPU needed) or any OpenAI-compatible embeddings API. | 🟡 Some setup | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | Local-first memory, decision engine, and governance harness for AI agents — portable across any IDE. | 🟡 Some setup | — | — | 663 | **55** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code (command dao) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and fixes bugs right in your terminal — streaming its reasoning and tool calls while executing safely behind an… | 🟢 Easy | — | — | 607 | **55** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Concurrent recall: 10 gathered recalls completed in 151.5ms vs 176.0ms serial (gather/serial = 0.86). Both HTTP and STDIO expose 16 tools: 8 core memory/logging/notebook/compaction tools, 6 bundled code-graph tools, and… | 🟡 Some setup | — | — | 441 | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang is a method-native AI work system for running complex work from intent to verified delivery. | 🟡 Some setup | — | — | 2.1k | **53** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | Authentication: OAuth 2.0 with Keycloak, role-based access, and enforced token audience. Open protocols. | 🟡 Some setup | — | — | 426 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | src="https://github.com/user-attachments/assets/cf66f045-c8be-494b-b696-b8d7e4fb709c" /> | 🟡 Some setup | — | — | 17.5k | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | When an MCP client (Cursor, Claude, etc.) connects to Nocturne Memory, the system automatically detects any pending migration scripts. Set an API Token (click Generate to create one automatically) | 🔴 Involved | — | — | 1.5k | **52** |
| 🔹 **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | Mnemon helps agents remember decisions across sessions, find the conversation behind a decision and follow how it changed. | 🔴 Involved | — | — | 802 | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | An open, agent-agnostic standard for capturing a project's durable knowledge as plain Markdown — read and written through one small CLI. | 🟢 Turnkey · OOTB | ✅ | ✅ | 751 | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 面向 JDK 8+ 的 Java AI 开发框架，与开箱即用的跨平台桌面 / 终端 Agent 工作台 在 Java / Spring Boot 项目中，每个插件都是标准的 Java 8 Maven 依赖，遵循 ServiceLoader 发现与显式 enable / allow / expose 安全门禁。 | 🟢 Turnkey | — | — | 444 | **52** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrate multi-agent teams, and forge tools at runtime. | 🔴 Involved | — | — | 699 | **50** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | Cross-IDE installers. Claude Code, OpenCode, Codex, GitHub Copilot, Augment Code capture observations; Cursor, Gemini CLI, Antigravity, IBM Bob are query-only (MCP search over memory captur… Web viewer. Read-only UI at… | 🟢 Turnkey · OOTB | ✅ | — | 679 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Persistent memory, session search and reusable skills for the Pi coding agent | 🔴 Involved | — | — | 555 | **49** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | Compress: Chunks are truncated to signatures + docstrings (or LLM-summarized if Ollama is running). | 🟡 Some setup | — | — | 476 | **47** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code (DAC) combines a desktop coding workspace and a terminal agent with a shared execution core. | 🟢 Easy | — | — | 393 | **46** |
| 👀 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | Internal API: Agent reads Slack and phone links via authenticated Nitro routes | 🔴 Involved | — | — | 516 | **44** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Self-growing AI teams in a pixel-art virtual office — powered by local LLMs. | 🔴 Involved | — | — | 449 | **43** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Does your coding agent spend 5 minutes just grepping around when you give it a complex task? | 🟡 Some setup | — | — | 442 | **41** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [paperclipai/paperclip](https://github.com/paperclipai/paperclip), [future-agi/future-agi](https://github.com/future-agi/future-agi), [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory), [JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude), [solo-agent/solo](https://github.com/solo-agent/solo), [EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)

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

- Stars: **68,693** (+142.0/day over 5d)
- Health score: **89/100**
- Documentation score: **81/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex, OpenCode, Copilot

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
- Platforms mentioned: macOS, Windows, Linux, Web
- Some setup. install via Homebrew install, scoop install; needs docker run, git clone (build from source); configure environment variables, config.json/yaml/toml

**Facts**

- Stars: **17,233** (+32.4/day over 5d)
- Health score: **68/100**
- Documentation score: **71/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [topoteretes/cognee](https://github.com/topoteretes/cognee)

> No key?

**Core problems it solves**

- **Model / provider routing** — *ds .env on import, from the working directory or any parent.*
- **API gateway / proxy** — *ds .env on import, from the working directory or any parent.*
- **Memory & context** — *ion, conversations, tickets, code, and agent work into shared memory.*
- **MCP support** — *— remember, recall, forget, and improve:*
- **Self-hostable**
- **Cross-agent support** — *Mentions Claude Code, Cline, Codex, Cursor*

**Getting it running**

- Setup: 🟡 **Some setup** (friction 49/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run --rm -it -p 8000:8000 \`
- Platforms mentioned: Linux
- Some setup. install via pip install; needs docker run; configure API key configuration, config.json/yaml/toml

**Facts**

- Stars: **34,129** (+15.8/day over 5d)
- Health score: **66/100**
- Documentation score: **68/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Cursor, Cline / Roo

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

- Stars: **8,645** (+9.8/day over 5d)
- Health score: **62/100**
- Documentation score: **63/100**
- License: MIT
- Language: Go
- Last push: 2026-12-16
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

- Stars: **1,606** (+2.8/day over 5d)
- Health score: **57/100**
- Documentation score: **73/100**
- License: MIT
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Droid

</details>

## Mobile

*Voice input*

Typing long prompts on a phone is painful.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Born from a Reddit thread and months of iteration, The Agency is a growing collection of meticulously crafted AI agent personalities. | 🟢 Turnkey | — | — | 177.3k 🚀 +138/d | **98** |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes remembers your preferences, searches past conversations, and turns complex tasks into reusable skills. | 🟢 Turnkey | — | ✅ | 275.4k (+533/d) | **93** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | MCP over HTTP starts disabled. Turn it on with omniroute mcp enable --transport streamable-http or from the dashboard's Endpoints page. One HTTP transport is active at a time: streamable-ht… Provider sign-in. Use Sign i… | 🟢 Easy | — | — | 95.6k 🚀 +200/d | **93** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | Bot Schedules & Triggers: run a bot every weekday at 9, or when a pull request opens, a check fails, or a webhook fires. Mobile Emulator: run an iOS Simulator or Android emulator beside your agent, and let it tap, type,… | 🟢 Turnkey · OOTB | ✅ | ✅ | 203.8k 🚀 +2631/d | **92** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | ✅ You have 20 simultaneous Claude Code terminals open and lose track of what everyone is doing ✅ You want agents running autonomously 24/7, but still want to audit work and chime in when needed | 🟡 Some setup | — | — | 123.7k 🚀 +219/d | **89** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. | 🟢 Turnkey · OOTB | ✅ | ✅ | 18.8k 🚀 +118/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | A community client for DeepSeek Harness and other coding agents, on Android · iOS · HarmonyOS · Windows · Linux ( user guide · architecture ). | 🟢 Easy | — | — | 69.7k 🚀 +1202/d | **87** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. | 🟡 Some setup | — | — | 39.4k 🚀 +3370/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Bring Codex, Claude Code, Gemini and Grok together in one local-first desktop workspace. | 🟡 Some setup | — | — | 18.7k 🚀 +226/d | **86** |
| 🏆 **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | Opensky is a free AI desktop agent for macOS, Windows and Linux. ChatGPT. | 🟢 Easy | — | ✅ | 7.3k 🚀 +1036/d | **86** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | The open-source Grok Bot alternative: your own team of AI bots, in a chat app. Local first. | 🟢 Easy | — | — | 33.1k 🚀 +84/d | **81** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Word, Excel, PowerPoint and PDF files, edited by you and your AI, saved back in the real formats. | 🟢 Easy | — | — | 15.7k 🚀 +86/d | **80** |
| 🏆 **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | postgres-ai/postgres-migrations - Zero-downtime PostgreSQL 17-19 schema migrations, lock-safe DDL, batched backfills, and major upgrades garrytan/plan-design-review - Senior Designer review: rates each design dimension… | 🟢 Easy | — | — | 38.5k 🚀 +57/d | **78** |
| ✅ **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Paseo is an open source agentic development environment for desktop, mobile, web, and CLI. | 🟢 Easy | — | ✅ | 28.6k 🚀 +66/d | **76** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | The AI assistant that lives in your phone: say one sentence, and it gets the job done in the background. | 🟢 Easy | — | ✅ | 12k 🚀 +79/d | **76** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent by Henry Yuan · Official repository · Manina AI USB or Bluetooth HID (App 1.0.8+, fw v0.2.7+). | 🟢 Turnkey · OOTB | ✅ | ✅ | 6.4k 🚀 +29/d | **70** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Continue using your DeepSeek Harness instance from a phone, computer, or browser. | 🟢 Easy | — | — | 5k 🚀 +42/d | **68** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | End-to-end encrypted mobile app. Natively multiplayer. Invite a colleague or a friend into the session. | 🟢 Easy · OOTB | ✅ | ✅ | 25.2k 🚀 +14/d | **64** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | A tiny friend that lives in your Mac's notch — or at the top of your screen on Windows and Linux — and keeps an eye on your AI coding agent sessions. | 🟢 Easy | — | — | 7.7k 🚀 +8/d | **64** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Talk to Claude as usual. | 🟢 Easy | — | — | 5.8k 🚀 +9/d | **64** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | agent-desktop（Vercel Labs）：Windows / Linux Computer Use 参考并直接复用其原生实现。 Computer Use：macOS / Windows / Linux 原生桌面控制，无需 Python；一次确认授权所有受支持应用。 | 🟢 Easy | — | ✅ | 15.9k 🚀 +7/d | **63** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | codync-host (Rust, macOS, Windows and Linux) runs on your computer. Built in Rust. | 🟢 Turnkey | — | — | 2.8k 🚀 +10/d | **63** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 🚀 2026-11: Added PolyStrata v0.2.20-poly.6 with Inkling 2 Mini support — up to 53 tok/s on an 8 GB laptop GPU, 68 tok/s on a 12 GB RTX 3060, and 196 tok/s on an RTX 5090. Desktop and browser: Your apps, your Chrome, alr… | 🟢 Easy | — | ✅ | 7k | **62** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | One prompt, from idea to reviewed commit: memory, workflow, and evidence in a real session. | 🟢 Easy | — | ✅ | 3.5k 🚀 +11/d | **62** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Run many AI agent harnesses side by side, jump between them, and hand work from one to another. | 🟢 Turnkey · OOTB | ✅ | — | 1.4k 🚀 +5/d | **60** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive is an open-source alternative to OpenAI Skydive: a voice-first computer-use harness that sees the active window, asks a realtime model what to do, checks every action against your policy, and hands confirmed… | 🟢 Easy | — | — | 602 🚀 +16/d | **60** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Companion clients · You can build the web and iOS clients. Desktop · Verified on macOS. Linux and Windows support is in progress. | 🟡 Some setup | — | — | 2.3k (+8/d) | **57** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Pi-Remote attaches to a running pi session through pi's official extension API. Zero persistent file storage on the relay: small referenced files (≤ 512 KB) are pre-uploaded asynchronously to a pure in-memory 5-minute T… | 🟢 Turnkey | — | — | 343 | **56** |
| 🔹 **[JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)** | HeyClaude is a curated directory of MCP servers, skills, hooks, and other resources for building with Claude. | 🟢 Easy | — | — | 311 | **56** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | An open-source terminal coding agent that connects to xAI’s Grok API — real-time X search, web search, the full Grok model lineup, sub-agents on by default, remote control via Telegram (pair once, drive the agent from y… | 🟢 Easy · OOTB | ✅ | — | 3.5k | **51** |

**Also does this:** [greenfield-inc/Pane](https://github.com/greenfield-inc/Pane), [h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0), [uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

*…and 3 more in [the full index](data/index.json).*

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

- Stars: **177,269** (+138.4/day over 5d)
- Health score: **98/100**
- Documentation score: **86/100**
- License: MIT
- Language: Shell
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **275,355** (~532.6/day lifetime average)
- Health score: **93/100**
- Documentation score: **61/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Cursor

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

- Stars: **95,584** (+199.6/day over 5d)
- Health score: **93/100**
- Documentation score: **84/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-22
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

- Stars: **203,806** (+2631.2/day over 5d)
- Health score: **92/100**
- Documentation score: **53/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-22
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

- Stars: **123,654** (+218.6/day over 5d)
- Health score: **89/100**
- Documentation score: **66/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

</details>

## Self-hosting & Gateways

*Quota sharing / splitting*

A subscription's capacity is larger than one person needs; share it safely with others.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | OpenDesign is the 1st collaborative AI design agent workspace. 🤖 Agent-native, model-agnostic. | 🟢 Easy | — | — | 113.1k 🚀 +107/d | **93** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Skills format (SKILL.md with YAML frontmatter) works across Claude Code, Codex, OpenCode, and GitHub Copilot CLI AGENTS.md at root is the universal cross-tool file (read by Claude Code, Cursor, Codex, and OpenCode; GitH… | 🟡 Some setup | — | — | 326.6k 🚀 +493/d | **89** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | A ~1.7 MB native / ~0.8 MB WASM pure-Rust headless 3D polyhedral modeling engine built for AI agents — CLI, WASM, and MCP server. | 🟢 Easy | — | — | 35.7k 🚀 +999/d | **88** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Autonomous penetration testing that keeps its receipts. nginx and ARTEX both on the host (binary, ./start.sh): the peer is 127.0.0.1; start ARTEX | 🔴 Involved | — | — | 49.3k 🚀 +949/d | **85** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable. | 🟢 Easy | — | — | 3.8k 🚀 +160/d | **85** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Rust Anything records what a program does, replays the same inputs against Rust and shows you where the two differ. | 🟢 Easy | — | — | 18k 🚀 +156/d | **83** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | Give Fast Anything the command that feels slow. | 🟡 Some setup | — | — | 8.2k 🚀 +94/d | **76** |
| ✅ **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Comprehensive API: Langfuse is frequently used to power bespoke AI engineering workflows while using the building blocks provided by Langfuse via the API. Topics (beta) continuously clusters production traces into named… | 🟢 Easy | — | ✅ | 38.9k 🚀 +35/d | **76** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi | 🟢 Turnkey · OOTB | ✅ | ✅ | 25.4k 🚀 +32/d | **71** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Türkçe · Русский · Tiếng Việt · ไทย · Deutsch · Español · Français · Українська · Polski · Português (Brasil) · العربية · فارسی · Bahasa Indonesia · Italiano · Ελληνικά · മലയാളം · Rom… | 🟢 Easy | — | — | 9.1k 🚀 +27/d | **68** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | It accepts stateless requests from MCP revision 2026-07-28 (including server/discover) and the initialize handshake from revisions 2025-03-26 to 2025-11-25. Only 2025-03-26 clients can send JSON-RPC batches. | 🟡 Some setup | — | — | 31.1k 🚀 +17/d | **67** |
| ✅ **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | LoopForge is a self-hosted workspace where your team ships software with coding agents. | 🟡 Some setup | — | — | 7k 🚀 +40/d | **66** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects. | 🟢 Turnkey · OOTB | ✅ | — | 6.7k | **62** |
| 🔹 **[miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web)** | Use the ChatGPT Web models available on your account, including Pro, from Codex’s native model picker. | 🟢 Easy | — | — | 16.3k 🚀 +13/d | **61** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Files, code and output: calculations in Python, a sandbox with files and a shell, a coding agent that hands work to Claude Code or Codex, charts, drawings (diagrams, calculators, 3D scenes)… HIPAA profile: deploy/profil… | 🟢 Turnkey | — | — | 1.1k 🚀 +5/d | **60** |
| 🔹 **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Turn slide decks, PDFs, Office docs, and long working sessions into a clean, local-first Markdown library ( OKF v0.3 ) with a built-in 60 FPS 3D WebGL graph viewer. | 🟢 Turnkey | — | — | 428 🚀 +18/d | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | Complete*: MCP Go aims to provide a full implementation of the core MCP specification Simple: Build MCP servers with minimal boilerplate | 🟡 Some setup | — | — | 9.3k | **58** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | one command connects your AI client, and pjm import brings your history over from agentmemory or mem0. | 🟢 Turnkey · OOTB | ✅ | ✅ | 901 | **58** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | the decompile server + CLI (16 platform bundles, SHA-256 verified) and agent registration (setup -i, 42 agents); "BM25 search 'battleye shellcode detection'." → bm25_search ranks 4,230 docs by BM25 relevance | 🟢 Easy | — | — | 668 | **57** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 9RouterX is a self-hosted LLM gateway and token saver in a single Go binary that routes Claude Code, Cursor and Codex across hundreds of providers with automatic failover. | 🟡 Some setup | — | — | 402 | **54** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | A Model Context Protocol (MCP) server that gives AI agents full access to your Trello boards — cards, lists, checklists, attachments, comments, custom fields, and workspaces — with built-in rate limiting, type safety, a… | 🟢 Easy | — | — | 448 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | The Source-Available Agent Control Plane for policy checks, approvals, and audit of the agent actions it mediates. | 🔴 Involved | — | — | 504 | **52** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | One control point for every AI call your company makes. | 🔴 Involved | — | — | 596 | **48** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Cost Tracking — token usage and USD cost across 40+ models Press: USC Viterbi News — Giving AI Agents the Keys? | 🟡 Some setup | — | — | 500 | **47** |
| 👀 **[IBM/mcp](https://github.com/IBM/mcp)** | A collection of Model Context Protocol (MCP) servers, MCP Clients and Developer Tools by IBM. | 🟡 Some setup | — | — | 423 | **42** |

**Also does this:** [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot), [getpaseo/paseo](https://github.com/getpaseo/paseo), [chen9965/shift](https://github.com/chen9965/shift), [QuantumNous/new-api](https://github.com/QuantumNous/new-api), [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [Nexting-ai/nexting](https://github.com/Nexting-ai/nexting), [AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness), [duriantaco/skylos](https://github.com/duriantaco/skylos), [Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote) *(+7 more)*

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

- Stars: **113,087** (+107.4/day over 5d)
- Health score: **93/100**
- Documentation score: **92/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-22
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

- Stars: **326,579** (+493.2/day over 5d)
- Health score: **89/100**
- Documentation score: **73/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

#### [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)

> A ~1.7 MB native / ~0.8 MB WASM pure-Rust headless 3D polyhedral modeling engine built for AI agents — CLI, WASM, and MCP server.

**Core problems it solves**

- **Agent runtime** — *go build --release -p sculta-server, compact static binary,*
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

- Stars: **35,676** (+999.2/day over 5d)
- Health score: **88/100**
- Documentation score: **64/100**
- License: GPL-3.0
- Language: Rust
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Cursor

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

- Stars: **49,276** (+949.2/day over 5d)
- Health score: **85/100**
- Documentation score: **73/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-22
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

- Stars: **3,781** (+160.0/day over 5d)
- Health score: **85/100**
- Documentation score: **75/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-22

</details>

## Billing

*Quota & usage management*

You cannot see how much quota is left, so you get blocked mid-task.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** | 用一个本地网关接入免费模型，也可以使用自己的账号或 API Key。 ZCode 需要匹配官方 4.0 客户端契约。 | 🟢 Turnkey · OOTB | ✅ | ✅ | 100.8k 🚀 +1145/d | **94** |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | WSL: on Windows, agents inside WSL distros are wired too, and their sessions counted. GitHub Copilot, Gemini (Code Assist), Antigravity (through your own agy CLI), Grok (SuperGrok) and more | 🟢 Turnkey | — | ✅ | 51.3k 🚀 +298/d | **92** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | Coding agent that runs in your terminal | 🟢 Turnkey | — | ✅ | 139.6k 🚀 +144/d | **89** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Codex API 服务集成 CLIProxyAPI，Codex Live WebRTC/sideband、Responses WebSocket 状态安全、canonical token accounting v2、Multi-Agent V2 兼容、Grok CLI 账号与 OAuth、Grok apply_patch 协议兼容，以及账号池错误分类与状态恢复边界参考其开源… runtimetarget: "antigravity"… | 🟢 Easy | — | — | 22.4k 🚀 +103/d | **84** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | v2.20.0-beta.16 - beta.19：新增单会话上下文切换（#417）、伴生子智能体适配器协议（#406）、Orca ACP 来源（PR #413）、模型统计路由变体对照（#392、PR #402）与意图预测行内刷新按钮（PR #404）；加固 Windows 更新器与免 TUN 代理（#399、PR #418），优化侧栏样式、SSH 流量与原生分支菜单 13… v2.20.0-beta.13：新增 WebDAV 第一阶… | 🟡 Some setup | — | ✅ | 7.1k 🚀 +75/d | **74** |
| ✅ **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | One-stop management for New API-compatible relay accounts: balances, usage, model prices, check-ins, API credentials, in-page testing, and channel/model sync & redirects | 🟡 Some setup | — | ✅ | 5.4k 🚀 +48/d | **69** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | DeepSeek Harness 0.3.0-rc.2 兼容适配 — engines.dsh 与可选 peerDependencies["@deepseek-ai/dsh"] 更新为 ^0.3.0-rc.2；真实 Agent 后台 ig5_open 保持原生 live-Agent 归属，浏览器工作台（isWorkbenchUi）无模型 turn 改为 IG5 本地作业表跟踪；… DeepSeek Harness 版本兼容 — 声明范围… | 🟢 Turnkey | — | — | 5.2k 🚀 +30/d | **68** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | glm/glm-4.7 (cheap backup, $0.6/1M) glm/glm-5.1 (Cheap backup, $0.6/1M) | 🔴 Involved | — | — | 33.6k 🚀 +23/d | **64** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 2026-12-22 ➖ UncensoredLabs — no longer free: DeepSeek V4.1 Flash 1017 Fast Abliterated, DeepSeek V4.1 Flash 1017 Abliterated, DeepSeek V4.1 Flash 1017 2026-12-22 ➖ Requesty — no longer free: inclusionAI Ling 3.1 Flash,… | 🟢 Easy | — | — | 1.4k 🚀 +13/d | **61** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | Agent skills that make AI agents genuinely good at building mobile apps — studied against the top-grossing apps, finished to a simulator-verified bar. | 🟢 Easy | — | — | 6.4k 🚀 +28/d | **56** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 额度用完，接着跑。 支持多账号的 Agent 检测到额度耗尽后，可以自动切到有额度的账号。也可以把当前会话移交给其他 Agent。 会话接着聊。 终端里聊到一半的会话，一键接着聊，也可以在「设置 → 会话」导入全部历史会话。 | 🟢 Easy | — | — | 1.4k 🚀 +12/d | **56** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | codex-auth is a command-line tool for switching Codex accounts. Local-only: With per-command --skip-api, the tool scans local ~/.codex/sessions//rollout-.jsonl files for usage data and skips team name refresh API calls. | 🟢 Easy | — | ✅ | 2.9k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | A relay for relays — aggregate scattered AI relay stations into one unified gateway | 🔴 Involved | — | — | 3.3k | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | 中文 — ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT， Codex 只负责执行。 | 🔴 Involved | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Juggle every Claude Code account from one terminal: switch in a keypress, track live 5h / 7d usage, auto-switch before a limit stops you, even hand a task to another account from inside Claude. | 🟢 Easy | — | — | 370 | **53** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis is a free, open-source macOS menu-bar app that reads the session logs your AI coding tools already write to disk and displays your tokens, costs, and subscription quotas. | 🟢 Easy | — | ✅ | 535 | **52** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | English · 简体中文 · 繁體中文 · 한국어 · 日本語 · Русский · Français Local token usage, API-equivalent cost (anthropic-builtin-2026-10-14), recent sessions, and output speed from Claude Code session logs. | 🟢 Easy | — | — | 351 | **52** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | 本地 API：为 Codex 连接提供多账号、调度策略及独立访问密钥，支持模型范围和 Token 上限控制。 模型与配置：按客户端能力选择模型。 | 🟡 Some setup | — | — | 547 | **51** |
| 🔹 **[Makson179/Bello](https://github.com/Makson179/Bello)** | Codex, Claude Code, OpenAI, Anthropic, OpenRouter, in any mix. | 🟢 Easy | — | — | 450 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 超标文档拆分（主文件留入口与判据，旧文件名都保留为入口）：lifecycle.md → lifecycle/stage-1…7，另有 provider-capabilities/、demand-sources/、playbooks/research/、playbooks/selection/、integrations/、cloudflare/ 子目录。 aaron-he-zhu/seo-geo-claude-skills（Apache… | 🟢 Easy | — | — | 326 | **51** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 免费开源的企业微信推送与个人微信通知网关（Server酱 / PushPlus 自托管替代）—— 一条 HTTP 请求，让 AI Agent 与自动化脚本的消息推送直达个人微信 | 🟡 Some setup | — | — | 463 | **49** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 轻量本地运行：macOS/Linux、Python 3.11+，运行时无第三方 Python 依赖；凭据目录 700、文件 600。 官方登录流程：浏览器授权、设备码、API key 输入和 token 续期由本机官方 codex 处理。 | 🔴 Involved | — | — | 983 | **45** |

**Also does this:** [kivio-app/kivio](https://github.com/kivio-app/kivio), [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform), [erickochen/purple](https://github.com/erickochen/purple)

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)

> 用一个本地网关接入免费模型，也可以使用自己的账号或 API Key。

**Core problems it solves**

- **Multi-account switching** — *ms 短动效，prefers-reduced-motion 下整体关闭。*
- **Quota & usage management** — *网关 受支持的宿主，并通过 GitHub 登录与本仓库的 Star 核验*
- **Automatic failover** — *Chat Completions、Responses 与 Anthropic Messages 三种线协议*
- **Multi-agent orchestration**
- **Workspace isolation** — *压缩整段上下文 可选接入本机 headroom 代理（默认 http://localhost:8787）重编码整段对话，默认关闭*
- **Model / provider routing** — *oom）、两族提示词档位、五个本地应答（建议模式只检查最后一条用户消息）、节省统计*
- **Multi-provider aggregation**
- **API gateway / proxy** — *客户端协议下验证（实测场景含 Start Plan 的 GLM-5.4 等模型）。*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 8/100)
- Out of the box: **yes**
- Non-programmer friendly: **yes**
- Platforms mentioned: macOS, Windows, Linux
- Turnkey. install via native installer / package; configure API key configuration; GUI application

**Facts**

- Stars: **100,794** (~1145.4/day lifetime average)
- Health score: **94/100**
- Documentation score: **60/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-12-22
- Works with: OpenCode, Cline / Roo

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

- Stars: **51,263** (+298.2/day over 5d)
- Health score: **92/100**
- Documentation score: **64/100**
- License: MIT
- Language: Go
- Last push: 2026-12-22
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

- Stars: **139,607** (+144.0/day over 5d)
- Health score: **89/100**
- Documentation score: **37/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-22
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

- Stars: **22,364** (+102.8/day over 5d)
- Health score: **84/100**
- Documentation score: **67/100**
- Language: Rust
- Last push: 2026-12-22
- Works with: Claude Code, Codex, OpenCode, Cursor, Copilot

#### [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)

> 13 种界面语言：支持简体中文、繁體中文、English、Français、日本語、한국어、Deutsch、Español、Русский、Tiếng Việt、Português (BR)、Türkçe 与 ไทย，覆盖侧栏、菜单、弹窗、设置与 Swarm 面板，不改动聊天正文与代码块；支持本地 custom-i18n.json 自定义词典热重载。

**Core problems it solves**

- **Multi-account switching** — *CSS；扩展原生搜索以匹配历史对话正文、代码块和终端命令；右侧概览解析任务步骤、展示进度条、子智能体状态与当前额度，并在后台会话完成时显示任务栏未读计数。*
- **Quota & usage management** — *ertools 管理页（也可从标题栏快捷浮窗打开），汇总桌面端与 agy CLI 用量，支持 16 种显示币种实时汇率与中文 万/亿 单位；可选通过共享目录或 SSH 汇总多台设备的统计数据，不同步聊天正文。*
- **Automatic failover** — *），顶部可选显示当前项目与 Git 分支栏（Beta）。*
- **Remote control**
- **Multi-agent orchestration** — *的问题，改为从本地会话记录还原真实增删行数与改动差异；无法获取行数时显示操作类型，不再误报 (+0 -0)*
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

- Stars: **7,126** (+74.8/day over 5d)
- Health score: **74/100**
- Documentation score: **57/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode

</details>

## Isolation & Parallelism

*Workspace isolation*

Parallel agents overwrite each other's files unless each gets its own checkout.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| ✅ **[chen9965/shift](https://github.com/chen9965/shift)** | An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace. | 🟢 Turnkey | — | ✅ | 1.4k 🚀 +66/d | **73** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods | 🟢 Easy | — | — | 35.2k 🚀 +19/d | **69** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 🎁 AionUi × Kimi Partnership : Free premium Kimi "Allegretto" plans ($39/mo · ¥199/mo value) for our contributors! | 🟢 Turnkey | — | — | 35k 🚀 +15/d | **66** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | PR checkout — wt switch pr:123 to jump straight to a PR's branch Dev server per worktree — hash_port template filter gives each worktree a unique port | 🟢 Turnkey · OOTB | ✅ | — | 13.1k 🚀 +7/d | **65** |
| ✅ **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | AI agents that learn YOUR coding patterns and generate matching code every time. | 🟢 Turnkey · OOTB | ✅ | — | 5k | **63** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | Emdash Classic is the open-source desktop app for running coding agents in parallel. | 🟢 Turnkey · OOTB | ✅ | — | 6.4k | **61** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | macOS / Windows 本地多 CLI 编排工作台 · 纯 Rust Agent 引擎 · 数字员工与自动化 完整桌面 GUI 比纯终端 CLI 更轻量 — 独立 kivio-agent-sdk 引擎仅 12.0 MiB，含完整桌面界面、Rust 核心与 OCR 的 macOS 安装包仅 32.6 MiB（解包 .app 82.0 MiB），体积不足 OpenCode 终端单文件（138 MiB）的 1/4、不足 Pi + N… | 🟢 Turnkey · OOTB | ✅ | ✅ | 692 | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | MoAI ADK is an open-source development kit that runs one workflow (read → plan → run → verify → audit → sync) inside Claude Code through a single shared moai skill, with local cards (moai card) as the work ledger. | 🟢 Turnkey · OOTB | ✅ | — | 1.3k | **59** |
| 🔹 **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Spec Kitty is an open-source CLI for turning product intent into a repo-native AI coding workflow: | 🟢 Turnkey | — | — | 1.8k | **58** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Cost-Conscious Composition — prompt-cache TTL (5-min default on API keys; on Claude subscriptions 1 hour for the main conversation but 5 minutes for subagents, unless you set subagentPrompt… Worktree base ref (v1.9.0; A… | 🟢 Turnkey | — | — | 1.8k | **57** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Stall detection — a warning after 120 s without output, stalled after 600 s Worktrees — run each task in its own git worktree on a the-pair/… branch, then commit and push from the inspector | 🟢 Easy | — | ✅ | 379 | **57** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Pane is a free, open-source app for running coding agents. Developers on any OS: Pane has desktop apps for Windows, macOS and Linux, and opens repos inside WSL | 🟢 Easy | — | ✅ | 751 | **56** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Each task gets its own git worktree, its own terminal and its own agent — so a dozen of them can run at the same time without ever touching each other's files. | 🟢 Turnkey | — | — | 342 | **55** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | Hand work to Claude Code or OpenAI Codex and pick it up again with the evidence intact. | 🟢 Easy | — | — | 944 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | aidevops.sh is a free, open-source AI DevOps framework and multi-harness operating layer — shipping a native OpenCode plugin alongside first-class integrations for Google Antigravity, Claude Code, Codex CLI, Grok Build… | 🟡 Some setup | — | — | 489 | **54** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 5–8 parallel tasks vs 1 previously 75% reduction in bug rates — due to detailed task breakdown before coding | 🔴 Involved | — | — | 8.5k | **50** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | Give Claude and Codex the same repo and let them try different fixes in separate Git worktrees. | 🔴 Involved | — | — | 981 | **47** |

**Also does this:** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents), [stablyai/orca](https://github.com/stablyai/orca), [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills), [getpaseo/paseo](https://github.com/getpaseo/paseo), [Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell), [felinics/Memoh](https://github.com/felinics/Memoh), [JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude), [crshdn/mission-control](https://github.com/crshdn/mission-control), [cordum-io/cordum](https://github.com/cordum-io/cordum), [skyelan1999/aide](https://github.com/skyelan1999/aide) *(+3 more)*

<details>
<summary><b>Why these tools — 5 detailed breakdowns</b></summary>

#### [chen9965/shift](https://github.com/chen9965/shift)

> An open-source coding agent harness for Claude Code, Codex, your terminal or a local workspace.

**Core problems it solves**

- **Multi-account switching** — *age (DPAPI / Keychain), web mode reads env vars — never plaintext config.*
- **Automatic failover** — *in OS encrypted storage (DPAPI / Keychain), web mode reads env vars — never plaintext config.*
- **Multi-agent orchestration** — *t setup), local web launcher & OS integrations*
- **Workspace isolation** — *isses and recount the costs.*
- **Usage analytics**
- **Skills & plugins** — *e HTML diagnostics rendered directly in chat*
- **Agent runtime** — *Shift · One bug, competing patches, independent tests.*
- **MCP support** — *ift · One bug, competing patches, independent tests.*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 18/100)
- Out of the box: no
- Non-programmer friendly: **yes**
- Quickest install: `npx skills add chen9965/shift`
- Platforms mentioned: macOS, Windows, Linux, Web
- Turnkey. install via npx one-liner, native installer / package; needs git clone (build from source), npm install/build; GUI application

**Facts**

- Stars: **1,392** (~66.3/day lifetime average)
- Health score: **73/100**
- Documentation score: **70/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-20
- Works with: Claude Code, Codex, OpenCode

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

- Stars: **35,169** (+18.6/day over 5d)
- Health score: **69/100**
- Documentation score: **67/100**
- License: MIT
- Language: Python
- Last push: 2026-12-22
- Works with: Claude Code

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

- Stars: **34,972** (+14.8/day over 5d)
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

- Stars: **13,099** (+6.6/day over 5d)
- Health score: **65/100**
- Documentation score: **55/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-22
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

- Stars: **5,006** (+1.2/day over 5d)
- Health score: **63/100**
- Documentation score: **72/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-11-24
- Works with: Claude Code, OpenCode

</details>

## Desktop UI

*GUI / desktop app*

Terminal-only tools shut out people who do not live in a shell.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | The open source coding agent. | 🟢 Turnkey · OOTB | ✅ | ✅ | 235.2k 🚀 +306/d | **90** |
| 🏆 **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | Push you to apply below 4.0/5. It will tell you not to. You can override it, and it will say so. Without an AI CLI: standalone Gemini, Ollama and OpenAI-compatible scripts evaluate a JD on their own. | 🟡 Some setup | — | — | 90k 🚀 +185/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | An agent harness that leaves the decisions to the model. | 🟢 Easy | — | ✅ | 14.2k 🚀 +279/d | **87** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | You need Node 20+, ffmpeg 7+ and Python 3.11+ (or uv); the agent installs the rest. 2026-11-12 · 33 new styles: 99 now, in 15 categories sorted by what the picture looks like, and the gallery in English and Chinese, wit… | 🟡 Some setup | — | ✅ | 31.9k 🚀 +286/d | **85** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | Everywhere you record. macOS, Windows, Linux (the desktop app on X11, Share in seconds. Clipy uploads while you record, so the link is ready | 🟢 Turnkey | — | — | 5k 🚀 +202/d | **84** |
| ✅ **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners. Repeated runs: the same 10 personas run twice cost $2.19 and $2.08; kept paths replayed on an unchanged build gave what they recorded 137 time… | 🟢 Easy | — | — | 5.2k 🚀 +59/d | **73** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Antigravity CLI support is experimental: it was tested against agy 1.5.1 and 1.5.2 on Windows 11, opencode support is experimental: it was tested on 1.19.5 and 2.2.0 only, and not in the | 🟢 Easy | — | ✅ | 9.6k 🚀 +46/d | **71** |
| ✅ **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MR Office is an AI office suite for real files: Word, Excel, PowerPoint and PDF, on the web and in a free desktop app, with an AI beside every document and live co-editing. | 🟢 Easy | — | ✅ | 4.8k 🚀 +57/d | **68** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | Questions on the map go to your own account, through the Claude Code CLI or Codex, which can read your code but not change it. | 🟢 Easy | — | — | 8.6k 🚀 +38/d | **64** |
| ✅ **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Bifrost is a high-performance AI gateway that unifies access to 23+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, and more) through a single OpenAI-compatible API. | 🟡 Some setup | — | — | 10.6k 🚀 +22/d | **64** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | Shares policy through git. Commit .cc-safety-net/ so clones and cloud sessions get the same rules. See Team setup. Embeds in your own tools. Call checkCommand from Node.js without installing the hook. See Library API. | 🟢 Turnkey · OOTB | ✅ | ✅ | 2.3k 🚀 +5/d | **61** |
| 🔹 **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Give Claude Code, Codex, OpenCode, or DeepSeek Harness a goal once. | 🟢 Easy | — | — | 1.9k | **57** |
| 🔹 **[SakanaAI/SakanaCode](https://github.com/SakanaAI/SakanaCode)** | An open-source coding agent built for extensibility. | 🟢 Turnkey | — | ✅ | 329 🚀 +27/d | **57** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | A free, open-source app to manage all your AI coding agents — desktop, CLI, or web. | 🟢 Turnkey | — | — | 526 | **56** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | An open-source call center where a voice model answers inbound calls, transfers them to human agents when needed, and runs outbound campaigns. | 🟡 Some setup | — | — | 1k 🚀 +6/d | **53** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | A coding agent for any model. | 🟢 Turnkey · OOTB | ✅ | — | 367 | **53** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 让 AI 编码助手直接操控编译器、调试器和通信总线，实现从代码生成到硬件验证的完整闭环。 | 🟢 Easy | — | — | 858 | **52** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model), [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), [nexu-io/open-design](https://github.com/nexu-io/open-design), [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [yetone/magpie](https://github.com/yetone/magpie), [affaan-m/ECC](https://github.com/affaan-m/ECC), [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [openbot-hub/openbot](https://github.com/openbot-hub/openbot), [saadkamal/opensky](https://github.com/saadkamal/opensky), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) *(+27 more)*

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

- Stars: **235,234** (+306.4/day over 5d)
- Health score: **90/100**
- Documentation score: **39/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-22
- Works with: OpenCode
- *Why it is seeded: Open-source terminal agent with broad provider support.*

#### [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)

> So I built the filter I&nbsp;needed.

**Core problems it solves**

- **Model / provider routing** — *s the same in longer words.*
- **API gateway / proxy** — *s the same in longer words.*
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

- Stars: **90,001** (+185.0/day over 5d)
- Health score: **90/100**
- Documentation score: **74/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-12-22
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

- Stars: **14,150** (+279.0/day over 5d)
- Health score: **87/100**
- Documentation score: **65/100**
- License: MIT
- Language: Python
- Last push: 2026-12-22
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

- Stars: **31,881** (+286.0/day over 5d)
- Health score: **85/100**
- Documentation score: **58/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-11-26
- Works with: Claude Code, Codex

#### [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)

> The open-source, AI-native screen recorder.

**Core problems it solves**

- **Mobile access**
- **Model / provider routing**
- **API gateway / proxy** — *he Gemini CLI extension with the same /watch command, generated from the Claude watch skill.*
- **MCP support** — *dex, or only the Clipy skill with --skill-only.*
- **Self-hostable** — *r AI agent eyes in 30 seconds*
- **GUI / desktop app** — *h: Clipy open source in 90 seconds*
- **Cross-agent support** — *Mentions Claude Code, Codex, Cursor, Gemini CLI*

**Getting it running**

- Setup: 🟢 **Turnkey** (friction 14/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `npm i -g @clipy/cli`
- Platforms mentioned: macOS, Windows, Linux, iOS, Android, Web
- Turnkey. install via npx one-liner, native installer / package; needs pnpm install/build; configure config file, server/reverse-proxy setup; one-click setup

**Facts**

- Stars: **5,014** (+202.2/day over 5d)
- Health score: **84/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: Rust
- Last push: 2026-12-10
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor

</details>

## Billing

*Billing & metering*

When several people share capacity, usage must be measured and charged accurately.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Switch API providers in one click and manage MCP, Skills, and Prompts in one place — no more hand-editing JSON / TOML / YAML config files. | 🟢 Easy | — | — | 163.2k 🚀 +225/d | **94** |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand. | 🟢 Easy | — | — | 83.5k 🚀 +180/d | **92** |
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES · 🇪🇬 العربية | 🟢 Easy | — | ✅ | 13.1k 🚀 +176/d | **88** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | 244 pixel art effects and animations, every one a small piece of code. Seeded everything. | 🟢 Turnkey · OOTB | ✅ | — | 13.7k 🚀 +112/d | **79** |
| ✅ **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Automated Gameplay Trailer (openmotion_game_trailer) — Records three real 5-second headless gameplay clips at 1280×720 (or 720×1280 for portrait games), composes an editable ~19-second titl… Headless Chromium Playtestin… | 🟢 Easy | — | — | 7.4k 🚀 +71/d | **75** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | AI API Gateway Platform for Subscription Quota Distribution Models: for TypeSafe accounts, public models are the keys of credentials.model_mapping (an empty mapping defaults to jev-latest, which /v1/models also returns… | 🟡 Some setup | — | — | 47.9k 🚀 +57/d | **73** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Go uses the bundled skylos-go engine (included in Linux, macOS 12+, and Windows wheels; elsewhere skylos doctor prints the build command). CLI Output Modes — formats, TUI, and exit codes | 🟡 Some setup | — | — | 967 | **56** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 直接找：接口一览 ｜ 五分钟上手 ｜ 易支付协议兼容接入 ｜ 到账账号与收款分配 ｜ 微信支付开通与拉起 ｜ 文档目录 ｜ 常见问题 | 🟢 Easy | — | — | 737 🚀 +9/d | **56** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | An MCP server that enables AI assistants like Claude to interact with Odoo ERP systems. | 🟡 Some setup | — | — | 425 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | Comp AI CRM is an open source, CRM designed for AI agents. Under Authorised redirect URIs, add http://localhost:3001/api/auth/callback/google. | 🔴 Involved | — | — | 12.5k 🚀 +8/d | **49** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 这是一个运行了一年的 context infrastructure 系统的完整结构。主要价值是作为 reference implementation，让你看到系统长什么样、数据如何流动、记忆如何积累。 | 🟡 Some setup | — | — | 916 | **49** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | A comprehensive Model Context Protocol (MCP) server for QuickBooks Online OAuth 2.0 Authentication - Secure token-based authentication | 🔴 Involved | — | — | 480 | **48** |

**Also does this:** [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness), [PopostAI/popost](https://github.com/PopostAI/popost), [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools), [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice), [wangzan101/Mika](https://github.com/wangzan101/Mika), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [Tencent/LoopForge](https://github.com/Tencent/LoopForge), [decolua/9router](https://github.com/decolua/9router), [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter), [marcusquinn/aidevops](https://github.com/marcusquinn/aidevops), [Licoy/Quosparr](https://github.com/Licoy/Quosparr), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite) *(+2 more)*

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

- Stars: **163,156** (+225.0/day over 5d)
- Health score: **94/100**
- Documentation score: **78/100**
- License: MIT
- Language: Rust
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Copilot
- *Why it is seeded: The incumbent all-in-one provider/account switcher for Claude Code, Codex and friends.*

#### [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> An agent skill that draws diagrams as one self-contained HTML + SVG file, in your brand.

**Core problems it solves**

- **Parallel execution** — *board a brand once, save the result as a named profile, then add a .diagram-design marker containing profile: to each client project.*
- **Billing & metering** — *o; Dependency covers arc diagram and problem investigation.*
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

- Stars: **83,501** (+180.2/day over 5d)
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

- Stars: **13,126** (+176.2/day over 5d)
- Health score: **88/100**
- Documentation score: **73/100**
- License: MIT
- Language: Python
- Last push: 2026-12-21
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

- Stars: **13,665** (+112.2/day over 5d)
- Health score: **79/100**
- Documentation score: **42/100**
- License: MIT
- Language: JavaScript
- Last push: 2026-11-13
- Works with: Claude Code

#### [nexu-io/opengame](https://github.com/nexu-io/opengame)

> English · 简体中文 · 日本語

**Core problems it solves**

- **Model / provider routing** — *AAA-grade 3D & shader ambition with **Claude Fable 5.2**, **Opus**, **Codex**, and **Gemini**.*
- **Billing & metering** — *scrapers to deliver three final parcels in 90 seconds.*
- **Agent runtime** — *key setup required — open **https://apps.open-design.ai** to create, remix, playtest, and publish games and media directly with the hosted **Super Ag…*
- **MCP support** — *The First Super Game Agent — Ship Your First $100K Game*
- **Self-hostable** — */apps.open-design.ai** to create, remix, playtest, and publish games and media directly with the hosted **Super Agent** in your browser.*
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

- Stars: **7,446** (+70.6/day over 5d)
- Health score: **75/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: TypeScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Crush, Droid

</details>

## Failover

*Automatic failover*

When one account or provider dies, work should continue on the next one instead of stopping.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost is a social content remake and creation Skill for 20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. | 🟢 Turnkey · OOTB | ✅ | ✅ | 8.5k 🚀 +257/d | **85** |
| ✅ **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | The agent skills I use every day, cleaned up so anyone can use them. | 🟡 Some setup | — | — | 5.4k 🚀 +127/d | **73** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | An agent skill that finds where a photo was taken — and shows its work. Checkpoints: the 171 sites that pass the horizon test should include intercity bridge segments near the answer; the skyline fit covers 14,372 camer… | 🟢 Turnkey | — | — | 8.8k 🚀 +26/d | **69** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Each hook is approved. Codex stores each approval as a trusted_hash under [hooks.state]. Approving them in an interactive codex session is expected to write these (inferred: the #345 check… Subagents get sharper context… | 🟡 Some setup | — | — | 5.6k | **55** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 2.5-Flash: gemini-2.0-flash, gemini-2.5-flash, gemini-2.5-flash-lite Set start command: uvicorn src.proxy_app.main:app --host 0.0.0.0 --port $PORT | 🔴 Involved | — | — | 567 | **49** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim. | 🟡 Some setup | — | — | 8.1k | **44** |
| 👀 **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Three skills and two hooks that save, search, and restore your conversation context, so you can pick up exactly where you left off. | 🔴 Involved | — | — | 532 | **39** |

**Also does this:** [farion1231/cc-switch](https://github.com/farion1231/cc-switch), [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall), [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX), [future-agi/future-agi](https://github.com/future-agi/future-agi), [nexu-io/opengame](https://github.com/nexu-io/opengame), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [maximhq/bifrost](https://github.com/maximhq/bifrost), [nejib1/Free-LLM](https://github.com/nejib1/Free-LLM), [AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness), [routatic/proxy](https://github.com/routatic/proxy), [yanstd888/9routerx](https://github.com/yanstd888/9routerx) *(+5 more)*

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

- Stars: **8,465** (~256.5/day lifetime average)
- Health score: **85/100**
- Documentation score: **45/100**
- License: NOASSERTION
- Language: TypeScript
- Last push: 2026-12-22
- Works with: Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot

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

- Stars: **5,368** (+126.8/day over 5d)
- Health score: **73/100**
- Documentation score: **25/100**
- License: MIT
- Language: Python
- Last push: 2026-12-14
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

- Stars: **8,821** (+25.6/day over 5d)
- Health score: **69/100**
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

- Stars: **5,616** (+2.0/day over 5d)
- Health score: **55/100**
- Documentation score: **81/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-10-17
- Works with: Claude Code, Codex, Gemini CLI, Cursor, Copilot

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

- Stars: **567** (+0.0/day over 5d)
- Health score: **49/100**
- Documentation score: **70/100**
- License: NOASSERTION
- Language: Python
- Last push: 2026-12-02
- Works with: Claude Code, Gemini CLI, OpenCode, Cursor

</details>

## Analytics

*Usage analytics*

You want to know where tokens and money actually went.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES | 🟡 Some setup | — | — | 5.2k 🚀 +327/d | **81** |
| ✅ **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Set your client's base URL to http://localhost:3000/v1 for OpenAI-compatible clients and use the New API-issued key. Add a channel with your upstream API key, available models, and group assignment; run a channel test. | 🔴 Involved | — | — | 54k 🚀 +64/d | **71** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Research → Ideation → Swipe → Build → Test → Review → Pull Request — fully automated. | 🔴 Involved | — | — | 2.2k | **53** |
| 🔹 **[AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops)** | AgentOps helps developers build, evaluate, and monitor AI agents. Comprehensive Observability: Track your AI agents' performance, user interactions, and API usage. | 🟢 Easy · OOTB | ✅ | — | 6k 🚀 +4/d | **51** |

**Also does this:** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute), [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills), [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), [langfuse/langfuse](https://github.com/langfuse/langfuse), [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools), [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), [qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub), [Tencent/LoopForge](https://github.com/Tencent/LoopForge), [decolua/9router](https://github.com/decolua/9router), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [leepokai/Codync](https://github.com/leepokai/Codync), [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) *(+7 more)*

<details>
<summary><b>Why these tools — 4 detailed breakdowns</b></summary>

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

- Stars: **5,230** (~326.9/day lifetime average)
- Health score: **81/100**
- Documentation score: **56/100**
- License: MIT
- Language: HTML
- Last push: 2026-12-20
- Works with: Claude Code, Codex, Cursor, Droid

#### [QuantumNous/new-api](https://github.com/QuantumNous/new-api)

> An AI gateway for models, applications, and agents

**Core problems it solves**

- **Model / provider routing**
- **API gateway / proxy** — *ure container variables in Compose's environment or env_file; copying .env.example alone does not inject variables into the container.*
- **Usage analytics** — *DeepSeek, Qwen, and other compatible services.*
- **Skills & plugins** — *plugin installation states, usage, prices, and costs shown below are simulated data.*
- **Security & isolation** — *Asynchronous tasks Extend image, video, and other task APIs with JavaScript plugins, including task status and output retrieval Web console Configure…*
- **Self-hostable**
- **GUI / desktop app** — *Go module for protocol DTOs and conversions*

**Getting it running**

- Setup: 🔴 **Involved** (friction 100/100)
- Out of the box: no
- Non-programmer friendly: no
- Quickest install: `docker run --name new-api -d --restart unless-stopped \`
- Platforms mentioned: Linux, Web
- Involved setup. needs docker compose up, docker run; configure API key configuration, OAuth login flow; GUI application

**Facts**

- Stars: **53,986** (+63.8/day over 5d)
- Health score: **71/100**
- Documentation score: **75/100**
- License: AGPL-3.0
- Language: Go
- Last push: 2026-12-22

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

- Stars: **2,166** (+0.4/day over 5d)
- Health score: **53/100**
- Documentation score: **73/100**
- License: MIT
- Language: TypeScript
- Last push: 2026-12-01
- Works with: Droid

#### [AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops)

> AgentOps helps developers build, evaluate, and monitor AI agents.

**Core problems it solves**

- **Multi-agent orchestration** — *All decorators support: - Input/Output Recording - Exception Handling - Async/await functions - Generator functions - Custom attributes and names ##…*
- **Usage analytics**
- **Self-hostable** — *n replays in 2 lines of code*

**Getting it running**

- Setup: 🟢 **Easy** (friction 31/100)
- Out of the box: **yes**
- Non-programmer friendly: no
- Quickest install: `pip install agentops`
- Easy. install via pip install; needs npm install/build; configure API key configuration

**Facts**

- Stars: **6,029** (+4.4/day over 5d)
- Health score: **51/100**
- Documentation score: **53/100**
- License: MIT
- Language: Python
- Last push: 2026-06-25

</details>

## Providers

*Multi-provider aggregation*

Many subscriptions and API keys are scattered; you want one endpoint for all of them.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Your infrastructure. One Docker deployment for the Console, Gateway, and Runner. | 🟡 Some setup | — | — | 4.8k 🚀 +19/d | **60** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | route Claude Code requests through multiple upstream providers (OpenCode Go, OpenCode Zen, and AWS Bedrock) with automatic model selection and format transformation. | 🟢 Easy | — | — | 984 | **55** |
| 🔹 **[erickochen/purple](https://github.com/erickochen/purple)** | purple is a free, open-source terminal SSH manager and SSH config editor in Rust for macOS and Linux that keeps ~/.ssh/config in sync with 18 cloud providers, monitors live SSH tunnels and manages Docker and Podman cont… | 🟢 Easy | — | ✅ | 825 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | Coordinate multiple agents through channels, threaded conversations, task boards, and channel-scoped teams. | 🟡 Some setup | — | — | 591 | **41** |

**Also does this:** [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model), [sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite), [alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)

<details>
<summary><b>Why these tools — 4 detailed breakdowns</b></summary>

#### [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)

> The unified interface for agent harnesses.

**Core problems it solves**

- **Model / provider routing**
- **Multi-provider aggregation** — *The unified interface for agent harnesses.*
- **Session persistence** — *s, retrieve results, and switch harnesses through one API.*
- **MCP support** — *, and you can tap an answer or reply in your own words.*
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

- Stars: **4,788** (+19.0/day over 5d)
- Health score: **60/100**
- Documentation score: **64/100**
- License: Apache-2.0
- Language: Python
- Last push: 2026-12-22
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

- Stars: **825** (+1.6/day over 5d)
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

- Stars: **591** (~3.1/day lifetime average)
- Health score: **41/100**
- Documentation score: **48/100**
- License: MIT
- Language: Go
- Last push: 2026-09-13
- Works with: Claude Code, Codex, OpenCode

</details>

## Security

*Security & isolation*

Agents run arbitrary code and hold credentials; blast radius must be contained.

| Tool | What it does | Setup | OOTB | Non-dev | Stars | Score |
| --- | --- | --- | --- | :---: | --- | :---: |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | Open AI agents and connect your client. The runner opens an outbound TLS WebSocket and exposes no inbound listener. | 🟢 Easy | — | — | 470 | **52** |
| 🔹 **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | aide, AI+IDE. Self-hosted AI workspace for developers and engineers. Bring your own models, work with local or SSH projects, and automate coding and project workflows with AI agents, plugins, skills, and MCP. Keep your… | 🟡 Some setup | — | — | 610 🚀 +7/d | **51** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | Pro Workflow gives Claude Code a searchable record of your coding decisions. Run /pro-workflow:learn save in Claude Code. | 🟡 Some setup | — | — | 3k | **50** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | Tag local AI agents into Slack threads, with local execution, visible progress, approvals, audit trails, and pluggable agent runtimes. | 🟡 Some setup | — | — | 450 | **41** |

**Also does this:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill), [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go), [wangzan101/Mika](https://github.com/wangzan101/Mika), [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates), [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory), [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote), [slopus/happy](https://github.com/slopus/happy), [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou), [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain), [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha), [leepokai/Codync](https://github.com/leepokai/Codync), [simplexai-labs/linger](https://github.com/simplexai-labs/linger) *(+6 more)*

<details>
<summary><b>Why these tools — 4 detailed breakdowns</b></summary>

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
- Last push: 2026-12-22
- Works with: Codex, Cursor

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

- Stars: **610** (+6.6/day over 5d)
- Health score: **51/100**
- Documentation score: **58/100**
- License: MIT
- Language: Go
- Last push: 2026-12-22
- Works with: Claude Code, Codex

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

- Stars: **2,995** (+0.2/day over 5d)
- Health score: **50/100**
- Documentation score: **30/100**
- Language: JavaScript
- Last push: 2026-12-12
- Works with: Claude Code, Codex, Cursor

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

- Stars: **450** (+0.0/day over 5d)
- Health score: **41/100**
- Documentation score: **53/100**
- License: NOASSERTION
- Language: JavaScript
- Last push: 2026-07-10
- Works with: Claude Code, Codex, OpenCode

</details>

---

## Cross-listed tools

These tools solve problems in more than one area, so they appear under several headings. Each is described in full only under its primary category.

| Tool | Primary | Also listed under |
| --- | --- | --- |
| **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | Mobile | Isolation & Parallelism, Memory & Sessions |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | Billing | Desktop UI, Failover |
| **[Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)** | Billing | Desktop UI, Providers |
| **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Mobile | Desktop UI, Memory & Sessions |
| **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Self-hosting & Gateways | Desktop UI, Parallelism |
| **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | Mobile | Analytics, Desktop UI |
| **[stablyai/orca](https://github.com/stablyai/orca)** | Mobile | Isolation & Parallelism, Parallelism |
| **[yetone/magpie](https://github.com/yetone/magpie)** | Billing | Desktop UI |
| **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | Parallelism | Security |
| **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | Billing | Isolation & Parallelism |
| **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | Parallelism | Analytics, Self-hosting & Gateways |
| **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Desktop UI | Parallelism |
| **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Self-hosting & Gateways | Desktop UI, Parallelism |
| **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | Mobile | Memory & Sessions, Parallelism |
| **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | Memory & Sessions | Analytics, Parallelism |
| **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | Mobile | Billing, Desktop UI |
| **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | Mobile | Security, Self-hosting & Gateways |
| **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | Mobile | Desktop UI, Failover |
| **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | Mobile | Desktop UI, Isolation & Parallelism |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | Mobile | Desktop UI |
| **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | Self-hosting & Gateways | Desktop UI, Failover |
| **[PopostAI/popost](https://github.com/PopostAI/popost)** | Failover | Billing |
| **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | Self-hosting & Gateways | Failover, Memory & Sessions |
| **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | Billing | Billing, Desktop UI |
| **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | Mobile | Desktop UI, Self-hosting & Gateways |
| **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | Analytics | Parallelism |
| **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Mobile | Billing, Desktop UI |
| **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Billing | Parallelism |
| **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | Mobile | Isolation & Parallelism, Parallelism |
| **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | Mobile | Isolation & Parallelism, Self-hosting & Gateways |
| **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | Mobile | Billing, Security |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | Self-hosting & Gateways | Analytics, Parallelism |
| **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | Billing | Desktop UI, Failover |
| **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | Billing | Analytics, Failover |
| **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | Billing | Analytics, Failover |
| **[chen9965/shift](https://github.com/chen9965/shift)** | Isolation & Parallelism | Parallelism, Self-hosting & Gateways |
| **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | Desktop UI | Parallelism |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | Analytics | Desktop UI, Self-hosting & Gateways |
| **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | Isolation & Parallelism | Parallelism, Security |
| **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | Billing | Analytics, Billing |
| **[qybaihe/bla](https://github.com/qybaihe/bla)** | Self-hosting & Gateways | Parallelism |
| **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | Billing | Desktop UI, Self-hosting & Gateways |
| **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | Memory & Sessions | Desktop UI, Security |
| **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | Mobile | Security, Self-hosting & Gateways |
| **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | Self-hosting & Gateways | Memory & Sessions, Parallelism |
| **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | Self-hosting & Gateways | Analytics, Billing |
| **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | Isolation & Parallelism | Desktop UI, Parallelism |
| **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | Memory & Sessions | Desktop UI |
| **[slopus/happy](https://github.com/slopus/happy)** | Mobile | Security |
| **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | Mobile | Desktop UI, Security |
| **[decolua/9router](https://github.com/decolua/9router)** | Billing | Analytics, Billing |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | Desktop UI | Failover |
| **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | Mobile | Parallelism, Security |
| **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | Mobile | Analytics, Security |
| **[leepokai/Codync](https://github.com/leepokai/Codync)** | Mobile | Analytics, Security |
| **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | Mobile | Desktop UI, Security |
| **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | Mobile | Isolation & Parallelism, Parallelism |
| **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | Billing | Desktop UI, Failover |
| **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | Providers | Billing |
| **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | Mobile | Analytics, Parallelism |
| **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | Self-hosting & Gateways | Desktop UI, Parallelism |
| **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | Isolation & Parallelism | Billing, Parallelism |
| **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | Mobile | Parallelism |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | Self-hosting & Gateways | Desktop UI, Parallelism |
| **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | Parallelism | Desktop UI |
| **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Isolation & Parallelism | Parallelism |
| **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | Mobile | Security, Self-hosting & Gateways |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | Desktop UI | Failover, Self-hosting & Gateways |
| **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | Isolation & Parallelism | Parallelism, Security |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | Memory & Sessions | Desktop UI, Parallelism |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | Self-hosting & Gateways | Parallelism |
| **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | Memory & Sessions | Parallelism |
| **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | Isolation & Parallelism | Analytics, Desktop UI |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | Memory & Sessions | Isolation & Parallelism |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Billing | Self-hosting & Gateways |
| **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | Isolation & Parallelism | Desktop UI, Mobile |
| **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | Billing | Billing |
| **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | Desktop UI | Parallelism |
| **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Mobile | Security, Self-hosting & Gateways |
| **[JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)** | Mobile | Isolation & Parallelism, Memory & Sessions |
| **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Failover | Parallelism |
| **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | Memory & Sessions | Parallelism, Security |
| **[routatic/proxy](https://github.com/routatic/proxy)** | Providers | Desktop UI, Failover |
| **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Memory & Sessions | Analytics, Parallelism |
| **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | Isolation & Parallelism | Mobile, Parallelism |
| **[cita-777/metapi](https://github.com/cita-777/metapi)** | Billing | Analytics, Self-hosting & Gateways |
| **[erickochen/purple](https://github.com/erickochen/purple)** | Providers | Billing |
| **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | Isolation & Parallelism | Analytics, Billing |
| **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | Memory & Sessions | Security, Self-hosting & Gateways |
| **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | Self-hosting & Gateways | Desktop UI, Failover |
| **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | Billing | Parallelism |
| **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | Analytics | Isolation & Parallelism, Self-hosting & Gateways |
| **[labsai/EDDI](https://github.com/labsai/EDDI)** | Memory & Sessions | Desktop UI, Self-hosting & Gateways |
| **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | Billing | Mobile |
| **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | Memory & Sessions | Desktop UI, Security |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | Memory & Sessions | Desktop UI, Parallelism |
| **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Memory & Sessions | Parallelism |
| **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | Self-hosting & Gateways | Isolation & Parallelism |
| **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | Memory & Sessions | Desktop UI, Parallelism |
| **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | Billing | Billing, Desktop UI |
| **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | Mobile | Parallelism |
| **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | Security | Isolation & Parallelism, Self-hosting & Gateways |
| **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | Billing | Billing, Providers |
| **[Makson179/Bello](https://github.com/Makson179/Bello)** | Billing | Parallelism |
| **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | Billing | Analytics |
| **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | Mobile | Billing, Failover |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | Mobile | Parallelism |
| **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | Billing | Failover |
| **[trycompai/crm](https://github.com/trycompai/crm)** | Billing | Failover |
| **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | Failover | Desktop UI, Self-hosting & Gateways |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Memory & Sessions | Parallelism |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | Billing | Desktop UI |
| **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | Parallelism | Providers |
| **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Self-hosting & Gateways | Analytics, Failover |
| **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | Mobile | Isolation & Parallelism, Parallelism |
| **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | Self-hosting & Gateways | Analytics, Billing |
| **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | Memory & Sessions | Isolation & Parallelism, Parallelism |
| **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | Billing | Failover, Self-hosting & Gateways |
| **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | Memory & Sessions | Isolation & Parallelism, Parallelism |
| **[IBM/mcp](https://github.com/IBM/mcp)** | Self-hosting & Gateways | Parallelism |
| **[solo-agent/solo](https://github.com/solo-agent/solo)** | Providers | Memory & Sessions, Parallelism |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | Memory & Sessions | Parallelism |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | Failover | Memory & Sessions |

---

## ⚔️ Challengers

A challenger covers an incumbent's ground and is rising, but has **not** yet met the bar for retirement — either it misses some of the incumbent's capabilities, or its traction is still far behind. These are the pairs to watch: they are where the next elimination is most likely to come from.

| Incumbent | Challenger | Coverage | Traction gap |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | 0.31x the stars (51,263 vs 163,156) |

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
| **[AVIDS2/memorix](https://github.com/avids2/memorix)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.42x the stars (68,693 vs 1,004) | 🤖 auto (high) |
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 22.13x the stars (7,126 vs 322) | 🤖 auto (high) |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[Ebony-Vinyl/dsh-our-free-model](https://github.com/ebony-vinyl/dsh-our-free-model)** | 37.08x the stars (100,794 vs 2,718) | 🤖 auto (high) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 91.55x the stars (34,972 vs 382) | 🤖 auto (high) |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 249.09x the stars (113,087 vs 454) | 🤖 auto (high) |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[Ebony-Vinyl/dsh-our-free-model](https://github.com/ebony-vinyl/dsh-our-free-model)** | 102.12x the stars (100,794 vs 987) | 🤖 auto (high) |
| **[Pimzino/spec-workflow-mcp](https://github.com/pimzino/spec-workflow-mcp)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 75.91x the stars (326,579 vs 4,302) | 🤖 auto (high) |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 70.91x the stars (53,960 vs 761) | 🤖 auto (high) |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.26x the stars (68,693 vs 3,391) | 🤖 auto (high) |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-skill)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 106.01x the stars (53,960 vs 509) | 🤖 auto (high) |
| **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 149.47x the stars (53,960 vs 361) | 🤖 auto (high) |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 99.35x the stars (34,972 vs 352) | 🤖 auto (high) |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.89x the stars (28,624 vs 5,848) | 🤖 auto (high) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 13.90x the stars (53,960 vs 3,881) | 🤖 auto (high) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 251.99x the stars (326,579 vs 1,296) | 🤖 auto (high) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 48.12x the stars (18,479 vs 384) | 🤖 auto (high) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 70.79x the stars (275,355 vs 3,890) | 🤖 auto (high) |
| **[google/artemis](https://github.com/google/artemis)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 4.96x the stars (95,584 vs 19,275) | 🤖 auto (high) |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 14.14x the stars (53,960 vs 3,816) | 🤖 auto (high) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 54.31x the stars (28,624 vs 527) | 🤖 auto (high) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 165.02x the stars (53,960 vs 327) | 🤖 auto (high) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 192.32x the stars (113,087 vs 588) | 🤖 auto (high) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 517.56x the stars (326,579 vs 631) | 🤖 auto (high) |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/soduwork)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 3.68x the stars (38,460 vs 10,437) | 🤖 auto (high) |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 21.25x the stars (34,972 vs 1,646) | 🤖 auto (high) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 277.47x the stars (326,579 vs 1,177) | 🤖 auto (high) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 38.29x the stars (22,364 vs 584) | 🤖 auto (high) |
| **[robzilla1738/harness-terminal](https://github.com/robzilla1738/harness-terminal)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 8.89x the stars (2,774 vs 312) | 🤖 auto (high) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 413.39x the stars (326,579 vs 790) | 🤖 auto (high) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 57.02x the stars (28,624 vs 502) | 🤖 auto (high) |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 13.24x the stars (18,479 vs 1,396) | 🤖 auto (high) |
| **[yc-software/qm](https://github.com/yc-software/qm)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.56x the stars (326,579 vs 16,693) | 🤖 auto (high) |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.95x the stars (22,364 vs 7,569) | 🤖 auto (high) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.17x the stars (68,693 vs 3,099) | 🤖 auto (medium) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 76.16x the stars (95,584 vs 1,255) | 🤖 auto (medium) |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 71.09x the stars (53,960 vs 759) | 🤖 auto (medium) |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 7.14x the stars (17,233 vs 2,415) | 🤖 auto (medium) |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.56x the stars (68,693 vs 1,002) | 🤖 auto (medium) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 138.77x the stars (68,693 vs 495) | 🤖 auto (medium) |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 97.78x the stars (38,918 vs 398) | 🤖 auto (medium) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 6.00x the stars (53,960 vs 8,989) | 🤖 auto (medium) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 4.60x the stars (53,960 vs 11,742) | 🤖 auto (medium) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 51.29x the stars (53,960 vs 1,052) | 🤖 auto (medium) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 11.27x the stars (53,960 vs 4,788) | 🤖 auto (medium) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.90x the stars (1,606 vs 553) | 🤖 auto (medium) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 22.27x the stars (53,960 vs 2,423) | 🤖 auto (medium) |
| **[Leonxlnx/earshot](https://github.com/leonxlnx/earshot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 42.76x the stars (326,579 vs 7,637) | 🤖 auto (medium) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 108.86x the stars (326,579 vs 3,000) | 🤖 auto (medium) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.10x the stars (8,645 vs 430) | 🤖 auto (medium) |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 680.37x the stars (326,579 vs 480) | 🤖 auto (medium) |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/projectatlas)** | **[chen9965/shift](https://github.com/chen9965/shift)** | 2.68x the stars (1,392 vs 519) | 🤖 auto (medium) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.32x the stars (751 vs 324) | 🤖 auto (high) |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.58x the stars (326,579 vs 16,680) | 🤖 auto (high) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 75.99x the stars (68,693 vs 904) | 🤖 auto (medium) |
| **[oracle/mcp](https://github.com/oracle/mcp)** | **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | 2.17x the stars (1,078 vs 496) | 🤖 auto (high) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.43x the stars (2,774 vs 1,140) | 🤖 auto (high) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.68x the stars (33,615 vs 7,184) | 🤖 auto (medium) |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/ryze-ai-adgent/open-seo-mcp-claude-skills)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 24.94x the stars (326,579 vs 13,092) | 🤖 auto (medium) |
| **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.93x the stars (53,960 vs 27,888) | 🤖 auto (high) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.87x the stars (53,960 vs 28,902) | 🤖 auto (high) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.86x the stars (1,097 vs 589) | 🤖 auto (high) |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 28.96x the stars (17,233 vs 595) | 🤖 auto (medium) |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | **[chen9965/shift](https://github.com/chen9965/shift)** | 1.87x the stars (1,392 vs 744) | 🤖 auto (medium) |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | 1.63x the stars (607 vs 373) | 🤖 auto (medium) |
| **[LeoYeAI/talewell](https://github.com/leoyeai/talewell)** | **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 1.37x the stars (751 vs 548) | 🤖 auto (medium) |
| **[DeusData/codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 1.37x the stars (68,693 vs 50,263) | 🤖 auto (medium) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | **[felinics/Memoh](https://github.com/felinics/memoh)** | 8.30x the stars (2,855 vs 344) | 🤖 auto (medium) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.12x the stars (1,139 vs 537) | 🤖 auto (medium) |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/seo-promt-master)** | **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 1.23x the stars (751 vs 612) | 🤖 auto (medium) |

### Retired tools

| Tool | Category | Stars | Status | Note |
| --- | --- | --- | --- | --- |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | memory-sessions | 50.3k | 🔻 Superseded | 1.37x the stars (68,693 vs 50,263) |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | parallelism | 28.9k | 🔻 Superseded | 1.87x the stars (53,960 vs 28,902) |
| **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | parallelism | 27.9k | 🔻 Superseded | 1.93x the stars (53,960 vs 27,888) |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 19.3k | 🔻 Superseded | 4.96x the stars (95,584 vs 19,275) |
| **[yc-software/qm](https://github.com/yc-software/qm)** | self-hosting-gateways | 16.7k | 🔻 Superseded | 19.56x the stars (326,579 vs 16,693) |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | self-hosting-gateways | 16.7k | 🔻 Superseded | 19.58x the stars (326,579 vs 16,680) |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | self-hosting-gateways | 13.1k | 🔻 Superseded | 24.94x the stars (326,579 vs 13,092) |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | parallelism | 11.7k | 🔻 Superseded | 4.60x the stars (53,960 vs 11,742) |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | mobile | 10.4k | 🔻 Superseded | 3.68x the stars (38,460 vs 10,437) |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | parallelism | 9k | 🔻 Superseded | 6.00x the stars (53,960 vs 8,989) |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | self-hosting-gateways | 7.6k | 🔻 Superseded | 42.76x the stars (326,579 vs 7,637) |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.6k | 🔻 Superseded | 2.95x the stars (22,364 vs 7,569) |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.2k | 🔻 Superseded | 4.68x the stars (33,615 vs 7,184) |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.8k | 🔻 Superseded | 4.89x the stars (28,624 vs 5,848) |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | parallelism | 4.8k | 🔻 Superseded | 11.27x the stars (53,960 vs 4,788) |
| **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | self-hosting-gateways | 4.3k | 🔻 Superseded | 75.91x the stars (326,579 vs 4,302) |
| **[golutra/golutra](https://github.com/golutra/golutra)** | mobile | 3.9k | 🔻 Superseded | 70.79x the stars (275,355 vs 3,890) |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | parallelism | 3.9k | 🔻 Superseded | 13.90x the stars (53,960 vs 3,881) |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | parallelism | 3.8k | 🔻 Superseded | 14.14x the stars (53,960 vs 3,816) |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | memory-sessions | 3.4k | 🔻 Superseded | 20.26x the stars (68,693 vs 3,391) |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | memory-sessions | 3.1k | 🔻 Superseded | 22.17x the stars (68,693 vs 3,099) |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | self-hosting-gateways | 3k | 🔻 Superseded | 108.86x the stars (326,579 vs 3,000) |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 Superseded | 37.08x the stars (100,794 vs 2,718) |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | parallelism | 2.4k | 🔻 Superseded | 22.27x the stars (53,960 vs 2,423) |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | memory-sessions | 2.4k | 🔻 Superseded | 7.14x the stars (17,233 vs 2,415) |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | isolation-parallelism | 1.6k | 🔻 Superseded | 21.25x the stars (34,972 vs 1,646) |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | parallelism | 1.4k | 🔻 Superseded | 13.24x the stars (18,479 vs 1,396) |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | self-hosting-gateways | 1.3k | 🔻 Superseded | 251.99x the stars (326,579 vs 1,296) |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 Superseded | 76.16x the stars (95,584 vs 1,255) |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | self-hosting-gateways | 1.2k | 🔻 Superseded | 277.47x the stars (326,579 vs 1,177) |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 Superseded | 2.43x the stars (2,774 vs 1,140) |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | parallelism | 1.1k | 🔻 Superseded | 51.29x the stars (53,960 vs 1,052) |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | memory-sessions | 1k | 🔻 Superseded | 68.42x the stars (68,693 vs 1,004) |
| **[hex/claude-council](https://github.com/hex/claude-council)** | memory-sessions | 1k | 🔻 Superseded | 68.56x the stars (68,693 vs 1,002) |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 987 | 🔻 Superseded | 102.12x the stars (100,794 vs 987) |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | memory-sessions | 904 | 🔻 Superseded | 75.99x the stars (68,693 vs 904) |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | self-hosting-gateways | 790 | 🔻 Superseded | 413.39x the stars (326,579 vs 790) |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | parallelism | 761 | 🔻 Superseded | 70.91x the stars (53,960 vs 761) |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | parallelism | 759 | 🔻 Superseded | 71.09x the stars (53,960 vs 759) |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | isolation-parallelism | 744 | 🔻 Superseded | 1.87x the stars (1,392 vs 744) |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | self-hosting-gateways | 631 | 🔻 Superseded | 517.56x the stars (326,579 vs 631) |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | memory-sessions | 612 | 🔻 Superseded | 1.23x the stars (751 vs 612) |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | memory-sessions | 595 | 🔻 Superseded | 28.96x the stars (17,233 vs 595) |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | parallelism | 589 | 🔻 Superseded | 1.86x the stars (1,097 vs 589) |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | self-hosting-gateways | 588 | 🔻 Superseded | 192.32x the stars (113,087 vs 588) |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 584 | 🔻 Superseded | 38.29x the stars (22,364 vs 584) |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | memory-sessions | 553 | 🔻 Superseded | 2.90x the stars (1,606 vs 553) |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | memory-sessions | 548 | 🔻 Superseded | 1.37x the stars (751 vs 548) |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | parallelism | 537 | 🔻 Superseded | 2.12x the stars (1,139 vs 537) |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 527 | 🔻 Superseded | 54.31x the stars (28,624 vs 527) |
| **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | isolation-parallelism | 519 | 🔻 Superseded | 2.68x the stars (1,392 vs 519) |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | parallelism | 509 | 🔻 Superseded | 106.01x the stars (53,960 vs 509) |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 502 | 🔻 Superseded | 57.02x the stars (28,624 vs 502) |
| **[oracle/mcp](https://github.com/oracle/mcp)** | self-hosting-gateways | 496 | 🔻 Superseded | 2.17x the stars (1,078 vs 496) |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | memory-sessions | 495 | 🔻 Superseded | 138.77x the stars (68,693 vs 495) |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | self-hosting-gateways | 480 | 🔻 Superseded | 680.37x the stars (326,579 vs 480) |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | self-hosting-gateways | 454 | 🔻 Superseded | 249.09x the stars (113,087 vs 454) |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | memory-sessions | 430 | 🔻 Superseded | 20.10x the stars (8,645 vs 430) |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | self-hosting-gateways | 398 | 🔻 Superseded | 97.78x the stars (38,918 vs 398) |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | parallelism | 384 | 🔻 Superseded | 48.12x the stars (18,479 vs 384) |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 382 | 🔻 Superseded | 91.55x the stars (34,972 vs 382) |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | memory-sessions | 373 | 🔻 Superseded | 1.63x the stars (607 vs 373) |
| **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | parallelism | 361 | 🔻 Superseded | 149.47x the stars (53,960 vs 361) |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | isolation-parallelism | 352 | 🔻 Superseded | 99.35x the stars (34,972 vs 352) |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | memory-sessions | 344 | 🔻 Superseded | 8.30x the stars (2,855 vs 344) |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | parallelism | 327 | 🔻 Superseded | 165.02x the stars (53,960 vs 327) |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | isolation-parallelism | 324 | 🔻 Superseded | 2.32x the stars (751 vs 324) |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 Superseded | 22.13x the stars (7,126 vs 322) |
| **[robzilla1738/harness-terminal](https://github.com/robzilla1738/harness-terminal)** | mobile | 312 | 🔻 Superseded | 8.89x the stars (2,774 vs 312) |

---

## Contributing

Two ways to help, both described in [CONTRIBUTING.md](CONTRIBUTING.md):

1. **Nominate a tool.** Add it to [`config/seeds.json`](config/seeds.json) with the category you think it belongs to. The next crawl evaluates it against the same gates as everything else.
2. **Challenge a verdict.** If a tool was retired unfairly, or a capability was misdetected, edit [`config/overrides.json`](config/overrides.json) or open an issue quoting the evidence line from the tool's page.

The pipeline runs daily at 04:17 UTC ([workflow](.github/workflows/daily.yml)); every number in this file is regenerated, never hand-edited.

---

<sub>Generated by `agentindex` v1.0.0 on 2026-12-22 11:38 UTC. 203 live tools · 128 candidates rejected by the quality gates.</sub>
