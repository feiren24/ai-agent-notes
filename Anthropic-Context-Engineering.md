📋 Anthropic 官方网站 AI Agent 上下文工程相关文章清单
1. Effective Context Engineering for AI Agents（核心文章）
发布日期： 2025年9月29日
链接： https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
摘要： Anthropic Applied AI 团队的旗舰文章。定义了"上下文工程"概念——从 prompt engineering 进化而来，核心是将上下文视为稀缺资源，在有限的注意力预算内找到最小、最高信噪比的 token 集合。涵盖四大策略：Compaction（压缩摘要）、结构化笔记（持久化记忆）、即时检索（Just-in-time retrieval）、多Agent架构（Sub-agent）。详细讨论了系统提示设计的"Goldilocks Zone"、工具设计的 token 效率原则、以及 Claude Code 的混合上下文模型。
2. Building Agents with the Claude Agent SDK
发布日期： 2025年9月29日
链接： https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
摘要： 介绍 Claude Agent SDK（原 Claude Code SDK）的设计理念和实践。核心 Agent 循环为"收集上下文 → 执行动作 → 验证结果 → 重复"。详细讲解文件系统即上下文工程（文件夹结构就是上下文组织方式）、Agentic Search vs Semantic Search 的取舍、Sub-agent 的两大用途（并行化和上下文隔离）、以及 compact 功能如何自动摘要防止上下文溢出。
3. Effective Harnesses for Long-Running Agents
发布日期： 2026年1月（推测）
链接： https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
摘要： 解决长时间运行 Agent 跨多个上下文窗口的持续性问题。提出双Agent解决方案：初始化Agent（设置环境和需求文件）+ 编码Agent（每个session做增量进展）。关键洞察包括：使用 claude-progress.txt 文件让新 session 快速理解工作状态、编写全面的功能需求清单（200+条）防止 Agent "一次性完成"的冲动、以及 compaction 的局限性。
4. Code Execution with MCP: Building More Efficient Agents
发布日期： 2025年11月4日
链接： https://www.anthropic.com/engineering/code-execution-with-mcp
摘要： 提出将 MCP 工具作为代码 API 而非直接工具调用的革命性模式。解决两大上下文效率问题：工具定义占用大量 token（数百个工具可达10万+ token）、中间结果反复经过模型上下文。通过将 MCP Server 映射为 TypeScript 文件树，让 Agent 通过代码执行环境直接调用，实测 token 消耗从15万降至2千（减少98.7%）。
5. Advanced Tool Use: Dynamic Tool Discovery
发布日期： 2025年11月24日
链接： https://www.anthropic.com/engineering/advanced-tool-use
摘要： 引入三个新的 beta 功能实现工具的动态发现和按需加载。核心是 Tool Search Tool——Agent 不再预加载所有工具定义，而是按需搜索和加载。实测对比：传统方式消耗122,800 token，Tool Search Tool 仅用8,500 token（节省85%）。Opus 4.5 在大型工具库上的准确率从79.5%提升到88.1%。
6. Equipping Agents for the Real World with Agent Skills
发布日期： 2025年10月16日
链接： https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
摘要： 介绍 Agent Skills 系统——将领域专业知识打包为可组合、可发现的模块化文件夹。Skills 实现渐进式上下文加载（Progressive Disclosure），Agent 只在需要时读取相关 SKILL.md 文件，避免一次性占满上下文窗口。已作为开放标准发布（agentskills.io），支持跨平台使用。
7. Managing Context on the Claude Developer Platform
发布日期： 2025年9月29日
链接： https://www.anthropic.com/news/context-management
摘要： 发布两个上下文管理新功能：Context Editing（自动清理过时的工具调用和结果）和 Memory Tool（文件系统级的持久化记忆工具）。在100轮 web 搜索评估中，Context Editing 使原本会因上下文耗尽而失败的工作流成功完成，同时减少84%的 token 消耗。Memory Tool 允许 Agent 创建、读取、更新持久化文件。
8. Demystifying Evals for AI Agents
链接： https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
摘要： Agent 评估体系的全面指南。涵盖评估框架选型（Harbor、Promptfoo 等）、评估套件的设计原则、"瑞士奶酪模型"的多层评估方法论（自动化评估 + 生产监控 + A/B 测试 + 人工反馈 + 转录审查）。强调评估 Agent 实际上是在评估"harness + 模型"的整体系统。
9. Building Effective Agents（经典基础文章）
发布日期： 2024年12月19日
链接： https://www.anthropic.com/research/building-effective-agents
摘要： Anthropic 关于 Agent 构建的基础性文章。核心观点：最成功的实现使用简单可组合的模式而非复杂框架。详细介绍了 Prompt Chaining、Routing、Parallelization、Orchestrator-Worker 等 Agentic 设计模式，以及工具设计的 prompt engineering 最佳实践。
10. Quantifying Infrastructure Noise in Agentic Coding Evals
发布日期： 2026年2月5日
链接： https://www.anthropic.com/engineering/infrastructure-noise
摘要： 揭示基础设施配置对 Agent 编码基准测试的重大影响。发现仅硬件资源差异就能造成6个百分点的分数波动，这甚至超过了顶级模型之间的排名差距。建议排行榜差距低于3个百分点时应持怀疑态度。
