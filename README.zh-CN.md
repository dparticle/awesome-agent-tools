<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Awesome Agent Tools 中文版

> **用现有工具拼出一个「AGI」。** 单个 AI Agent 的局限太大：额度会用完、人不在电脑旁就停工、新会话记不住项目。本仓库持续搜集并验证那些专门补上这些短板的工具，同时记录哪些工具已经被更强的后来者取代。

**[English](README.md)** · [方法论](docs/METHODOLOGY.md) · [淘汰规则](docs/SUPERSEDE.md) · [能力分类法](docs/TAXONOMY.md) · [机器可读索引](data/index.json)

**203 个工具**，分 **12 个分类** · **66 个已淘汰**（见[淘汰区](#-淘汰区)） · 最近更新 **2026-12-19 10:04 UTC**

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
| （无） | 项目**自带的中文 README**原文，作者自己的措辞 | 42 |
| ‡ | 我们**根据检测到的能力生成**的中文说明（能力名称本身有官方中文名） | 150 |
| † | 项目只写了英文，**保留英文原文，不做机器翻译** | 5 |

带 † 的条目我们**不会**把它翻成中文。翻译会让项目「说出」它从没说过的话，而这个仓库的全部价值就在于结论可核查——一句诚实的英文，比一段流畅的杜撰更有用。带 ‡ 的条目是**我们自己写的**概括，每条结论都能在项目 README 里找到对应证据。

如果你想补齐某个工具的中文说明，欢迎在 [`config/overrides.json`](config/overrides.json) 里加一条 `summary_zh`，它会以最高优先级显示。

---

## 桌面端

*技能与插件*

基础 Agent 不具备你的工作流，需要扩展。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | MCP 支持、跨 Agent 支持、API 网关与中转；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 17.8k 🚀 +215/d | **92** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | English · 한국어 · 简体中文 · Français · Deutsch | 🟢 较易 | — | — | 131.2k 🚀 +475/d | **88** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 32.6k 🚀 +1326/d | **86** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 88.9k 🚀 +254/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 6.8k 🚀 +162/d | **83** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows… † | 🟢 开箱即用 | ✅ | — | 159.7k 🚀 +81/d | **82** |
| 🏆 **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 51.8k 🚀 +60/d | **80** |
| ✅ **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | 跨 Agent 支持、通知提醒；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 27.6k 🚀 +90/d | **77** |
| ✅ **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | 跨 Agent 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 31.8k 🚀 +71/d | **72** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | MCP 支持。 ‡ | 🟡 需配置 | — | — | 7.9k 🚀 +69/d | **71** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | MCP 支持。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 25.3k 🚀 +17/d | **68** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 9.6k 🚀 +66/d | **68** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 10.1k 🚀 +13/d | **68** |
| ✅ **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. † | 🔴 较重 | — | — | 12.6k 🚀 +69/d | **62** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.7k | **62** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | 样式串味。五份报告共用 57 个类名，其中 13 个同名不同定义（.copy .kpis .badge .chip……），所以给每份样式的每条选择器加作用域前缀 图片路径。各报告的图相对自己那份 json 的目录（images/…、E01-01/f1.png），合成后按输出文件的位置重算 | 🟢 较易 | — | — | 7.8k 🚀 +18/d | **60** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 6.6k 🚀 +33/d | **60** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. † | 🟢 较易 | — | — | 25.6k 🚀 +22/d | **56** |
| 🔹 **[s1dashu/ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill)** | ip-as-logo is a compact Agent Skill for generating extremely simple, cute, company-ready IP mascots. † | 🟢 开箱即用 | ✅ | — | 6.9k 🚀 +7/d | **56** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Copilot。 ‡ | 🟢 较易 | — | — | 1.1k | **56** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 3k | **55** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 1.3k | **55** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | 模型与供应商路由。 ‡ | 🟢 开箱即用 | ✅ | — | 366 | **53** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO 是一个轻量、CLI 优先的 AI Coding Agent 编排层。把同一个任务交给你明确选择的 Agent 和模型，并行执行，比较原始回答，再决定下一步。 | 🟢 开箱即用 | — | — | 574 | **52** |
| 🔹 **[nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 4.5k | **51** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | 🔌 多工具支持：开箱即用支持 32 款 AI 工具（Claude Code、Codex、Cursor、Gemini CLI、Windsurf、Trae、Cline、Augment、Goose 等），并支持自定义扩展。 🔄 智能同步：自动化的软链接管理，确保您的工具始终使用最新版本的技能，无需手动复制文件。 | 🟢 开箱即用 | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[hoodini/ai-agents-skills](https://github.com/hoodini/ai-agents-skills)** | 跨 Agent 支持、MCP 支持、计费与计量；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 309 | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. † | 🟡 需配置 | — | — | 1.3k | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | ✅ | — | 956 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | 多账号切换、团队协作；兼容 Claude Code、Droid。 ‡ | 🔴 较重 | — | — | 791 | **48** |

*还有 6 个工具见[完整索引](data/index.json)。*

**也能做这件事：** [nexu-io/open-design](https://github.com/nexu-io/open-design)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)、[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)

## 会话与记忆

*会话持久化*

合上笔记本或断网就会中断长时间运行的会话。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 技能与插件、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 68.2k 🚀 +155/d | **89** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 17.1k 🚀 +25/d | **67** |
| ✅ **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | 跨 Agent 支持、MCP 支持、API 网关与中转；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟡 需配置 | — | — | 34.1k 🚀 +16/d | **66** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.6k 🚀 +11/d | **62** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 899 | **58** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | 面向 AI 编程与桌面助手的本地优先、可溯源长期记忆系统。 高精度、不乱召回、对小模型友好：摒弃“把大量噪音塞满上下文”的粗暴做法，融合词法、结构化主张、时间窗口与向量多路通道，并支持本地 ONNX 交叉编码重排（hs-rerank-1）。 | 🟢 较易 | ✅ | — | 542 | **58** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | 跨 Agent 支持、技能与插件、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟡 需配置 | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 612 | **57** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | 图形界面与桌面端、技能与插件、自动故障转移；兼容 Claude Code、OpenCode、Copilot。 ‡ | 🔴 较重 | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 662 | **55** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code(命令 dao)是终端原生的 AI 编码助手:在你的终端里读代码、写代码、跑命令、修 bug,边流式展示推理与工具调用,边在审批门下安全执行,直到任务做完。 它面向 DeepSeek V4(1M 上下文),中文优先,灵感来自 Claude Code,但走的是另一条路——不靠贵模型堆体验,而是充分发挥 DeepSeek 的高性价比与极低缓存定价:通过工程化的字节稳定前缀,让跨会话记… | 🟢 较易 | — | — | 608 | **55** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | 设置 API Token（点 Generate 自动生成） | 🔴 较重 | — | — | 1.5k | **54** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 440 | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang 是一个把复杂工作变成可运行流程的智能工作系统。 会话：可恢复、可分叉、可导出、可检查的 coding 对话与执行记录。 | 🟡 需配置 | — | — | 2.1k | **53** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 425 | **53** |
| 🔹 **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | 跨 Agent 支持、可自托管、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 340 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | 模型与供应商路由。 ‡ | 🟡 需配置 | — | — | 17.5k | **52** |
| 🔹 **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | 跨 Agent 支持、多智能体编排、API 网关与中转；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 796 | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 图形界面与桌面端、MCP 支持、Agent 运行时。 ‡ | 🟢 开箱即用 | — | — | 444 | **52** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | 多智能体编排。 ‡ | 🔴 较重 | — | — | 698 | **50** |
| 🔹 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | 确定性召回。 相关度 × 时间衰减 × 重要度，全部在本地计算。检索自己的记忆不需要模型调用、不需要网络、不需要 API key。 内置 prompt 注入。 在 OpenClaw 上，伴生插件会在每一轮对话前注入一份紧凑索引，让 agent 开口时就已经知道它知道什么。 | 🟢 较易 | — | ✅ | 548 | **47** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 476 | **47** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code（DAC） 将桌面编程工作区和终端智能体连接到同一个执行内核。 面对跨文件、多轮对话、多种工具和多人讨论的工作，你可以保留项目上下文、维护可编辑的计划、委派独立子任务、查看执行过程，并让最终回答回到发起工作的对话中。 | 🟢 较易 | — | — | 393 | **47** |
| 👀 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | MCP 支持、图形界面与桌面端、通知提醒。 ‡ | 🔴 较重 | — | — | 515 | **44** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | API 网关与中转、手机端访问、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 448 | **43** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | 跨 Agent 支持、Agent 运行时、可自托管；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 443 | **41** |

**也能做这件事：** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)、[felinics/Memoh](https://github.com/felinics/Memoh)、[JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)、[golutra/golutra](https://github.com/golutra/golutra)、[solo-agent/solo](https://github.com/solo-agent/solo)

## 移动端

*语音输入*

在手机上敲长提示词很痛苦。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 176.9k 🚀 +278/d | **96** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | 跨 Agent 支持、工作区隔离、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 195.4k 🚀 +2538/d | **92** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 跨 Agent 支持、多智能体编排、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 123k 🚀 +219/d | **89** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | MCP 支持、图形界面与桌面端、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 32k 🚀 +7988/d | **86** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | 图形界面与桌面端、会话持久化、工作区隔离；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 18k (+141/d) | **86** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | 图形界面与桌面端、记忆与上下文、API 网关与中转；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 18.5k 🚀 +103/d | **85** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | MCP 支持、通知提醒、跨 Agent 支持；兼容 Codex、Gemini CLI、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 32.8k 🚀 +97/d | **84** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 在你自己的机器上并行运行 agents。无论在手机上还是桌前，都能推进交付。 跨设备： 支持 iOS、Android、桌面端、Web 和 CLI。 | 🟢 较易 | — | ✅ | 28.4k 🚀 +73/d | **78** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | 跨 Agent 支持、计费与计量、MCP 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 11.7k 🚀 +70/d | **74** |
| ✅ **[AhmadHassan-BTed/Jantt](https://github.com/AhmadHassan-BTed/Jantt)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 6.2k 🚀 +55/d | **74** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | 技能与插件、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 38.2k 🚀 +27/d | **73** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | 安全与隔离、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 4.9k 🚀 +48/d | **70** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 图形界面与桌面端、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 7k 🚀 +20/d | **66** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | 跨 Agent 支持、图形界面与桌面端、多智能体编排；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | ✅ | ✅ | 25.1k 🚀 +10/d | **63** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | 图形界面与桌面端、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.7k 🚀 +6/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | 图形界面与桌面端、安全与隔离、MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | ✅ | 15.9k 🚀 +8/d | **63** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 5.7k 🚀 +8/d | **63** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | 多智能体编排、通知提醒、Agent 运行时；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3.5k 🚀 +13/d | **62** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | 图形界面与桌面端、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 2.7k 🚀 +9/d | **62** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | 跨 Agent 支持、图形界面与桌面端、工作区隔离；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 1.4k 🚀 +5/d | **60** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | 开源。赋予 Agent 像你一样调度 Agent 的能力——读懂每个 Agent 的实时上下文，把任务交给最熟悉这项工作的那一个。 | 🟡 需配置 | — | — | 2.3k (+8/d) | **57** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | 工作区隔离、多智能体编排、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 741 | **56** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Pi-Remote 通过 pi 官方扩展 API 接入正在运行的本机会话，不修改 pi 源码，也不接管本机终端。 会话始终由你电脑（Windows / macOS / Linux）上的 pi 进程持有；你可以随时通过浏览器、Android App 或 iPhone App 实时查看输出、点击浏览模型引用的本地文件、回答模型提问、切换模型、执行命令以及管理多台设备上的会话。 | 🟢 开箱即用 | — | — | 342 | **56** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | 工作区隔离、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 341 | **55** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | 多智能体编排、Agent 运行时、MCP 支持；兼容 Codex。 ‡ | 🟢 较易 | ✅ | — | 3.5k | **51** |
| 🔹 **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | 跨 Agent 支持、自动故障转移、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 2.3k | **51** |
| 🔹 **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | 通知提醒、MCP 支持、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 1.4k | **47** |

**也能做这件事：** [JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)、[golutra/golutra](https://github.com/golutra/golutra)、[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

## 自托管与网关

*可自托管*

不希望代码或密钥经过他人的服务器。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 94.9k 🚀 +170/d | **93** |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | MCP 支持、Agent 运行时、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 112.8k 🚀 +104/d | **92** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ ECC 2.0 alpha 已进入仓库 —— ecc2/ 下的 Rust 控制层现已可在本地构建，并提供 dashboard、start、sessions、status、stop、resume 与 daemon 命令。 | 🟡 需配置 | — | — | 324.8k 🚀 +395/d | **89** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | MCP 支持、模型与供应商路由、技能与插件；兼容 Cursor。 ‡ | 🔴 较重 | — | — | 46.4k 🚀 +994/d | **85** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 15.4k 🚀 +106/d | **84** |
| 🏆 **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 图形界面与桌面端、技能与插件；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 5k 🚀 +96/d | **80** |
| ✅ **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | MCP 支持、记忆与上下文、模型与供应商路由。 ‡ | 🟢 较易 | — | — | 3.1k 🚀 +85/d | **77** |
| ✅ **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | 图形界面与桌面端、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 4.2k 🚀 +72/d | **74** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 31k 🚀 +15/d | **67** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | 数字 AI 员工，先有数字方法论：沉淀团队最佳实践，驱动多岗位、多 Agent 接力与协同。 常规步骤用经济型或本地模型，关键步骤用能力更强的模型 | 🟡 需配置 | — | — | 10.4k | **63** |
| 🔹 **[miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web)** | 在 Codex 原生模型选择器中使用账户可用的 ChatGPT 网页版模型，包括 Pro。 消息通过已登录的 ChatGPT 网页会话发送，并受该账户适用的使用限制约束。 | 🟢 较易 | — | — | 16.2k 🚀 +14/d | **61** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | MCP 支持、图形界面与桌面端、Agent 运行时；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 1.1k 🚀 +8/d | **61** |
| 🔹 **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 414 🚀 +9/d | **58** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | 桌面、浏览器、网络与长期记忆 — 即使关上笔记本，Agent 也不会停 Twilight AI — 给 Go 用的轻量 AI SDK，风格参考 Vercel AI SDK | 🟡 需配置 | — | — | 2.8k | **56** |
| 🔹 **[JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)** | MCP 支持、技能与插件、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 309 | **56** |
| 🔹 **[yetone/cumora](https://github.com/yetone/cumora)** | 跨 Agent 支持、图形界面与桌面端、手机端访问；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 4.4k | **55** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 跨 Agent 支持、自动故障转移、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 391 🚀 +6/d | **54** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | MCP 支持、自动故障转移、多智能体编排；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 504 | **52** |
| 🔹 **[AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops)** | 多智能体编排、用量分析。 ‡ | 🟢 较易 | ✅ | — | 6k | **51** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 跨 Agent 支持、自动故障转移、模型与供应商路由；兼容 Claude Code、Gemini CLI、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 567 | **49** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Agent 运行时、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🔴 较重 | — | — | 596 | **48** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | 安全与隔离、MCP 支持、图形界面与桌面端；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 500 | **47** |

**也能做这件事：** [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[topoteretes/cognee](https://github.com/topoteretes/cognee)、[decolua/9router](https://github.com/decolua/9router)、[cita-777/metapi](https://github.com/cita-777/metapi)、[labsai/EDDI](https://github.com/labsai/EDDI)、[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)

## 计费

*额度与用量管理*

看不到剩余额度，任务做到一半就被限流。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | Claude Code 用你的 ChatGPT Pro，Codex 用你的 Claude Max，Claude Desktop 用你的 GLM Coding Plan。 | 🟢 开箱即用 | — | ✅ | 50.3k 🚀 +326/d | **92** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | 跨 Agent 支持、Agent 运行时、自动故障转移；兼容 Codex、Cursor。 ‡ | 🟢 开箱即用 | — | ✅ | 139.1k 🚀 +130/d | **89** |
| 🏆 **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | MCP 支持、多智能体编排、模型与供应商路由；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 6.9k 🚀 +216/d | **84** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | API 网关与中转、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 22k 🚀 +91/d | **81** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | MCP 支持、Agent 运行时、图形界面与桌面端。 ‡ | 🟢 较易 | — | — | 9k 🚀 +31/d | **69** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | 编程永不停歇。使用 RTK + 自动切换到免费/低价 AI 模型，节省 20-40% 的 tokens。 kr/claude-sonnet-4.5 (通过 Kiro 免费使用 Claude 4.5，约 50 积分/月) | 🔴 较重 | — | — | 33.6k 🚀 +21/d | **64** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | 独立账号平台与中转站：OpenRouter、Kimi 开放平台（国内/国际版）、AnyRouter、AgentRouter、AIHubMix、老张 API、Dahl、FoxCode、肖恩 AI、Cubence、RightCode、Grsai、FreeModel、SharedChat、WONG公益站、Krill AI、EMRank、RelayFor、Daya API、PM-AP… 账号站点兼容架构… | 🟡 需配置 | — | ✅ | 5.1k | **60** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 🌐 English · 简体中文 · 繁體中文 · 日本語 · 한국어 ⚡ 直接上手：Base URL、每个提供商的可运行代码，以及 Claude Code、Codex、Cursor、OpenCode 的配置 | 🟢 较易 | — | — | 1.4k 🚀 +6/d | **60** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 通知提醒、跨 Agent 支持、手机端访问；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.3k 🚀 +15/d | **59** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | MCP 支持、跨 Agent 支持、手机端访问；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 6.2k 🚀 +21/d | **57** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | 图形界面与桌面端；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 2.9k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | 中转站的中转站 — 将分散的 AI 中转站聚合为一个统一网关 Sub2API 支持 GET-only 签到预设检测，也可手动选择预设。 | 🔴 较重 | — | — | 3.4k | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做 规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT，Codex 只负责 执行。 | 🔴 较重 | — | — | 7.8k | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 369 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | MCP 支持、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟢 较易 | — | — | 351 | **52** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | API 网关与中转、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 547 | **51** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis 是一款免费、基于 MIT 协议的开源 macOS 菜单栏软件，直接读取电脑上 AI 编程工具已有的会话日志，实时显示 token 用量、花费与订阅额度。 它支持超过 25 款工具——包括 Claude Code、Codex、Cursor、OpenCode、Gemini CLI、Copilot、Kiro 与 Antigravity——完全在本地设备完成解析，无 Dock 图标、不收集… | 🟢 较易 | — | ✅ | 531 | **51** |
| 🔹 **[Makson179/Bello](https://github.com/Makson179/Bello)** | 多智能体编排、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | — | 451 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 跨 Agent 支持、API 网关与中转、多智能体编排；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 326 | **51** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 自动故障转移、图形界面与桌面端、安全与隔离；兼容 Codex。 ‡ | 🔴 较重 | — | — | 983 | **45** |

**也能做这件事：** [farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)、[hoodini/ai-agents-skills](https://github.com/hoodini/ai-agents-skills)

## 隔离

*工作区隔离*

并行 Agent 会互相覆盖文件，除非各自有独立工作副本。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 50.2k 🚀 +30/d | **69** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | MCP 支持、技能与插件、多智能体编排；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 35.1k 🚀 +23/d | **69** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 13.1k 🚀 +10/d | **66** |
| ✅ **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | 跨 Agent 支持、记忆与上下文、多智能体编排；兼容 Claude Code、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 5k | **63** |
| ✅ **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | MCP 支持、跨 Agent 支持、API 网关与中转；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 2.9k 🚀 +27/d | **62** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.4k | **61** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 多智能体编排、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 693 | **60** |
| 🔹 **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Agent 运行时、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 1.8k | **59** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 多智能体编排、技能与插件、MCP 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | — | — | 1.8k | **57** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Claude Code、Codex、OpenCode、Grok、Gemini CLI、Antigravity CLI、Pi、Command Code、Hermes Agent、Muse Code、Oh My Pi 和 Cursor CLI 可以并排运行。 每个工具都运行在自己的持久 tmux 会话中。 | 🟢 开箱即用 | — | — | 739 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | MCP 支持、多智能体编排、Agent 运行时；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 519 | **56** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | 两个 AI Agent 做同一个任务：一个写代码，另一个审查。 自带端点 — 导入其他 Agent 的配置（opencode、codex、claude、kimi、pi、omp、gemini、killi）、手动添加密钥，或用 ChatGPT、Command Code、OpenCode Go、Muse Code 订阅登录 | 🟢 较易 | — | ✅ | 379 | **55** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | 跨 Agent 支持、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 943 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | 跨 Agent 支持、MCP 支持、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 488 | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | 多智能体编排、用量分析、记忆与上下文；兼容 Droid。 ‡ | 🔴 较重 | — | — | 2.2k | **53** |
| 🔹 **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | 让 Claude Code、Codex、CodeBuddy Code、Cursor、Windsurf、Copilot、Gemini CLI、OpenCode、Grok Build、OpenClaw、Hermes Agent、Oh-my-Pi、Pi、Kiro、Antigravity、Trae、DeepSeek Harness、WorkBuddy 和任何 MCP 客户端共用同一套项目记忆。 | 🔴 较重 | — | — | 999 | **53** |
| 🔹 **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | 跨 Agent 支持、Agent 运行时、多智能体编排；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 1.6k | **52** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 748 | **52** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 977 | **47** |
| 🔹 **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | 一个 Model Context Protocol (MCP) 服务器，用于结构化的规格驱动开发，配备实时仪表板和 VSCode 扩展。 | 🔴 较重 | — | — | 4.3k | **45** |

**也能做这件事：** [stablyai/orca](https://github.com/stablyai/orca)、[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)、[leepokai/Codync](https://github.com/leepokai/Codync)、[flyhero/antumi](https://github.com/flyhero/antumi)、[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)、[tigicion/dao-code](https://github.com/tigicion/dao-code)、[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)、[automazeio/ccpm](https://github.com/automazeio/ccpm)

## 桌面端

*图形界面与桌面端*

纯终端工具把不熟悉命令行的人挡在门外。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | 多智能体编排；兼容 OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 234.4k 🚀 +256/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | 一个把决定权交给模型的智能体运行框架（agent harness）。 其他评测框架： 在任务环境中直接运行 Freehand Runtime。 | 🟢 较易 | — | ✅ | 13.5k 🚀 +349/d | **87** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | 99 种影片风格，交给你的编程 agent。挑一个风格，带上你的故事，agent 用代码把整支片做出来。 | 🟡 需配置 | — | ✅ | 31k 🚀 +246/d | **85** |
| 🏆 **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | ✅ | 4.4k 🚀 +116/d | **79** |
| 🏆 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | OpenAI Skydive 的开源替代 —— 语音优先、跨平台的 computer-use harness。 Agent voice — 一个声音在同一条 harness 循环里指挥 Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot、Windsurf、Cline、Amp、Qwen Code、Goose、OpenCode、Pi。 | 🟢 较易 | — | — | 563 🚀 +141/d | **78** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | 跨 Agent 支持、多智能体编排、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 9.5k 🚀 +66/d | **75** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | 把几段素材交给 OpenFilm，告诉它想留下哪些瞬间。智能体剪出第一版后，你可以指着画面说哪里要改，也可以自己动手。 | 🟢 开箱即用 | ✅ | ✅ | 10.9k 🚀 +26/d | **67** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | 跨 Agent 支持、记忆与上下文、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.5k 🚀 +48/d | **66** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | 跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 2.3k 🚀 +5/d | **61** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | 免费、开源的一站式平台，统一管理你所有的 AI 编程 Agent —— 覆盖桌面、CLI、Web 三端。 Agent-first CLI —— 发现专为 Agent 打造的 CLI 工具，这是 Agent 扩展生态的新兴方向。 | 🟢 开箱即用 | — | — | 523 | **56** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 853 | **52** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | 接入新的语音厂商：openai、grok、qwen 和 gateway 共用一个 Realtime 客户端，区别只在 profile，所以协议兼容 OpenAI Realtime 的新厂商加一个 profile 就行。 编写对话流程：流程是 JSON 文件，加载时会校验。 | 🟡 需配置 | — | — | 986 | **51** |
| 👀 **[Arvincreator/project-golem](https://github.com/Arvincreator/project-golem)** | MCP 支持、多智能体编排、技能与插件。 ‡ | 🟡 需配置 | — | — | 643 | **38** |

**也能做这件事：** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[nexu-io/open-design](https://github.com/nexu-io/open-design)、[yetone/magpie](https://github.com/yetone/magpie)、[openai/codex](https://github.com/openai/codex)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)、[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

## 计费

*计费与计量*

多人共用容量时，必须精确计量并结算。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | ✅ | 12.6k 🚀 +173/d | **88** |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost 是社媒内容复刻与创作 Skill，支持包括 Codex、Claude Code（CC）、DSH、WorkBuddy 在内的 20+ AI Agent。 你可以直接在 Agent 里提出需求，把参考链接、主题和素材交给 Agent，支持视频和图文类型的复刻。 | 🟢 开箱即用 | ✅ | ✅ | 5.4k 🚀 +181/d | **84** |
| ✅ **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Agent 运行时、技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | — | 13.3k 🚀 +92/d | **75** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | 多账号管理 - 支持多种上游账号类型（OAuth、API Key） 内置支付系统 - 支持 EasyPay 易支付、支付宝官方、微信官方、Stripe，用户自助充值，无需独立部署支付服务（配置指南） | 🟡 需配置 | — | — | 47.8k 🚀 +63/d | **74** |
| ✅ **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | 自动实机预告片 (openmotion_game_trailer) —— 自动录制 3 段 5 秒 1280×720（竖屏游戏 720×1280）实机片段，合成约 19 秒带封面与「立即游玩」尾板的可编辑视频工程并渲染为 MP4，直接用于社媒宣发。 💰 做出你的第一款 10 万美金游戏：制作 → 验证 → 上架变现。 | 🟢 较易 | — | — | 7.2k 🚀 +66/d | **74** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Agent 运行时、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 966 | **56** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 通知提醒、API 网关与中转、跨 Agent 支持；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 737 🚀 +10/d | **56** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | MCP 支持、跨 Agent 支持、工作区隔离；兼容 Claude Code、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 425 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | MCP 支持。 ‡ | 🔴 较重 | — | — | 12.5k 🚀 +7/d | **49** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 记忆与上下文；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 908 | **49** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | MCP 支持；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 477 | **48** |

**也能做这件事：** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)、[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[wangzan101/Mika](https://github.com/wangzan101/Mika)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)

## 并行

*并行执行*

任务串行执行、只能干等；并行能压缩总耗时。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 82.9k 🚀 +163/d | **92** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 跨 Agent 支持、技能与插件、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 34.9k 🚀 +16/d | **66** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | 版本号形式：4. . （HeadVer）；同一周的发行版从 .0 开始编号 就 NeXT-Flow 本身而言，GitHub 只用于发布。 | 🟢 开箱即用 | ✅ | — | 1.3k | **59** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | MCP 支持、通知提醒、额度与用量管理。 ‡ | 🟡 需配置 | — | — | 9.3k | **58** |
| 🔹 **[golutra/golutra](https://github.com/golutra/golutra)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 3.9k | **54** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | 跨 Agent 支持、技能与插件、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.1k | **54** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | 技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | — | ✅ | 705 | **54** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 跨 Agent 支持、工作区隔离、通知提醒；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 8.5k 🚀 +4/d | **51** |
| 👀 **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟡 需配置 | — | — | 480 | **41** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[stablyai/orca](https://github.com/stablyai/orca)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)、[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)、[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)、[felinics/Memoh](https://github.com/felinics/Memoh)、[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)

## 故障转移

*自动故障转移*

某个账号或供应商不可用时，任务应自动切到下一个而不是中断。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | 一个 agent skill，能找到照片的拍摄地点——并展示它的推理过程。 街景核验：match.py 整图排序不理想（盛花期，照片在人行道上拍而街景车走在路中间），于是用 --query-box 0,900,1440,1600 只比树所在的区域，再取 2009 / 2024 两期街景核对石墙、台阶、路灯杆这些不变的地物。 | 🟢 开箱即用 | — | — | 8.7k 🚀 +39/d | **72** |
| ✅ **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | 跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 5.2k 🚀 +100/d | **71** |
| ✅ **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | 图形界面与桌面端、MCP 支持、API 网关与中转。 ‡ | 🟡 需配置 | — | — | 10.5k 🚀 +23/d | **64** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 661 | **57** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Node 22+ LTS（用于钩子脚本 — 通常与 Claude Code / Codex / Gemini CLI 一起已安装） /om-review-brief 通过汇总所有内容生成完整的评估简报：成就记录、决策、事件、能力证据和 1:1 反馈 | 🟡 需配置 | — | — | 5.6k | **55** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | MCP 支持、技能与插件、跨 Agent 支持；兼容 Claude Code、Cursor。 ‡ | 🟢 较易 | — | — | 448 | **53** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 679 | **50** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | 模型与供应商路由、技能与插件；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 8.1k | **44** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)、[simplexai-labs/linger](https://github.com/simplexai-labs/linger)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)

## 安全

*安全与隔离*

Agent 会执行任意代码并持有凭据，必须控制影响范围。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | MCP 支持、技能与插件、跨 Agent 支持；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 12.8k 🚀 +196/d | **78** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | MCP 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 5.1k 🚀 +27/d | **69** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Cursor、Cline / Roo。 ‡ | 🟢 较易 | — | — | 494 | **53** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Codex、Cursor。 ‡ | 🟢 较易 | — | — | 469 | **53** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 3k | **52** |
| 🔹 **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | 跨 Agent 支持、可自托管、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 583 | **50** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | 在 Slack thread 里发起任务，在你自己的机器/环境里执行，过程可见、权限可控、结果可审计。 | 🟡 需配置 | — | — | 450 | **41** |

**也能做这件事：** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[wangzan101/Mika](https://github.com/wangzan101/Mika)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)、[simplexai-labs/linger](https://github.com/simplexai-labs/linger)、[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)、[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)、[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)

## 供应商

*多供应商聚合*

订阅和 API Key 散落各处，希望统一到一个入口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | MCP 支持、图形界面与桌面端、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 162.5k 🚀 +250/d | **94** |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | 跨 Agent 支持、可自托管、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 4.7k 🚀 +5/d | **57** |
| 🔹 **[erickochen/purple](https://github.com/erickochen/purple)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Cursor。 ‡ | 🟢 较易 | — | ✅ | 818 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | 通过频道、讨论串、任务看板和频道团队协调多个智能体。 Server（:8080）- Go API、WebSocket hub、认证和 PostgreSQL 持久化。 | 🟡 需配置 | — | — | 592 | **40** |

**也能做这件事：** [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)、[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

---

## ⚔️ 挑战者

挑战者已经覆盖了在位者的部分场景，且增长很快，但**尚未达到淘汰门槛**——要么能力覆盖不全，要么热度差距仍然很大。这些组合最值得关注，下一次真正的淘汰最可能从它们之中产生。

| 在位者 | 挑战者 | 覆盖度 | 热度差距 |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | star 数为 0.31 倍（50,340 vs 162,480） |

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
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 21.41x the stars (6,917 vs 323) | 🤖 自动（high） |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 8.13x the stars (22,031 vs 2,711) | 🤖 自动（high） |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 128.22x the stars (68,213 vs 532) | 🤖 自动（high） |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 91.45x the stars (34,932 vs 382) | 🤖 自动（high） |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 250.58x the stars (112,762 vs 450) | 🤖 自动（high） |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 51.74x the stars (50,340 vs 973) | 🤖 自动（high） |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 68.86x the stars (51,779 vs 752) | 🤖 自动（high） |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.41x the stars (68,213 vs 3,342) | 🤖 自动（high） |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-skill)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 101.73x the stars (51,779 vs 509) | 🤖 自动（high） |
| **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 143.43x the stars (51,779 vs 361) | 🤖 自动（high） |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 123.13x the stars (68,213 vs 554) | 🤖 自动（high） |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 13.36x the stars (51,779 vs 3,876) | 🤖 自动（high） |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 251.04x the stars (324,844 vs 1,294) | 🤖 自动（high） |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 46.43x the stars (17,784 vs 383) | 🤖 自动（high） |
| **[google/artemis](https://github.com/google/artemis)** | **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 9.22x the stars (176,873 vs 19,188) | 🤖 自动（high） |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 13.57x the stars (51,779 vs 3,815) | 🤖 自动（high） |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 54.33x the stars (28,417 vs 523) | 🤖 自动（high） |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 159.32x the stars (51,779 vs 325) | 🤖 自动（high） |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 192.10x the stars (112,762 vs 587) | 🤖 自动（high） |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 514.81x the stars (324,844 vs 631) | 🤖 自动（high） |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 30.56x the stars (38,226 vs 1,251) | 🤖 自动（high） |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 37.79x the stars (22,031 vs 583) | 🤖 自动（high） |
| **[robzilla1738/harness-terminal](https://github.com/robzilla1738/harness-terminal)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 8.83x the stars (2,745 vs 311) | 🤖 自动（high） |
| **[routatic/proxy](https://github.com/routatic/proxy)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 165.12x the stars (162,480 vs 984) | 🤖 自动（high） |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 65.96x the stars (51,779 vs 785) | 🤖 自动（high） |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 56.72x the stars (28,417 vs 501) | 🤖 自动（high） |
| **[vaibhav-space/my-ai-coding-workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 49.26x the stars (17,784 vs 361) | 🤖 自动（high） |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 12.75x the stars (17,784 vs 1,395) | 🤖 自动（high） |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 67.25x the stars (31,002 vs 461) | 🤖 自动（high） |
| **[yc-software/qm](https://github.com/yc-software/qm)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.48x the stars (324,844 vs 16,679) | 🤖 自动（high） |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/amap-ml/longhorizon-harness)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 49.06x the stars (94,935 vs 1,935) | 🤖 自动（medium） |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.10x the stars (68,213 vs 3,087) | 🤖 自动（medium） |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.89x the stars (28,417 vs 5,811) | 🤖 自动（high） |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 68.13x the stars (51,779 vs 760) | 🤖 自动（medium） |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 7.10x the stars (17,146 vs 2,414) | 🤖 自动（medium） |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.35x the stars (68,213 vs 998) | 🤖 自动（medium） |
| **[Tencent/LoopForge](https://github.com/tencent/loopforge)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 13.69x the stars (94,935 vs 6,933) | 🤖 自动（high） |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 130.10x the stars (51,779 vs 398) | 🤖 自动（medium） |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.93x the stars (22,031 vs 7,520) | 🤖 自动（high） |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 138.08x the stars (68,213 vs 494) | 🤖 自动（medium） |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 49.31x the stars (51,779 vs 1,050) | 🤖 自动（medium） |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.89x the stars (1,596 vs 553) | 🤖 自动（medium） |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 21.39x the stars (51,779 vs 2,421) | 🤖 自动（medium） |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.05x the stars (8,620 vs 430) | 🤖 自动（medium） |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.43x the stars (2,745 vs 1,129) | 🤖 自动（high） |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 75.79x the stars (68,213 vs 900) | 🤖 自动（medium） |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.79x the stars (324,844 vs 16,413) | 🤖 自动（high） |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.29x the stars (741 vs 324) | 🤖 自动（high） |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.69x the stars (33,551 vs 7,158) | 🤖 自动（medium） |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 1.96x the stars (693 vs 353) | 🤖 自动（high） |
| **[Leonxlnx/earshot](https://github.com/leonxlnx/earshot)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 2.38x the stars (17,784 vs 7,466) | 🤖 自动（medium） |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.84x the stars (1,083 vs 588) | 🤖 自动（high） |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 2.45x the stars (94,935 vs 38,814) | 🤖 自动（medium） |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 10.95x the stars (51,779 vs 4,730) | 🤖 自动（medium） |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.80x the stars (51,779 vs 28,845) | 🤖 自动（high） |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/seo-promt-master)** | **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | 1.48x the stars (899 vs 609) | 🤖 自动（medium） |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 5.83x the stars (51,779 vs 8,886) | 🤖 自动（medium） |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 3.63x the stars (324,844 vs 89,424) | 🤖 自动（medium） |
| **[QuantumNous/new-api](https://github.com/quantumnous/new-api)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 1.77x the stars (94,935 vs 53,758) | 🤖 自动（high） |
| **[BennyKok/omg.dev](https://github.com/bennykok/omg.dev)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 1.32x the stars (741 vs 562) | 🤖 自动（medium） |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 4.82x the stars (1,796 vs 373) | 🤖 自动（high） |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 4.45x the stars (51,779 vs 11,627) | 🤖 自动（medium） |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 30.35x the stars (17,146 vs 565) | 🤖 自动（medium） |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.12x the stars (1,136 vs 535) | 🤖 自动（medium） |
| **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 5.42x the stars (94,935 vs 17,512) | 🤖 自动（medium） |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 6.09x the stars (38,226 vs 6,272) | 🤖 自动（medium） |

### 已淘汰工具

| 工具 | 分类 | Star | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | self-hosting-gateways | 89.4k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | self-hosting-gateways | 53.8k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | self-hosting-gateways | 38.8k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (9/9)。 |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | desktop-ui-2 | 28.8k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[google/artemis](https://github.com/google/artemis)** | mobile | 19.2k | 🔻 已被取代 | 已被 msitarzewski/agency-agents 取代：covers 100% of capabilities (6/6)。 |
| **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | self-hosting-gateways | 17.5k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (4/4)。 |
| **[yc-software/qm](https://github.com/yc-software/qm)** | self-hosting-gateways | 16.7k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | self-hosting-gateways | 16.4k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (9/9)。 |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | desktop-ui-2 | 11.6k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | desktop-ui-2 | 8.9k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.5k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | desktop-ui-2 | 7.5k | 🔻 已被取代 | 已被 kajisho5/ffmpeg-skill 取代：covers 100% of capabilities (4/4)。 |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.2k | 🔻 已被取代 | 已被 decolua/9router 取代：covers 100% of capabilities (4/4)。 |
| **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | self-hosting-gateways | 6.9k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (10/10)。 |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | mobile | 6.3k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (5/5)。 |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.8k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (9/9)。 |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | desktop-ui-2 | 4.7k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | desktop-ui-2 | 3.9k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | desktop-ui-2 | 3.8k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | sessions-memory | 3.3k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (9/9)。 |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | sessions-memory | 3.1k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (7/7)。 |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | desktop-ui-2 | 2.4k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (6/6)。 |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | sessions-memory | 2.4k | 🔻 已被取代 | 已被 akitaonrails/ai-memory 取代：covers 100% of capabilities (7/7)。 |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | self-hosting-gateways | 1.9k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (8/8)。 |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | desktop-ui-2 | 1.4k | 🔻 已被取代 | 已被 kajisho5/ffmpeg-skill 取代：covers 100% of capabilities (4/4)。 |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | self-hosting-gateways | 1.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (7/7)。 |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 已被取代 | 已被 leepokai/Codync 取代：covers 100% of capabilities (7/7)。 |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | desktop-ui-2 | 1.1k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[hex/claude-council](https://github.com/hex/claude-council)** | sessions-memory | 998 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (8/8)。 |
| **[routatic/proxy](https://github.com/routatic/proxy)** | providers | 984 | 🔻 已被取代 | 已被 farion1231/cc-switch 取代：covers 100% of capabilities (5/5)。 |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 973 | 🔻 已被取代 | 已被 yetone/magpie 取代：covers 100% of capabilities (4/4)。 |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | sessions-memory | 900 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (5/5)。 |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | desktop-ui-2 | 785 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (6/6)。 |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | desktop-ui-2 | 760 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | desktop-ui-2 | 752 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | self-hosting-gateways | 631 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | sessions-memory | 609 | 🔻 已被取代 | 已被 riponcm/projectmem 取代：covers 100% of capabilities (4/4)。 |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | parallelism | 588 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (4/4)。 |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | self-hosting-gateways | 587 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 583 | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | sessions-memory | 565 | 🔻 已被取代 | 已被 akitaonrails/ai-memory 取代：covers 100% of capabilities (4/4)。 |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | mobile | 562 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (8/8)。 |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | sessions-memory | 554 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (8/8)。 |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | sessions-memory | 553 | 🔻 已被取代 | 已被 huytieu/COG-second-brain 取代：covers 100% of capabilities (5/5)。 |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | desktop-ui-2 | 535 | 🔻 已被取代 | 已被 data-goblin/power-bi-agentic-development 取代：covers 100% of capabilities (6/6)。 |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | sessions-memory | 532 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (5/5)。 |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 523 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | desktop-ui-2 | 509 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 501 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (8/8)。 |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions-memory | 494 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (4/4)。 |
| **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | self-hosting-gateways | 461 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (7/7)。 |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | self-hosting-gateways | 450 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | sessions-memory | 430 | 🔻 已被取代 | 已被 Gentleman-Programming/engram 取代：covers 100% of capabilities (4/4)。 |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | desktop-ui-2 | 398 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (6/6)。 |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | desktop-ui-2 | 383 | 🔻 已被取代 | 已被 kajisho5/ffmpeg-skill 取代：covers 100% of capabilities (5/5)。 |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | parallelism | 382 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | isolation | 373 | 🔻 已被取代 | 已被 pedrohcgs/claude-code-my-workflow 取代：covers 100% of capabilities (5/5)。 |
| **[vaibhav-space/my-ai-coding-workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** | desktop-ui-2 | 361 | 🔻 已被取代 | 已被 kajisho5/ffmpeg-skill 取代：covers 100% of capabilities (4/4)。 |
| **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | desktop-ui-2 | 361 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | isolation | 353 | 🔻 已被取代 | 已被 kivio-app/kivio 取代：covers 100% of capabilities (7/7)。 |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | desktop-ui-2 | 325 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | mobile | 324 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (7/7)。 |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 323 | 🔻 已被取代 | 已被 WhiteBr1ck/agy-powertools 取代：covers 100% of capabilities (4/4)。 |
| **[robzilla1738/harness-terminal](https://github.com/robzilla1738/harness-terminal)** | mobile | 311 | 🔻 已被取代 | 已被 leepokai/Codync 取代：covers 100% of capabilities (8/8)。 |

---

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)：

1. **推荐工具** —— 在 [`config/seeds.json`](config/seeds.json) 里加上仓库和分类，下次抓取会用同样的门槛评估它。
2. **质疑结论** —— 如果某个工具被误淘汰、或某项能力识别错了，修改 [`config/overrides.json`](config/overrides.json)，或开 issue 并引用该工具页面上的证据句。

<sub>由 `agentindex` 于 2026-12-19 10:04 UTC 生成，所有数字均为自动重建，不手工编辑。</sub>
