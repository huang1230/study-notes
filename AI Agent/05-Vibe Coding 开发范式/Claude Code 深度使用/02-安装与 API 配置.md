# 安装与 API 配置

## 安装

> [!NOTE]
>
> **前提条件：**
>
> Claude Code 官方提供原生安装器和 npm 等安装方式。本教程已经在第零部分安装 Node.js，因此优先使用 npm 安装方式，和后续前端项目开发环境保持一致；如果你不想通过 npm 管理 Claude Code，也可以使用官方原生安装器。

### **方式一：npm 安装**

```sh
npm install -g @anthropic-ai/claude-code
```

> **Windows 提醒**：Claude Code 对 Windows 的支持方式会随版本变化。若官方文档提示通过 WSL 使用，请在 WSL 的 Linux 终端里执行安装和环境变量配置；如果你的当前版本支持原生 Windows，再按官方 Windows 说明操作。

### **方式二：原生安装器（可选）**

官方也提供原生安装器，用于不想通过 npm 管理 Claude Code 的用户。安装命令和支持系统可能变化，使用前请以 Claude Code 官方 setup 文档为准。

```sh
# macOS / Linux / WSL 示例
curl -fsSL https://claude.ai/install.sh | bash
```

**验证安装：**

```sh
$ claude --version
```

预期输出：

```sh
claude-code v1.x.x
```

> **验证**：如果能看到版本号，说明安装成功！

**安装常见问题排查：**

| 问题                                | 原因                         | 解决方案                                                     |
| :---------------------------------- | :--------------------------- | :----------------------------------------------------------- |
| `curl` 下载失败                     | 网络访问官方安装地址失败     | 检查网络，或改用 npm 安装方式                                |
| `npm: command not found`            | Node.js 未安装或 PATH 未生效 | 回到 0.2.1 安装 Node.js                                      |
| `EACCES: permission denied` (macOS) | npm 全局安装权限不足         | 修复 npm 全局目录权限，或改用官方原生安装器                  |
| 下载超时 / 网络错误                 | npm 默认源在国外，速度慢     | npm 方式可设置国内镜像：`npm config set registry https://registry.npmmirror.com` |
| Windows PowerShell 执行策略限制     | 系统安全策略阻止脚本运行     | 以管理员身份打开 PowerShell，执行 `Set-ExecutionPolicy RemoteSigned`，然后重新安装 |
| `ERR! code EBADENGINE`              | Node.js 版本太低             | 升级 Node.js 到 v18+                                         |

> 提示： **国内用户** 如果官方安装器网络不稳定，可以临时使用 npm 方式，并先配置 npm 镜像：
>
> ```sh
> npm config set registry https://registry.npmmirror.com
> npm install -g @anthropic-ai/claude-code
> ```

## API 配置

安装好 Claude Code 后，需要**配置 API 密钥**或**登录方式**才能使用。主要有三类配置方案，可以根据情况选择。

### 核心配置参数速查表

| 参数（环境变量）                 | 作用                                                         | 何时使用                 |
| :------------------------------- | :----------------------------------------------------------- | :----------------------- |
| `ANTHROPIC_API_KEY`              | Anthropic 官方 API Key                                       | 直接使用官方服务时       |
| `ANTHROPIC_AUTH_TOKEN`           | 第三方平台的 API Key                                         | 使用中转/第三方模型时    |
| `ANTHROPIC_BASE_URL`             | API 端点地址（覆盖默认地址）                                 | 使用中转/第三方服务时    |
| `ANTHROPIC_MODEL`                | 默认使用的模型名称或别名                                     | 持久指定默认模型         |
| `ANTHROPIC_DEFAULT_FABLE_MODEL`  | **`fable`（最强）**槽位映射的具体模型                        | 自定义四级槽位映射       |
| `ANTHROPIC_DEFAULT_OPUS_MODEL`   | **opus （旗舰）**槽位映射的具体模型<br />使用 `/models` 指令切换 | 自定义四级槽位映射       |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | **sonnet （中等）**槽位映射的具体模型                        | 自定义四级槽位映射       |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL`  | **haiku （轻量级）**槽位映射的具体模型                       | 自定义四级槽位映射       |
| `API_TIMEOUT_MS`                 | API 请求超时时间（毫秒）                                     | 网络慢或模型推理耗时长时 |

> 提示： **参数关系说明**：`ANTHROPIC_API_KEY` 用于官方直连，`ANTHROPIC_AUTH_TOKEN` 用于第三方服务。两者不要同时设置，否则会冲突。`ANTHROPIC_BASE_URL` 只在使用非官方端点时需要设置。

### 三种配置方式对比

| 配置方式                     | 持久性         | 作用范围       | 推荐场景                    |
| :--------------------------- | :------------- | :------------- | :-------------------------- |
| **临时环境变量**             | 关闭终端即失效 | 当前终端窗口   | 快速测试、临时切换          |
| **永久环境变量**             | 永久生效       | 所有终端和项目 | 日常一台电脑固定使用        |
| **配置文件 `settings.json`** | 永久生效       | 全局或特定项目 | 多项目/多模型切换、团队共享 |

配置文件路径说明：

- **全局**：`~/.claude/settings.json`（Windows：`C:\Users\<用户名>\.claude\settings.json`）
- **项目级（团队共享）**：`项目根目录/.claude/settings.json`（可提交 Git）
- **项目级（个人私有）**：`项目根目录/.claude/settings.local.json`（加入 .gitignore）

```mermaid
graph TB
   subgraph Priority["配置优先级（从高到低）"]
      direction TB

      subgraph L1["① 启动参数（最高优先级）"]
         P1["claude --model opus"]
      end

      subgraph L2["② 环境变量"]
         P2["ANTHROPIC_MODEL<br/>ANTHROPIC_AUTH_TOKEN<br/>ANTHROPIC_BASE_URL"]
      end

      subgraph L3["③ 配置文件（从高到低）"]
         P3A["项目/.claude/settings.local.json<br/>（个人私有，不提交Git）"]
         P3B["项目/.claude/settings.json<br/>（团队共享，提交Git）"]
         P3C["~/.claude/settings.json<br/>（全局生效）"]
         P3A --> P3B --> P3C
      end

      L1 --> L2 --> L3
   end

   subgraph Methods["三种配置方式"]
      direction LR
      M1[" 临时环境变量<br/>关窗口即失效<br/>适合：快速测试"]
      M2[" 永久环境变量<br/>所有终端生效<br/>适合：固定使用"]
      M3[" settings.json<br/>项目级隔离<br/>适合：多项目切换"]
   end
```

```css
方案选择指南：

你能直接访问 Anthropic 网站吗？
├── 能 → 方案一：使用 Anthropic 官方 API（推荐）
└── 不能 → 你在国内吗？
   ├── 想用原版 Claude 模型 → 方案二：使用第三方API中转服务 国内首选
   ├── 想用其他模型（DeepSeek/千问/GLM等） → 方案三：接入其他模型
   └── 想要包月套餐、省心不操心 → 在方案三中选择厂商 Coding Plan
```

### 一：使用 Anthropic 官方 API

这是最直接的配置方式，适合能稳定访问 Anthropic 服务、具备合规支付方式的用户。国内用户可能会遇到注册、支付、访问稳定性等问题，建议按自己的网络和合规条件谨慎选择。

**注册步骤（可直接访问国际网络的用户）：**

1. 访问 https://console.anthropic.com/
2. 点击 "Sign up" 注册账号
3. 使用邮箱注册并完成验证
4. 登录后，进入 API Keys 页面
5. 点击 "Create Key" 创建一个新的 API Key
6. 为这个 Key 起个名字（如 "claude-code"）
7. **立即复制并保存** —— API Key 只会显示一次！

> **避坑**：API Key 就像你的银行卡密码，**绝对不要**分享给别人，也**不要**把它写在代码文件里提交到 GitHub。一旦泄露，别人可以用你的额度调用API，产生费用。

**计费说明：**

Anthropic API 采用**按量计费**模式（用多少付多少）：

| 模型              | 输入费用        | 输出费用        | 说明               |
| :---------------- | :-------------- | :-------------- | :----------------- |
| Claude Haiku 4.5  | $1 / 百万Token  | $5 / 百万Token  | 轻量、快速、低成本 |
| Claude Sonnet 4.6 | $3 / 百万Token  | $15 / 百万Token | 日常开发主力       |
| Claude Opus 4.7   | $5 / 百万Token  | $25 / 百万Token | 复杂规划与深度推理 |
| Claude Fable 5    | $10 / 百万Token | $50 / 百万Token | 处理最复杂任务     |

> **提示**：一个 Token 大约等于 4 个英文字符或 1-2 个中文字符。一次普通的编程对话大约消耗 1000-5000 个 Token，具体费用取决于输入/输出比例和所选模型。新用户是否有免费额度，以 Anthropic 当前页面为准。

（价格信息按 Anthropic 官方价格页在 2026-05-18 核对，请以官网最新价格为准）

#### **Step 1：设置环境变量**

你需要将 API Key 设置为系统环境变量，这样 Claude Code 启动时就能自动读取。

- **Windows 用户（PowerShell）：**

  ```css
  # 方法一：临时设置（仅当前终端窗口有效，关闭后失效）
  $env:ANTHROPIC_API_KEY = "sk-ant-api03-你的实际API-Key"
  
  # 方法二：永久设置（推荐，一次设置永久生效）
  [System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-ant-api03-你的实际API-Key", "User")
  ```

  > **注意**：永久设置后需要**重新打开终端**才能生效。

- **macOS / Linux 用户：**

  ```markdown
  # 编辑 shell 配置文件（根据你使用的 shell 选择）
  # 如果用 zsh（macOS 默认）：
  echo 'export ANTHROPIC_API_KEY="sk-ant-api03-你的实际API-Key"' >> ~/.zshrc
  
  # 如果用 bash：
  echo 'export ANTHROPIC_API_KEY="sk-ant-api03-你的实际API-Key"' >> ~/.bashrc
  
  # 使配置立即生效
  source ~/.zshrc  # 或 source ~/.bashrc
  ```

#### **Step 2：首次启动 Claude Code**

```css
# 进入你的项目目录
cd D:\ai-coding-projects  # Windows
cd ~/ai-coding-projects   # macOS

# 启动 Claude Code
claude
```

预期输出：

```css
╭──────────────────────────────────────────╮
│                                │
│   Welcome to Claude Code!            │
│                                │
│   /help for available commands         │
│                                │
╰──────────────────────────────────────────╯

>
```

你会看到一个交互式界面，光标等待你输入。试试输入你的第一条消息：

```
> 你好，请介绍一下你自己
```

> **验证**：如果 Claude Code 正常回复了你的消息，恭喜，API配置成功！

**常见错误排查：**

| 错误信息                                | 原因                        | 解决方案                                         |
| :-------------------------------------- | :-------------------------- | :----------------------------------------------- |
| `Invalid API Key` 或 `401 Unauthorized` | API Key 不正确              | 检查 Key 是否复制完整，注意开头的 `sk-ant-` 前缀 |
| `Connection refused` 或网络超时         | 无法连接到 Anthropic 服务器 | 检查网络连接，国内用户请使用方案二               |
| `ANTHROPIC_API_KEY is not set`          | 环境变量未设置              | 重新执行设置命令，并确保重启了终端               |
| `Rate limit exceeded`                   | 请求频率超过限制            | 等待一分钟后重试                                 |

### 二：使用第三方API中转服务

如果你在国内无法直接访问 Anthropic 的服务，这个方案是你的最佳选择。

**注意：**很多个人搭建的中转平台，溢价严重，甚至有作假的情况，请仔细甄别。而且避免封号的情况也无法保证，这里不做推荐。

#### **主流中转服务对比**

| 服务商     | 价格倍率 | 支持模型                  | 注册门槛 | 特点                 |
| :--------- | :------- | :------------------------ | :------- | :------------------- |
| OpenRouter | 1.0-1.1x | Claude全系列 + GPT + 开源 | 低       | 模型最全，国际化     |
| API2D      | 1.2-1.5x | Claude + GPT              | 低       | 中文界面，支持支付宝 |
| OhMyGPT    | 1.1-1.3x | Claude + GPT + 多种       | 低       | 价格较优             |
| CloseAI    | 1.2-1.5x | Claude + GPT              | 低       | 国内老牌服务         |

（价格倍率会随市场波动，请以各服务商官网最新价格为准）

> **提示**：所谓"价格倍率"，是指相比 Anthropic 官方价格的加价比例。例如官方 $3/百万Token，1.2x 倍率就是 $3.6/百万Token。中转服务需要维护服务器和线路，所以会有一定加价，这是正常的。

#### **以 OpenRouter 为例的注册流程**

1. 访问 https://openrouter.ai/
2. 点击 "Sign in" 注册账号（支持 Google 账号登录）
3. 登录后，进入 "Keys" 页面
4. 点击 "Create Key" 创建 API Key
5. 复制并保存你的 API Key（以 `sk-or-` 开头）
6. 在 "Credits" 页面充值（支持信用卡）

**需要记录的关键信息：**

```css
API Base URL: https://openrouter.ai/api/v1
API Key: sk-or-v1-xxxxxxxxxxxxx（你的实际Key）
```

> **注意**：不同的中转服务有不同的 API Base URL 格式。注册后请仔细查看服务商提供的文档，找到他们的 Base URL 和支持的模型列表。

**原理回顾：**

```css
你的 Claude Code ──请求──→ 中转服务器（国内可达）──转发──→ Anthropic API
      ↑                                         │
      └──────────────── 返回 AI 回复 ←───────────────────────┘
```

中转服务本质上就是一个"代理"，帮你把请求转发给 Anthropic，再把结果返回。你在 Claude Code 中需要做的就是把"目的地地址"从 Anthropic 官方改成中转服务。

##### **Step 1：获取中转服务的信息**

**以 OpenRouter 为例：**

```ini
API Base URL: https://openrouter.ai/api/v1
API Key: sk-or-v1-你的OpenRouter-Key
```

##### **Step 2：设置环境变量**

Claude Code 通过 `ANTHROPIC_BASE_URL` 环境变量来指定API地址。

- **Windows 用户（PowerShell）：**

  ```sh
  # 临时设置（当前窗口有效）
  $env:ANTHROPIC_BASE_URL = "https://openrouter.ai/api/v1"
  $env:ANTHROPIC_API_KEY = "sk-or-v1-你的中转服务Key"
  
  # 永久设置（推荐）
  [System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://openrouter.ai/api/v1", "User")
  [System.Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", "sk-or-v1-你的中转服务Key", "User")
  ```

- **macOS / Linux 用户：**

  ```bash
  # 编辑 shell 配置文件
  $ vim ~/.zshrc  # 或你喜欢的编辑器
  
  # 在文件末尾添加以下两行：
  export ANTHROPIC_BASE_URL="https://openrouter.ai/api/v1"
  export ANTHROPIC_API_KEY="sk-or-v1-你的中转服务Key"
  
  # 保存后使配置生效
  $ source ~/.zshrc
  ```

##### **Step 3：验证配置**

```bash
# 重新打开终端（重要！）
# 启动 Claude Code
$ claude
```

输入测试消息：

```
> 你好，请告诉我今天是星期几
```

如果收到正常回复，说明中转配置成功。

> **验证**：Claude Code 正常回复即表示中转服务配置成功。

#### **不同中转服务的配置参考**

| 中转服务   | ANTHROPIC_BASE_URL             | Key 前缀       |
| :--------- | :----------------------------- | :------------- |
| OpenRouter | `https://openrouter.ai/api/v1` | `sk-or-`       |
| API2D      | `https://oa.api2d.net`         | 参见服务商文档 |
| OhMyGPT    | 参见服务商文档                 | 参见服务商文档 |
| CloseAI    | 参见服务商文档                 | 参见服务商文档 |

> **注意**：不同中转服务的 Base URL 格式不同，请务必查阅你所使用的服务商的文档。有些服务商要求 URL 末尾带 `/v1`，有些不需要，配错会导致连接失败。

**中转服务常见问题：**

| 问题               | 原因                                | 解决方案                                            |
| :----------------- | :---------------------------------- | :-------------------------------------------------- |
| 连接成功但回复乱码 | 中转服务返回格式与Claude Code不兼容 | 检查中转服务是否支持 Anthropic 的 Messages API 格式 |
| 余额不足提示       | 中转服务账户余额用完                | 到中转服务网站充值                                  |
| 特定模型不可用     | 中转服务可能不支持所有 Claude 模型  | 检查中转服务支持的模型列表                          |
| 响应特别慢         | 中转链路延迟                        | 尝试换一个中转服务商，或在非高峰时段使用            |

### 三：接入其他模型（DeepSeek/GLM）

Claude Code 不仅可以使用 Claude 模型，还可以通过配置接入其他AI模型。

这对国内用户特别有价值 —— 你可以使用国内直连的模型服务，不需要任何代理。

#### **工作原理（四级模型槽位）**

Claude Code 内部有一个**三级模型槽位**体系。无论你用哪个模型提供商，它始终维护三个"角色位"：

| 槽位（别名） | 用途                                                     | 对应环境变量                     |
| :----------- | :------------------------------------------------------- | :------------------------------- |
| **fable**    | **最强**，处理最复杂任务                                 | `ANTHROPIC_DEFAULT_FABLE_MODEL`  |
| **opus**     | **高性能**，复杂推理、架构决策                           | `ANTHROPIC_DEFAULT_OPUS_MODEL`   |
| **sonnet**   | **均衡**，日常开发主力                                   | `ANTHROPIC_DEFAULT_SONNET_MODEL` |
| **haiku**    | **后台轻量任务**（自动压缩、文件分析、简单问答和补全等） | `ANTHROPIC_DEFAULT_HAIKU_MODEL`  |

接入第三方模型有两种方式：

| 方式                           | 原理                                                         | 优点                           | 适用场景                        |
| :----------------------------- | :----------------------------------------------------------- | :----------------------------- | :------------------------------ |
| **Anthropic 兼容接口**（推荐） | 模型厂商提供 Anthropic Messages API 格式的接口，三个槽位自动映射 | 配置简单，无需逐个指定模型名   | 智谱 GLM 等已提供兼容接口的厂商 |
| **直接指定模型**               | 通过 `--model` 或环境变量指定具体模型名称                    | 灵活，适用任何 OpenAI 兼容接口 | DeepSeek、通义千问、Ollama 等   |

##### 模型标签名与映射模型

当**配置好底层模型的路由**后，在 **Claude Code、Cursor 等 AI 编程工具外壳中**，对应的**模型标签名 - 映射模型**是这样的：

| Cursor 里看到的标签名 | 实际路由走 Token 流量的底层模型 | 关键配置项                       | 槽位       |
| --------------------- | ------------------------------- | -------------------------------- | ---------- |
| Claude Fable 5        | `deepseek-v4-pro[1M]`           | `ANTHROPIC_DEFAULT_FABLE_MODEL`  | **fable**  |
| Claude Opus 5         | `deepseek-v4-pro[1M]`           | `ANTHROPIC_DEFAULT_OPUS_MODEL`   | **opus**   |
| Claude Sonnet 5       | `deepseek-v4-pro[1M]`           | `ANTHROPIC_DEFAULT_SONNET_MODEL` | **sonnet** |
| Claude Haiku 4.5      | `deepseek-v4-flash`             | `ANTHROPIC_DEFAULT_HAIKU_MODEL`  | **haiku**  |

#### **方式一：`--model` 直接指定模型（通用方式）**

```bash
# 设置 API Key 和 Base URL（大部分第三方模型都兼容 OpenAI 格式）
export ANTHROPIC_AUTH_TOKEN="你的模型API-Key"
export ANTHROPIC_BASE_URL="模型的API地址"
```

然后在启动 Claude Code 时指定模型：

```bash
# 使用指定模型启动
$ claude --model "模型名称"
```

> **优先级最高**，但**推荐全局 `~/.claude/settings.json` 配置**

#### **方式二：Anthropic 兼容接口**

目前官方提供 Anthropic Messages API 兼容端点的国产厂商越来越多，包括：

| 厂商                 | Anthropic 兼容端点                       | 官方文档                                                     |
| :------------------- | :--------------------------------------- | :----------------------------------------------------------- |
| **DeepSeek**         | `https://api.deepseek.com/anthropic`     | https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code |
| **智谱 GLM**         | `https://open.bigmodel.cn/api/anthropic` | https://docs.bigmodel.cn/cn/coding-plan/tool/claude          |
| **Kimi（月之暗面）** | `https://api.moonshot.ai/anthropic`      | https://platform.moonshot.cn/docs/guide/agent-support        |

配置后，**Claude Code 界面仍然显示 Fable/Opus/Sonnet/Haiku 的别名**，但**实际调用**的是**厂商的模型**——这就是**服务端模型映射**。

##### 以智谱 GLM 为例

```bash
# 智谱 GLM 最简配置
export ANTHROPIC_AUTH_TOKEN="你的智谱API-Key"
export ANTHROPIC_BASE_URL="https://open.bigmodel.cn/api/anthropic"
```

智谱 GLM **默认**的服务端自动映射关系（根据官方文档最新表述）：

| Claude Code 界面显示 | 实际调用的模型  |
| :------------------- | :-------------- |
| Fable                | **GLM-5.2**     |
| Opus                 | **GLM-4.7**     |
| Sonnet               | **GLM-4.7**     |
| Haiku                | **GLM-4.5-Air** |

> **提示**：要用上旗舰型号 **GLM-5.2**，需要手动覆盖三个槽位。**不要误以为默认就是 GLM-5.2**。
>
> **现在GLM的Coding Plan非常抢手，不一定能买到，而且有限额、高峰期翻倍消耗额度。**

<img src="media/GLM的官网介绍.BIhvEA2j.png" style="zoom:67%;" />

#### **方式三：`settings.json` 持久化配置文件**

除了环境变量，还可以在 `settings.json` 的 `env` 块中配置，效果相同但更持久、更清晰：

```json
// ~/.claude/settings.json（全局生效）
{
  "env": {
   "ANTHROPIC_AUTH_TOKEN": "你的API-Key",
   "ANTHROPIC_BASE_URL": "https://open.bigmodel.cn/api/anthropic",
   "API_TIMEOUT_MS": "3000000"
  }
}
```

> **提示**：三种配置方式的优先级为：**启动参数 `--model` > 环境变量 `ANTHROPIC_MODEL` > 配置文件 `settings.json` 中的 `model` 字段**。

##### **接入 DeepSeek 的完整步骤**

Claude 系列模型受限、GLM 套餐难抢时，DeepSeek 是一个值得考虑的国内直连方案。

DeepSeek 是国内**极具性价比**的 AI 模型，代码能力强。**官方为 Claude Code 专门提供了 Anthropic 兼容端点**，不需要走 OpenAI 兼容接口。

> **官方文档**：https://api-docs.deepseek.com/zh-cn/quick_start/agent_integrations/claude_code。
>
> 下面的配置与模型名与该文档一致，后续以官方文档为准。

Step 1：在 https://platform.deepseek.com/ 注册并获取 API Key。

Step 2：使用配置文件（推荐，不需重启终端）：

```json
// ~/.claude/settings.json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "sk-xxx",
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "deepseek-v4-pro[1M]",
    "ANTHROPIC_DEFAULT_FABLE_MODEL_NAME": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-v4-flash",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "deepseek-v4-pro[1M]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL_NAME": "deepseek-v4-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4-pro[1M]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL_NAME": "deepseek-v4-pro",
    "ANTHROPIC_MODEL": "deepseek-v4-pro"
  },
  "model": "sonnet"
}

```

Step 3：进入项目目录，启动 Claude Code

```bash
cd /path/to/my-project
claude
```

启动后**无需**传 `--model` 参数，Claude Code 会通过环境变量调用 DeepSeek 官方示例中的模型映射。

#### 配置验证与诊断

无论使用上述哪种方案，配置完成后都应进行验证：

**快速验证三步走：**

```bash
# Step 1：启动 Claude Code
$ claude

# Step 2：在对话中检查当前状态
> /status
# 查看当前使用的模型、API Endpoint 是否正确

# Step 3：发送测试消息
> 你好，请告诉我你是什么模型
```

如果 AI 正常回复，说明配置成功。如果出现错误，请参考第三部分 3.7 节的 FAQ 进行排查。

> **提示**：使用 `/model` 命令可以查看和切换当前模型，使用 `/cost` 命令可以实时查看 Token 消耗和费用。

### 多模型并存管理（`cc-switch` 可视化工具）

上面几类方案你并不需要"二选一"——很多人的真实使用场景是：**今天偶尔走 Anthropic 官方、明天切中转、后天干脆用 DeepSeek，偶尔还要用 GLM Coding Plan 套餐**。手动改环境变量太麻烦，这时候就需要一个专门的多模型管理器。

**cc-switch** 是社区开源的一款桌面小工具，可以让你在多个 Claude Code 配置间一键切换。

- **项目地址**：https://github.com/farion1231/cc-switch
- **下载**：进入 Releases 页面，选对应系统（Windows、macOS、Linux）的安装包
- **使用**：打开 cc-switch → 点击“新增” → 填入 API Key 和 BaseURL → 起个名字（如 “Anthropic-官方”、“DeepSeek”、“GLM-CodingPlan”）保存 → **需要哪个点哪个（自动切换/覆盖 `settings.json` 配置文件）**

工作机制：**cc-switch** 把**你配置的多个 API Key 和 BaseURL 存起来，选择哪个就自动修改对应的环境变量、`settings.json` 配置文件，然后重启终端运行 `claude` 就生效**。

> 注意： **最容易翻车的坑（必看）**：**切换 cc-switch 一定要在启动 `claude` 之前**！如果你已经在 cc 会话里了再去 cc-switch 切换，是切不动的——环境变量在进程启动时就被加载到内存了。正确顺序是：先 cc-switch 选定配置 → **重启终端** → 运行 `claude`。很多新手都在这里上过当。

> 提示： **适用人群**：如果你只用一家服务商，直接走上面配置方案里的 `settings.json` 即可，不需要 cc-switch。它是为"多模型重度用户"准备的。

## 模型选择与切换

配置好API后，你可能会问："这么多模型，我该用哪个？"

**Claude 模型家族对比：**

| 模型              | 速度 | 代码质量 | 推理能力 | 成本      | 推荐场景                           |
| :---------------- | :--- | :------- | :------- | :-------- | :--------------------------------- |
| Claude Haiku 4.5  | 极快 | 良好     | 中等     | $ 较低    | 简单代码补全、格式化、小修改       |
| Claude Sonnet 4.6 | 快   | 优秀     | 强       | $$ 适中   | 日常开发、功能实现（**默认推荐**） |
| Claude Opus 4.7   | 中等 | 顶级     | 极强     | $$$ 较高  | 复杂架构设计、疑难 Bug、算法难题   |
| Claude Fable 5    | 慢   | 最强     | 最强     | $$$$ 最高 | 处理最复杂任务                     |

**成本估算参考（2026-05-18 核对）：**

| 模型              | 输入费用      | 输出费用      | 一次普通编程对话费用 |
| :---------------- | :------------ | :------------ | :------------------- |
| Claude Haiku 4.5  | $1/百万Token  | $5/百万Token  | 低成本批处理         |
| Claude Sonnet 4.6 | $3/百万Token  | $15/百万Token | 日常开发主力         |
| Claude Opus 4.7   | $5/百万Token  | $25/百万Token | 复杂问题少量使用     |
| Claude Fable 5    | $10/百万Token | $50/百万Token | 处理最复杂任务       |

> **提示**：日常开发使用 **Sonnet** 就足够了。只在遇到**特别复杂的问题时**才切换到 **Opus**。**Haiku** 适合**大批量处理简单**的任务。

### 切换方式

Claude Code 提供了四种模型切换方式，按优先级从高到低排列：

#### **方法一：启动时指定（`--model` 参数）**

```bash
# 使用模型别名（推荐，自动指向最新版本）
$ claude --model fable     # 最强推理
$ claude --model opus      # 较强推理
$ claude --model sonnet    # 日常编码（默认）
$ claude --model haiku     # 快速轻量


# 使用具体模型名时，请以当前服务商官方文档为准。[1m] 代表 Token 上下文窗口最大支持 1M
$ claude --model opus
$ claude --model "deepseek-v4-pro[1m]"
```

> **提示**：Claude Code 提供了方便的**模型别名**，常见包括 `fable`、`opus`、`sonnet`、`haiku`、`default` 等。具体别名会随版本变化，使用前以 `/model` 当前显示为准。

#### **方法二：运行中切换（`/model` 命令）**

在 Claude Code 对话中直接输入：

```bash
> /model           # 打开模型选择器（交互式）
> /model sonnet      # 直接切换到 Sonnet
> /model opus       # 直接切换到 Opus
```

选择后会保存到用户设置，下次启动也会生效。

> [!WARNING]
>
> **⚠️ 不推荐在运行中通过 `/model` 切换模型**
>
> Claude Code 内部虽然也支持 `/model` 命令切换，但有Bug，切换后会影响同一用户下所有正在运行的窗口的底层模型，比如您多个窗口均使用 Opus 进行任务，其中一个您`/model`切换到了glm模型，此时说有其他窗口内会话都同时切换到glm，但是界面上没有更新仍显示 Opus 名称，容易造成混淆。请始终通过 `claude --model xxx` 独立启动。

#### **方法三：环境变量持久设置**

```bash
# 设置默认使用的模型（支持别名或具体名称）
export ANTHROPIC_MODEL="sonnet"
```

#### **方法四：配置文件持久设置（推荐）**

在 `settings.json` 中设置 `model` 字段，重启即生效：

```json
// ~/.claude/settings.json（全局生效）
{
  "model": "sonnet"
}
```

```json
// 项目/.claude/settings.json（仅该项目生效）
{
  "model": "opus"
}
```

> **注意**：四种方式的优先级为：`--model` 启动参数 > `ANTHROPIC_MODEL` 环境变量 > `settings.json` 中的 `model` 字段。`/model` 命令的选择会保存到用户设置文件。

##### **配置文件层级说明**

| 配置文件位置                           | 作用范围                 | 是否提交 Git        | 优先级 |
| :------------------------------------- | :----------------------- | :------------------ | :----- |
| **`~/.claude/settings.json`**          | 全局（**所有项目**）     | **否**              | 低     |
| **`项目/.claude/settings.json`**       | 当前项目（**团队共享**） | 是                  | 中     |
| **`项目/.claude/settings.local.json`** | 当前项目（**个人私有**） | **否（gitignore）** | 高     |

### **不同模型的使用建议**

| 场景                | 推荐模型                       | 理由                     |
| :------------------ | :----------------------------- | :----------------------- |
| 日常功能开发        | Claude Sonnet                  | 速度和质量的最佳平衡     |
| 简单代码修改/格式化 | Claude Haiku                   | 足够胜任，成本最低       |
| 复杂架构设计        | Claude Opus / Claude Fable     | 最强推理，值得多花钱     |
| Bug调试（简单）     | Claude Sonnet                  | 通常够用                 |
| Bug调试（复杂）     | Claude Opus 或 DeepSeek V4 Pro | 需要深度推理             |
| 中文项目文档        | Claude Sonnet / 通义千问       | 中文能力出色             |
| 预算紧张            | DeepSeek API / GLM / Kimi      | 按当前价格选择性价比方案 |
| 离线/隐私敏感       | 本地Ollama模型                 | 完全本地，免费           |

