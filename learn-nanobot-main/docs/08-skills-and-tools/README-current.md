# 08 - Skills 与 Tools（当前项目校准版）

> **本章目标**：理解当前 nanobot 的 Skill 与 Tool 两套扩展机制：Skill 是 Markdown 形式的能力说明，Tool 是 Python 代码实现的可执行能力；并掌握 ToolLoader、ToolRegistry、MCP wrappers、内置工具、安全边界和自定义扩展方法。

---

## 目录

- [8.1 Skill 与 Tool 的关系](#81-skill-与-tool-的关系)
- [8.2 Skills 系统概述](#82-skills-系统概述)
- [8.3 SKILL.md 格式与加载机制](#83-skillmd-格式与加载机制)
- [8.4 当前内置 Skills](#84-当前内置-skills)
- [8.5 Tools 系统概述](#85-tools-系统概述)
- [8.6 Tool 基类与参数 Schema](#86-tool-基类与参数-schema)
- [8.7 ToolLoader：自动发现与注册](#87-toolloader自动发现与注册)
- [8.8 ToolRegistry：统一执行入口](#88-toolregistry统一执行入口)
- [8.9 当前内置工具清单](#89-当前内置工具清单)
- [8.10 MCP 工具集成](#810-mcp-工具集成)
- [8.11 工具安全机制](#811-工具安全机制)
- [8.12 自定义 Skill 与 Tool](#812-自定义-skill-与-tool)
- [8.13 面试高频题](#813-面试高频题)
- [8.14 本章小结](#814-本章小结)

---

## 8.1 Skill 与 Tool 的关系

先抓住一句话：

> **Tool 是 Agent 能执行的动作；Skill 是教 Agent 如何组合动作完成任务的说明书。**

| 维度 | Skill | Tool |
|---|---|---|
| 本质 | Markdown 文档 | Python 类 |
| 文件 | `skills/<name>/SKILL.md` | `nanobot/agent/tools/*.py` |
| 是否直接执行 | 否 | 是 |
| 作用 | 提供流程、经验、约束、领域知识 | 执行文件、Shell、Web、MCP、Cron 等动作 |
| 加载方式 | `SkillsLoader` | `ToolLoader` |
| 进入模型方式 | 摘要或全文进入 prompt | JSON Schema 工具定义进入模型 |

示例：

```text
Skill: github
  告诉 Agent 如何使用 gh、如何创建 PR、如何检查状态

Tools:
  exec
  read_file
  web_fetch
```

Skill 不替代 Tool。Skill 让 Tool 更好用。

---

## 8.2 Skills 系统概述

文件：`nanobot/agent/skills.py`

`SkillsLoader` 负责：

- 扫描 workspace skills。
- 扫描内置 skills。
- 处理同名覆盖。
- 读取 `SKILL.md`。
- 提取 YAML frontmatter。
- 构建技能摘要。
- 加载 always skills。
- 检查 requirements。
- 支持 disabled skills。

### 搜索路径

当前搜索顺序：

```text
1. workspace/skills/
2. nanobot/skills/
```

workspace 中的同名 skill 会覆盖内置 skill。

### disabled_skills

配置位置：

```json
{
  "agents": {
    "defaults": {
      "disabledSkills": ["github", "tmux"]
    }
  }
}
```

用于禁用不希望注入或使用的 skill。

---

## 8.3 SKILL.md 格式与加载机制

### 8.3.1 基本目录结构

```text
skills/
└── code-review/
    ├── SKILL.md
    ├── references/
    │   └── checklist.md
    └── scripts/
        └── analyze.py
```

只有 `SKILL.md` 是必须的。

### 8.3.2 Frontmatter

当前 loader 会读取 YAML frontmatter，并支持 nanobot/openclaw 元数据。

示例：

```markdown
---
description: "代码审查流程和输出规范"
nanobot:
  always: false
  requires:
    bins: ["git"]
---

# 代码审查

## 使用场景

当用户要求审查代码、PR 或安全风险时使用。

## 工作流程

1. 读取相关文件。
2. 检查测试和 lint。
3. 按严重程度输出问题。
```

### 8.3.3 always

`always: true` 表示该 skill 每轮都应注入上下文。

适合：

- 核心行为规范。
- 长期目标。
- 项目级固定流程。

不适合：

- 大量参考资料。
- 很少使用的领域知识。
- token 很长的说明书。

### 8.3.4 渐进披露

Skills 系统的核心思想是渐进披露：

```text
第一层:
  skills summary
  告诉 Agent 有哪些 skill

第二层:
  Agent 判断需要某个 skill
  通过 read_file 读取 SKILL.md

第三层:
  读取 skill 的 references/scripts
  执行具体流程
```

这样避免每轮把所有技能全文塞进 prompt。

---

## 8.4 当前内置 Skills

当前 `nanobot/skills/` 中可见内置技能：

| Skill | 用途概览 |
|---|---|
| `clawhub` | 与 Clawhub / OpenClaw 相关能力 |
| `cron` | 定时任务使用说明 |
| `github` | GitHub 工作流 |
| `image-generation` | 图像生成能力说明 |
| `long-goal` | 长期目标管理 |
| `memory` | 记忆系统使用说明 |
| `my` | 自维护 / MyTool 相关说明 |
| `skill-creator` | 创建新 Skill |
| `summarize` | 总结能力 |
| `tmux` | tmux 会话管理 |
| `update-setup` | 更新和环境设置 |
| `weather` | 天气相关能力 |

注意：

> 内置 skill 列表会随项目演进变化，应以 `nanobot/skills/` 实际目录为准。

---

## 8.5 Tools 系统概述

Tool 是可执行能力。当前工具系统由三部分组成：

```text
Tool 基类
  -> 定义 name / description / parameters / execute

ToolLoader
  -> 自动发现工具类并注册

ToolRegistry
  -> 统一管理、校验、执行工具
```

AgentRunner 使用工具的过程：

```text
ToolRegistry.get_definitions()
  -> 发送给 LLM Provider
  -> LLM 返回 tool call
  -> ToolRegistry.prepare_call()
  -> Tool.execute()
  -> 工具结果返回给 LLM
```

---

## 8.6 Tool 基类与参数 Schema

文件：`nanobot/agent/tools/base.py`

### 8.6.1 Tool 必要接口

每个工具提供：

```text
name
description
parameters
execute(**kwargs)
```

还可以提供：

| 属性/方法 | 作用 |
|---|---|
| `read_only` | 是否只读 |
| `exclusive` | 是否必须独占执行 |
| `concurrency_safe` | 是否可以并发执行 |
| `_scopes` | 可在哪些 scope 注册，如 core/subagent |
| `config_cls()` | 工具自己的配置类 |
| `enabled(ctx)` | 是否启用 |
| `create(ctx)` | 用 ToolContext 创建工具实例 |

### 8.6.2 参数 Schema

当前 schema helpers 在 `agent/tools/schema.py`：

```text
StringSchema
IntegerSchema
NumberSchema
BooleanSchema
ArraySchema
ObjectSchema
tool_parameters_schema()
```

工具可用 `@tool_parameters(...)` 装饰器定义参数。

示例结构：

```python
@tool_parameters(tool_parameters_schema(
    path=StringSchema("File path to read"),
))
class ReadFileTool(Tool):
    ...
```

### 8.6.3 参数校验与转换

`Tool` 基类提供：

- `cast_params()`
- `validate_params()`
- `to_schema()`

这让 AgentRunner 在执行工具前可以把模型返回的 JSON 参数变成可靠的 Python 参数。

---

## 8.7 ToolLoader：自动发现与注册

文件：`nanobot/agent/tools/loader.py`

### 8.7.1 发现机制

`ToolLoader.discover()` 会扫描 `nanobot.agent.tools` 包，查找 `Tool` 子类。

它会跳过内部辅助模块，例如：

```text
base
schema
context
file_state
sandbox
mcp
runtime_state
__init__
```

### 8.7.2 load()

```text
ToolLoader().load(ctx, registry, scope="core")
```

流程：

```text
1. discover() 找到工具类
2. 检查 scope 是否匹配
3. 检查 tool.enabled(ctx)
4. 调用 tool.create(ctx)
5. registry.register(tool)
```

### 8.7.3 scope

scope 用于区分主 Agent 和子 Agent：

| scope | 说明 |
|---|---|
| `core` | 主 Agent 工具集 |
| `subagent` | 子 Agent 工具集 |

子 Agent 工具集通常更受限，避免递归 spawn 和过宽权限。

---

## 8.8 ToolRegistry：统一执行入口

文件：`nanobot/agent/tools/registry.py`

### 8.8.1 核心方法

| 方法 | 作用 |
|---|---|
| `register(tool)` | 注册工具 |
| `unregister(name)` | 注销工具 |
| `get(name)` | 获取工具 |
| `has(name)` | 判断是否存在 |
| `get_definitions()` | 生成给模型的工具定义 |
| `prepare_call(name, params)` | 查找、转换、校验工具调用 |
| `execute(name, params)` | 执行工具 |

### 8.8.2 工具定义排序

当前 `get_definitions()` 会稳定排序：

```text
内置工具先排序
MCP 工具后排序
```

这样有利于缓存和稳定 prompt。

### 8.8.3 prepare_call()

`prepare_call()` 很关键：

```text
1. 检查 params 是否是 JSON object
2. 检查工具是否存在
3. cast_params()
4. validate_params()
5. 返回 tool / params / error
```

如果工具不存在，返回：

```text
Error: Tool 'xxx' not found. Available: ...
```

这样 LLM 能收到可恢复错误，而不是直接崩溃。

---

## 8.9 当前内置工具清单

当前 `nanobot/agent/tools/` 中的主要工具模块：

| 文件 | 作用 |
|---|---|
| `filesystem.py` | 文件读写、编辑、目录操作 |
| `shell.py` | Shell 命令执行 |
| `web.py` | 网页获取、URL 相关能力 |
| `search.py` | 搜索能力 |
| `message.py` | 向用户/Channel 发送消息 |
| `cron.py` | 定时任务管理 |
| `spawn.py` | 启动后台 SubAgent |
| `notebook.py` | notebook 文件编辑 |
| `long_task.py` | 长任务支持 |
| `image_generation.py` | 图像生成 |
| `self.py` | MyTool，自维护能力 |
| `file_state.py` | 文件状态跟踪辅助 |
| `sandbox.py` | 工具沙箱相关辅助 |
| `runtime_state.py` | 运行时状态辅助 |
| `mcp.py` | MCP wrappers，不由 ToolLoader 当普通工具扫描 |

### 常见工具类型

| 类型 | 例子 |
|---|---|
| 文件 | read/write/edit/list |
| Shell | exec |
| Web | fetch/search |
| 通信 | message |
| 调度 | cron |
| 并发 | spawn |
| 长任务 | long_task |
| Notebook | notebook |
| 图像 | image_generation |
| 自维护 | my/self |
| 外部生态 | MCP tools/resources/prompts |

注意：

> 具体工具名应以 `ToolRegistry.tool_names` 或工具类 `name` 属性为准，不要只背旧文档里的固定列表。

---

## 8.10 MCP 工具集成

文件：`nanobot/agent/tools/mcp.py`

### 8.10.1 当前 MCP 包装类型

| MCP 原语 | 包装类 | 注册到 |
|---|---|---|
| Tool | `MCPToolWrapper` | `ToolRegistry` |
| Resource | `MCPResourceWrapper` | `ToolRegistry` |
| Prompt | `MCPPromptWrapper` | `ToolRegistry` |

### 8.10.2 命名规则

```text
mcp_{server}_{tool}
mcp_{server}_resource_{resource}
mcp_{server}_prompt_{prompt}
```

例如：

```text
mcp_github_create_issue
mcp_docs_resource_readme
mcp_templates_prompt_release_notes
```

### 8.10.3 配置位置

当前配置在 `tools.mcpServers`：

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

旧文档里的顶层 `mcp_servers` 或 `"mcp": {...}` 不再适合作为当前项目配置。

### 8.10.4 传输方式

当前支持：

- stdio
- SSE
- streamable HTTP

并支持：

- `headers`
- `enabledTools`
- `toolTimeout`
- `resourceTimeout`

---

## 8.11 工具安全机制

### 8.11.1 文件边界

文件工具通常以 workspace / allowed_dir 为边界，避免 Agent 任意读写系统文件。

当前应避免用旧文档中的 `restrict_to_workspace` 当作准确配置字段；真实边界由工具配置、`ToolContext`、allowed_dir、path utils 和具体工具实现共同决定。

### 8.11.2 Shell 安全

Shell 工具风险最高：

- 可执行系统命令。
- 可访问网络。
- 可修改文件。
- 可泄露环境变量。

安全点包括：

- 工具是否启用。
- 命令超时。
- 工作目录限制。
- 危险命令检测。
- 输出截断。
- SSRF / 网络边界提示。

### 8.11.3 SSRF 防护

Web 工具和 Shell 网络访问可能触发 SSRF 风险。

当前配置中有：

```json
{
  "tools": {
    "ssrfWhitelist": []
  }
}
```

AgentRunner 会对 SSRF 违规和 workspace boundary 违规进行分类，并把可恢复错误反馈给模型。

### 8.11.4 工具结果预算

工具结果太大会污染上下文。

AgentRunner 会做：

- 截断工具结果。
- microcompact 旧结果。
- 必要时持久化大结果。
- 控制 `maxToolResultChars`。

这也是工具系统安全和稳定性的一部分。

---

## 8.12 自定义 Skill 与 Tool

### 8.12.1 自定义 Skill

创建目录：

```bash
mkdir -p skills/code-review
```

创建 `skills/code-review/SKILL.md`：

```markdown
---
description: "代码审查流程"
nanobot:
  always: false
  requires:
    bins: ["git"]
---

# 代码审查

## 使用场景

当用户要求审查代码、PR 或安全风险时使用。

## 流程

1. 读取相关文件。
2. 检查测试和 lint 输出。
3. 按严重程度列出问题。
4. 给出最小修复建议。
```

测试：

```text
请使用 code-review 技能审查当前项目。
```

### 8.12.2 自定义 Tool

新增一个 Python 工具通常需要：

1. 在 `nanobot/agent/tools/` 下新建模块。
2. 定义 `Tool` 子类。
3. 提供 `name`、`description`、`parameters`、`execute`。
4. 如果需要上下文，实现 `create(ctx)`。
5. 确认 `_scopes` 是否包含 `core` 或 `subagent`。

简化示例：

```python
from nanobot.agent.tools.base import Tool, tool_parameters
from nanobot.agent.tools.schema import StringSchema, tool_parameters_schema

@tool_parameters(tool_parameters_schema(
    text=StringSchema("Text to echo"),
))
class EchoTool(Tool):
    @property
    def name(self) -> str:
        return "echo"

    @property
    def description(self) -> str:
        return "Echo input text."

    async def execute(self, text: str) -> str:
        return text
```

ToolLoader 会自动发现符合条件的 Tool 子类。

### 8.12.3 什么时候选 Skill，什么时候选 Tool？

| 场景 | 选择 |
|---|---|
| 只是流程说明、经验、规范 | Skill |
| 需要真实执行 API / 文件 / 命令 | Tool |
| 外部系统已有 MCP Server | MCP |
| 需要给模型领域知识和操作步骤 | Skill |
| 需要安全边界和参数校验 | Tool |

推荐顺序：

```text
能用 Skill 解决 -> 先写 Skill
需要外部系统能力 -> 接 MCP
需要项目内原生能力 -> 写 Tool
```

---

## 8.13 面试高频题

### 题目 1：Skill 和 Tool 的区别是什么？

> "Skill 是 Markdown 形式的能力说明，它告诉 Agent 什么时候做、怎么做、遵守什么流程；Tool 是 Python 代码实现的可执行能力，有参数 schema 和 execute 方法。Skill 不直接执行动作，而是指导 Agent 组合使用 Tool。"

### 题目 2：当前 nanobot 的工具系统如何设计？

> "工具系统由 Tool 基类、ToolLoader 和 ToolRegistry 组成。Tool 定义 name、description、parameters 和 execute；ToolLoader 自动扫描工具类并按 scope 注册；ToolRegistry 统一生成工具定义、校验参数、执行工具。AgentRunner 拿到模型返回的 tool call 后，通过 ToolRegistry.prepare_call 和 execute 完成真实执行。"

### 题目 3：MCP 工具如何接入 ToolRegistry？

> "nanobot 读取 tools.mcpServers 配置，连接 MCP Server 后获取 tools、resources、prompts，然后分别用 MCPToolWrapper、MCPResourceWrapper、MCPPromptWrapper 包装成内部 Tool，注册到 ToolRegistry。工具名会带 mcp_{server}_ 前缀避免冲突。"

### 题目 4：ToolLoader 有什么价值？

> "ToolLoader 让工具注册从手写变成自动发现。新增工具只要实现 Tool 子类并满足 scope 和 enabled 条件，就可以自动注册到 ToolRegistry。这降低了扩展成本，也让主 Agent 和 SubAgent 可以通过 scope 使用不同工具集。"

### 题目 5：工具安全怎么做？

> "安全边界主要在工具层和 AgentRunner 层。文件工具有 workspace/allowed_dir 限制；Shell 工具有启用、超时、危险命令和输出控制；Web 工具有 SSRF 防护；AgentRunner 会对工具错误、SSRF、workspace boundary 做分类，并控制工具结果大小，避免污染上下文。"

### 题目 6：如何扩展 nanobot 能力？

> "有三种方式：写 Skill、接 MCP Server、写原生 Tool。Skill 最轻量，适合流程和知识；MCP 适合外部系统标准化接入；原生 Tool 适合需要深度集成、权限控制和参数校验的能力。"

---

## 8.14 本章小结

### 核心架构图

```text
SkillsLoader
  -> skills summary / always skills
  -> 提供流程和领域知识

ToolLoader
  -> discover Tool subclasses
  -> create(ctx)
  -> ToolRegistry.register()

ToolRegistry
  -> get_definitions()
  -> prepare_call()
  -> execute()

MCP
  -> MCPToolWrapper
  -> MCPResourceWrapper
  -> MCPPromptWrapper
  -> ToolRegistry

AgentRunner
  -> LLM tool call
  -> ToolRegistry
  -> Tool result
```

### 当前项目校准点

| 旧说法 | 当前准确说法 |
|---|---|
| 内置工具只有 read/write/edit/exec/web/message/cron/spawn | 当前还有 notebook、long_task、image_generation、self/MyTool 等 |
| MCP 只包装工具 | 当前 tools/resources/prompts 都会包装 |
| MCP 配置是 `"mcp"` 或顶层 `mcp_servers` | 当前是 `tools.mcpServers` |
| `restrict_to_workspace` 是准确配置项 | 当前应按具体 tools 配置和工具边界实现理解 |
| Skill 一定按 always 注入全文 | 默认摘要，always 才更积极注入，必要时再读取全文 |
| 手动注册所有工具 | 当前通过 ToolLoader 自动发现注册 |

### 面试记忆清单

| 概念 | 一句话 |
|---|---|
| Skill | Markdown 能力说明书 |
| Tool | Python 可执行动作 |
| SkillsLoader | 扫描、摘要、加载技能 |
| ToolLoader | 自动发现并注册工具 |
| ToolRegistry | 工具定义、参数校验、统一执行 |
| MCP wrappers | 把外部 MCP 能力变成内部 Tool |
| scope | 区分 core/subagent 工具集 |
| read_only | 标记只读工具 |
| concurrency_safe | 控制工具是否可并发 |
| SSRF | Web/网络访问安全边界 |

> 本章最重要的更新：当前 nanobot 的扩展体系已经不是“几个内置工具 + 简单 Skill”。它是 `SkillsLoader + ToolLoader + ToolRegistry + MCP wrappers` 的组合，既能用 Markdown 扩展知识，也能用 Python 和 MCP 扩展真实执行能力。

