<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Awesome Agent Tools 中文版

> **用现有工具拼出一个「AGI」。** 单个 AI Agent 的局限太大：额度会用完、人不在电脑旁就停工、新会话记不住项目。本仓库持续搜集并验证那些专门补上这些短板的工具，同时记录哪些工具已经被更强的后来者取代。

**[English](README.md)** · [方法论](docs/METHODOLOGY.md) · [淘汰规则](docs/SUPERSEDE.md) · [能力分类法](docs/TAXONOMY.md) · [机器可读索引](data/index.json)

**232 个工具**，分 **13 个分类** · **39 个已淘汰**（见[淘汰区](#-淘汰区)） · 最近更新 **2026-12-31 12:22 UTC**

---

## 怎么读这份清单

所有结论都来自对 **README 正文的分析**，而不是仓库简介。各列含义：

| 列 | 含义 |
| --- | --- |
| **上手难度** | 🟢 开箱即用（有安装包或一行命令）· 🟡 需要配置或依赖 · 🔴 需要自行构建/自建服务 |
| **开箱即用** | 装完就能用：不需要从源码构建、不需要起服务、最多改一点配置 |
| **非程序员友好** | 有图形界面或明确的无代码方案，且不需要自己运维服务。✅ 表示非程序员有现实可行路径 |
| **Star** | 总 star 数，括号内是观测到的日均增长。🚀 表示近期涨得很快 |
| **评分** | 0-100 健康分：流行度、增长势头、维护活跃度、文档质量、上手难度。详见[方法论](docs/METHODOLOGY.md) |

**关于「解决什么问题」这一列：** 尽量用中文说明。来源分三档，标记不同，可信度也不同：

| 标记 | 来源 | 数量 |
| --- | --- | ---: |
| （无） | 项目**自带的中文 README**原文，作者自己的措辞 | 59 |
| ‡ | 我们**根据检测到的能力生成**的中文说明（能力名称本身有官方中文名） | 154 |
| † | 项目只写了英文，**保留英文原文，不做机器翻译** | 4 |

带 † 的条目我们**不会**把它翻成中文。翻译会让项目「说出」它从没说过的话，而这个仓库的全部价值就在于结论可核查——一句诚实的英文，比一段流畅的杜撰更有用。带 ‡ 的条目是**我们自己写的**概括，每条结论都能在项目 README 里找到对应证据。

如果你想补齐某个工具的中文说明，欢迎在 [`config/overrides.json`](config/overrides.json) 里加一条 `summary_zh`，它会以最高优先级显示。

---

## 桌面端

*技能与插件*

基础 Agent 不具备你的工作流，需要扩展。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | — | — | 42.9k 🚀 +788/d | **88** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | English · 한국어 · 简体中文 · Français · Deutsch | 🟢 较易 | — | — | 135.7k 🚀 +405/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 16.7k 🚀 +674/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 8.6k 🚀 +195/d | **84** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 91.5k 🚀 +232/d | **83** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | 跨 Agent 支持、通知提醒；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 28.8k 🚀 +92/d | **78** |
| ✅ **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | 跨 Agent 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 33.6k 🚀 +92/d | **76** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 10.5k 🚀 +89/d | **73** |
| ✅ **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | English \| 简体中文 \| Bahasa Indonesia \| 日本語 \| ไทย 兼容性与验证范围：三家安装重装通过；Codex在线回归通过，Claude Code/Kimi在线回归受测试账户条件阻塞，待补验。 | 🟢 开箱即用 | ✅ | — | 9.3k 🚀 +44/d | **73** |
| ✅ **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | MCP 支持、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 8.3k 🚀 +80/d | **72** |
| ✅ **[wshobson/agents](https://github.com/wshobson/agents)** | 跨 Agent 支持、MCP 支持、可自托管；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 44.3k 🚀 +36/d | **72** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | MCP 支持。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 25.8k 🚀 +34/d | **71** |
| ✅ **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 12.2k 🚀 +50/d | **71** |
| ✅ **[artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills)** | Type /ps2 grandma outruns the cops in Claude Code and get a finished vertical animation. † | 🟢 较易 | — | — | 4.7k 🚀 +78/d | **69** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 10.2k 🚀 +12/d | **68** |
| ✅ **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | English · 中文 · 日本語 · 한국어 · Deutsch · Español 兼容宿主：Claude Code、Cursor、Codex、Windsurf、Cline、Antigravity、OpenCode、GitHub Copilot、Roo Code、DeepSeek Harness（dsh-oil-ui）、Kimi Code、Trae 及任意支持 SKILL.md 的 Age… | 🟢 开箱即用 | ✅ | — | 5k 🚀 +25/d | **65** |
| ✅ **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. † | 🔴 较重 | — | — | 13.4k 🚀 +73/d | **63** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | 样式串味。五份报告共用 57 个类名，其中 13 个同名不同定义（.copy .kpis .badge .chip……），所以给每份样式的每条选择器加作用域前缀 图片路径。各报告的图相对自己那份 json 的目录（images/…、E01-01/f1.png），合成后按输出文件的位置重算 | 🟢 较易 | — | — | 8.2k 🚀 +24/d | **61** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Node 22+ LTS（用于钩子脚本 — 通常与 Claude Code / Codex / Gemini CLI 一起已安装） /om-review-brief 通过汇总所有内容生成完整的评估简报：成就记录、决策、事件、能力证据和 1:1 反馈 | 🟡 需配置 | — | — | 5.6k | **58** |
| 🔹 **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | MCP 支持、图形界面与桌面端、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 3.9k | **57** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Copilot。 ‡ | 🟢 较易 | — | — | 1.1k | **56** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | 跨 Agent 支持、团队协作；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 3.8k | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 3k | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | 跨 Agent 支持、MCP 支持、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.2k 🚀 +9/d | **55** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 678 | **55** |
| 🔹 **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Copilot。 ‡ | 🟢 较易 | — | — | 540 | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | 并行执行；兼容 Claude Code。 ‡ | 🟢 开箱即用 | — | ✅ | 724 | **54** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 6.8k 🚀 +21/d | **53** |
| 🔹 **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | 跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 363 | **52** |
| 🔹 **[nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 4.6k | **51** |

*还有 12 个工具见[完整索引](data/index.json)。*

**也能做这件事：** [nexu-io/open-design](https://github.com/nexu-io/open-design)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[openfilm/openfilm](https://github.com/openfilm/openfilm)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[future-agi/omega](https://github.com/future-agi/omega)、[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)、[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)、[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)、[deusyu/translate-book](https://github.com/deusyu/translate-book)

## 移动端

*语音输入*

在手机上敲长提示词很痛苦。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 179.2k 🚀 +217/d | **98** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 98.2k 🚀 +336/d | **94** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | 跨 Agent 支持、工作区隔离、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 227.6k 🚀 +2649/d | **93** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | MCP 支持、图形界面与桌面端、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 48.1k 🚀 +812/d | **89** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 跨 Agent 支持、多智能体编排、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 125.8k 🚀 +273/d | **89** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | 图形界面与桌面端、记忆与上下文、API 网关与中转；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 20k 🚀 +138/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | 基于 DeepSeek Harness 的社区客户端，也支持接入其他编码 Agent，覆盖 Android · iOS · 鸿蒙 · Windows · macOS · Linux （ 使用指南 · 架构地图 ）。 | 🟢 较易 | — | — | 86.8k 🚀 +1578/d | **87** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 在你自己的机器上并行运行 agents。无论在手机上还是桌前，都能推进交付。 跨设备： 支持 iOS、Android、桌面端、Web 和 CLI。 | 🟢 较易 | — | ✅ | 29.5k 🚀 +108/d | **85** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | MCP 支持、通知提醒、跨 Agent 支持；兼容 Codex、Gemini CLI、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 33.8k 🚀 +82/d | **81** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 16.3k 🚀 +73/d | **78** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 图形界面与桌面端、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 7.6k 🚀 +75/d | **77** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent 由 Henry Yuan 创建 · 官方仓库 · Manina AI 安卓 App（android/）。 同一套 Agent 跑在 Android 6.0+ 上（Google Play 版需 Android 7.0+，免登录内置免费 AI 线路）：板子做蓝牙键鼠/触控笔，App 本机直接截屏。 | 🟢 开箱即用 | ✅ | ✅ | 6.6k 🚀 +38/d | **72** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | 技能与插件、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 38.7k 🚀 +29/d | **72** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | 图形界面与桌面端、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 3.1k 🚀 +51/d | **71** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | 跨 Agent 支持、计费与计量、MCP 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 12.4k 🚀 +42/d | **69** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | 安全与隔离、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 5.4k 🚀 +41/d | **69** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | 图形界面与桌面端、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.8k 🚀 +9/d | **64** |
| ✅ **[callstack/agent-device](https://github.com/callstack/agent-device)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟢 较易 | ✅ | ✅ | 6k 🚀 +11/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | 跨 Agent 支持、图形界面与桌面端、多智能体编排；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | ✅ | ✅ | 25.2k 🚀 +10/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | 图形界面与桌面端、安全与隔离、MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | ✅ | 16k 🚀 +7/d | **63** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 5.8k 🚀 +8/d | **63** |
| 🔹 **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | 多智能体编排、通知提醒、Agent 运行时；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3.6k 🚀 +9/d | **61** |
| 🔹 **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | 在主机本机的浏览器打开：运行 tarobot pair --browser，在主机本机浏览器打开输出的 http://127.0.0.1: /#pair=... 链接，点击 配对此设备 后运行 tarobot devices approve （注意：在笔记本上打开 127.0.0.1 访问的是笔记本自身，不是远程服务器）。 更清晰、更流畅。 | 🟢 较易 | — | — | 1k 🚀 +18/d | **61** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | 跨 Agent 支持、图形界面与桌面端、工作区隔离；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 1.5k 🚀 +4/d | **60** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | 工作区隔离、多智能体编排、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 803 🚀 +10/d | **58** |
| 🔹 **[Dodaios/Dodaios](https://github.com/Dodaios/Dodaios)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | — | ✅ | 530 | **58** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive 是 OpenAI Skydive 的开源替代：语音优先的 computer-use harness。 它把语音转写成文字，交给回合制规划模型判断下一步，按你的策略检查动作，合成语音回复，并把确认后的 Prompt 和视觉上下文交给 Claude Code、Codex、Gemini CLI、Cursor 等 coding agent。 | 🟢 较易 | — | — | 624 | **57** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | 源码可用跨平台 ADE（智能体开发环境）与原生 AI 编码工作台 9 大内置 IM 渠道桥接：原生对接飞书 / Lark（CardKit 2.0 流式卡片）、钉钉（Stream 模式 AI 卡片）、企业微信智能机器人、微信 ClawBot、QQ 机器人、Telegram、Discord、Slack（Socket Mode 与 Block Kit 审批），以及支持自定义 Node/Python/G… | 🟢 较易 | — | — | 342 | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | 开源。赋予 Agent 像你一样调度 Agent 的能力——读懂每个 Agent 的实时上下文，把任务交给最熟悉这项工作的那一个。 | 🟡 需配置 | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | 中转端统一语音转文字（STT）与按住说话：中转服务提供 /api/stt/{config,test,transcribe} 统一接口（支持原始 WAV 二进制、JSON base64 与 multipart 表单上传），密钥仅存于中转端 0600 文件且全量脱敏，音频仅在内存转发不落盘；内置 阿里云百炼（qwen3.8-omni-flash、qwen3-asr-flash）与… 回复引用文件远程… | 🟢 较易 | — | — | 349 | **55** |

*还有 3 个工具见[完整索引](data/index.json)。*

**也能做这件事：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)

## 网关

*团队协作*

多人需要共用一套 Agent 环境，还要有角色与边界。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | MCP 支持、Agent 运行时、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 114.2k 🚀 +127/d | **95** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ ECC 2.0 alpha 已进入仓库 —— ecc2/ 下的 Rust 控制层现已可在本地构建，并提供 dashboard、start、sessions、status、stop、resume 与 daemon 命令。 | 🟡 需配置 | — | — | 332.5k 🚀 +645/d | **89** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | English · Bahasa Indonesia · Deutsch · 简体中文 LLM 配置和故障转移。 支持 Anthropic、OpenAI、OpenAI 兼容中转服务和无须密钥的 Ollama。 | 🔴 较重 | — | — | 60.5k 🚀 +1452/d | **87** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | 可自托管、MCP 支持、记忆与上下文。 ‡ | 🟢 较易 | — | — | 8.4k 🚀 +461/d | **86** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | 图形界面与桌面端、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 6.7k 🚀 +135/d | **84** |
| 🏆 **[future-agi/omega](https://github.com/future-agi/omega)** | 多智能体编排、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 8.3k 🚀 +397/d | **83** |
| 🏆 **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 图形界面与桌面端、技能与插件；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 6k 🚀 +104/d | **82** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | 跨 Agent 支持、Agent 运行时、MCP 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 19k 🚀 +105/d | **81** |
| 🏆 **[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)** | NiubiGEO 是开源 GEO 监测工具与 AI 可见性平台：看清 ChatGPT、Perplexity 与 DeepSeek 究竟把你的客户推给了谁，精准锁定压制你的每一条第三方引用 URL，同时直接挖掘高匹配 B2B 潜在客户并完成 1v1 触达，配合全球真机实测与母语信源交付赢回首推席位。 | 🟡 需配置 | — | — | 11.6k 🚀 +98/d | **80** |
| ✅ **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 可自托管、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | ✅ | 39.3k 🚀 +38/d | **76** |
| ✅ **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 1.2k 🚀 +86/d | **76** |
| ✅ **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | 图形界面与桌面端、模型与供应商路由、安全与隔离。 ‡ | 🔴 较重 | — | — | 54.5k 🚀 +49/d | **68** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 17.5k 🚀 +29/d | **67** |
| ✅ **[vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network)** | MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | ✅ | — | 6.9k 🚀 +26/d | **66** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | 数字 AI 员工，先有数字方法论：沉淀团队最佳实践，驱动多岗位、多 Agent 接力与协同。 常规步骤用经济型或本地模型，关键步骤用能力更强的模型 | 🟡 需配置 | — | — | 10.4k | **63** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | MCP 支持、可自托管、图形界面与桌面端；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 1.1k 🚀 +6/d | **61** |
| 🔹 **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | 只需向 Claude Code、Codex、OpenCode 或 DeepSeek Harness 给出一次目标，即可让它跨桌面 App 与终端持续工作数十个小时。 | 🟢 较易 | — | — | 1.9k | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | 桌面、浏览器、网络与长期记忆 — 即使关上笔记本，Agent 也不会停 Twilight AI — 给 Go 用的轻量 AI SDK，风格参考 Vercel AI SDK | 🟡 需配置 | — | — | 2.9k | **56** |
| 🔹 **[ClickHouse/loom](https://github.com/ClickHouse/loom)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 414 🚀 +5/d | **56** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 跨 Agent 支持、可自托管、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 440 | **54** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | MCP 支持、记忆与上下文、跨 Agent 支持；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 432 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | MCP 支持、自动故障转移、多智能体编排；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 503 | **52** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 跨 Agent 支持、自动故障转移、模型与供应商路由；兼容 Claude Code、Gemini CLI、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 569 | **51** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | 安全与隔离、MCP 支持、图形界面与桌面端；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 499 | **47** |
| 🔹 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | 记忆与上下文、手机端访问、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 452 | **47** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Agent 运行时、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🔴 较重 | — | — | 596 | **45** |

**也能做这件事：** [openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)、[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)

## 运行时

*记忆与上下文*

每次新会话都从零开始，记不住项目约定。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 技能与插件、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🔴 较重 | — | — | 70.1k 🚀 +170/d | **88** |
| ✅ **[NevaMind-AI/memU](https://github.com/NevaMind-AI/memU)** | 跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 14.7k (+28/d) | **65** |
| 🔹 **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.8k 🚀 +18/d | **60** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | 跨 Agent 支持、技能与插件、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟡 需配置 | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 615 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | 面向 AI 编程与桌面助手的本地优先、可溯源长期记忆系统。 高精度、不乱召回、对小模型友好：摒弃“把大量噪音塞满上下文”的粗暴做法，融合词法、结构化主张、时间窗口与向量多路通道，并支持本地 ONNX 交叉编码重排（hs-rerank-1）。 | 🟢 较易 | ✅ | — | 553 | **57** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | 模型与供应商路由。 ‡ | 🟡 需配置 | — | — | 17.6k 🚀 +15/d | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 665 | **55** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 619 | **55** |
| 🔹 **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | ✅ | — | 430 | **55** |
| 🔹 **[0xK3vin/MegaMemory](https://github.com/0xK3vin/MegaMemory)** | MCP 支持、跨 Agent 支持、会话持久化；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | — | 962 | **53** |
| 🔹 **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | 跨 Agent 支持、可自托管、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 351 | **53** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 3k | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | 设置 API Token（点 Generate 自动生成） | 🔴 较重 | — | — | 1.5k | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 图形界面与桌面端、MCP 支持、API 网关与中转。 ‡ | 🟢 开箱即用 | — | — | 443 | **52** |
| 🔹 **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 375 | **52** |
| 🔹 **[memoket/memoket-kite](https://github.com/memoket/memoket-kite)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 366 | **52** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | 跨 Agent 支持、MCP 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 682 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | 技能与插件。 ‡ | 🔴 较重 | — | — | 565 | **49** |
| 🔹 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | 确定性召回。 相关度 × 时间衰减 × 重要度，全部在本地计算。检索自己的记忆不需要模型调用、不需要网络、不需要 API key。 内置 prompt 注入。 在 OpenClaw 上，伴生插件会在每一轮对话前注入一份紧凑索引，让 agent 开口时就已经知道它知道什么。 | 🟢 较易 | — | ✅ | 548 | **47** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | 在 Slack thread 里发起任务，在你自己的机器/环境里执行，过程可见、权限可控、结果可审计。 | 🟡 需配置 | — | — | 449 | **41** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | 跨 Agent 支持、可自托管、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 443 | **41** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)、[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)、[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)、[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)

## 计费

*额度与用量管理*

看不到剩余额度，任务做到一半就被限流。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | Claude Code 用你的 ChatGPT Pro，Codex 用你的 Claude Max，Claude Desktop 用你的 GLM Coding Plan。 | 🟢 较易 | — | ✅ | 53.9k 🚀 +299/d | **90** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | 跨 Agent 支持、Agent 运行时、自动故障转移；兼容 Codex、Cursor。 ‡ | 🟢 开箱即用 | — | ✅ | 140.8k 🚀 +139/d | **89** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 跨 Agent 支持、API 网关与中转、自动故障转移；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 23.1k 🚀 +68/d | **81** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | 多智能体编排、MCP 支持、模型与供应商路由；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | ✅ | ✅ | 7.6k 🚀 +33/d | **69** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | 安全与隔离、MCP 支持、多智能体编排；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 5.5k 🚀 +21/d | **68** |
| ✅ **[flyhero/antumi](https://github.com/flyhero/antumi)** | Antumi 是开源的多智能体工作台，让 Claude Code、Codex 等 24 种 Agent 分头写代码。 额度用完，接着跑。 | 🟢 较易 | — | ✅ | 1.7k 🚀 +50/d | **67** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | 编程永不停歇。使用 RTK + 自动切换到免费/低价 AI 模型，节省 20-40% 的 tokens。 kr/claude-sonnet-4.5 (通过 Kiro 免费使用 Claude 4.5，约 50 积分/月) | 🔴 较重 | — | — | 33.8k 🚀 +23/d | **65** |
| ✅ **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | 通知提醒、跨 Agent 支持、API 网关与中转；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.7k 🚀 +18/d | **63** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 🌐 English · 简体中文 · 繁體中文 · 日本語 · 한국어 ⚡ 直接上手：Base URL、每个提供商的可运行代码，以及 Claude Code、Codex、Cursor、OpenCode 的配置 | 🟢 较易 | — | — | 1.5k 🚀 +11/d | **61** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | CLI 兼容性测试：模拟 Claude Code、Codex CLI 和 Gemini CLI 的请求，在配置客户端前检查 API 兼容性。 独立账号平台与中转站：OpenRouter、Kimi 开放平台（中国站、国际站）、AnyRouter、AgentRouter、AIHubMix、老张 API、Dahl、FoxCode、肖恩 AI、Cubence、RightCode、Grsai、FreeMo… | 🟡 需配置 | — | — | 5.6k 🚀 +5/d | **59** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | 中转站的中转站 — 将分散的 AI 中转站聚合为一个统一网关 Sub2API 支持 GET-only 签到预设检测，也可手动选择预设。 | 🔴 较重 | — | — | 3.4k | **55** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | 图形界面与桌面端；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3k | **55** |
| 🔹 **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | Antigravity Manager 是一款桌面应用，专用于管理 Antigravity 客户端（包括 Classic、Antigravity IDE 及 agy CLI）使用的 Google 账号。 它提供模型额度实时监控、客户端账号平滑切换，并通过内置的高性能本地 API 网关将模型能力桥接至 Claude Code、Codex、OpenCode 等 AI 编程工具。 | 🟡 需配置 | — | — | 2.7k | **55** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | 跨 Agent 支持、图形界面与桌面端、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | ✅ | 552 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做 规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT，Codex 只负责 执行。 | 🔴 较重 | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 375 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | MCP 支持、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟢 较易 | — | — | 357 | **52** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 计费与计量、跨 Agent 支持、API 网关与中转；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 328 | **51** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 通知提醒、可自托管、API 网关与中转；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 463 | **49** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 计费与计量、自动故障转移、图形界面与桌面端；兼容 Codex。 ‡ | 🔴 较重 | — | — | 984 | **45** |

**也能做这件事：** [farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[chen9965/shift](https://github.com/chen9965/shift)、[yanstd888/9routerx](https://github.com/yanstd888/9routerx)、[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

## 隔离与并行

*工作区隔离*

并行 Agent 会互相覆盖文件，除非各自有独立工作副本。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| ✅ **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** | 面向 Google Antigravity 的合规延迟、Token 额度与工具调用加速插件 多权重敏感性校验：标准权重（未缓存输入 1.0 : 缓存读 0.1 : 输出 5.0）下主会话省 31.5%（≥150k 长上下文省 36.5%）；换用保守缓存折扣（1 : 0.25 : 4 → -25.8%）或高输出权重（1 : 0.1 : 8 → -29.4%）结论一致。 | 🟢 较易 | — | ✅ | 6.6k 🚀 +56/d | **74** |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 50.5k 🚀 +26/d | **68** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 13.2k 🚀 +13/d | **66** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.4k | **61** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | 跨 Agent 支持、记忆与上下文、多智能体编排；兼容 Claude Code、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 5k | **60** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 多智能体编排、技能与插件、MCP 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | — | — | 1.8k | **58** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | 开源编程 Agent Harness，可从 Claude Code、Codex、终端或本地工作台使用。 内置 Skill 市场一键发现与录用：直接在 Shift 内浏览、搜索并一键录用来自 skills.sh、任意 GitHub 技能仓库 或 本地目录 的专家 Skill，自动锁定 Commit / 内容哈希，更新清晰可控。 | 🟢 较易 | — | — | 1.4k | **58** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Agent 运行时、计费与计量、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🔴 较重 | — | — | 23.8k | **57** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | 两个 AI Agent 做同一个任务：一个写代码，另一个审查。 自带端点 — 导入其他 Agent 的配置（opencode、codex、claude、kimi、pi、omp、gemini、killi）、手动添加密钥，或用 ChatGPT、Command Code、OpenCode Go、Muse Code 订阅登录 | 🟢 较易 | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 353 | **57** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Claude Code、Codex、OpenCode、Grok、Gemini CLI、Antigravity CLI、Pi、Command Code、Hermes Agent、Muse Code、Oh My Pi 和 Cursor CLI 可以并排运行。 每个 CLI 都运行在自己的持久 tmux 会话中。 | 🟢 开箱即用 | — | — | 751 | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | 技能与插件、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 355 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | MCP 支持、多智能体编排、Agent 运行时；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 518 | **55** |
| 🔹 **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | 跨 Agent 支持、Agent 运行时、多智能体编排；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 1.7k | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | 跨 Agent 支持、MCP 支持、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 493 | **54** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code(命令 dao)是终端原生的 AI 编码助手:在你的终端里读代码、写代码、跑命令、修 bug,边流式展示推理与工具调用,边在审批门下安全执行,直到任务做完。 它面向 DeepSeek V4(1M 上下文),中文优先,灵感来自 Claude Code,但走的是另一条路——不靠贵模型堆体验,而是充分发挥 DeepSeek 的高性价比与极低缓存定价:通过工程化的字节稳定前缀,让跨会话记… | 🟢 较易 | — | — | 606 | **53** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 986 | **45** |

**也能做这件事：** [stablyai/orca](https://github.com/stablyai/orca)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[leepokai/Codync](https://github.com/leepokai/Codync)、[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)、[callstack/agent-device](https://github.com/callstack/agent-device)、[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)、[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)、[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)、[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)、[crshdn/mission-control](https://github.com/crshdn/mission-control)

## 会话

*会话持久化*

合上笔记本或断网就会中断长时间运行的会话。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes 会记住你的偏好，检索过去的对话，并将复杂任务的处理方法整理成可复用的技能。你可以在电脑或服务器上运行 Hermes，随时用手机继续对话。 | 🟢 开箱即用 | — | ✅ | 278.5k 🚀 +430/d | **93** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | 图形界面与桌面端、工作区隔离、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 20.8k 🚀 +248/d | **86** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | MCP 支持、技能与插件、多账号切换；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 35.4k 🚀 +25/d | **70** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 31.2k 🚀 +17/d | **66** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 9.8k 🚀 +20/d | **64** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.8k 🚀 +16/d | **63** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | 跨 Coding Agent 的统一后台协作——让 Claude Code、Codex、Antigravity、DeepSeek Harness、Grok Build 和 Kiro CLI 互相调用。 | 🟢 开箱即用 | — | ✅ | 358 | **58** |
| 🔹 **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | AOCI-CODE 是一种为 AI Agent 建立软件项目全局认知的索引方法，可提供持久化、可治理的代码仓库认知地图。 | 🔴 较重 | — | — | 3.4k 🚀 +4/d | **56** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 1.3k | **56** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | 图形界面与桌面端、技能与插件、Agent 运行时；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 2k | **55** |
| 🔹 **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 418 | **55** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 442 | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang 是一个把复杂工作变成可运行流程的智能工作系统。 会话：可恢复、可分叉、可导出、可检查的 coding 对话与执行记录。 | 🟡 需配置 | — | — | 2.1k | **53** |
| 🔹 **[hex/claude-council](https://github.com/hex/claude-council)** | 跨 Agent 支持、Agent 运行时、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 1k | **49** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code（DAC） 将桌面编程工作区和终端智能体连接到同一个执行内核。 面对跨文件、多轮对话、多种工具和多人讨论的工作，你可以保留项目上下文、维护可编辑的计划、委派独立子任务、查看执行过程，并让最终回答回到发起工作的对话中。 | 🟢 较易 | — | — | 393 | **46** |
| 👀 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | MCP 支持、图形界面与桌面端、通知提醒。 ‡ | 🔴 较重 | — | — | 518 | **42** |

**也能做这件事：** [affaan-m/ECC](https://github.com/affaan-m/ECC)、[paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[simplexai-labs/linger](https://github.com/simplexai-labs/linger)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)、[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)、[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)

## 运行时与桌面端

*Agent 运行时*

它本身就是那个 Agent——你直接运行和对话的东西——而不是挂在别人 Agent 上的插件。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | 多智能体编排；兼容 OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 238.2k 🚀 +342/d | **90** |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | description: OpenAI Skydive 的原生 Rust 开源替代方案，支持 Linux、macOS 和 Windows。 单个精简二进制小于 25 MiB，支持 <6 ms 截屏、编程 Agent stdio MCP、物理键鼠优先接管与本机 Confirm 确认。 | 🟢 开箱即用 | ✅ | ✅ | 7.4k 🚀 +194/d | **89** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows… † | 🟢 开箱即用 | ✅ | — | 161.1k 🚀 +111/d | **88** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | 一个把决定权交给模型的智能体运行框架（agent harness）。 其他评测框架： 在任务环境中直接运行 Freehand Runtime。 | 🟢 较易 | — | ✅ | 15.5k 🚀 +152/d | **87** |
| 🏆 **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm 让任何编程智能体都能做视频，再配上编辑器，它做出的一切你都能改。 智能体来做。 | 🟢 开箱即用 | ✅ | ✅ | 12.7k 🚀 +271/d | **87** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | QQ 群（群号 959996167），扫码加入： | 🟢 开箱即用 | ✅ | — | 18.3k 🚀 +215/d | **85** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | MCP 支持、多账号切换、多智能体编排。 ‡ | 🟢 较易 | — | — | 9.5k 🚀 +34/d | **70** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.7k 🚀 +5/d | **62** |
| ✅ **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | 跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 2.3k 🚀 +8/d | **62** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. † | 🟢 较易 | — | — | 25.9k 🚀 +22/d | **56** |
| 🔹 **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | Spec Workflow 是一个 MCP 服务器，它让您的 AI 编程代理先写计划，再写代码。您在自己电脑上的仪表板中审阅计划的每个部分，只有在您批准后，代理才会继续。 | 🟢 较易 | — | — | 4.3k | **56** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | 免费、开源的一站式平台，统一管理你所有的 AI 编程 Agent —— 覆盖桌面、CLI、Web 三端。 Agent-first CLI —— 发现专为 Agent 打造的 CLI 工具，这是 Agent 扩展生态的新兴方向。 | 🟢 开箱即用 | — | — | 534 | **56** |
| 🔹 **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | DSH Memorix Panel 支持在 DSH 网页界面里浏览、新建、归档和恢复记忆。 | 🔴 较重 | — | — | 1k | **54** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 875 | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 752 | **52** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO 是一个轻量、CLI 优先的 AI Coding Agent 编排层。把同一个任务交给你明确选择的 Agent 和模型，并行执行，比较原始回答，再决定下一步。 | 🟢 开箱即用 | — | — | 579 | **52** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[nexu-io/open-design](https://github.com/nexu-io/open-design)、[stablyai/orca](https://github.com/stablyai/orca)、[openai/codex](https://github.com/openai/codex)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

## 计费

*计费与计量*

多人共用容量时，必须精确计量并结算。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 84.9k 🚀 +167/d | **93** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | 自动实机预告片 (openmotion_game_trailer) —— 自动录制 3 段 5 秒 1280×720（竖屏游戏 720×1280）实机片段，合成约 19 秒带封面与「立即游玩」尾板的可编辑视频工程并渲染为 MP4，直接用于社媒宣发。 💰 做出你的第一款 10 万美金游戏：制作 → 验证 → 上架变现。 | 🟢 较易 | — | — | 8.2k 🚀 +94/d | **80** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Agent 运行时、技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | — | 14.7k 🚀 +102/d | **78** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | MCP 支持、Agent 运行时。 ‡ | 🟡 需配置 | — | — | 8.7k 🚀 +86/d | **74** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | 多账号管理 - 支持多种上游账号类型（OAuth、API Key） 内置支付系统 - 支持 EasyPay 易支付、支付宝官方、微信官方、Stripe，用户自助充值，无需独立部署支付服务（配置指南） | 🟡 需配置 | — | — | 48.4k 🚀 +53/d | **72** |
| ✅ **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Agent 运行时、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 1.1k 🚀 +28/d | **62** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | API 网关与中转、跨 Agent 支持、工作区隔离；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 740 | **54** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | MCP 支持、跨 Agent 支持、工作区隔离；兼容 Claude Code、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 428 | **51** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 记忆与上下文；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 925 | **50** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | MCP 支持；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 486 | **48** |

**也能做这件事：** [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)、[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)、[cita-777/metapi](https://github.com/cita-777/metapi)、[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)、[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)、[Justin0504/Aegis](https://github.com/Justin0504/Aegis)、[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)

## 用量分析

*用量分析*

想知道 token 和钱到底花在哪里。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | MCP 支持、图形界面与桌面端、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 165.5k 🚀 +261/d | **94** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 跨 Agent 支持、Agent 运行时、计费与计量；兼容 Claude Code、Codex、Cursor、Droid。 ‡ | 🟡 需配置 | — | — | 8.1k 🚀 +314/d | **82** |
| ✅ **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | 技能与插件、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 29.1k 🚀 +34/d | **65** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | — | — | 913 | **59** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 开箱即用 | — | — | 400 | **55** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | 多智能体编排、记忆与上下文、工作区隔离；兼容 Droid。 ‡ | 🔴 较重 | — | — | 2.2k | **53** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 475 | **47** |

**也能做这件事：** [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)、[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)、[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)、[labsai/EDDI](https://github.com/labsai/EDDI)、[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

## 模型路由

*模型与供应商路由*

想让 Agent 跑在非默认的模型或供应商上。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost 是社媒内容复刻与创作 Skill，支持包括 Codex、Claude Code（CC）、DSH、WorkBuddy 在内的 20+ AI Agent。 你可以直接在 Agent 里提出需求，把参考链接、主题和素材交给 Agent，支持视频和图文类型的复刻。 | 🟢 开箱即用 | ✅ | ✅ | 13.9k 🚀 +494/d | **86** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | 99 种影片风格，交给你的编程 agent。挑一个风格，带上你的故事，agent 用代码把整支片做出来。 | 🟡 需配置 | — | ✅ | 34.8k 🚀 +278/d | **82** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | 一个 agent skill，能找到照片的拍摄地点——并展示它的推理过程。 街景核验：match.py 整图排序不理想（盛花期，照片在人行道上拍而街景车走在路中间），于是用 --query-box 0,900,1440,1600 只比树所在的区域，再取 2009 / 2024 两期街景核对石墙、台阶、路灯杆这些不变的地物。 | 🟢 开箱即用 | — | — | 9.3k 🚀 +54/d | **75** |
| 🔹 **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | MCP 支持、技能与插件、跨 Agent 支持；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 13.2k 🚀 +14/d | **59** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | 跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 5.6k 🚀 +22/d | **54** |
| 🔹 **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 800 | **53** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Cursor、Cline / Roo。 ‡ | 🟢 较易 | — | — | 500 | **52** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | 技能与插件；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 8.1k | **44** |
| 👀 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | 跨 Agent 支持、Agent 运行时、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 512 | **41** |

**也能做这件事：** [farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[future-agi/omega](https://github.com/future-agi/omega)、[simplexai-labs/linger](https://github.com/simplexai-labs/linger)

## 并行

*并行执行*

任务串行执行、只能干等；并行能压缩总耗时。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 你说要改什么，一条命令、一次编码就完成，并检查生成的文件。 make short：把一段讲话变成竖屏短视频：去掉停顿，让人脸保持在画面内，并加上逐词显示的字幕。 | 🟢 较易 | — | — | 19.5k 🚀 +152/d | **86** |
| 🏆 **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | translate-book 提供开源的 Agent Skill 和 CLI 工具，让你用 AI 翻译整本书。 吴诗涛的中文实测记录了如何让 Codex 调度专用翻译模型处理 207 个分块，校验译文并重新生成 EPUB。 | 🟢 开箱即用 | ✅ | — | 3.1k 🚀 +88/d | **78** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 35.1k 🚀 +13/d | **66** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | 版本号形式：4. . （HeadVer）；同一周的发行版从 .0 开始编号 就 NeXT-Flow 本身而言，GitHub 用于检查和发布。 | 🟢 开箱即用 | ✅ | — | 1.3k | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | MCP 支持、通知提醒。 ‡ | 🟡 需配置 | — | — | 9.3k | **58** |
| 🔹 **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | MCP 支持、可自托管、API 网关与中转；兼容 Cursor。 ‡ | 🔴 较重 | — | — | 1.3k | **53** |
| 🔹 **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | 多智能体编排、技能与插件、记忆与上下文；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 589 | **51** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 跨 Agent 支持、工作区隔离、通知提醒；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 8.5k | **50** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟡 需配置 | — | — | 482 | **41** |

**也能做这件事：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)、[yetone/magpie](https://github.com/yetone/magpie)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[decolua/9router](https://github.com/decolua/9router)、[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)、[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)、[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)、[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)、[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)

## 供应商

*多供应商聚合*

订阅和 API Key 散落各处，希望统一到一个入口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 工作区隔离、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 704 | **60** |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | 跨 Agent 支持、可自托管、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 4.9k 🚀 +7/d | **58** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | 图形界面与桌面端、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、OpenCode。 ‡ | 🟢 较易 | — | — | 984 | **54** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | API 网关与中转、跨 Agent 支持、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 547 | **51** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | 通过频道、讨论串、任务看板和频道团队协调多个智能体。 Server（:8080）- Go API、WebSocket hub、认证和 PostgreSQL 持久化。 | 🟡 需配置 | — | — | 597 | **40** |

**也能做这件事：** [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)

---

## ⚔️ 挑战者

挑战者已经覆盖了在位者的部分场景，且增长很快，但**尚未达到淘汰门槛**——要么能力覆盖不全，要么热度差距仍然很大。这些组合最值得关注，下一次真正的淘汰最可能从它们之中产生。

| 在位者 | 挑战者 | 覆盖度 | 热度差距 |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | star 数为 0.33 倍（53,942 vs 165,474） |

<details><summary><b>yetone/magpie 对比 farion1231/cc-switch</b></summary>

两者都为 Claude Code 和 Codex 管理多账号与多供应商，而 magpie 还能让其他模型走同一套 Agent 流程。

**未覆盖：** 自动故障转移、计费与计量、记忆与上下文、并行执行、多供应商聚合、会话持久化、技能与插件、用量分析

</details>

---

## 🪦 淘汰区

永远会有黑马出现。当新工具**完整覆盖**了旧工具的所有能力、热度不输、上手难度也不更高时，旧工具就会被移到这里，而不是悄悄留在推荐列表里。完整规则见 [docs/SUPERSEDE.md](docs/SUPERSEDE.md)。

### 已记录的取代关系

| 被淘汰 | 取代者 | 落败原因 | 来源 |
| --- | --- | --- | --- |
| **[AndrewDryga/emisar](https://github.com/andrewdryga/emisar)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 62.73x the stars (29,481 vs 470) | 🤖 自动（high） |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.34x the stars (332,477 vs 17,187) | 🤖 自动（high） |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 309.88x the stars (165,474 vs 534) | 🤖 自动（high） |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 4.89x the stars (1,830 vs 374) | 🤖 自动（high） |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[chen9965/shift](https://github.com/chen9965/shift)** | 3.73x the stars (1,420 vs 381) | 🤖 自动（high） |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 237.95x the stars (114,217 vs 480) | 🤖 自动（high） |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 7.47x the stars (7,600 vs 1,017) | 🤖 自动（high） |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 99.90x the stars (70,129 vs 702) | 🤖 自动（high） |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | 14.69x the stars (5,640 vs 384) | 🤖 自动（high） |
| **[golutra/golutra](https://github.com/golutra/golutra)** | **[NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)** | 71.46x the stars (278,479 vs 3,897) | 🤖 自动（high） |
| **[google/artemis](https://github.com/google/artemis)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 4.93x the stars (98,243 vs 19,947) | 🤖 自动（high） |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 55.00x the stars (29,481 vs 536) | 🤖 自动（high） |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[microsoft/TokenEconomizer](https://github.com/microsoft/tokeneconomizer)** | 19.74x the stars (9,812 vs 497) | 🤖 自动（high） |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | 7.35x the stars (2,426 vs 330) | 🤖 自动（high） |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 193.92x the stars (114,217 vs 589) | 🤖 自动（high） |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | 18.81x the stars (12,697 vs 675) | 🤖 自动（high） |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 519.50x the stars (332,477 vs 640) | 🤖 自动（high） |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 15.35x the stars (165,474 vs 10,777) | 🤖 自动（high） |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 23.09x the stars (29,481 vs 1,277) | 🤖 自动（high） |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 152.44x the stars (332,477 vs 2,181) | 🤖 自动（high） |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 406.45x the stars (332,477 vs 818) | 🤖 自动（high） |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[callstack/agent-device](https://github.com/callstack/agent-device)** | 11.88x the stars (5,953 vs 501) | 🤖 自动（high） |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 7.18x the stars (17,469 vs 2,432) | 🤖 自动（medium） |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.68x the stars (3,069 vs 1,145) | 🤖 自动（high） |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.36x the stars (70,129 vs 3,137) | 🤖 自动（medium） |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[nejib1/Free-LLM](https://github.com/nejib1/free-llm)** | 2.56x the stars (1,516 vs 592) | 🤖 自动（high） |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 107.70x the stars (332,477 vs 3,087) | 🤖 自动（medium） |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.47x the stars (803 vs 325) | 🤖 自动（high） |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.66x the stars (33,808 vs 7,255) | 🤖 自动（medium） |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 12.80x the stars (29,481 vs 2,304) | 🤖 自动（medium） |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 2.08x the stars (1,152 vs 554) | 🤖 自动（high） |
| **[SethGammon/Citadel](https://github.com/sethgammon/citadel)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 1.93x the stars (1,830 vs 947) | 🤖 自动（high） |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 4.77x the stars (48,064 vs 10,069) | 🤖 自动（medium） |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 1.79x the stars (1,634 vs 912) | 🤖 自动（high） |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.71x the stars (1,634 vs 603) | 🤖 自动（medium） |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 3.62x the stars (332,477 vs 91,903) | 🤖 自动（medium） |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.49x the stars (1,152 vs 775) | 🤖 自动（medium） |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.52x the stars (1,152 vs 760) | 🤖 自动（medium） |
| **[BennyKok/omg.dev](https://github.com/bennykok/omg.dev)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 1.42x the stars (803 vs 566) | 🤖 自动（medium） |

### 已淘汰工具

| 工具 | 分类 | Star | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | gateways | 91.9k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 19.9k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 17.2k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | analytics | 10.8k | 🔻 已被取代 | 已被 farion1231/cc-switch 取代：covers 100% of capabilities (7/7)。 |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 10.1k | 🔻 已被取代 | 已被 walidboulanouar/freefall 取代：covers 100% of capabilities (4/4)。 |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.3k | 🔻 已被取代 | 已被 decolua/9router 取代：covers 100% of capabilities (4/4)。 |
| **[golutra/golutra](https://github.com/golutra/golutra)** | sessions | 3.9k | 🔻 已被取代 | 已被 NousResearch/hermes-agent 取代：covers 100% of capabilities (9/9)。 |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | agent-runtime | 3.1k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (7/7)。 |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | gateways | 3.1k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | gateways | 2.4k | 🔻 已被取代 | 已被 akitaonrails/ai-memory 取代：covers 100% of capabilities (7/7)。 |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.3k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (8/8)。 |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 2.2k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (12/12)。 |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (7/7)。 |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 已被取代 | 已被 leepokai/Codync 取代：covers 100% of capabilities (7/7)。 |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 已被取代 | 已被 WhiteBr1ck/agy-powertools 取代：covers 100% of capabilities (6/6)。 |
| **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | isolation-parallelism | 947 | 🔻 已被取代 | 已被 pedrohcgs/claude-code-my-workflow 取代：covers 100% of capabilities (4/4)。 |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | agent-runtime | 912 | 🔻 已被取代 | 已被 huytieu/COG-second-brain 取代：covers 100% of capabilities (5/5)。 |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | gateways | 818 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | desktop-ui | 775 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (5/5)。 |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | desktop-ui | 760 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (5/5)。 |
| **[framerslab/agentos](https://github.com/framerslab/agentos)** | agent-runtime | 702 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (5/5)。 |
| **[lili-luo/aicoding-cookbook](https://github.com/lili-luo/aicoding-cookbook)** | agent-runtime-desktop-ui | 675 | 🔻 已被取代 | 已被 openfilm/openfilm 取代：covers 100% of capabilities (5/5)。 |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | gateways | 640 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | agent-runtime | 603 | 🔻 已被取代 | 已被 huytieu/COG-second-brain 取代：covers 100% of capabilities (4/4)。 |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 592 | 🔻 已被取代 | 已被 nejib1/Free-LLM 取代：covers 100% of capabilities (7/7)。 |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 589 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | mobile | 566 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (8/8)。 |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | desktop-ui | 554 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (5/5)。 |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 536 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | analytics | 534 | 🔻 已被取代 | 已被 farion1231/cc-switch 取代：covers 100% of capabilities (5/5)。 |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 501 | 🔻 已被取代 | 已被 callstack/agent-device 取代：covers 100% of capabilities (8/8)。 |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions | 497 | 🔻 已被取代 | 已被 microsoft/TokenEconomizer 取代：covers 100% of capabilities (4/4)。 |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways | 480 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | mobile | 470 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | desktop-ui | 384 | 🔻 已被取代 | 已被 breferrari/obsidian-mind 取代：covers 100% of capabilities (5/5)。 |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 381 | 🔻 已被取代 | 已被 chen9965/shift 取代：covers 100% of capabilities (5/5)。 |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | isolation-parallelism | 374 | 🔻 已被取代 | 已被 pedrohcgs/claude-code-my-workflow 取代：covers 100% of capabilities (5/5)。 |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | desktop-ui | 330 | 🔻 已被取代 | 已被 FrancyJGLisboa/agent-skills-platform 取代：covers 100% of capabilities (4/4)。 |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | mobile | 325 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (7/7)。 |

---

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)：

1. **推荐工具** —— 在 [`config/seeds.json`](config/seeds.json) 里加上仓库和分类，下次抓取会用同样的门槛评估它。
2. **质疑结论** —— 如果某个工具被误淘汰、或某项能力识别错了，修改 [`config/overrides.json`](config/overrides.json)，或开 issue 并引用该工具页面上的证据句。

<sub>由 `agentindex` 于 2026-12-31 12:22 UTC 生成，所有数字均为自动重建，不手工编辑。</sub>
