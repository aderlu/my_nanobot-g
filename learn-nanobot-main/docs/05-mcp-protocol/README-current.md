# 05 - MCP 协议详解（当前项目校准版）

> **本章目标**：理解 MCP（Model Context Protocol）解决的问题、三角架构、三大原语、传输方式，以及当前 nanobot 如何通过 `tools.mcpServers` 把 MCP tools / resources / prompts 包装成内部工具。

---

## 目录

- [5.1 MCP 协议概述](#51-mcp-协议概述)
- [5.2 核心问题：M×N 困境](#52-核心问题mn-困境)
- [5.3 三角架构](#53-三角架构)
- [5.4 三大核心原语](#54-三大核心原语)
- [5.5 通信协议与传输层](#55-通信协议与传输层)
- [5.6 MCP vs Function Calling](#56-mcp-vs-function-calling)
- [5.7 MCP vs Skill vs Tool](#57-mcp-vs-skill-vs-tool)
- [5.8 MCP 在当前 nanobot 中的实现](#58-mcp-在当前-nanobot-中的实现)
- [5.9 当前配置方式](#59-当前配置方式)
- [5.10 练习：接入一个 MCP Server](#510-练习接入一个-mcp-server)
- [5.11 面试高频题](#511-面试高频题)
- [5.12 本章总结](#512-本章总结)

---

## 5.1 MCP 协议概述

### 基本信息

MCP 全称是 **Model Context Protocol**，可以理解为 AI 应用连接外部工具、数据源和提示模板的一套标准协议。

一句话定义：

> **MCP 是 AI 应用和外部能力之间的标准连接协议，让工具提供方不用为每个 Agent 框架单独写适配代码。**

在 Agent 系统中，LLM 本身只负责推理和生成，真正访问文件、数据库、GitHub、浏览器、内部系统等能力，需要外部工具。MCP 的意义就是把这些外部能力标准化。

### 为什么 MCP 重要？

没有 MCP 时，每个 Agent 框架都要为每个外部工具写一套适配：

```text
Agent A -> GitHub 适配
Agent A -> Database 适配
Agent A -> Filesystem 适配

Agent B -> GitHub 适配
Agent B -> Database 适配
Agent B -> Filesystem 适配
```

有 MCP 后：

```text
Agent A -> MCP Client
Agent B -> MCP Client

GitHub -> MCP Server
Database -> MCP Server
Filesystem -> MCP Server
```

Agent 只需要实现 MCP Client，工具方只需要实现 MCP Server。

---

## 5.2 核心问题：M×N 困境

### 问题描述

假设有：

- M 个 AI 应用：nanobot、Claude Desktop、Cursor、ChatGPT、内部 Agent 平台。
- N 个外部工具：GitHub、数据库、文件系统、Slack、Jira、浏览器、企业知识库。

如果没有标准协议，需要写：

```text
M × N 个适配器
```

这会带来：

- 重复开发。
- 接口不统一。
- 权限和安全边界难以复用。
- 工具生态难以沉淀。
- 每个 Agent 框架都要维护大量 glue code。

### MCP 的解决方案

MCP 把连接关系变为：

```text
M 个 MCP Client + N 个 MCP Server
```

也就是：

```text
M + N 个实现
```

这就是 MCP 的核心价值。

---

## 5.3 三角架构

MCP 中有三个角色：

```text
┌──────────────┐
│   MCP Host   │
│  AI 应用整体  │
└──────┬───────┘
       │ 管理一个或多个 Client
       v
┌──────────────┐       JSON-RPC        ┌──────────────┐
│  MCP Client  │◀────────────────────▶│  MCP Server  │
│  协议客户端   │                       │  工具/数据源  │
└──────────────┘                       └──────────────┘
```

### 三种角色详解

| 角色 | 职责 | 在 nanobot 中的对应 |
|---|---|---|
| Host | AI 应用本体，负责用户交互和 Agent Runtime | nanobot |
| Client | 与某个 MCP Server 建立连接的协议客户端 | `connect_mcp_servers()` 中的 `ClientSession` |
| Server | 暴露 tools/resources/prompts 的外部服务 | 文件系统、GitHub、数据库等 MCP Server |

### 重要概念澄清

MCP 不是模型，也不是 Function Calling 的替代品。

- **MCP**：定义外部能力如何被发现和调用。
- **Function Calling / Tool Calling**：模型输出“我要调用某个工具”的结构化意图。
- **Agent Runtime**：真正执行工具调用，并把结果交还给模型。

在 nanobot 中：

```text
MCP Server 提供工具
  -> nanobot 包装成 ToolRegistry 中的 Tool
  -> LLM 通过 tool calling 选择工具
  -> AgentRunner 真正执行
```

---

## 5.4 三大核心原语

MCP 定义了三类核心能力：Tools、Resources、Prompts。

### 5.4.1 Tools（工具）

Tools 是可以被调用的动作。

例子：

```text
read_file(path)
create_issue(title, body)
query_database(sql)
send_message(channel, text)
```

特点：

- 有名字。
- 有描述。
- 有输入 schema。
- 调用后返回结果。
- 可能产生副作用。

在 nanobot 中，MCP tool 会被包装成 `MCPToolWrapper`。

命名规则：

```text
mcp_{server_name}_{tool_name}
```

例如：

```text
server = "github"
tool = "create_issue"
nanobot tool = "mcp_github_create_issue"
```

### 5.4.2 Resources（资源）

Resources 是可读取的数据对象。

例子：

```text
file:///README.md
postgres://tables/users/schema
github://repo/issues/123
```

特点：

- 偏读取。
- 通常没有强副作用。
- 用于暴露上下文或数据源。

在当前 nanobot 中，MCP resource 会被包装成 `MCPResourceWrapper`，也会注册进 `ToolRegistry`，让 Agent 可以通过统一工具入口读取。

命名规则：

```text
mcp_{server_name}_resource_{resource_name}
```

### 5.4.3 Prompts（提示模板）

Prompts 是 MCP Server 提供的可复用提示模板。

例子：

```text
summarize_repo(repo)
draft_release_notes(version)
analyze_security_risk(file)
```

在当前 nanobot 中，MCP prompt 会被包装成 `MCPPromptWrapper`。

命名规则：

```text
mcp_{server_name}_prompt_{prompt_name}
```

### 三者对比

| 原语 | 主要作用 | 是否会执行动作 | nanobot 包装 |
|---|---|---|---|
| Tools | 调用外部能力 | 可能有副作用 | `MCPToolWrapper` |
| Resources | 读取外部数据 | 通常无副作用 | `MCPResourceWrapper` |
| Prompts | 复用提示模板 | 无直接副作用 | `MCPPromptWrapper` |

---

## 5.5 通信协议与传输层

### JSON-RPC 2.0

MCP 底层使用 JSON-RPC 风格消息进行请求和响应。

一个典型请求：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

一个典型响应：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": []
  }
}
```

### 当前 nanobot 支持的传输方式

当前源码 `nanobot/agent/tools/mcp.py` 支持三种：

| 传输 | 配置方式 | 使用场景 |
|---|---|---|
| stdio | `command` + `args` + `env` | 本地 MCP Server，如 npx/python 启动 |
| SSE | `url` 以 `/sse` 结尾，或显式 `type: "sse"` | 远程 SSE MCP 服务 |
| streamable HTTP | 普通 `url`，或显式 `type: "streamableHttp"` | 新式 HTTP MCP 服务 |

选择逻辑：

```text
if cfg.command:
    transport_type = "stdio"
elif cfg.url:
    transport_type = "sse" if url endswith "/sse" else "streamableHttp"
else:
    skip
```

### Windows stdio 兼容

当前源码有 `_normalize_windows_stdio_command()`，用于处理 Windows 下 `npx`、`.cmd` 等命令启动 MCP stdio server 的兼容问题。

这点很适合面试补充：

> "MCP 不只是协议概念，实际落地还要处理传输、子进程、HTTP 探测、Windows shell launcher 等工程细节。"

---

## 5.6 MCP vs Function Calling

| 维度 | MCP | Function Calling / Tool Calling |
|---|---|---|
| 所处层级 | 应用协议 / 工具生态协议 | 模型 API 能力 |
| 解决问题 | 外部工具如何被发现、描述、连接和调用 | 模型如何结构化表达“我要调用工具” |
| 参与方 | Host / Client / Server | LLM Provider / Agent Runtime |
| 是否规定传输 | 是，stdio/SSE/HTTP 等 | 否，通常只是模型响应格式 |
| 是否跨应用复用 | 是 | 通常不直接复用 |
| 在 nanobot 中的位置 | `connect_mcp_servers()` + wrappers | `AgentRunner` 调用 Provider 并处理 tool calls |

### 形象对比

```text
MCP:
  插座标准
  规定外部工具如何接入 AI 应用

Function Calling:
  模型说话格式
  规定模型如何表达“我要用某个工具”
```

### 在 nanobot 中的协作

```text
MCP Server
  -> 提供 tool schema
  -> nanobot 包装成 Tool
  -> ToolRegistry 输出 tool definitions
  -> Provider 发送给 LLM
  -> LLM 返回 tool call
  -> AgentRunner 执行对应 Tool
  -> wrapper 调用 MCP Server
  -> 结果返回给 LLM
```

---

## 5.7 MCP vs Skill vs Tool

当前 nanobot 中这三个概念容易混淆：

| 概念 | 本质 | 存放位置 | 是否执行代码 |
|---|---|---|---|
| Tool | Agent 可执行的原子能力 | `nanobot/agent/tools/` 或插件 | 是 |
| Skill | 教 Agent 如何做事的说明书 | `skills/*/SKILL.md` | 否，主要是提示词/流程 |
| MCP | 外部工具/资源/提示的标准协议 | 外部 MCP Server + `tools.mcpServers` | Server 侧执行 |

### 三者在 nanobot 中的关系

```text
Skill:
  告诉 Agent 什么时候、如何组合工具

Tool:
  提供真正可执行的动作

MCP:
  让外部系统的能力变成 nanobot Tool
```

面试回答：

> "Tool 是代码层面的可执行能力，Skill 是 Markdown 形式的能力说明和流程指导，MCP 是外部工具接入协议。三者不是互斥关系：一个 Skill 可以指导 Agent 使用内置 Tool，也可以指导 Agent 使用 MCP 包装出来的外部 Tool。"

---

## 5.8 MCP 在当前 nanobot 中的实现

### 整体集成架构

```text
config.json
  tools.mcpServers
      |
      v
AgentLoop._connect_mcp()
      |
      v
connect_mcp_servers()
      |
      +--> stdio_client
      +--> sse_client
      +--> streamable_http_client
      |
      v
ClientSession.initialize()
      |
      +--> list_tools()
      +--> list_resources()
      +--> list_prompts()
      |
      v
MCPToolWrapper / MCPResourceWrapper / MCPPromptWrapper
      |
      v
ToolRegistry.register()
      |
      v
AgentRunner 可统一调用
```

### MCPToolWrapper

职责：

- 保存原始 MCP tool 名称。
- 生成 nanobot 内部工具名。
- 规范化 JSON Schema。
- 调用 `session.call_tool()`。
- 处理超时和 transient error。

命名：

```python
self._name = _sanitize_name(f"mcp_{server_name}_{tool_def.name}")
```

### MCPResourceWrapper

职责：

- 把 resource read 包装成工具调用。
- 让 Agent 可以通过 ToolRegistry 读取外部资源。

命名：

```text
mcp_{server_name}_resource_{resource_name}
```

### MCPPromptWrapper

职责：

- 把 prompt template 获取包装成工具调用。
- 让 Agent 可以按需获取外部提示模板。

命名：

```text
mcp_{server_name}_prompt_{prompt_name}
```

### enabledTools 过滤

当前配置支持只启用部分工具：

```json
{
  "tools": {
    "mcpServers": {
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "enabledTools": ["create_issue", "mcp_github_list_issues"]
      }
    }
  }
}
```

`enabledTools` 既可以写 MCP 原始工具名，也可以写包装后的 nanobot 工具名。默认是：

```json
["*"]
```

---

## 5.9 当前配置方式

旧文档里常写：

```yaml
mcp_servers:
  - name: filesystem
    command: ...
```

这已经不适合作为当前项目配置示例。

当前应写在 `config.json` 的 `tools.mcpServers` 下：

### stdio 示例

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "type": "stdio",
        "command": "npx",
        "args": [
          "-y",
          "@modelcontextprotocol/server-filesystem",
          "."
        ],
        "env": {},
        "enabledTools": ["*"],
        "toolTimeout": 30
      }
    }
  }
}
```

### streamable HTTP 示例

```json
{
  "tools": {
    "mcpServers": {
      "remote_tools": {
        "type": "streamableHttp",
        "url": "http://localhost:3000/mcp",
        "headers": {
          "Authorization": "Bearer ${MCP_TOKEN}"
        },
        "enabledTools": ["*"]
      }
    }
  }
}
```

### SSE 示例

```json
{
  "tools": {
    "mcpServers": {
      "legacy_sse": {
        "type": "sse",
        "url": "http://localhost:3000/sse",
        "headers": {}
      }
    }
  }
}
```

### Python 字段名 vs JSON 字段名

源码字段是 snake_case：

```python
mcp_servers
enabled_tools
tool_timeout
resource_timeout
```

JSON 配置通常使用 camelCase：

```json
"mcpServers"
"enabledTools"
"toolTimeout"
"resourceTimeout"
```

这是因为配置 schema 支持 alias。

---

## 5.10 练习：接入一个 MCP Server

### 目标

接入一个本地 stdio MCP Server，并验证工具被注册。

### 步骤 1：准备配置

在 `config.json` 中添加：

```json
{
  "tools": {
    "mcpServers": {
      "demo": {
        "command": "python",
        "args": ["demo_mcp_server.py"],
        "enabledTools": ["*"]
      }
    }
  }
}
```

如果是 Windows，当前 nanobot 会尽量处理 `.cmd` / `npx` 这类 stdio 启动兼容问题。

### 步骤 2：启动 Agent

```bash
nanobot agent --config config.json
```

或启动 Gateway：

```bash
nanobot gateway --config config.json
```

### 步骤 3：验证工具名

如果 MCP Server 名为 `demo`，原始工具名为 `get_weather`，则 Agent 看到的工具名应该类似：

```text
mcp_demo_get_weather
```

可以让 Agent：

```text
请列出你当前可用的 MCP 工具，并说明每个工具来自哪个 server。
```

### 排错清单

| 问题 | 排查方向 |
|---|---|
| Server 没启动 | 检查 command/args 是否能单独运行 |
| 没有工具 | 检查 MCP Server 是否实现 `tools/list` |
| 工具被跳过 | 检查 `enabledTools` |
| HTTP 连接失败 | 检查 url、端口、headers |
| stdio 污染 | MCP Server 不应向 stdout 输出非协议日志 |
| Windows 启动失败 | 尝试使用完整路径或通过 `cmd /c` 间接验证 |

---

## 5.11 面试高频题

### Q1: 什么是 MCP？

> "MCP 是 Model Context Protocol，是 AI 应用连接外部工具、资源和提示模板的标准协议。它把原来 M 个应用和 N 个工具之间的 M×N 适配问题，变成 M 个 Client 和 N 个 Server 的 M+N 问题。"

### Q2: MCP 的三大核心原语是什么？

> "Tools、Resources、Prompts。Tools 是可调用动作，Resources 是可读取数据，Prompts 是可复用提示模板。当前 nanobot 会分别用 MCPToolWrapper、MCPResourceWrapper、MCPPromptWrapper 包装它们，并注册到 ToolRegistry。"

### Q3: MCP 和 Function Calling 有什么区别？

> "MCP 是应用协议，解决外部工具如何被发现、连接和调用；Function Calling 是模型 API 能力，解决模型如何结构化表达工具调用意图。在 nanobot 中，MCP Server 暴露工具，nanobot 包装成 Tool，LLM 再通过 tool calling 选择这些工具。"

### Q4: nanobot 如何集成 MCP？

> "nanobot 从 config.json 的 tools.mcpServers 读取 MCP 配置，在 AgentLoop 启动时连接 MCP Server。connect_mcp_servers 会根据 command 或 url 选择 stdio、SSE 或 streamable HTTP，初始化 ClientSession，读取 tools/resources/prompts，再包装成内部 Tool 注册到 ToolRegistry。"

### Q5: MCP 工具为什么要加 `mcp_{server}_` 前缀？

> "为了避免不同 MCP Server 暴露同名工具时冲突。例如两个 server 都有 search，包装后会变成 mcp_github_search 和 mcp_docs_search。这样 ToolRegistry 可以用唯一工具名查找和执行。"

### Q6: stdio 和 HTTP MCP 有什么区别？

> "stdio 通常用于本地子进程 MCP Server，比如通过 npx 或 python 启动，通信走标准输入输出；HTTP/SSE 用于远程或常驻服务。stdio 简单但要避免 stdout 日志污染协议，HTTP 更适合网络服务但需要处理认证、探活和连接错误。"

---

## 5.12 本章总结

### 核心知识图

```text
MCP:
  解决 M×N 工具接入问题

三角架构:
  Host / Client / Server

三大原语:
  Tools / Resources / Prompts

传输方式:
  stdio / SSE / streamable HTTP

nanobot 当前实现:
  tools.mcpServers
    -> connect_mcp_servers()
    -> MCPToolWrapper / MCPResourceWrapper / MCPPromptWrapper
    -> ToolRegistry
    -> AgentRunner
```

### 当前项目校准点

| 旧说法 | 当前准确说法 |
|---|---|
| 顶层 `mcp_servers` | `tools.mcpServers` |
| 只包装 MCP tools | tools/resources/prompts 都会尝试包装 |
| HTTP 只有一种 | 当前区分 SSE 和 streamable HTTP |
| 工具名 `mcp_{tool}` | 当前为 `mcp_{server}_{tool}` |
| 配置用 `nanobot.yml` | 当前使用 `config.json` |

> 面试记忆点：MCP 不是让模型更聪明，而是让 Agent 更容易接入外部能力。模型通过 tool calling 表达意图，MCP 负责外部能力标准化，Agent Runtime 负责真正执行。

