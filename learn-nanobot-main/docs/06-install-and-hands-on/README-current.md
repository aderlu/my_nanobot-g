# 06 - 安装与上手（当前项目校准版）

> **本章目标**：基于当前 `nanobot-main` 项目，完成环境准备、安装、配置、启动 CLI / Gateway / WebUI，并理解当前 `config.json`、workspace 文件和常见排错方式。

---

## 目录

- [6.1 为什么需要动手实践](#61-为什么需要动手实践)
- [6.2 环境准备](#62-环境准备)
- [6.3 安装 nanobot](#63-安装-nanobot)
- [6.4 配置向导 nanobot onboard](#64-配置向导-nanobot-onboard)
- [6.5 config.json 配置详解](#65-configjson-配置详解)
- [6.6 第一次运行：CLI Agent](#66-第一次运行cli-agent)
- [6.7 启动 Gateway 与 WebUI](#67-启动-gateway-与-webui)
- [6.8 引导文件体系](#68-引导文件体系)
- [6.9 观察运行后生成的文件](#69-观察运行后生成的文件)
- [6.10 常见问题排错](#610-常见问题排错)
- [6.11 实战练习](#611-实战练习)
- [6.12 面试话术](#612-面试话术)
- [6.13 本章小结](#613-本章小结)

---

## 6.1 为什么需要动手实践

只读 Agent 概念，很容易把 nanobot 理解成“套了一层工具调用的聊天机器人”。真正跑起来后，你会看到它至少包含这些工程问题：

- 配置如何解析到 Provider。
- Channel 如何把消息送进 MessageBus。
- AgentRunner 如何执行工具循环。
- Session 如何持久化。
- `history.jsonl` 如何作为归档历史。
- Gateway 如何连接 WebUI 和多平台 Channel。
- MCP / Cron / Heartbeat 如何成为长期运行能力。

面试中，能说清“我跑起来后观察到哪些文件变化、哪些配置字段影响行为”，比只背概念更有说服力。

---

## 6.2 环境准备

### 6.2.1 系统要求

当前 `pyproject.toml` 要求：

```text
Python >= 3.11
```

推荐环境：

| 项目 | 建议 |
|---|---|
| Python | 3.11 或 3.12 |
| OS | macOS / Linux / Windows |
| 包管理 | uv 或 pip |
| WebUI 开发 | bun |
| LLM API | OpenAI / DeepSeek / Anthropic / OpenRouter 等 |

检查 Python：

```bash
python --version
```

应为：

```text
Python 3.11.x 或更高
```

### 6.2.2 创建独立环境

使用 conda：

```bash
conda create -n nanobot python=3.12 -y
conda activate nanobot
```

或使用 venv：

```bash
python -m venv .venv
.venv\Scripts\activate
```

Windows PowerShell 下如果无法激活虚拟环境，可能需要先调整执行策略。

### 6.2.3 安装 uv（可选但推荐）

```bash
pip install uv
uv --version
```

uv 的优势：

- 安装快。
- 可用 `uv tool install` 隔离 CLI 工具。
- 开发环境可用 `uv sync --dev`。

### 6.2.4 准备 LLM API Key

至少准备一个可用 Provider。

示例：

```powershell
$env:OPENAI_API_KEY="sk-..."
$env:DEEPSEEK_API_KEY="sk-..."
$env:ANTHROPIC_API_KEY="sk-ant-..."
```

也可以直接写进 `config.json`，但更推荐用环境变量。

---

## 6.3 安装 nanobot

### 6.3.1 pip 安装

```bash
pip install nanobot-ai
nanobot --version
nanobot --help
```

### 6.3.2 uv tool 安装

```bash
uv tool install nanobot-ai
nanobot --version
```

`uv tool install` 会创建隔离环境，不污染当前 Python 环境。

### 6.3.3 从源码安装（开发者推荐）

当前仓库路径：

```text
E:\桌面\面试\nanobot-main
```

安装开发依赖：

```bash
uv sync --dev
```

或：

```bash
pip install -e ".[dev]"
```

常用开发命令：

```bash
pytest tests/test_openai_api.py::test_function -v
ruff check nanobot/
```

WebUI：

```bash
cd webui
bun run dev
bun run build
bun run test
```

---

## 6.4 配置向导 nanobot onboard

### 6.4.1 运行配置向导

在你希望作为 workspace 的目录执行：

```bash
nanobot onboard
```

也可以指定配置文件：

```bash
nanobot onboard --config config.json
```

### 6.4.2 向导做了什么

当前 `onboard` 会：

1. 创建或刷新 `config.json`。
2. 运行交互式配置向导。
3. 创建 workspace。
4. 同步模板文件。
5. 注入内置和插件 channel 的默认配置。

生成或同步的典型文件：

```text
workspace/
├── AGENTS.md
├── SOUL.md
├── USER.md
├── TOOLS.md
├── HEARTBEAT.md
└── memory/
    └── MEMORY.md
```

注意：

> 当前主历史文件不是 `memory/HISTORY.md`，而是运行过程中生成的 `memory/history.jsonl`。

### 6.4.3 下一步提示

`onboard` 结束后通常会提示：

```bash
nanobot agent
nanobot gateway
```

如果指定了配置文件，则加上：

```bash
nanobot agent --config config.json
nanobot gateway --config config.json
```

---

## 6.5 config.json 配置详解

### 6.5.1 顶层结构

当前主配置由 `nanobot/config/schema.py` 定义：

```json
{
  "agents": {
    "defaults": {}
  },
  "providers": {},
  "channels": {},
  "api": {},
  "gateway": {},
  "tools": {},
  "modelPresets": {}
}
```

### 6.5.2 最小可运行示例

```json
{
  "agents": {
    "defaults": {
      "workspace": ".",
      "provider": "openai",
      "model": "gpt-4o"
    }
  },
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}"
    }
  }
}
```

### 6.5.3 agents.defaults

常用字段：

| 字段 | 作用 |
|---|---|
| `workspace` | Agent 工作目录 |
| `provider` | 默认 Provider |
| `model` | 默认模型 |
| `modelPreset` | 使用模型预设，优先级高于 provider/model |
| `timezone` | Cron / Dream 等时间相关能力使用 |
| `maxToolIterations` | 主 Agent 最大工具循环次数 |
| `maxConcurrentSubagents` | 子 Agent 最大并发数 |
| `unifiedSession` | 是否跨 channel 共享同一个 session |
| `sessionTtlMinutes` | session 空闲压缩/保留相关配置 |
| `dream` | 长期记忆整理配置 |

### 6.5.4 providers

当前 Provider 很多，常见配置：

```json
{
  "providers": {
    "openai": {
      "apiKey": "${OPENAI_API_KEY}"
    },
    "deepseek": {
      "apiKey": "${DEEPSEEK_API_KEY}"
    },
    "openrouter": {
      "apiKey": "${OPENROUTER_API_KEY}"
    },
    "ollama": {
      "apiBase": "http://localhost:11434/v1"
    }
  }
}
```

注意字段名：

- Python 源码中是 `api_key`、`api_base`。
- JSON 中通常写 `apiKey`、`apiBase`。
- schema 支持 camelCase alias。

### 6.5.5 channels

当前 `channels` 是一个允许 extra fields 的配置对象。内置和插件 channel 的默认配置会在 onboard 时注入。

示例：

```json
{
  "channels": {
    "sendProgress": true,
    "sendToolHints": false,
    "telegram": {
      "enabled": false,
      "botToken": "${TELEGRAM_BOT_TOKEN}",
      "allowFrom": []
    },
    "discord": {
      "enabled": false,
      "botToken": "${DISCORD_BOT_TOKEN}"
    }
  }
}
```

常见内置 channel：

```text
telegram
discord
slack
feishu
dingtalk
wecom
weixin
qq
whatsapp
matrix
email
msteams
mochat
websocket
```

### 6.5.6 tools

常用字段：

| 字段 | 作用 |
|---|---|
| `web` | Web 工具配置 |
| `exec` | Shell 执行工具配置 |
| `my` | MyTool 配置 |
| `imageGeneration` | 图像生成配置 |
| `mcpServers` | MCP Server 配置 |
| `ssrfWhitelist` | SSRF 保护白名单 |

MCP 示例：

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "."],
        "enabledTools": ["*"]
      }
    }
  }
}
```

### 6.5.7 gateway 和 heartbeat

Gateway 示例：

```json
{
  "gateway": {
    "host": "127.0.0.1",
    "port": 8765,
    "heartbeat": {
      "enabled": false,
      "intervalSeconds": 300,
      "keepRecentMessages": 20
    }
  }
}
```

Heartbeat 会读取 workspace 中的 `HEARTBEAT.md`，先让模型判断是否需要执行任务，再决定是否唤醒 Agent。

### 6.5.8 dream 长期记忆配置

`agents.defaults.dream` 控制 Dream：

```json
{
  "agents": {
    "defaults": {
      "dream": {
        "intervalH": 2,
        "maxBatchSize": 20,
        "maxIterations": 15
      }
    }
  }
}
```

Dream 会读取 `memory/history.jsonl` 中未处理的记录，并整理长期记忆。

---

## 6.6 第一次运行：CLI Agent

### 6.6.1 启动

当前 CLI 交互入口是：

```bash
nanobot agent
```

指定配置：

```bash
nanobot agent --config config.json
```

指定 workspace：

```bash
nanobot agent --workspace .
```

### 6.6.2 运行后可以观察什么

试着输入：

```text
你好，请介绍一下你自己。
```

再输入：

```text
请查看当前目录有哪些文件，并总结项目结构。
```

你可以观察：

- 是否调用文件工具。
- 是否生成 session 文件。
- 回复是否被保存到 session。
- 工具结果是否被截断或摘要。

### 6.6.3 常用命令

```bash
nanobot --help
nanobot status
nanobot agent --help
nanobot gateway --help
nanobot channels-status
```

---

## 6.7 启动 Gateway 与 WebUI

### 6.7.1 启动 Gateway

```bash
nanobot gateway
```

指定端口：

```bash
nanobot gateway --port 8765
```

指定配置：

```bash
nanobot gateway --config config.json
```

Gateway 会：

- 加载配置。
- 创建 AgentLoop。
- 启动 ChannelManager。
- 启动 CronService。
- 启动 HeartbeatService。
- 注册 Dream 系统任务。
- 提供 WebUI / API / WebSocket 运行时。

### 6.7.2 WebUI 开发模式

开发 WebUI：

```bash
cd webui
bun run dev
```

Vite dev server 会代理 API/WS 到 gateway `:8765`。如果 gateway 端口不同，可设置：

```bash
NANOBOT_API_URL=http://127.0.0.1:8765 bun run dev
```

### 6.7.3 构建 WebUI

```bash
cd webui
bun run build
```

构建输出会进入 Python 包中用于 wheel 分发。

---

## 6.8 引导文件体系

当前 workspace 模板包括：

| 文件 | 作用 |
|---|---|
| `AGENTS.md` | Agent 的主要身份、行为和项目规则 |
| `SOUL.md` | 更稳定的人格/价值观层描述 |
| `USER.md` | 用户画像与偏好 |
| `TOOLS.md` | 工具使用规范 |
| `HEARTBEAT.md` | 心跳唤醒时如何判断任务 |
| `memory/MEMORY.md` | 长期记忆 |

### AGENTS.md

适合写：

```markdown
# 我的助手

## 角色

你是一个偏工程实践的 AI 助手。

## 工作方式

- 先理解上下文，再动手。
- 修改代码前说明要改什么。
- 回答要简洁，但保留关键依据。
```

### USER.md

适合写用户偏好：

```markdown
# 用户画像

- 偏好中文回答。
- 关注 Python、Agent、后端工程。
- 喜欢先给结论，再给依据。
```

### HEARTBEAT.md

适合写长期观察任务：

```markdown
# 心跳任务

每次心跳时：

1. 检查 workspace 中是否有 TODO.md。
2. 如果有未完成事项，判断是否需要提醒用户。
3. 只有真的需要用户注意时才发送消息。
```

---

## 6.9 观察运行后生成的文件

运行后典型 workspace：

```text
workspace/
├── config.json
├── AGENTS.md
├── SOUL.md
├── USER.md
├── TOOLS.md
├── HEARTBEAT.md
├── memory/
│   ├── MEMORY.md
│   ├── history.jsonl
│   ├── .cursor
│   └── .dream_cursor
├── sessions/
│   └── <session_key>.jsonl
├── cron/
│   └── jobs.json
└── skills/
```

### 重点观察

| 文件 | 什么时候出现 |
|---|---|
| `sessions/*.jsonl` | 发生对话后 |
| `memory/history.jsonl` | Consolidator 归档历史后 |
| `memory/.dream_cursor` | Dream 处理历史后 |
| `cron/jobs.json` | 创建定时任务后 |

注意：

> 不要再按旧文档去找 `memory/HISTORY.md` 作为当前主历史文件。当前主历史归档是 `memory/history.jsonl`。

---

## 6.10 常见问题排错

### 6.10.1 Python 版本错误

错误表现：

```text
requires-python >=3.11
```

解决：

```bash
python --version
conda create -n nanobot python=3.12 -y
```

### 6.10.2 nanobot 命令找不到

排查：

```bash
python -m pip show nanobot-ai
python -m pip install nanobot-ai
```

推荐：

```bash
uv tool install nanobot-ai
```

### 6.10.3 API Key 无效

排查：

- 环境变量是否存在。
- provider 和 model 是否匹配。
- `apiKey` 是否写错。
- 是否需要配置 `apiBase`。

例如 DeepSeek：

```json
{
  "agents": {
    "defaults": {
      "provider": "deepseek",
      "model": "deepseek-chat"
    }
  },
  "providers": {
    "deepseek": {
      "apiKey": "${DEEPSEEK_API_KEY}"
    }
  }
}
```

### 6.10.4 Model not found

常见原因：

```text
provider = deepseek
model = gpt-4o
```

修正：

```text
provider = openai   -> model = gpt-4o
provider = deepseek -> model = deepseek-chat
provider = ollama   -> model = 本地模型名
```

### 6.10.5 工具不可用

排查：

- 对应工具配置是否禁用。
- Shell 工具是否被配置限制。
- 文件是否在 workspace 边界内。
- Web 工具是否需要搜索 API。
- SSRF 是否拦截了内网地址。

当前不应再用旧文档里的 `restrict_to_workspace` 作为准确字段名，应以 `tools` 下各工具配置和安全边界实现为准。

### 6.10.6 MCP 连接失败

排查：

| 问题 | 排查 |
|---|---|
| stdio server 不启动 | 单独运行 command + args |
| stdout 污染 | MCP Server 不要把日志写到 stdout |
| HTTP 不通 | 检查 url、端口、headers |
| 工具未注册 | 检查 `enabledTools` |
| Windows npx 问题 | 尝试完整命令路径，或确认 `.cmd` 可执行 |

### 6.10.7 Gateway 端口占用

指定其他端口：

```bash
nanobot gateway --port 8766
```

WebUI dev server 对应设置：

```bash
NANOBOT_API_URL=http://127.0.0.1:8766 bun run dev
```

---

## 6.11 实战练习

### 练习 1：创建一个代码审查助手

1. 创建 workspace。

```bash
mkdir code-review-agent
cd code-review-agent
nanobot onboard
```

2. 编辑 `AGENTS.md`。

```markdown
# 代码审查助手

## 职责

你负责审查 Python 和 TypeScript 项目中的风险。

## 输出要求

- 先列出高风险问题。
- 每个问题说明文件位置、影响和修复建议。
- 没有问题时明确说明。
```

3. 启动：

```bash
nanobot agent
```

### 练习 2：配置 DeepSeek

```json
{
  "agents": {
    "defaults": {
      "workspace": ".",
      "provider": "deepseek",
      "model": "deepseek-chat"
    }
  },
  "providers": {
    "deepseek": {
      "apiKey": "${DEEPSEEK_API_KEY}"
    }
  }
}
```

启动：

```bash
nanobot agent --config config.json
```

### 练习 3：观察记忆系统

1. 与 Agent 对话几轮。
2. 查看 `sessions/` 是否出现 jsonl。
3. 触发较长对话，让 Consolidator 有机会归档。
4. 查看：

```bash
type memory\MEMORY.md
type memory\history.jsonl
```

5. 如果启用了 Gateway / Dream，观察 `.dream_cursor` 是否更新。

### 练习 4：启动 Gateway + WebUI

终端 1：

```bash
nanobot gateway --port 8765
```

终端 2：

```bash
cd webui
bun run dev
```

然后在浏览器打开 Vite 输出的地址。

---

## 6.12 面试话术

### 话术 1：描述你如何搭建 nanobot 环境

> "我先确认 Python 版本，因为当前 nanobot 要求 Python 3.11 以上。然后用 uv 或 pip 安装 nanobot-ai，运行 nanobot onboard 生成 config.json 和 workspace 模板文件。配置里主要设置 agents.defaults 的 provider/model/workspace，以及 providers 下对应 API Key。最后用 nanobot agent 进入 CLI 交互，或用 nanobot gateway 启动 WebUI 和多平台运行时。"

### 话术 2：config.json 的设计理念

> "当前 nanobot 用 Pydantic schema 管理 config.json。顶层分成 agents、providers、channels、tools、gateway、api、modelPresets。agents.defaults 决定默认模型、workspace、上下文和运行参数；providers 保存模型供应商配置；channels 保存平台配置；tools 保存 exec、web、MCP、SSRF 等工具配置。这种结构把运行时能力集中到一个配置入口。"

### 话术 3：当前记忆文件怎么观察

> "运行后我重点看 sessions 和 memory 目录。sessions 里是每个会话的 JSONL 短期历史；memory/MEMORY.md 是长期记忆；memory/history.jsonl 是当前主历史归档；Dream 会根据 history.jsonl 进一步整理长期记忆。旧文档里的 HISTORY.md 已经不是当前主历史文件。"

### 话术 4：遇到问题怎么排查

> "我会按层排查：先看 CLI 是否能启动，再看 config.json 是否解析正确；模型问题看 provider/model/apiKey；工具问题看 tools 配置和安全边界；MCP 问题先单独运行 server，再看 tools.mcpServers、enabledTools 和传输类型；WebUI 问题看 gateway 端口和 Vite proxy。"

---

## 6.13 本章小结

### 核心知识点回顾

```text
安装:
  Python >= 3.11
  pip install nanobot-ai
  uv tool install nanobot-ai
  pip install -e ".[dev]"

初始化:
  nanobot onboard

运行:
  nanobot agent
  nanobot gateway
  nanobot serve

配置:
  config.json
  agents / providers / channels / tools / gateway

workspace:
  AGENTS.md
  SOUL.md
  USER.md
  TOOLS.md
  HEARTBEAT.md
  memory/MEMORY.md
  memory/history.jsonl
  sessions/*.jsonl
  cron/jobs.json
```

### 当前项目校准点

| 旧说法 | 当前准确说法 |
|---|---|
| Python 3.10+ | 当前项目要求 Python 3.11+ |
| `nanobot` 直接进入交互 | 当前推荐 `nanobot agent` |
| `memory/HISTORY.md` | 当前主历史是 `memory/history.jsonl` |
| `nanobot.yml` | 当前主配置是 `config.json` |
| 顶层 `mcp_servers` | 当前是 `tools.mcpServers` |
| `restrict_to_workspace` | 当前以 tools 配置和具体安全边界实现为准 |

> 面试记忆点：安装上手不是背命令，而是理解配置如何变成运行时。`config.json` 决定 Provider、Channel、Tool、Gateway；workspace 文件决定 Agent 身份、工具规范、用户画像、长期记忆和心跳行为。

