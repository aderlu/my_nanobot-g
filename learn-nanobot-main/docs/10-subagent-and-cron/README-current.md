# 10 - 子 Agent 与定时任务（当前项目校准版）

> **本章目标**：基于当前 `nanobot-main` 源码，理解 SubAgent、Cron、Heartbeat 的真实实现：`SpawnTool` 如何启动后台子 Agent，`CronService` 如何持久化和调度任务，`HeartbeatService` 如何周期性判断是否唤醒 Agent，以及三者如何与 AgentLoop 和 MessageBus 协作。

---

## 目录

- [10.1 为什么需要子 Agent 和定时任务](#101-为什么需要子-agent-和定时任务)
- [10.2 SubAgent 系统](#102-subagent-系统)
- [10.3 SpawnTool](#103-spawntool)
- [10.4 Cron 系统](#104-cron-系统)
- [10.5 CronTool](#105-crontool)
- [10.6 Heartbeat 心跳服务](#106-heartbeat-心跳服务)
- [10.7 Dream 系统任务](#107-dream-系统任务)
- [10.8 三者协作关系](#108-三者协作关系)
- [10.9 实战练习](#109-实战练习)
- [10.10 面试高频题](#1010-面试高频题)
- [10.11 本章小结](#1011-本章小结)

---

## 10.1 为什么需要子 Agent 和定时任务

主 Agent 的一次对话通常是同步的：用户发消息，Agent 处理，返回结果。

但真实系统里会遇到这些需求：

| 需求 | 单次对话的问题 | 当前 nanobot 的方案 |
|---|---|---|
| 后台长任务 | 用户不想一直等待 | SubAgent |
| 并行任务 | 一个 Agent 同时做多个任务会阻塞 | SubAgent + 并发限制 |
| 定时提醒 | 没有用户消息也要触发 | Cron |
| 周期检查 | 不知道是否有事，但需要定期观察 | Heartbeat |
| 长期记忆整理 | 不能每轮都重整理记忆 | Dream system job |

三类能力：

```text
SubAgent:
  按需启动的后台任务

Cron:
  到点执行的明确任务

Heartbeat:
  周期性判断是否有事要做
```

---

## 10.2 SubAgent 系统

文件：

```text
nanobot/agent/subagent.py
nanobot/agent/tools/spawn.py
```

### 10.2.1 核心类

| 类 | 作用 |
|---|---|
| `SubagentStatus` | 记录后台任务状态、阶段、工具事件、错误 |
| `_SubagentHook` | 捕获子 Agent 工具调用和迭代状态 |
| `SubagentManager` | 管理后台子 Agent 生命周期 |
| `SpawnTool` | 主 Agent 使用的工具入口 |

### 10.2.2 SubagentManager 职责

`SubagentManager` 负责：

- 限制子 Agent 并发。
- 为子 Agent 构建受限工具集。
- 运行独立 `AgentRunner`。
- 跟踪 `SubagentStatus`。
- checkpoint 子任务进度。
- 完成后把结果注入原会话。
- 按 session 取消子任务。

### 10.2.3 子 Agent 工具集

子 Agent 不直接复用主 Agent 的完整工具集，而是构建受限配置：

```text
_subagent_tools_config()
  -> exec
  -> web
  -> my
  -> image_generation
  -> ssrf_whitelist
```

然后：

```text
ToolLoader().load(ctx, registry, scope="subagent")
```

这样避免：

- 子 Agent 无限 spawn 子 Agent。
- 子 Agent 修改过多运行时状态。
- 后台任务权限过宽。

### 10.2.4 最大迭代次数

旧文档里常写 SubAgent 固定 15 次迭代。当前更准确：

```text
SubagentManager.max_iterations
  = 显式传入 max_iterations
  或 defaults.max_tool_iterations
```

AgentLoop 会同步运行时限制：

```text
_sync_subagent_runtime_limits()
```

所以不要把 “15 次” 当作固定事实，应以当前配置为准。

### 10.2.5 结果回报机制

子 Agent 完成后调用 `_announce_result()`。

它会构造一个内部入站消息：

```python
InboundMessage(
    channel=origin_channel,
    sender_id="subagent",
    chat_id=origin_chat_id,
    content=announcement,
    metadata={
        "injected_event": "subagent_result",
        "subagent_task_id": task_id,
    },
    session_key_override=origin_session_key,
)
```

关键点：

- `sender_id="subagent"` 标记来源。
- `session_key_override` 确保注入原会话。
- `metadata.injected_event` 让 AgentLoop 识别内部事件。

---

## 10.3 SpawnTool

文件：`nanobot/agent/tools/spawn.py`

### 10.3.1 工具名

```text
spawn
```

### 10.3.2 参数

```text
task: 子 Agent 任务描述
label: 可选显示标签
```

### 10.3.3 执行流程

```text
主 Agent 决定调用 spawn
  -> SpawnTool.execute(task, label)
  -> 检查当前运行中子 Agent 数量
  -> 超过 max_concurrent_subagents 则拒绝
  -> SubagentManager.spawn()
  -> asyncio.create_task(_run_subagent)
  -> 立即返回“已启动”
```

### 10.3.4 并发限制

配置：

```json
{
  "agents": {
    "defaults": {
      "maxConcurrentSubagents": 1
    }
  }
}
```

如果当前运行中子 Agent 数量达到限制，`spawn` 会返回错误，要求等待已有任务完成。

### 10.3.5 适合场景

适合：

- 后台搜索资料。
- 生成长报告。
- 并行分析多个文件。
- 长时间执行但不需要用户即时互动的任务。

不适合：

- 需要用户确认的步骤。
- 高风险文件修改。
- 必须和当前对话强同步的任务。
- 需要复杂权限的任务。

---

## 10.4 Cron 系统

文件：

```text
nanobot/cron/service.py
nanobot/cron/types.py
```

### 10.4.1 重要校准：不是 APScheduler

旧文档写 “CronService 基于 APScheduler” 不符合当前源码。

当前实现是：

```text
自研 CronService
  + croniter 计算 cron 表达式下一次运行
  + asyncio timer
  + JSON 持久化
```

### 10.4.2 核心类型

`CronSchedule`：

```python
kind: Literal["at", "every", "cron"]
at_ms: int | None
every_ms: int | None
expr: str | None
tz: str | None
```

`CronPayload`：

```text
channel
chat_id
message
session_key
```

`CronJob`：

```text
id
name
enabled
protected
schedule
payload
state
created_at_ms
updated_at_ms
```

`CronJobState`：

```text
next_run_at_ms
last_run_at_ms
run_history
```

### 10.4.3 持久化文件

```text
workspace/cron/jobs.json
```

保存内容包括：

- jobs 列表。
- schedule。
- payload。
- state。
- run history。

保存使用原子写，避免崩溃导致任务文件损坏。

### 10.4.4 调度流程

```text
CronService.start()
  -> 加载 jobs.json
  -> recompute next runs
  -> arm timer

timer tick
  -> 找到到期 job
  -> _execute_job(job)
  -> 调用 on_job(job)
  -> 更新 last_run_at_ms / next_run_at_ms / run_history
  -> 保存 jobs.json
  -> 重新 arm timer
```

### 10.4.5 支持的 schedule

| kind | 字段 | 例子 |
|---|---|---|
| `at` | `at_ms` | 某个具体时间点 |
| `every` | `every_ms` | 每 1 小时 |
| `cron` | `expr` + `tz` | `0 9 * * *` |

---

## 10.5 CronTool

文件：`nanobot/agent/tools/cron.py`

### 10.5.1 工具名

```text
cron
```

### 10.5.2 常见操作

当前工具支持的动作围绕 CronService：

| action | 作用 |
|---|---|
| `add` | 新增任务 |
| `list` | 列出任务 |
| `remove` | 删除任务 |
| `enable` / `disable` | 启用或禁用 |
| `update` | 更新任务 |
| `run` | 手动运行任务 |

具体以工具 schema 为准。

### 10.5.3 便捷参数到 CronSchedule

用户可通过自然语言创建：

```text
每小时提醒我休息
明天早上 9 点提醒我开会
每天 18:00 总结今天工作
```

工具层会转换为：

```text
every_seconds -> CronSchedule(kind="every", every_ms=...)
at            -> CronSchedule(kind="at", at_ms=...)
cron_expr     -> CronSchedule(kind="cron", expr=..., tz=...)
```

### 10.5.4 防递归

Cron 上下文中应避免创建无限递归任务。

当前 `CronTool` 是 `ContextAware` 工具，会根据请求上下文识别 cron 触发环境，并限制不安全行为。

---

## 10.6 Heartbeat 心跳服务

文件：

```text
nanobot/heartbeat/service.py
templates/HEARTBEAT.md
```

### 10.6.1 Heartbeat 是什么

Heartbeat 是周期性唤醒机制。

它不是“每隔 N 分钟固定执行一条任务”，而是：

```text
每隔 N 秒读取 HEARTBEAT.md
  -> 让模型判断是否有任务需要执行
  -> 如果没有，静默跳过
  -> 如果有，触发 Agent 执行
```

### 10.6.2 两阶段流程

Phase 1：决策

```text
_decide(content)
  -> 给模型 HEARTBEAT.md 内容
  -> 要求调用 heartbeat 工具
  -> 返回 skip/run 和 tasks
```

Phase 2：执行

```text
如果 decision = run
  -> on_execute(tasks)
  -> AgentLoop 处理任务
  -> 如果结果适合通知用户，则发送通知
```

### 10.6.3 配置

配置在 `gateway.heartbeat`：

```json
{
  "gateway": {
    "heartbeat": {
      "enabled": true,
      "intervalSeconds": 300,
      "keepRecentMessages": 20,
      "notify": true
    }
  }
}
```

字段名以当前 schema 为准。

### 10.6.4 HEARTBEAT.md

示例：

```markdown
# 心跳任务

每次心跳时：

1. 检查 TODO.md 是否有今天到期事项。
2. 检查 workspace 是否有未总结的会议记录。
3. 只有需要用户注意时才通知。
```

### 10.6.5 Cron vs Heartbeat

| 对比 | Cron | Heartbeat |
|---|---|---|
| 触发条件 | 到点触发 | 周期性检查 |
| 是否一定执行 | 是 | 先判断 |
| 输入来源 | job payload | `HEARTBEAT.md` |
| 适合任务 | 固定提醒、日报、定期执行 | 主动观察、待办检查、长期目标 |
| 持久化 | `cron/jobs.json` | 配置 + `HEARTBEAT.md` |

---

## 10.7 Dream 系统任务

当前 Gateway 中还会注册 Dream 作为系统 Cron job。

Dream 不是用户创建的普通任务，而是内部长期记忆整理任务：

```text
agents.defaults.dream
  -> build_schedule(timezone)
  -> CronService.register_system_job()
  -> 到点调用 agent.dream.run()
```

Dream 的作用：

- 读取 `memory/history.jsonl`。
- 分析未处理历史。
- 更新 `MEMORY.md` / `USER.md`。
- 推进 `.dream_cursor`。

这说明 Cron 不只是用户提醒，也承担系统后台任务调度。

---

## 10.8 三者协作关系

### 10.8.1 对比表

| 维度 | SubAgent | Cron | Heartbeat |
|---|---|---|---|
| 触发方式 | 主 Agent 调用 `spawn` | 时间到点 | 周期性检查 |
| 是否有明确任务 | 有 | 有 | 不一定 |
| 是否后台执行 | 是 | 是 | 是 |
| 结果进入会话 | 通过 injected event | 通过 on_job 注入或通知 | 通过 on_execute / notify |
| 持久化 | 运行时任务状态 | `cron/jobs.json` | 配置 + HEARTBEAT.md |
| 防递归重点 | 限制 spawn 和工具集 | 限制 cron 上下文创建任务 | 先决策再执行 |

### 10.8.2 协作场景

场景：每天早上生成项目状态报告。

```text
Cron:
  每天 9 点触发 "生成项目状态报告"

Agent:
  收到 cron 任务
  判断任务较长
  调用 spawn

SubAgent:
  后台读取日志、总结变更、生成报告
  完成后注入原会话

Heartbeat:
  每隔一段时间检查 TODO.md
  如果发现报告未发送，提醒用户
```

### 10.8.3 数据流图

```text
用户请求
  -> AgentRunner
  -> spawn tool
  -> SubagentManager
  -> 子 Agent 后台运行
  -> InboundMessage(sender_id="subagent")
  -> AgentLoop

Cron 到点
  -> CronService._execute_job()
  -> on_job(job)
  -> InboundMessage / agent.dream.run()

Heartbeat tick
  -> _decide()
  -> on_execute(tasks)
  -> AgentLoop
```

---

## 10.9 实战练习

### 练习 1：使用 SubAgent

在 Agent 中输入：

```text
请把以下两个任务分别放到后台执行：
1. 总结当前项目的 channels 架构
2. 总结当前项目的 memory 架构
```

观察：

- Agent 是否调用 `spawn`。
- 如果超过 `maxConcurrentSubagents` 是否被限制。
- 子任务完成后是否以 subagent result 注入原会话。

### 练习 2：创建定时任务

输入：

```text
请创建一个每小时提醒我休息的定时任务。
```

然后查看：

```bash
Get-Content .\cron\jobs.json
```

观察：

- `schedule.kind`
- `schedule.everyMs`
- `payload.message`
- `state.nextRunAtMs`

### 练习 3：手动运行 Cron job

让 Agent：

```text
列出所有定时任务，并立即运行第一个测试任务。
```

观察 `run_history` 是否更新。

### 练习 4：配置 Heartbeat

在 `config.json`：

```json
{
  "gateway": {
    "heartbeat": {
      "enabled": true,
      "intervalSeconds": 300
    }
  }
}
```

编辑 `HEARTBEAT.md`：

```markdown
# 心跳任务

如果 TODO.md 中有今天到期的任务，请提醒我。
否则保持安静。
```

启动：

```bash
nanobot gateway --config config.json
```

---

## 10.10 面试高频题

### 题目 1：SubAgent 系统是怎么设计的？

> "主 Agent 通过 spawn 工具启动子 Agent。SpawnTool 会检查并发限制，然后调用 SubagentManager.spawn 创建后台 asyncio task。子 Agent 使用受限工具集和独立 AgentRunner 执行任务，完成后通过 InboundMessage 注入原 session，metadata 中会标记 injected_event=subagent_result。"

### 题目 2：为什么要限制子 Agent 工具集？

> "因为子 Agent 是后台执行，如果拥有和主 Agent 一样的完整权限，可能递归 spawn、创建 cron、修改运行时状态或执行高风险操作。当前实现通过 subagent scope 和受限 ToolsConfig 构建子 Agent 工具集，降低递归和权限风险。"

### 题目 3：CronService 是如何实现的？

> "当前 CronService 不是基于 APScheduler，而是自研调度服务。它把任务持久化到 workspace/cron/jobs.json，用 CronSchedule 表达 at/every/cron 三种调度方式，用 croniter 计算 cron 表达式下一次运行，通过 asyncio timer 到点执行 on_job，并更新 next_run_at_ms、last_run_at_ms 和 run_history。"

### 题目 4：Cron 和 Heartbeat 有什么区别？

> "Cron 是明确任务到点执行，比如每天 9 点总结；Heartbeat 是周期性检查是否有任务需要执行，它会先读取 HEARTBEAT.md，让模型通过 heartbeat 工具判断 run 或 skip。Cron 是任务驱动，Heartbeat 是观察驱动。"

### 题目 5：SubAgent 如何把结果回到主会话？

> "SubAgent 完成后，SubagentManager._announce_result 会构造一个 InboundMessage，sender_id 是 subagent，metadata 里有 injected_event=subagent_result 和 subagent_task_id，并设置 session_key_override 为原 session key。这样 AgentLoop 会把它当作注入事件处理到原会话中。"

### 题目 6：如何防止 Agent 系统中的递归问题？

> "主要从三个地方控制：SubAgent 的工具集受限，避免无限 spawn；CronTool 识别 cron 上下文，避免定时任务递归创建任务；Heartbeat 先做决策，只有需要时才执行。同时还有 maxConcurrentSubagents、maxToolIterations 等运行时限制。"

---

## 10.11 本章小结

### 核心概念图

```text
SpawnTool
  -> SubagentManager
  -> AgentRunner
  -> InboundMessage(subagent_result)

CronTool
  -> CronService
  -> cron/jobs.json
  -> on_job(job)

HeartbeatService
  -> HEARTBEAT.md
  -> heartbeat decision tool
  -> on_execute(tasks)

Dream
  -> system Cron job
  -> memory/history.jsonl
  -> MEMORY.md / USER.md
```

### 当前项目校准点

| 旧说法 | 当前准确说法 |
|---|---|
| Cron 基于 APScheduler | 当前是自研 CronService + croniter + asyncio timer |
| SubAgent 固定 15 次迭代 | 当前由配置/运行时 `max_iterations` 决定 |
| Cron 只有 add/list/remove | 当前还支持 enable/disable/update/run 等服务能力，具体以工具 schema 为准 |
| Heartbeat 只是定时唤醒 | 当前先用 heartbeat 工具做决策，再决定是否执行 |
| 子 Agent 直接返回主 Agent | 当前通过 InboundMessage + `session_key_override` 注入原会话 |
| Cron 只服务用户任务 | 当前还用于注册 Dream 等系统任务 |

### 面试记忆清单

| 概念 | 一句话 |
|---|---|
| SpawnTool | 主 Agent 启动后台子任务的工具 |
| SubagentManager | 管理子 Agent 生命周期和结果回注 |
| SubagentStatus | 记录子任务阶段和工具事件 |
| maxConcurrentSubagents | 子 Agent 并发限制 |
| CronSchedule | `at/every/cron` 三类调度 |
| CronService | 持久化和执行定时任务 |
| cron/jobs.json | Cron 任务存储 |
| HeartbeatService | 周期性判断是否需要主动执行 |
| HEARTBEAT.md | 心跳行为说明 |
| Dream system job | 定时长期记忆整理 |

> 本章最重要的更新：当前 10 章不能再按“SubAgent + APScheduler Cron”理解。真实实现是 `SubagentManager + SpawnTool`、自研 `CronService`、两阶段 `HeartbeatService`，并且 Cron 还承担 Dream 长期记忆整理的系统调度。

