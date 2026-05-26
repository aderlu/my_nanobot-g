# 07 - 记忆系统实战（当前项目校准版）

> **本章目标**：基于当前 `nanobot-main` 源码，理解 nanobot 的真实记忆系统：Session 短期会话、`history.jsonl` 历史归档、`MEMORY.md` 长期记忆、`Consolidator` 轻量压缩，以及 `Dream` 两阶段长期记忆整理。

---

## 目录

- [7.1 为什么 Agent 需要记忆](#71-为什么-agent-需要记忆)
- [7.2 记忆系统的核心挑战](#72-记忆系统的核心挑战)
- [7.3 当前 nanobot 的三层记忆架构](#73-当前-nanobot-的三层记忆架构)
- [7.4 MemoryStore：文件 I/O 层](#74-memorystore文件-io-层)
- [7.5 Session：短期会话历史](#75-session短期会话历史)
- [7.6 Consolidator：轻量历史归档](#76-consolidator轻量历史归档)
- [7.7 Dream：长期记忆整理](#77-dream长期记忆整理)
- [7.8 完整数据流](#78-完整数据流)
- [7.9 与旧版文档的关键差异](#79-与旧版文档的关键差异)
- [7.10 与其他记忆方案对比](#710-与其他记忆方案对比)
- [7.11 实战练习](#711-实战练习)
- [7.12 面试高频题](#712-面试高频题)
- [7.13 本章小结](#713-本章小结)

---

## 7.1 为什么 Agent 需要记忆

无记忆 Agent 的问题很明显：

```text
用户: 我叫张三，最近在做 Kubernetes 迁移。
Agent: 好的，我记住了。

下一次会话:
用户: 我现在的项目是什么？
Agent: 抱歉，我不知道。
```

Agent 需要记忆来解决三个问题：

| 问题 | 记忆的作用 |
|---|---|
| 会话连续性 | 当前对话中不要重复问背景 |
| 跨会话持久化 | 记住用户偏好、项目事实、长期目标 |
| 上下文窗口限制 | 旧消息不能无限塞进 prompt，需要摘要归档 |

### 记忆赋予 Agent 的能力

1. **个性化**：知道用户偏好和背景。
2. **项目连续性**：知道当前 workspace 的历史决策。
3. **长期任务**：配合 Heartbeat / Cron 追踪持续目标。
4. **上下文压缩**：把不适合直接放进 prompt 的旧消息归档。

---

## 7.2 记忆系统的核心挑战

### 7.2.1 上下文窗口限制

LLM 有上下文窗口，不能无限输入历史消息。

```text
Session 消息越来越长
  -> prompt token 超过预算
  -> 成本升高 / 响应变慢 / 直接报错
```

所以 Agent 需要：

- 保留最近对话。
- 摘要旧对话。
- 把真正重要的信息沉淀到长期记忆。

### 7.2.2 记忆质量问题

长期记忆不是越多越好。

坏记忆会导致：

- 错误事实持续污染后续回答。
- 无关历史占用上下文。
- 用户临时指令被误当成长期偏好。
- 敏感信息被不必要保存。

### 7.2.3 文件存储 vs 数据库

nanobot 当前选择以文件存储为主：

| 优点 | 说明 |
|---|---|
| 透明 | 用户可以直接查看和编辑 Markdown / JSONL |
| 轻量 | 不依赖数据库或向量库 |
| 易迁移 | workspace 目录即记忆边界 |
| 易调试 | 文件变化直接可见 |

缺点：

- 没有天然语义检索。
- 大规模历史查询能力弱。
- 需要设计压缩和整理机制。

---

## 7.3 当前 nanobot 的三层记忆架构

当前源码不再是旧文档里的“`MEMORY.md + HISTORY.md` 双层记忆”，而是更准确的三层：

```text
第一层：短期会话
  SessionManager
  workspace/sessions/*.jsonl

第二层：历史归档
  MemoryStore.append_history()
  workspace/memory/history.jsonl

第三层：长期记忆
  memory/MEMORY.md
  SOUL.md
  USER.md
  由 Dream 定时整理
```

### 架构图

```text
┌──────────────────────────────────────────────┐
│                 当前会话 Session              │
│  最近消息、工具调用、assistant 回复            │
│  存储: sessions/<session_key>.jsonl           │
└───────────────────┬──────────────────────────┘
                    │ 超过上下文预算
                    v
┌──────────────────────────────────────────────┐
│              Consolidator 轻量归档            │
│  把旧消息摘要写入 history.jsonl                │
│  更新 session.last_consolidated               │
└───────────────────┬──────────────────────────┘
                    │ 定时批处理
                    v
┌──────────────────────────────────────────────┐
│                  Dream 长期整理               │
│  读取未处理 history.jsonl                     │
│  分析长期价值，编辑 MEMORY.md / USER.md        │
└──────────────────────────────────────────────┘
```

### 关键设计决策

| 设计 | 当前做法 |
|---|---|
| 短期记忆 | Session JSONL |
| 中期历史 | `memory/history.jsonl` |
| 长期事实 | `memory/MEMORY.md` |
| 用户画像 | `USER.md` |
| Agent 人格 | `SOUL.md` |
| 历史压缩 | `Consolidator` |
| 长期整理 | `Dream` |
| 旧历史迁移 | `HISTORY.md -> history.jsonl` |

---

## 7.4 MemoryStore：文件 I/O 层

文件：`nanobot/agent/memory.py`

### 7.4.1 管理的文件

`MemoryStore` 是纯文件 I/O 层，负责读写：

```text
workspace/
├── memory/
│   ├── MEMORY.md          # 长期记忆
│   ├── history.jsonl      # 当前主历史归档
│   ├── HISTORY.md         # legacy 迁移来源
│   ├── .cursor            # history.jsonl 当前 cursor
│   └── .dream_cursor      # Dream 已处理 cursor
├── SOUL.md                # Agent 身份/人格
└── USER.md                # 用户画像
```

### 7.4.2 关键方法

| 方法 | 作用 |
|---|---|
| `read_memory()` | 读取 `memory/MEMORY.md` |
| `write_memory()` | 写入 `memory/MEMORY.md` |
| `read_soul()` / `write_soul()` | 读写 `SOUL.md` |
| `read_user()` / `write_user()` | 读写 `USER.md` |
| `get_memory_context()` | 构造注入 prompt 的长期记忆片段 |
| `append_history()` | 向 `history.jsonl` 追加记录 |
| `read_unprocessed_history()` | 读取 Dream 尚未处理的历史 |
| `compact_history()` | 控制 history 条目数量 |
| `raw_archive()` | LLM 压缩失败时降级归档 |

### 7.4.3 history.jsonl 结构

当前历史记录是 JSONL，每行一条记录：

```json
{"cursor":1,"timestamp":"2026-05-26T10:00:00Z","content":"用户讨论了项目架构..."}
{"cursor":2,"timestamp":"2026-05-26T11:00:00Z","content":"Agent 总结了工具系统..."}
```

`cursor` 的作用：

- 标记历史顺序。
- Dream 可以增量处理。
- `.dream_cursor` 记录已处理位置。

### 7.4.4 legacy HISTORY.md 迁移

当前源码保留了旧文件迁移逻辑：

```text
如果 memory/HISTORY.md 存在
且 history.jsonl 为空
  -> 解析 HISTORY.md
  -> 转换为 history.jsonl
  -> HISTORY.md 重命名为 HISTORY.md.bak
```

这意味着：

> `HISTORY.md` 不是当前主历史文件，只是旧版本兼容入口。

---

## 7.5 Session：短期会话历史

文件：`nanobot/session/manager.py`

### 7.5.1 Session 的概念

Session 是当前会话的短期记忆。

核心字段：

```text
key
created_at
updated_at
metadata
messages
last_consolidated
```

### 7.5.2 存储位置

```text
workspace/sessions/<safe_session_key>.jsonl
```

默认 session key 来自 `InboundMessage`：

```text
session_key = session_key_override or f"{channel}:{chat_id}"
```

例如：

```text
telegram:123456
discord:guild_1:channel_2
websocket:session_xxx
```

### 7.5.3 JSONL 格式

Session 文件第一行通常是 metadata，后续是 messages：

```json
{"key":"cli:default","created_at":"...","updated_at":"...","metadata":{},"last_consolidated":0}
{"role":"user","content":"你好","timestamp":"..."}
{"role":"assistant","content":"你好，有什么可以帮你？","timestamp":"..."}
```

### 7.5.4 last_consolidated

`last_consolidated` 表示前多少条 session 消息已经被归档。

作用：

```text
Session.messages:
  [已归档消息 ...][未归档消息 ...]
                 ^
                 last_consolidated
```

构造模型上下文时，通常只取未归档部分和最近消息，避免重复塞入旧内容。

---

## 7.6 Consolidator：轻量历史归档

文件：`nanobot/agent/memory.py`

### 7.6.1 作用

`Consolidator` 解决的是上下文窗口压力。

它不是长期记忆整理器，而是轻量归档器：

```text
旧 session 消息太多
  -> 选择一段旧消息
  -> 调用 LLM 摘要
  -> 写入 history.jsonl
  -> 更新 last_consolidated
```

### 7.6.2 触发条件

核心方法：

```text
maybe_consolidate_by_tokens(session, ...)
```

它会估算：

- 当前 session 未归档历史 token。
- 模型上下文窗口。
- 目标压缩比例。
- 是否存在安全压缩边界。

### 7.6.3 压缩边界

Consolidator 不会随便截断消息，而是倾向选择用户消息边界：

```text
user -> assistant -> tool -> assistant
user -> assistant
^ 适合在完整 turn 边界压缩
```

这样能减少工具调用和 assistant 消息被截断后变成非法上下文的风险。

### 7.6.4 archive()

`archive(messages)` 的流程：

```text
1. 把 messages 格式化为文本
2. 构造 consolidator_archive prompt
3. 调用 LLM 总结
4. store.append_history(summary)
5. 如果 LLM 失败，store.raw_archive(messages)
```

注意：

> 这里写入的是 `history.jsonl`，不是 `HISTORY.md`。

### 7.6.5 失败降级

如果 LLM 压缩失败：

```text
raw_archive()
  -> 把原始消息格式化后截断
  -> 写入 history.jsonl
```

这样保证不会因为总结失败而丢失历史。

---

## 7.7 Dream：长期记忆整理

文件：`nanobot/agent/memory.py`

### 7.7.1 Dream 的定位

`Dream` 是更重的长期记忆处理器。

它不是每轮对话都跑，而是通过 Cron / 系统任务定时执行。

核心目标：

```text
从 history.jsonl 中找出值得长期保存的信息，
再编辑 MEMORY.md / USER.md 等文件。
```

### 7.7.2 两阶段流程

```text
Phase 1: 分析
  输入:
    - 未处理的 history.jsonl 条目
    - 当前 MEMORY.md
    - 当前 SOUL.md
    - 当前 USER.md
  输出:
    - 哪些信息值得保留
    - 应该修改哪些文件

Phase 2: 执行
  使用受限工具编辑文件
  更新 MEMORY.md / USER.md / skills 等允许范围
```

### 7.7.3 Dream 工具集

Dream 会构建一个最小工具注册表：

```text
ReadFileTool
EditFileTool
WriteFileTool
```

并限制写入范围：

- workspace 内。
- `skills/` 相关目录。
- 记忆文件。

这样避免 Dream 拥有过宽执行权限。

### 7.7.4 cursor 机制

Dream 用 `.dream_cursor` 记录处理进度：

```text
last_cursor = store.get_last_dream_cursor()
entries = store.read_unprocessed_history(since_cursor=last_cursor)
```

只有成功处理后才推进 cursor：

```text
store.set_last_dream_cursor(new_cursor)
```

好处：

- 失败后下次可重试。
- 不会静默丢失未处理历史。
- 可以批量处理。

### 7.7.5 MEMORY.md 年龄标注

当前 Dream 会对 `MEMORY.md` 内容加年龄注释辅助模型判断：

```text
_annotate_with_ages()
```

但 `SOUL.md` 和 `USER.md` 不做年龄标注。

---

## 7.8 完整数据流

### 正常对话

```text
用户消息
  -> InboundMessage
  -> AgentLoop
  -> SessionManager.get_or_create()
  -> AgentRunner
  -> Session.messages 追加 user/assistant
  -> SessionManager.save()
```

### 上下文压缩

```text
Session 未归档消息变多
  -> Consolidator.maybe_consolidate_by_tokens()
  -> pick_consolidation_boundary()
  -> archive(old_messages)
  -> MemoryStore.append_history(summary)
  -> session.last_consolidated = end_idx
  -> SessionManager.save()
```

### 长期记忆更新

```text
Cron 系统任务触发 Dream
  -> Dream.run()
  -> read_unprocessed_history(.dream_cursor)
  -> Phase 1 分析
  -> Phase 2 编辑 MEMORY.md / USER.md
  -> set_last_dream_cursor()
  -> compact_history()
```

### 文件关系图

```text
sessions/*.jsonl
  保存当前会话历史
        |
        | Consolidator
        v
memory/history.jsonl
  保存归档摘要和原始降级归档
        |
        | Dream
        v
memory/MEMORY.md + USER.md + SOUL.md
  长期事实、用户画像、身份层信息
```

---

## 7.9 与旧版文档的关键差异

| 旧文档说法 | 当前源码事实 |
|---|---|
| Nanobot 双层记忆：`MEMORY.md + HISTORY.md` | 当前是 Session + `history.jsonl` + `MEMORY.md/USER.md/SOUL.md` |
| `HISTORY.md` 是历史时间线 | `HISTORY.md` 只是 legacy 迁移来源 |
| `MemoryConsolidator` 类 | 当前真实类名是 `Consolidator` |
| `save_memory` 虚拟工具 | 当前长期记忆主线是 `Dream` 两阶段处理 |
| 压缩后更新 `MEMORY.md` 和 `HISTORY.md` | Consolidator 写 `history.jsonl`，Dream 后续更新长期文件 |
| 每轮都可能保存长期记忆 | 长期整理由 Dream 定时批处理 |

最重要的纠正：

> 当前记忆系统不是“每轮对话直接整理 MEMORY.md”，而是“短期 session -> 中期 history.jsonl -> Dream 长期整理”。

---

## 7.10 与其他记忆方案对比

| 方案 | 优点 | 缺点 | nanobot 当前是否采用 |
|---|---|---|---|
| 上下文窗口直接保存 | 简单 | 容易爆上下文 | 只保存短期 |
| Markdown 长期记忆 | 透明、可编辑 | 检索能力弱 | 采用 |
| JSONL 历史归档 | 易追加、易增量处理 | 可读性不如 Markdown | 采用 |
| 向量数据库 | 语义检索强 | 需要额外服务和召回策略 | 未作为核心依赖 |
| 关系数据库 | 查询强、结构化 | 部署更重 | 未作为核心依赖 |
| 知识图谱 | 结构化关系强 | 构建复杂 | 未采用 |

### 为什么当前不用向量库作为核心？

适合的回答：

> "nanobot 的定位是轻量 Agent Runtime，所以核心记忆选择文件存储。文件方案透明、易调试、易迁移，不需要额外基础设施。向量库适合大规模语义检索，但会引入 embedding、召回、重排、数据一致性等复杂度。nanobot 当前把重点放在 session 压缩、history.jsonl 归档和 Dream 长期整理上。"

---

## 7.11 实战练习

### 练习 1：观察 Session 文件

1. 启动：

```bash
nanobot agent --config config.json
```

2. 对话几轮：

```text
我叫张三，是后端开发。
我最近在学习 Kubernetes。
请记住我偏好 Python。
```

3. 查看：

```bash
Get-ChildItem .\sessions
Get-Content .\sessions\*.jsonl -TotalCount 20
```

观察：

- 第一行 metadata。
- 后续 user / assistant 消息。
- `last_consolidated` 字段。

### 练习 2：观察 history.jsonl

进行较长对话或调小上下文预算后，观察：

```bash
Get-Content .\memory\history.jsonl
```

你应该看到类似：

```json
{"cursor":1,"timestamp":"...","content":"...summary..."}
```

### 练习 3：手动编辑长期记忆

编辑：

```text
memory/MEMORY.md
```

加入：

```markdown
# Long-term Memory

- 用户叫张三。
- 用户偏好 Python。
- 用户当前项目是 Kubernetes 迁移。
```

重启 Agent 后询问：

```text
我当前项目是什么？
```

### 练习 4：理解 Dream

如果启用了 Gateway 和 Dream 系统任务，观察：

```bash
Get-Content .\memory\.dream_cursor
Get-Content .\memory\MEMORY.md
```

思考：

- 哪些 history 条目值得进入 MEMORY？
- 哪些只是普通聊天，不该长期保存？

---

## 7.12 面试高频题

### 题目 1：nanobot 当前记忆系统是如何设计的？

> "当前 nanobot 是三层记忆。第一层是 SessionManager，保存当前会话短期历史到 sessions/*.jsonl；第二层是 Consolidator，当上下文超过预算时，把旧消息摘要归档到 memory/history.jsonl；第三层是 Dream，定时读取未处理 history.jsonl，分析长期价值，并编辑 MEMORY.md、USER.md 等长期文件。"

### 题目 2：`MEMORY.md` 和 `history.jsonl` 有什么区别？

> "`MEMORY.md` 是长期事实，内容应该精炼、稳定，会进入长期记忆上下文；`history.jsonl` 是历史归档，用于保存压缩后的旧对话和 Dream 的输入，它更像原材料和时间线。`history.jsonl` 不等同于最终长期记忆。"

### 题目 3：为什么 `HISTORY.md` 不再是主历史文件？

> "当前源码已经把主历史改成 `history.jsonl`，因为 JSONL 更适合程序增量处理、cursor 标记、压缩和修复。`HISTORY.md` 只作为旧版本迁移来源，迁移后会备份。"

### 题目 4：Consolidator 和 Dream 的区别是什么？

> "Consolidator 是轻量压缩器，主要为了解决当前 session 上下文太长的问题，把旧消息摘要到 history.jsonl。Dream 是长期记忆处理器，它定时读取 history.jsonl，判断哪些信息值得长期保存，再编辑 MEMORY.md、USER.md 等文件。一个解决上下文预算，一个解决长期学习。"

### 题目 5：如何防止记忆污染？

> "可以从三层控制：第一，短期消息不直接变长期记忆；第二，Consolidator 只做归档摘要，不直接写 MEMORY；第三，Dream 通过两阶段分析和受限工具编辑长期文件。还可以让用户手动编辑 MEMORY.md，或增加确认机制、敏感信息过滤、记忆评分和过期策略。"

### 题目 6：如果让你改进记忆系统，你会怎么做？

> "我会保留文件透明性的基础上增加语义索引层，比如对 history.jsonl 和 MEMORY.md 建 embedding 索引；再加入记忆置信度、来源、过期时间和用户确认机制。这样既不牺牲 nanobot 的轻量和可调试性，又能提升大规模历史下的召回能力。"

---

## 7.13 本章小结

### 核心知识点

```text
当前 nanobot 记忆系统:

SessionManager
  -> sessions/*.jsonl
  -> 当前会话短期历史

Consolidator
  -> memory/history.jsonl
  -> 上下文超预算时归档旧消息

Dream
  -> MEMORY.md / USER.md / SOUL.md
  -> 定时整理长期记忆
```

### 面试记忆清单

| 概念 | 准确说法 |
|---|---|
| `MEMORY.md` | 长期事实记忆 |
| `history.jsonl` | 当前主历史归档 |
| `HISTORY.md` | legacy 迁移来源 |
| `Session` | 当前会话短期历史 |
| `last_consolidated` | session 中已归档消息边界 |
| `Consolidator` | 轻量压缩归档 |
| `Dream` | 两阶段长期记忆整理 |
| `.cursor` | history 写入 cursor |
| `.dream_cursor` | Dream 处理进度 |

> 本章最重要的更新：不要再把 nanobot 记忆系统讲成 `MEMORY.md + HISTORY.md + save_memory`。当前真实主线是 `Session -> history.jsonl -> Dream -> MEMORY.md/USER.md`。

