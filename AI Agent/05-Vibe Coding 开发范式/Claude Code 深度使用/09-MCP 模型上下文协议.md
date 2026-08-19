# 核心概念

> Model Content Protocol 官网：https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro
>
> GitHub：https://github.com/modelcontextprotocol
>
> MCP 集成平台：https://www.modelscope.cn/mcp

![](media/Harness-扩展点-基于核心模型的智能体增强体系.png)

**MCP（Model Context Protocol，模型上下文协议）**是由 Authropic 开源的一项**开放标准协议**。

核心目的：**标准化 AI 大模型（Agent / LLM）与外部数据源、本地工具及服务之间的连接通信方式**。可以把 MCP 理解为**给 AI 装"插件"或"扩展能力"**。

核心价值：**创建一个通用标准，让 AI 应用程序的开发与集成变得更加简单和统一**。

> 通过 MCP，像 Claude 或 ChatGPT 这样的 AI 应用程序可以连接到各种数据源（如本地文件、数据库）、工具（如搜索引擎、计算器）以及工作流程（如特定场景的提示命令）——从而能够获取关键信息并完成任务。

> [!IMPORTANT]
>
> 通俗理解 — **MCP 就像是 AI 界的 “USB-C 标准接口”**：
>
> 正如 USB-C 接口提供了一种标准化的方式来连接电子设备，MCP 则提供了一种标准化的方式，将**人工智能应用**与**外部系统相连**。
>
> ![](media/MCP-核心概念.png)

## 为什么需要 MCP？

- 解决的核心痛点：**从 N x M 降到 N + M**

```css
【传统架构（无统一协议）】
N 个 AI 客户端  ✕  M 个数据源/API  =  需要编写 N × M 种对接逻辑

【MCP 架构（统一标准协议）】
N 个 AI 客户端 (MCP Client)  +  M 个数据源 (MCP Server)  =  仅需编写 N + M 种适配层
```

- **在 MCP 未出现之前**：

  **LLM 大模型**想要**接入外部工具能力**只能通过 **Function Calling（函数式调用）**的形式**一个个对接其他平台的 API 接口**，根据拿到的结果进行下一步的分析、推理，但是这会造成一个严重的问题：

  - **N x M（多对多关系）**：

    ​	AI 客户端有多个，平台数据源/API 也有多个，那么意味着 **LLM 大模型**需要**针对多个平台数据源/API 编写多个对应不同的对接逻辑**，业务代码**重复性、复杂度**呈**指数级增长**，十分**不利于代码维护**。

    > 就像早期的各种专有充电接口。想让 AI 连 PostgreSQL，需要写一套定制插件代码；想让 AI 连 GitHub，又要写一套 API 包装代码；如果换了一个新的 AI 框架（如 Cursor 或 AutoGen），这些代码全得重写一遍。

- **有了 MCP 之后**：

  - **N + M（多对一、一对多关系）**：

    MCP 作为一个**中间层服务**存在，要求 **服务平台** 与 **客户端** 都需要**遵守 MCP 模型上下文协议规范**。

    - **MCP Client（客户端）**：**宿主环境（“USB 接口”）**，比如 Claude Code、Cursor 等任何 Agent

    - **MCP Server（服务端）**：**具体的工具提供方（“USB 外设”）**，比如 PostgreSQL MCP Server、GitHub MCP Server

    这样，MCP Client **只需要编写一套 MCP 逻辑**，就可以**对接多个不同的 MCP Server 提供的服务能力**。

    不仅解放了重复性劳动力，还极大增强了 Agent 应用的可维护性。

    ````css
    ┌───────────────────────────────────────────────────────────────┐
    │                    MCP Host / Client (宿主端)                 │
    │      (例如：Claude Code CLI, Cursor, Claude Desktop App)      │
    └───────────────────────────────┬───────────────────────────────┘
                                    │  MCP Standard Protocol
                                    │  (使用 stdio 本地进程或 SSE 网络)
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
            ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
            │  PostgreSQL  │ │  GitHub MCP  │ │  Filesystem  │
            │  MCP Server  │ │    Server    │ │  MCP Server  │
            └───────┬──────┘ └───────┬──────┘ └───────┬──────┘
                    ▼               ▼               ▼
                 Postgres        GitHub API      本地磁盘文件
    ````

![](media/MCP-为什么需要MCP.png)



​	
