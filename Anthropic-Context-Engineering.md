# Anthropic AI Agent Context Engineering Notes

This document organizes Anthropic's representative articles on AI agents, context engineering, tool use, evaluation, and AI coding systems.

本文整理 Anthropic 官方关于 AI Agent、上下文工程、工具使用、评估体系与 AI Coding 的代表性文章，并为每篇文章补充中英文摘要，便于快速检索和后续扩展。

> Note: The publication date for `Effective Harnesses for Long-Running Agents` is marked as estimated in the original note.

## 1. Effective Context Engineering for AI Agents

- Published: September 29, 2025
- Link: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- 中文摘要：Anthropic Applied AI 团队的旗舰文章。定义了“上下文工程”概念，即从 prompt engineering 进化而来，把上下文视为稀缺资源，在有限注意力预算内组织最小、最高信噪比的 token 集合。文章覆盖四大策略：Compaction（压缩摘要）、结构化笔记（持久化记忆）、即时检索（Just-in-time retrieval）、多 Agent 架构（Sub-agent），并详细讨论系统提示设计的 “Goldilocks Zone”、工具设计的 token 效率原则，以及 Claude Code 的混合上下文模型。
- English summary: Anthropic's flagship article frames context engineering as the evolution of prompt engineering. The core idea is to treat context as a scarce resource and assemble the smallest, highest-signal token set possible. It introduces four major strategies: compaction, structured notes, just-in-time retrieval, and sub-agents, while also discussing the "Goldilocks Zone" for system prompts, token-efficient tool design, and the hybrid context model used in Claude Code.

## 2. Building Agents with the Claude Agent SDK

- Published: September 29, 2025
- Link: https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- 中文摘要：介绍 Claude Agent SDK（原 Claude Code SDK）的设计理念和实践。核心 Agent 循环是“收集上下文 → 执行动作 → 验证结果 → 重复”。文章重点解释了为什么文件系统本身就是上下文工程的一部分、Agentic Search 与 Semantic Search 的取舍、Sub-agent 在并行化与上下文隔离中的作用，以及 compact 功能如何通过自动摘要防止上下文溢出。
- English summary: This article explains the design philosophy and practical workflow of the Claude Agent SDK. Its core loop is "gather context -> act -> verify -> repeat." It highlights why filesystem structure is part of context engineering, how to choose between agentic search and semantic search, how sub-agents help with parallelism and context isolation, and how compaction prevents context overflow through automated summarization.

## 3. Effective Harnesses for Long-Running Agents

- Published: January 2026 (estimated)
- Link: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- 中文摘要：讨论长时间运行的 Agent 如何跨多个上下文窗口保持连续性。文章提出双 Agent 方案：初始化 Agent 负责设置环境与需求文件，编码 Agent 负责每个 session 的增量推进。关键实践包括使用 `claude-progress.txt` 让新 session 快速理解状态、编写覆盖面很强的需求清单防止 Agent 过早收敛，以及认识 compaction 在长期任务中的局限性。
- English summary: This piece focuses on how long-running agents maintain continuity across multiple context windows. It proposes a two-agent setup: an initialization agent that prepares the environment and requirements, and a coding agent that makes incremental progress in each session. Key practices include keeping a `claude-progress.txt` file, writing exhaustive requirement checklists, and understanding the limits of compaction for extended work.

## 4. Code Execution with MCP: Building More Efficient Agents

- Published: November 4, 2025
- Link: https://www.anthropic.com/engineering/code-execution-with-mcp
- 中文摘要：提出将 MCP 工具视为代码 API，而不是直接作为工具定义暴露给模型。文章指出两类上下文效率问题：大量工具定义会占用巨额 token，中间结果也会反复穿过模型上下文。解决方案是将 MCP Server 映射为 TypeScript 文件树，让 Agent 在代码执行环境中直接调用，从而显著降低 token 消耗。
- English summary: The article proposes treating MCP tools as code APIs rather than exposing every tool directly to the model. It targets two major context-efficiency problems: massive tool-definition overhead and repeated round-tripping of intermediate results through the model context. By mapping MCP servers into a TypeScript file tree and calling them from a code execution environment, the approach dramatically reduces token usage.

## 5. Advanced Tool Use: Dynamic Tool Discovery

- Published: November 24, 2025
- Link: https://www.anthropic.com/engineering/advanced-tool-use
- 中文摘要：介绍三个 beta 功能来实现工具的动态发现和按需加载。其中核心是 Tool Search Tool，Agent 不需要预加载全部工具定义，而是在需要时检索并加载合适工具。文章给出了显著的 token 节省与准确率提升数据，说明动态工具发现对大型工具库尤其重要。
- English summary: This article introduces three beta capabilities for dynamic tool discovery and on-demand loading. The central idea is the Tool Search Tool, which allows an agent to search for and load relevant tools only when needed instead of preloading the full tool catalog. Anthropic reports major gains in both token efficiency and tool-selection accuracy, especially for large tool libraries.

## 6. Equipping Agents for the Real World with Agent Skills

- Published: October 16, 2025
- Link: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- 中文摘要：介绍 Agent Skills 系统，即把领域知识打包为可组合、可发现的模块化文件夹。Skills 通过 Progressive Disclosure 实现渐进式上下文加载，Agent 只在需要时读取相关 `SKILL.md`，从而避免一次性占满上下文窗口。该方案已作为开放标准发布，并支持跨平台使用。
- English summary: This article presents Agent Skills, a way to package domain expertise into modular, composable, and discoverable folders. Skills enable progressive disclosure, meaning the agent reads only the relevant `SKILL.md` files when needed instead of loading everything into context at once. Anthropic positions this as an open standard that can work across platforms.

## 7. Managing Context on the Claude Developer Platform

- Published: September 29, 2025
- Link: https://www.anthropic.com/news/context-management
- 中文摘要：发布两个上下文管理能力：Context Editing 和 Memory Tool。Context Editing 会自动移除过时的工具调用与结果，减少上下文污染；Memory Tool 则提供文件系统级的持久化记忆能力。文章通过 web 搜索评估说明，上下文管理可以显著提升长流程任务的完成率并降低 token 消耗。
- English summary: Anthropic introduced two context-management features: Context Editing and the Memory Tool. Context Editing automatically removes stale tool calls and results, while the Memory Tool gives agents persistent file-based memory. The article shows that better context management can improve completion rates for long workflows while significantly reducing token usage.

## 8. Demystifying Evals for AI Agents

- Published: Not specified in this note
- Link: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- 中文摘要：Agent 评估体系的全面指南。内容涵盖评估框架选型、评估套件设计原则，以及“瑞士奶酪模型”式的多层防线方法论，包括自动化评估、生产监控、A/B 测试、人工反馈和转录审查。文章强调，评估 Agent 本质上是在评估 “harness + 模型” 的整体系统。
- English summary: This article is a practical guide to evaluating AI agents. It covers framework selection, eval-suite design principles, and a layered "Swiss cheese" methodology that combines automated evals, production monitoring, A/B testing, human feedback, and transcript review. A core message is that you are rarely evaluating just the model; you are evaluating the full harness-plus-model system.

## 9. Building Effective Agents

- Published: December 19, 2024
- Link: https://www.anthropic.com/research/building-effective-agents
- 中文摘要：Anthropic 关于 Agent 构建的经典基础文章。核心观点是，成功的 Agent 系统通常依赖简单且可组合的模式，而不是复杂框架。文中系统介绍了 Prompt Chaining、Routing、Parallelization、Orchestrator-Worker 等设计模式，以及工具设计中的 prompt engineering 最佳实践。
- English summary: This is Anthropic's foundational article on agent design. Its main argument is that the most effective agents are usually built from simple, composable patterns rather than heavyweight frameworks. It explains key patterns such as prompt chaining, routing, parallelization, and orchestrator-worker design, along with best practices for tool-oriented prompt engineering.

## 10. Quantifying Infrastructure Noise in Agentic Coding Evals

- Published: February 5, 2026
- Link: https://www.anthropic.com/engineering/infrastructure-noise
- 中文摘要：文章揭示了基础设施配置对 Agent 编码评测结果的显著影响。研究发现，仅硬件资源差异就可能带来数个百分点的分数波动，甚至超过顶级模型之间的真实差距。因此，作者建议对接近的排行榜结果保持谨慎，并把基础设施稳定性视为 eval 设计的一部分。
- English summary: This article shows that infrastructure configuration can materially distort agentic coding benchmark results. Anthropic found that hardware differences alone can shift scores by several percentage points, sometimes larger than the gap between top models. The practical implication is that close leaderboard results should be treated cautiously, and infrastructure stability should be considered part of the eval design.
