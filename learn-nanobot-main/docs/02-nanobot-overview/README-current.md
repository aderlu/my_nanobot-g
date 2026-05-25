# 02 - Nanobot 项目概览（当前项目校准版）

> **本章目标**：基于当前 `nanobot-main` 源码，重新理解 nanobot 的项目定位、核心模块、配置体系、Provider / Channel / Tool / Memory 设计，以及为什么它适合作为 Agent 工程化学习项目。

---

## 目录

- [2.1 项目定位](#21-项目定位)
- [2.2 为什么仍然适合叫轻量级](#22-为什么仍然适合叫轻量级)
- [2.3 当前源码结构总览](#23-当前源码结构总览)
- [2.4 核心特性详解](#24-核心特性详解)
- [2.5 配置体系](#25-配置体系)
- [2.6 消息流与运行流程](#26-消息流与运行流程)
- [2.7 为什么选 nanobot 学习](#27-为什么选-nanobot-学习)
- [2.8 与其他框架的差异化对比](#28-与其他框架的差异化对比)
- [2.9 面试话术](#29-面试话术)
- [2.10 本章总结](#210-本章总结)

---

## 2.1 项目定位

nanobot 是一个用 Python 编写的轻量 AI Agent 框架，同时带有 React / TypeScript WebUI。它的核心目标不是做一个庞大的工作流平台，而是提供一个足够完整、边界清晰、容易阅读的 Agent 运行时。

当前项目可以概括为：

> **一个以 AgentLoop / AgentRunner 为核心，连接多平台 Channel、多种 LLM Provider、内置工具、MCP 工具、Session 记忆、Cron、Heartbeat 和 WebUI 的轻量 Agent 系统。**

它适合学习的原因不是“代码极少”，而是：

- 模块边界清楚：Channel、Provider、Tool、Memory、Session、Config 各自独立。
- 工程场景完整：多平台接入、工具调用、上下文压缩、定时任务、WebUI 都有。
- 源码可读性强：核心逻辑集中在 `nanobot/agent/loop.py`、`runner.py`、`memory.py`、`tools/`。
- 面试价值高：能覆盖 Agent 工程化的真实问题，而不只是概念。

### 当前项目解决的问题

```text
问题 1: Agent 不只是调用模型
  -> nanobot 提供 AgentLoop、AgentRunner、Session、ToolRegistry 等运行时模块

问题 2: Agent 需要连接真实平台
  -> nanobot 提供 Telegram、Discord、Slack、飞书、钉钉、微信、QQ、Email、Matrix、WebSocket 等 Channel

问题 3: Agent 需要可扩展工具
  -> nanobot 支持内置工具、Skills、MCP tools/resources/prompts

问题 4: Agent 需要长期运行
  -> nanobot 提供 Cron、Heartbeat、SubAgent、Dream 记忆整理

问题 5: Agent 需要配置和部署入口
  -> nanobot 提供 CLI、Gateway、WebUI、Pydantic 配置 schema
```

---

## 2.2 为什么仍然适合叫轻量级

早期文档常说 nanobot “约 4000 行代码”。这个数字已经不符合当前仓库实际情况。当前项目已经包含更多 Provider、Channel、工具、安全逻辑、WebUI 和 bridge，因此不能再用“4000 行”作为事实。

但它仍然可以被称为轻量级，原因在于**核心抽象轻量**：

| 维度 | 轻量体现 |
|---|---|
| Agent 核心 | 主要由 `AgentLoop` 和 `AgentRunner` 承担 |
| 工具系统 | `Tool` 基类 + `ToolRegistry` + `ToolLoader` |
| 消息系统 | `InboundMessage` / `OutboundMessage` + 双队列 `MessageBus` |
| 配置系统 | 单一 Pydantic schema，配置集中在 `Config` |
| 记忆系统 | 文件存储为主，不强依赖数据库 |
| 扩展方式 | Channel 插件、Tool 插件、MCP Server、Skills |

### 轻量不是功能少，而是主路径短

```text
用户消息
  -> Channel
  -> MessageBus
  -> AgentLoop
  -> AgentRunner
  -> Provider
  -> ToolRegistry
  -> OutboundMessage
  -> Channel
```

这个主路径很短，因此适合从源码中追踪一条消息的完整生命周期。

### 面试中如何解释“轻量”

> "当前 nanobot 已经不是早期宣传里几千行的玩具项目，它有比较完整的 Provider、Channel、工具、WebUI 和长期运行能力。但它的核心抽象仍然轻量：消息统一成 InboundMessage，AgentLoop 负责消费和协调，AgentRunner 负责模型与工具循环，ToolRegistry 统一执行工具，MemoryStore 用文件维护长期记忆。它轻量的地方不是功能少，而是核心链路清楚。"

---

## 2.3 当前源码结构总览

当前仓库的关键目录：

```text
nanobot-main/
├── nanobot/
│   ├── agent/          # AgentLoop、AgentRunner、Memory、SubAgent、Tools
│   ├── api/            # API / WebUI 后端接口
│   ├── bus/            # MessageBus 和消息事件
│   ├── channels/       # 多平台消息适配器
│   ├── cli/            # nanobot 命令行入口
│   ├── config/         # 配置 schema、loader、路径处理
│   ├── cron/           # 定时任务服务
│   ├── heartbeat/      # 心跳唤醒服务
│   ├── pairing/        # 平台配对/授权
│   ├── providers/      # LLM Provider 实现
│   ├── security/       # 安全相关逻辑
│   ├── session/        # 会话管理与上下文压缩
│   ├── skills/         # 内置 Skills
│   ├── templates/      # AGENTS.md、SOUL.md、USER.md、TOOLS.md 等模板
│   ├── utils/          # 通用工具
│   └── web/            # Web 相关服务
├── webui/              # React / TypeScript WebUI
├── bridge/             # TypeScript bridge 服务
├── tests/              # 测试
└── pyproject.toml      # Python 包配置
```

### 最值得读的核心文件

| 文件 | 学习重点 |
|---|---|
| `nanobot/agent/loop.py` | AgentLoop 如何消费消息、管理 session、协调 runner |
| `nanobot/agent/runner.py` | LLM 调用与工具循环 |
| `nanobot/agent/memory.py` | MemoryStore、Consolidator、Dream |
| `nanobot/agent/tools/registry.py` | 工具注册和执行 |
| `nanobot/agent/tools/loader.py` | 工具自动发现 |
| `nanobot/agent/tools/mcp.py` | MCP tools/resources/prompts 包装 |
| `nanobot/channels/base.py` | Channel 抽象 |
| `nanobot/channels/manager.py` | Channel 协调与消息发送 |
| `nanobot/config/schema.py` | 当前配置结构 |
| `nanobot/bus/events.py` | InboundMessage / OutboundMessage |

---

## 2.4 核心特性详解

### 特性一：多 Provider 支持

当前 `ProvidersConfig` 已经支持大量供应商或兼容接口：

| 类型 | 配置 key 示例 |
|---|---|
| 国际主流 | `openai`、`anthropic`、`gemini`、`mistral` |
| 云服务 | `azure_openai`、`bedrock`、`volcengine`、`byteplus`、`qianfan`、`nvidia` |
| 聚合/兼容 | `openrouter`、`aihubmix`、`custom` |
| 国内模型 | `deepseek`、`dashscope`、`zhipu`、`moonshot`、`minimax`、`stepfun`、`longcat`、`siliconflow`、`xiaomi_mimo` |
| 本地/自部署 | `ollama`、`lm_studio`、`vllm`、`atomic_chat`、`ovms` |
| OAuth/特殊 | `openai_codex`、`github_copilot` |

Provider 层的价值：

```text
不同模型 API 差异
  -> Provider 适配
  -> 统一的 LLMProvider 接口
  -> AgentRunner 不关心底层供应商
```

### 特性二：多 Channel 接入

当前内置 Channel 不是早期文档中的简单 8 个，而是通过 `pkgutil` 扫描 `nanobot/channels/` 自动发现。

当前目录中可见的内置 channel：

| Channel | 文件 |
|---|---|
| Telegram | `telegram.py` |
| Discord | `discord.py` |
| Slack | `slack.py` |
| 飞书 | `feishu.py` |
| 钉钉 | `dingtalk.py` |
| 企业微信 | `wecom.py` |
| 微信 | `weixin.py` |
| QQ | `qq.py` |
| WhatsApp | `whatsapp.py` |
| Matrix | `matrix.py` |
| Email | `email.py` |
| Microsoft Teams | `msteams.py` |
| MoChat | `mochat.py` |
| WebSocket / WebUI | `websocket.py` |

设计亮点：

```text
平台原始消息
  -> Channel 适配
  -> InboundMessage
  -> MessageBus
  -> AgentLoop
```

Agent 核心无需关心消息来自 Telegram 还是飞书，这就是适配器模式的价值。

### 特性三：MCP 原生集成

当前 MCP 配置位于：

```text
tools.mcp_servers
```

JSON 中通常使用 camelCase：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "."],
        "enabledTools": ["*"]
      },
      "remote": {
        "url": "http://localhost:3000/mcp",
        "headers": {
          "Authorization": "Bearer ${MCP_TOKEN}"
        }
      }
    }
  }
}
```

当前 MCP 支持：

- stdio server：`command` + `args` + `env`
- HTTP / SSE：`url` + `headers`
- `enabledTools` 白名单
- tool timeout / resource timeout
- tools / resources / prompts 三类能力包装

命名规则：

```text
MCP server: filesystem
MCP tool: read_file
nanobot tool name: mcp_filesystem_read_file
```

### 特性四：文件型长期记忆 + 会话压缩 + Dream

当前记忆系统由三层组成：

```text
短期会话:
  SessionManager 保存当前 session 的消息历史

轻量归档:
  Consolidator 在上下文超预算时，把旧消息摘要写入 memory/history.jsonl

长期记忆:
  Dream 定时读取 history.jsonl，分析哪些内容值得沉淀，再编辑 MEMORY.md / USER.md 等文件
```

关键文件：

| 文件 | 作用 |
|---|---|
| `memory/MEMORY.md` | 长期记忆 |
| `memory/history.jsonl` | 历史归档 |
| `SOUL.md` | Agent 身份/人格 |
| `USER.md` | 用户画像 |
| `HEARTBEAT.md` | 心跳任务说明 |

注意：

> 当前 `HISTORY.md` 已不是主历史文件，只是 legacy 迁移来源。新的学习材料应以 `history.jsonl` 为准。

### 特性五：Skills 系统

Skills 是用 Markdown 描述的能力说明，不等同于 Python Tool。

当前内置 skills 包括：

```text
clawhub
cron
github
image-generation
long-goal
memory
my
skill-creator
summarize
tmux
update-setup
weather
```

Skill 与 Tool 的关系：

| 概念 | 本质 | 例子 |
---|---|---|
| Tool | 可执行能力，由 Python 代码实现 | `exec`、`cron`、`spawn`、MCP tool |
| Skill | 使用方法和领域知识，由 `SKILL.md` 描述 | GitHub 工作流、总结方法、长期目标管理 |

一句话：

> Tool 是“能做什么”，Skill 是“什么时候做、怎么组合工具做”。

### 特性六：SubAgent、Cron、Heartbeat

当前 nanobot 已支持长期运行中的三类主动能力：

| 能力 | 作用 |
|---|---|
| SubAgent | 主 Agent 派发后台任务，完成后把结果注入原会话 |
| Cron | 创建定时任务，持久化到 `cron/jobs.json` |
| Heartbeat | 周期性读取 `HEARTBEAT.md`，判断是否需要主动执行任务 |

当前 Cron 底层 schedule 类型：

```text
CronSchedule(kind="at")
CronSchedule(kind="every")
CronSchedule(kind="cron")
```

SubAgent 的关键限制：

- 有最大并发数：`max_concurrent_subagents`
- 有最大迭代次数：来自配置或默认值
- 工具集受限，避免无限递归和过宽权限
- 完成后通过 `InboundMessage` 注入结果，`metadata.injected_event = "subagent_result"`

---

## 2.5 配置体系

当前项目的主配置是 `config.json`，schema 在 `nanobot/config/schema.py`。

顶层结构：

```json
{
  "agents": {
    "defaults": {
      "workspace": ".",
      "model": "gpt-4o",
      "provider": "openai",
      "timezone": "Asia/Shanghai",
      "maxToolIterations": 40,
      "maxConcurrentSubagents": 1
    }
  },
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}"
    }
  },
  "channels": {
    "telegram": {
      "enabled": false
    }
  },
  "tools": {
    "mcpServers": {}
  },
  "gateway": {
    "port": 8765,
    "heartbeat": {
      "enabled": false
    }
  }
}
```

### 与旧文档的差异

| 旧文档常见写法 | 当前实际 |
|---|---|
| `nanobot.yml` | `config.json` |
| `provider: { type, model }` | `agents.defaults.provider` + `agents.defaults.model` |
| `mcp_servers:` 顶层字段 | `tools.mcp_servers` / `tools.mcpServers` |
| `channels: - type: telegram` | `channels.telegram = {...}` |
| `HISTORY.md` 主历史 | `memory/history.jsonl` |
| `memoryWindow` | CLI 中已提示不再使用 |

### CLI 入口

当前常用命令：

```bash
nanobot onboard
nanobot agent
nanobot gateway
nanobot serve
nanobot status
nanobot channels-status
nanobot channels-login <channel>
```

开发命令：

```bash
pytest tests/test_openai_api.py::test_function -v
ruff check nanobot/

cd webui && bun run dev
cd webui && bun run build
cd webui && bun run test
```

---

## 2.6 消息流与运行流程

### 完整消息链路

```text
用户 / 平台 / 定时任务
  |
  v
Channel
  |
  v
InboundMessage
  |
  v
MessageBus.inbound
  |
  v
AgentLoop
  |
  +--> SessionManager
  +--> MemoryStore
  +--> Skills / Templates
  |
  v
AgentRunner
  |
  +--> LLM Provider
  +--> ToolRegistry
          |
          +--> Built-in Tools
          +--> MCP Tools
          +--> Cron / Spawn / Message
  |
  v
OutboundMessage
  |
  v
MessageBus.outbound
  |
  v
ChannelManager
  |
  v
用户所在平台
```

### 核心数据结构

`InboundMessage`：

```python
channel: str
sender_id: str
chat_id: str
content: str
timestamp: datetime
media: list[str]
metadata: dict
session_key_override: str | None
```

默认 session key：

```python
session_key = f"{channel}:{chat_id}"
```

`OutboundMessage`：

```python
channel: str
chat_id: str
content: str
reply_to: str | None
media: list[str]
metadata: dict
buttons: list[list[str]]
```

---

## 2.7 为什么选 nanobot 学习

### 面试价值分析

| 学习点 | 面试价值 |
|---|---|
| AgentLoop / AgentRunner | 能讲清 Agent 主循环，而不是只背概念 |
| ToolRegistry | 能讲清 tool call 从模型意图到真实执行的过程 |
| Channel 适配 | 能讲清多平台消息统一与解耦 |
| MemoryStore / Consolidator / Dream | 能讲清上下文压缩和长期记忆 |
| MCPToolWrapper | 能讲清外部工具协议如何接入 |
| Cron / Heartbeat / SubAgent | 能讲清长期运行和主动任务 |
| Config schema | 能讲清配置驱动架构 |
| Security 边界 | 能讲清工具权限和执行风险 |

### 学习路径建议

```text
第一层：跑起来
  nanobot onboard
  nanobot agent
  nanobot gateway

第二层：追消息流
  bus/events.py
  bus/queue.py
  agent/loop.py
  agent/runner.py

第三层：追工具流
  agent/tools/base.py
  agent/tools/registry.py
  agent/tools/loader.py
  agent/tools/mcp.py

第四层：追记忆流
  session/manager.py
  agent/memory.py

第五层：追平台扩展
  channels/base.py
  channels/manager.py
  channels/registry.py
```

---

## 2.8 与其他框架的差异化对比

| 维度 | nanobot | LangChain | CrewAI | AutoGPT |
|---|---|---|---|---|
| 核心定位 | 轻量 Agent 运行时 | LLM 应用生态 | 多 Agent 协作 | 自主任务实验 |
| 学习门槛 | 中等，源码边界清楚 | 较高，组件多 | 中等 | 中等偏高 |
| 多平台 Channel | 内置较多 | 不是核心重点 | 不是核心重点 | 不是核心重点 |
| 工具扩展 | 内置 Tool + MCP + plugin | 工具生态丰富 | 工具按角色使用 | 工具面向自主任务 |
| 记忆系统 | 文件 + session + Dream | 多种 Memory/RAG 组件 | 任务上下文为主 | 长任务状态为主 |
| 适合面试讲解 | 很适合讲工程闭环 | 适合讲生态和 RAG | 适合讲协作模式 | 适合讲自主规划 |

### 核心差异

nanobot 最适合讲的是：

```text
一个真实 Agent 系统如何把:
  模型
  工具
  记忆
  消息平台
  定时任务
  WebUI
组合成可运行的工程项目
```

它不是为了替代所有框架，而是非常适合作为“读源码理解 Agent 工程化”的样本。

---

## 2.9 面试话术

### 话术一：介绍 nanobot 项目

> "nanobot 是一个轻量 AI Agent 框架，核心由 AgentLoop 和 AgentRunner 组成。它通过 Channel 把 Telegram、Discord、飞书、钉钉、WebSocket 等平台消息统一成 InboundMessage，再由 AgentRunner 调用 LLM Provider 并执行工具。工具系统通过 ToolRegistry 管理，既支持内置文件、Shell、Web、Cron、Spawn 等工具，也支持 MCP Server 暴露的 tools、resources 和 prompts。记忆系统则由 SessionManager、MemoryStore、Consolidator 和 Dream 共同实现。"

### 话术二：为什么它适合学习

> "我选择 nanobot 不是因为它功能最全，而是因为它把 Agent 工程化的关键边界拆得很清楚。读它的源码可以看到一条完整链路：消息如何进入系统、上下文如何构建、模型如何产生工具调用、工具如何被执行、历史如何压缩、长期记忆如何整理、结果如何回到平台。这比只学抽象框架 API 更能理解 Agent 的本质。"

### 话术三：nanobot 当前记忆系统怎么讲

> "当前 nanobot 的记忆不是简单的 HISTORY.md 追加。短期上下文由 SessionManager 管理；当会话超过预算时，Consolidator 会把旧消息摘要归档到 memory/history.jsonl；长期记忆由 Dream 定时处理，它读取未处理的历史记录，分析哪些信息值得沉淀，再通过受限工具编辑 MEMORY.md、USER.md 等文件。这样既控制上下文长度，又保留长期学习能力。"

### 话术四：MCP 如何集成

> "nanobot 在 tools.mcpServers 中配置 MCP Server。启动时它会连接 stdio、SSE 或 streamable HTTP 类型的 MCP 服务，获取 tools、resources、prompts，然后用 MCPToolWrapper、MCPResourceWrapper、MCPPromptWrapper 包装成 nanobot 内部 Tool，统一注册到 ToolRegistry。对 AgentRunner 来说，MCP 工具和内置工具的执行入口是统一的。"

---

## 2.10 本章总结

### 当前项目画像

```text
nanobot =
  Python Agent Runtime
  + React WebUI
  + 多 Channel 接入
  + 多 Provider 支持
  + ToolRegistry 工具系统
  + MCP 集成
  + Session / Memory / Dream
  + Cron / Heartbeat / SubAgent
```

### 面试记忆清单

| 关键词 | 一句话记忆 |
|---|---|
| AgentLoop | 消息消费、上下文构建和整体协调 |
| AgentRunner | LLM 与工具调用循环 |
| MessageBus | 用 inbound/outbound 队列解耦 Channel 和 Agent |
| Channel | 把不同平台消息适配成统一结构 |
| Provider | 抹平不同模型供应商 API 差异 |
| ToolRegistry | 工具统一注册、参数校验和执行 |
| MCP | 把外部工具生态包装成内部 Tool |
| SessionManager | 管理短期会话历史 |
| Consolidator | 上下文超预算时归档历史 |
| Dream | 定时整理长期记忆 |
| Cron | 持久化定时任务 |
| Heartbeat | 周期性主动唤醒 Agent |
| SubAgent | 后台执行长任务并回报结果 |

> 本章最重要的更新：不要再用旧材料里的 `4000 行代码`、`nanobot.yml`、`HISTORY.md 主历史`、`save_memory 虚拟工具主导记忆` 来描述当前项目。当前 nanobot 已经是一个更完整的轻量 Agent 运行时，学习价值也更偏向工程化闭环。

