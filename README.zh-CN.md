<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Awesome Agent Tools 中文版

> **用现有工具拼出一个「AGI」。** 单个 AI Agent 的局限太大：额度会用完、人不在电脑旁就停工、新会话记不住项目。本仓库持续搜集并验证那些专门补上这些短板的工具，同时记录哪些工具已经被更强的后来者取代。

**[English](README.md)** · [方法论](docs/METHODOLOGY.md) · [淘汰规则](docs/SUPERSEDE.md) · [能力分类法](docs/TAXONOMY.md) · [机器可读索引](data/index.json)

**200 个工具**，分 **12 个分类** · **70 个已淘汰**（见[淘汰区](#-淘汰区)） · 最近更新 **2026-12-16 00:25 UTC**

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
| （无） | 项目**自带的中文 README**原文，作者自己的措辞 | 39 |
| ‡ | 我们**根据检测到的能力生成**的中文说明（能力名称本身有官方中文名） | 143 |
| † | 项目只写了英文，**保留英文原文，不做机器翻译** | 7 |

带 † 的条目我们**不会**把它翻成中文。翻译会让项目「说出」它从没说过的话，而这个仓库的全部价值就在于结论可核查——一句诚实的英文，比一段流畅的杜撰更有用。带 ‡ 的条目是**我们自己写的**概括，每条结论都能在项目 README 里找到对应证据。

如果你想补齐某个工具的中文说明，欢迎在 [`config/overrides.json`](config/overrides.json) 里加一条 `summary_zh`，它会以最高优先级显示。

---

## 桌面端

*技能与插件*

基础 Agent 不具备你的工作流，需要扩展。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 88k 🚀 +596/d | **84** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 6.3k 🚀 +131/d | **83** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows… † | 🟢 开箱即用 | ✅ | — | 159.4k 🚀 +78/d | **81** |
| ✅ **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | 跨 Agent 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 31.6k 🚀 +72/d | **72** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | MCP 支持、图形界面与桌面端、多账号切换。 ‡ | 🟢 较易 | — | — | 8.9k 🚀 +40/d | **71** |
| ✅ **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 11.5k 🚀 +44/d | **70** |
| ✅ **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | English \| 简体中文 \| Bahasa Indonesia \| 日本語 兼容性与验证范围：三家安装重装通过；Codex在线回归通过，Claude Code/Kimi在线回归受测试账户条件阻塞，待补验。 | 🟢 开箱即用 | ✅ | — | 8.8k 🚀 +33/d | **70** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 10k 🚀 +12/d | **68** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 9.4k 🚀 +52/d | **65** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm 让任何编程智能体都能做视频，再配上编辑器，它做出的一切你都能改。 调色：用示波器、色轮和曲线给每个片段调色，支持相机 Log 素材和 .cube LUT。 | 🟢 开箱即用 | ✅ | ✅ | 10.8k 🚀 +8/d | **64** |
| ✅ **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | English · 中文 · 日本語 · 한국어 · Deutsch · Español 兼容宿主：Claude Code、Cursor、Codex、Windsurf、Cline、Antigravity、OpenCode、GitHub Copilot、Roo Code、DeepSeek Harness（dsh-oil-ui）、Kimi Code、Trae 及任意支持 SKILL.md 的 Age… | 🟢 开箱即用 | ✅ | — | 4.6k 🚀 +16/d | **63** |
| 🔹 **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. † | 🔴 较重 | — | — | 12.4k 🚀 +66/d | **61** |
| 🔹 **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | 跨 Agent 支持、通知提醒、用量分析；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 28.8k 🚀 +15/d | **61** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | 样式串味。五份报告共用 57 个类名，其中 13 个同名不同定义（.copy .kpis .badge .chip……），所以给每份样式的每条选择器加作用域前缀 图片路径。各报告的图相对自己那份 json 的目录（images/…、E01-01/f1.png），合成后按输出文件的位置重算 | 🟢 较易 | — | — | 7.7k 🚀 +17/d | **60** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 6.4k 🚀 +38/d | **60** |
| 🔹 **[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill)** | A Claude Code skill that rewrites dense, ambiguous English into ASD-STE100 Simplified Technical English (STE) — the controlled-language standard the aerospace and defense industry built so aircraft m… † | 🟢 较易 | — | — | 7.5k 🚀 +24/d | **59** |
| 🔹 **[s1dashu/ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill)** | ip-as-logo is a compact Agent Skill for generating extremely simple, cute, company-ready IP mascots. † | 🟢 开箱即用 | ✅ | — | 6.9k 🚀 +9/d | **57** |
| 🔹 **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | MCP 支持、图形界面与桌面端、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 3.9k | **57** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. † | 🟢 较易 | — | — | 25.5k 🚀 +23/d | **56** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Copilot。 ‡ | 🟢 较易 | — | — | 1.1k | **56** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | 跨 Agent 支持、团队协作；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 3.8k | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 3k | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | 并行执行；兼容 Claude Code。 ‡ | 🟢 开箱即用 | — | ✅ | 698 | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | 跨 Agent 支持、MCP 支持、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.1k | **54** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO 是一个轻量、CLI 优先的 AI Coding Agent 编排层。把同一个任务交给你明确选择的 Agent 和模型，并行执行，比较原始回答，再决定下一步。 | 🟢 开箱即用 | — | — | 574 | **52** |
| 🔹 **[nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 4.5k | **51** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | 🔌 多工具支持：开箱即用支持 32 款 AI 工具（Claude Code、Codex、Cursor、Gemini CLI、Windsurf、Trae、Cline、Augment、Goose 等），并支持自定义扩展。 🔄 智能同步：自动化的软链接管理，确保您的工具始终使用最新版本的技能，无需手动复制文件。 | 🟢 开箱即用 | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[nurettincoban/ai-prd-workflow](https://github.com/nurettincoban/ai-prd-workflow)** | 想法或现有代码 → 经过验证的 PRD → 功能 → 规则 → 有序的 RFC → 经过评审和测试的代码 | 🟢 较易 | — | — | 319 | **51** |
| 🔹 **[hoodini/ai-agents-skills](https://github.com/hoodini/ai-agents-skills)** | 跨 Agent 支持、MCP 支持、计费与计量；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 308 | **51** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | Open-source TypeScript runtime for AI agents that remember across sessions, adapt personality and mood, orchestrate multi-agent teams, and forge tools at runtime. † | 🔴 较重 | — | — | 696 | **50** |

*还有 11 个工具见[完整索引](data/index.json)。*

**也能做这件事：** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[nexu-io/open-design](https://github.com/nexu-io/open-design)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)、[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)、[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)、[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)

## 会话与记忆

*会话持久化*

合上笔记本或断网就会中断长时间运行的会话。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 技能与插件、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 67.6k 🚀 +141/d | **89** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | MCP 支持、跨 Agent 支持、可自托管；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 30.9k 🚀 +13/d | **67** |
| ✅ **[Vincentwei1021/anything2explainer](https://github.com/Vincentwei1021/anything2explainer)** | Agent 运行时、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 4.1k 🚀 +42/d | **66** |
| ✅ **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | 跨 Agent 支持、MCP 支持、API 网关与中转；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟡 需配置 | — | — | 34k 🚀 +12/d | **65** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 17k 🚀 +12/d | **64** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | 面向 AI 编程与桌面助手的本地优先、可溯源长期记忆系统。 高精度、不乱召回、对小模型友好：摒弃“把大量噪音塞满上下文”的粗暴做法，融合词法、结构化主张、时间窗口与向量多路通道，并支持本地 ONNX 交叉编码重排（hs-rerank-1）。 | 🟢 较易 | ✅ | — | 543 | **58** |
| 🔹 **[shengjidaguai-china/goutoujunshi](https://github.com/shengjidaguai-china/goutoujunshi)** | 多智能体编排；兼容 Codex。 ‡ | 🟢 较易 | — | — | 10.8k 🚀 +16/d | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 609 | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | 桌面、浏览器、网络与长期记忆 — 即使关上笔记本，Agent 也不会停 Twilight AI — 给 Go 用的轻量 AI SDK，风格参考 Vercel AI SDK | 🟡 需配置 | — | — | 2.8k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 659 | **55** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | 设置 API Token（点 Generate 自动生成） | 🔴 较重 | — | — | 1.5k | **54** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang 是一个把复杂工作变成可运行流程的智能工作系统。 会话：可恢复、可分叉、可导出、可检查的 coding 对话与执行记录。 | 🟡 需配置 | — | — | 2.1k | **53** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | 跨 Agent 支持、MCP 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 678 | **53** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code(命令 dao)是终端原生的 AI 编码助手:在你的终端里读代码、写代码、跑命令、修 bug,边流式展示推理与工具调用,边在审批门下安全执行,直到任务做完。 它面向 DeepSeek V4(1M 上下文),中文优先,灵感来自 Claude Code,但走的是另一条路——不靠贵模型堆体验,而是充分发挥 DeepSeek 的高性价比与极低缓存定价:通过工程化的字节稳定前缀,让跨会话记… | 🟢 较易 | — | — | 654 | **53** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 441 | **53** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 423 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | 模型与供应商路由。 ‡ | 🟡 需配置 | — | — | 17.5k | **52** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 609 | **52** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 476 | **47** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code（DAC） 将桌面编程工作区和终端智能体连接到同一个执行内核。 面对跨文件、多轮对话、多种工具和多人讨论的工作，你可以保留项目上下文、维护可编辑的计划、委派独立子任务、查看执行过程，并让最终回答回到发起工作的对话中。 | 🟢 较易 | — | — | 394 | **47** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | API 网关与中转、手机端访问、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 447 | **43** |

**也能做这件事：** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[golutra/golutra](https://github.com/golutra/golutra)、[solo-agent/solo](https://github.com/solo-agent/solo)

## 网关与共享

*API 网关与中转*

客户端与上游协议不一致，或需要隐藏密钥、统一出口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | 跨 Agent 支持、图形界面与桌面端、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 94.3k 🚀 +151/d | **93** |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 技能与插件、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 17k 🚀 +207/d | **92** |
| 🏆 **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | 跨 Agent 支持、图形界面与桌面端、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 88.8k 🚀 +159/d | **90** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ ECC 2.0 alpha 已进入仓库 —— ecc2/ 下的 Rust 控制层现已可在本地构建，并提供 dashboard、start、sessions、status、stop、resume 与 daemon 命令。 | 🟡 需配置 | — | — | 323.5k 🚀 +437/d | **89** |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Agent 运行时、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 112.4k 🚀 +78/d | **87** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | 跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 28.3k 🚀 +1987/d | **86** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | 模型与供应商路由、可自托管、技能与插件；兼容 Cursor。 ‡ | 🔴 较重 | — | — | 42.9k 🚀 +986/d | **85** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 15k 🚀 +108/d | **84** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | 可自托管、记忆与上下文、模型与供应商路由。 ‡ | 🟢 较易 | — | — | 2.9k 🚀 +85/d | **78** |
| ✅ **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 图形界面与桌面端、技能与插件；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 4.7k 🚀 +74/d | **74** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi † | 🟢 开箱即用 | ✅ | ✅ | 25.1k 🚀 +7/d | **66** |
| 🔹 **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | 跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.7k | **61** |
| 🔹 **[miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web)** | 在 Codex 原生模型选择器中使用账户可用的 ChatGPT 网页版模型，包括 Pro。 消息通过已登录的 ChatGPT 网页会话发送，并受该账户适用的使用限制约束。 | 🟢 较易 | — | — | 16.2k 🚀 +8/d | **60** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | 可自托管、图形界面与桌面端、Agent 运行时；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 1k | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | 通知提醒、并行执行、额度与用量管理。 ‡ | 🟡 需配置 | — | — | 9.3k | **58** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 跨 Agent 支持、可自托管、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 374 🚀 +6/d | **53** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | Agent 运行时、模型与供应商路由。 ‡ | 🟢 开箱即用 | ✅ | — | 366 | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | 自动故障转移、多智能体编排、通知提醒；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 503 | **52** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Agent 运行时、跨 Agent 支持、安全与隔离；兼容 Claude Code、Codex、Cursor。 ‡ | 🔴 较重 | — | — | 626 | **48** |
| 👀 **[IBM/mcp](https://github.com/IBM/mcp)** | Agent 运行时、多智能体编排。 ‡ | 🟡 需配置 | — | — | 423 | **42** |

**也能做这件事：** [yetone/magpie](https://github.com/yetone/magpie)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)、[topoteretes/cognee](https://github.com/topoteretes/cognee)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)、[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)、[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)、[wwwzhouhui/skills_collection](https://github.com/wwwzhouhui/skills_collection)

## 移动端

*语音输入*

在手机上敲长提示词很痛苦。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 176k 🚀 +355/d | **96** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | 跨 Agent 支持、工作区隔离、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 186k 🚀 +2080/d | **92** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 跨 Agent 支持、多智能体编排、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 122.2k 🚀 +210/d | **89** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | 图形界面与桌面端、记忆与上下文、API 网关与中转；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 18.1k 🚀 +117/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | 图形界面与桌面端、会话持久化、工作区隔离；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 17.2k (+138/d) | **86** |
| 🏆 **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | 技能与插件、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 38.1k (+92/d) | **86** |
| ✅ **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 在你自己的机器上并行运行 agents。无论在手机上还是桌前，都能推进交付。 跨设备： 支持 iOS、Android、桌面端、Web 和 CLI。 | 🟢 较易 | — | ✅ | 28.1k 🚀 +60/d | **75** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | 安全与隔离、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 4.7k 🚀 +41/d | **68** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | 跨 Agent 支持、计费与计量、MCP 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 11.5k 🚀 +35/d | **67** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | MCP 支持、技能与插件、多账号切换；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 35k 🚀 +12/d | **66** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 5.7k 🚀 +11/d | **64** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | 图形界面与桌面端、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.7k 🚀 +7/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | 图形界面与桌面端、安全与隔离、MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | ✅ | 15.8k 🚀 +9/d | **63** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | 多智能体编排、通知提醒、Agent 运行时；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3.5k 🚀 +15/d | **63** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | 跨 Agent 支持、图形界面与桌面端、多智能体编排；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | ✅ | ✅ | 25.1k 🚀 +8/d | **62** |
| 🔹 **[leepokai/Codync](https://github.com/leepokai/Codync)** | 图形界面与桌面端、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 2.7k 🚀 +5/d | **61** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | 跨 Agent 支持、图形界面与桌面端、工作区隔离；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 1.4k | **60** |
| 🔹 **[makecindy/cindy](https://github.com/makecindy/cindy)** | Cindy 是一个免费、开源（Apache-2.0）的 AI Agent，电脑和手机都能用。 活干到一半，从 Claude Code 换到 Codex 或 Pi 接着干。 | 🔴 较重 | — | — | 11.2k 🚀 +11/d | **59** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | 开源。赋予 Agent 像你一样调度 Agent 的能力——读懂每个 Agent 的实时上下文，把任务交给最熟悉这项工作的那一个。 | 🟡 需配置 | — | — | 2.4k (+9/d) | **57** |
| 🔹 **[yetone/cumora](https://github.com/yetone/cumora)** | 跨 Agent 支持、图形界面与桌面端、API 网关与中转；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 4.3k 🚀 +9/d | **56** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Pi-Remote 通过 pi 官方扩展 API 接入正在运行的本机会话，不修改 pi 源码，也不接管本机终端。 会话始终由你电脑（Windows / macOS / Linux）上的 pi 进程持有；你可以随时通过浏览器、Android App 或 iPhone App 实时查看输出、点击浏览模型引用的本地文件、回答模型提问、切换模型、执行命令以及管理多台设备上的会话。 | 🟢 开箱即用 | — | — | 341 | **54** |
| 🔹 **[JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)** | MCP 支持、技能与插件、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 308 | **54** |
| 🔹 **[golutra/golutra](https://github.com/golutra/golutra)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 3.9k | **53** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | 多智能体编排、Agent 运行时、MCP 支持；兼容 Codex。 ‡ | 🟢 较易 | ✅ | — | 3.5k | **51** |
| 🔹 **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | 跨 Agent 支持、自动故障转移、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 2.3k | **51** |
| 🔹 **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | 跨 Agent 支持、Agent 运行时、通知提醒；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 562 | **50** |
| 🔹 **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | 通知提醒、MCP 支持、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 1.4k | **47** |

**也能做这件事：** [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)、[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)、[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

## 计费

*额度与用量管理*

看不到剩余额度，任务做到一半就被限流。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | Claude Code 用你的 ChatGPT Pro，Codex 用你的 Claude Max，Claude Desktop 用你的 GLM Coding Plan。 | 🟢 开箱即用 | — | ✅ | 49.1k 🚀 +242/d | **92** |
| ✅ **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | API 网关与中转、图形界面与桌面端、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 21.7k 🚀 +63/d | **76** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | 安全与隔离、MCP 支持、多智能体编排；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 5k 🚀 +6/d | **65** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | 编程永不停歇。使用 RTK + 自动切换到免费/低价 AI 模型，节省 20-40% 的 tokens。 kr/claude-sonnet-4.5 (通过 Kiro 免费使用 Claude 4.5，约 50 积分/月) | 🔴 较重 | — | — | 33.5k 🚀 +18/d | **64** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | MCP 支持、跨 Agent 支持、手机端访问；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 6.2k 🚀 +40/d | **61** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | 独立账号平台与中转站：OpenRouter、Kimi 开放平台（国内/国际版）、AnyRouter、AgentRouter、AIHubMix、老张 API、Dahl、FoxCode、肖恩 AI、Cubence、RightCode、Grsai、FreeModel、SharedChat、WONG公益站、Krill AI、EMRank、RelayFor、Daya API、PM-AP… 账号站点兼容架构… | 🟡 需配置 | — | ✅ | 5.1k | **60** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 🌐 English · 简体中文 · 繁體中文 · 日本語 · 한국어 ⚡ 直接上手：Base URL、每个提供商的可运行代码，以及 Claude Code、Codex、Cursor、OpenCode 的配置 | 🟢 较易 | — | — | 1.3k 🚀 +8/d | **60** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 通知提醒、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.3k 🚀 +11/d | **57** |
| 🔹 **[wwwzhouhui/skills_collection](https://github.com/wwwzhouhui/skills_collection)** | MCP 支持、技能与插件、API 网关与中转；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟡 需配置 | — | — | 303 | **56** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做 规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT，Codex 只负责 执行。 | 🔴 较重 | — | — | 7.8k | **55** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | 图形界面与桌面端；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 2.9k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | 中转站的中转站 — 将分散的 AI 中转站聚合为一个统一网关 Sub2API 支持 GET-only 签到预设检测，也可手动选择预设。 | 🔴 较重 | — | — | 3.4k | **54** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 366 | **53** |
| 🔹 **[Makson179/Bello](https://github.com/Makson179/Bello)** | 多智能体编排、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 451 | **52** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | MCP 支持、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟢 较易 | — | — | 351 | **52** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis 是一款免费、基于 MIT 协议的开源 macOS 菜单栏软件，直接读取电脑上 AI 编程工具已有的会话日志，实时显示 token 用量、花费与订阅额度。 它支持超过 25 款工具——包括 Claude Code、Codex、Cursor、OpenCode、Gemini CLI、Copilot、Kiro 与 Antigravity——完全在本地设备完成解析，无 Dock 图标、不收集… | 🟢 较易 | — | ✅ | 531 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 跨 Agent 支持、API 网关与中转、多智能体编排；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 324 | **51** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | API 网关与中转、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 547 | **50** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 通知提醒、可自托管、API 网关与中转；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 461 | **49** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 自动故障转移、图形界面与桌面端、安全与隔离；兼容 Codex。 ‡ | 🔴 较重 | — | — | 980 | **45** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)、[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)、[hoodini/ai-agents-skills](https://github.com/hoodini/ai-agents-skills)

## 并行

*工作区隔离*

并行 Agent 会互相覆盖文件，除非各自有独立工作副本。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 34.9k 🚀 +15/d | **66** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 13k 🚀 +5/d | **65** |
| ✅ **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | 跨 Agent 支持、记忆与上下文、多智能体编排；兼容 Claude Code、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 5k | **63** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 多智能体编排、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 687 🚀 +8/d | **61** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.4k | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | 版本号形式：4. . （HeadVer）；同一周的发行版从 .0 开始编号 GitHub 只用于发布。 拉取请求和 CI 只为发布而存在：一个发布分支 release/v{head}.{yearweek}.{n}，一次在 Linux、macOS 和 Windows 上测试并构建的 CI 运行，以及一个指向 main 的发布拉取请求。 | 🟢 开箱即用 | ✅ | — | 1.3k | **59** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 多智能体编排、技能与插件、MCP 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | — | — | 1.8k | **57** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | 多智能体编排、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 731 | **56** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | MCP 支持、多智能体编排、Agent 运行时；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 517 | **55** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | MCP 支持、多智能体编排、模型与供应商路由；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 488 | **55** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | 两个 AI Agent 做同一个任务：一个写代码，另一个审查。 自带端点 — 导入其他 Agent 的配置（opencode、codex、claude、kimi、pi、omp、gemini、killi）、手动添加密钥，或用 ChatGPT、Command Code、OpenCode Go、Muse Code 订阅登录 | 🟢 较易 | — | ✅ | 380 | **55** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | 跨 Agent 支持、图形界面与桌面端、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 338 | **55** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | 跨 Agent 支持、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 943 | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | 多智能体编排、记忆与上下文、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 2.2k | **53** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 747 | **52** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 跨 Agent 支持、通知提醒、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 8.5k | **50** |
| 🔹 **[AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops)** | 多智能体编排、可自托管。 ‡ | 🟢 较易 | ✅ | — | 6k | **50** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 974 | **47** |

**也能做这件事：** [stablyai/orca](https://github.com/stablyai/orca)、[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[leepokai/Codync](https://github.com/leepokai/Codync)、[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)、[makecindy/cindy](https://github.com/makecindy/cindy)、[Tencent/LoopForge](https://github.com/Tencent/LoopForge)、[flyhero/antumi](https://github.com/flyhero/antumi)、[JSONbored/awesome-claude](https://github.com/JSONbored/awesome-claude)

## 计费

*计费与计量*

多人共用容量时，必须精确计量并结算。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 82.3k 🚀 +159/d | **92** |
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 11.9k (+89/d) | **82** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Agent 运行时、技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | — | 12.9k 🚀 +128/d | **81** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | MCP 支持、Agent 运行时。 ‡ | 🟡 需配置 | — | — | 7.6k 🚀 +71/d | **72** |
| ✅ **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | 自动实机预告片 (openmotion_game_trailer) —— 自动录制 3 段 5 秒 1280×720（竖屏游戏 720×1280）实机片段，合成约 19 秒带封面与「立即游玩」尾板的可编辑视频工程并渲染为 MP4，直接用于社媒宣发。 💰 做出你的第一款 10 万美金游戏：制作 → 验证 → 上架变现。 | 🟢 较易 | — | — | 7k 🚀 +57/d | **72** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | 多账号管理 - 支持多种上游账号类型（OAuth、API Key） 内置支付系统 - 支持 EasyPay 易支付、支付宝官方、微信官方、Stripe，用户自助充值，无需独立部署支付服务（配置指南） | 🟡 需配置 | — | — | 47.5k 🚀 +47/d | **70** |
| 🔹 **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | LoopForge 是一个可自主部署的团队工作台，让你和编程 Agent 一起交付软件。 在对话里把需求告诉 Main Bot：它会按需打开 Docker 沙箱、检出项目仓库、把任务分派给项目角色，最后提交 PR。 | 🟡 需配置 | — | — | 6.7k 🚀 +6/d | **59** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Agent 运行时、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 965 | **56** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 通知提醒、API 网关与中转、跨 Agent 支持；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 773 🚀 +12/d | **56** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | MCP 支持；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 474 | **50** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | MCP 支持、跨 Agent 支持、工作区隔离；兼容 Claude Code、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 425 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | 模型与供应商路由、MCP 支持。 ‡ | 🔴 较重 | — | — | 12.5k 🚀 +7/d | **49** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 记忆与上下文；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 903 | **49** |
| 🔹 **[withkynam/vibecode-pro-max-kit](https://github.com/withkynam/vibecode-pro-max-kit)** | 跨 Agent 支持、多智能体编排、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 1.2k | **48** |

**也能做这件事：** [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)、[decolua/9router](https://github.com/decolua/9router)、[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)、[makecindy/cindy](https://github.com/makecindy/cindy)

## 桌面端

*图形界面与桌面端*

纯终端工具把不熟悉命令行的人挡在门外。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | 多智能体编排；兼容 OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 233.4k 🚀 +170/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | 一个把决定权交给模型的智能体运行框架（agent harness）。 没有遥测。 | 🟢 较易 | — | ✅ | 12.3k 🚀 +373/d | **86** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | 跨 Agent 支持、MCP 支持、可自托管；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 4k 🚀 +286/d | **85** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | 99 种影片风格，交给你的编程 agent。挑一个风格，带上你的故事，agent 用代码把整支片做出来。 | 🟡 需配置 | — | ✅ | 30k 🚀 +326/d | **84** |
| 🏆 **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 跨 Agent 支持、多智能体编排、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 7k 🚀 +93/d | **80** |
| 🏆 **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MCP 支持、跨 Agent 支持、可自托管；兼容 Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | ✅ | 4.5k 🚀 +128/d | **80** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | 跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.3k 🚀 +66/d | **73** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | 免费、开源的一站式平台，统一管理你所有的 AI 编程 Agent —— 覆盖桌面、CLI、Web 三端。 Agent-first CLI —— 发现专为 Agent 打造的 CLI 工具，这是 Agent 扩展生态的新兴方向。 | 🟢 开箱即用 | — | — | 522 | **56** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 848 | **54** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | MCP 支持、技能与插件。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 444 | **52** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | 接入新的语音厂商：openai、grok、qwen 和 gateway 共用一个 Realtime 客户端，区别只在 profile，所以协议兼容 OpenAI Realtime 的新厂商加一个 profile 就行。 编写对话流程：流程是 JSON 文件，加载时会校验。 | 🟡 需配置 | — | — | 979 | **51** |
| 👀 **[Arvincreator/project-golem](https://github.com/Arvincreator/project-golem)** | MCP 支持、多智能体编排、技能与插件。 ‡ | 🟡 需配置 | — | — | 643 | **38** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[openai/codex](https://github.com/openai/codex)、[nexu-io/open-design](https://github.com/nexu-io/open-design)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)、[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)

## 通知

*通知提醒*

长任务完成或卡住了，却没人知道。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Codex、Gemini CLI、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 32.4k 🚀 +107/d | **86** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | Agent 运行时、MCP 支持；兼容 Codex。 ‡ | 🟢 较易 | — | — | 16.9k 🚀 +155/d | **82** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Agent 运行时、多智能体编排、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 27.3k 🚀 +100/d | **81** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 9.3k 🚀 +87/d | **76** |
| ✅ **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | MCP 支持、技能与插件、Agent 运行时；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 7.3k 🚀 +67/d | **69** |
| ✅ **[nocodb/nocodb](https://github.com/nocodb/nocodb)** | MCP 支持、手机端访问、可自托管；兼容 Cursor。 ‡ | 🟢 较易 | — | — | 65.7k (+20/d) | **65** |
| 🔹 **[yc-software/qm](https://github.com/yc-software/qm)** | 跨 Agent 支持、可自托管、Agent 运行时；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 16.6k 🚀 +9/d | **60** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 1.3k | **55** |
| 🔹 **[robzilla1738/harness-terminal](https://github.com/robzilla1738/harness-terminal)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 310 | **49** |

**也能做这件事：** [stablyai/orca](https://github.com/stablyai/orca)、[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)、[paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)、[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)、[slopus/happy](https://github.com/slopus/happy)、[leepokai/Codync](https://github.com/leepokai/Codync)、[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)

## 供应商

*自动故障转移*

某个账号或供应商不可用时，任务应自动切到下一个而不是中断。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | MCP 支持、图形界面与桌面端、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 161.6k 🚀 +201/d | **94** |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Codex、Cursor。 ‡ | 🟢 开箱即用 | — | ✅ | 138.7k 🚀 +138/d | **89** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | 一个 agent skill，能找到照片的拍摄地点——并展示它的推理过程。 街景核验：match.py 整图排序不理想（盛花期，照片在人行道上拍而街景车走在路中间），于是用 --query-box 0,900,1440,1600 只比树所在的区域，再取 2009 / 2024 两期街景核对石墙、台阶、路灯杆这些不变的地物。 | 🟢 开箱即用 | — | — | 8.6k 🚀 +34/d | **70** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 2.2k | **60** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Node 22+ LTS（用于钩子脚本 — 通常与 Claude Code / Codex / Gemini CLI 一起已安装） /om-review-brief 通过汇总所有内容生成完整的评估简报：成就记录、决策、事件、能力证据和 1:1 反馈 | 🟡 需配置 | — | — | 5.6k | **55** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | 图形界面与桌面端、记忆与上下文、技能与插件；兼容 Claude Code、OpenCode、Copilot。 ‡ | 🔴 较重 | — | — | 1.9k | **55** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | 跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 4.7k 🚀 +18/d | **54** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 跨 Agent 支持、API 网关与中转、图形界面与桌面端；兼容 Claude Code、Gemini CLI、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 567 | **49** |
| 🔹 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | 技能与插件；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 8.1k | **48** |

**也能做这件事：** [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)、[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)、[wwwzhouhui/skills_collection](https://github.com/wwwzhouhui/skills_collection)、[routatic/proxy](https://github.com/routatic/proxy)、[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)、[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)

## 安全

*安全与隔离*

Agent 会执行任意代码并持有凭据，必须控制影响范围。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | 跨 Agent 支持、记忆与上下文；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 3k | **52** |
| 🔹 **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Codex、Gemini CLI、Cursor。 ‡ | 🔴 较重 | — | — | 631 | **51** |
| 🔹 **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | 跨 Agent 支持、技能与插件、工作区隔离；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 548 | **50** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | MCP 支持、图形界面与桌面端、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 509 | **47** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | 在 Slack thread 里发起任务，在你自己的机器/环境里执行，过程可见、权限可控、结果可审计。 | 🟡 需配置 | — | — | 450 | **41** |

**也能做这件事：** [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)、[nocodb/nocodb](https://github.com/nocodb/nocodb)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[yc-software/qm](https://github.com/yc-software/qm)、[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)、[yetone/cumora](https://github.com/yetone/cumora)

## 供应商

*多供应商聚合*

订阅和 API Key 散落各处，希望统一到一个入口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | 跨 Agent 支持、可自托管、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 4.7k | **56** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | 图形界面与桌面端、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、OpenCode。 ‡ | 🟢 较易 | — | — | 984 | **55** |
| 🔹 **[erickochen/purple](https://github.com/erickochen/purple)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Cursor。 ‡ | 🟢 较易 | — | ✅ | 817 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | 通过频道、讨论串、任务看板和频道团队协调多个智能体。 Server（:8080）- Go API、WebSocket hub、认证和 PostgreSQL 持久化。 | 🟡 需配置 | — | — | 598 | **40** |

**也能做这件事：** [farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)、[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)

---

## ⚔️ 挑战者

挑战者已经覆盖了在位者的部分场景，且增长很快，但**尚未达到淘汰门槛**——要么能力覆盖不全，要么热度差距仍然很大。这些组合最值得关注，下一次真正的淘汰最可能从它们之中产生。

| 在位者 | 挑战者 | 覆盖度 | 热度差距 |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | star 数为 0.30 倍（49,116 vs 161,553） |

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
| **[AVIDS2/memorix](https://github.com/avids2/memorix)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.40x the stars (67,648 vs 989) | 🤖 自动（high） |
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 67.29x the stars (21,668 vs 322) | 🤖 自动（high） |
| **[AndrewDryga/emisar](https://github.com/andrewdryga/emisar)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 59.89x the stars (28,150 vs 470) | 🤖 自动（high） |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 8.03x the stars (21,668 vs 2,697) | 🤖 自动（high） |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 303.67x the stars (161,553 vs 532) | 🤖 自动（high） |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 91.29x the stars (34,874 vs 382) | 🤖 自动（high） |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 255.93x the stars (112,352 vs 439) | 🤖 自动（high） |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 50.79x the stars (49,116 vs 967) | 🤖 自动（high） |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 12.94x the stars (30,945 vs 2,392) | 🤖 自动（high） |
| **[Pimzino/spec-workflow-mcp](https://github.com/pimzino/spec-workflow-mcp)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 75.18x the stars (323,483 vs 4,303) | 🤖 自动（high） |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.33x the stars (67,648 vs 3,327) | 🤖 自动（high） |
| **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | **[milind-soni/OpenMausBot](https://github.com/milind-soni/openmausbot)** | 90.12x the stars (32,443 vs 360) | 🤖 自动（high） |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 99.07x the stars (34,874 vs 352) | 🤖 自动（high） |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.89x the stars (28,150 vs 5,760) | 🤖 自动（high） |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 122.33x the stars (67,648 vs 553) | 🤖 自动（high） |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 210.47x the stars (94,291 vs 448) | 🤖 自动（high） |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 250.18x the stars (323,483 vs 1,293) | 🤖 自动（high） |
| **[google/artemis](https://github.com/google/artemis)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 4.94x the stars (94,291 vs 19,093) | 🤖 自动（high） |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 31.32x the stars (30,945 vs 988) | 🤖 自动（high） |
| **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 19.47x the stars (30,945 vs 1,589) | 🤖 自动（high） |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 53.93x the stars (28,150 vs 522) | 🤖 自动（high） |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 62.77x the stars (30,945 vs 493) | 🤖 自动（high） |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 3.30x the stars (1,071 vs 325) | 🤖 自动（high） |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 191.73x the stars (112,352 vs 586) | 🤖 自动（high） |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 15.45x the stars (161,553 vs 10,459) | 🤖 自动（high） |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | 37.64x the stars (14,979 vs 398) | 🤖 自动（high） |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/soduwork)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 3.65x the stars (38,128 vs 10,437) | 🤖 自动（high） |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 21.36x the stars (34,874 vs 1,633) | 🤖 自动（high） |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 30.80x the stars (38,128 vs 1,238) | 🤖 自动（high） |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 39.72x the stars (30,945 vs 779) | 🤖 自动（high） |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 37.29x the stars (21,668 vs 581) | 🤖 自动（high） |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 34.58x the stars (30,945 vs 895) | 🤖 自动（high） |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 413.13x the stars (323,483 vs 783) | 🤖 自动（high） |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 56.53x the stars (28,150 vs 498) | 🤖 自动（high） |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 30.72x the stars (94,291 vs 3,069) | 🤖 自动（high） |
| **[vaibhav-space/my-ai-coding-workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** | **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | 10.55x the stars (3,810 vs 361) | 🤖 自动（high） |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 60.09x the stars (30,945 vs 515) | 🤖 自动（high） |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | **[milind-soni/OpenMausBot](https://github.com/milind-soni/openmausbot)** | 23.22x the stars (32,443 vs 1,397) | 🤖 自动（high） |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/amap-ml/longhorizon-harness)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 48.88x the stars (94,291 vs 1,929) | 🤖 自动（medium） |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.11x the stars (67,648 vs 3,060) | 🤖 自动（medium） |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 2.85x the stars (1,071 vs 376) | 🤖 自动（high） |
| **[Autoloops/greplica](https://github.com/autoloops/greplica)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 69.85x the stars (30,945 vs 443) | 🤖 自动（medium） |
| **[oracle/mcp](https://github.com/oracle/mcp)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 191.26x the stars (94,291 vs 493) | 🤖 自动（medium） |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 55.86x the stars (30,945 vs 554) | 🤖 自动（medium） |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/googlecloudplatform/knowledge-compiler)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 302.21x the stars (94,291 vs 312) | 🤖 自动（medium） |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 20.45x the stars (323,483 vs 15,820) | 🤖 自动（high） |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/ryze-ai-adgent/open-seo-mcp-claude-skills)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 27.00x the stars (323,483 vs 11,980) | 🤖 自动（medium） |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 6.16x the stars (38,128 vs 6,194) | 🤖 自动（medium） |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/decompile)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 142.87x the stars (94,291 vs 660) | 🤖 自动（medium） |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 19.95x the stars (8,580 vs 430) | 🤖 自动（medium） |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 673.92x the stars (323,483 vs 480) | 🤖 自动（medium） |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 92.10x the stars (30,945 vs 336) | 🤖 自动（medium） |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 108.51x the stars (122,185 vs 1,126) | 🤖 自动（medium） |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | 16.72x the stars (14,979 vs 896) | 🤖 自动（medium） |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 47.25x the stars (34,874 vs 738) | 🤖 自动（high） |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.69x the stars (33,473 vs 7,132) | 🤖 自动（medium） |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 2.26x the stars (731 vs 324) | 🤖 自动（high） |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.91x the stars (21,668 vs 7,438) | 🤖 自动（medium） |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 2.44x the stars (94,291 vs 38,657) | 🤖 自动（medium） |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 63.28x the stars (30,945 vs 489) | 🤖 自动（medium） |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 1.84x the stars (687 vs 374) | 🤖 自动（high） |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.82x the stars (1,071 vs 588) | 🤖 自动（high） |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.13x the stars (1,133 vs 533) | 🤖 自动（medium） |
| **[QuantumNous/new-api](https://github.com/quantumnous/new-api)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 1.76x the stars (94,291 vs 53,560) | 🤖 自动（high） |
| **[DeusData/codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 1.35x the stars (67,648 vs 50,048) | 🤖 自动（medium） |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.41x the stars (1,071 vs 760) | 🤖 自动（medium） |
| **[AhmadHassan-BTed/Jantt](https://github.com/ahmadhassan-bted/jantt)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 6.12x the stars (38,128 vs 6,227) | 🤖 自动（medium） |
| **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 3.61x the stars (30,945 vs 8,580) | 🤖 自动（medium） |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/game-dev-agentic-skills)** | 1.44x the stars (1,071 vs 742) | 🤖 自动（medium） |
| **[LeoYeAI/talewell](https://github.com/leoyeai/talewell)** | **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | 1.19x the stars (654 vs 548) | 🤖 自动（medium） |

### 已淘汰工具

| 工具 | 分类 | Star | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | gateways-sharing | 53.6k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | sessions-memory | 50k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (9/9)。 |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | gateways-sharing | 38.7k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (9/9)。 |
| **[google/artemis](https://github.com/google/artemis)** | gateways-sharing | 19.1k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways-sharing | 15.8k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | gateways-sharing | 12k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | providers-2 | 10.5k | 🔻 已被取代 | 已被 farion1231/cc-switch 取代：covers 100% of capabilities (7/7)。 |
| **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | mobile | 10.4k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (11/11)。 |
| **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | sessions-memory | 8.6k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.4k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.1k | 🔻 已被取代 | 已被 decolua/9router 取代：covers 100% of capabilities (4/4)。 |
| **[AhmadHassan-BTed/Jantt](https://github.com/AhmadHassan-BTed/Jantt)** | mobile | 6.2k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (6/6)。 |
| **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | mobile | 6.2k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (5/5)。 |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.8k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (9/9)。 |
| **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | gateways-sharing | 4.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | sessions-memory | 3.3k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (9/9)。 |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | gateways-sharing | 3.1k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | sessions-memory | 3.1k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (7/7)。 |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | sessions-memory | 2.4k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (7/7)。 |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | gateways-sharing | 1.9k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (8/8)。 |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | parallelism | 1.6k | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | sessions-memory | 1.6k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (9/9)。 |
| **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | notifications | 1.4k | 🔻 已被取代 | 已被 milind-soni/OpenMausBot 取代：covers 100% of capabilities (4/4)。 |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | gateways-sharing | 1.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.2k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (7/7)。 |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 已被取代 | 已被 paperclipai/paperclip 取代：covers 100% of capabilities (7/7)。 |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | sessions-memory | 989 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (8/8)。 |
| **[hex/claude-council](https://github.com/hex/claude-council)** | sessions-memory | 988 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (8/8)。 |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 967 | 🔻 已被取代 | 已被 yetone/magpie 取代：covers 100% of capabilities (4/4)。 |
| **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | gateways-sharing | 896 | 🔻 已被取代 | 已被 genspark-ai/genoffice 取代：covers 100% of capabilities (6/6)。 |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | sessions-memory | 895 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | gateways-sharing | 783 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | sessions-memory | 779 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (6/6)。 |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | desktop-ui | 760 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (5/5)。 |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | desktop-ui | 742 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (5/5)。 |
| **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | parallelism | 738 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | gateways-sharing | 660 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | desktop-ui | 588 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (4/4)。 |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways-sharing | 586 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 581 | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | sessions-memory | 554 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | sessions-memory | 553 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (7/7)。 |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | sessions-memory | 548 | 🔻 已被取代 | 已被 tigicion/dao-code 取代：covers 100% of capabilities (5/5)。 |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | desktop-ui | 533 | 🔻 已被取代 | 已被 data-goblin/power-bi-agentic-development 取代：covers 100% of capabilities (6/6)。 |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | providers-2 | 532 | 🔻 已被取代 | 已被 farion1231/cc-switch 取代：covers 100% of capabilities (5/5)。 |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 522 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | sessions-memory | 515 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (6/6)。 |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 498 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (8/8)。 |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions-memory | 493 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (4/4)。 |
| **[oracle/mcp](https://github.com/oracle/mcp)** | gateways-sharing | 493 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | sessions-memory | 489 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (4/4)。 |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | gateways-sharing | 480 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | mobile | 470 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | gateways-sharing | 448 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (5/5)。 |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | sessions-memory | 443 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways-sharing | 439 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | sessions-memory | 430 | 🔻 已被取代 | 已被 Gentleman-Programming/engram 取代：covers 100% of capabilities (4/4)。 |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | gateways-sharing | 398 | 🔻 已被取代 | 已被 genspark-ai/genoffice 取代：covers 100% of capabilities (6/6)。 |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | parallelism | 382 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | desktop-ui | 376 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (5/5)。 |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | parallelism | 374 | 🔻 已被取代 | 已被 kivio-app/kivio 取代：covers 100% of capabilities (5/5)。 |
| **[vaibhav-space/my-ai-coding-workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** | desktop-ui | 361 | 🔻 已被取代 | 已被 gotalab/cc-sdd 取代：covers 100% of capabilities (4/4)。 |
| **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | notifications | 360 | 🔻 已被取代 | 已被 milind-soni/OpenMausBot 取代：covers 100% of capabilities (4/4)。 |
| **[automagik-si/genie](https://github.com/automagik-si/genie)** | parallelism | 352 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (7/7)。 |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | sessions-memory | 336 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (6/6)。 |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | desktop-ui | 325 | 🔻 已被取代 | 已被 thedivergentai/Game-Dev-Agentic-Skills 取代：covers 100% of capabilities (4/4)。 |
| **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | parallelism | 324 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (7/7)。 |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (4/4)。 |
| **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | gateways-sharing | 312 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (10/10)。 |

---

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)：

1. **推荐工具** —— 在 [`config/seeds.json`](config/seeds.json) 里加上仓库和分类，下次抓取会用同样的门槛评估它。
2. **质疑结论** —— 如果某个工具被误淘汰、或某项能力识别错了，修改 [`config/overrides.json`](config/overrides.json)，或开 issue 并引用该工具页面上的证据句。

<sub>由 `agentindex` 于 2026-12-16 00:25 UTC 生成，所有数字均为自动重建，不手工编辑。</sub>
