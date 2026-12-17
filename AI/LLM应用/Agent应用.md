# Agent 应用开发难点

## 1. 状态持久化、长程执行与复杂编排

简单的 while 循环只适合跑 3~5 步的短任务。一旦 Agent 需要执行几十分钟，或者中间需要等用户审批，就必须引入后端级的架构思维：
1. 持久化执行（Durable Execution）与断点恢复
- 痛点：Agent 跑了 15 步，第 16 步调外部 Tool 超时挂了，或者需要人类审批（Human-in-the-loop）等 2 小时，内存里的上下文不能丢。
2. 控制流与多智能体（Multi-Agent）边界
- 不要迷信“全自主 Multi-Agent 自由讨论”，生产中 80% 都需要确定性工作流（Workflow）与自主 Agent 的混合体。
- 研究 Sub-agent（子智能体隔离）、Handoff（状态移交） 以及如何防止多 Agent 陷入死循环（Deadlock / Infinite Loop）和 Token 爆炸。

## 2. Context Engineering（上下文工程）与记忆架构

Prompt Engineering 正在演进为 Context Engineering。模型能不能干好活，取决于你在每一步塞进 Context Window 里的信息质量
1. 上下文腐烂（Context Rot）与压缩策略
- 当 Agent 执行 20 轮 ToolCall 后，历史记录里充满了冗长的 JSON 返回值（比如查数据库返回了 500 行）。模型注意力会被稀释，准确率暴跌；
- 学习实现 Context Compaction（上下文压缩/摘要）、Tool Output 截断与按需加载（类似文件系统指针，只把摘要和文件路径放进 Context，需要时再读）、Sliding Window（滑动窗口）

2. 分层记忆系统（Memory Architecture）
- 区分 Working Memory（当前任务状态/Scratchpad）、Episodic Memory（历史交互经验，类似用户偏好） 和 Semantic Memory（知识库/RAG）

## 3. 生产级工程化护城河

1. Tool Call 的幂等性、事务与回滚
- LLM 经常会在不确定时重复调用同一个 Tool，或者参数幻觉。
- 如何设计 Tool 接口的幂等性校验？如果 Agent 连续执行了 A（扣款）和 B（发货），B 失败了怎么补偿（Saga 模式 / 预检查 Dry-run 模式）？

2. 沙箱隔离与安全护栏（Sandboxing & Guardrails）
- 如果你的 Agent 支持 Code Interpreter（生成并执行 Python/SQL/Shell）或操作浏览器，绝对不能直接在宿主机跑。
- 了解基于 Docker / Firecracker / E2B 的轻量级沙箱隔离方案；以及输入输出的敏感词/Prompt 注入拦截（Input/Output Guardrails）

3. 可观测性（Observability）
- 把 Gateway 与 OpenTelemetry / Langfuse / Arize Phoenix 打通。
- 不仅要看 HTTP 状态码，还要能追踪每一轮推理的 Trace 树：耗时分布（TTFT 首字延迟 vs 生成耗时）、每步 Token 消耗、Tool 执行失败率。

4. 评估体系（Evals）：改了一行 System Prompt 或换了个新模型，怎么知道整体能力是变强了还是退化了（Regression）？

## 4. 性能、延迟与成本架构

1. Model Routing（模型路由）：意图识别/简单格式转换走小模型或本地模型（如 Qwen-7B / Haiku / Flash），复杂规划和代码生成才路由给旗舰模型（Claude Sonnet / GPT-4o / DeepSeek-R1）

2. Prompt Caching（提示词缓存）与 Semantic Cache（语义缓存）：大量系统提示词、Tool 定义和长文档在多轮对话中是重复的，利用好大模型厂商的 Prompt Caching 机制可以直接降低 50%~90% 的成本和首字延迟

3. 异步并发与流式交互

# Agent 架构

- [17 Agent 架构实现](https://github.com/FareedKhan-dev/all-agentic-architectures)
- [从0 实现 17 种 Agent 架构](https://mp.weixin.qq.com/s/5f0I2apY4oFsHrttANBOJg)


# Loop

# 提示词

# 设计模式


# Function Call

# Memory

# 意图识别


# RAG

# MCP

# SKILLS

# 状态机

# Multi-Agent

# 权限


# 沙箱

- [Anthropic: Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing)
- [Anthropic: How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude)

# 插件

Plugin：本质扩展 Agent 的能力，让 Agent 可以使用外部工具、业务服务或第三方能力；

注意：Plugin 不一定都是 Tool。Plugin 可以包含多个 Tool，也可以包含配置、资源、生命周期扩展等能力；

## 底层实现

把 Plugin 系统拆分为四个核心模块：
1. Plugin Definition：插件定义。
2. Plugin Registry：插件注册中心。
3. Plugin Loader：插件加载器。
4. Plugin Executor：插件执行器

# Hook

拦截 Agent 生命周期中的特定事件，在某个执行节点执行自定义逻辑

## Plugin 与 Hook 的区别

核心区别：Plugin 是能力扩展，Hook 是生命周期扩展。

# Agent 与 CLI

- [CLI-Anything: 让所有软件都能被 Agent 驱动](https://github.com/HKUDS/CLI-Anything)
- [为什么都做 CLI](https://mp.weixin.qq.com/s/46wmaOdXD8gWQzD0BXII1A) 


# 定时工具

# 评测

# 可观测