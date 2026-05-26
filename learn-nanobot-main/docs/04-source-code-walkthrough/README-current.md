# 04 - 源码导读（当前项目校准版）

> **本章目标**：按当前 `nanobot-main` 源码重新建立阅读路线。重点不是逐行背代码，而是知道每个核心文件解决什么问题、关键类如何协作、哪些旧文档说法已经不适用。

---

## 目录

- [4.1 源码目录结构总览](#41-源码目录结构总览)
- [4.2 阅读主线：从一条消息开始](#42-阅读主线从一条消息开始)
- [4.3 AgentLoop - agent/loop.py](#43-agentloop---agentlooppy)
- [4.4 AgentRunner - agent/runner.py](#44-agentrunner---agentrunnerpy)
- [4.5 记忆系统 - agent/memory.py](#45-记忆系统---agentmemorypy)
- [4.6 SessionManager - session/manager.py](#46-sessionmanager---sessionmanagerpy)
- [4.7 工具系统 - agent/tools/](#47-工具系统---agenttools)
- [4.8 MCP 集成 - agent/tools/mcp.py](#48-mcp-集成---agenttoolsmcppy)
- [4.9 SubAgent - agent/subagent.py](#49-subagent---agentsubagentpy)
- [4.10 MessageBus - bus/](#410-messagebus---bus)
- [4.11 Channel 适配层 - channels/](#411-channel-适配层---channels)
- [4.12 配置系统 - config/schema.py](#412-配置系统---configschemapy)
- [4.13 Cron 与 Heartbeat](#413-cron-与-heartbeat)
- [4.14 关键代码片段解读](#414-关键代码片段解读)
- [4.15 面试高频题](#415-面试高频题)
- [4.16 本章总结](#416-本章总结)

---

## 4.1 源码目录结构总览

当前项目核心目录：

```text
nanobot/
├── agent/
│   ├── loop.py              # AgentLoop：运行时编排
│   ├── runner.py            # AgentRunner：LLM + tool call 循环
│   ├── memory.py            # MemoryStore / Consolidator / Dream
│   ├── subagent.py          # SubagentManager
│   ├── hook.py              # AgentHook 生命周期
│   ├── context.py           # TurnContext / 状态上下文
│   └── tools/
│       ├── base.py          # Tool 基类
│       ├── registry.py      # ToolRegistry
│       ├── loader.py        # ToolLoader 自动发现
│       ├── mcp.py           # MCP wrapper
│       ├── filesystem.py    # 文件工具
│       ├── shell.py         # exec 工具
│       ├── web.py/search.py # Web 工具
│       ├── message.py       # message 工具
│       ├── cron.py          # cron 工具
│       ├── spawn.py         # spawn 工具
│       ├── notebook.py      # notebook 工具
│       ├── long_task.py     # 长任务工具
│       ├── image_generation.py
│       └── self.py          # MyTool / 自维护能力
├── bus/
│   ├── events.py            # InboundMessage / OutboundMessage
│   └── queue.py             # MessageBus
├── channels/
│   ├── base.py              # BaseChannel
│   ├── manager.py           # ChannelManager
│   ├── registry.py          # Channel 自动发现
│   └── telegram.py / discord.py / feishu.py / ...
├── providers/
│   ├── base.py              # LLMProvider 抽象
│   ├── factory.py           # Provider 创建
│   ├── registry.py          # Provider 注册表
│   └── openai_compat_provider.py / anthropic_provider.py / ...
├── session/
│   └── manager.py           # Session / SessionManager
├── cron/
│   ├── service.py           # CronService
│   └── types.py             # CronSchedule / CronJob
├── heartbeat/
│   └── service.py           # HeartbeatService
├── config/
│   ├── schema.py            # Pydantic 配置 schema
│   └── loader.py            # 配置加载
└── cli/
    └── commands.py          # nanobot CLI
```

### 阅读建议

先读主链路，再读周边能力：

```text
bus/events.py
  -> bus/queue.py
  -> agent/loop.py
  -> agent/runner.py
  -> agent/tools/registry.py
  -> agent/memory.py
  -> channels/base.py
  -> config/schema.py
```

---

## 4.2 阅读主线：从一条消息开始

最适合源码阅读的主线是：

```text
一条用户消息如何变成一次 Agent 回答？
```

对应源码路径：

```text
Channel._handle_message()
  -> MessageBus.publish_inbound()
  -> AgentLoop.run()
  -> AgentLoop._dispatch()
  -> AgentLoop._process_message()
  -> AgentLoop 状态机
  -> AgentRunner.run()
  -> Provider.chat...
  -> ToolRegistry.execute()
  -> SessionManager.save()
  -> MessageBus.publish_outbound()
  -> ChannelManager._dispatch_outbound()
  -> Channel.send()
```

这条链路读通后，再读 MCP、Dream、Cron、Heartbeat 就会轻松很多。

---

## 4.3 AgentLoop - agent/loop.py

### 文件定位

`AgentLoop` 是整个 Agent Runtime 的编排中心。

它直接或间接持有：

```text
MessageBus
ToolRegistry
LLMProvider
SessionManager
MemoryStore
Consolidator
Dream
SubagentManager
CronService
ChannelsConfig
```

### 构造阶段重点

当前 `AgentLoop.__init__` 做了很多初始化：

| 初始化对象 | 作用 |
|---|---|
| `MemoryStore` | 管理 `MEMORY.md`、`history.jsonl`、`SOUL.md`、`USER.md` |
| `SessionManager` | 管理 `sessions/*.jsonl` |
| `SubagentManager` | 管理后台子 Agent |
| `Consolidator` | 上下文超预算时归档历史 |
| `Dream` | 定时整理长期记忆 |
| `ToolRegistry` | 保存当前可用工具 |
| `AgentRunner` | 执行 LLM + tool loop |

### from_config()

`AgentLoop.from_config()` 是配置驱动组装入口。

它负责从 `Config` 中读取：

- workspace
- provider / model
- max iterations
- context window
- tools config
- channels config
- model presets

面试说法：

> "`from_config` 是配置到运行时的桥，它把 Pydantic Config 转换成 AgentLoop 需要的 Provider、工具配置、会话配置和运行参数。"

### _register_default_tools()

当前工具不是手写一个个注册，而是通过 `ToolLoader` 自动发现：

```text
ToolContext
  -> ToolLoader().load(ctx, registry, scope="core")
```

`ToolContext` 会携带：

- workspace
- allowed_dir
- memory store
- bus
- subagent manager
- cron service
- tools config
- file states

所以工具可以按需访问运行时上下文。

### _connect_mcp()

启动时连接 MCP Server：

```text
config.tools.mcp_servers
  -> connect_mcp_servers()
  -> MCPToolWrapper / MCPResourceWrapper / MCPPromptWrapper
  -> ToolRegistry.register()
```

### run() 与 _dispatch()

`run()` 是总消费循环：

```text
while True:
    msg = await bus.consume_inbound()
    await _dispatch(msg)
```

`_dispatch()` 负责：

- 处理 session 并发。
- 建立 stream id。
- 生成标题通知。
- 调用 `_process_message()`。
- 将结果发布到 outbound。

### _process_message()

这是消息处理主流程。当前实现不是简单函数，而是分阶段状态机。

典型阶段：

```text
restore
compact
command
build
run
save
respond
```

每个阶段对应 `_state_*` 方法：

| 方法 | 作用 |
|---|---|
| `_state_restore` | 恢复 runtime checkpoint / pending user turn |
| `_state_compact` | 必要时触发上下文压缩 |
| `_state_command` | 处理内置命令 |
| `_state_build` | 构建 messages 和上下文 |
| `_state_run` | 调用 AgentRunner |
| `_state_save` | 保存 session |
| `_state_respond` | 组装回复 |

这是当前文档最该更新的地方：**AgentLoop 已经不是简单的线性 run 方法，而是有状态恢复和压缩能力的运行时。**

---

## 4.4 AgentRunner - agent/runner.py

### 文件定位

`AgentRunner` 是共享的工具型 Agent 执行循环。

它的设计目标：

> 不关心 Channel、Session、Memory 这些产品层逻辑，只负责“给定 messages 和 tools，跑完模型 + 工具循环”。

### 关键数据结构

`AgentRunSpec`：

```text
messages
model
tools
max_iterations
max_tool_result_chars
tool_timeout
hook
concurrent_tools
fail_on_tool_error
injection_drain
on_checkpoint
```

`AgentRunResult`：

```text
content
messages
stop_reason
usage
tools_used
tool_events
error
```

### run() 核心循环

简化版：

```text
for iteration in range(max_iterations):
    messages_for_model = 清理孤儿 tool results
    messages_for_model = 应用工具结果预算

    response = await _request_model(...)

    if response.should_execute_tools:
        写入 assistant tool_calls
        results = await _execute_tools(...)
        写入 tool messages
        继续下一轮

    else:
        返回最终内容
```

### _request_model()

根据是否启用 streaming，选择：

- `provider.chat_with_retry`
- `provider.chat_stream_with_retry`

并通过 hook 处理：

- 普通 streaming delta
- reasoning delta
- progress delta
- stream end

### _execute_tools()

支持两种执行模式：

| 模式 | 条件 |
|---|---|
| 串行执行 | 默认 |
| 并发执行 | `concurrent_tools=True` 且工具标记 `concurrency_safe` |

执行前会做：

- 参数类型检查。
- `ToolRegistry.prepare_call()`。
- Pydantic/Schema 参数转换。
- workspace / SSRF 错误分类。
- tool timeout 处理。

### 工具结果预算

当前 `AgentRunner` 有一组保护上下文窗口的机制：

| 机制 | 作用 |
|---|---|
| `_normalize_tool_result` | 保证工具结果非空、可截断 |
| `_apply_tool_result_budget` | 控制 tool result 进入模型的大小 |
| `_microcompact` | 对旧工具结果做一行摘要 |
| `_snip_history` | 根据 provider token 预算裁剪历史 |
| `maybe_persist_tool_result` | 大工具结果可持久化，避免塞爆上下文 |

### Hook 机制

`AgentHook` 让产品层可以插入：

- before_iteration
- after_iteration
- before_execute_tools
- after tool events
- streaming
- reasoning
- checkpoint

这就是 AgentRunner 能同时服务 CLI、WebUI、SubAgent 的原因。

---

## 4.5 记忆系统 - agent/memory.py

### 文件定位

当前 `memory.py` 包含三大块：

```text
MemoryStore:
  纯文件 I/O 层

Consolidator:
  轻量上下文归档

Dream:
  重型定时长期记忆处理
```

### MemoryStore

当前管理的文件：

```text
workspace/
├── memory/
│   ├── MEMORY.md
│   ├── history.jsonl
│   ├── HISTORY.md          # legacy only
│   ├── .cursor
│   └── .dream_cursor
├── SOUL.md
└── USER.md
```

重要方法：

| 方法 | 作用 |
|---|---|
| `read_memory()` | 读取 `memory/MEMORY.md` |
| `write_memory()` | 写入 `memory/MEMORY.md` |
| `read_soul()` / `read_user()` | 读取人格与用户画像 |
| `append_history()` | 追加到 `memory/history.jsonl` |
| `read_unprocessed_history()` | 给 Dream 读取未处理历史 |
| `compact_history()` | 限制历史文件长度 |
| `_maybe_migrate_legacy_history()` | 把旧 `HISTORY.md` 迁移为 `history.jsonl` |

### Consolidator

`Consolidator` 解决的问题：

> 当前 session 变长后，不能把所有历史都塞进模型上下文，需要把旧消息摘要归档。

它会：

1. 根据 token 预算判断是否需要压缩。
2. 选择安全的边界。
3. 调用 LLM 总结旧消息。
4. 将摘要写入 `history.jsonl`。
5. 更新 session 的 `last_consolidated`。

### Dream

`Dream` 是长期记忆处理器。

它的输入：

- 未处理的 `history.jsonl` 条目。
- 当前 `MEMORY.md`。
- 当前 `SOUL.md` / `USER.md` 等文件上下文。

它的输出：

- 更新 `MEMORY.md`。
- 必要时更新 `USER.md`、skills 等受限范围文件。
- 更新 `.dream_cursor`。

核心特点：

```text
Phase 1:
  分析历史，判断哪些信息值得长期保存

Phase 2:
  使用受限工具编辑记忆文件
```

注意：

> 当前源码没有旧文档里那种作为主流程的 `save_memory()` 方法，也不应再把 `MemoryConsolidator` 作为真实类名讲。

---

## 4.6 SessionManager - session/manager.py

### 文件定位

Session 保存短期会话历史，文件位于：

```text
workspace/sessions/<safe_session_key>.jsonl
```

### Session

核心字段：

```text
key
created_at
updated_at
metadata
messages
last_consolidated
```

`last_consolidated` 表示前多少条消息已经被归档到历史文件，不需要再完整进入上下文。

### SessionManager

职责：

| 方法 | 作用 |
|---|---|
| `get_or_create(key)` | 获取或创建 session |
| `save(session)` | 原子写入 session 文件 |
| `delete_session(key)` | 删除 session |
| `list_sessions()` | 给 WebUI 展示 session 列表 |
| `_repair()` | 尝试修复损坏 JSONL |
| `flush_all()` | 退出时 fsync 保存 |

### session_key

默认来自 `InboundMessage`：

```text
session_key = session_key_override or f"{channel}:{chat_id}"
```

如果配置 `unified_session`，运行时可以把不同 channel 合并进统一会话。

---

## 4.7 工具系统 - agent/tools/

### Tool 基类

每个工具都继承 `Tool`，并提供：

```text
name
description
parameters
execute()
```

工具可以是普通工具，也可以是 `ContextAware` 工具，从 AgentLoop 注入当前请求上下文。

### ToolRegistry

文件：`agent/tools/registry.py`

核心方法：

```text
register(tool)
unregister(name)
get(name)
get_definitions()
prepare_call(name, params)
execute(name, params)
```

`prepare_call()` 很重要，它负责：

- 检查工具是否存在。
- 检查参数是不是 JSON object。
- 转换参数类型。
- 校验参数 schema。

### ToolLoader

文件：`agent/tools/loader.py`

自动发现工具类：

```text
ToolLoader.discover()
ToolLoader.load(ctx, registry, scope="core")
```

它会跳过基础模块和辅助模块，如：

```text
base
schema
context
file_state
sandbox
mcp
runtime_state
```

### 当前内置工具类型

| 文件 | 作用 |
|---|---|
| `filesystem.py` | 读写编辑文件、列目录等 |
| `shell.py` | 执行 shell 命令 |
| `web.py` / `search.py` | 网页获取和搜索 |
| `message.py` | 向用户发送消息 |
| `cron.py` | 管理定时任务 |
| `spawn.py` | 创建子 Agent |
| `notebook.py` | notebook 编辑 |
| `long_task.py` | 长任务辅助 |
| `image_generation.py` | 图像生成 |
| `self.py` | MyTool，自维护能力 |

---

## 4.8 MCP 集成 - agent/tools/mcp.py

### 文件定位

`mcp.py` 负责连接 MCP Server，并把 MCP 能力包装成 nanobot 内部工具。

### 核心包装类

| 类 | 作用 |
|---|---|
| `MCPToolWrapper` | 包装 MCP tool |
| `MCPResourceWrapper` | 包装 MCP resource |
| `MCPPromptWrapper` | 包装 MCP prompt |

### connect_mcp_servers()

输入：

```text
mcp_servers: dict[str, MCPServerConfig]
registry: ToolRegistry
```

处理流程：

```text
for each server:
    判断 transport:
      command -> stdio
      url endswith /sse -> sse
      url -> streamableHttp

    建立 ClientSession
    session.initialize()
    session.list_tools()
    按 enabledTools 过滤
    registry.register(MCPToolWrapper)

    尝试 list_resources()
    registry.register(MCPResourceWrapper)

    尝试 list_prompts()
    registry.register(MCPPromptWrapper)
```

命名规则：

```text
mcp_{server}_{tool}
mcp_{server}_resource_{resource}
mcp_{server}_prompt_{prompt}
```

### Windows 兼容

当前源码有 `_normalize_windows_stdio_command()`，用于在 Windows 下包装 `npx`、`.cmd` 等 stdio server 启动方式。

这是实际项目很重要的工程细节，旧文档没有覆盖。

---

## 4.9 SubAgent - agent/subagent.py

### 文件定位

SubAgent 用于后台任务执行。

相关文件：

```text
agent/subagent.py
agent/tools/spawn.py
templates/agent/subagent_system.md
templates/agent/subagent_announce.md
```

### SubagentManager

核心职责：

- 管理后台任务。
- 限制并发数。
- 为子 Agent 构建受限工具集。
- 运行独立 `AgentRunner`。
- 记录 `SubagentStatus`。
- 完成后向原 session 注入结果。
- 支持按 session 取消子任务。

### SpawnTool

`spawn` 工具的参数：

```text
task: 子 Agent 要执行的任务
label: 可选显示标签
```

调用后：

```text
主 Agent -> SpawnTool.execute()
  -> SubagentManager.spawn()
  -> asyncio.create_task(_run_subagent)
```

子 Agent 完成后：

```text
InboundMessage(
  channel=origin_channel,
  sender_id="subagent",
  chat_id=origin_chat_id,
  content=summary,
  metadata={
    "injected_event": "subagent_result",
    "subagent_task_id": ...
  },
  session_key_override=origin_session_key
)
```

---

## 4.10 MessageBus - bus/

### events.py

`InboundMessage`：

```text
channel
sender_id
chat_id
content
timestamp
media
metadata
session_key_override
```

`OutboundMessage`：

```text
channel
chat_id
content
reply_to
media
metadata
buttons
```

### queue.py

`MessageBus` 只有两个队列：

```text
inbound: Queue[InboundMessage]
outbound: Queue[OutboundMessage]
```

方法：

```text
publish_inbound()
consume_inbound()
publish_outbound()
consume_outbound()
```

这个文件很短，但它是多平台解耦的关键。

---

## 4.11 Channel 适配层 - channels/

### BaseChannel

文件：`channels/base.py`

核心方法：

```text
start()
stop()
send()
send_delta()
send_reasoning_delta()
send_reasoning_end()
supports_streaming()
is_allowed()
_handle_message()
```

`_handle_message()` 会做：

- allowFrom / pairing 权限检查。
- 构造 `InboundMessage`。
- 发布到 MessageBus。

### ChannelManager

文件：`channels/manager.py`

职责：

- 自动发现 channel。
- 根据 config 初始化 channel。
- 启动/停止 channel。
- 消费 outbound 队列。
- 路由到正确 channel。
- 合并 streaming delta。
- progress / tool hint 过滤。
- 发送失败重试。

### ChannelRegistry

文件：`channels/registry.py`

当前发现方式：

```text
内置:
  pkgutil.iter_modules(nanobot.channels.__path__)

插件:
  entry_points(group="nanobot.channels")
```

这意味着新增内置 Channel 不一定要手写注册到 manager，只要放在 `nanobot/channels/` 并提供 `BaseChannel` 子类即可。

---

## 4.12 配置系统 - config/schema.py

### 顶层 Config

当前配置结构：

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

使用 Pydantic：

- 支持 camelCase alias。
- 支持环境变量展开。
- 支持嵌套配置。
- 支持 provider 自动解析。

### 关键配置类

| 类 | 作用 |
|---|---|
| `AgentDefaults` | 默认模型、workspace、上下文、迭代、session、dream |
| `ProvidersConfig` | 所有模型供应商配置 |
| `ChannelsConfig` | 全局 channel 行为和插件 channel extra fields |
| `ToolsConfig` | 工具配置、MCP servers、SSRF 白名单 |
| `MCPServerConfig` | MCP 连接配置 |
| `GatewayConfig` | gateway 和 heartbeat 配置 |
| `DreamConfig` | Dream 定时长期记忆配置 |

### 配置位置

旧文档中的 `nanobot.yml` 不再适合作为当前主配置。当前应以 `config.json` 为准。

MCP 示例：

```json
{
  "tools": {
    "mcpServers": {
      "weather": {
        "command": "python",
        "args": ["weather_server.py"],
        "enabledTools": ["*"]
      }
    }
  }
}
```

---

## 4.13 Cron 与 Heartbeat

### Cron

相关文件：

```text
cron/service.py
cron/types.py
agent/tools/cron.py
```

核心类型：

```text
CronSchedule(kind="at" | "every" | "cron")
CronPayload
CronJobState
CronJob
CronStore
```

持久化：

```text
workspace/cron/jobs.json
```

工具参数层支持：

- `every_seconds`
- `cron_expr`
- `tz`
- `at`
- `action`

底层存储会转换成 `CronSchedule`。

### Heartbeat

相关文件：

```text
heartbeat/service.py
templates/HEARTBEAT.md
templates/heartbeat.md
```

处理流程：

```text
HeartbeatService._tick()
  -> 读取 HEARTBEAT.md
  -> _decide(): 让模型调用 heartbeat 工具判断是否执行
  -> 如果应该执行:
       调用 on_execute
       根据响应决定是否通知用户
```

和 Cron 不同，Heartbeat 是“周期性判断是否有事要做”，不是固定 payload 到点执行。

---

## 4.14 关键代码片段解读

### 片段 1：消息结构

```python
@dataclass
class InboundMessage:
    channel: str
    sender_id: str
    chat_id: str
    content: str
    timestamp: datetime = field(default_factory=datetime.now)
    media: list[str] = field(default_factory=list)
    metadata: dict[str, Any] = field(default_factory=dict)
    session_key_override: str | None = None

    @property
    def session_key(self) -> str:
        return self.session_key_override or f"{self.channel}:{self.chat_id}"
```

解读：

- `channel + chat_id` 是默认会话隔离维度。
- `session_key_override` 允许 SubAgent、Cron、Heartbeat 等把事件注入指定会话。
- `metadata` 用于携带平台特定信息和内部事件标记。

### 片段 2：工具执行入口

```text
AgentRunner._run_tool()
  -> ToolRegistry.prepare_call()
  -> tool.execute(**params)
  -> classify violation
  -> normalize result
```

解读：

- 工具执行不是直接按名字调用函数。
- 中间有参数校验、错误分类、超时、结果截断。
- SSRF 和 workspace boundary 会以不同方式反馈给模型。

### 片段 3：MCP 注册流程

```text
connect_mcp_servers()
  -> ClientSession
  -> list_tools()
  -> MCPToolWrapper
  -> registry.register()
  -> list_resources()
  -> MCPResourceWrapper
  -> list_prompts()
  -> MCPPromptWrapper
```

解读：

- 当前 MCP 集成已经不只是 tools。
- 命名带 server 前缀，避免多个 MCP Server 工具重名。
- 支持 `enabledTools` 过滤。

### 片段 4：记忆归档

```text
Session.messages
  -> Consolidator.maybe_consolidate_by_tokens()
  -> archive(chunk)
  -> MemoryStore.append_history(summary)
  -> session.last_consolidated = end_idx
```

解读：

- session 里的旧消息不一定永久塞进 prompt。
- 归档后通过 `last_consolidated` 标记已处理边界。
- Dream 后续再从 `history.jsonl` 中提炼长期记忆。

---

## 4.15 面试高频题

### Q1: 请描述 AgentLoop 的执行流程

> "AgentLoop 从 MessageBus 的 inbound 队列消费 InboundMessage，先确定 session key 并加载 session，然后按状态机恢复 checkpoint、触发必要的上下文压缩、处理内置命令、构建 messages、调用 AgentRunner 执行模型与工具循环，最后保存 session 并发布 OutboundMessage 到 outbound 队列。它是运行时编排层。"

### Q2: AgentRunner 和 AgentLoop 如何分工？

> "AgentLoop 管产品运行时：消息、会话、记忆、上下文、SubAgent、输出；AgentRunner 管执行循环：调用 Provider、处理 tool calls、执行工具、维护工具结果预算、streaming 和 checkpoint。这样 AgentRunner 可以复用于主 Agent、SubAgent 等不同场景。"

### Q3: 当前记忆系统和旧文档有什么不同？

> "旧文档常讲 MEMORY.md + HISTORY.md + MemoryConsolidator + save_memory。当前源码主线是 MEMORY.md + history.jsonl，HISTORY.md 只是 legacy 迁移来源。轻量压缩由 Consolidator 完成，长期记忆由 Dream 定时读取 history.jsonl 并编辑 MEMORY.md、USER.md 等文件。"

### Q4: 如何新增一个工具？

> "新增工具一般在 nanobot/agent/tools 下实现 Tool 子类，提供 name、description、parameters 和 execute。如果需要运行时上下文，可以实现 ContextAware 或通过 create(ctx) 从 ToolContext 获取 workspace、bus、memory、cron_service 等。ToolLoader 会自动发现并按 scope 注册到 ToolRegistry。"

### Q5: 如何新增一个 Channel？

> "新增 Channel 需要继承 BaseChannel，实现 start、stop、send 等方法，并在收到平台消息时调用 _handle_message 或发布 InboundMessage。内置 Channel 放到 nanobot/channels 目录后，registry 会通过 pkgutil 自动发现；外部插件可以通过 entry_points 的 nanobot.channels 注册。"

### Q6: 为什么工具结果要截断或持久化？

> "工具结果可能非常大，比如搜索结果、文件内容、日志输出。如果完整塞回模型上下文，会浪费 token，甚至超过上下文窗口。AgentRunner 通过 max_tool_result_chars、microcompact、tool result budget 和持久化机制控制上下文大小，同时保留模型继续推理所需的信息。"

---

## 4.16 本章总结

### 当前源码阅读地图

```text
消息入口:
  channels/base.py
  bus/events.py
  bus/queue.py

核心运行:
  agent/loop.py
  agent/runner.py

工具:
  agent/tools/base.py
  agent/tools/registry.py
  agent/tools/loader.py
  agent/tools/mcp.py

记忆:
  session/manager.py
  agent/memory.py

长期运行:
  agent/subagent.py
  cron/service.py
  heartbeat/service.py

配置:
  config/schema.py
  cli/commands.py
```

### 必须纠正的旧说法

| 旧说法 | 当前正确说法 |
|---|---|
| `MemoryConsolidator` | `Consolidator` + `Dream` |
| `HISTORY.md` 主历史 | `memory/history.jsonl` 主历史 |
| `save_memory()` 方法主导记忆 | Dream 两阶段长期记忆处理 |
| `nanobot.yml` | `config.json` |
| 手动注册 Channel | pkgutil + entry_points 自动发现 |
| MCP 只包装 tool | MCP tools/resources/prompts 都可包装 |
| AgentLoop 是简单消费循环 | AgentLoop 是带状态恢复、压缩、checkpoint 的编排层 |

> 本章最重要的阅读方法：不要逐行背旧文档伪代码，而是沿着“消息 -> AgentLoop -> AgentRunner -> ToolRegistry -> Memory/Session -> Outbound”的主链路读当前源码。读通这条链路，nanobot 的架构就会非常清楚。

