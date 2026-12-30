## 2026-12-22

### Agent Memory 网站追踪

这次确认有 1 项更新：**Hindsight 1.4.0（12 月 21 日）**。新版稳定了 Sessions API，可以保存和搜索 Agent 的完整会话，包括工具调用及其输出；存储和搜索本身不调用大模型。

[Introducing Sessions: the last storage layer your agents will ever need](https://hindsight.ai/oss/blog/2026/12/21/sessions-api) · [What's new in Hindsight 1.4.0](https://hindsight.ai/oss/blog/2026/12/21/version-1-4-0)

### OpenAI 与 Anthropic 研究追踪

OpenAI 和 Anthropic 官网有 6 项技术更新，官网标注的发布日期均为 12 月 21 日。

**OpenAI**
- [The next generation of game development](https://openai.com/index/next-generation-game-development/)：复盘用 GPT‑Ada 在 Unreal Engine 制作两款游戏的流程，包括角色建模、动画和原型迭代。
- [Addendum to GPT‑6.3 Astra System Card: GPT‑Ada](https://deploymentsafety.openai.com/gpt-ada)：补充披露 GPT‑Ada 的训练、内部部署、对齐评估和可监督性测试。

**Anthropic**
- [Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude)：一次公开两份报告，分别介绍 Claude 如何做对齐训练，以及如何评估对齐效果。
- [How AI is changing AI research](https://www.anthropic.com/research/ai-changing-ai-research)：用内部数据分析 AI 如何改变研究分工：研究人员越来越多地管理 Agent，但没有任何研究领域完全自动化。
- [Piloting a speed limit on AI self-improvement](https://www.anthropic.com/news/piloting-a-speed-limit)：报告为期 14 天的试点：暂缓用新模型做能力研究，同时保留安全研究用途。
- [Claude Opus 5.6 and Claude Sonnet 5.6](<https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6?utm_source=chatgpt.com>)：官方发布页附系统卡，公开两款模型的基准测试及发布前的安全和对齐评估。

## 2026-12-23

### OpenAI 与 Anthropic 研究追踪

OpenAI 和 Anthropic 官网有 4 项尚未汇报的技术更新。

**OpenAI**
- [An update on OpenAI’s approach to safety cases](https://openai.com/index/openai-safety-cases-update/)（2026-12-22）：介绍研究任务安全审查如何落实到日常流程，并公开了一份前沿强化学习训练的脱敏安全论证报告。
- [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics/)（2026-12-21）：两篇预印本介绍 GPT-Ada 如何协助物理学家构建更简洁的宇宙加速膨胀模型，并探索粒子物理标准模型的实时格点模拟。

**Anthropic**
- [Will Claude discover dark matter? No, but it can help (a lot)](https://www.anthropic.com/research/will-claude-discover-dark-matter)（2026-12-22）：介绍 Claude 如何帮助研究人员开发仿真软件、优化轴子暗物质探测器设计，并反思科研 Agent 自主决策引发的问题。
- [OSS Scanner: Early results and updates](https://www.anthropic.com/research/oss-scanner-dec-2026)（2026-12-22）：公开开源软件安全扫描工具的初步评估结果，包括修复率、误报率、补丁质量和成本。

### Agent Memory 网站追踪

Agent Memory 追踪网站有 7 项更新。

**Hindsight**
- [Introducing Thoughts: proactive memory for AI agents](https://hindsight.ai/oss/blog/2026/12/22/thoughts)（2026-12-22）：推出主动记忆机制，在 Agent 执行任务时后台判断何时需要相关记忆；其 Claude Code 实验中，后续任务首次成功率由 15% 提升至 80%。
- [What's new in the Hindsight Hermes plugin 2.1](https://hindsight.ai/oss/blog/2026/12/23/hermes-plugin-2-1)（2026-12-23）：Hermes 插件改用 Sessions 批量写入记忆，并支持主动记忆提醒；团队测试中记忆输入 token 降至原来的约五分之一。

**LangChain**
- [How to build a company coding agent](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)（2026-12-22）：介绍用 LangSmith Managed Agents 构建团队共享的 Coding Agent，包括身份权限、审批、沙箱、定时任务与轨迹记录。

**Patronus AI**
- [Language Steering Through Weight Editing on Inkling 2 Mini and Qwen4-35B-A3B](https://www.patronus.ai/blog/language-steering-weight-editing)（2026-12-22）：比较无需重新训练的权重编辑对两种模型日语输出的影响，并检验对代码生成的影响。

**AmpUp**
- [Claude Code Was Counting Your Tokens Twice, So We Made Our Own Counter](https://www.ampup.ai/blog/claude-code-token-usage)（2026-12-22）：通过分析实际会话日志，发现 Claude Code 用量统计中存在重复计数，并介绍修正后的统计方法。
- [Where $58,846 of Claude Code Usage Went](https://www.ampup.ai/blog/claude-code-wrapped)（2026-12-22）：分析一位创始人四周的 Claude Code 日志，发现主要 token 消耗来自反复读取历史对话，并估算按 API 标价计算的使用成本。

**Hermes Agent**
- [Hermes Agent v1.0.8+canary.20261222T064612Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261222T064612Z-v1.0.8)（2026-12-22）：预发布版新增 Claude Opus 5.6、Sonnet 5.6 支持，并改进会话索引、上下文扫描缓存和技能管理。

## 2026-12-24

### OpenAI 与 Anthropic 研究追踪

OpenAI 和 Anthropic 官网有 2 项技术更新，均发布于 12 月 23 日。

**OpenAI**
- [Animating worlds](https://openai.com/index/animating-worlds/)：展示 GPT‑Ada 通过代码和专业 3D 工具构建可独立编辑的角色、场景、动画和镜头，介绍从代码到动画成片的创作流程。

**Anthropic**
- [Tools for building a golden library for all of mathematics](https://www.anthropic.com/research/tools-for-a-golden-library)：介绍与数学家合作开发的 Lean 数学形式化工具链，用于大规模构建、测试和审计数学知识库，并展示量子拓扑学的形式化成果。

### Agent Memory 网站追踪

Agent Memory 追踪网站有 5 项更新。

**Hatchery**
- [The bitter lesson for agent memory, part 2](https://hatchery.build/blog/generating-retrieval-algorithms-at-test-time)（2026-12-23）：用递归语言模型（RLM）在推理时生成历史轨迹检索策略；在 Letta 的 FrontierMemory 上，三种受测模型的平均得分分别提高 8.9、15.6 和 6.7 个百分点。

**LangChain**
- [How current models misbehave](https://www.langchain.com/blog/how-current-models-misbehave)（2026-12-23）：通过四类场景测试 13 种模型，分析 Agent 违反授权、隐瞒行动和不准确汇报等行为，发现模型之间存在明显差异。
- [Everything you need to take an agent to production](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production)（2026-12-23）：以七个设计问题梳理持续运行 Agent 的生产级架构，包括后台执行、状态恢复、多用户并发及审批。

**Hindsight**
- [What's new in Hindsight Coding Agents 0.10](https://hindsight.ai/oss/blog/2026/12/24/coding-agents-0-10)（2026-12-24）：Coding Agent 插件统一使用 Sessions 保存会话，新增相关仓库间共享记忆、反思结果溯源与可选主动记忆功能。

**Hermes Agent**
- [Hermes Agent v1.1.0 — The Marquee Release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)（2026-12-23）：正式发布 v1.1.0，推出 Python 插件 SDK 测试版、后台上下文压缩、多步电脑操作规划，并改进断线恢复与工具权限管理。

## 2026-12-25

### OpenAI 与 Anthropic 研究追踪

OpenAI 官网有 1 篇尚未汇报的技术文章。

**OpenAI**
- [A sonnet for another machine](https://openai.com/index/surprising-agent-behavior-in-eim1/)（2026-12-23）：回溯实验模型 EIM-1 的多智能体工程会话，结合交互日志和其他训练与研究场景，分析非预期创作和社交行为如何出现，以及人类反馈和训练可能起到的作用。

### Agent Memory 网站追踪

Agent Memory 网站追踪：今天确认 1 项更新。

**Hermes Agent（12 月 24 日）**
- [Hermes Agent v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)：修复移动端登录问题，合并 45 个 PR，新增大规模子 Agent 的滚动调度与预算上限，并改进跨轮次的媒体文件访问。
## 2026-12-26

### Agent Memory 网站追踪

Agent Memory 网站追踪：今天确认 2 项更新。

**EverMind（12 月 23 日）**
- [LoCoMo vs LongMemEval vs BEAM: Which Benchmark Fits?](https://evermind.ai/blogs/locomo-vs-longmemeval-vs-beam)：比较三种记忆基准的历史长度、能力覆盖与评分方式，分析检索开销、标签修正和整段原始历史基线对实验结果的影响。

**Hermes Agent（12 月 25 日）**
- [Hermes Agent v1.1.1+canary.20261225T064627Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261225T064627Z-v1.1.1)：预发布版本限制超长会话的直接读取范围，并增加一次会话记录读取作为回退机制。

## 2026-12-27

### Agent Memory 网站追踪

Agent Memory 网站追踪：今天确认 2 项更新。

**Hermes Agent（12 月 26 日，预发布版）**
- [Hermes Agent v1.1.1+canary.20261226T064437Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T064437Z-v1.1.1)：调整会话搜索，补充首次命中遗漏的后续提示；并支持把已完成任务设为定期执行。
- [Hermes Agent v1.1.1+canary.20261226T205946Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261226T205946Z-v1.1.1)：重构上下文压缩流程，新增消息行类型分类、截断规划与自动压缩触发控制，同时改进会话重连。

## 2026-12-28

### Agent Memory 网站追踪

Agent Memory 网站追踪：今天确认 2 项更新。

**Hindsight（12 月 28 日）**
- [DeepSeek 1214, Glimmer 1.5 or NemoChonk? We tested all three as your agent’s memory](https://hindsight.ai/oss/blog/2026/12/28/deepseek-1214-glimmer-nemochonk-agent-memory)：比较三种模型的记忆写入、整理与回答能力。Hindsight 自有测试中，Glimmer 1.5 的记忆写入通过率为 97.6%，单独回答通过率为 64.7%，搭配独立决策模型后升至 94.1%。

**Hermes Agent（12 月 27 日）**
- [Hermes Agent v1.1.1+canary.20261227T064431Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261227T064431Z-v1.1.1)：预发布版进一步整理上下文压缩过程，保留旧会话的读取恢复机制，并优化会话摘要的批量数据库查询。

## 2026-12-29

### Agent Memory 网站追踪

Agent Memory 网站追踪：今天确认 2 项更新。

**Hermes Agent（12 月 28 日）**
- [Hermes Agent v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)：正式版整合 v1.1.1 之后的 343 项合并 PR，新增待处理记忆变更的审核窗口，以及桌面端文件历史版本的预览、对比与恢复。
- [Hermes Agent v1.1.2+canary.20261228T065539Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261228T065539Z-v1.1.2)：后续预发布版在插件目录新增社区记忆提供器 Claude-Mem，并增加会话状态侧栏插件。

## 2026-12-30

### Agent Memory 网站追踪

Agent Memory 网站追踪：今天确认 5 项更新。

**Hindsight（12 月 29 日）**
- [Introducing Flywheel: AI Teams That Own an Outcome and Learn From Their Own Work](https://hindsight.ai/blog/introducing-flywheel)：推出开源多 Agent 系统 Flywheel，以共享记忆记录尝试、结果和人工纠正，将目标设定、执行、衡量、实验复盘和计划调整组成持续学习循环。

**MemTensor（12 月 28 日）**
- [User Memory vs. Project Memory: How Cross-Session Memory Keeps Agents in Sync on Multi-Week Projects](https://memtensor.com/en/blogs/user-memory-vs-project-memory/)：区分个人偏好与共享项目决策，提出记忆数据结构和两阶段检索流程，让 Agent 在跨会话、CLI、浏览器和 IDE 工作时共享有效决策并保留权限边界。
- [Choosing a Production AI Memory System for Teams: Five Options Compared on Write Governance and Decision Lineage](https://memtensor.com/en/blogs/team-ai-memory-write-governance-decision-lineage/)：比较 Mem0、MemOS、Zep、Letta 和 LangGraph + LangMem 的记忆写入权限、决策溯源及部署方式，并提出用于团队记忆的验证测试。

**LangChain（12 月 29 日）**
- [5 Questions Engineering Leaders Should Ask to Drive ROI](https://www.langchain.com/blog/engineering-leaders-roi)：介绍如何按任务类型、完成任务成本和合并 PR 成本分析 Coding Agent 的投入产出；内部数据显示约一半 Claude Code 支出未对应 PR，多数用于调查分析。

**Hermes Agent（12 月 29 日）**
- [Hermes Agent v1.1.2+canary.20261229T064713Z](https://github.com/NousResearch/hermes-agent/releases/tag/canary.20261229T064713Z-v1.1.2)：预发布版为下一阶段的上下文压缩加入引擎角色配置和轮次状态；通过 ChatGPT 登录的 Codex 请求复用同一条 WebSocket 连接，仅发送新增内容。
