# 核心概念

![](media/Harness-扩展点-基于核心模型的智能体增强体系.png)

> [!IMPORTANT]
>
> 在 AI Agent Harness 体系中，**Plugin（插件包）**是一个**集大成者。**
>
> **核心本质**：
>
> ​	将**分散的 Skills（技能）、Hooks（钩子）、MCP（工具/数据源服务）打包复用**，形成一个 **“开箱即用”** 的**功能增强包。**
>
> ​	开发者或团队**只需要安装一个 Plugin 插件**，就能**一次性为 Agent 注入 “工具链接（MCP）+ 自动化拦截（Hooks）+ 领域 SOP（Skills）”**。

- **核心作用**：**Plugin 插件包**是**将 Skills、Hooks、MCP 配置打包组合在一起**的**完整分发单元**

- **加载时机**：**安装/配置后始终生效**

- 通俗类比：**IDE 的扩展插件（如 GitLens、Vim 插件..）**

- **深度解读**：

  **Plugin 插件包**是**标准化、模块化分发 AI 能力**的**有效载体**。

  **团队内部**可以将**一套特定的技术栈工具链**（例如一套带有定制 Hooks + 专用 Skill + 数据库 MCP 的**开发套件**）**一键打包并分享给所有开发者**，做到**AI 能力**的**快速复用**。

# 三层架构设计

从整个 AI Plugin 插件生态中，共分为 三层关系：

![](media/Marketplace-Plugin 的关系总览.png)

> [!IMPORTANT]
>
> 三层架构设计—**关注点分离**：
>
> - **Marketplace 插件市场** 只管**分发**
> - **Plugin 插件** 只管**打包**
>   - **内部四大组件各自负责不同的能力维度（业务逻辑、生命周期、用户交互、外部连接）**。
>
> 这个三层架构完美地解耦了 **生态分发（Marketplace）**、**模块封装（Plugin）** 与 **底层原子能力（Skill / Hooks / Command / MCP Server）**。
>
> ```css
> ┌──────────────────────────────────────────────────────────────────────────────────┐
> │ 第一层： Marketplace（插件市场 / 分发渠道）                                        │
> │ 📌 解决“怎么找到并安装插件”                                                        │
> │ 作用：插件注册表 (Registry)、检索、版本控制、远程更新与依赖解析                       │
> └────────────────────────────────────────┬─────────────────────────────────────────┘
>                                          │  下载 / 卸载 / 同步
>                                          ▼
> ┌──────────────────────────────────────────────────────────────────────────────────┐
> │ 第二层： Plugin（插件打包单元）                                                     │
> │ 📌 解决“怎么组织并隔离业务逻辑”                                                     │
> │ 作用：以业务场景为单位的容器，提供配置管理、命名空间隔离（如 /plugin-name:command）     │
> └────────────────────────────────────────┬─────────────────────────────────────────┘
>                                          │  组合 & 交付
>                                          ▼
> ┌──────────────────────────────────────────────────────────────────────────────────┐
> │ 第三层： 插件包含的内容（原子能力与规则层）                                           │
> │ 📌 解决“AI 怎么做、何时做、如何对接外部系统”                                         │
> │                                                                                  │
> │   ┌───────────────────┐  ┌───────────────────┐  ┌────────────────────────────┐   │
> │   │   Skill 技能集    │  │ Hooks 生命周期钩子│  │ Slash Command 指令集          │   │
> │   │  (SOP/经验规约)   │  │ (安全/确定性拦截) │  │ (用户快捷交互入口)              │  │
> │   └───────────────────┘  └───────────────────┘  └────────────────────────────┘   │
> │   ┌──────────────────────────────────────────────────────────────────────────┐   │
> │   │                   MCP Server (模型上下文协议服务)                          │   │
> │   │                 (连接外部 API / 数据库 / 本地工具链)                        │   │
> │   └──────────────────────────────────────────────────────────────────────────┘   │
> └──────────────────────────────────────────────────────────────────────────────────┘
> ```

## `Marketplace` 插件市场 / 分发渠道

### 核心概述

- **定位**：**插件生态的**应用商店与索引中心**（如基于 Git 仓库的 `marketplace.json` 或中心化服务）。**

- **核心职责**：

  - **生态分发**：允许开发者通过一行命令（如 **`claude plugin add <name>`**）**检索并安装插件**
  - **生命周期管理**：版本升级、废弃提醒、依赖项自动解析
  - **权限与安全校验**：对市场上的插件进行**签名**或**安全审计**，防止恶意 Hook 或未授权的 MCP 注入

  例如：Claude Code 的官方插件集 https://claude.com/plugins

### 安装、使用

在 Claude Code 以及类似的 AI Agent 插件体系中，对于“插件市场（Marketplace）”，通常有两种情况：

#### 1. 默认内置（无需手动安装）

在绝大多数官方或成熟的生态体系里，**默认的 Marketplace 索引已经直接内置在工具本身中了**。

- **对于 Claude Code**：只要你安装并更新了最新版本的 CLI 工具，**系统默认**就指向了**官方的插件/MCP 索引（Registry）**。你**不需要额外执行“安装市场”**的步骤，**直接运行 `/plugin search` 或 `claude mcp add`** 就能直接检索和下载能力。

  > **Claude Code 官方插件市场工具**：**`claude-plugins-official`**，如果**在不同平台上下载，需先安装此工具**

![](media/Plugin-Marketplaces 插件市场.png)

#### 2. 额外添加第三方/私有市场（可选）

只有在以下**特定场景**下，才需要**显式**地去**“添加/配置”**一个新的 Marketplace 插件市场：

- **企业/团队内部私有市场**：

  ​	公司内部自己开发了一套包含私有 MCP 和团队 SOP（Skill）的插件库，需要通过**配置 `marketplace.json`** 的 **Git URL** 或**私有 NPM 源来引入**。

- **第三方社区扩展市场**：类似于 VS Code 之外第三方维护的扩展源，你需要通过一条命令将这个**源注册到你的本地配置中**：

  ```bash
  # 类似这样的源添加逻辑（取决于具体工具链实现）
  $/plugin marketplace  add https://github.com/your-org/ai-plugins-marketplace
  ```

##### `marketplace.json` 插件清单文件

核心描述：**`marketplace.json`** 是**插件市场（Marketplace）**的**核心清单文件（Manifest File）**。

核心本质：一个**静态索引注册表**，负责告诉 AI CLI/Agent 客户端：**这个市场里有哪些插件、它们在哪儿、包含什么能力以及版本如何**。

在类 Claude Code 的三层插件体系中，`marketplace.json` 扮演的就是应用商店的“商品目录”角色。

###### 标准结构范例

一个典型的 `marketplace.json` 文件通常组织如下：

```json
{
  "name": "internal-dev-marketplace",
  "displayName": "团队内部 AI 插件市场",
  "description": "专为全栈与 Devops 团队定制的能力扩展包",
  "version": "1.0.0",
  "owner": "dev-team-alpha",
  "plugins": [
    {
      "id": "github-workflow-plugin",
      "name": "GitHub 协同增强包",
      "version": "2.1.0",
      "description": "包含代码 Review 规约、PR 校验 Hooks 与 GitHub MCP 服务",
      "author": "Huang Kaijun",
      "source": {
        "type": "git",
        "url": "https://github.com/your-org/github-workflow-plugin.git",
        "ref": "v2.1.0"
      },
      "capabilities": [
        "skills",
        "hooks",
        "commands",
        "mcp"
      ]
    },
    {
      "id": "postgres-db-tools",
      "name": "PostgreSQL 联调插件",
      "version": "1.0.4",
      "description": "安全查询数据库结构与安全分析 slow query",
      "source": {
        "type": "npm",
        "package": "@your-scope/claude-plugin-postgres"
      },
      "capabilities": [
        "mcp"
      ]
    }
  ]
}
```

###### 核心字段说明与作用

| **字段类别** | **字段名**             | **类型** | **描述与作用**                                               |
| ------------ | ---------------------- | -------- | ------------------------------------------------------------ |
| **元数据**   | `name` / `displayName` | String   | 市场的全局唯一标识与显示名称                                 |
|              | `version`              | String   | 市场索引文件自身的语义化版本号                               |
| **插件列表** | `plugins`              | Array    | 当前市场托管的所有插件列表                                   |
| **插件定义** | `id`                   | String   | 插件在生态中的命名空间/唯一标识符                            |
|              | `version`              | String   | 插件的具体版本（用于 CLI 判断是否提示更新）                  |
|              | `source`               | Object   | **关键字段**：指定插件的下载来源（支持 `git`、`npm` 或 `http` 压缩包） |
|              | `capabilities`         | Array    | 声明该插件包含的第三层原子能力类型 (`skills`, `hooks`, `commands`, `mcp`) |

###### 工作原理与运行流程

当你在客户端执行插件市场相关操作时，`marketplace.json` 的运作逻辑如下：

```css
┌────────────────────────┐
│  客户端 (Claude CLI)   │
└───────────┬────────────┘
            │ 1. 请求加载源： Fetch marketplace.json
            ▼
┌────────────────────────┐
│  Marketplace 宿主      │ (GitHub / CDN / 私有 API)
└───────────┬────────────┘
            │ 2. 返回插件清单 & 下载地址
            ▼
┌────────────────────────┐
│  解析 source.url       │ 
└───────────┬────────────┘
            │ 3. git clone / npm install 部署至本地 ~/.claude/plugins/
            ▼
┌────────────────────────┐
│  第二层：Plugin 激活    │ (读取 plugin.json 挂载命令/MCP/Hook)
└────────────────────────┘
```

##### 如何搭建一个私有/团队插件市场？

如果想为团队搭建一套独立的插件市场，只需 **3 步**：

1. **新建一个 Git 仓库**：专门用来存放市场定义（例如命名为 `ai-plugins-marketplace`）

2. **编写 `marketplace.json`**：在根目录下创建该文件，按上述格式填入团队编写好的各个插件仓库 Git 地址

3. **在客户端配置/添加该市场源**： 在 CLI 配置文件中（如 `~/.claude.json` 或添加环境变量）添加市场源 URL：

   ```json
   {
     "pluginMarketplaces": [
       "https://github.com/your-org/ai-plugins-marketplace/raw/main/marketplace.json"
     ]
   }
   ```

配置完成后，团队成员**在 CLI 中运行 `/plugin search`** 即可**直接检索并一键安装 `marketplace.json` 中定义的所有内部能力**。

## `Plugin` 插件/打包单元

### 核心概述

- **定位**：可**独立安装**的**功能包**，是能力的**组织者与打理者**

- **特点**：一个 Plugin 可以**封装多种能力，以统一格式打包分发**

- **核心职责**：

  - **业务聚合**：将应对特定场景的组件打成一个包

    > 例如：一个 `GitHub-Copilot-Plugin` 内部同时包含对 PR 进行 Review 的 **Skill**、防止提交敏感信息的 **Hooks**、触发工作流的 **Slash Command**，以及操作 GitHub API 的 **MCP Server**。

  - **资源隔离**：通过 **Prefix/Namespace（前缀/命名空间）** 避免**不同插件间 Slash Command** 或 **Skill** 的**名称冲突**。

  - **激活与感知**：根据**当前项目文件结构**（如检测到 `package.json` 或 `Cargo.toml`）**动态激活**或**关闭插件**。

### Plugin 插件内部组成

![](media/Plugin-内部组成.png)

| 组成部分                             | 作用                                                         | 典型场景                                                     |
| ------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Skill（技能集）**                  | **插件提供的核心业务能力，即"能做什么"**                     | 文件解析、数据分析、图像生成、代码审查等                     |
| **Hooks（生命周期钩子）**            | **插件在关键节点（`PreToolUse` 工具调用前、`PostToolUse` 工具调用后...）介入系统行为的机制** | 初始化时加载配置、消息发送前拦截处理、会话结束时清理资源等   |
| **Slash Command（指令集）**          | 用户主动触发的**快捷命令入口**                               | `/summarize` 总结文档、`/draw` 生成图片、`/search` 联网搜索等 |
| **MCP Server（模型上下文协议服务）** | 与**外部系统/工具对接**的**标准化协议接口**                  | 连接数据库、调用API、操作本地文件、访问企业知识库等          |

> 一个例子串起来：
>
> 假设有一个 **"PDF智能助手"** 插件：
>
> - **Marketplace**：用户在插件市场搜索"PDF"，找到并安装该插件
> - **Plugin**：安装后获得一个完整的"PDF智能助手"功能包
> - **Skill**：解析PDF内容、提取表格、生成摘要
> - **Slash Command**：用户输入 `/pdf summarize` 触发摘要生成
> - **Hooks**：在对话开始时自动检测用户是否上传了PDF，提前加载解析
> - **MCP Server**：通过 MCP 协议连接本地文件系统或云存储，读取PDF文件

#### 为什么需要 Plugins？

与其他组件的关系，可以用 **电脑配件** 来做类比：

- **MCP** = **显示器/打印机**（提供硬件级的数据连接能力）

- **Skill** = **专业软件的使用手册**（告诉 Agent 怎么干活才专业）

- **Hook** = **安全断路器/电熔丝**（发现违规立刻强制切断并反馈）

- **Plugin** = **一整套专业工作站电脑**。

  把“显示器 + 手册 + 熔断器”**打包封箱**，团队里的**所有人下载就能直接使用**，**无需每个人**去**分别配置 MCP、编写 Hook 和撰写 Skill**

#### 什么时候该写 Plugin？

![](media/Plugin-编写Plugin的核心原则与前提.png)

- **核心要点：Skill 能解决的问题就不要使用 Plugin**，仅当**符合以上 5 种情况**才**需要用到 Plugin**

#### 举例（数据库助手插件包）

假设团队开发了一个专用于**数据库开发与维护的插件包 `db-copilot-plugin`（数据库助手插件包）**。

其文件目录结构如下：

```css
db-copilot-plugin/
├── manifest.json                 # 1. 插件清单（统一注册与管理入口）
├── mcp.json                      # 2. MCP 配置（提供数据库查询能力）
├── commands/                      # 3. 自定义 Command 指令（斜杠命令，注册成 plugin:command）
├── hooks/
│   └── post-migration-write.json # 4. Lifecycle Hook（修改迁移文件后自动 Dry-Run）
└── skills/
    └── schema-design-sop.md      # 5. Skill（表结构设计与索引优化规范）
```

##### 文件说明

###### 1. `manifest.json` 插件内部清单

核心作用：用来描述插件信息，并将内部组件绑定在一起。

```json
{
  "name": "db-copilot-plugin",
  "version": "1.0.0",
  "description": "提供数据库连通、 Migration 校验与 Schema 设计规范的全套套件",
  "mcp_servers": ["./mcp.json"],
  "hooks": ["./hooks/post-migration-write.json"],
  "skills": ["./skills/schema-design-sop.md"]
}
```

###### 2. `mcp.json` MCP 服务配置

​	**MCP（Model Context Protocol，模型上下文协议）**是 **Agent 接入插件生态的标准通信协议**，可用于**接入第三方外部工具服务并在当前 Agent 中使用（前提是第三方外部服务也提供了 MCP 服务）**。

​	开发者可以通过 **`studio`、SSE 方式**开启**本地/远程 MCP 服务**，并将其**直接挂载到 Claude Code 中**。

- 配置示例（加入 GitHub 与 PostgreSQL 插件）：

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxx"
      }
    },
    "postgres": {
      "command": "npx",
      "args": [
        "-y", 
        "@modelcontextprotocol/server-postgres", 
        "postgresql://user:password@localhost:5432/my_db"
      ]
    }
  }
}
```

##### 内部组件解构

| **组件类型** | **文件/配置**               | **实际在插件里干了什么**                                     |
| ------------ | --------------------------- | ------------------------------------------------------------ |
| **MCP**      | `mcp.json`                  | 挂载 PostgreSQL MCP Server，赋予 Agent 直接读取数据库 Schema、查看表结构和测试 SQL 调优的能力。 |
| **Hook**     | `post-migration-write.json` | 监听 `prisma/migrations/**` 的写操作。一旦 Agent 修改了数据库迁移文件，**强制触发静默运行 `npx prisma migrate dev --dry-run`**，产生报错直接强行回传给 Agent。 |
| **Skill**    | `schema-design-sop.md`      | 当用户说“设计一张用户表”时触发，注入团队的数据库设计规范（例如：必须包含 `created_at/updated_at`、主键必须使用 UUID/Snowflake、禁止在大文本字段加普通索引等）。 |

##### 实际安装与协同工作流程

1. **团队一键安装**：

   开发者**只需在 `.claude/settings.json` 项目配置中引入该插件**：

   ```json
   // .claude/settings.json
   {
     "plugins": [
       "@company-internal/db-copilot-plugin"
     ]
   }
   ```

   **安装后，插件包含的能力“装上即生效”**。

2. **Agent 实际执行任务时的“多组件联动”**

   **场景**：发送指令 “帮我在数据库里加一张 `orders` 订单表，并生成 Migration 文件。”

   1. **触发 Skill（领域 SOP 强化）**

      Agent 的**意图识别模块**识别到 “设计数据库表”，**自动调取** `db-copilot-plugin/` 插件中的 **`schema-design-sop.md` Skill 配置文件**，**按照团队规范设计字段**（自动加上了 UUID 主键和索引）

   2. **使用 MCP（交互与验证）**

      Agent 通过 `db-copilot-plugin/` 插件提供的 `mcp.json`（PostgreSQL MCP），查询线上的现有表结构，确保新表外键与 `user` 表保持一致。

   3. **触发 Hook（确定性物理防御）**

      Agent 生成并写入 `prisma/migrations/20260808_create_orders/migration.sql` 数据库脚本迁移文件。

      - **Hook 被触发**：后台自动静默跑 Dry-Run 校验
      - **如果语法有误**：Hook **截获数据库报错并倒灌给 Agent**，Agent **自动修正后再重新保存**

### 插件安装、下载

Claude Code 围绕其**插件体系（Plugins）、MCP 服务（Model Context Protocol）、自定义指令（Commands）**以及**工作区配置**，提供了一套简洁的 CLI 操作命令与会话内指令。

> Claude Code 的官方插件集： https://claude.com/plugins

在 Claude Code 中，安装插件有 2 种方式：

- **`claude plugin` 命令（启动前）**
- **`/plugin` 指令（启动后、运行时）**

#### `claude plugin` & `/plugin` 命令

在终端交互界面（CLI Session）中，可以直接使用 **`claude plugin`、 `/plugin` 相关的命令**进行插件的**浏览、安装与卸载**：

| **会话命令**                        | **说明与作用**                               | **典型示例**                     |
| ----------------------------------- | -------------------------------------------- | -------------------------------- |
| **`/plugin list`**                  | 列出当前**已安装、已启用**的所有插件         | `/plugin list`                   |
| **`/plugin search [关键词]`**       | 在**已配置的 Marketplace 中搜索插件**        | `/plugin search github`          |
| **`/plugin install <插件名/路径>`** | **安装指定的插件**（支持市场名称或本地路径） | `/plugin install github-tools`   |
| **`/plugin uninstall <插件名>`**    | **卸载**指定的插件                           | `/plugin uninstall github-tools` |
| **`/plugin update <插件名>`**       | **更新**指定插件或所有插件**至最新版本**     | `/plugin update --all`           |

> 注意：**`claude plugin` 与 `/plugin` 两者作用一致**。

##### 示例

- `/plugin` 命令：

  ```bash
  /plugin list
    ⎿  Installed plugins:
         • claude-hud@claude-hud (v0.7.0, user) √ enabled
  ```

- `claude plugin` 命令：

  ```bash
  $claude plugin list
  Installed plugins:
  
    ❯ claude-hud@claude-hud
      Version: 0.7.0
      Scope: user
      Status: ✔ enabled
  ```

##### `/plugin` 命令（CLI 面板操作）

Claude Code CLI 中**直接输入 `/plugin` 命令会进入一个面板**，涵盖了：

- **`Discover` 可安装的插件**（来自**已配置**的 **Marketplaces 插件市场**）
- **`Installed` 已安装的插件操作**：
  - 禁用插件
  - 更新插件
  - 卸载
  - ...
- **`Marketplaces` 已配置的插件市场**
- **`Errors` 报错的插件**

![](media/Plugin-CLI 面板.png)

#### 本地安装的位置

Plugin 插件会在本地用户的 `C:\Users\xxx\.claude\plugins\cache\<插件市场>\` 目录下安装好：

![](media/Plugin插件的安装位置.png)

![](media/Plugin-CLI 面板-已安装插件.png)

# 好用的插件收集

## Superpowers 插件

> GitHub 文档：https://github.com/obra/superpowers

Superpowers 是 AI 插件生态中的一类**社区增强插件 / Skill 集合**。它的**思路**非常值得借鉴学习：**把成熟工作流封装成可复用能力，让 AI 不只是会写代码，还会按固定方法做事。**

### 什么是 Superpowers？

**Superpowers** 本质是一套**软件开发工作方法论集合**，用于**指导 Agent 编程代理行为**，通常会**封装成多个可复用 Skill**。安装后 **AI 可以在合适的任务中调用这些方法论**。

- 它基于**一系列可组合的 Skill 技能**以及**一些初始指导原则**来构建，确保你的 Agent 代理能够正确使用这些技能。

**安装前后对比：**

| 没装 Superpowers                      | 装了 Superpowers                                             |
| :------------------------------------ | :----------------------------------------------------------- |
| 你：“加个批量导出功能”                | 你：“加个批量导出功能”                                       |
| AI：“好的，我来实现...”（直接写代码） | AI：“在开始前我需要确认：1.导出格式？2.数据量多大？3.需要异步吗？”→给出 2-3 个方案，确认后再动手 |

### 核心思路（运作方式）

```css
					   ┌──────────────────────────────────────────┐
                       │   阶段一：需求分析 / 头脑风暴 / 计划制定     │
                       └────────────────────┬─────────────────────┘
                                            │ 人工审批 / 纠偏 (Human-in-the-Loop)
                                            ▼
                       ┌──────────────────────────────────────────┐
                       │      阶段二：按步骤执行 / 边写边测试 (TDD)  │
                       └────────────────────┬─────────────────────┘
                                            │ 步骤完成 & 单测全部通过
                                            ▼
                       ┌──────────────────────────────────────────┐
                       │      阶段三：代码审查 / 完成前验证 (Review) │
                       └──────────────────────────────────────────┘
```

> [!IMPORTANT]
>
> 核心灵魂：**绝不让 AI 在模糊的需求下直接敲代码，用“思考-拆解-测试-审查”的工程闭环，把不确定性的 LLM 变成确定性的软件工程师。（严密的 AI 工程范式）**

![](media/superpowers 插件的核心实现思路（AI 工程范式）.jpg)

#### 1. 需求分析、头脑风暴、制定计划

1. 当**用户输入一个任务**时，一旦 Agent 的**意图识别**模块**识别**到你**正在构建一些东西**，它**不会立即开始编写代码**

2. **需求分析、设计规格**：**暂停**并**进入头脑风暴模式**，询问你真正想要做什么，**制定整体**的**设计规格（先想清楚再动手）**

   > **暂停（Pause & Brainstorm）**：
   >
   > 强行打断 AI 的“写代码冲动”。**先询问背景、约束条件、技术选型**，逼出**真正的业务需求**（Specification）。

3. **任务拆解原子化**：接着会**按整体设计规格**将一个**任务**进行**拆解成一个个可执行**的**原子化实施步骤（3-5 分钟的子任务）**

   > **原子化拆解（Atomization）**：把大任务切碎成一个个**可独立实施、可独立验证**的微型子任务（Sub-tasks）。

4. **多轮对话推敲、验证是否可行：**

   > [!IMPORTANT]
   >
   > **多轮推敲与确认（Human-in-the-Loop）**：在方案细节上不断与人工“踢皮球（Ping-pong）”，直到计划无懈可击，经由人类最终批准（Approve）后才放行。
   >
   > Agent 会采用 **“苏格拉底式提问”**：
   >
   > ​	**通过多轮对话，一次提出一个问题、待用户把模糊需求澄清成明确规格、AI 提炼规格，产出最终的设计文档即停，用户批准前不写一行代码**。

5. **计划总结**：最后，Agent 会**根据所有轮次的对话细节总结**出一个**实施计划**的初步设计**（类似于 `/plan`）**

6. **人工确认**：**AI 制定好实施计划**后，会**交由人工审批、修订、纠偏**（对实施计划作出调整、纠偏）

   > **Agentic Loop 自主循环**：**先思考、分析需求 → 任务拆解原子化 → 反复讨论子任务细节、推敲 → 制定实施计划**
   >
   > **Human-in-the-Loop 人在回路循环**：**不断与人工介入对话，选择原子化任务的细节实施方案，最后审批确定**

#### 2. 按步骤执行计划、边写边测试（TDD）

1. **执行计划**：

   一旦用户**下达 “开始” 指令批准了实施计划**后，Agent 会**开启**一个由 **Subagent 子代理主导**的**开发流程执行任务实施计划**

   > **Subagent 隔离上下文**：
   >
   > 避免**单一对话累积过多无用历史**，让 **Subagent 子代理带着干净的上下文专心处理单一原子任务**

2. **按实施计划逐步实施、验证**：Agent 会**根据**之前**拟定好**的**实施计划方案**，**按步骤逐步实施、每一步骤都会验证一次**

3. **测试驱动开发（TDD）**：

   > Agent 严格按照 **TDD 规范**：**先写会失败的测试用例 → 测试失败 → 编写最小实现代码让其通过 → 重构**
   >
   > **严格 TDD 闭环**：
   > $$
   > \text{写红测试 (Fail)} \longrightarrow \text{写最小实现代码} \longrightarrow \text{测绿 (Pass)} \longrightarrow \text{重构 (Refactor)}
   > $$
   > *未先编写/执行测试用例，AI 不得直接提交业务逻辑。*
   >
   > **四阶段 Debug 法**：遇到报错时，禁止 AI 瞎猜乱改（Trial and Error），强制遵循四步法：
   >
   > 1. **定位（Locate）**：准确找到产生错误的断言或日志行；
   > 2. **分析（Analyze）**：对比预期行为与实际输出；
   > 3. **假设（Hypothesize）**：提出导致根因的假设；
   > 4. **修复与验证（Fix & Verify）**：应用针对性修补并重新跑测。

4. **系统化调试 Debug**：

   > 当**AI 编写测试代码遇到 Bug** 时，会按照**四阶段调试法：复现 Bug → 定位原因 → 分析 → 形成假设 → 修复并验证** 

#### 3. 代码审查、完成前验证、收尾合并

1. **代码审查**：当**所有原子化任务都按实施计划编写完成、测试通过、无 Bug** 时，就会派遣**审查 Subagent 子代理检查代码质量**

   > **审查 Subagent（Reviewer）**：当所有子任务都敲定后，由一个**不参与编写代码的旁观者 Agent** 站在全局视角审视代码库，检查命名规范、安全性、是否有遗留的死代码或逻辑漏洞。

2. **完成前验证**：在**代码质量审查完成后，任务结束前**，Agent 会**整体跑一次功能验证**，**确保**编写的**整个任务**最终是**可行**的

   > **End-to-End 全局验证**：在最终交付给人类之前，完整跑一遍整套系统的集成测试/端到端流程，**确保所有微小的原子任务组合在一起后依然完美协同。**

3. **收尾环节**：Agent 会**合并**所有**已实现测试通过的代码、提 PR、保留核心代码、丢弃不必要的代码**

#### 对应的核心 Skill

说白了，Superpowers 插件就是通过一系列 Skill 技能 — 每个 Skill 负责核心思路中不同的实现步骤：

> 核心要点：**在不同的阶段触发不同的 Skill 技能。**

| Skill                            | 功能                              | 触发时机            |
| :------------------------------- | :-------------------------------- | :------------------ |
| **头脑风暴 (`brainstorming`)**   | 需求分析→设计规格，先想清楚再动手 | 新需求/新功能开始时 |
| **编写计划 (`writing-plans`)**   | 把规格拆成可执行的实施步骤        | 确认设计后          |
| **执行计划 (`executing-plans`)** | 按计划逐步实施，每步验证          | 开发过程中          |
| **测试驱动开发 (`TDD`)**         | 严格 TDD：先写测试，再写代码      | 开发核心逻辑时      |
| **系统化调试 (`debugging`)**     | 四阶段调试法：定位→分析→假设→修复 | 遇到 Bug 时         |
| **代码审查 (`code-review`)**     | 派遣审查 agent 检查代码质量       | 功能完成后          |
| **完成前验证 (`verification`)**  | 声称完成前必须跑验证              | 任务结束前          |

### 为什么这套思路如此高效？

| **常见 AI 编程痛点**                | **Superpowers 的解决策略**                                  |
| ----------------------------------- | ----------------------------------------------------------- |
| **上下文越聊越乱（Context Drift）** | 任务原子化拆解，每个步骤使用独立的 Subagent 干净上下文      |
| **越写越乱、改了这里坏了那里**      | 强制 TDD，用自动化测试网络兜底逻辑严密性                    |
| **AI 产生幻觉、凭空瞎改代码**       | 人在回路（Human-in-the-Loop）审批设计计划 + 四阶段 Debug 法 |
| **缺少整体设计，走一步看一步**      | 强行拦截在“阶段一”，先产出 Spec 和 Plan，确认后再开工       |

### 安装方式

#### 1. `/plugin` 插件市场

##### 从 Claude Code 官方插件市场

```bash
/plugin install superpowers@claude-plugins-official
```

> 先去 `claude-plugins-official` Claude Code 官方插件市场中查找 `superpowers` ，若 `claude-plugins-official` 没安装，会先安装。

- 安装位置：**`C:\Users\xxx\.claude\plugins\cache\claude-plugins-official`**

##### Superpowers 自己的插件市场

**[superpowers](https://github.com/obra/superpowers)** 插件的开发者发布了自己的插件市场，里面聚合了关于 `superpowers` 插件的各种 Skill。

- **安装 `superpowers-marketplace` 插件市场**：

  ```bash
  /plugin marketplace add obra/superpowers-marketplace
  ```

- **下载 `superpowers` 插件**：

  ```bash
  /plugin install superpowers@superpowers-marketplace
  ```

#### 2. `npx` 一键安装（推荐）

```bash
# 进入你的项目目录（重要！不要在主目录 ~ 下运行）
cd /your/project

# 英文版（原版）
npx superpowers

# 中文增强版（推荐国内用户，包含 6 个中国特色 Skill）
npx superpowers-zh
```

安装后会在项目下**生成 `.claude/skills/` 目录**，包含所有 Skill 文件。

##### 本地项目级目录结构

```css
项目根目录/
├── .agents/
└──    ├──  skills/      ← superpowers 的核心 Skill
       └──  rules.md      ← superpowers 的工作规范与各项 SKill 技能说明
```

- **初学者**：建议先不装，熟悉 Claude Code 基本操作后再考虑
- **日常开发**：强烈推荐安装，能显著提升代码质量和开发流程规范性
- **团队项目**：强烈推荐安装，统一团队的 AI 工作方法论

> *Superpowers Skills 目录结构 —— 全局Skills对所有项目生效，项目级Skills仅对当前项目生效*

#### 3. `git` 手动安装（备选）

```bash
# 克隆仓库
git clone https://github.com/jnMetaCode/superpowers-zh.git

# 复制 skills 到项目
cp -r superpowers-zh/skills /your/project/.claude/skills
```

> **注意**：手动安装只复制了 Skills 文件，不会配置自动触发钩子。推荐使用 npx 方式一键安装。

