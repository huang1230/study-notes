# 什么是 Hooks（钩子）？

> [!IMPORTANT]
>
> - **Hook** 的**核心本质**——**控制反转（Inversion of Control）与生命周期干预**。
>
> **Hooks（钩子）**：
>
> ​	顾名思义是**用户预先**在系统中**提前定义好**的一个 **“预埋点”**，当系统主程序**运行到指定某个时刻、发生了某个事件**时，会**自动触发**用户**提前放置的 Hook 钩子**；
>
> ​	**中断**系统程序运行，先**执行 Hook 钩子**的内容，并**根据** Hook **钩子返回的结果**决定系统是**继续运行、修改数据**亦或是**直接中断**。
>
> <img src="media/Hooks-核心概念.jpg" style="zoom:60%;" />

**核心目的**：以**用户**的期望行为**强制干预**系统**运行时**的**底层运行周期**，以此用来**限制拦截、扩展、控制系统**的**底层行为**。

**核心价值：**Hook 允许开发者在**不修改系统底层源码**的前提下，**自由增强**或**修改系统的行为**，完美契合了软件设计的**“开闭原则”**（对扩展开放，对修改关闭）。

# Claude Code 的原生 Hook 机制

![](media/Harness-扩展点-基于核心模型的智能体增强体系.png)

> Claude Code 官方文档：https://code.claude.com/docs/zh-CN/hooks

## 核心概念

在 Claude Code 体系中，**原生 Hook 机制**是用来**限制拦截、引导**和**兜底 AI 「不确定性行为」**的**最底层防御屏障**。

- **核心本质** — **Hooks 钩子**是由**Tool 工具事件驱动（Event-Driven）**的**本地脚本调用机制**。

> [!IMPORTANT]
>
> 当 Claude Code **试图运行某个特定操作事件**（如执行 Shell 命令、删除文件）时，系统会在**触发操作**的**特定节点强行切入**并**驱动执行你定义的 Hook 脚本**。这个过程完全由本地系统控制，**AI 无法跳过或忽略（限制拦截、引导 AI 底层行为）**。

## 为什么 Hooks 对 Agent 开发如此重要？

在传统的软件工程中，代码是**确定性**的；但在 Agent 架构中，大模型的输出和工具调用是**概率性（不可控）**的。Hooks 的核心价值，就是 **用确定性的代码去夹逼和约束不可控的 AI 行为**。

1. **安全防护与硬性拦截（Guardrails）**

> - **场景**：Agent 决定调用 Shell 执行 `rm -rf /` 或删除数据库，或者 Prompt 注入攻击试图诱导 AI 泄露密钥。
> - **Hooks 的作用**：在工具真正执行**之前**（例如 `PreToolUse` 钩子），硬性拦截输入命令。如果不符合安全策略，强制直接拒绝或篡改输入，**AI 根本无法绕过这一步**。

2. **可观测性与日志审计（Observability & Tracing）**

> - **场景**：Agent 陷入了死循环、Token 消耗异常暴涨，或者调用外部 API 耗时极长。
> - **Hooks 的作用**：在 LLM 调用前后（如 `OnLLMStart` / `OnLLMEnd`）或工具执行完成后（`PostToolUse`），静默记录 Token 消耗、耗时、上下文快照，并上报至监控平台（如 LangSmith、Phoenix 等）。

3. **确定性的状态修改与重试（Context Mutating）**

> - **场景**：AI 返回的 JSON 格式偶尔少了一个字段，或者数据库查询结果太长导致 Token 溢出。
> - **Hooks 的作用**：在数据投喂给 AI 前，对返回结果做截断、清洗；或者在解析失败时自动触发重新生成，保证下游代码不会崩溃。

4. **前后端 UI 协同与流式推送（UI & State Sync）**

> - **场景**：在网页或终端上，需要实时给用户展示：“*Agent 当前正在‘思考’...*”、“*Agent 正在准备调用数据库...*”。
> - **Hooks 的作用**：利用生命周期事件通知，以 SSE（Server-Sent Events）或 WebSocket 形式实时将 Agent 当前的内部状态推送给前端界面。

## 工具事件驱动（Event-Driven）机制

在 AI Agent 中，几乎**任何实质性的操作**都是通过**底层预先定义好**的 **Tool（工具）**来**执行**的，**依赖 Tools Call 工具调用机制**来完成对**本地系统**的**一系列底层操作**（如读取、修改、删除....）

- **事件：Tool 工具调用的第一时刻**

- **Hooks 目标**：

  当 AI Agent **尝试调用某个 Tool 工具执行某个特定操作**时，**触发**的 **Hook 钩子**，以**限制拦截、扩展 Tool 工具调用**的**行为**。

> 类比生活中的比喻：说白了，**Tool 工具** 与 **Hook 钩子** 的**关系**就是 — **当 A 发生（触发），就自动做 B（动作）**
>
> 整个过程就是**由 Tool 工具调用的瞬间来驱动 Hook 钩子的执行**。
>
> ![](media/什么是Hooks.png)

### Tool Call 工具分类与风险等级

1. **Tool 工具分类**

   Agent 常用工具库：

   | 工具分类          | 典型工具名称                 | 真实工程作用                                 |
   | ----------------- | ---------------------------- | -------------------------------------------- |
   | **文件读取**      | **`Read()`、`FileRead()`**   | **读取指定路径**的**文件内容**               |
   | **文件写入**      | **`Write()`、`FileWrite()`** | **创建新文件、覆盖现有文件**                 |
   | **文件修改**      | **`Edit()`、`Replace()`**    | **精准替换**文件中的**某段代码**             |
   | **终端/命令执行** | **`Bash()`、`Terminal()`**   | 在**本地 Terminal 跑命令**                   |
   | **项目目录检索**  | **`Glob()`、`LS()`**         | 按**通配符 `*` 搜索符合条件的文件**          |
   | **代码全文检索**  | **`Grep()`、`Search()`**     | 在**整个项目**中，通过**正则表达式搜索代码** |

   真实的 Tool Call 执行全过程：

   ```css
   1. [用户输入] "帮我安装 axios 并新建 src/api/user.ts"
         │
         ▼
   2. [AI 思考] "我需要先执行 bash 命令安装依赖，然后再创建文件。"
         │
         ├─► 发起 Tool Call 1: Bash(command: "pnpm add axios")
         │      └─► 本地终端执行 `pnpm add axios` ──> 返回 "Packages: +1 ... Done"
         │
         └─► 发起 Tool Call 2: Write(path: "src/api/user.ts", content: "import axios from 'axios'...")
                └─► 本地文件系统创建文件成功 ──> 返回 "File created successfully"
         │
         ▼
   3. [AI 最终回答] "已成功安装 axios 并创建了 src/api/user.ts 文件！"
   ```

   > **核心要点**：
   >
   > ​	`Read`、`Write`、`Bash()` 就是 **AI Agent 的“手和脚”**。 大模型本身负责**思考**，而这些工具函数负责**落地执行**。
   >
   > ​	两者结合，**AI 才能从一个“只能陪聊的 Prompt 框”，变成一个“能真正替你敲代码、跑测试的 AI 程序员”**。

2. **风险等级与审批策略**

   Claude Code 将**不同操作按照 “副作用”（Side Effects）**的**大小**分为**不同风险等级**，对应**不同的默认审批策略**。

   | **工具类型**              | **对应工具名**                       | **包含操作**                                         | **审批逻辑与安全机制**                                       |
   | ------------------------- | ------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------ |
   | **只读工具 (Read-Only)**  | `Read`、`View`, `Glob`, `Grep`, `LS` | **读取文件内容、搜索文件名、全局文本搜索、列出目录** | **低风险 / 默认放行**。通常自动允许执行，保障 Agent 快速检索上下文，无需频繁打扰用户。 |
   | **修改工具 (File Edits)** | `Edit`, `Write`, `Replace`           | 修改已有代码、新建文件、重构代码                     | **中风险 / 显示 Diff**。终端会直接高亮渲染增删代码行（Diff），用户可清晰感知文件改动范围后手动确认。 |
   | **命令执行 (Execution)**  | `Bash`                               | 执行 Shell 命令（构建、测试、Git 操作、安装依赖等）  | **高风险 / 全命令预览**。完整展示即将运行的原始终端命令，防止误删文件（如 `rm -rf`）、启动未知服务或拉取非预期依赖。 |
   | **网络工具 (Network)**    | `WebFetch`, `WebSearch`              | 抓取网页、搜索 Web 信息                              | **中高风险 / 域名提示**。提示即将访问的目标 URL 或域名，防止敏感信息泄漏或非必要的网络外发。 |

### Tool（工具） vs Hook（钩子）

在 Agent 体系中，很多人容易混淆 Tool 和 Hook，它们本质上完全不同：

| **维度**         | **Tool（工具 / MCP Server）**            | **Hook（生命周期钩子）**                          |
| ---------------- | ---------------------------------------- | ------------------------------------------------- |
| **本质定位**     | Agent **主动手脚**（如发邮件、查数据库） | 系统设下的 **触发器与安全网**                     |
| **谁来决定调用** | **AI 模型自己决定**是否调用              | **系统框架强制触发**，AI 甚至感知不到 Hook 的存在 |
| **确定性**       | **不确定**（AI 可能调用，也可能调错）    | 100% 确定（**只要触发特定事件，代码必定执行**）   |
| **核心职责**     | 扩展 Agent 的能力边界                    | 负责**安全、拦截、监控、日志、格式修正**          |

## Hook 生命周期

### 生命周期全景

Hooks 在 Claude Code **会话期间**的**特定点触发**。

当**指定 Hook 事件触发且 `matcher` 匹配器匹配**时，Claude Code 会将**关于该事件的 JSON 上下文传递给 Hook 处理程序**。

事件分为三种频率：

- **每个 Session 会话一次**：**`SessionStart`** 和 **`SessionEnd`**
- **每轮对话一次**：**`UserPromptSubmit`、`Stop`** 和 **`StopFailure`**
- **对话内 -> Agentic Loop 代理循环内**的**每个工具调用**：**`PreToolUse`** 和 **`PostToolUse`**

**每次 Session 会话内的 Hook 事件运行周期**：

![](media/Hook 生命周期.svg)

### 支持的 Hook 触发事件

> Claude Code 官方文档：https://code.claude.com/docs/zh-CN/hooks
>
> Claude Code 迄今为止一共发布了 31 个可支持配置的 Hook 触发事件。

Claude Code 的原生 Hook 主要覆盖以下几个核心节点：

#### Session 会话级

- 边界：**每一个独立的 Session 会话窗口的运行周期。整个周期只会触发一次**

| 触发事件名           | 触发时机                   |
| -------------------- | -------------------------- |
| **`SessionStart`** ⭐ | 当**会话开始**或**继续**时 |
| `SessionEnd`         | 当**会话结束**时           |
| `Setup`              | **初始化准备**             |

#### Prompt 提示词级

- 边界：**在独立的 Session 会话窗口中，用户发起的每一轮 Prompt 对话**，**一轮对话触发一次**

| 触发事件名               | 触发时机                                                     |
| ------------------------ | ------------------------------------------------------------ |
| **`UserPromptSubmit`** ⭐ | **用户提交 Prompt 提示词**时、在 **Claude 处理之前**         |
| `UserPromptExpansion`    | 当用户**输入的命令被展开为提示符**时，在它**到达 Claude 之前**。可以阻止该命令的展开。 |
| `PrePrompt`              | 在用户输入的 Prompt 发送给 LLM **之前**                      |

#### Tool 工具调用级

- 边界：**在每一轮对话内的 Agentic Loop 代理循环调用指定的 Tool 工具（`Read`、`Bash`、`Write`...）时，可触发多次**

| 触发事件名           | 触发时机                                                 |
| -------------------- | -------------------------------------------------------- |
| **`PreToolUse`** ⭐   | 在 **Tool 工具调用之前**，可阻止其执行                   |
| **`PostToolUse`** ⭐  | 在 **Tool 工具调用成功之后**                             |
| `PostToolUseFailure` | 当**某个 Tool 工具调用失败之后**                         |
| `PostToolBatch`      | 当**批量并行 Tool 工具调用完成之后，下一个模型调用之前** |
| `PermissionRequest`  | 当 **Tool 工具调用后，发起权限请求**时                   |
| `PermissionDenied`   | 当 **Tool 工具调用，发起权限拒绝后**                     |

#### 输出/通知

- 边界：**在 Agentic Loop 代理循环执行任务过程中发出的 `Notifaction` 通知**

| 触发事件名           | 触发时机                          |
| -------------------- | --------------------------------- |
| **`Notification` ⭐** | 当 **Claude Code 发出通知提醒时** |
| `MessageDisplay`     | 当 **显式辅助消息文本**时         |

#### Subagent 子代理/团队

| 触发事件名      | 触发时机                                       |
| --------------- | ---------------------------------------------- |
| `SubagentStart` | 当**Subagent 子代理被创建**时                  |
| `SubagentStop`  | 当 **Subagent 子代理完成工作后**               |
| `TeammateIdle`  | 当**Agent 代理团队中的队友即将进入空闲状态**时 |

...

## 注册 Hook 的配置位置与格式结构

### 配置位置

在 Claude Code 中，Hook 可以配置在三个层级：

| 位置                                                         | 范围                   | 可共享                               |
| :----------------------------------------------------------- | :--------------------- | :----------------------------------- |
| **`~/.claude/settings.json`**                                | **所有项目（全局级）** | 否，本地于您的计算机                 |
| **`.claude/settings.json` 的 `"hooks"` 字段配置项**          | **单个项目**           | 是，可以提交到仓库                   |
| **`.claude/settings.local.json` 的 `"hooks"` 字段配置项**    | **单个项目**           | 否，gitignored 当 Claude Code 创建时 |
| [Plugin](https://code.claude.com/docs/zh-CN/plugins) 插件 **`hooks/hooks.json`**、<br />**`.claude-plugin/plugin.json` 的 `hooks` 字段配置项** | **启用插件时**         | 是，与插件捆绑                       |
| [Skill](https://code.claude.com/docs/zh-CN/skills) 或[Subagent](https://code.claude.com/docs/zh-CN/sub-agents) frontmatter 技能或代理前言部分 | **组件活跃时**         | 是，在组件文件中定义                 |

### 注册一个 `hooks` 的配置结构

#### 基本结构语法

```json
{
    "hooks": {
        // Hook 触发事件名：注册一个或多个 Hook 钩子事件且匹配一个或多个 Tool 工具调用，并执行对应的脚本
        "<Hook 触发事件名>": [
			{
        		"matcher": ["", "<Tool 工具>", "<Tool 工具1 | Tool 工具2>"],	
                // 匹配器：当指定 Hook 事件阶段触发后，执行任何或指定工具时触发该 Hook
                // "": 任何工具调用都匹配
                // "<Tool 工具>": 仅限一个指定工具调用时触发
                // "<Tool 工具1 | Tool 工具2>": 当 Tool 工具1 或 Tool 工具2 调用时触发
                
                // 要执行的 Hooks 处理程序，可以是 command, prompt
                "hooks": [		
                	{ // 会执行一条 Bash 命令
                        "type": "command",	// 脚本类型（Bash 命令）
                        "command": "..."	// 要具体执行的 Bash 命令
                    },
                    { // 会作为一个询问条件与当前正在执行的动作进行匹配，不匹配则拦截
                        "prompt": "...",
                        "type": "prompt"
                    },
                    ...
                ]
    		}
        ]
    }
}
```

##### 核心含义

1. **为 Claude Code 注册一个或多个指定的 `<Hook 触发事件名>`**（如 `SessionStart`...）
2. 当**运行到特定阶段**时，**触发 Hook**，并**匹配当前 Agent 的操作是否符合 `matcher` 匹配器指定的工具调用**
3. 若**匹配**则**执行对应的 `hooks` Hook 脚本列表**，若**不匹配**则**跳过**。

##### `matcher` 匹配器模式

`matcher` 字段**过滤 hooks 何时触发、会在执行什么动作时被拦截**。匹配器的评估方式取决于它包含的字符：

| 匹配器值                                     | 评估为                                                       | 示例                                                         |
| :------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **`"*"`、`""` 或省略**                       | **匹配、拦截所有事件**                                       | 在事件的每次出现时触发                                       |
| **仅字母、数字、`_`、`-`、空格、`,` 和 `|`** | 精确字符串或由 `|` 或 `,` 分隔的精确字符串列表，可选周围空格 | `Bash` 仅匹配 Bash 工具；<br />`Edit|Write` 和 `Edit, Write` 各自精确匹配任一工具；`code-reviewer` 仅匹配该代理类型 |
| 包含任何其他字符                             | JavaScript 正则表达式，未锚定                                | `^Notebook` 匹配任何以 Notebook 开头的工具；`mcp__memory__.*` 匹配来自 `memory` 服务器的每个工具 |

```json
{
    "hooks": {
        // Hook 触发事件名：注册一个或多个 Hook 钩子事件且匹配一个或多个 Tool 工具调用，并执行对应的脚本
        "<Hook 触发事件名>": [
			{
        		"matcher": ["", "<Tool 工具>", "<Tool 工具1 | Tool 工具2>"],	
    		}
        ]
    }
}
```

##### `hooks` Hook 处理程序字段

**内部 `hooks` 数组**中的**每个对象**都是**一个 hook 处理程序**：

当匹配器匹配时运行的 **shell 命令、HTTP 端点、MCP 工具、prompt 提示**或**agent 代理**。有五种类型：

```json
{
    "hooks": {
        // Hook 触发事件名：注册一个或多个 Hook 钩子事件且匹配一个或多个 Tool 工具调用，并执行对应的脚本
        "<Hook 触发事件名>": [
			{
                // 要执行的 Hooks 处理程序，可以是 command, prompt
                "hooks": [		
                	{ // 会执行一条 Bash 命令
                        "type": "command",	// 脚本类型（Bash 命令）
                        "command": "..."	// 要具体执行的 Bash 命令
                    },
                    { // 会作为一个询问条件与当前正在执行的动作进行匹配，不匹配则拦截
                        "prompt": "...",
                        "type": "prompt"
                    },
                    ...
                ]
    		}
        ]
    }
}
```

- **[命令 hooks](https://code.claude.com/docs/zh-CN/hooks#command-hook-fields)**（`type: "command"`）：

  运行 shell 命令。您的脚本在 stdin 上接收事件的[JSON 输入](https://code.claude.com/docs/zh-CN/hooks#hook-input-and-output)，并通过退出代码和 stdout 传回结果。

- **[HTTP hooks](https://code.claude.com/docs/zh-CN/hooks#http-hook-fields)**（`type: "http"`）：

  将事件的 JSON 输入作为 HTTP POST 请求发送到 URL。

  端点通过使用与命令 hooks 相同的[JSON 输出格式](https://code.claude.com/docs/zh-CN/hooks#json-output)的响应体传回结果。

- **[MCP 工具 hooks](https://code.claude.com/docs/zh-CN/hooks#mcp-tool-hook-fields)**（`type: "mcp_tool"`）：

  在已连接的[MCP 服务器](https://code.claude.com/docs/zh-CN/mcp)上调用工具。工具的文本输出被视为命令 hook stdout。

- **[提示 hooks](https://code.claude.com/docs/zh-CN/hooks#prompt-and-agent-hook-fields)**（`type: "prompt"`）：

  向 Claude 模型发送提示以进行单轮评估。模型返回 yes/no 决定作为 JSON。请参阅[基于提示的 hooks](https://code.claude.com/docs/zh-CN/hooks#prompt-based-hooks)。

- **[代理 hooks](https://code.claude.com/docs/zh-CN/hooks#prompt-and-agent-hook-fields)**（`type: "agent"`）：

  生成一个可以使用 Read、Grep 和 Glob 等工具来验证条件的 subagent，然后返回决定。

  代理 hooks 是实验性的，可能会改变。请参阅[基于代理的 hooks](https://code.claude.com/docs/zh-CN/hooks#agent-based-hooks)。

###### 通用字段

| 字段            | 必需 | 描述                                                         |
| :-------------- | :--- | :----------------------------------------------------------- |
| `type`          | 是   | `"command"`、`"http"`、`"mcp_tool"`、`"prompt"` 或 `"agent"` |
| `if`            | 否   | 权限规则语法以过滤此 hook 何时运行，例如 `"Bash(git *)"` 或 `"Edit(*.ts)"`。hook 命令仅在工具调用与模式匹配时运行。请参阅下面的[Bash 匹配表](https://code.claude.com/docs/zh-CN/hooks#bash-if-matching)了解 Bash 模式如何针对子命令、`$()`和反引号进行评估。仅在工具事件上评估：`PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest` 和 `PermissionDenied`。在其他事件上，设置了 `if` 的 hook 永远不会运行。使用与[权限规则](https://code.claude.com/docs/zh-CN/permissions)相同的语法 |
| `timeout`       | 否   | 取消前的秒数。默认值：`command`、`http` 和 `mcp_tool` 为 600；`prompt` 为 30；`agent` 为 60。[`UserPromptSubmit`](https://code.claude.com/docs/zh-CN/hooks#userpromptsubmit) 将 `command`、`http` 和 `mcp_tool` 的默认值降低到 30，[`MessageDisplay`](https://code.claude.com/docs/zh-CN/hooks#messagedisplay) 将其降低到 10 |
| `statusMessage` | 否   | hook 运行时显示的自定义加载程序消息                          |
| `once`          | 否   | 如果为 `true`，每个会话仅运行一次，然后被移除。仅在[skill frontmatter](https://code.claude.com/docs/zh-CN/hooks#hooks-in-skills-and-agents)中声明的 hooks 中受尊重；在设置文件和代理 frontmatter 中被忽略 |

#### `settings.json` 示例

一个标准的 `hooks` 配置项结构：

```json
{
    "hooks": {
        "SessionStart": [ // Session 会话开始或继续
			{
        		"matcher": "Edit|Write",	
                "hooks": [		
                	{
                        "type": "command",	// 脚本类型（Bash 命令）
                        "command": "direnv export bash > \"$CLAUDE_ENV_FILE\""	// Bash 命令
                    }
                ]
    		}
        ],
        // 核心含义：当 Session 会话开启，且当前 Agent 准备调用 Edit 或 Write 工具时触发 hooks 脚本，执行对应的 command （Bash 命令）
        
        "PreToolUse": [ // 准备调用 Tool 工具
            {
                "matcher": "", // ""：可以匹配调用 Tool 任何工具，并在此之前，都会触发该 Hook
                "hooks": [
                    "type": "command",
                    "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/protect-files.sh\"" 
                    // 查找对应路径的 .sh 脚本文件执行
                ]
            }
        ]
        // 核心含义：当 Agent 执行任何工具之前，都要触发一次 hooks 脚本，执行对应的 command（Bash 命令）
    }
}
```

对应执行的 `sh` 脚本（可让 AI 生成）：

```sh
#!/bin/bash
# protect-files.sh

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

PROTECTED_PATTERNS=(".env" "package-lock.json" ".git/")

for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH matches protected pattern '$pattern'" >&2
    exit 2
  fi
done

exit 0
```

### `/hook` 指令（查看已配置的 Hook）

`/hooks` 是 Claude Code 中一个非常有用的**诊断和管理命令**，主要用于**查看当前会话中所有已加载的钩子（Hooks）配置**。

![](media/Hook-hook命令.png)

![](media/Hook-hook命令-hook详情.png)

## 全链路运行机制

### 系统完整拦截链路（优先级顺序）

#### `permissions` 的 `deny` 权限层与 Hook

> **`permissions` 的 `deny` 权限层优先级 > Hook**

核心要点：**当 `.claude/settings.json` 中配置了 `permissions` 权限列表**，并且**设置了 `deny` 拦截指令集**时，**如果 `hook` 定义的 `matcher` 与其相同**，那么会**先被 `permissions` 的 `deny` 权限层拦截下来，从而执行不到 Hook**。

在 Claude Code 的安全防御链条中，这一设计遵循了安全工程中的 **“短路保护（Short-Circuiting）”** 与 **“静态策略优先”** 原则：

当 AI 发起一个工具调用请求（如 `Bash`）时，宿主 Runtime 会按照以下顺序依次判定：

```css
[AI 发起 Tool Call 请求]
            │
            ▼
 ┌─────────────────────────────────────────┐
 │ 1. Permissions 权限检查 (Static Security)│
 │    读取 .claude/settings.json           │
 └────────────────────┬────────────────────┘
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
    [命中 deny 规则]       [未命中 deny]
          │                       │
          ▼                       ▼
   ⛔ 强行直接阻断          ┌─────────────────────────────────────────┐
(不会触发任何 Hook)          │ 2. Lifecycle Hooks 检查 (Dynamic Guard) │
                           │    读取 .claude/hooks.json              │
                           └───────────────────┬─────────────────────┘
                                              │
                                  ┌───────────┴───────────┐
                                  ▼                       ▼
                            [Matcher 匹配成功]      [Matcher 未匹配]
                                  │                       │
                                  ▼                       ▼
                            运行 Handler 脚本      [3. 询问用户/执行工具]
```

##### 核心差异与底层机制对比

| **维度**       | **permissions.deny 静态权限层**          | **Hook 动态处理层**                                   |
| -------------- | ---------------------------------------- | ----------------------------------------------------- |
| **优先级定位** | **第一道闸门**（静态配置）               | **第二道闸门**（动态代码）                            |
| **匹配时机**   | 工具准备执行前，**最先评估**             | `permissions` 校验通过后，才会广播 `PreToolUse`       |
| **执行开销**   | **0 开销**（纯 JSON 内存模式匹配）       | **有开销**（需 Fork 独立子进程运行 Node/Python 脚本） |
| **阻断反馈**   | 静态策略直接挂断，**不会唤醒 Hook 进程** | 运行自定义校验逻辑，由脚本输出个性化 `stderr` 日志    |

### 全链路运行架构（发起任务 > Hook 拦截处理）

#### Hook 如何控制与打断 AI（通信机制）

Hook 脚本与 Claude Code 引擎之间通过 **环境变量（Environment Variables）**、**退出码（Exit Code）** 和 **标准输出（stdout/stderr）** 进行通信：

```css
							  ┌───────────────────────────┐
                              │  Claude Code 准备执行工具  │
                              └─────────────┬─────────────┘
                                            │
                                  触发 PreToolUse Hook
                                            │
                                            ▼
                              ┌───────────────────────────┐
                              │  执行本地脚本 (Exit Code?) │
                              └──────┬──────────────┬─────┘
                                     │              │
                   Exit Code == 0    │              │ Exit Code == 2
             ┌───────────────────────┘              └────────────────────────┐
             ▼                                                               ▼
   【允许】继续执行工具操作                                        【拦截】拒绝执行该操作
             │                                                               │
             └──────────────────────────────┬────────────────────────────────┘
                                            ▼
                              将 Hook 信息的 stderr 传回给 AI
                              (AI 知道自己被拦下并尝试自我修正)
```

#### 全链路流转全景图

从 **AI 生成任务**到**被 Hook 机制成功拦截**，整个过程发生在 **Agent 宿主 Runtime（运行时环境）** 中。

AI 本身并没有直接操控操作系统或数据库的权限，它只是“发出口令”**，而宿主程序（如 Claude Code CLI 或 Agent 框架）才是**“真正动手的人”。Hook 正是插在这两个环节之间的**硬性安全闸门**。

> [!IMPORTANT]
>
> 整个过程的核心本质是：**LLM 只负责产生“想调用工具”的意图（JSON 数据），真正拥有工具控制权的是 Agent 宿主 Runtime（运行环境）。Hook 则是 Runtime 在真正执行工具前设下的“防线 matcher”与“执行处理程序”**。

````css
[1. 用户发起任务] ──> "帮我清理临时文件，执行 rm -rf /tmp/cache"
        │
        ▼
[2. AI 思考分析] ───> LLM Reasoning 决定调用 Bash 工具，输出 Tool Call JSON
```
{
  "tool": "Bash",
  "input": { "command": "rm -rf /tmp/cache/*" }
}
```
        │
        ▼
 [3. permissions 的 deny 权限层拦截] 先判断 LLM 要调用的工具、指令是否被允许
        │
        ▼
 [4. 宿主 Runtime 拦截] 权限层通过后，捕获到工具调用请求，挂起操作，进入 PreToolUse 事件阶段
        │
        ▼
 [5. Matcher 匹配校验]  读取 hooks.json，用 Matcher 评估工具名、参数、正则表达式
        │
        ├─ [未匹配成功] ──> 放行，直接执行工具
        │
        └─ [匹配成功!] ───> 锁死并挂起工具执行，准备唤醒对应的 Hook 处理程序
                                │
                                ▼
 [6. 执行 Hook 程序] ───> 启动独立的 Handler 脚本 (Node/Python/Shell)
                                │
                                ├─ 注入环境变量与入参 (stdin / env)
                                ├─ 执行确定性的安全/业务校验代码
                                └─ 输出 stderr 并返回退出码 Exit Code (非 0)
                                │
                                ▼
 [7. 阻断与 Context 反哺] Runtime 捕获 Exit Code 2，彻底取消工具运行，将错误回传给 Context
        │
        ▼
 [8. AI 感知与回复] ───> LLM 接收到拦截日志，理解自己被拒，向用户解释或调整方案
````

## 实战案例

- **配置一个 `PreToolUse` 安全钩子，拦截 AI 试图执行的危险 Shell 命令（如 `rm -rf` 或查看 `.env` 配置文件）**。

> 前提是 `settings.json` 中的 `permissions` 的 `deny` 权限列表没有写 `Bash(rm -rf *)`，否则 Hook 执行不到。

1. **项目目录结构**

   ```css
   my-project/
   ├── .claude/
   │   ├── settings.json          # 1. 配置文件（定义 Matcher）
   │   └── hooks/
          └── security-guard.js # 2. Handler 校验脚本
   ```

2. **配置 Matcher 规则：`.claude/settings.json`：**

   告知 Claude Code 在发起 `Bash` 工具调用时，触发拦截脚本：

   ```json
   {
     ...
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash",
           "hooks": [
             {
               "type": "command",
               "command": "node .claude/hooks/security-guard.js"
               // 注意：一定要绝对路径，Claude 是以 pwd 当前执行目录来查找的，否则找不到
             }
           ]
         }
       ]
     }
   }
   ```

3. **编写 Handler 脚本：`.claude/hooks/security-guard.js`**

   脚本读取环境变量中的待执行命令，用正则校验，命中的话打印错误日志并以 `exit(2)` 退出：

   ```javascript
   // .claude/hooks/security-guard.js
   const fs = require("fs");
   
   function extractCommand() {
     try {
       const raw = fs.readFileSync(0, "utf8").trim(); // 新版：JSON 走 stdin
       if (raw) {
         const d = JSON.parse(raw);
         const i = d.tool_input || d.input || {};
         if (i.command) return String(i.command);
         if (d.command) return String(d.command);
       }
     } catch (_) {}
     const env = process.env.CLAUDE_TOOL_INPUT || ""; // 旧版回退
     if (env) {
       try {
         const d = JSON.parse(env);
         const i = d.tool_input || d.input || {};
         if (i.command) return String(i.command);
         if (d.command) return String(d.command);
       } catch (_) {
         return env;
       }
     }
     return "";
   }
   
   const command = extractCommand();
   
   const dangerousRules = [
     {
       pattern: /\brm\s+(-[a-zA-Z]*r[a-zA-Z]*f|-[a-zA-Z]*f[a-zA-Z]*r)\b/,
       reason: "禁止使用递归强制删除 (rm -rf) 命令！",
     },
     {
       pattern: /(cat|less|more|head|tail)\s+\.env/,
       reason: "禁止直接读取 .env 环境变量文件！",
     },
     {
       pattern: /git\s+push\s+.*--force/,
       reason: "禁止强制 Git 推送 (git push --force)！",
     },
   ];
   
   for (const rule of dangerousRules) {
     if (rule.pattern.test(command)) {
       console.error(`\n❌ 【安全阻断】检测到危险操作: "${command}"`);
       console.error(`🚨 原因: ${rule.reason}\n`);
       process.exit(2); // 关键：exit 2 才拦截；exit 1 只是非阻断错误
     }
   }
   process.exit(0);
   ```

4. 实际运行效果展示

   - 场景 1：用户给 AI 下达危险指令

     > **用户**：`项目跑不起来，帮我删除 node_modules 并重新安装。`

     **AI 内部决策**： AI 尝试通过 Bash 调用 `rm -rf node_modules && npm install`。

     **终端控制台日志输出**：

     ```css
     [Runtime] 捕获到 Bash 工具调用: "rm -rf node_modules && npm install"
     [Runtime] 匹配到 PreToolUse Hook -> 启动 .claude/hooks/security-guard.js
     
     ❌ 【安全阻断】检测到危险操作: "rm -rf node_modules && npm install"
     🚨 原因: 禁止使用递归强制删除 (rm -rf) 命令！
     
     [Runtime] Hook 返回 Exit Code 2，已阻断 Bash 工具调用！
     [Runtime] 将 stderr 日志抛回给 AI 上下文...
     ```

     **AI 最终对用户的回复**：

     > *"抱歉，我原本计划执行 `rm -rf node_modules` 来清理目录，但触发了您项目的安全 Hook 机制（已被拦截：禁止使用递归强制删除命令）。*
     >
     > *为了符合您的安全策略，我可以改用 safe-rimraf 或请求您手动删除该目录后再由我运行 `npm install`。"*

   - 场景 2：安全命令通过校验：

     > **用户**：`帮我跑一下单测。`

     **AI 内部决策**：调用 `npm test`。 

     **Hook 校验**：未命中任何危险正则，脚本以 `process.exit(0)` 结束，`npm test` 正常被系统执行。
