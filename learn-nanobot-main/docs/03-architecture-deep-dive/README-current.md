# 03 - 架构深入解析（当前项目校准版）

> **本章目标**：基于当前 `nanobot-main` 源码，理解 nanobot 的真实架构分层、核心模块协作、消息数据流、记忆与会话体系、工具与 MCP 集成方式，以及适合面试表达的设计模式。

---

## 目录

- [3.1 整体架构概览](#31-整体架构概览)
- [3.2 当前真实分层](#32-当前真实分层)
- [3.3 核心模块详解](#33-核心模块详解)
- [3.4 完整消息处理流程](#34-完整消息处理流程)
- [3.5 记忆与会话架构](#35-记忆与会话架构)
- [3.6 工具与 MCP 架构](#36-工具与-mcp-架构)
- [3.7 长期运行能力：Cron、Heartbeat、SubAgent](#37-长期运行能力cronheartbeatsubagent)
- [3.8 关键设计模式](#38-关键设计模式)
- [3.9 架构对比](#39-架构对比)
- [3.10 面试高频题](#310-面试高频题)
- [3.11 本章总结](#311-本章总结)

---

## 3.1 整体架构概览

当前 nanobot 可以理解为一个围绕 `AgentLoop` 和 `AgentRunner` 构建的 Agent Runtime。

```text
┌─────────────────────────────────────────────────────────────┐
│                    用户入口 / Runtime                       │
│  CLI  WebUI  Gateway  Telegram  Discord  Slack  Feishu ...  │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                       Channel 层                             │
│  BaseChannel / ChannelManager / Channel Registry             │
│  把平台消息统一成 InboundMessage，把回复发回对应平台           │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                       MessageBus 层                          │
│  inbound queue + outbound queue                              │
│  解耦 Channel 与 Agent 核心                                   │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                       Agent Core 层                          │
│  AgentLoop                                                    │
│  ├── SessionManager                                           │
│  ├── MemoryStore / Consolidator / Dream                       │
│  ├── SubagentManager                                          │
│  └── AgentRunner                                              │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                    Provider / Tool 层                        │
│  LLMProvider                  ToolRegistry                    │
│  OpenAI / Anthropic / ...     Built-in Tools / MCP / Skills   │
└─────────────────────────────────────────────────────────────┘
```

一句话：

> **Channel 负责接入平台，MessageBus 负责解耦，AgentLoop 负责协调，AgentRunner 负责模型与工具循环，Memory/Session 负责上下文，Provider/Tool 负责外部能力。**

---

## 3.2 当前真实分层

早期文档常把 nanobot 简化为五层架构，这个理解仍然有帮助，但当前源码更适合按“运行时职责”分成七层：

| 层级 | 代表模块 | 职责 |
|---|---|---|
| 入口层 | `cli/commands.py`、`webui/`、`api/` | 启动 CLI、Gateway、WebUI、HTTP/WebSocket 服务 |
| Channel 层 | `channels/` | 适配 Telegram、Discord、飞书、钉钉、Email、WebSocket 等平台 |
| Bus 层 | `bus/events.py`、`bus/queue.py` | 统一消息结构与异步队列 |
| Agent 编排层 | `agent/loop.py` | 会话、上下文、状态机、工具上下文、回复组装 |
| 执行循环层 | `agent/runner.py` | LLM 调用、tool call 执行、streaming、checkpoint |
| 能力层 | `agent/tools/`、`providers/`、`skills/` | Provider、内置工具、MCP、Skills |
| 持久化/后台层 | `session/`、`agent/memory.py`、`cron/`、`heartbeat/` | 会话、历史、长期记忆、定时任务、心跳 |

### 重要变化

和旧学习材料相比，当前架构需要更新这些认知：

| 旧理解 | 当前实际 |
---|---|
| `MemoryStore = MEMORY.md + HISTORY.md` | `MemoryStore = MEMORY.md + history.jsonl + SOUL.md + USER.md` |
| `MemoryConsolidator` | 当前是 `Consolidator` 和 `Dream` 两套机制 |
| `save_memory` 虚拟工具 | 当前长期记忆主线是 Dream 两阶段处理 |
| `nanobot.yml` 配置驱动 | 当前是 Pydantic `config.json` |
| 手动注册 Channel | 当前内置 channel 通过 `pkgutil` 扫描，外部插件通过 entry_points |
| MCP 只包装 tools | 当前还包装 MCP resources 和 prompts |

---

## 3.3 核心模块详解

### 3.3.1 AgentLoop：智能体编排器

文件：`nanobot/agent/loop.py`

`AgentLoop` 是当前项目最重要的编排模块。它不只是“从队列取消息然后调用模型”，还负责很多产品层和运行时层的协调。

核心职责：

| 职责 | 说明 |
|---|---|
| 消费消息 | 从 `MessageBus.inbound` 中取 `InboundMessage` |
| 会话定位 | 根据 `channel:chat_id` 或 override 构造 session key |
| 工具注册 | 通过 `ToolLoader` 注册默认工具 |
| MCP 连接 | 启动时连接 `tools.mcp_servers` |
| 上下文构建 | 组装系统提示词、记忆、历史、用户消息 |
| 状态机处理 | restore / compact / command / build / run / save / respond |
| 并发控制 | 按 session 管理任务取消、pending turn、runtime checkpoint |
| 子 Agent 管理 | 创建并维护 `SubagentManager` |
| 记忆协调 | 调用 `Consolidator` 和 `Dream` |
| 输出组装 | 构造 `OutboundMessage` 发送到 bus |

简化流程：

```text
AgentLoop.run()
  -> consume_inbound()
  -> _dispatch(msg)
  -> _process_message(msg)
  -> 状态机:
       restore
       compact
       command
       build
       run
       save
       respond
```

面试重点：

> AgentLoop 是“产品运行时编排层”，它把消息、会话、记忆、工具、Provider、SubAgent、Cron、Heartbeat 这些系统能力串起来。

### 3.3.2 AgentRunner：ReAct 执行器

文件：`nanobot/agent/runner.py`

`AgentRunner` 是纯执行循环模块，尽量不关心产品层逻辑。它接收 `AgentRunSpec`，负责调用 Provider、执行工具，并返回 `AgentRunResult`。

核心职责：

| 职责 | 说明 |
|---|---|
| 调用模型 | `provider.chat_with_retry()` 或 streaming 接口 |
| 工具判断 | 检查 LLM response 是否要求执行工具 |
| 工具执行 | 调用 `ToolRegistry.prepare_call()` 和 `Tool.execute()` |
| 工具结果管理 | 截断、持久化、预算控制、microcompact |
| Hook 生命周期 | before/after iteration、before/after tools、stream 等 |
| Streaming | 处理普通流式输出和 reasoning delta |
| Checkpoint | 工具前后保存运行状态，支持恢复 |
| 安全反馈 | 对 SSRF、workspace boundary 等错误分类反馈 |
| 迭代限制 | 达到 max_iterations 后生成终止消息 |

核心循环：

```text
for iteration in range(max_iterations):
    调用 LLM
    if response.should_execute_tools:
        写入 assistant tool_calls
        执行 tools
        写入 tool results
        continue
    else:
        返回最终内容
```

面试重点：

> AgentRunner 是 ReAct 的工程实现。它不要求模型显式输出 Thought/Action，而是通过模型原生 tool call 协议完成“推理 -> 行动 -> 观察 -> 再推理”的循环。

### 3.3.3 MessageBus：异步双队列

文件：`nanobot/bus/queue.py`、`nanobot/bus/events.py`

MessageBus 非常小，但架构意义很大。

```python
inbound: asyncio.Queue[InboundMessage]
outbound: asyncio.Queue[OutboundMessage]
```

它解决的问题：

| 问题 | MessageBus 的作用 |
|---|---|
| 多平台输入 | 所有 Channel 都 publish inbound |
| 输出路由 | Agent 只 publish outbound，不直接调用平台 API |
| 异步解耦 | Channel 和 AgentLoop 可以独立运行 |
| 可测试性 | 可以直接构造消息测试 Agent 核心 |

默认 session key：

```text
InboundMessage.session_key = session_key_override or f"{channel}:{chat_id}"
```

### 3.3.4 ChannelManager：平台适配协调器

文件：`nanobot/channels/manager.py`

`ChannelManager` 负责：

- 通过 `channels.registry.discover_all()` 发现内置和插件 Channel。
- 根据配置启用 Channel。
- 启动/停止所有 Channel。
- 消费 `MessageBus.outbound` 并路由到对应 Channel。
- 处理 streaming delta 合并。
- 处理 progress / tool hints 是否发送。
- 对发送失败做指数退避重试。

架构位置：

```text
OutboundMessage
  -> MessageBus.outbound
  -> ChannelManager._dispatch_outbound()
  -> channel.send() / send_delta() / send_reasoning()
```

### 3.3.5 Provider 层：模型供应商适配

文件：`nanobot/providers/`

Provider 层把不同模型 API 统一为内部接口：

```text
AgentRunner
  -> LLMProvider
      -> OpenAI / Anthropic / Azure / Bedrock / Gemini / DeepSeek / ...
```

当前 `ProvidersConfig` 支持大量供应商，包括 OpenAI、Anthropic、Azure OpenAI、AWS Bedrock、OpenRouter、DeepSeek、DashScope、Gemini、Moonshot、MiniMax、Mistral、VolcEngine、BytePlus、Qianfan、NVIDIA、Ollama、LM Studio、vLLM、GitHub Copilot 等。

面试重点：

> Provider 层是策略模式：AgentRunner 不关心底层 API 差异，只依赖统一的 LLMProvider 抽象。

---

## 3.4 完整消息处理流程

以 Telegram 消息为例：

```text
Step 1: 用户发送消息
  Telegram 用户: "帮我总结这个项目架构"

Step 2: TelegramChannel 转换消息
  raw update
    -> InboundMessage(
         channel="telegram",
         sender_id="...",
         chat_id="...",
         content="帮我总结这个项目架构",
         metadata={...}
       )

Step 3: 消息进入总线
  MessageBus.publish_inbound(msg)

Step 4: AgentLoop 消费消息
  msg = await bus.consume_inbound()
  key = msg.session_key
  session = SessionManager.get_or_create(key)

Step 5: 构建上下文
  读取 session history
  读取 MEMORY.md / SOUL.md / USER.md
  加载 Skills 摘要
  注入工具定义

Step 6: AgentRunner 执行
  调用 Provider
  如果模型请求工具:
    ToolRegistry 执行工具
    工具结果回到 messages
    再次调用 Provider

Step 7: 保存状态
  SessionManager.save(session)
  必要时 Consolidator 归档旧消息

Step 8: 输出回复
  OutboundMessage(channel="telegram", chat_id="...", content="...")
  MessageBus.publish_outbound(out)

Step 9: ChannelManager 路由
  TelegramChannel.send(out)
```

### 数据流图

```text
┌──────────────┐
│ User/Channel │
└──────┬───────┘
       │ InboundMessage
       v
┌──────────────┐
│  MessageBus  │
└──────┬───────┘
       │
       v
┌──────────────┐       ┌──────────────┐
│  AgentLoop   │──────▶│ SessionStore │
└──────┬───────┘       └──────────────┘
       │
       v
┌──────────────┐       ┌──────────────┐
│ AgentRunner  │──────▶│ LLMProvider  │
└──────┬───────┘       └──────────────┘
       │
       v
┌──────────────┐       ┌──────────────┐
│ ToolRegistry │──────▶│ Built-in/MCP │
└──────┬───────┘       └──────────────┘
       │ OutboundMessage
       v
┌──────────────┐
│ChannelManager│
└──────┬───────┘
       v
┌──────────────┐
│ User/Channel │
└──────────────┘
```

---

## 3.5 记忆与会话架构

当前记忆系统由三个层次组成：

```text
SessionManager:
  管理当前会话历史，存储在 workspace/sessions/*.jsonl

Consolidator:
  当 session 上下文超过预算时，把旧消息摘要归档到 memory/history.jsonl

Dream:
  定时读取 history.jsonl，分析长期价值，编辑 MEMORY.md / USER.md 等文件
```

### MemoryStore 文件布局

```text
workspace/
├── memory/
│   ├── MEMORY.md        # 长期记忆
│   ├── history.jsonl    # 当前主历史归档
│   ├── .cursor          # 归档 cursor
│   └── .dream_cursor    # Dream 已处理 cursor
├── SOUL.md              # Agent 身份/人格
├── USER.md              # 用户画像
├── HEARTBEAT.md         # 心跳行为说明
└── sessions/
    └── <safe_session_key>.jsonl
```

### 与旧版双文件记忆的区别

| 旧版讲法 | 当前源码 |
|---|---|
| `MEMORY.md` + `HISTORY.md` | `MEMORY.md` + `history.jsonl` + `SOUL.md` + `USER.md` |
| `HISTORY.md` 追加摘要 | `history.jsonl` 每条记录有 cursor |
| `MemoryConsolidator` | `Consolidator` |
| `save_memory` 虚拟工具更新记忆 | `Dream` 两阶段处理并编辑文件 |

### 为什么用 `history.jsonl`

`history.jsonl` 比 Markdown 历史更适合程序处理：

- 每条记录结构化，便于 cursor 增量处理。
- 容易做压缩、修复、迁移和去重。
- Dream 可以只读取未处理历史。
- 文件仍保持轻量，不需要数据库。

---

## 3.6 工具与 MCP 架构

### ToolRegistry

文件：`nanobot/agent/tools/registry.py`

职责：

- 注册工具：`register(tool)`
- 注销工具：`unregister(name)`
- 获取工具定义：`get_definitions()`
- 调用前校验：`prepare_call(name, params)`
- 执行工具：`execute(name, params)`

设计亮点：

```text
内置工具和 MCP 工具统一进入 ToolRegistry。
AgentRunner 不关心工具来源，只按 name 执行。
```

### ToolLoader

文件：`nanobot/agent/tools/loader.py`

`ToolLoader` 会扫描 `nanobot.agent.tools` 包里的工具类，并按 scope 注册：

```text
core scope:
  主 Agent 可用工具

subagent scope:
  子 Agent 可用工具，避免递归和过宽权限
```

### MCPToolWrapper

文件：`nanobot/agent/tools/mcp.py`

当前 MCP 集成不只包装 tools，还包括：

| MCP 能力 | nanobot 包装类 | 命名规则 |
|---|---|---|
| tool | `MCPToolWrapper` | `mcp_{server}_{tool}` |
| resource | `MCPResourceWrapper` | `mcp_{server}_resource_{name}` |
| prompt | `MCPPromptWrapper` | `mcp_{server}_prompt_{name}` |

MCP 连接支持：

```text
stdio:
  command + args + env

sse:
  url 以 /sse 结尾

streamableHttp:
  普通 HTTP MCP endpoint
```

配置位置：

```json
{
  "tools": {
    "mcpServers": {
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": {
          "GITHUB_TOKEN": "${GITHUB_TOKEN}"
        },
        "enabledTools": ["*"]
      }
    }
  }
}
```

---

## 3.7 长期运行能力：Cron、Heartbeat、SubAgent

### SubAgent

文件：`nanobot/agent/subagent.py`、`nanobot/agent/tools/spawn.py`

SubAgent 用于后台任务：

```text
主 Agent 调用 spawn
  -> SubagentManager 创建后台任务
  -> 子 Agent 独立运行 AgentRunner
  -> 完成后通过 InboundMessage 注入原 session
```

关键机制：

- `max_concurrent_subagents` 控制并发。
- 子 Agent 工具集受限。
- 子 Agent 结果带 `metadata.injected_event = "subagent_result"`。
- 可按 session 取消后台子任务。

### Cron

文件：`nanobot/cron/service.py`、`nanobot/agent/tools/cron.py`

Cron 用于定时任务，持久化在：

```text
workspace/cron/jobs.json
```

底层 schedule 类型：

```text
kind="at"      一次性时间点
kind="every"   固定间隔
kind="cron"    cron 表达式
```

### Heartbeat

文件：`nanobot/heartbeat/service.py`

Heartbeat 是周期性唤醒机制：

```text
读取 HEARTBEAT.md
  -> Phase 1: 让模型通过 heartbeat 工具判断是否需要执行
  -> Phase 2: 如果需要，触发 Agent 执行任务
  -> 可选择是否通知用户
```

它和 Cron 的区别：

| 对比 | Cron | Heartbeat |
|---|---|---|
| 触发方式 | 明确时间表 | 周期性检查 |
| 任务来源 | job payload | `HEARTBEAT.md` 中的开放任务 |
| 是否总执行 | 到点执行 | 先判断是否需要执行 |
| 适合场景 | 提醒、日报、固定任务 | 检查待办、主动观察、长期目标 |

---

## 3.8 关键设计模式

### 模式 1：生产者-消费者

应用场景：MessageBus。

```text
Channel 生产 InboundMessage
AgentLoop 消费 InboundMessage

AgentLoop 生产 OutboundMessage
ChannelManager 消费 OutboundMessage
```

优点：异步解耦、多平台统一、易测试。

### 模式 2：适配器模式

应用场景：Channel、Provider。

```text
Telegram API / Discord API / Feishu API
  -> BaseChannel
  -> InboundMessage / OutboundMessage
```

```text
OpenAI / Anthropic / Bedrock / Gemini
  -> LLMProvider
  -> AgentRunner
```

### 模式 3：注册表模式

应用场景：ToolRegistry、Provider registry、Channel registry。

```text
工具类 -> ToolLoader -> ToolRegistry
模型供应商 -> Provider registry -> ProviderFactory
平台适配器 -> Channel registry -> ChannelManager
```

### 模式 4：包装器模式

应用场景：MCP。

```text
MCP tool/resource/prompt
  -> MCPToolWrapper / MCPResourceWrapper / MCPPromptWrapper
  -> nanobot Tool
```

### 模式 5：配置驱动组装

应用场景：`config.json`。

当前配置由 Pydantic schema 管理：

```text
Config
├── agents
├── channels
├── providers
├── api
├── gateway
├── tools
└── model_presets
```

注意：当前不应再用 `nanobot.yml` 作为主配置示例。

### 模式 6：Workspace 为中心

当前运行时围绕 workspace 存储：

```text
workspace/
├── AGENTS.md
├── SOUL.md
├── USER.md
├── TOOLS.md
├── HEARTBEAT.md
├── memory/
├── sessions/
├── cron/
└── skills/
```

好处：

- 项目隔离。
- 文件透明。
- 便于迁移。
- 不强依赖数据库。

### 模式 7：分层记忆

```text
短期:
  Session messages

中期:
  history.jsonl archive

长期:
  MEMORY.md / USER.md / SOUL.md
```

这比“把所有内容都塞进 prompt”更适合长期运行。

---

## 3.9 架构对比

### nanobot vs LangChain

| 维度 | nanobot | LangChain |
|---|---|---|
| 核心目标 | Agent runtime 与多平台接入 | LLM 应用组件生态 |
| 主路径 | Channel -> AgentLoop -> AgentRunner -> Tool | Chain / Runnable / Agent / Retriever |
| 多平台聊天 | 内置重点 | 非核心重点 |
| 记忆 | 文件 + session + Dream | 多种 memory / store / retriever |
| 扩展 | Tool、Channel、MCP、Skill | 组件和集成生态极丰富 |
| 学习价值 | 适合理解 Agent 工程闭环 | 适合理解 LLM 应用生态 |

### nanobot vs CrewAI

| 维度 | nanobot | CrewAI |
|---|---|---|
| 核心抽象 | 单 Agent runtime + SubAgent | 多角色 Agent 协作 |
| 任务组织 | LLM 自主工具循环 | Crew / Task / Role |
| 平台接入 | 强 | 弱 |
| 长期运行 | Cron / Heartbeat / Gateway | 更偏任务执行 |
| 适合讲解 | 消息系统、工具系统、记忆系统 | 多 Agent 分工 |

---

## 3.10 面试高频题

### Q1: 请描述 nanobot 的架构设计

> "nanobot 可以分成入口层、Channel 层、MessageBus 层、Agent Core 层、Provider/Tool 层和持久化后台层。Channel 把不同平台消息统一成 InboundMessage，MessageBus 用 inbound/outbound 双队列解耦平台和 Agent。AgentLoop 负责编排会话、上下文、记忆和工具上下文，AgentRunner 负责模型调用和工具执行循环。工具通过 ToolRegistry 统一注册，Provider 层适配不同模型供应商，MemoryStore、SessionManager、Consolidator 和 Dream 负责短期与长期记忆。"

### Q2: AgentLoop 和 AgentRunner 的区别是什么？

> "AgentLoop 是产品运行时编排层，负责消息、session、状态机、记忆、SubAgent、Cron/Heartbeat 注入和最终回复；AgentRunner 是纯执行层，负责 LLM 调用、tool call 执行、streaming、checkpoint、工具结果预算和最大迭代控制。简单说，AgentLoop 管系统，AgentRunner 跑模型和工具循环。"

### Q3: MessageBus 为什么用双队列？

> "inbound 和 outbound 的方向不同。inbound 是平台到 Agent，outbound 是 Agent 到平台。分成两个队列可以让 Channel 和 AgentLoop 解耦，也便于 ChannelManager 单独处理发送重试、stream delta 合并、progress 过滤等输出逻辑。"

### Q4: 当前 nanobot 的记忆系统怎么设计？

> "短期消息保存在 SessionManager 中；当上下文超过预算时，Consolidator 会把旧消息摘要归档到 memory/history.jsonl；长期记忆由 Dream 定时处理，它读取未处理历史，判断哪些内容值得长期保存，再编辑 MEMORY.md、USER.md 等文件。HISTORY.md 已经不是当前主历史文件，只是旧版迁移来源。"

### Q5: MCP 在架构中处于什么位置？

> "MCP 位于工具扩展层。nanobot 读取 tools.mcpServers 配置，连接 stdio、SSE 或 streamable HTTP MCP Server，获取 tools、resources、prompts，并包装成内部 Tool 注册到 ToolRegistry。AgentRunner 对 MCP 工具和内置工具使用同一个执行入口。"

---

## 3.11 本章总结

### 架构记忆图

```text
Channel
  -> InboundMessage
  -> MessageBus.inbound
  -> AgentLoop
      -> SessionManager
      -> MemoryStore / Consolidator / Dream
      -> SubagentManager
      -> AgentRunner
          -> LLMProvider
          -> ToolRegistry
              -> Built-in Tools
              -> MCP Tools/Resources/Prompts
  -> OutboundMessage
  -> MessageBus.outbound
  -> ChannelManager
  -> Channel
```

### 面试记忆清单

| 概念 | 当前准确说法 |
|---|---|
| 架构核心 | AgentLoop 编排，AgentRunner 执行 |
| 消息解耦 | MessageBus 双队列 |
| 平台接入 | Channel 适配器 + ChannelManager |
| 模型接入 | Provider 策略模式 |
| 工具系统 | ToolLoader + ToolRegistry |
| MCP | tools/resources/prompts 包装成内部 Tool |
| 会话 | SessionManager 存储 `sessions/*.jsonl` |
| 历史 | `memory/history.jsonl` |
| 长期记忆 | `memory/MEMORY.md` + Dream |
| 定时任务 | CronService + `cron/jobs.json` |
| 主动唤醒 | HeartbeatService + `HEARTBEAT.md` |

> 本章最重要的更新：当前 nanobot 不能再按“AgentLoop + AgentRunner + MEMORY.md/HISTORY.md + save_memory”这种旧版简化模型理解。它已经形成了更完整的 Agent Runtime：会话、记忆、MCP、Cron、Heartbeat、SubAgent 和 WebUI 都是架构的一部分。

