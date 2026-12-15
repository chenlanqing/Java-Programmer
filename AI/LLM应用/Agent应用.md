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