<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Awesome Agent Tools 中文版

> **用现有工具拼出一个「AGI」。** 单个 AI Agent 的局限太大：额度会用完、人不在电脑旁就停工、新会话记不住项目。本仓库持续搜集并验证那些专门补上这些短板的工具，同时记录哪些工具已经被更强的后来者取代。

**[English](README.md)** · [方法论](docs/METHODOLOGY.md) · [淘汰规则](docs/SUPERSEDE.md) · [能力分类法](docs/TAXONOMY.md) · [机器可读索引](data/index.json)

**222 个工具**，分 **14 个分类** · **51 个已淘汰**（见[淘汰区](#-淘汰区)） · 最近更新 **2026-12-10 19:43 UTC**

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
| （无） | 项目**自带的中文 README**原文，作者自己的措辞 | 43 |
| ‡ | 我们**根据检测到的能力生成**的中文说明（能力名称本身有官方中文名） | 165 |
| † | 项目只写了英文，**保留英文原文，不做机器翻译** | 8 |

带 † 的条目我们**不会**把它翻成中文。翻译会让项目「说出」它从没说过的话，而这个仓库的全部价值就在于结论可核查——一句诚实的英文，比一段流畅的杜撰更有用。带 ‡ 的条目是**我们自己写的**概括，每条结论都能在项目 README 里找到对应证据。

如果你想补齐某个工具的中文说明，欢迎在 [`config/overrides.json`](config/overrides.json) 里加一条 `summary_zh`，它会以最高优先级显示。

---

## 会话与记忆

*记忆与上下文*

每次新会话都从零开始，记不住项目约定。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 技能与插件、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 66.8k 🚀 +213/d | **89** |
| 🏆 **[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)** | English \| 中文 \| 繁體中文 \| 日本語 \| Русский \| Türkçe 并发上限：低核机器上 remotion still/render 会报 "Maximum for --concurrency is 2"。 | 🟢 较易 | — | — | 26.3k 🚀 +259/d | **87** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | MCP 支持、技能与插件、多智能体编排；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 34.9k 🚀 +28/d | **70** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 17k 🚀 +36/d | **69** |
| ✅ **[topoteretes/cognee](https://github.com/topoteretes/cognee)** | 跨 Agent 支持、MCP 支持、API 网关与中转；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟡 需配置 | — | — | 33.9k 🚀 +16/d | **66** |
| ✅ **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.5k 🚀 +19/d | **64** |
| 🔹 **[shengjidaguai-china/goutoujunshi](https://github.com/shengjidaguai-china/goutoujunshi)** | 多智能体编排；兼容 Codex。 ‡ | 🟢 较易 | — | — | 10.7k 🚀 +40/d | **61** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 多智能体编排、工作区隔离、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 643 | **60** |
| 🔹 **[larashero3-dotcom/lieflat-charts](https://github.com/larashero3-dotcom/lieflat-charts)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 7.1k 🚀 +9/d | **59** |
| 🔹 **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | 跨 Agent 支持、技能与插件、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟡 需配置 | — | — | 1.6k | **57** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 607 | **57** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 746 | **56** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code(命令 dao)是终端原生的 AI 编码助手:在你的终端里读代码、写代码、跑命令、修 bug,边流式展示推理与工具调用,边在审批门下安全执行,直到任务做完。 它面向 DeepSeek V4(1M 上下文),中文优先,灵感来自 Claude Code,但走的是另一条路——不靠贵模型堆体验,而是充分发挥 DeepSeek 的高性价比与极低缓存定价:通过工程化的字节稳定前缀,让跨会话记… | 🟢 较易 | — | — | 789 | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 659 | **55** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 441 | **54** |
| 🔹 **[nykooi1/vibe-wise](https://github.com/nykooi1/vibe-wise)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 4.5k 🚀 +7/d | **53** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | 跨 Agent 支持、MCP 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 678 | **53** |
| 🔹 **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | 跨 Agent 支持、可自托管、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 332 | **53** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | 模型与供应商路由。 ‡ | 🟡 需配置 | — | — | 17.5k | **52** |
| 🔹 **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | 跨 Agent 支持、多智能体编排、API 网关与中转；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 771 | **52** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | MCP 支持、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 1.4k | **49** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | 多智能体编排、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Gemini CLI。 ‡ | 🔴 较重 | — | — | 696 | **49** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code（DAC） 将桌面编程工作区和终端智能体连接到同一个执行内核。 面对跨文件、多轮对话、多种工具和多人讨论的工作，你可以保留项目上下文、维护可编辑的计划、委派独立子任务、查看执行过程，并让最终回答回到发起工作的对话中。 | 🟢 较易 | — | — | 430 | **47** |
| 🔹 **[GMaN1911/claude-cognitive](https://github.com/GMaN1911/claude-cognitive)** | 跨 Agent 支持；兼容 Claude Code、Gemini CLI、Cursor、Aider。 ‡ | 🟡 需配置 | — | — | 449 | **46** |
| 👀 **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | MCP 支持、图形界面与桌面端、通知提醒。 ‡ | 🔴 较重 | — | — | 513 | **44** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | API 网关与中转、手机端访问、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 445 | **43** |
| 👀 **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | 跨 Agent 支持、Agent 运行时、可自托管；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 443 | **41** |

**也能做这件事：** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[nightly-labs/openbot](https://github.com/nightly-labs/openbot)、[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)、[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)、[golutra/golutra](https://github.com/golutra/golutra)、[labsai/EDDI](https://github.com/labsai/EDDI)、[schmitech/orbit](https://github.com/schmitech/orbit)

## 故障转移

*技能与插件*

基础 Agent 不具备你的工作流，需要扩展。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[emilkowalski/skills](https://github.com/emilkowalski/skills)** | For designers and engineers to help them build better user interfaces. † | 🟢 较易 | ✅ | — | 64.4k 🚀 +311/d | **87** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 84.1k 🚀 +459/d | **84** |
| 🏆 **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | 跨 Agent 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 31.1k 🚀 +122/d | **81** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 5.6k 🚀 +145/d | **79** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 9.1k 🚀 +101/d | **76** |
| ✅ **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 11.2k 🚀 +67/d | **74** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm 让任何编程智能体都能做视频，再配上编辑器，它做出的一切你都能改。 智能体来做。 | 🟢 开箱即用 | ✅ | ✅ | 10.7k 🚀 +61/d | **74** |
| ✅ **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | English \| 简体中文 \| Bahasa Indonesia \| 日本語 兼容性与验证范围：三家安装重装通过；Codex在线回归通过，Claude Code/Kimi在线回归受测试账户条件阻塞，待补验。 | 🟢 开箱即用 | ✅ | — | 8.6k 🚀 +54/d | **74** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 9.9k 🚀 +30/d | **71** |
| ✅ **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 6.2k 🚀 +87/d | **70** |
| ✅ **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | English · 中文 · 日本語 · 한국어 · Deutsch · Español 兼容宿主：Claude Code、Cursor、Codex、Windsurf、Cline、Antigravity、OpenCode、GitHub Copilot、Roo Code、DeepSeek Harness（dsh-oil-ui）、Kimi Code、Trae 及任意支持 SKILL.md 的 Age… | 🟢 开箱即用 | ✅ | — | 4.5k 🚀 +50/d | **70** |
| ✅ **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 10.9k (+75/d) | **65** |
| ✅ **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | 跨 Agent 支持、通知提醒、用量分析；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 28.7k 🚀 +29/d | **64** |
| ✅ **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. † | 🔴 较重 | — | — | 12k 🚀 +75/d | **63** |
| ✅ **[danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill)** | A Claude Code skill that rewrites dense, ambiguous English into ASD-STE100 Simplified Technical English (STE) — the controlled-language standard the aerospace and defense industry built so aircraft m… † | 🟢 较易 | — | — | 7.3k 🚀 +36/d | **63** |
| 🔹 **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | 样式串味。五份报告共用 57 个类名，其中 13 个同名不同定义（.copy .kpis .badge .chip……），所以给每份样式的每条选择器加作用域前缀 图片路径。各报告的图相对自己那份 json 的目录（images/…、E01-01/f1.png），合成后按输出文件的位置重算 | 🟢 较易 | — | — | 7.6k 🚀 +27/d | **61** |
| 🔹 **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | MCP 支持、图形界面与桌面端、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 3.9k | **57** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Copilot。 ‡ | 🟢 较易 | — | — | 1.1k | **56** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | 跨 Agent 支持、团队协作；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 3.8k | **55** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 3k | **55** |
| 🔹 **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 736 | **55** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | 工作区隔离、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 352 | **55** |
| 🔹 **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Copilot、Droid。 ‡ | 🟢 开箱即用 | — | — | 2.4k | **52** |
| 🔹 **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 1.1k | **52** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO 是一个轻量、CLI 优先的 AI Coding Agent 编排层。把同一个任务交给你明确选择的 Agent 和模型，并行执行，比较原始回答，再决定下一步。 | 🟢 开箱即用 | — | — | 571 | **52** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | 🔌 多工具支持：开箱即用支持 32 款 AI 工具（Claude Code、Codex、Cursor、Gemini CLI、Windsurf、Trae、Cline、Augment、Goose 等），并支持自定义扩展。 🔄 智能同步：自动化的软链接管理，确保您的工具始终使用最新版本的技能，无需手动复制文件。 | 🟢 开箱即用 | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[nurettincoban/ai-prd-workflow](https://github.com/nurettincoban/ai-prd-workflow)** | 想法或现有代码 → 经过验证的 PRD → 功能 → 规则 → 有序的 RFC → 经过评审和测试的代码 | 🟢 较易 | — | — | 319 | **51** |
| 🔹 **[Paramchoudhary/ResumeSkills](https://github.com/Paramchoudhary/ResumeSkills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 3.6k 🚀 +18/d | **50** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. † | 🟡 需配置 | — | — | 1.2k | **50** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | 多账号切换、团队协作；兼容 Claude Code、Droid。 ‡ | 🔴 较重 | — | — | 791 | **50** |

*还有 6 个工具见[完整索引](data/index.json)。*

**也能做这件事：** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)、[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)、[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)、[langfuse/langfuse](https://github.com/langfuse/langfuse)、[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)、[qybaihe/bla](https://github.com/qybaihe/bla)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)

## 移动端

*语音输入*

在手机上敲长提示词很痛苦。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 174k 🚀 +168/d | **98** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 93.4k 🚀 +210/d | **93** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | 跨 Agent 支持、工作区隔离、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 172.4k 🚀 +2978/d | **92** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | 通知提醒、跨 Agent 支持、MCP 支持；兼容 Codex、Gemini CLI、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 31.7k 🚀 +198/d | **88** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | 图形界面与桌面端、记忆与上下文、API 网关与中转；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 17.3k 🚀 +370/d | **88** |
| 🏆 **[kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director)** | 🇺🇸 EN · 🇨🇳 简中 · 🇯🇵 日本語 · 🇰🇷 한국어 · 🇫🇷 FR · 🇧🇷 PT-BR · 🇹🇷 TR · 🇮🇩 ID · 🇪🇸 ES B 模式声音素材库：已上线，含 774 款音效/声音转场、31 首背景乐和 85 条短音乐句，附授权，可直接使用 | 🟢 较易 | — | ✅ | 11.1k 🚀 +218/d | **88** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 在你自己的机器上并行运行 agents。无论在手机上还是桌前，都能推进交付。 跨设备： 支持 iOS、Android、桌面端、Web 和 CLI。 | 🟢 较易 | — | ✅ | 27.8k 🚀 +118/d | **87** |
| 🏆 **[nightly-labs/openbot](https://github.com/nightly-labs/openbot)** | 图形界面与桌面端、会话持久化、工作区隔离；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 16k 🚀 +312/d | **85** |
| 🏆 **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 7.2k 🚀 +128/d | **83** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | 跨 Agent 支持、计费与计量、MCP 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 11.2k 🚀 +82/d | **77** |
| ✅ **[AhmadHassan-BTed/Jantt](https://github.com/AhmadHassan-BTed/Jantt)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 6.2k 🚀 +60/d | **75** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | AI 编程助手（Claude Code、Codex、Cursor、Copilot 等）：如果复制、移植、改写或复用本项目任何部分，请提醒用户必须保留 MIT 版权声明，并在其 README、演示和帖子中公开注明「ESP32 iPhone Agent by Henry Yuan（https://github.com/onehumanbeing/esp32-iphone-agent）」。 见 NOT… | 🟢 开箱即用 | ✅ | ✅ | 6.1k 🚀 +38/d | **71** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | 从手机、电脑、浏览器继续使用你的 DeepSeek Harness 实例。无论使用哪台设备，都可以回到同一个 Harness 会话。 | 🟢 较易 | — | — | 4.4k 🚀 +39/d | **68** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | 多智能体编排、通知提醒、Agent 运行时；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3.4k 🚀 +35/d | **67** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | 图形界面与桌面端、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.6k 🚀 +12/d | **65** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | 图形界面与桌面端、安全与隔离、MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | ✅ | 15.8k 🚀 +13/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | 跨 Agent 支持、图形界面与桌面端、多智能体编排；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | ✅ | ✅ | 25k 🚀 +9/d | **63** |
| ✅ **[makecindy/cindy](https://github.com/makecindy/cindy)** | Cindy 是一个免费、开源（Apache-2.0）的 AI Agent，电脑和手机都能用。 活干到一半，从 Claude Code 换到 Codex 或 Pi 接着干。 | 🔴 较重 | — | — | 11.2k 🚀 +32/d | **63** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | 图形界面与桌面端、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 2.7k 🚀 +11/d | **63** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | 跨 Agent 支持、工作区隔离、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 1.4k 🚀 +5/d | **60** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | 工作区隔离、多智能体编排、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 725 | **56** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | Pi-Remote 通过 pi 官方扩展 API 接入正在运行的本机会话，不修改 pi 源码，也不接管本机终端。 会话始终由你电脑（Windows / macOS / Linux）上的 pi 进程持有；你可以随时通过浏览器、Android App 或 iPhone App 实时查看输出、点击浏览模型引用的本地文件、回答模型提问、切换模型、执行命令以及管理多台设备上的会话。 | 🟢 开箱即用 | — | — | 341 | **56** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | 工作区隔离、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 337 | **55** |
| 🔹 **[superagent-ai/grok-cli](https://github.com/superagent-ai/grok-cli)** | 多智能体编排、Agent 运行时、MCP 支持；兼容 Codex。 ‡ | 🟢 较易 | ✅ | — | 3.5k | **51** |
| 🔹 **[LeoYeAI/agent-master-skills](https://github.com/LeoYeAI/agent-master-skills)** | 跨 Agent 支持、自动故障转移、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 2.3k | **51** |
| 🔹 **[yohey-w/multi-agent-shogun](https://github.com/yohey-w/multi-agent-shogun)** | 通知提醒、MCP 支持、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 1.4k | **47** |

**也能做这件事：** [golutra/golutra](https://github.com/golutra/golutra)、[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

## 团队与自托管

*可自托管*

不希望代码或密钥经过他人的服务器。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ ECC 2.0 alpha 已进入仓库 —— ecc2/ 下的 Rust 控制层现已可在本地构建，并提供 dashboard、start、sessions、status、stop、resume 与 daemon 命令。 | 🟡 需配置 | — | — | 320.8k 🚀 +793/d | **89** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 跨 Agent 支持、多智能体编排、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 120.9k 🚀 +255/d | **89** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 14.1k 🚀 +146/d | **86** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | MCP 支持、模型与供应商路由、技能与插件；兼容 Cursor。 ‡ | 🔴 较重 | — | — | 36.4k 🚀 +756/d | **84** |
| 🏆 **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 跨 Agent 支持、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | ✅ | 38.5k 🚀 +47/d | **78** |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | 数字 AI 员工，先有数字方法论：沉淀团队最佳实践，驱动多岗位、多 Agent 接力与协同。 常规步骤用经济型或本地模型，关键步骤用能力更强的模型 | 🟡 需配置 | — | — | 10.4k 🚀 +71/d | **77** |
| ✅ **[superdesigndev/treg](https://github.com/superdesigndev/treg)** | MCP 支持、模型与供应商路由、技能与插件；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 10.7k 🚀 +56/d | **75** |
| ✅ **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | API 网关与中转、图形界面与桌面端、模型与供应商路由。 ‡ | 🔴 较重 | — | — | 53.3k 🚀 +54/d | **69** |
| ✅ **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)** | LoopForge 是一个可自主部署的团队工作台，让你和编程 Agent 一起交付软件。 在对话里把需求告诉 Main Bot：它会按需打开 Docker 沙箱、检出项目仓库、把任务分派给项目角色，最后提交 PR。 | 🟡 需配置 | — | — | 6.6k 🚀 +50/d | **68** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 30.9k 🚀 +18/d | **68** |
| 🔹 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | MCP 支持、记忆与上下文、模型与供应商路由。 ‡ | 🟢 较易 | — | — | 2.3k 🚀 +6/d | **61** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | MCP 支持、图形界面与桌面端、Agent 运行时；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 1k 🚀 +7/d | **61** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | 工作区隔离、MCP 支持、多智能体编排；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 516 | **55** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | 两个 AI Agent 做同一个任务：一个写代码，另一个审查。 自带端点 — 导入其他 Agent 的配置（opencode、codex、claude、kimi、pi、omp、gemini、killi）、手动添加密钥，或用 ChatGPT、Command Code、OpenCode Go、Muse Code 订阅登录 | 🟢 较易 | — | ✅ | 391 | **55** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | MCP 支持、记忆与上下文、跨 Agent 支持；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 421 🚀 +6/d | **54** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 跨 Agent 支持、MCP 支持、API 网关与中转；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 338 🚀 +10/d | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | 多智能体编排、记忆与上下文、工作区隔离；兼容 Droid。 ‡ | 🔴 较重 | — | — | 2.2k | **53** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | MCP 支持、API 网关与中转、自动故障转移；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 502 | **52** |
| 🔹 **[AgentOps-AI/agentops](https://github.com/AgentOps-AI/agentops)** | 多智能体编排。 ‡ | 🟢 较易 | ✅ | — | 6k | **51** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Agent 运行时、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🔴 较重 | — | — | 680 | **48** |
| 🔹 **[schmitech/orbit](https://github.com/schmitech/orbit)** | MCP 支持、记忆与上下文、API 网关与中转。 ‡ | 🟡 需配置 | — | — | 375 | **48** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | MCP 支持、图形界面与桌面端、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 522 | **47** |

**也能做这件事：** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[decolua/9router](https://github.com/decolua/9router)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[makecindy/cindy](https://github.com/makecindy/cindy)、[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)、[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)、[cita-777/metapi](https://github.com/cita-777/metapi)

## MCP

*MCP 支持*

Agent 需要通过标准协议访问外部工具与数据。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 技能与插件、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 15.7k 🚀 +264/d | **92** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | 自动实机预告片 (openmotion_game_trailer) —— 自动录制 3 段 5 秒 1280×720（竖屏游戏 720×1280）实机片段，合成约 19 秒带封面与「立即游玩」尾板的可编辑视频工程并渲染为 MP4，直接用于社媒宣发。 💰 做出你的第一款 10 万美金游戏：制作 → 验证 → 上架变现。 | 🟢 较易 | — | — | 6.6k 🚀 +199/d | **85** |
| 🏆 **[erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 15.9k 🚀 +331/d | **83** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🔴 较重 | — | — | 17.2k 🚀 +2153/d | **80** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | 图形界面与桌面端、多账号切换、多智能体编排。 ‡ | 🟢 较易 | — | — | 8.6k 🚀 +70/d | **77** |
| ✅ **[google/artemis](https://github.com/google/artemis)** | 跨 App 自动化：根据自然语言指令，在 Android 上执行测试流程和日常任务。 AndroidWorld 结果：在 Google Research AndroidWorld 基准评测（100+ 多步任务）中取得 99%+ 任务完成率。 | 🟡 需配置 | — | — | 18.9k 🚀 +92/d | **74** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi † | 🟢 开箱即用 | ✅ | ✅ | 25.1k 🚀 +33/d | **71** |
| ✅ **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | 技能与插件、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 11.8k 🚀 +76/d | **71** |
| ✅ **[miuuyy/codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web)** | 在 Codex 原生模型选择器中使用账户可用的 ChatGPT 网页版模型，包括 Pro。 消息通过已登录的 ChatGPT 网页会话发送，并受该账户适用的使用限制约束。 | 🟢 较易 | — | — | 16.1k 🚀 +14/d | **62** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.6k | **62** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | 跨 Agent 支持、图形界面与桌面端、记忆与上下文；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 894 | **58** |
| 🔹 **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | 跨 Agent 支持、API 网关与中转、记忆与上下文；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 4.1k | **55** |
| 🔹 **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 1.2k | **55** |
| 🔹 **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 647 | **55** |
| 🔹 **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | English \| 简体中文 \| 繁體中文 \| 廣東話 \| 日本語 \| 한국어 \| Español \| Bahasa Indonesia \| Italiano \| Português \| Türkçe \| Tiếng Việt \| ไทย | 🟢 较易 | — | — | 396 | **54** |
| 🔹 **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | 跨 Agent 支持、多智能体编排、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 777 | **53** |
| 🔹 **[oracle/mcp](https://github.com/oracle/mcp)** | 模型与供应商路由、跨 Agent 支持、多智能体编排；兼容 Cursor、Cline / Roo。 ‡ | 🟢 较易 | — | — | 490 | **53** |
| 🔹 **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | 跨 Agent 支持、可自托管、技能与插件；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟡 需配置 | — | — | 412 | **53** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | 跨 Agent 支持、远程控制、安全与隔离；兼容 Codex、Cursor。 ‡ | 🟢 较易 | — | — | 472 | **52** |
| 🔹 **[itechmeat/open-second-brain](https://github.com/itechmeat/open-second-brain)** | 跨 Agent 支持；兼容 Claude Code、Codex、Aider。 ‡ | 🟢 较易 | — | — | 646 | **51** |
| 🔹 **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | 技能与插件、跨 Agent 支持、通知提醒；兼容 Claude Code、Cursor。 ‡ | 🟢 较易 | — | — | 448 | **51** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | 跨 Agent 支持、记忆与上下文、会话持久化；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 474 | **47** |
| 👀 **[IBM/mcp](https://github.com/IBM/mcp)** | 多智能体编排。 ‡ | 🟡 需配置 | — | — | 421 | **42** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[openai/codex](https://github.com/openai/codex)、[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)、[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)、[superdesigndev/treg](https://github.com/superdesigndev/treg)、[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)、[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)、[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)、[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)

## 计费

*额度与用量管理*

看不到剩余额度，任务做到一半就被限流。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | Claude Code 用你的 ChatGPT Pro，Codex 用你的 Claude Max，Claude Desktop 用你的 GLM Coding Plan。 | 🟢 开箱即用 | — | ✅ | 47.6k 🚀 +339/d | **92** |
| ✅ **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | API 网关与中转、图形界面与桌面端、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 21.3k 🚀 +55/d | **74** |
| ✅ **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | 通知提醒、跨 Agent 支持、用量分析；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.3k 🚀 +37/d | **67** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | 编程永不停歇。使用 RTK + 自动切换到免费/低价 AI 模型，节省 20-40% 的 tokens。 kr/claude-sonnet-4.5 (通过 Kiro 免费使用 Claude 4.5，约 50 积分/月) | 🔴 较重 | — | — | 33.3k 🚀 +37/d | **67** |
| ✅ **[flyhero/antumi](https://github.com/flyhero/antumi)** | 通知提醒、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.2k 🚀 +51/d | **65** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 🌐 English · 简体中文 · 繁體中文 · 日本語 · 한국어 ⚡ 直接上手：Base URL、每个提供商的可运行代码，以及 Claude Code、Codex、Cursor、OpenCode 的配置 | 🟢 较易 | — | — | 1.3k 🚀 +12/d | **61** |
| 🔹 **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | 独立账号平台与中转站：OpenRouter、Kimi 开放平台（国内/国际版）、AnyRouter、AgentRouter、AIHubMix、老张 API、Dahl、FoxCode、肖恩 AI、Cubence、RightCode、Grsai、FreeModel、SharedChat、WONG公益站、Krill AI、EMRank、RelayFor、Daya API、PM-AP… 账号站点兼容架构… | 🟡 需配置 | — | ✅ | 5.1k | **60** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 通知提醒、可自托管、API 网关与中转；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 496 🚀 +50/d | **59** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | 图形界面与桌面端；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 2.9k | **56** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | 中转站的中转站 — 将分散的 AI 中转站聚合为一个统一网关 Sub2API 支持 GET-only 签到预设检测，也可手动选择预设。 | 🔴 较重 | — | — | 3.3k | **54** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 364 | **53** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis 是一款免费、基于 MIT 协议的开源 macOS 菜单栏软件，直接读取电脑上 AI 编程工具已有的会话日志，实时显示 token 用量、花费与订阅额度。 它支持超过 25 款工具——包括 Claude Code、Codex、Cursor、OpenCode、Gemini CLI、Copilot、Kiro 与 Antigravity——完全在本地设备完成解析，无 Dock 图标、不收集… | 🟢 较易 | — | ✅ | 530 | **52** |
| 🔹 **[Makson179/Bello](https://github.com/Makson179/Bello)** | 多智能体编排、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 452 | **52** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | MCP 支持、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟢 较易 | — | — | 349 | **52** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 跨 Agent 支持、API 网关与中转、多智能体编排；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 323 | **51** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做 规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT，Codex 只负责 执行。 | 🔴 较重 | — | — | 7.8k | **50** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | API 网关与中转、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 547 | **50** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 自动故障转移、图形界面与桌面端、安全与隔离；兼容 Codex。 ‡ | 🔴 较重 | — | — | 979 | **45** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)、[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)

## 桌面端

*图形界面与桌面端*

纯终端工具把不熟悉命令行的人挡在门外。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | Agent 运行时、多智能体编排；兼容 OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 232.3k 🚀 +223/d | **90** |
| 🏆 **[tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)** | MCP 支持；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 20.9k 🚀 +185/d | **90** |
| 🏆 **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | 跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 87.8k 🚀 +251/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | 一个把决定权交给模型的智能体运行框架（agent harness）。 没有遥测。 | 🟢 较易 | — | ✅ | 9.7k 🚀 +1530/d | **86** |
| 🏆 **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 技能与插件；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 4.3k 🚀 +179/d | **83** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | 跨 Agent 支持、MCP 支持、可自托管；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 2.3k 🚀 +128/d | **83** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 跨 Agent 支持、多智能体编排、记忆与上下文；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 6.5k 🚀 +70/d | **75** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | 跨 Agent 支持、记忆与上下文、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.9k 🚀 +53/d | **70** |
| ✅ **[Fei-Away/Codex-Dream-Skin](https://github.com/Fei-Away/Codex-Dream-Skin)** | 一张图，一种心情。换掉壁纸，原生控件一个不动 —— 侧栏、卡片、项目选择和输入框都是真的。 | 🟢 开箱即用 | ✅ | ✅ | 15.6k | **62** |
| 🔹 **[shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders)** | 跨 Agent 支持、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | ✅ | ✅ | 6.2k 🚀 +6/d | **59** |
| 🔹 **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | ✅ | 5.1k 🚀 +12/d | **59** |
| 🔹 **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | 只需向 Claude Code、Codex、OpenCode 或 DeepSeek Harness 给出一次目标，即可让它跨桌面 App 与终端持续工作数十个小时。 | 🟢 较易 | — | — | 1.9k | **58** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | 免费、开源的一站式平台，统一管理你所有的 AI 编程 Agent —— 覆盖桌面、CLI、Web 三端。 Agent-first CLI —— 发现专为 Agent 打造的 CLI 工具，这是 Agent 扩展生态的新兴方向。 | 🟢 开箱即用 | — | — | 518 | **56** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | 记忆与上下文、技能与插件、自动故障转移；兼容 Claude Code、OpenCode、Copilot。 ‡ | 🔴 较重 | — | — | 1.9k | **55** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | AI Native Call Center 是一个开源呼叫中心，来电先由 AI 接听，需要时再转人工，也支持 AI 批量外呼。 | 🟡 需配置 | — | — | 978 🚀 +16/d | **55** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 839 | **54** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | MCP 支持、记忆与上下文、Agent 运行时。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 443 | **52** |
| 👀 **[Arvincreator/project-golem](https://github.com/Arvincreator/project-golem)** | MCP 支持、多智能体编排、技能与插件。 ‡ | 🟡 需配置 | — | — | 643 | **38** |

**也能做这件事：** [nexu-io/open-design](https://github.com/nexu-io/open-design)、[farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[yetone/magpie](https://github.com/yetone/magpie)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[nightly-labs/openbot](https://github.com/nightly-labs/openbot)、[nexu-io/opengame](https://github.com/nexu-io/opengame)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

## 并行

*并行执行*

任务串行执行、只能干等；并行能压缩总耗时。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| ✅ **[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)** | 跨 Agent 支持、Agent 运行时、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 28.5k 🚀 +21/d | **70** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 跨 Agent 支持、技能与插件、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 34.8k 🚀 +24/d | **68** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 13k 🚀 +12/d | **66** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.4k 🚀 +5/d | **61** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | MCP 支持、通知提醒、额度与用量管理。 ‡ | 🟡 需配置 | — | — | 9.3k | **58** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 技能与插件、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | — | — | 1.8k | **58** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | 技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | — | ✅ | 685 🚀 +18/d | **58** |
| 🔹 **[golutra/golutra](https://github.com/golutra/golutra)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 3.9k | **54** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | 跨 Agent 支持、技能与插件、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.1k | **54** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 跨 Agent 支持、通知提醒、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 8.5k | **50** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | 跨 Agent 支持、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 3k | **49** |
| 👀 **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | 跨 Agent 支持、远程控制、团队协作；兼容 Claude Code、Codex、Copilot。 ‡ | 🔴 较重 | — | — | 324 | **44** |

**也能做这件事：** [stablyai/orca](https://github.com/stablyai/orca)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)、[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)、[Tencent/LoopForge](https://github.com/Tencent/LoopForge)、[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)、[leepokai/Codync](https://github.com/leepokai/Codync)、[kivio-app/kivio](https://github.com/kivio-app/kivio)

## 计费

*计费与计量*

多人共用容量时，必须精确计量并结算。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 81.3k 🚀 +381/d | **92** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Agent 运行时、技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | — | 12.2k 🚀 +176/d | **84** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | 多账号管理 - 支持多种上游账号类型（OAuth、API Key） 内置支付系统 - 支持 EasyPay 易支付、支付宝官方、微信官方、Stripe，用户自助充值，无需独立部署支付服务（配置指南） | 🟡 需配置 | — | — | 47.2k 🚀 +40/d | **69** |
| ✅ **[zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)** | Agent 运行时、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 5.6k 🚀 +42/d | **68** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 通知提醒、API 网关与中转、跨 Agent 支持；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 833 🚀 +16/d | **57** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | 工作区隔离、MCP 支持、模型与供应商路由；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 483 | **55** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | MCP 支持、跨 Agent 支持、工作区隔离；兼容 Claude Code、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 425 | **51** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | MCP 支持；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 469 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | 模型与供应商路由、MCP 支持、可自托管。 ‡ | 🔴 较重 | — | — | 12.4k 🚀 +9/d | **49** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 记忆与上下文；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 892 | **49** |
| 🔹 **[withkynam/vibecode-pro-max-kit](https://github.com/withkynam/vibecode-pro-max-kit)** | 跨 Agent 支持、多智能体编排、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 1.2k | **48** |

**也能做这件事：** [decolua/9router](https://github.com/decolua/9router)、[flyhero/antumi](https://github.com/flyhero/antumi)、[Licoy/Quosparr](https://github.com/Licoy/Quosparr)、[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)、[Justin0504/Aegis](https://github.com/Justin0504/Aegis)、[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)

## 故障转移

*自动故障转移*

某个账号或供应商不可用时，任务应自动切到下一个而不是中断。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | 跨 Agent 支持、图形界面与桌面端、多账号切换；兼容 Codex、Cursor。 ‡ | 🟢 开箱即用 | — | ✅ | 137.9k 🚀 +95/d | **84** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | 一个 agent skill，能找到照片的拍摄地点——并展示它的推理过程。 街景核验：match.py 整图排序不理想（盛花期，照片在人行道上拍而街景车走在路中间），于是用 --query-box 0,900,1440,1600 只比树所在的区域，再取 2009 / 2024 两期街景核对石墙、台阶、路灯杆这些不变的地物。 | 🟢 开箱即用 | — | — | 8.4k 🚀 +41/d | **72** |
| ✅ **[xai-org/grok-build](https://github.com/xai-org/grok-build)** | 跨 Agent 支持、MCP 支持；兼容 Codex、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 28.2k 🚀 +26/d | **67** |
| ✅ **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | 图形界面与桌面端、MCP 支持、API 网关与中转。 ‡ | 🟡 需配置 | — | — | 10.3k 🚀 +25/d | **64** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | 跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 2.2k 🚀 +8/d | **61** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Node 22+ LTS（用于钩子脚本 — 通常与 Claude Code / Codex / Gemini CLI 一起已安装） /om-review-brief 通过汇总所有内容生成完整的评估简报：成就记录、决策、事件、能力证据和 1:1 反馈 | 🟡 需配置 | — | — | 5.6k | **55** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | 跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 4.6k 🚀 +19/d | **54** |
| 🔹 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | 技能与插件；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 8.1k 🚀 +5/d | **49** |

**也能做这件事：** [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)、[superdesigndev/treg](https://github.com/superdesigndev/treg)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)、[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)、[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)、[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)

## 故障转移

*模型与供应商路由*

想让 Agent 跑在非默认的模型或供应商上。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows… † | 🟢 开箱即用 | ✅ | — | 158.8k 🚀 +130/d | **90** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | 99 种影片风格，交给你的编程 agent。挑一个风格，带上你的故事，agent 用代码把整支片做出来。 | 🟡 需配置 | — | ✅ | 27.8k 🚀 +422/d | **84** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. † | 🟢 较易 | — | — | 25.4k 🚀 +46/d | **61** |
| 🔹 **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | 当前发布分支：v1.2.801。配合文献综述插件 0.5.66，交互卡片文案跟随桌面端界面语言。详见 更新日志。 | 🟡 需配置 | — | — | 2.4k | **56** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang 是一个把复杂工作变成可运行流程的智能工作系统。 会话：可恢复、可分叉、可导出、可检查的 coding 对话与执行记录。 | 🟡 需配置 | — | — | 2.1k | **53** |
| 🔹 **[Swival/swival](https://github.com/Swival/swival)** | A coding agent for any model. † | 🟢 开箱即用 | ✅ | — | 366 | **53** |
| 🔹 **[gmickel/flow-next](https://github.com/gmickel/flow-next)** | 跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 739 | **50** |
| 🔹 **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | 跨 Agent 支持、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 506 | **46** |

**也能做这件事：** [nexu-io/open-design](https://github.com/nexu-io/open-design)、[yetone/magpie](https://github.com/yetone/magpie)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[microsoft/FreeHand](https://github.com/microsoft/FreeHand)、[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)、[nexu-io/opengame](https://github.com/nexu-io/opengame)、[openai/codex](https://github.com/openai/codex)

## 通知

*通知提醒*

长任务完成或卡住了，却没人知道。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | Agent 运行时、多智能体编排、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 26.6k 🚀 +281/d | **85** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 8.6k 🚀 +51/d | **69** |
| 🔹 **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | 多智能体编排、技能与插件；兼容 Codex。 ‡ | 🟡 需配置 | — | — | 1.4k (+5/d) | **53** |
| 🔹 **[athola/claude-night-market](https://github.com/athola/claude-night-market)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 358 | **52** |
| 🔹 **[robzilla1738/harness-terminal](https://github.com/robzilla1738/harness-terminal)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 310 | **49** |

**也能做这件事：** [stablyai/orca](https://github.com/stablyai/orca)、[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)、[paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)、[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)、[flyhero/antumi](https://github.com/flyhero/antumi)、[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)、[slopus/happy](https://github.com/slopus/happy)

## 供应商

*多供应商聚合*

订阅和 API Key 散落各处，希望统一到一个入口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | MCP 支持、图形界面与桌面端、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 160.4k 🚀 +214/d | **94** |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | 跨 Agent 支持、可自托管、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 4.7k 🚀 +5/d | **57** |
| 🔹 **[erickochen/purple](https://github.com/erickochen/purple)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Cursor。 ‡ | 🟢 较易 | — | ✅ | 816 | **54** |
| 🔹 **[solo-agent/solo](https://github.com/solo-agent/solo)** | 通过频道、讨论串、任务看板和频道团队协调多个智能体。 Server（:8080）- Go API、WebSocket hub、认证和 PostgreSQL 持久化。 | 🟡 需配置 | — | — | 608 | **45** |

**也能做这件事：** [alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

## 共享

*配额共享与分发*

订阅容量超过个人所需，想安全地分给他人共用。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | MCP 支持、Agent 运行时、模型与供应商路由；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 111.8k 🚀 +143/d | **95** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | MCP 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 5k 🚀 +42/d | **72** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 5.6k 🚀 +13/d | **64** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 跨 Agent 支持、自动故障转移、模型与供应商路由；兼容 Claude Code、Gemini CLI、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 566 | **49** |

**也能做这件事：** [shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)

---

## ⚔️ 挑战者

挑战者已经覆盖了在位者的部分场景，且增长很快，但**尚未达到淘汰门槛**——要么能力覆盖不全，要么热度差距仍然很大。这些组合最值得关注，下一次真正的淘汰最可能从它们之中产生。

| 在位者 | 挑战者 | 覆盖度 | 热度差距 |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | star 数为 0.30 倍（47,592 vs 160,354） |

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
| **[AVIDS2/memorix](https://github.com/avids2/memorix)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.28x the stars (66,774 vs 978) | 🤖 自动（high） |
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 66.11x the stars (21,287 vs 322) | 🤖 自动（high） |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 21.33x the stars (320,796 vs 15,043) | 🤖 自动（high） |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 7.91x the stars (21,287 vs 2,690) | 🤖 自动（high） |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 125.75x the stars (66,774 vs 531) | 🤖 自动（high） |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 90.82x the stars (34,783 vs 383) | 🤖 自动（high） |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 49.89x the stars (47,592 vs 954) | 🤖 自动（high） |
| **[Pimzino/spec-workflow-mcp](https://github.com/pimzino/spec-workflow-mcp)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 74.52x the stars (320,796 vs 4,305) | 🤖 自动（high） |
| **[SethGammon/Citadel](https://github.com/sethgammon/citadel)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 36.89x the stars (34,783 vs 943) | 🤖 自动（high） |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.29x the stars (66,774 vs 3,291) | 🤖 自动（high） |
| **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 69.05x the stars (66,774 vs 967) | 🤖 自动（high） |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 121.85x the stars (66,774 vs 548) | 🤖 自动（high） |
| **[chipfighter/context-attachment-manager](https://github.com/chipfighter/context-attachment-manager)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 41.07x the stars (34,783 vs 847) | 🤖 自动（high） |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 32.05x the stars (30,863 vs 963) | 🤖 自动（high） |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 248.10x the stars (320,796 vs 1,293) | 🤖 自动（high） |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 53.27x the stars (27,752 vs 521) | 🤖 自动（high） |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | 7.45x the stars (2,420 vs 325) | 🤖 自动（high） |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 207.04x the stars (120,910 vs 584) | 🤖 自动（high） |
| **[linxidnju/OpenTag](https://github.com/linxidnju/opentag)** | **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 240.38x the stars (120,910 vs 503) | 🤖 自动（high） |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 507.59x the stars (320,796 vs 632) | 🤖 自动（high） |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 21.44x the stars (34,783 vs 1,622) | 🤖 自动（high） |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 36.89x the stars (21,287 vs 577) | 🤖 自动（high） |
| **[routatic/proxy](https://github.com/routatic/proxy)** | **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | 162.80x the stars (160,354 vs 985) | 🤖 自动（high） |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 3.01x the stars (1,778 vs 590) | 🤖 自动（high） |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 56.75x the stars (27,752 vs 489) | 🤖 自动（high） |
| **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 228.56x the stars (120,910 vs 529) | 🤖 自动（high） |
| **[yc-software/qm](https://github.com/yc-software/qm)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.34x the stars (320,796 vs 16,588) | 🤖 自动（high） |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.70x the stars (33,348 vs 7,098) | 🤖 自动（medium） |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | 6.22x the stars (2,984 vs 480) | 🤖 自动（medium） |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 22.03x the stars (66,774 vs 3,031) | 🤖 自动（medium） |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 76.61x the stars (93,384 vs 1,219) | 🤖 自动（medium） |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 68.07x the stars (66,774 vs 981) | 🤖 自动（medium） |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.88x the stars (27,752 vs 5,688) | 🤖 自动（medium） |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 135.44x the stars (66,774 vs 493) | 🤖 自动（medium） |
| **[vaibhav-space/my-ai-coding-workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** | **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 234.40x the stars (84,149 vs 359) | 🤖 自动（medium） |
| **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/openagentscontrol)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 13.36x the stars (66,774 vs 4,997) | 🤖 自动（medium） |
| **[felinics/Memoh](https://github.com/felinics/memoh)** | **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 42.53x the stars (120,910 vs 2,843) | 🤖 自动（medium） |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | 2.84x the stars (1,574 vs 554) | 🤖 自动（medium） |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 19.74x the stars (8,510 vs 431) | 🤖 自动（medium） |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.39x the stars (2,676 vs 1,121) | 🤖 自动（high） |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 75.20x the stars (66,774 vs 888) | 🤖 自动（medium） |
| **[sandbox-quantum/switch](https://github.com/sandbox-quantum/switch)** | **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | 2.65x the stars (14,096 vs 5,311) | 🤖 自动（medium） |
| **[Leonxlnx/earshot](https://github.com/leonxlnx/earshot)** | **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 2.29x the stars (15,719 vs 6,867) | 🤖 自动（medium） |
| **[anomalyco/hex](https://github.com/anomalyco/hex)** | **[milind-soni/OpenMausBot](https://github.com/milind-soni/openmausbot)** | 3.10x the stars (31,747 vs 10,239) | 🤖 自动（high） |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 1.56x the stars (643 vs 411) | 🤖 自动（high） |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | 36.86x the stars (16,955 vs 460) | 🤖 自动（medium） |
| **[LeoYeAI/talewell](https://github.com/leoyeai/talewell)** | **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 1.36x the stars (746 vs 547) | 🤖 自动（medium） |
| **[BennyKok/omg.dev](https://github.com/bennykok/omg.dev)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 1.29x the stars (725 vs 561) | 🤖 自动（medium） |
| **[DeusData/codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 1.34x the stars (66,774 vs 49,890) | 🤖 自动（medium） |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/seo-promt-master)** | **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | 1.22x the stars (746 vs 611) | 🤖 自动（medium） |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.12x the stars (1,126 vs 532) | 🤖 自动（medium） |

### 已淘汰工具

| 工具 | 分类 | Star | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | sessions-memory | 49.9k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (9/9)。 |
| **[yc-software/qm](https://github.com/yc-software/qm)** | teams-self-hosting | 16.6k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | teams-self-hosting | 15k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[anomalyco/hex](https://github.com/anomalyco/hex)** | mobile | 10.2k | 🔻 已被取代 | 已被 milind-soni/OpenMausBot 取代：covers 100% of capabilities (4/4)。 |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.1k | 🔻 已被取代 | 已被 decolua/9router 取代：covers 100% of capabilities (4/4)。 |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | mcp | 6.9k | 🔻 已被取代 | 已被 kajisho5/ffmpeg-skill 取代：covers 100% of capabilities (4/4)。 |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.7k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (9/9)。 |
| **[sandbox-quantum/switch](https://github.com/sandbox-quantum/switch)** | teams-self-hosting | 5.3k | 🔻 已被取代 | 已被 genspark-ai/genoffice 取代：covers 100% of capabilities (6/6)。 |
| **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | sessions-memory | 5k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (4/4)。 |
| **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | teams-self-hosting | 4.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | sessions-memory | 3.3k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (9/9)。 |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | sessions-memory | 3k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (7/7)。 |
| **[felinics/Memoh](https://github.com/felinics/Memoh)** | teams-self-hosting | 2.8k | 🔻 已被取代 | 已被 paperclipai/paperclip 取代：covers 100% of capabilities (9/9)。 |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | parallelism | 1.6k | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | teams-self-hosting | 1.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.2k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 已被取代 | 已被 leepokai/Codync 取代：covers 100% of capabilities (7/7)。 |
| **[routatic/proxy](https://github.com/routatic/proxy)** | providers-2 | 985 | 🔻 已被取代 | 已被 farion1231/cc-switch 取代：covers 100% of capabilities (5/5)。 |
| **[hex/claude-council](https://github.com/hex/claude-council)** | sessions-memory | 981 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (8/8)。 |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | sessions-memory | 978 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (10/10)。 |
| **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | sessions-memory | 967 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (6/6)。 |
| **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | teams-self-hosting | 963 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (8/8)。 |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 954 | 🔻 已被取代 | 已被 yetone/magpie 取代：covers 100% of capabilities (4/4)。 |
| **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | parallelism | 943 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (6/6)。 |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | sessions-memory | 888 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (5/5)。 |
| **[chipfighter/context-attachment-manager](https://github.com/chipfighter/context-attachment-manager)** | parallelism | 847 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (4/4)。 |
| **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | teams-self-hosting | 632 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | sessions-memory | 611 | 🔻 已被取代 | 已被 mindmuxai/brain.md 取代：covers 100% of capabilities (4/4)。 |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | parallelism | 590 | 🔻 已被取代 | 已被 pedrohcgs/claude-code-my-workflow 取代：covers 100% of capabilities (4/4)。 |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | teams-self-hosting | 584 | 🔻 已被取代 | 已被 paperclipai/paperclip 取代：covers 100% of capabilities (4/4)。 |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 577 | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (6/6)。 |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | mobile | 561 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (8/8)。 |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | sessions-memory | 554 | 🔻 已被取代 | 已被 huytieu/COG-second-brain 取代：covers 100% of capabilities (5/5)。 |
| **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | sessions-memory | 548 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (7/7)。 |
| **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | sessions-memory | 547 | 🔻 已被取代 | 已被 mindmuxai/brain.md 取代：covers 100% of capabilities (5/5)。 |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | failover-2 | 532 | 🔻 已被取代 | 已被 data-goblin/power-bi-agentic-development 取代：covers 100% of capabilities (6/6)。 |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | sessions-memory | 531 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (5/5)。 |
| **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | teams-self-hosting | 529 | 🔻 已被取代 | 已被 paperclipai/paperclip 取代：covers 100% of capabilities (6/6)。 |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 521 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | teams-self-hosting | 503 | 🔻 已被取代 | 已被 paperclipai/paperclip 取代：covers 100% of capabilities (4/4)。 |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions-memory | 493 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (4/4)。 |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 489 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (8/8)。 |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | parallelism | 480 | 🔻 已被取代 | 已被 rohitg00/pro-workflow 取代：covers 100% of capabilities (6/6)。 |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | sessions-memory | 460 | 🔻 已被取代 | 已被 akitaonrails/ai-memory 取代：covers 100% of capabilities (4/4)。 |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | sessions-memory | 431 | 🔻 已被取代 | 已被 Gentleman-Programming/engram 取代：covers 100% of capabilities (4/4)。 |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | sessions-memory | 411 | 🔻 已被取代 | 已被 kivio-app/kivio 取代：covers 100% of capabilities (5/5)。 |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | parallelism | 383 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[vaibhav-space/my-ai-coding-workflow](https://github.com/vaibhav-space/my-ai-coding-workflow)** | failover-2 | 359 | 🔻 已被取代 | 已被 cloudflare/security-audit-skill 取代：covers 100% of capabilities (4/4)。 |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | failover-2 | 325 | 🔻 已被取代 | 已被 FrancyJGLisboa/agent-skills-platform 取代：covers 100% of capabilities (4/4)。 |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (4/4)。 |

---

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)：

1. **推荐工具** —— 在 [`config/seeds.json`](config/seeds.json) 里加上仓库和分类，下次抓取会用同样的门槛评估它。
2. **质疑结论** —— 如果某个工具被误淘汰、或某项能力识别错了，修改 [`config/overrides.json`](config/overrides.json)，或开 issue 并引用该工具页面上的证据句。

<sub>由 `agentindex` 于 2026-12-10 19:43 UTC 生成，所有数字均为自动重建，不手工编辑。</sub>
