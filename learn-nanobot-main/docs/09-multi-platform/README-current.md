# 09 - 多平台接入（当前项目校准版）

> **本章目标**：基于当前 `nanobot-main` 源码，理解 nanobot 如何通过 Channel 适配器、MessageBus 双队列、ChannelManager 出站调度和 session key 机制，实现 CLI、WebUI、Telegram、Discord、飞书、钉钉、微信、QQ、Email、Matrix 等多平台接入。

---

## 目录

- [9.1 多平台支持概述](#91-多平台支持概述)
- [9.2 当前内置 Channel 列表](#92-当前内置-channel-列表)
- [9.3 MessageBus 架构](#93-messagebus-架构)
- [9.4 InboundMessage 与 OutboundMessage](#94-inboundmessage-与-outboundmessage)
- [9.5 BaseChannel 适配器模式](#95-basechannel-适配器模式)
- [9.6 ChannelRegistry：自动发现机制](#96-channelregistry自动发现机制)
- [9.7 ChannelManager：出站路由与发送策略](#97-channelmanager出站路由与发送策略)
- [9.8 session_key 会话隔离机制](#98-session_key-会话隔离机制)
- [9.9 多平台完整消息流](#99-多平台完整消息流)
- [9.10 新增平台的正确方式](#910-新增平台的正确方式)
- [9.11 实战练习](#911-实战练习)
- [9.12 面试高频题](#912-面试高频题)
- [9.13 本章小结](#913-本章小结)

---

## 9.1 多平台支持概述

nanobot 的多平台能力不是把每个平台逻辑写进 Agent 核心，而是通过 Channel 适配层把平台差异收敛成统一消息结构。

核心思想：

```text
不同平台原始消息
  -> Channel 适配
  -> InboundMessage
  -> MessageBus
  -> AgentLoop
```

回复方向：

```text
AgentLoop
  -> OutboundMessage
  -> MessageBus
  -> ChannelManager
  -> 对应 Channel.send()
```

### 为什么需要多平台支持

| 场景 | 价值 |
|---|---|
| 个人助手 | CLI / WebUI / Telegram / 微信 |
| 团队协作 | Discord / Slack / 飞书 / 钉钉 / Teams |
| 企业集成 | Email / 企业微信 / Matrix / WebSocket |
| 自动化任务 | Cron / Heartbeat 事件注入到会话 |

Agent 核心不关心平台 API，平台差异都被 Channel 层吸收。

---

## 9.2 当前内置 Channel 列表

当前 `nanobot/channels/` 中可见内置 Channel：

| 平台 | 文件 | 说明 |
|---|---|---|
| Telegram | `telegram.py` | Telegram Bot |
| Discord | `discord.py` | Discord Bot |
| Slack | `slack.py` | Slack Bot / App |
| 飞书/Lark | `feishu.py` | 飞书企业协作 |
| 钉钉 | `dingtalk.py` | DingTalk |
| 企业微信 | `wecom.py` | WeCom |
| 微信 | `weixin.py` | Weixin |
| QQ | `qq.py` | QQ |
| WhatsApp | `whatsapp.py` | WhatsApp bridge |
| Matrix | `matrix.py` | Matrix |
| Email | `email.py` | IMAP/SMTP 邮件 |
| Microsoft Teams | `msteams.py` | Teams |
| MoChat | `mochat.py` | MoChat |
| WebSocket | `websocket.py` | WebUI / Gateway 通道 |

注意：

> 平台列表应以 `nanobot/channels/` 实际文件为准。旧文档里的 8+ 平台列表已经偏少，并且旧文档中的 `wechat.py` 对当前源码不准确，当前是 `weixin.py` 和 `wecom.py`。

---

## 9.3 MessageBus 架构

文件：

```text
nanobot/bus/events.py
nanobot/bus/queue.py
```

`MessageBus` 很简单：

```python
class MessageBus:
    def __init__(self):
        self.inbound: asyncio.Queue[InboundMessage] = asyncio.Queue()
        self.outbound: asyncio.Queue[OutboundMessage] = asyncio.Queue()
```

### 双队列模型

```text
Channel -> inbound queue -> AgentLoop

AgentLoop -> outbound queue -> ChannelManager -> Channel
```

### 为什么不用直接调用？

| 直接调用 | MessageBus |
|---|---|
| Channel 需要知道 Agent 实现 | Channel 只发布消息 |
| Agent 需要知道平台 API | Agent 只发布 OutboundMessage |
| 难以并发和测试 | 队列天然异步、可测试 |
| 多平台耦合严重 | 平台与核心解耦 |

---

## 9.4 InboundMessage 与 OutboundMessage

### 9.4.1 InboundMessage

当前字段：

```python
channel: str
sender_id: str
chat_id: str
content: str
timestamp: datetime
media: list[str]
metadata: dict[str, Any]
session_key_override: str | None
```

默认 session key：

```python
return self.session_key_override or f"{self.channel}:{self.chat_id}"
```

字段含义：

| 字段 | 作用 |
|---|---|
| `channel` | 消息来源平台 |
| `sender_id` | 发送者 ID |
| `chat_id` | 会话/群/频道 ID |
| `content` | 文本内容 |
| `media` | 媒体 URL 或路径 |
| `metadata` | 平台特定信息或内部事件标记 |
| `session_key_override` | 覆盖默认 session key |

### 9.4.2 OutboundMessage

当前字段：

```python
channel: str
chat_id: str
content: str
reply_to: str | None
media: list[str]
metadata: dict[str, Any]
buttons: list[list[str]]
```

`metadata` 可携带：

- `_progress`
- `_tool_hint`
- `_stream_delta`
- `_stream_end`
- `_reasoning_delta`
- `_agent_ui`
- `message_id`
- trace flags

不同 Channel 可以选择支持或忽略这些字段。

---

## 9.5 BaseChannel 适配器模式

文件：`nanobot/channels/base.py`

### 核心方法

```text
start()
stop()
send(msg)
send_delta(chat_id, delta, metadata)
send_reasoning_delta(chat_id, delta, metadata)
send_reasoning_end(chat_id, metadata)
supports_streaming()
is_allowed(sender_id)
_handle_message(...)
default_config()
```

### _handle_message()

`_handle_message()` 是很多 Channel 的入口辅助方法。

它负责：

1. 检查发送者权限。
2. 处理 pairing code。
3. 构造 `InboundMessage`。
4. 发布到 `MessageBus.inbound`。

简化流程：

```text
平台 raw event
  -> 提取 sender_id / chat_id / content / metadata
  -> BaseChannel._handle_message()
  -> bus.publish_inbound(InboundMessage)
```

### 权限模型

当前 BaseChannel 支持：

- `allowFrom` / `allow_from`
- pairing store
- 未授权时发送 pairing code

这让 Channel 接入不是“任何人都能调用 Agent”，而是有基础访问控制。

---

## 9.6 ChannelRegistry：自动发现机制

文件：`nanobot/channels/registry.py`

当前 Channel 发现不是旧文档里的“手动注册到 ChannelManager”，而是：

### 内置 Channel

```python
pkgutil.iter_modules(nanobot.channels.__path__)
```

扫描 `nanobot/channels/` 目录，跳过：

```text
base
manager
registry
```

然后加载每个模块中的 `BaseChannel` 子类。

### 外部插件

通过 entry_points：

```text
group="nanobot.channels"
```

### 合并策略

```text
external plugins + builtin channels
```

如果外部插件和内置 Channel 同名，内置优先。

### 新增内置 Channel 的意义

只要：

1. 在 `nanobot/channels/` 新增模块。
2. 定义 `BaseChannel` 子类。
3. 实现必要方法。

就能被自动发现。

---

## 9.7 ChannelManager：出站路由与发送策略

文件：`nanobot/channels/manager.py`

### 9.7.1 核心职责

| 职责 | 说明 |
|---|---|
| 初始化 Channel | 调用 `discover_all()` |
| 应用配置 | 读取 `config.channels.<name>` |
| 启动/停止 | `start_all()` / `stop_all()` |
| 出站分发 | 消费 `bus.outbound` |
| 路由消息 | 根据 `msg.channel` 找 Channel |
| 重试 | 发送失败指数退避 |
| 流式优化 | 合并连续 `_stream_delta` |
| 进度过滤 | 控制 progress / tool hints |
| 去重 | 抑制重复 outbound |

### 9.7.2 Streaming delta 合并

WebUI 或支持 streaming 的 Channel 会收到 `_stream_delta`。

ChannelManager 会合并连续 delta：

```text
delta 1
delta 2
delta 3
  -> 合并成一次发送
```

好处：

- 降低平台 API 调用频率。
- 改善流式响应延迟。
- 避免消息过碎。

### 9.7.3 progress / tool hints 过滤

配置：

```json
{
  "channels": {
    "sendProgress": true,
    "sendToolHints": false
  }
}
```

Channel 也可以单独覆盖：

```json
{
  "channels": {
    "telegram": {
      "sendProgress": false
    }
  }
}
```

### 9.7.4 发送失败重试

全局配置：

```json
{
  "channels": {
    "sendMaxRetries": 3
  }
}
```

当前重试延迟类似：

```text
1s -> 2s -> 4s
```

---

## 9.8 session_key 会话隔离机制

### 9.8.1 默认规则

默认：

```text
session_key = f"{channel}:{chat_id}"
```

例子：

```text
telegram:123456
discord:987654
feishu:oc_xxx
websocket:session_abc
```

### 9.8.2 作用

| 作用 | 说明 |
|---|---|
| 会话隔离 | 不同平台/群聊不会混用历史 |
| 文件存储 | SessionManager 用 key 生成 jsonl 文件 |
| 子任务回注 | SubAgent 通过 override 注入原会话 |
| Cron 投递 | 定时任务可投递到指定 channel/chat |

### 9.8.3 session_key_override

`session_key_override` 用于内部事件或特殊场景：

```text
SubAgent 完成
  -> sender_id="subagent"
  -> session_key_override=origin_session_key
```

这样子 Agent 的结果会回到原始对话上下文，而不是创建新会话。

### 9.8.4 unified_session

配置：

```json
{
  "agents": {
    "defaults": {
      "unifiedSession": true
    }
  }
}
```

开启后可以让多平台共享一个统一 session，更适合“单用户多设备助手”场景。

---

## 9.9 多平台完整消息流

### 入站流程

```text
Telegram / Discord / Feishu / WebSocket
  -> Channel.start() 监听平台事件
  -> 解析 raw event
  -> BaseChannel._handle_message()
  -> InboundMessage
  -> MessageBus.publish_inbound()
  -> AgentLoop.run()
```

### Agent 处理

```text
AgentLoop
  -> 计算 session key
  -> SessionManager.get_or_create()
  -> 构建 messages
  -> AgentRunner.run()
  -> ToolRegistry 执行工具
  -> 保存 session
```

### 出站流程

```text
AgentLoop
  -> OutboundMessage
  -> MessageBus.publish_outbound()
  -> ChannelManager._dispatch_outbound()
  -> channel.send() / send_delta() / send_reasoning()
  -> 平台 API
  -> 用户收到回复
```

### 架构图

```text
┌──────────┐   ┌──────────────┐
│Telegram │   │Discord       │
└────┬─────┘   └──────┬───────┘
     │                │
     v                v
┌──────────────────────────────┐
│          BaseChannel          │
└──────────────┬───────────────┘
               v
┌──────────────────────────────┐
│        InboundMessage         │
└──────────────┬───────────────┘
               v
┌──────────────────────────────┐
│          MessageBus           │
└──────────────┬───────────────┘
               v
┌──────────────────────────────┐
│          AgentLoop            │
└──────────────┬───────────────┘
               v
┌──────────────────────────────┐
│        OutboundMessage        │
└──────────────┬───────────────┘
               v
┌──────────────────────────────┐
│        ChannelManager         │
└──────────────┬───────────────┘
               v
        对应平台 Channel
```

---

## 9.10 新增平台的正确方式

### 9.10.1 新建 Channel 类

创建：

```text
nanobot/channels/line.py
```

实现：

```python
from nanobot.channels.base import BaseChannel
from nanobot.bus.events import OutboundMessage

class LineChannel(BaseChannel):
    name = "line"

    async def start(self) -> None:
        ...

    async def stop(self) -> None:
        ...

    async def send(self, msg: OutboundMessage) -> None:
        ...

    @classmethod
    def default_config(cls) -> dict:
        return {
            "enabled": False,
            "channelAccessToken": "",
            "channelSecret": "",
            "allowFrom": [],
        }
```

### 9.10.2 入站消息

收到平台事件后调用：

```python
await self._handle_message(
    sender_id=user_id,
    chat_id=chat_id,
    content=text,
    metadata={"raw": raw_event},
)
```

### 9.10.3 配置

`config.json`：

```json
{
  "channels": {
    "line": {
      "enabled": true,
      "channelAccessToken": "${LINE_TOKEN}",
      "channelSecret": "${LINE_SECRET}",
      "allowFrom": []
    }
  }
}
```

### 9.10.4 自动发现

内置 Channel 放入 `nanobot/channels/` 后，`ChannelRegistry` 会自动扫描。

外部插件使用 entry_points：

```text
[project.entry-points."nanobot.channels"]
line = "my_plugin.line:LineChannel"
```

---

## 9.11 实战练习

### 练习 1：查看当前可用 Channel

```bash
nanobot channels-status
```

或：

```bash
nanobot status
```

观察：

- 哪些 Channel 已启用。
- 哪些配置缺失。
- 当前 workspace 和 config 路径。

### 练习 2：启动 Gateway

```bash
nanobot gateway --config config.json --port 8765
```

然后用 WebUI / WebSocket 与 Agent 对话。

### 练习 3：观察 session 隔离

分别从 CLI 和 WebUI 对话，然后查看：

```bash
Get-ChildItem .\sessions
```

你会看到不同 session key 对应的文件。

### 练习 4：测试 progress 配置

在 `config.json` 中切换：

```json
{
  "channels": {
    "sendProgress": false,
    "sendToolHints": false
  }
}
```

观察工具执行时是否发送进度消息。

---

## 9.12 面试高频题

### 题目 1：如何设计一个支持多平台的 Agent 系统？

> "我会把平台接入和 Agent 核心解耦。每个平台实现一个 Channel 适配器，把原始消息转换成统一的 InboundMessage；Agent 只消费 MessageBus 的 inbound 队列，不关心平台 API；回复统一封装为 OutboundMessage，再由 ChannelManager 根据 channel 路由到对应平台。这样新增平台只需要新增 Channel，不需要改 Agent 核心。"

### 题目 2：MessageBus 和直接调用有什么区别？

> "直接调用会让 Channel 依赖 Agent 实现，也会让 Agent 依赖平台 API。MessageBus 用 inbound/outbound 双队列解耦双方，Channel 只负责发布和发送消息，AgentLoop 只负责处理统一消息结构。这样异步、测试、多平台并发和错误隔离都更好。"

### 题目 3：ChannelManager 做了什么？

> "ChannelManager 负责初始化和启动所有 Channel，并消费 outbound 队列，把 OutboundMessage 路由到对应平台。它还处理发送失败重试、stream delta 合并、progress/tool hint 过滤和重复消息抑制。"

### 题目 4：session_key 如何设计？

> "默认 session key 是 channel:chat_id，这样不同平台、不同群聊或私聊天然隔离。对于 SubAgent、Cron、Heartbeat 等内部事件，可以用 session_key_override 注入到指定原会话。如果是单用户多设备助手，也可以开启 unifiedSession 共享会话。"

### 题目 5：新增平台需要改哪些地方？

> "内置平台只需要在 nanobot/channels 下新增一个继承 BaseChannel 的模块，实现 start、stop、send，并在收到平台消息时调用 _handle_message。ChannelRegistry 会通过 pkgutil 自动发现。外部插件可以通过 nanobot.channels entry_points 注册。"

---

## 9.13 本章小结

### 核心架构图

```text
Platform API
  -> Channel
  -> InboundMessage
  -> MessageBus.inbound
  -> AgentLoop
  -> MessageBus.outbound
  -> ChannelManager
  -> Channel
  -> Platform API
```

### 当前项目校准点

| 旧说法 | 当前准确说法 |
|---|---|
| 8+ 平台 | 当前内置 channel 已更多，应以 `nanobot/channels/` 为准 |
| `wechat.py` | 当前是 `weixin.py` 和 `wecom.py` |
| 新平台要注册到 ChannelManager | 当前内置通过 pkgutil 自动发现，插件通过 entry_points |
| session 只按平台用户 | 默认是 `channel:chat_id`，可 override，可 unified |
| Outbound 只是文本 | 当前支持 media、buttons、metadata、streaming、reasoning、agent UI |

### 面试记忆清单

| 概念 | 一句话 |
|---|---|
| BaseChannel | 平台适配器基类 |
| ChannelRegistry | 自动发现内置和插件 Channel |
| ChannelManager | 启停 Channel、出站路由、重试和 streaming 优化 |
| MessageBus | inbound/outbound 双队列 |
| InboundMessage | 平台消息统一结构 |
| OutboundMessage | Agent 回复统一结构 |
| session_key | 会话隔离键 |
| session_key_override | 内部事件注入指定会话 |
| allowFrom/pairing | Channel 权限控制 |

> 本章最重要的更新：当前多平台接入不是手动堆平台逻辑，而是 `BaseChannel + ChannelRegistry + ChannelManager + MessageBus` 的组合。新增平台的关键是适配消息结构，而不是改 Agent 核心。

