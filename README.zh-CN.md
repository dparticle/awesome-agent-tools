<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Awesome Agent Tools 中文版

> **用现有工具拼出一个「AGI」。** 单个 AI Agent 的局限太大：额度会用完、人不在电脑旁就停工、新会话记不住项目。本仓库持续搜集并验证那些专门补上这些短板的工具，同时记录哪些工具已经被更强的后来者取代。

**[English](README.md)** · [方法论](docs/METHODOLOGY.md) · [淘汰规则](docs/SUPERSEDE.md) · [能力分类法](docs/TAXONOMY.md) · [机器可读索引](data/index.json)

**196 个工具**，分 **12 个分类** · **74 个已淘汰**（见[淘汰区](#-淘汰区)） · 最近更新 **2026-12-26 11:01 UTC**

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
| （无） | 项目**自带的中文 README**原文，作者自己的措辞 | 50 |
| ‡ | 我们**根据检测到的能力生成**的中文说明（能力名称本身有官方中文名） | 135 |
| † | 项目只写了英文，**保留英文原文，不做机器翻译** | 6 |

带 † 的条目我们**不会**把它翻成中文。翻译会让项目「说出」它从没说过的话，而这个仓库的全部价值就在于结论可核查——一句诚实的英文，比一段流畅的杜撰更有用。带 ‡ 的条目是**我们自己写的**概括，每条结论都能在项目 README 里找到对应证据。

如果你想补齐某个工具的中文说明，欢迎在 [`config/overrides.json`](config/overrides.json) 里加一条 `summary_zh`，它会以最高优先级显示。

---

## 移动端

*语音输入*

在手机上敲长提示词很痛苦。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)** | 跨 Agent 支持、多智能体编排、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 178.2k 🚀 +209/d | **98** |
| 🏆 **[stablyai/orca](https://github.com/stablyai/orca)** | 跨 Agent 支持、工作区隔离、Agent 运行时；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 214.3k 🚀 +2670/d | **93** |
| 🏆 **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** | Hermes 会记住你的偏好，检索过去的对话，并将复杂任务的处理方法整理成可复用的技能。你可以在电脑或服务器上运行 Hermes，随时用手机继续对话。 | 🟢 开箱即用 | — | ✅ | 276.3k 🚀 +254/d | **93** |
| 🏆 **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)** | 跨 Agent 支持、多智能体编排、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 124.5k 🚀 +210/d | **89** |
| 🏆 **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | MCP 支持、图形界面与桌面端、跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 44k 🚀 +1304/d | **88** |
| 🏆 **[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)** | 基于 DeepSeek Harness 的社区客户端，也支持接入其他编码 Agent，覆盖 Android · iOS · 鸿蒙 · Windows · macOS · Linux （ 使用指南 · 架构地图 ）。 | 🟢 较易 | — | — | 78.9k 🚀 +1273/d | **87** |
| 🏆 **[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)** | 图形界面与桌面端、记忆与上下文、API 网关与中转；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 19.3k 🚀 +114/d | **87** |
| 🏆 **[openbot-hub/openbot](https://github.com/openbot-hub/openbot)** | 图形界面与桌面端、会话持久化、工作区隔离；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 19.5k 🚀 +202/d | **86** |
| 🏆 **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 在你自己的机器上并行运行 agents。无论在手机上还是桌前，都能推进交付。 跨设备： 支持 iOS、Android、桌面端、Web 和 CLI。 | 🟢 较易 | — | ✅ | 28.9k 🚀 +79/d | **79** |
| 🏆 **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 16k 🚀 +79/d | **79** |
| 🏆 **[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)** | MCP 支持、通知提醒、跨 Agent 支持；兼容 Codex、Gemini CLI、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 33.3k 🚀 +69/d | **78** |
| ✅ **[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)** | 技能与插件、MCP 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 38.6k 🚀 +42/d | **74** |
| ✅ **[wangzan101/Mika](https://github.com/wangzan101/Mika)** | 跨 Agent 支持、计费与计量、MCP 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 12.2k 🚀 +53/d | **71** |
| ✅ **[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)** | 安全与隔离、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 5.2k 🚀 +56/d | **71** |
| ✅ **[onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** | ESP32 iPhone Agent 由 Henry Yuan 创建 · 官方仓库 · Manina AI 安卓 App（android/）。 同一套 Agent 跑在 Android 6.0+ 上（Google Play 版需 Android 7.0+，免登录内置免费 AI 线路）：板子做蓝牙键鼠/触控笔，App 本机直接截屏。 | 🟢 开箱即用 | ✅ | ✅ | 6.5k 🚀 +24/d | **69** |
| ✅ **[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)** | MCP 支持、技能与插件、多账号切换；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 35.2k 🚀 +17/d | **68** |
| ✅ **[simplexai-labs/linger](https://github.com/simplexai-labs/linger)** | 图形界面与桌面端、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | ✅ | 7.2k 🚀 +24/d | **66** |
| ✅ **[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)** | MCP 支持、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 5.8k 🚀 +8/d | **64** |
| ✅ **[slopus/happy](https://github.com/slopus/happy)** | 跨 Agent 支持、图形界面与桌面端、多智能体编排；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 较易 | ✅ | ✅ | 25.2k 🚀 +9/d | **63** |
| ✅ **[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)** | 图形界面与桌面端、跨 Agent 支持、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 7.8k 🚀 +5/d | **63** |
| ✅ **[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)** | 图形界面与桌面端、安全与隔离、MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | ✅ | 15.9k 🚀 +5/d | **62** |
| ✅ **[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)** | 多智能体编排、通知提醒、Agent 运行时；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3.6k 🚀 +8/d | **62** |
| ✅ **[leepokai/Codync](https://github.com/leepokai/Codync)** | 图形界面与桌面端、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 2.8k 🚀 +10/d | **62** |
| ✅ **[cloveric/tarobird](https://github.com/cloveric/tarobird)** | 在主机本机的浏览器打开：运行 tarobot pair --browser，在主机本机浏览器打开输出的 http://127.0.0.1: /#pair=... 链接，点击 配对此设备 后运行 tarobot devices approve （注意：在笔记本上打开 127.0.0.1 访问的是笔记本自身，不是远程服务器）。 更清晰、更流畅。 | 🟢 较易 | — | — | 936 🚀 +23/d | **62** |
| 🔹 **[asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck)** | 跨 Agent 支持、图形界面与桌面端、工作区隔离；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 1.5k 🚀 +5/d | **61** |
| 🔹 **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** | iCode Dive 是 OpenAI Skydive 的开源替代：语音优先的 computer-use harness。 它把语音转写成文字，交给回合制规划模型判断下一步，按你的策略检查动作，合成语音回复，并把确认后的 Prompt 和视觉上下文交给 Claude Code、Codex、Gemini CLI、Cursor 等 coding agent。 | 🟢 较易 | — | — | 610 🚀 +7/d | **58** |
| 🔹 **[greenfield-inc/Pane](https://github.com/greenfield-inc/Pane)** | 工作区隔离、多智能体编排、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 755 | **56** |
| 🔹 **[AIDotNet/Octopus](https://github.com/AIDotNet/Octopus)** | 开源跨平台 ADE（智能体开发环境）与原生 AI 编码工作台 9 大内置 IM 渠道桥接：原生对接飞书 / Lark（CardKit 2.0 流式卡片）、钉钉（Stream 模式 AI 卡片）、企业微信智能机器人、微信 ClawBot、QQ 机器人、Telegram、Discord、Slack（Socket Mode 与 Block Kit 审批），以及支持自定义 Node/Python/Go… | 🟢 较易 | — | — | 325 🚀 +7/d | **56** |
| 🔹 **[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)** | 开源。赋予 Agent 像你一样调度 Agent 的能力——读懂每个 Agent 的实时上下文，把任务交给最熟悉这项工作的那一个。 | 🟡 需配置 | — | — | 2.3k | **55** |
| 🔹 **[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)** | 中转端统一语音转文字（STT）与按住说话：中转服务提供 /api/stt/{config,test,transcribe} 统一接口（支持原始 WAV 二进制、JSON base64 与 multipart 表单上传），密钥仅存于中转端 0600 文件且全量脱敏，音频仅在内存转发不落盘；内置 阿里云百炼（qwen3.8-omni-flash、qwen3-asr-flash）与… 回复引用文件远程… | 🟢 较易 | — | — | 345 | **55** |

*还有 5 个工具见[完整索引](data/index.json)。*

**也能做这件事：** [golutra/golutra](https://github.com/golutra/golutra)、[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)

## 会话

*会话持久化*

合上笔记本或断网就会中断长时间运行的会话。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** | 技能与插件、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 69.3k 🚀 +150/d | **89** |
| ✅ **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | MCP 支持、跨 Agent 支持、可自托管；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 31.1k 🚀 +17/d | **67** |
| ✅ **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 17.3k 🚀 +23/d | **66** |
| 🔹 **[ai-driven-dev/framework](https://github.com/ai-driven-dev/framework)** | 跨 Agent 支持、多智能体编排、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 613 | **57** |
| 🔹 **[scope-recall/scope-recall-hermes](https://github.com/scope-recall/scope-recall-hermes)** | 面向 AI 编程与桌面助手的本地优先、可溯源长期记忆系统。 高精度、不乱召回、对小模型友好：摒弃“把大量噪音塞满上下文”的粗暴做法，融合词法、结构化主张、时间窗口与向量多路通道，并支持本地 ONNX 交叉编码重排（hs-rerank-1）。 | 🟢 较易 | ✅ | — | 546 | **57** |
| 🔹 **[felinics/Memoh](https://github.com/felinics/Memoh)** | 桌面、浏览器、网络与长期记忆 — 即使关上笔记本，Agent 也不会停 Twilight AI — 给 Go 用的轻量 AI SDK，风格参考 Vercel AI SDK | 🟡 需配置 | — | — | 2.9k | **56** |
| 🔹 **[golutra/golutra](https://github.com/golutra/golutra)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | ✅ | 3.9k | **55** |
| 🔹 **[tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem)** | 图形界面与桌面端、技能与插件、Agent 运行时；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 2k | **55** |
| 🔹 **[winstonkoh87/Athena-Public](https://github.com/winstonkoh87/Athena-Public)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Gemini CLI、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 664 | **55** |
| 🔹 **[tigicion/dao-code](https://github.com/tigicion/dao-code)** | Dao Code(命令 dao)是终端原生的 AI 编码助手:在你的终端里读代码、写代码、跑命令、修 bug,边流式展示推理与工具调用,边在审批门下安全执行,直到任务做完。 它面向 DeepSeek V4(1M 上下文),中文优先,灵感来自 Claude Code,但走的是另一条路——不靠贵模型堆体验,而是充分发挥 DeepSeek 的高性价比与极低缓存定价:通过工程化的字节稳定前缀,让跨会话记… | 🟢 较易 | — | — | 607 | **55** |
| 🔹 **[Lyellr88/marm-memory](https://github.com/Lyellr88/marm-memory)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 441 | **54** |
| 🔹 **[memvid/memvid](https://github.com/memvid/memvid)** | 模型与供应商路由。 ‡ | 🟡 需配置 | — | — | 17.5k 🚀 +9/d | **53** |
| 🔹 **[zhnt/loushang](https://github.com/zhnt/loushang)** | Loushang 是一个把复杂工作变成可运行流程的智能工作系统。 会话：可恢复、可分叉、可导出、可检查的 coding 对话与执行记录。 | 🟡 需配置 | — | — | 2.1k | **53** |
| 🔹 **[umutxyp/Seo-Promt-Master](https://github.com/umutxyp/Seo-Promt-Master)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、Cursor。 ‡ | 🟢 较易 | — | — | 614 | **53** |
| 🔹 **[labsai/EDDI](https://github.com/labsai/EDDI)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Cursor。 ‡ | 🟡 需配置 | — | — | 427 | **53** |
| 🔹 **[Dataojitori/nocturne_memory](https://github.com/Dataojitori/nocturne_memory)** | 设置 API Token（点 Generate 自动生成） | 🔴 较重 | — | — | 1.5k | **52** |
| 🔹 **[LnYo-Cly/ai4j](https://github.com/LnYo-Cly/ai4j)** | 图形界面与桌面端、MCP 支持、Agent 运行时。 ‡ | 🟢 开箱即用 | — | — | 444 | **52** |
| 🔹 **[JuliusBrussee/cavemem](https://github.com/JuliusBrussee/cavemem)** | 跨 Agent 支持、MCP 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 681 | **50** |
| 🔹 **[chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory)** | Agent 运行时、技能与插件。 ‡ | 🔴 较重 | — | — | 556 | **49** |
| 🔹 **[LeoYeAI/talewell](https://github.com/LeoYeAI/talewell)** | 确定性召回。 相关度 × 时间衰减 × 重要度，全部在本地计算。检索自己的记忆不需要模型调用、不需要网络、不需要 API key。 内置 prompt 注入。 在 OpenClaw 上，伴生插件会在每一轮对话前注入一份紧凑索引，让 agent 开口时就已经知道它知道什么。 | 🟢 较易 | — | ✅ | 547 | **47** |
| 🔹 **[elara-labs/code-context-engine](https://github.com/elara-labs/code-context-engine)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 476 | **47** |
| 🔹 **[deepagent-ltd/deepagent-code](https://github.com/deepagent-ltd/deepagent-code)** | DeepAgent Code（DAC） 将桌面编程工作区和终端智能体连接到同一个执行内核。 面对跨文件、多轮对话、多种工具和多人讨论的工作，你可以保留项目上下文、维护可编辑的计划、委派独立子任务、查看执行过程，并让最终回答回到发起工作的对话中。 | 🟢 较易 | — | — | 393 | **46** |
| 👀 **[harishkotra/agent-office](https://github.com/harishkotra/agent-office)** | API 网关与中转、手机端访问、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 450 | **38** |

**也能做这件事：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)、[paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[solo-agent/solo](https://github.com/solo-agent/solo)

## 网关

*API 网关与中转*

客户端与上游协议不一致，或需要隐藏密钥、统一出口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | Agent 运行时、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 113.6k 🚀 +121/d | **95** |
| 🏆 **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)** | 跨 Agent 支持、图形界面与桌面端、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 96.6k 🚀 +242/d | **94** |
| 🏆 **[affaan-m/ECC](https://github.com/affaan-m/ECC)** | Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ ECC 2.0 alpha 已进入仓库 —— ecc2/ 下的 Rust 控制层现已可在本地构建，并提供 dashboard、start、sessions、status、stop、resume 与 daemon 命令。 | 🟡 需配置 | — | — | 329.3k 🚀 +653/d | **89** |
| 🏆 **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)** | 跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 39k 🚀 +842/d | **88** |
| 🏆 **[future-agi/future-agi](https://github.com/future-agi/future-agi)** | 记忆与上下文、模型与供应商路由、Agent 运行时。 ‡ | 🟢 较易 | — | — | 6.1k 🚀 +476/d | **86** |
| 🏆 **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** | 模型与供应商路由、技能与插件、自动故障转移；兼容 Cursor。 ‡ | 🔴 较重 | — | — | 53.2k 🚀 +994/d | **85** |
| 🏆 **[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)** | 图形界面与桌面端、跨 Agent 支持、手机端访问；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 6k 🚀 +265/d | **84** |
| ✅ **[lexmount/moli](https://github.com/lexmount/moli)** | Extraction-optimized outputs — the CLI directly produces HTML, Markdown, Unified automation binary — CDP, WebDriver Classic, and WebDriver BiDi † | 🟢 开箱即用 | ✅ | ✅ | 25.6k 🚀 +52/d | **75** |
| ✅ **[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** | 图形界面与桌面端、技能与插件；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 5.4k 🚀 +63/d | **74** |
| ✅ **[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)** | 跨 Agent 支持、Agent 运行时、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 760 🚀 +68/d | **71** |
| ✅ **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** | 跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.7k | **62** |
| 🔹 **[vstorm-co/agenticos](https://github.com/vstorm-co/agenticos)** | 图形界面与桌面端、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 开箱即用 | — | — | 1.1k | **60** |
| 🔹 **[riponcm/projectmem](https://github.com/riponcm/projectmem)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 907 | **60** |
| 🔹 **[mark3labs/mcp-go](https://github.com/mark3labs/mcp-go)** | 通知提醒、并行执行、额度与用量管理。 ‡ | 🟡 需配置 | — | — | 9.3k | **58** |
| 🔹 **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** | 跨 Agent 支持、自动故障转移、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 422 🚀 +6/d | **54** |
| 🔹 **[cordum-io/cordum](https://github.com/cordum-io/cordum)** | 自动故障转移、多智能体编排、通知提醒；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 504 | **52** |
| 🔹 **[AndrewDryga/emisar](https://github.com/AndrewDryga/emisar)** | 跨 Agent 支持、Agent 运行时、远程控制；兼容 Codex、Cursor。 ‡ | 🟢 较易 | — | — | 470 | **52** |
| 🔹 **[seanbabalala/SiftGate](https://github.com/seanbabalala/SiftGate)** | Agent 运行时、跨 Agent 支持、安全与隔离；兼容 Claude Code、Codex、Cursor。 ‡ | 🔴 较重 | — | — | 596 | **45** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[yetone/magpie](https://github.com/yetone/magpie)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)、[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)、[openbot-hub/openbot](https://github.com/openbot-hub/openbot)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)、[nexu-io/opengame](https://github.com/nexu-io/opengame)

## 记忆与会话

*技能与插件*

基础 Agent 不具备你的工作流，需要扩展。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 55.1k 🚀 +391/d | **93** |
| 🏆 **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** | English · 한국어 · 简体中文 · Français · Deutsch | 🟢 较易 | — | — | 133.7k 🚀 +367/d | **88** |
| 🏆 **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 13.3k 🚀 +151/d | **85** |
| 🏆 **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 7.6k 🚀 +125/d | **83** |
| 🏆 **[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)** | 跨 Agent 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟡 需配置 | — | — | 33.1k 🚀 +189/d | **81** |
| ✅ **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 10.1k 🚀 +8/d | **67** |
| ✅ **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)** | 跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 10k 🚀 +55/d | **66** |
| ✅ **[eternityspring/shuohao-skills](https://github.com/eternityspring/shuohao-skills)** | 样式串味。五份报告共用 57 个类名，其中 13 个同名不同定义（.copy .kpis .badge .chip……），所以给每份样式的每条选择器加作用域前缀 图片路径。各报告的图相对自己那份 json 的目录（images/…、E01-01/f1.png），合成后按输出文件的位置重算 | 🟢 较易 | — | — | 8k 🚀 +33/d | **63** |
| 🔹 **[Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill)** | Eleven Claude skills that clone any app. † | 🔴 较重 | — | — | 13k 🚀 +61/d | **60** |
| 🔹 **[nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 6.7k 🚀 +25/d | **58** |
| 🔹 **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | MCP 支持、跨 Agent 支持、自动故障转移；兼容 Claude Code、Copilot。 ‡ | 🟢 较易 | — | — | 1.1k | **57** |
| 🔹 **[jeremylongshore/tons-of-skills-marketplace](https://github.com/jeremylongshore/tons-of-skills-marketplace)** | MCP 支持；兼容 Claude Code。 ‡ | 🟢 较易 | — | — | 3k | **55** |
| 🔹 **[claesbackman/AI-research-feedback](https://github.com/claesbackman/AI-research-feedback)** | 并行执行；兼容 Claude Code。 ‡ | 🟢 开箱即用 | — | ✅ | 712 | **55** |
| 🔹 **[thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)** | 跨 Agent 支持、MCP 支持、记忆与上下文；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 1.1k | **54** |
| 🔹 **[jiweiyeah/Skills-Manager](https://github.com/jiweiyeah/Skills-Manager)** | 🔌 多工具支持：开箱即用支持 32 款 AI 工具（Claude Code、Codex、Cursor、Gemini CLI、Windsurf、Trae、Cline、Augment、Goose 等），并支持自定义扩展。 🔄 智能同步：自动化的软链接管理，确保您的工具始终使用最新版本的技能，无需手动复制文件。 | 🟢 开箱即用 | ✅ | ✅ | 1.1k | **51** |
| 🔹 **[binance/binance-skills-hub](https://github.com/binance/binance-skills-hub)** | Binance Skills Hub is an open skills marketplace that gives AI agents native access to crypto: both centralized and decentralized. † | 🟡 需配置 | — | — | 1.3k | **49** |
| 🔹 **[hashicorp/agent-skills](https://github.com/hashicorp/agent-skills)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | ✅ | — | 962 | **48** |
| 🔹 **[alirezarezvani/claude-code-tresor](https://github.com/alirezarezvani/claude-code-tresor)** | 多账号切换、团队协作；兼容 Claude Code、Droid。 ‡ | 🔴 较重 | — | — | 794 | **48** |
| 🔹 **[lixiaolin94/skills](https://github.com/lixiaolin94/skills)** | 编译目标为 Android 12（API 31）及以上；实际可用的最低版本未测试 电脑上有 adb 和 Python 3.9+（只用标准库） | 🟢 开箱即用 | ✅ | — | 774 | **48** |
| 🔹 **[neiii/bridle](https://github.com/neiii/bridle)** | 跨 Agent 支持、MCP 支持；兼容 Claude Code、OpenCode、Copilot、Goose。 ‡ | 🟢 较易 | — | — | 443 | **47** |
| 🔹 **[pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent)** | 跨 Agent 支持；兼容 Claude Code、Codex、Copilot。 ‡ | 🟢 较易 | — | — | 807 | **45** |

**也能做这件事：** [nexu-io/open-design](https://github.com/nexu-io/open-design)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)、[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)、[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)、[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)、[openfilm/openfilm](https://github.com/openfilm/openfilm)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[qybaihe/bla](https://github.com/qybaihe/bla)

## 隔离与并行

*并行执行*

任务串行执行、只能干等；并行能压缩总耗时。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** | 你说要改什么，一条命令、一次编码就完成，并检查生成的文件。 make short：把一段讲话变成竖屏短视频：去掉停顿，让人脸保持在画面内，并加上逐词显示的字幕。 | 🟢 较易 | ✅ | — | 18.8k 🚀 +102/d | **82** |
| ✅ **[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** | MCP 支持、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🔴 较重 | — | — | 50.4k 🚀 +32/d | **69** |
| ✅ **[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)** | 跨 Agent 支持、技能与插件、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 35k 🚀 +14/d | **66** |
| ✅ **[max-sixty/worktrunk](https://github.com/max-sixty/worktrunk)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 13.1k 🚀 +12/d | **66** |
| 🔹 **[generalaction/emdash](https://github.com/generalaction/emdash)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | ✅ | — | 6.4k | **61** |
| 🔹 **[darrenhinde/OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** | 跨 Agent 支持、记忆与上下文；兼容 Claude Code、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 5k | **60** |
| 🔹 **[modu-ai/moai-adk](https://github.com/modu-ai/moai-adk)** | 版本号形式：4. . （HeadVer）；同一周的发行版从 .0 开始编号 就 NeXT-Flow 本身而言，GitHub 用于检查和发布。 | 🟢 开箱即用 | ✅ | — | 1.3k | **60** |
| 🔹 **[kivio-app/kivio](https://github.com/kivio-app/kivio)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 694 | **60** |
| 🔹 **[chen9965/shift](https://github.com/chen9965/shift)** | 开源编程 Agent Harness，可从 Claude Code、Codex、终端或本地工作台使用。 内置 Skill 市场一键发现与录用：直接在 Shift 内浏览、搜索并一键录用来自 skills.sh、任意 GitHub 技能仓库 或 本地目录 的专家 Skill，自动锁定 Commit / 内容哈希，更新清晰可控。 | 🟢 较易 | — | — | 1.4k 🚀 +6/d | **59** |
| 🔹 **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 技能与插件、MCP 支持、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | — | — | 1.8k | **58** |
| 🔹 **[open-kitty/spec-kitty](https://github.com/open-kitty/spec-kitty)** | Agent 运行时、跨 Agent 支持、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 开箱即用 | — | — | 1.8k | **58** |
| 🔹 **[timwuhaotian/the-pair](https://github.com/timwuhaotian/the-pair)** | 两个 AI Agent 做同一个任务：一个写代码，另一个审查。 自带端点 — 导入其他 Agent 的配置（opencode、codex、claude、kimi、pi、omp、gemini、killi）、手动添加密钥，或用 ChatGPT、Command Code、OpenCode Go、Muse Code 订阅登录 | 🟢 较易 | — | ✅ | 379 | **57** |
| 🔹 **[h0x91b/dev-3.0](https://github.com/h0x91b/dev-3.0)** | 跨 Agent 支持、图形界面与桌面端、Agent 运行时；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 347 | **57** |
| 🔹 **[kriasoft/react-starter-kit](https://github.com/kriasoft/react-starter-kit)** | Agent 运行时、计费与计量、跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🔴 较重 | — | — | 23.7k (+5/d) | **56** |
| 🔹 **[automagik-si/genie](https://github.com/automagik-si/genie)** | 技能与插件、跨 Agent 支持、Agent 运行时；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | — | 352 | **56** |
| 🔹 **[wainmann/agent-manager](https://github.com/wainmann/agent-manager)** | Claude Code、Codex、OpenCode、Grok、Gemini CLI、Antigravity CLI、Pi、Command Code、Hermes Agent、Muse Code、Oh My Pi 和 Cursor CLI 可以并排运行。 每个 CLI 都运行在自己的持久 tmux 会话中。 | 🟢 开箱即用 | — | — | 746 | **55** |
| 🔹 **[styler-ai/ProjectAtlas](https://github.com/styler-ai/ProjectAtlas)** | MCP 支持、Agent 运行时、跨 Agent 支持；兼容 Claude Code、Codex、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | — | 519 | **55** |
| 🔹 **[SethGammon/Citadel](https://github.com/SethGammon/Citadel)** | 跨 Agent 支持、技能与插件；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 947 | **54** |
| 🔹 **[marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)** | 跨 Agent 支持、MCP 支持、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 490 | **54** |
| 🔹 **[crshdn/mission-control](https://github.com/crshdn/mission-control)** | 用量分析、记忆与上下文、模型与供应商路由；兼容 Droid。 ‡ | 🔴 较重 | — | — | 2.2k | **53** |
| 🔹 **[mindmuxai/brain.md](https://github.com/mindmuxai/brain.md)** | Agent 运行时、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 751 | **52** |
| 🔹 **[automazeio/ccpm](https://github.com/automazeio/ccpm)** | 跨 Agent 支持、通知提醒、自动故障转移；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 8.5k | **50** |
| 🔹 **[caveman-ai/caveman-code](https://github.com/caveman-ai/caveman-code)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Codex、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 984 | **47** |
| 🔹 **[newsnowlabs/dockside](https://github.com/newsnowlabs/dockside)** | 跨 Agent 支持、远程控制、团队协作；兼容 Claude Code、Codex、Copilot。 ‡ | 🔴 较重 | — | — | 325 | **47** |

**也能做这件事：** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)、[stablyai/orca](https://github.com/stablyai/orca)、[affaan-m/ECC](https://github.com/affaan-m/ECC)、[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[VoltAgent/claude-code-skills](https://github.com/VoltAgent/claude-code-skills)、[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)、[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)、[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)、[ftooling/fcode](https://github.com/ftooling/fcode)

## 计费

*额度与用量管理*

看不到剩余额度，任务做到一半就被限流。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[yetone/magpie](https://github.com/yetone/magpie)** | Claude Code 用你的 ChatGPT Pro，Codex 用你的 Claude Max，Claude Desktop 用你的 GLM Coding Plan。 | 🟢 开箱即用 | — | ✅ | 52.4k 🚀 +301/d | **92** |
| 🏆 **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | API 网关与中转、图形界面与桌面端、计费与计量；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | — | 22.8k 🚀 +105/d | **85** |
| ✅ **[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)** | 多智能体编排、MCP 支持、模型与供应商路由；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | ✅ | 7.4k 🚀 +76/d | **74** |
| ✅ **[Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** | 安全与隔离、MCP 支持、多智能体编排；兼容 Claude Code、Codex、Cursor、Cline / Roo。 ‡ | 🟢 开箱即用 | — | — | 5.4k 🚀 +36/d | **69** |
| ✅ **[qixing-jk/all-api-hub](https://github.com/qixing-jk/all-api-hub)** | CLI 兼容性测试：模拟 Claude Code、Codex CLI 和 Gemini CLI 的请求，在配置客户端前检查 API 兼容性。 独立账号平台与中转站：OpenRouter、Kimi 开放平台（中国站、国际站）、AnyRouter、AgentRouter、AIHubMix、老张 API、Dahl、FoxCode、肖恩 AI、Cubence、RightCode、Grsai、FreeMo… | 🟡 需配置 | — | — | 5.5k 🚀 +43/d | **66** |
| ✅ **[decolua/9router](https://github.com/decolua/9router)** | 编程永不停歇。使用 RTK + 自动切换到免费/低价 AI 模型，节省 20-40% 的 tokens。 kr/claude-sonnet-4.5 (通过 Kiro 免费使用 Claude 4.5，约 50 积分/月) | 🔴 较重 | — | — | 33.7k 🚀 +20/d | **64** |
| 🔹 **[nejib1/Free-LLM](https://github.com/nejib1/Free-LLM)** | 🌐 English · 简体中文 · 繁體中文 · 日本語 · 한국어 ⚡ 直接上手：Base URL、每个提供商的可运行代码，以及 Claude Code、Codex、Cursor、OpenCode 的配置 | 🟢 较易 | — | — | 1.5k 🚀 +12/d | **61** |
| 🔹 **[Appllama/appllama-skills](https://github.com/Appllama/appllama-skills)** | MCP 支持、跨 Agent 支持、手机端访问；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 6.5k 🚀 +38/d | **58** |
| 🔹 **[flyhero/antumi](https://github.com/flyhero/antumi)** | 跨 Agent 支持、图形界面与桌面端、手机端访问；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 1.4k 🚀 +16/d | **57** |
| 🔹 **[Loongphy/codex-auth](https://github.com/Loongphy/codex-auth)** | 图形界面与桌面端；兼容 Codex。 ‡ | 🟢 较易 | — | ✅ | 3k | **55** |
| 🔹 **[cita-777/metapi](https://github.com/cita-777/metapi)** | 中转站的中转站 — 将分散的 AI 中转站聚合为一个统一网关 Sub2API 支持 GET-only 签到预设检测，也可手动选择预设。 | 🔴 较重 | — | — | 3.3k | **54** |
| 🔹 **[Nanako0129/syrtis](https://github.com/Nanako0129/syrtis)** | Syrtis 是一款免费、基于 MIT 协议的开源软件，常驻在 macOS 菜单栏或 Windows 系统托盘，直接读取电脑上 AI 编程工具已有的会话日志，实时显示 token 用量、花费与订阅额度。 它支持超过 25 款工具——包括 Claude Code、Codex、Cursor、OpenCode、Gemini CLI、Copilot、Kiro 与 Antigravity——完全在本地设备… | 🟢 开箱即用 | — | ✅ | 540 | **54** |
| 🔹 **[XiaoDuoYa/codex-with-chatgpt](https://github.com/XiaoDuoYa/codex-with-chatgpt)** | ChatGPT 付费订阅的网页版额度大量闲置，Codex 却在消耗紧张的 API 额度做 规划和 Review。 本项目把"思考"交给你已付费的网页版 ChatGPT，Codex 只负责 执行。 | 🔴 较重 | — | — | 7.8k | **53** |
| 🔹 **[xuliang2024/wechat-notify-agent](https://github.com/xuliang2024/wechat-notify-agent)** | 通知提醒、可自托管、API 网关与中转；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 460 🚀 +18/d | **53** |
| 🔹 **[uwuclxdy/clauth](https://github.com/uwuclxdy/clauth)** | MCP 支持、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、Codex。 ‡ | 🟢 较易 | — | — | 371 | **53** |
| 🔹 **[Licoy/Quosparr](https://github.com/Licoy/Quosparr)** | MCP 支持、模型与供应商路由、跨 Agent 支持；兼容 Claude Code、Codex、Gemini CLI。 ‡ | 🟢 较易 | — | — | 352 | **52** |
| 🔹 **[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)** | API 网关与中转、跨 Agent 支持、计费与计量；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 547 | **51** |
| 🔹 **[yan-labs/yan-skills](https://github.com/yan-labs/yan-skills)** | 计费与计量、跨 Agent 支持、API 网关与中转；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 326 | **51** |
| 🔹 **[shx2005/codex-account-switcher](https://github.com/shx2005/codex-account-switcher)** | 计费与计量、自动故障转移、图形界面与桌面端；兼容 Codex。 ‡ | 🔴 较重 | — | — | 983 | **45** |

**也能做这件事：** [xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)

## 计费

*计费与计量*

多人共用容量时，必须精确计量并结算。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | MCP 支持、图形界面与桌面端、自动故障转移；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 164.2k 🚀 +250/d | **94** |
| 🏆 **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** | 跨 Agent 支持、MCP 支持、技能与插件；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 84.1k 🚀 +158/d | **92** |
| 🏆 **[doorlessai/stickman-video-director](https://github.com/doorlessai/stickman-video-director)** | 跨 Agent 支持、MCP 支持、图形界面与桌面端；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | ✅ | 14.2k 🚀 +243/d | **88** |
| 🏆 **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)** | 跨 Agent 支持、Agent 运行时、多智能体编排；兼容 Claude Code、Codex、Cursor、Droid。 ‡ | 🟡 需配置 | — | — | 6.6k 🚀 +368/d | **82** |
| 🏆 **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)** | Agent 运行时、技能与插件；兼容 Claude Code。 ‡ | 🟢 开箱即用 | ✅ | — | 14.2k 🚀 +128/d | **81** |
| 🏆 **[nexu-io/opengame](https://github.com/nexu-io/opengame)** | 自动实机预告片 (openmotion_game_trailer) —— 自动录制 3 段 5 秒 1280×720（竖屏游戏 720×1280）实机片段，合成约 19 秒带封面与「立即游玩」尾板的可编辑视频工程并渲染为 MP4，直接用于社媒宣发。 💰 做出你的第一款 10 万美金游戏：制作 → 验证 → 上架变现。 | 🟢 较易 | — | — | 7.8k 🚀 +82/d | **78** |
| ✅ **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** | 多账号管理 - 支持多种上游账号类型（OAuth、API Key） 内置支付系统 - 支持 EasyPay 易支付、支付宝官方、微信官方、Stripe，用户自助充值，无需独立部署支付服务（配置指南） | 🟡 需配置 | — | — | 48.2k 🚀 +63/d | **74** |
| ✅ **[ftooling/fcode](https://github.com/ftooling/fcode)** | MCP 支持、跨 Agent 支持、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | — | — | 354 🚀 +44/d | **63** |
| 🔹 **[duriantaco/skylos](https://github.com/duriantaco/skylos)** | Agent 运行时、跨 Agent 支持、MCP 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 970 | **56** |
| 🔹 **[xiaodou-official/xiaodou-open-platform](https://github.com/xiaodou-official/xiaodou-open-platform)** | 通知提醒、API 网关与中转、跨 Agent 支持；兼容 Claude Code、Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | — | 738 | **54** |
| 🔹 **[grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure)** | 记忆与上下文；兼容 OpenCode。 ‡ | 🟡 需配置 | — | — | 919 | **50** |
| 🔹 **[framerslab/agentos](https://github.com/framerslab/agentos)** | 多智能体编排、记忆与上下文、可自托管。 ‡ | 🔴 较重 | — | — | 700 | **50** |
| 🔹 **[ivnvxd/mcp-server-odoo](https://github.com/ivnvxd/mcp-server-odoo)** | MCP 支持、跨 Agent 支持、工作区隔离；兼容 Claude Code、Cursor、Copilot。 ‡ | 🟡 需配置 | — | — | 425 | **50** |
| 🔹 **[trycompai/crm](https://github.com/trycompai/crm)** | MCP 支持、可自托管。 ‡ | 🔴 较重 | — | — | 12.5k | **48** |
| 🔹 **[intuit/quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server)** | MCP 支持；兼容 Claude Code。 ‡ | 🔴 较重 | — | — | 483 | **48** |

**也能做这件事：** [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[PopostAI/popost](https://github.com/PopostAI/popost)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)、[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)、[WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)、[wangzan101/Mika](https://github.com/wangzan101/Mika)

## 并行

*Agent 运行时*

它本身就是那个 Agent——你直接运行和对话的东西——而不是挂在别人 Agent 上的插件。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** | 让任何 AI 模型或编程 Agent 在 Linux、macOS 和 Windows 上拥有原生桌面视觉与操控能力。 | 🟢 开箱即用 | ✅ | ✅ | 6.4k 🚀 +586/d | **89** |
| 🏆 **[anthropics/claude-code](https://github.com/anthropics/claude-code)** | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows… † | 🟢 开箱即用 | ✅ | — | 160.5k 🚀 +109/d | **88** |
| 🏆 **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)** | 跨 Agent 支持、技能与插件、图形界面与桌面端；兼容 Claude Code、Codex、OpenCode、Copilot。 ‡ | 🟡 需配置 | — | — | 90.3k 🚀 +204/d | **83** |
| 🏆 **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** | 跨 Agent 支持；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 28.3k 🚀 +104/d | **80** |
| ✅ **[openfilm/openfilm](https://github.com/openfilm/openfilm)** | OpenFilm 让任何编程智能体都能做视频，再配上编辑器，它做出的一切你都能改。 调色：用示波器、色轮和曲线给每个片段调色，支持相机 Log 素材和 .cube LUT。 | 🟢 开箱即用 | ✅ | ✅ | 11.3k 🚀 +64/d | **75** |
| ✅ **[qybaihe/bla](https://github.com/qybaihe/bla)** | MCP 支持、图形界面与桌面端、多账号切换。 ‡ | 🟢 较易 | — | — | 9.3k 🚀 +46/d | **72** |
| ✅ **[microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** | 跨 Agent 支持、图形界面与桌面端、MCP 支持；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟢 较易 | — | ✅ | 9.7k 🚀 +31/d | **68** |
| ✅ **[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)** | MCP 支持。 ‡ | 🟢 较易 | — | — | 8.3k 🚀 +37/d | **66** |
| 🔹 **[keli-wen/cospan](https://github.com/keli-wen/cospan)** | 跨 Coding Agent 的统一后台协作——让 Claude Code、Codex、Antigravity、DeepSeek Harness 和 Grok Build 互相调用。 | 🟢 开箱即用 | — | ✅ | 344 🚀 +6/d | **58** |
| 🔹 **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** | dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for DeepSeek Harness. † | 🟢 较易 | — | — | 25.8k 🚀 +27/d | **57** |
| 🔹 **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)** | 跨 Agent 支持、技能与插件、团队协作；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 3.8k | **55** |
| 🔹 **[mco-org/mco](https://github.com/mco-org/mco)** | MCO 是一个轻量、CLI 优先的 AI Coding Agent 编排层。把同一个任务交给你明确选择的 Agent 和模型，并行执行，比较原始回答，再决定下一步。 | 🟢 开箱即用 | — | — | 576 | **52** |
| 🔹 **[wenfxl/openai-cpa](https://github.com/wenfxl/openai-cpa)** | 安全与隔离、技能与插件；兼容 Codex。 ‡ | 🟡 需配置 | — | — | 1.4k | **49** |

**也能做这件事：** [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)、[stablyai/orca](https://github.com/stablyai/orca)、[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)、[anomalyco/opencode](https://github.com/anomalyco/opencode)、[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)、[GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)、[DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)、[iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi)、[eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)、[slopus/happy](https://github.com/slopus/happy)

## 桌面端

*图形界面与桌面端*

纯终端工具把不熟悉命令行的人挡在门外。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[anomalyco/opencode](https://github.com/anomalyco/opencode)** | 多智能体编排；兼容 OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 236.5k 🚀 +306/d | **90** |
| 🏆 **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** | 跨 Agent 支持、API 网关与中转、技能与插件；兼容 Claude Code、Codex、OpenCode、Cursor。 ‡ | 🟡 需配置 | — | — | 90.7k 🚀 +189/d | **90** |
| 🏆 **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** | 一个把决定权交给模型的智能体运行框架（agent harness）。 其他评测框架： 在任务环境中直接运行 Freehand Runtime。 | 🟢 较易 | — | ✅ | 14.7k 🚀 +154/d | **87** |
| 🏆 **[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)** | 99 种影片风格，交给你的编程 agent。挑一个风格，带上你的故事，agent 用代码把整支片做出来。 | 🟡 需配置 | — | ✅ | 33.4k 🚀 +385/d | **85** |
| 🏆 **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** | QQ 群（群号 959996167），扫码加入： | 🟢 开箱即用 | ✅ | — | 17.2k 🚀 +265/d | **85** |
| ✅ **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** | 跨 Agent 支持、记忆与上下文、通知提醒；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 8.7k 🚀 +25/d | **62** |
| 🔹 **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Codex、Cursor、Copilot。 ‡ | 🟢 较易 | — | ✅ | 4.5k 🚀 +24/d | **61** |
| 🔹 **[RealZST/HarnessKit](https://github.com/RealZST/HarnessKit)** | 免费、开源的一站式平台，统一管理你所有的 AI 编程 Agent —— 覆盖桌面、CLI、Web 三端。 Agent-first CLI —— 发现专为 Agent 打造的 CLI 工具，这是 Agent 扩展生态的新兴方向。 | 🟢 开箱即用 | — | — | 530 | **56** |
| 🔹 **[EschatiaLabs/reevesagents](https://github.com/EschatiaLabs/reevesagents)** | MCP 支持、跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 较易 | — | — | 415 | **55** |
| 🔹 **[rasonyang/ai-native-callcenter](https://github.com/rasonyang/ai-native-callcenter)** | 接入新的语音厂商：openai、grok、qwen 和 gateway 共用一个 Realtime 客户端，区别只在 profile，所以协议兼容 OpenAI Realtime 的新厂商加一个 profile 就行。 编写对话流程：流程是 JSON 文件，加载时会校验。 | 🟡 需配置 | — | — | 1.1k 🚀 +10/d | **53** |
| 🔹 **[zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills)** | 跨 Agent 支持；兼容 Claude Code、Codex、Cursor。 ‡ | 🟢 较易 | — | — | 867 | **52** |

**也能做这件事：** [nexu-io/open-design](https://github.com/nexu-io/open-design)、[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)、[yetone/magpie](https://github.com/yetone/magpie)、[openai/codex](https://github.com/openai/codex)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)、[amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

## 故障转移

*自动故障转移*

某个账号或供应商不可用时，任务应自动切到下一个而不是中断。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🏆 **[openai/codex](https://github.com/openai/codex)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Codex、Cursor。 ‡ | 🟢 开箱即用 | — | ✅ | 140.1k 🚀 +129/d | **89** |
| 🏆 **[PopostAI/popost](https://github.com/PopostAI/popost)** | Popost 是社媒内容复刻与创作 Skill，支持包括 Codex、Claude Code（CC）、DSH、WorkBuddy 在内的 20+ AI Agent。 你可以直接在 Agent 里提出需求，把参考链接、主题和素材交给 Agent，支持视频和图文类型的复刻。 | 🟢 开箱即用 | ✅ | ✅ | 11.4k 🚀 +747/d | **86** |
| ✅ **[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)** | 一个 agent skill，能找到照片的拍摄地点——并展示它的推理过程。 街景核验：match.py 整图排序不理想（盛花期，照片在人行道上拍而街景车走在路中间），于是用 --query-box 0,900,1440,1600 只比树所在的区域，再取 2009 / 2024 两期街景核对石墙、台阶、路灯杆这些不变的地物。 | 🟢 开箱即用 | — | — | 9k 🚀 +45/d | **73** |
| 🔹 **[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net)** | 跨 Agent 支持、Agent 运行时、图形界面与桌面端；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟢 开箱即用 | ✅ | ✅ | 2.3k 🚀 +5/d | **61** |
| 🔹 **[breferrari/obsidian-mind](https://github.com/breferrari/obsidian-mind)** | Node 22+ LTS（用于钩子脚本 — 通常与 Claude Code / Codex / Gemini CLI 一起已安装） /om-review-brief 通过汇总所有内容生成完整的评估简报：成就记录、决策、事件、能力证据和 1:1 反馈 | 🟡 需配置 | — | — | 5.6k | **60** |
| 🔹 **[t3dotgg/tstack](https://github.com/t3dotgg/tstack)** | 跨 Agent 支持、多智能体编排；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 5.5k 🚀 +27/d | **55** |
| 🔹 **[Mirrowel/LLM-API-Key-Proxy](https://github.com/Mirrowel/LLM-API-Key-Proxy)** | 跨 Agent 支持、API 网关与中转、图形界面与桌面端；兼容 Claude Code、Gemini CLI、OpenCode、Cursor。 ‡ | 🔴 较重 | — | — | 570 | **49** |
| 👀 **[tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** | Claude Code plugin that replaces the compaction summary with Jev decisions: every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbat… † | 🟡 需配置 | — | — | 8.1k | **44** |

**也能做这件事：** [farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)、[microsoft/FreeHand](https://github.com/microsoft/FreeHand)、[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)、[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[simplexai-labs/linger](https://github.com/simplexai-labs/linger)、[Louis-CFM/coucou](https://github.com/Louis-CFM/coucou)、[Gentleman-Programming/gentle-shell](https://github.com/Gentleman-Programming/gentle-shell)、[cloveric/tarobird](https://github.com/cloveric/tarobird)

## 安全

*安全与隔离*

Agent 会执行任意代码并持有凭据，必须控制影响范围。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| ✅ **[mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork)** | 数字 AI 员工，先有数字方法论：沉淀团队最佳实践，驱动多岗位、多 Agent 接力与协同。 常规步骤用经济型或本地模型，关键步骤用能力更强的模型 | 🟡 需配置 | — | — | 10.4k | **64** |
| 🔹 **[rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow)** | 跨 Agent 支持、记忆与上下文；兼容 Claude Code、Codex、Cursor。 ‡ | 🟡 需配置 | — | — | 3k | **52** |
| 🔹 **[matrixorigin/memoria](https://github.com/matrixorigin/memoria)** | MCP 支持、跨 Agent 支持、记忆与上下文；兼容 Codex、Gemini CLI、Cursor。 ‡ | 🔴 较重 | — | — | 635 | **51** |
| 🔹 **[skyelan1999/aide](https://github.com/skyelan1999/aide)** | 跨 Agent 支持、技能与插件、工作区隔离；兼容 Claude Code、Codex。 ‡ | 🟡 需配置 | — | — | 611 | **50** |
| 🔹 **[Justin0504/Aegis](https://github.com/Justin0504/Aegis)** | MCP 支持、图形界面与桌面端、通知提醒；兼容 Claude Code。 ‡ | 🟡 需配置 | — | — | 499 | **47** |
| 👀 **[linxidnju/OpenTag](https://github.com/linxidnju/OpenTag)** | 在 Slack thread 里发起任务，在你自己的机器/环境里执行，过程可见、权限可控、结果可审计。 | 🟡 需配置 | — | — | 449 | **41** |

**也能做这件事：** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)、[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)、[future-agi/future-agi](https://github.com/future-agi/future-agi)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[getpaseo/paseo](https://github.com/getpaseo/paseo)、[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)、[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)、[NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha)、[Nexting-ai/nexting](https://github.com/Nexting-ai/nexting)、[Xpropel/Pi-Remote](https://github.com/Xpropel/Pi-Remote)

## 供应商

*多供应商聚合*

订阅和 API Key 散落各处，希望统一到一个入口。

| 工具 | 解决什么问题 | 上手难度 | 开箱即用 | 非程序员 | Star | 评分 |
| --- | --- | --- | :---: | :---: | --- | :---: |
| 🔹 **[HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter)** | 跨 Agent 支持、可自托管、MCP 支持；兼容 Claude Code、Codex、Gemini CLI、OpenCode。 ‡ | 🟡 需配置 | — | — | 4.8k 🚀 +23/d | **61** |
| 🔹 **[routatic/proxy](https://github.com/routatic/proxy)** | 图形界面与桌面端、跨 Agent 支持、模型与供应商路由；兼容 Claude Code、OpenCode。 ‡ | 🟢 较易 | — | — | 984 | **54** |
| 👀 **[solo-agent/solo](https://github.com/solo-agent/solo)** | 通过频道、讨论串、任务看板和频道团队协调多个智能体。 Server（:8080）- Go API、WebSocket hub、认证和 PostgreSQL 持久化。 | 🟡 需配置 | — | — | 594 | **40** |

**也能做这件事：** [farion1231/cc-switch](https://github.com/farion1231/cc-switch)、[sv3nbeast/agent-manager-lite](https://github.com/sv3nbeast/agent-manager-lite)

---

## ⚔️ 挑战者

挑战者已经覆盖了在位者的部分场景，且增长很快，但**尚未达到淘汰门槛**——要么能力覆盖不全，要么热度差距仍然很大。这些组合最值得关注，下一次真正的淘汰最可能从它们之中产生。

| 在位者 | 挑战者 | 覆盖度 | 热度差距 |
| --- | --- | ---: | --- |
| **[farion1231/cc-switch](https://github.com/farion1231/cc-switch)** | **[yetone/magpie](https://github.com/yetone/magpie)** | 43% | star 数为 0.32 倍（52,448 vs 164,167） |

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
| **[AVIDS2/memorix](https://github.com/avids2/memorix)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 324.07x the stars (329,253 vs 1,016) | 🤖 自动（high） |
| **[AlickH/Copool](https://github.com/alickh/copool)** | **[WhiteBr1ck/agy-powertools](https://github.com/whitebr1ck/agy-powertools)** | 23.09x the stars (7,435 vs 322) | 🤖 自动（high） |
| **[CopilotKit/OpenBot](https://github.com/copilotkit/openbot)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 19.53x the stars (329,253 vs 16,859) | 🤖 自动（high） |
| **[Draculabo/AntigravityManager](https://github.com/draculabo/antigravitymanager)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 8.35x the stars (22,760 vs 2,726) | 🤖 自动（high） |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/eliaalberti/cpr-compress-preserve-resume)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 129.98x the stars (69,278 vs 533) | 🤖 自动（high） |
| **[GizClaw/flowcraft](https://github.com/gizclaw/flowcraft)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 4.87x the stars (1,815 vs 373) | 🤖 自动（high） |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/ibrahim-3d/orchestrator-supaconductor)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 91.71x the stars (35,032 vs 382) | 🤖 自动（high） |
| **[IvanMurzak/Godot-MCP](https://github.com/ivanmurzak/godot-mcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 243.74x the stars (113,582 vs 466) | 🤖 自动（high） |
| **[Lampese/codex-switcher](https://github.com/lampese/codex-switcher)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 22.76x the stars (22,760 vs 1,000) | 🤖 自动（high） |
| **[MemTensor/memmy-agent](https://github.com/memtensor/memmy-agent)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 12.85x the stars (31,124 vs 2,422) | 🤖 自动（high） |
| **[Pimzino/spec-workflow-mcp](https://github.com/pimzino/spec-workflow-mcp)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 76.52x the stars (329,253 vs 4,303) | 🤖 自动（high） |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/ryze-ai-adgent/open-seo-mcp-claude-skills)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 7.34x the stars (96,561 vs 13,163) | 🤖 自动（high） |
| **[WenyuChiou/ai-research-skills](https://github.com/wenyuchiou/ai-research-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 71.78x the stars (55,124 vs 768) | 🤖 自动（high） |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | **[HKUDS/DeepTutor](https://github.com/hkuds/deeptutor)** | 20.26x the stars (69,278 vs 3,420) | 🤖 自动（high） |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-skill)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 107.87x the stars (55,124 vs 511) | 🤖 自动（high） |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 151.44x the stars (55,124 vs 364) | 🤖 自动（high） |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 4.91x the stars (28,943 vs 5,899) | 🤖 自动（high） |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 14.13x the stars (55,124 vs 3,901) | 🤖 自动（high） |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 215.54x the stars (96,561 vs 448) | 🤖 自动（high） |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 253.66x the stars (329,253 vs 1,298) | 🤖 自动（high） |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 143.93x the stars (55,124 vs 383) | 🤖 自动（high） |
| **[hex/claude-council](https://github.com/hex/claude-council)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 30.82x the stars (31,124 vs 1,010) | 🤖 自动（high） |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 54.30x the stars (28,943 vs 533) | 🤖 自动（high） |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 62.88x the stars (31,124 vs 495) | 🤖 自动（high） |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 167.04x the stars (55,124 vs 330) | 🤖 自动（high） |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | **[nexu-io/open-design](https://github.com/nexu-io/open-design)** | 192.84x the stars (113,582 vs 589) | 🤖 自动（high） |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 9.04x the stars (96,561 vs 10,678) | 🤖 自动（high） |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 21.13x the stars (35,032 vs 1,658) | 🤖 自动（high） |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 195.17x the stars (329,253 vs 1,687) | 🤖 自动（high） |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 38.66x the stars (31,124 vs 805) | 🤖 自动（high） |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 38.77x the stars (22,760 vs 587) | 🤖 自动（high） |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 34.24x the stars (31,124 vs 909) | 🤖 自动（high） |
| **[openJiuwen-ai/agent-memory](https://github.com/openjiuwen-ai/agent-memory)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 85.51x the stars (31,124 vs 364) | 🤖 自动（high） |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | **[pedrohcgs/claude-code-my-workflow](https://github.com/pedrohcgs/claude-code-my-workflow)** | 3.08x the stars (1,815 vs 590) | 🤖 自动（high） |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 415.20x the stars (329,253 vs 793) | 🤖 自动（high） |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 57.54x the stars (28,943 vs 503) | 🤖 自动（high） |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 32.01x the stars (96,561 vs 3,017) | 🤖 自动（high） |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 60.32x the stars (31,124 vs 516) | 🤖 自动（high） |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 10.01x the stars (31,124 vs 3,110) | 🤖 自动（high） |
| **[KKKKhazix/agent-autoloop](https://github.com/kkkkhazix/agent-autoloop)** | **[jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools)** | 2.98x the stars (22,760 vs 7,634) | 🤖 自动（high） |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/amap-ml/longhorizon-harness)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 49.72x the stars (96,561 vs 1,942) | 🤖 自动（medium） |
| **[huytieu/COG-second-brain](https://github.com/huytieu/cog-second-brain)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 19.20x the stars (31,124 vs 1,621) | 🤖 自动（high） |
| **[RooAGI/Membrick](https://github.com/rooagi/membrick)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 14.51x the stars (8,693 vs 599) | 🤖 自动（medium） |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | **[VoltAgent/claude-code-skills](https://github.com/voltagent/claude-code-skills)** | 30.51x the stars (38,594 vs 1,265) | 🤖 自动（medium） |
| **[Archive228/loopkit](https://github.com/archive228/loopkit)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 72.53x the stars (55,124 vs 760) | 🤖 自动（medium） |
| **[Autoloops/greplica](https://github.com/autoloops/greplica)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 70.42x the stars (31,124 vs 442) | 🤖 自动（medium） |
| **[oracle/mcp](https://github.com/oracle/mcp)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 194.29x the stars (96,561 vs 497) | 🤖 自动（medium） |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 56.18x the stars (31,124 vs 554) | 🤖 自动（medium） |
| **[Leonxlnx/earshot](https://github.com/leonxlnx/earshot)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 12.26x the stars (96,561 vs 7,878) | 🤖 自动（high） |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | 97.92x the stars (39,069 vs 399) | 🤖 自动（medium） |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 6.04x the stars (55,124 vs 9,125) | 🤖 自动（medium） |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 4.63x the stars (55,124 vs 11,898) | 🤖 自动（medium） |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 52.40x the stars (55,124 vs 1,052) | 🤖 自动（medium） |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 11.32x the stars (55,124 vs 4,870) | 🤖 自动（medium） |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/francyjglisboa/agent-skills-platform)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 22.74x the stars (55,124 vs 2,424) | 🤖 自动（medium） |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | **[leepokai/Codync](https://github.com/leepokai/codync)** | 2.46x the stars (2,812 vs 1,141) | 🤖 自动（high） |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/decompile)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 143.48x the stars (96,561 vs 673) | 🤖 自动（medium） |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | 20.22x the stars (8,693 vs 430) | 🤖 自动（medium） |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | **[affaan-m/ECC](https://github.com/affaan-m/ecc)** | 683.10x the stars (329,253 vs 482) | 🤖 自动（medium） |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 89.69x the stars (31,124 vs 347) | 🤖 自动（medium） |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/claude-code-agent-monitor)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 24.32x the stars (31,124 vs 1,280) | 🤖 自动（medium） |
| **[LodyAI/Lody](https://github.com/lodyai/lody)** | **[getpaseo/paseo](https://github.com/getpaseo/paseo)** | 13.22x the stars (28,943 vs 2,190) | 🤖 自动（medium） |
| **[google/artemis](https://github.com/google/artemis)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 4.90x the stars (96,561 vs 19,698) | 🤖 自动（high） |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 2.47x the stars (96,561 vs 39,069) | 🤖 自动（medium） |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.90x the stars (55,124 vs 28,977) | 🤖 自动（high） |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | **[decolua/9router](https://github.com/decolua/9router)** | 4.67x the stars (33,691 vs 7,221) | 🤖 自动（medium） |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | **[data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development)** | 2.13x the stars (1,143 vs 537) | 🤖 自动（medium） |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | **[iOfficeAI/AionUi](https://github.com/iofficeai/aionui)** | 13.31x the stars (35,032 vs 2,632) | 🤖 自动（high） |
| **[INK-Q/agy-fast](https://github.com/ink-q/agy-fast)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 15.18x the stars (96,561 vs 6,361) | 🤖 自动（high） |
| **[QuantumNous/new-api](https://github.com/quantumnous/new-api)** | **[cheaper-inference/OmniRoute](https://github.com/cheaper-inference/omniroute)** | 1.78x the stars (96,561 vs 54,242) | 🤖 自动（high） |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** | 5.09x the stars (44,002 vs 8,648) | 🤖 自动（medium） |
| **[BennyKok/omg.dev](https://github.com/bennykok/omg.dev)** | **[greenfield-inc/Pane](https://github.com/greenfield-inc/pane)** | 1.34x the stars (755 vs 563) | 🤖 自动（medium） |
| **[Gentleman-Programming/engram](https://github.com/gentleman-programming/engram)** | **[rohitg00/agentmemory](https://github.com/rohitg00/agentmemory)** | 3.58x the stars (31,124 vs 8,693) | 🤖 自动（medium） |
| **[wshobson/agents](https://github.com/wshobson/agents)** | **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** | 1.25x the stars (55,124 vs 44,124) | 🤖 自动（medium） |

### 已淘汰工具

| 工具 | 分类 | Star | 状态 | 说明 |
| --- | --- | --- | --- | --- |
| **[QuantumNous/new-api](https://github.com/QuantumNous/new-api)** | gateways | 54.2k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[wshobson/agents](https://github.com/wshobson/agents)** | memory-sessions | 44.1k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[langfuse/langfuse](https://github.com/langfuse/langfuse)** | gateways | 39.1k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (9/9)。 |
| **[phuryn/pm-skills](https://github.com/phuryn/pm-skills)** | memory-sessions | 29k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[google/artemis](https://github.com/google/artemis)** | gateways | 19.7k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)** | gateways | 16.9k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (10/10)。 |
| **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** | gateways | 13.2k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (5/5)。 |
| **[miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)** | memory-sessions | 11.9k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[maximhq/bifrost](https://github.com/maximhq/bifrost)** | gateways | 10.7k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion)** | memory-sessions | 9.1k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** | sessions | 8.7k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[saadkamal/opensky](https://github.com/saadkamal/opensky)** | mobile | 8.6k | 🔻 已被取代 | 已被 walidboulanouar/freefall 取代：covers 100% of capabilities (4/4)。 |
| **[Leonxlnx/earshot](https://github.com/Leonxlnx/earshot)** | gateways | 7.9k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (4/4)。 |
| **[KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop)** | billing | 7.6k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[basketikun/chatgpt2api](https://github.com/basketikun/chatgpt2api)** | billing | 7.2k | 🔻 已被取代 | 已被 decolua/9router 取代：covers 100% of capabilities (4/4)。 |
| **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** | gateways | 6.4k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[callstack/agent-device](https://github.com/callstack/agent-device)** | mobile | 5.9k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (9/9)。 |
| **[oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)** | memory-sessions | 4.9k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** | gateways | 4.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[davepoon/buildwithclaude](https://github.com/davepoon/buildwithclaude)** | memory-sessions | 3.9k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[aoci-spec/aoci-code](https://github.com/aoci-spec/aoci-code)** | sessions | 3.4k | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (9/9)。 |
| **[zilliztech/memsearch](https://github.com/zilliztech/memsearch)** | sessions | 3.1k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (7/7)。 |
| **[tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory)** | gateways | 3k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[Draculabo/AntigravityManager](https://github.com/Draculabo/AntigravityManager)** | billing | 2.7k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[deusyu/translate-book](https://github.com/deusyu/translate-book)** | isolation-parallelism | 2.6k | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (4/4)。 |
| **[FrancyJGLisboa/agent-skills-platform](https://github.com/FrancyJGLisboa/agent-skills-platform)** | memory-sessions | 2.4k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (6/6)。 |
| **[MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent)** | sessions | 2.4k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (7/7)。 |
| **[LodyAI/Lody](https://github.com/LodyAI/Lody)** | mobile | 2.2k | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (8/8)。 |
| **[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)** | gateways | 1.9k | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (8/8)。 |
| **[mirabase/mirabase](https://github.com/mirabase/mirabase)** | gateways | 1.7k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (12/12)。 |
| **[michaelshimeles/rstack](https://github.com/michaelshimeles/rstack)** | isolation-parallelism | 1.7k | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain)** | sessions | 1.6k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (9/9)。 |
| **[fatwang2/search2ai](https://github.com/fatwang2/search2ai)** | gateways | 1.3k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (5/5)。 |
| **[hoangsonww/Claude-Code-Agent-Monitor](https://github.com/hoangsonww/Claude-Code-Agent-Monitor)** | sessions | 1.3k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (8/8)。 |
| **[microsoft/power-platform-skills](https://github.com/microsoft/power-platform-skills)** | mobile | 1.3k | 🔻 已被取代 | 已被 VoltAgent/claude-code-skills 取代：covers 100% of capabilities (7/7)。 |
| **[johannesjo/parallel-code](https://github.com/johannesjo/parallel-code)** | mobile | 1.1k | 🔻 已被取代 | 已被 leepokai/Codync 取代：covers 100% of capabilities (7/7)。 |
| **[numman-ali/n-skills](https://github.com/numman-ali/n-skills)** | memory-sessions | 1.1k | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[AVIDS2/memorix](https://github.com/AVIDS2/memorix)** | gateways | 1k | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[hex/claude-council](https://github.com/hex/claude-council)** | sessions | 1k | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (8/8)。 |
| **[Lampese/codex-switcher](https://github.com/Lampese/codex-switcher)** | billing | 1k | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (6/6)。 |
| **[okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory)** | sessions | 909 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon)** | sessions | 805 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (8/8)。 |
| **[ruvnet/metaharness](https://github.com/ruvnet/metaharness)** | gateways | 793 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[WenyuChiou/ai-research-skills](https://github.com/WenyuChiou/ai-research-skills)** | memory-sessions | 768 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[Archive228/loopkit](https://github.com/Archive228/loopkit)** | memory-sessions | 760 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[1llu50ry/Decompile](https://github.com/1llu50ry/Decompile)** | gateways | 673 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (7/7)。 |
| **[RooAGI/Membrick](https://github.com/RooAGI/Membrick)** | sessions | 599 | 🔻 已被取代 | 已被 Gentleman-Programming/engram 取代：covers 100% of capabilities (4/4)。 |
| **[rsmdt/the-startup](https://github.com/rsmdt/the-startup)** | isolation-parallelism | 590 | 🔻 已被取代 | 已被 pedrohcgs/claude-code-my-workflow 取代：covers 100% of capabilities (4/4)。 |
| **[kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)** | gateways | 589 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[ndycode/codex-multi-auth](https://github.com/ndycode/codex-multi-auth)** | billing | 587 | 🔻 已被取代 | 已被 jlcodes99/cockpit-tools 取代：covers 100% of capabilities (7/7)。 |
| **[BennyKok/omg.dev](https://github.com/BennyKok/omg.dev)** | mobile | 563 | 🔻 已被取代 | 已被 greenfield-inc/Pane 取代：covers 100% of capabilities (8/8)。 |
| **[vibeeval/vibecosystem](https://github.com/vibeeval/vibecosystem)** | sessions | 554 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills)** | memory-sessions | 537 | 🔻 已被取代 | 已被 data-goblin/power-bi-agentic-development 取代：covers 100% of capabilities (6/6)。 |
| **[jacobaraujo7/remote_pi](https://github.com/jacobaraujo7/remote_pi)** | mobile | 533 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (5/5)。 |
| **[EliaAlberti/cpr-compress-preserve-resume](https://github.com/EliaAlberti/cpr-compress-preserve-resume)** | sessions | 533 | 🔻 已被取代 | 已被 HKUDS/DeepTutor 取代：covers 100% of capabilities (5/5)。 |
| **[vercel-labs/personal-agent-template](https://github.com/vercel-labs/personal-agent-template)** | sessions | 516 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (6/6)。 |
| **[appautomaton/latex-arxiv-SKILL](https://github.com/appautomaton/latex-arxiv-SKILL)** | memory-sessions | 511 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[savannahfeder/agentbox](https://github.com/savannahfeder/agentbox)** | mobile | 503 | 🔻 已被取代 | 已被 getpaseo/paseo 取代：covers 100% of capabilities (8/8)。 |
| **[oracle/mcp](https://github.com/oracle/mcp)** | gateways | 497 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (6/6)。 |
| **[josstei/maestro-orchestrate](https://github.com/josstei/maestro-orchestrate)** | sessions | 495 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (4/4)。 |
| **[hkcanan/katmer-code](https://github.com/hkcanan/katmer-code)** | gateways | 482 | 🔻 已被取代 | 已被 affaan-m/ECC 取代：covers 100% of capabilities (6/6)。 |
| **[IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)** | gateways | 466 | 🔻 已被取代 | 已被 nexu-io/open-design 取代：covers 100% of capabilities (4/4)。 |
| **[delorenj/mcp-server-trello](https://github.com/delorenj/mcp-server-trello)** | gateways | 448 | 🔻 已被取代 | 已被 cheaper-inference/OmniRoute 取代：covers 100% of capabilities (5/5)。 |
| **[Autoloops/greplica](https://github.com/Autoloops/greplica)** | sessions | 442 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (5/5)。 |
| **[grpcer/ownmem](https://github.com/grpcer/ownmem)** | sessions | 430 | 🔻 已被取代 | 已被 Gentleman-Programming/engram 取代：covers 100% of capabilities (4/4)。 |
| **[mcpware/cross-code-organizer](https://github.com/mcpware/cross-code-organizer)** | gateways | 399 | 🔻 已被取代 | 已被 langfuse/langfuse 取代：covers 100% of capabilities (6/6)。 |
| **[giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit)** | memory-sessions | 383 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (5/5)。 |
| **[Ibrahim-3d/orchestrator-supaconductor](https://github.com/Ibrahim-3d/orchestrator-supaconductor)** | isolation-parallelism | 382 | 🔻 已被取代 | 已被 iOfficeAI/AionUi 取代：covers 100% of capabilities (5/5)。 |
| **[GizClaw/flowcraft](https://github.com/GizClaw/flowcraft)** | isolation-parallelism | 373 | 🔻 已被取代 | 已被 pedrohcgs/claude-code-my-workflow 取代：covers 100% of capabilities (5/5)。 |
| **[openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory)** | sessions | 364 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (6/6)。 |
| **[athola/night-market-flow](https://github.com/athola/night-market-flow)** | memory-sessions | 364 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[codecoradev/uteke](https://github.com/codecoradev/uteke)** | sessions | 347 | 🔻 已被取代 | 已被 rohitg00/agentmemory 取代：covers 100% of capabilities (6/6)。 |
| **[jtydhr88/comfyui-custom-node-skills](https://github.com/jtydhr88/comfyui-custom-node-skills)** | memory-sessions | 330 | 🔻 已被取代 | 已被 sickn33/agentic-awesome-skills 取代：covers 100% of capabilities (4/4)。 |
| **[AlickH/Copool](https://github.com/AlickH/Copool)** | billing | 322 | 🔻 已被取代 | 已被 WhiteBr1ck/agy-powertools 取代：covers 100% of capabilities (4/4)。 |

---

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)：

1. **推荐工具** —— 在 [`config/seeds.json`](config/seeds.json) 里加上仓库和分类，下次抓取会用同样的门槛评估它。
2. **质疑结论** —— 如果某个工具被误淘汰、或某项能力识别错了，修改 [`config/overrides.json`](config/overrides.json)，或开 issue 并引用该工具页面上的证据句。

<sub>由 `agentindex` 于 2026-12-26 11:01 UTC 生成，所有数字均为自动重建，不手工编辑。</sub>
