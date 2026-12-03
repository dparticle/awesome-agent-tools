<!-- GENERATED FILE — do not edit by hand. Run `python scripts/agentindex.py build` (or wait for the daily workflow). -->

# Category taxonomy

**Categories in this list are discovered, not declared.** No file lists them. Every run clusters the indexed tools by how prominently their READMEs document each capability, and the resulting groups become the sections you see. Adding a tool can therefore change the taxonomy, and a section that stops being distinct disappears on its own.

## How a category is derived

1. Each capability is weighted by **inverse document frequency**, so a capability that nearly every tool claims contributes almost nothing.
2. Each tool becomes a normalised vector of `idf × log(1 + mentions)` — what it *emphasises*, not merely what it mentions.
3. Tools are clustered by cosine similarity using agglomerative average linkage, stopping at a similarity threshold.
4. A cluster is named from the capabilities where it has the highest **lift** against the corpus, so the title reflects what makes the group distinct.

Capabilities claimed by more than 60% of tools are excluded from clustering: they describe the whole ecosystem, and including them collapsed every tool into a single section during development.

## Categories

| Category | Tools | Also in | Cohesion | Defining capabilities |
| --- | ---: | ---: | ---: | --- |
| **Teams & Self-hosting** | 37 | 10 | 0.69 | Team collaboration, Self-hostable, Security & isolation, API gateway / proxy |
| **Mobile** | 35 | 2 | 0.69 | Voice input, Mobile access, Remote control, Parallel execution |
| **Failover** | 28 | 65 | 0.86 | Skills & plugins, Multi-agent orchestration, MCP support, GUI / desktop app |
| **Parallelism** | 25 | 25 | 0.71 | Workspace isolation, Parallel execution, Multi-agent orchestration, Memory & context |
| **Billing** | 24 | 35 | 0.75 | MCP support, Notifications, API gateway / proxy, Model / provider routing |
| **Sessions & Memory** | 24 | 10 | 0.78 | Memory & context, Session persistence, Automatic failover, MCP support |
| **Billing** | 23 | 3 | 0.70 | Quota & usage management, Multi-account switching, Billing & metering, API gateway / proxy |
| **Failover** | 19 | 40 | 0.78 | Agent runtime, Skills & plugins, Model / provider routing, Multi-agent orchestration |
| **Desktop UI** | 13 | 54 | 0.81 | GUI / desktop app, Agent runtime, Memory & context, MCP support |
| **Billing** | 11 | 7 | 0.79 | Billing & metering, Team collaboration, Parallel execution, Model / provider routing |
| **Sessions & Notifications** | 9 | 24 | 0.76 | Multi-agent orchestration, Session persistence, Notifications, Security & isolation |
| **Failover** | 8 | 23 | 0.88 | Automatic failover, Agent runtime, Model / provider routing, Skills & plugins |
| **Model Routing** | 7 | 15 | 0.74 | Quota sharing / splitting, API gateway / proxy, Model / provider routing, Automatic failover |
| **Providers** | 5 | 4 | 0.83 | Multi-provider aggregation, Multi-account switching, Team collaboration, Session persistence |
| **Sessions** | 5 | 12 | 0.86 | Session persistence, Self-hostable, Remote control, Model / provider routing |

*Cohesion* is the mean cosine similarity of a category's members to its centroid: higher means a tighter, more coherent group.

## Multi-category membership

192 of 273 tools belong to more than one category. A tool is cross-listed when it shares at least two of another category's defining capabilities, capped at three categories so the signal stays meaningful. It is described in full only under its primary category — the one whose centroid it is closest to.

## Capabilities

| Capability | Problem it addresses | Patterns | Tools |
| --- | --- | ---: | ---: |
| **Multi-account switching** / 多账号切换 | One subscription's quota runs out; you need to rotate between several accounts without re-logging-in by hand. | 24 | 30 |
| **Quota & usage management** / 额度与用量管理 | You cannot see how much quota is left, so you get blocked mid-task. | 16 | 29 |
| **Automatic failover** / 自动故障转移 | When one account or provider dies, work should continue on the next one instead of stopping. | 13 | 56 |
| **Remote control** / 远程控制 | Your agent runs on a desktop, but you want to drive it from somewhere else. | 11 | 36 |
| **Mobile access** / 手机端访问 | You are away from the desk and want to keep the agent working from a phone. | 14 | 46 |
| **Multi-agent orchestration** / 多智能体编排 | One agent is not enough; several must be planned, dispatched and supervised together. | 16 | 122 |
| **Parallel execution** / 并行执行 | Tasks run one at a time and you wait; parallelism cuts wall-clock time. | 10 | 41 |
| **Workspace isolation** / 工作区隔离 | Parallel agents overwrite each other's files unless each gets its own checkout. | 12 | 69 |
| **Model / provider routing** / 模型与供应商路由 | You want one agent to run on a different model or provider than its default. | 13 | 100 |
| **Multi-provider aggregation** / 多供应商聚合 | Many subscriptions and API keys are scattered; you want one endpoint for all of them. | 11 | 9 |
| **API gateway / proxy** / API 网关与中转 | Client tools speak one protocol but the upstream speaks another, or you must hide keys. | 14 | 53 |
| **Quota sharing / splitting** / 配额共享与分发 | A subscription's capacity is larger than one person needs; share it safely with others. | 14 | 3 |
| **Billing & metering** / 计费与计量 | When several people share capacity, usage must be measured and charged accurately. | 17 | 45 |
| **Usage analytics** / 用量分析 | You want to know where tokens and money actually went. | 11 | 42 |
| **Session persistence** / 会话持久化 | Closing the laptop or losing connection kills a long-running agent session. | 12 | 41 |
| **Memory & context** / 记忆与上下文 | Every new session starts from zero and forgets your project's conventions. | 12 | 84 |
| **Skills & plugins** / 技能与插件 | The base agent lacks your workflows; you need to extend it. | 11 | 130 |
| **Agent runtime** / Agent 运行时 | This IS the agent — the thing you run and talk to — rather than an add-on bolted onto somebody else's agent. | 12 | 128 |
| **MCP support** / MCP 支持 | The agent needs access to external tools and data through a standard protocol. | 3 | 162 |
| **Security & isolation** / 安全与隔离 | Agents run arbitrary code and hold credentials; blast radius must be contained. | 16 | 61 |
| **Self-hostable** / 可自托管 | You do not want your code or keys flowing through someone else's server. | 14 | 70 |
| **Team collaboration** / 团队协作 | Several people must share one agent setup, with roles and boundaries. | 13 | 35 |
| **GUI / desktop app** / 图形界面与桌面端 | Terminal-only tools shut out people who do not live in a shell. | 12 | 131 |
| **Notifications** / 通知提醒 | A long task finishes or blocks, and nobody notices. | 13 | 72 |
| **Voice input** / 语音输入 | Typing long prompts on a phone is painful. | 6 | 17 |
| **Cross-agent support** / 跨 Agent 支持 | You use more than one agent and refuse to keep separate setups for each. | 22 | 200 |
