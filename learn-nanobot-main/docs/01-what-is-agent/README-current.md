# 01 - 什么是 AI Agent（当前项目校准版）

> **本章目标**：理解 AI Agent 的核心概念、与 LLM 的本质区别、Planning / Memory / Tool Use 三要素、ReAct 工作方式，并用当前 nanobot 源码中的真实实现来建立面试表达。

---

## 目录

- [1.1 AI Agent 的定义](#11-ai-agent-的定义)
- [1.2 LLM vs AI Agent：本质区别](#12-llm-vs-ai-agent本质区别)
- [1.3 Agent 核心三要素](#13-agent-核心三要素)
- [1.4 ReAct 框架详解](#14-react-框架详解)
- [1.5 Agent 工作流程](#15-agent-工作流程)
- [1.6 主流 Agent 框架对比](#16-主流-agent-框架对比)
- [1.7 在 nanobot 中如何落地](#17-在-nanobot-中如何落地)
- [1.8 面试话术](#18-面试话术)
- [1.9 面试常考点总结](#19-面试常考点总结)
- [1.10 练习题与思考题](#110-练习题与思考题)

---

## 1.1 AI Agent 的定义

### 什么是 AI Agent？

**AI Agent（智能体 / 智能代理）** 是一个以大语言模型（LLM）为推理核心，能够接收外部输入、维护上下文、选择工具、执行动作，并根据结果继续迭代的系统。

用一句话概括：

> **AI Agent = LLM（推理核心）+ Context（上下文）+ Memory（记忆）+ Tools（工具）+ Loop（执行循环）**

如果说 LLM 像一个会思考和表达的大脑，那么 Agent 是把这个大脑放进一个可行动的系统里：它有输入通道，有记忆，有工具，有执行边界，也有失败后的重试和收敛机制。

### 形象类比

想象一个可靠的工程助理：

| 角色能力 | AI Agent 中的对应 |
|---|---|
| 大脑 | LLM Provider，如 OpenAI、Anthropic、DeepSeek、Gemini |
| 工作台 | Session / Context，保存当前任务上下文 |
| 记事本 | Memory，保存长期事实和历史摘要 |
| 工具箱 | Tool Registry，统一管理文件、Shell、Web、MCP、Cron、SubAgent 等工具 |
| 沟通窗口 | Channels，如 CLI、WebSocket、Telegram、Discord、飞书、钉钉等 |
| 调度员 | AgentLoop / AgentRunner，负责消息消费、模型调用、工具执行和回复发送 |

### 技术定义

从系统角度看，AI Agent 至少包含四个能力：

1. **感知**：接收用户消息、平台事件、定时任务、心跳唤醒等输入。
2. **推理**：由 LLM 根据上下文判断下一步行动。
3. **行动**：调用工具、访问文件、搜索网页、执行命令、发送消息、创建子任务。
4. **记忆**：把会话、总结、长期偏好和项目事实持久化下来。

在当前 nanobot 中，这四个能力分别对应：

```text
感知       Channels / MessageBus / Cron / Heartbeat
推理       LLMProvider / AgentRunner
行动       ToolRegistry / ToolLoader / MCPToolWrapper
记忆       SessionManager / MemoryStore / Consolidator / Dream
```

---

## 1.2 LLM vs AI Agent：本质区别

这是面试中最常见的问题之一：**LLM 和 Agent 到底有什么区别？**

### 核心区别一览表

| 维度 | LLM | AI Agent |
|---|---|---|
| 本质 | 文本/多模态生成模型 | 围绕模型构建的执行系统 |
| 输入输出 | 主要是 prompt 到 response | 消息、上下文、工具结果、事件流共同驱动 |
| 记忆 | 主要依赖上下文窗口 | 短期 Session + 长期文件记忆 + 历史归档 |
| 行动能力 | 只能生成调用意图 | 系统真正执行工具调用 |
| 工作方式 | 一问一答或多轮聊天 | 观察、推理、行动、反馈的循环 |
| 错误处理 | 模型自身无法保证执行结果 | 框架可捕获工具错误、重试、压缩上下文、限制迭代 |
| 工程边界 | 模型 API | Provider、Channel、Tool、Session、Security、Config 等完整边界 |

### 形象对比

```text
LLM:
用户: "帮我查看项目里有哪些测试失败"
LLM: "你可以运行 pytest，然后查看错误日志..."

Agent:
用户: "帮我查看项目里有哪些测试失败"
Agent:
  1. 判断需要运行测试
  2. 调用 shell 工具执行 pytest
  3. 读取失败输出
  4. 总结失败测试和可能原因
  5. 必要时继续读取相关源码
```

LLM 只能告诉你“该怎么做”，Agent 可以在受控边界内真的去做。

### 面试回答模板

> "LLM 本质上是一个生成模型，它负责理解和生成内容；AI Agent 是围绕 LLM 搭建的可执行系统。Agent 会把 LLM 的推理能力和上下文管理、工具调用、长期记忆、消息通道结合起来，让模型不仅能回答问题，还能分步骤完成任务。以 nanobot 为例，AgentLoop 接收消息，AgentRunner 调用模型并处理工具循环，ToolRegistry 执行真实操作，MemoryStore 和 SessionManager 负责记忆与上下文，这些模块共同构成了 Agent。"

---

## 1.3 Agent 核心三要素

传统讲法常把 Agent 概括为：

```text
Planning + Memory + Tool Use
```

在当前 nanobot 中，这三个概念仍然成立，但实现方式更工程化。

### 1.3.1 Planning（规划）

**Planning** 指 Agent 将复杂任务拆成可执行步骤，并根据工具反馈调整下一步行动。

nanobot 没有单独实现复杂的任务图编排引擎，而是把规划交给 LLM，在 `AgentRunner` 的多轮循环中完成：

```text
用户目标
  -> 构建 messages + tools
  -> LLM 判断是否需要工具
  -> 执行工具
  -> 工具结果加入上下文
  -> LLM 继续判断
  -> 直到生成最终回答或达到迭代上限
```

这种设计的优点是简单、灵活；缺点是规划质量高度依赖模型能力和提示词约束。

### 1.3.2 Memory（记忆）

**Memory** 指 Agent 在当前上下文之外保存信息的能力。当前 nanobot 的记忆系统已经不是早期文档里简单的 `MEMORY.md + HISTORY.md` 双文件模型，而是更细的组合：

| 文件/模块 | 作用 | 当前状态 |
|---|---|---|
| `memory/MEMORY.md` | 长期事实、用户偏好、项目关键信息 | 当前主长期记忆文件 |
| `memory/history.jsonl` | 历史归档，每条记录带 cursor | 当前主历史文件 |
| `memory/HISTORY.md` | 旧版历史文件 | 仅作为 legacy 迁移来源 |
| `SOUL.md` | Agent 的身份/人格层指导 | 模板文件 |
| `USER.md` | 用户画像与偏好 | 模板文件 |
| `HEARTBEAT.md` | 心跳唤醒时的行为说明 | 模板文件 |
| `SessionManager` | 当前会话短期历史 | 管理上下文窗口 |
| `Consolidator` | 会话超预算时做轻量归档 | 写入 `history.jsonl` |
| `Dream` | 定时两阶段长期记忆整理 | 分析历史并编辑记忆文件 |

当前实现的核心思想：

```text
短期上下文:
  当前 Session 中的消息，由 SessionManager 管理

历史归档:
  超出上下文预算的内容，由 Consolidator 摘要到 history.jsonl

长期记忆:
  Dream 定时读取 history.jsonl，分析哪些内容值得沉淀，再编辑 MEMORY.md / USER.md 等文件
```

### 1.3.3 Tool Use（工具使用）

**Tool Use** 是 Agent 区别于普通聊天机器人的关键能力。

当前 nanobot 的工具系统由 `ToolLoader` 自动发现工具类，再注册到 `ToolRegistry`。工具既包括内置工具，也包括 MCP Server 暴露的外部工具。

常见工具类型：

| 工具类型 | 当前项目中的例子 |
|---|---|
| 文件工具 | filesystem / notebook / file state |
| Shell 工具 | exec |
| Web 工具 | web / search |
| 消息工具 | message |
| 定时任务 | cron |
| 后台任务 | spawn / subagent |
| 图像能力 | image_generation |
| 自修改/维护 | self / MyTool |
| 长任务 | long_task |
| 外部生态 | MCP tools / resources / prompts |

工具调用流程：

```text
1. ToolLoader 发现并注册工具
2. ToolRegistry 输出工具定义给 LLM
3. LLM 生成 tool call
4. AgentRunner 校验参数并调用 ToolRegistry
5. Tool 执行真实操作
6. 工具结果作为 tool message 回到模型上下文
```

---

## 1.4 ReAct 框架详解

### 什么是 ReAct？

**ReAct = Reasoning + Acting**，即“边推理边行动”。

传统问答模式是：

```text
Question -> Answer
```

ReAct 模式是：

```text
Question
  -> Thought
  -> Action
  -> Observation
  -> Thought
  -> Action
  -> Observation
  -> Final Answer
```

### 在 nanobot 中的体现

nanobot 的 `AgentRunner` 就是 ReAct 思想的工程实现：

```text
AgentRunner.run()
  -> provider.chat(...)
  -> 如果模型返回工具调用:
       before_execute_tools hook
       ToolRegistry.prepare_call()
       Tool.execute()
       after_execute_tools hook
       工具结果加入 messages
       继续下一轮
  -> 如果模型返回最终文本:
       输出给 channel
```

注意：当前实现不会要求模型显式输出 `Thought:` 这种文本格式，而是通过 provider 的 tool call 协议和框架循环来承载 “Reasoning + Acting”。

### ReAct 的工程价值

| 价值 | 说明 |
|---|---|
| 可插入工具 | 每一步都可以选择工具，而不是一次性生成答案 |
| 可观察执行结果 | 工具返回值会进入下一轮上下文 |
| 可失败重试 | 工具错误可以被模型看到并调整策略 |
| 可限制风险 | 框架可以设置最大迭代次数、工具权限和执行边界 |

---

## 1.5 Agent 工作流程

以当前 nanobot 的一条用户消息为例：

```text
1. Channel 接收消息
   Telegram / Discord / WebSocket / CLI / Cron / Heartbeat

2. 消息进入 MessageBus
   InboundMessage(channel, sender_id, chat_id, content, metadata)

3. AgentLoop 消费消息
   构建 session_key
   读取 Session 历史
   构建系统上下文

4. AgentRunner 开始模型循环
   调用 Provider
   检查 tool calls
   执行工具
   汇总工具结果

5. 上下文与记忆处理
   SessionManager 保存短期消息
   Consolidator 在需要时归档历史
   Dream 定时整理长期记忆

6. 输出回复
   OutboundMessage 发布到 MessageBus
   ChannelManager 路由回对应平台
```

核心数据结构：

```text
InboundMessage:
  channel
  sender_id
  chat_id
  content
  metadata
  session_key_override

OutboundMessage:
  channel
  chat_id
  content
  media
  metadata
  buttons
```

---

## 1.6 主流 Agent 框架对比

| 框架 | 定位 | 优点 | 适合学习的点 |
|---|---|---|---|
| nanobot | 轻量 Agent 运行时 + 多平台接入 | 结构清晰，工程边界完整，适合读源码 | Agent loop、工具注册、Channel 适配、记忆压缩 |
| LangChain | 大型 LLM 应用开发生态 | 组件丰富，生态成熟 | RAG、链式调用、工具生态 |
| AutoGPT | 自主任务实验框架 | 目标驱动、自主循环明显 | 长任务、自动规划、失败恢复 |
| CrewAI | 多 Agent 协作框架 | 角色分工清晰 | 多 Agent 协作和任务分派 |
| OpenAI Agents SDK | Provider 官方 Agent SDK | API 贴近模型能力 | 函数调用、运行时追踪、生产集成 |

面试中不建议只说“某框架更好”，更好的说法是：

> "我会按场景选择。学习 Agent 基础运行机制，nanobot 更适合，因为它的 Channel、AgentLoop、AgentRunner、ToolRegistry、Memory 都能在源码里直接看到；如果是生产级 RAG 或复杂生态集成，LangChain 的组件会更多；如果重点是多角色协作，CrewAI 更贴近问题。"

---

## 1.7 在 nanobot 中如何落地

当前 nanobot 的核心不是单一文件，而是一组边界明确的模块：

```text
nanobot/
├── agent/
│   ├── loop.py          # 消息消费、上下文构建、会话协调
│   ├── runner.py        # LLM + tool call 循环
│   ├── memory.py        # MemoryStore / Consolidator / Dream
│   ├── subagent.py      # 后台子 Agent
│   └── tools/           # 内置工具与 MCP 包装
├── bus/
│   ├── events.py        # InboundMessage / OutboundMessage
│   └── queue.py         # MessageBus 双队列
├── channels/            # 多平台适配器
├── providers/           # LLM Provider 抽象与实现
├── session/             # 会话历史与压缩
├── cron/                # 定时任务服务
├── heartbeat/           # 心跳唤醒服务
├── config/              # Pydantic 配置 schema
└── cli/                 # nanobot 命令行入口
```

### 当前项目的关键变化

和早期学习材料相比，当前项目已经有这些变化：

| 早期说法 | 当前实际 |
|---|---|
| `HISTORY.md` 是主历史文件 | 主历史文件是 `memory/history.jsonl` |
| `MemoryConsolidator` | 当前是 `Consolidator` + `Dream` |
| `save_memory` 虚拟工具主导记忆 | Dream 两阶段分析并通过受限工具编辑记忆文件 |
| `nanobot.yml` | 当前主配置是 `config.json`，由 Pydantic schema 管理 |
| 顶层 `mcp_servers` | 当前是 `tools.mcp_servers` / JSON alias `mcpServers` |
| 只包装 MCP tools | 当前还包装 MCP resources 和 prompts |

---

## 1.8 面试话术

### 话术一：30 秒解释什么是 AI Agent

> "AI Agent 是围绕大语言模型构建的可执行系统。LLM 负责理解和推理，Agent 框架负责上下文、工具、记忆、消息通道和执行循环。它和普通聊天模型的区别在于：Agent 不只是回答，还能调用工具、观察结果、继续迭代，直到任务完成。"

### 话术二：用 nanobot 解释 Agent 架构

> "以 nanobot 为例，Channel 把 Telegram、Discord、WebSocket 等平台消息统一成 InboundMessage，MessageBus 解耦输入输出，AgentLoop 负责取消息和构建上下文，AgentRunner 负责 LLM 与工具调用循环，ToolRegistry 统一执行文件、Shell、Web、MCP、Cron、Spawn 等工具，MemoryStore、SessionManager、Consolidator 和 Dream 负责短期上下文与长期记忆。这个结构基本覆盖了 Agent 系统的核心工程问题。"

### 话术三：Agent 的难点是什么

> "Agent 的难点不只是让模型调用工具，而是把工具调用放进可靠的运行时里。要处理工具参数校验、权限边界、上下文爆炸、记忆质量、失败重试、并发任务、平台差异和安全风险。nanobot 的价值就在于它把这些边界拆成了比较清晰的模块，适合从源码理解 Agent 工程化。"

---

## 1.9 面试常考点总结

### 高频考点清单

| 考点 | 你需要能说明白 |
|---|---|
| LLM vs Agent | 模型能力和系统能力的区别 |
| ReAct | 推理和行动交替循环 |
| Tool Calling | LLM 产生调用意图，框架执行真实工具 |
| Memory | 短期 Session、历史归档、长期记忆的区别 |
| Context 压缩 | 为什么需要 Consolidator |
| 长期记忆更新 | Dream 如何从 history.jsonl 中提炼长期记忆 |
| Channel 适配 | 不同平台如何统一为 InboundMessage |
| MCP | 外部工具协议如何被包装成内部 Tool |
| 安全边界 | 工具权限、文件范围、SSRF、命令执行风险 |

### 必须能回答的 5 个问题

1. LLM 和 AI Agent 的本质区别是什么？
2. ReAct 为什么适合 Agent？
3. Agent 的记忆系统为什么不能只依赖上下文窗口？
4. nanobot 的消息从 Channel 到 AgentRunner 再到 Channel 是怎么流动的？
5. 当前 nanobot 的 `MEMORY.md`、`history.jsonl`、`Consolidator`、`Dream` 分别负责什么？

---

## 1.10 练习题与思考题

### 基础题

1. 用一句话解释 AI Agent。
2. 列出 Agent 的三个核心能力。
3. 说明 ReAct 中 Observation 的作用。
4. 解释为什么工具调用需要框架执行，而不是 LLM 自己执行。

### 进阶题

1. 如果工具执行失败，Agent 应该如何把失败反馈给模型？
2. 为什么 `history.jsonl` 比单纯追加 `HISTORY.md` 更适合程序处理？
3. Dream 这种定时整理长期记忆的设计有什么好处？
4. 多平台 Channel 为什么要先统一成 `InboundMessage`？

### 思考题

1. Agent 的长期记忆应该完全自动更新，还是需要用户确认？
2. 如果一个 Agent 能执行 Shell 命令，需要哪些安全边界？
3. SubAgent 适合解决什么问题？为什么不能无限递归创建？

---

## 本章小结

```text
AI Agent = LLM + Context + Memory + Tools + Loop

LLM:
  负责理解、推理、生成

Agent Runtime:
  负责消息、工具、记忆、会话、安全和执行边界

nanobot 当前实现:
  Channel -> MessageBus -> AgentLoop -> AgentRunner -> ToolRegistry
                         -> SessionManager / Consolidator / Dream
```

> 面试记忆点：不要把 Agent 讲成“更聪明的 Chatbot”。Agent 的核心是一个可执行系统，LLM 只是其中的推理核心。

