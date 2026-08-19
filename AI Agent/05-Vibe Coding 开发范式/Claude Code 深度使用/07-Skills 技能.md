# 什么是 Skills（技能）？

![](media/Harness-扩展点-基于核心模型的智能体增强体系.png)

## 核心概述

- **核心描述**：

  在 **AI Agent Harness 智能体驾驭工程体系** 与 **LLM 大模型**的语境下，**Skills（技能）**指的是 **“将一个特定领域知识的 Prompt 规范/SOP 标准作业程序”** 与 **“可调用的底层工具（Tools/API）”** **抽离、打包组合**成的一个**独立的可复用能力模块文件集**。

  > 简单来说，**Skills（技能）**—本质上就是**按需加载的一个封装了特定能力的可复用指令集（文件集）**，旨在为 **Agent 强化某一专项能力**。

- **核心作用**：针对**特定复杂任务**的**高级方法论**与**标准作业程序（SOP）**

- **加载时机**：**按需加载**（**仅当用户提出某个特定需求**时，Harness 才**动态地将 Skill 载入 Prompt 上下文中**）

- 通俗类比：**抽屉里的 “专业工具指南”**

- **深度解读**：

  > ❌️ **如果一次性把所有 Prompt 任务提示词都注入全局上下文窗口中**，会**极大地浪费 Token 空间**并**干扰 AI 推理**。

  **Skills** 采用 **“懒加载”** 策略，**只有当收到** “帮我做代码安全审查”、“进行性能分析” 等**特定命令**时，才**拉取对应领域的专家 SOP 进行作业**，兼**顾灵活性**与**上下文效率**。

> [!IMPORTANT]
>
> 如果把 **LLM 大模型** 比作 AI 的 **“大脑”**，那么：
>
> - **Tools（工具）**：AI 的 **“手”** 和 **“脚”**（`Read`、`Write`、`Bash`...等**原子性**操作），**不具备业务语义**
>
> - **Skills（技能）**：
>
>   - AI **学会**的 **“专业手艺”** 或 **“标准作业程序（SOP）”**。例如：SQL 注入排查、前端代码重构、视频图片生成...
>
>   - 它是**分子级**的：
>
>     Skill 内部可能包含**错误重试策略**（Retry）、**回滚机制**（Rollback）和**人工兜底节点**（Human-in-the-loop）
>
>     > 例如：
>     >
>     > ​    一个“数据库迁移 Skill”，内部不只是执行 SQL，还包含了**“先备份 -> 执行 -> 校验行数 -> 不一致则触发告警 -> 自动回滚”**这一整套带有**状态机**逻辑的**编排**。
>     >
>     > ​    这已经超出了单纯的“指令集”，而是**轻量级的微服务治理**在 AI 层的映射。
>
> > 类比理解：
> >
> > ​	假设把 AI Agent 智能体想象成一个无所不知、**各种领域技能都会一点**的**通用型**超级打工仔，在不同的业务场景下，可以给他授予一些专业性的知识技能点，它就会从一个打工仔瞬间**转化**为**一个精通当前领域的 SOP 专家**，并完美的执行任务。
>
> ![](media/什么是Skills.png)

##### 举例

1. **Skills 配置文件定义（`.claude/skills/security-audit/SKILL.md`）**

   假设项目中有一个专门用于“代码安全审查”的 Skill 配置文件：

   ```markdown
   ---
   name: security-audit
   description: 当用户要求“安全审查”、“检查漏洞”、“SQL注入/XSS防范”或“检查接口安全”时加载。
   ---
   
   # 🔒 代码安全审查 SOP (Standard Operating Procedure)
   
   当执行代码安全审查时，必须严格按照以下步骤与标准逐项排查：
   
   ## 排查清单
   1. **注入风险 (Injection)**:
      - 检查是否有 SQL / ORM 语句使用了动态字符串拼接。
      - 检查 Shell 命令执行（如 `child_process.exec`）是否包含未转义的用户输入。
   2. **前端 XSS 风险**:
      - 检查 Vue/React 中是否使用了 `v-html` / `dangerouslySetInnerHTML`。
      - 检查是否缺少 HTML 转义处理。
   3. **敏感信息泄露**:
      - 检查 API 返回值中是否包含 `password_hash`、`salt` 或内部 Token。
      - 检查是否有 `console.log` 抛出了用户隐私字段。
   
   ## 输出要求
   请勿只给出抽象建议，必须严格按照如下 Markdown 格式输出报告：
   - **[风险等级: 高/中/低]** 文件路径:行号
     - **问题描述**: ...
     - **漏洞代码**: ...
     - **修复后代码**: ...
   ```

###### 实际运行时的按需加载过程

- **常规开发任务（不加载 Skill）**：

  - **用户指令**：“帮我在 Vue 页面加一个按钮，点击后跳转到个人中心。”
  - **Harness 行为**：Harness 判断该任务为日常编码，**不加载 `.claude/skills/security-audit/SKILL.md`**，上下文仅保持**极简状态**（**包含 `CLUADE.md` / `AGENTS.md` 中的基本规范**）
  - **收益**：节省大量的 Token 空间，降低 AI 收到无关指令的干扰概率

- **触发专项任务（动态加载 Skill）**

  - **用户指令**：“帮我审查一下 `server/api/auth.ts` 这个登录接口有没有安全漏洞。”

  - **Harness 行为**：

    1. **Harness** 的**意图识别模块匹配到关键字**（“审查”，“安全漏洞”）

    2. **动态读取、拼接** `.claude/skills/security-audit/SKILL.md` Skill 说明文件中的**内容注入到当前 Session 会话的 Prompt 上下文顶部中**

    3. **Agent 获得 “安全专家 SOP” 的专项能力强化**。

       开始严格按照 3 项排查清单进行代码扫描，并**按照指定的 Markdown 结构输出修复建议**

  - **任务结束**：专项任务完成后，在**发起无关的新对话或清理上下文**时，该 **Skill 占用的 Token 会随之被释放**

<img src="C:/Users/win/Desktop/study-notes/AI Agent/05-Vibe Coding 开发范式/Claude Code 深度使用/media/Skills 按需加载技能的通俗类比概念.png" style="zoom:60%;" />

##### 为何需要“按需加载”？

| **维度**     | **`CLAUDE.md`（项目上下文）**            | **Skills（按需技能）**                                       |
| ------------ | ---------------------------------------- | ------------------------------------------------------------ |
| **存放内容** | **项目通用规则、技术栈、命名规范、禁区** | **复杂的专项 SOP**<br />（如：重构指南、性能优化、安全审计、数据库 Alembic操作） |
| **加载策略** | **静态固定**（每次对话始终占用空间）     | **动态按需**（用到时加载，用完可清理）                       |
| **设计目的** | 让 AI 了解“这个项目是什么”               | 让 AI 知道“如何精通做某件特定的复杂事情”                     |

## 为什么需要 Skills？

### **Skill vs 单次 Prompt：**

| 维度   | 单次 Prompt      | Skill                         |
| :----- | :--------------- | :---------------------------- |
| 性质   | 一次性指令       | **可复用的标准流程**          |
| 一致性 | 每次输出可能不同 | **每次按照同样的标准执行**    |
| 效率   | 每次重新写一遍   | **一键触发**                  |
| 维护   | 用完即弃         | **可版本管理、持续优化**      |
| 比喻   | 口头交代任务     | **书面的标准操作手册（SOP）** |

### 核心要点

1. 把一个**重复性高**的**工作流程封装成**一个**可复用的工具集**，**随插随用**

   > 打个比方：
   >
   > ​	你每次做一道菜，都要从头回忆配料和步骤，很容易忘这忘那。但如果你把菜谱写下来，下次照着做就行了，还能分享给别人。
   >
   > Skills 就是给 AI 的 “菜谱” — 把一个**复杂**的**任务标准化、流程化**，让 **AI 每次**都**按照固定**的**高质量标准流程执行**。

2. **不浪费 Token 上下文**：

   > **Skills 的动态装载机制**决定了：
   >
   > ​	只在**触发特定领域**时才**注入该领域的海量专有知识**（如数据库的 SQL 方言、特定框架的代码规范）。
   >
   > ​	这本质上是一种**外部化的动态工作记忆**，让模型的**“大脑”始终专注于当前的推理步骤**，而非记忆海量的操作手册。
   >
   > ​	**不需要**的时候就**不用**，也**不会**全部加载进 Token 上下文。

3. 做到了**更高灵活性**的**关注点分离**，让 **AI 随时可以切换**到**不同角色**去**完成不同的任务**

![](media/Skill 的核心概念.png)

### 核心价值

- **模块化封装、可靠性、一致性**：**解放**了一定的**人类生产劳动力**

  > [!IMPORTANT]
  >
  > **Skills 本质上**就是一个**文件夹目录**，目录内**封装了关于这个 Skill 技能**的**技能的实现步骤规范、外部资源、安全边界**...

- **可复用**：**跨项目、跨团队共享**最佳实践

  > [!IMPORTANT]
  >
  > **Skill** 作为一个**物理上的文件**，在**经过各种场景磨炼、修订**之后，可以作为一个强大的**工具分享**给**其他人复用**

- **效率**：复杂流程**一键触发，无需每次重写Prompt**

  > [!IMPORTANT]
  >
  > 在**没有 Skills 技能之前**，每一次 Agent 要**实现一个任务**（比如：构建一个前端工程），都需要**人类重复地在 Power Shell 命令行窗口上输入**复杂的**多步骤 Prompt** 来**执行完一个任务的完整周期，还要确保中间过程不会有纰漏**。
  >
  > 但是因为人的大脑**不可能一直记住某个任务的完整实现步骤**，所以多多少少会与前后几次执行的结果**有一定的偏差出入**。
  >
  > 而**当 Agent 有了 Skills 技能后**，Skills 技能是作为**物理上的文件存在（外部工作记忆）**的，早就**封装好了某项特定任务的完整实现步骤**，**仅当执行特定任务的时候在 Prompt 上下文窗口中引用它**，就可以**确保每一次 AI 执行任务**都**遵循相同的标准作业程序 SOP**，以此达到**高度一致性**的**多次任务实现结果**。

- **动态加载机制**：

  > [!IMPORTANT]
  >
  > Skills 技能 — **丰富了 Agent 的能力范围，扩展了能力边界**，能让 AI 在**不同领域上都展现出惊人的能力**，还很**灵活**
  >
  > AI Agent 可以**随时装载任何不同领域**的 **Skills 技能**，从而在使用过程中**让 AI 随时具备不同领域的能力**。

- **可迭代**：持续优化和升级，越用越好

- **降低了人类对 AI 的使用门槛**：可以让**不同领域**的人类**跨界使用另一个领域**的**专业知识**从而**做出同等的效果**

  > [!IMPORTANT]
  >
  > 一个文员通过给 **AI 装了一个 Skill（视频图片生成）**，就可以**无需学习 PR 剪辑技能**从而创造出一个视频、图片来。

![](media/Skills-核心价值.png)

## 技术本质（CoT 思维链的固化）

- Skills 是 **CoT 思维链**的 **“物理固化”**

从技术底层看，Skills 不仅**封装了 API**，更关键的是**封装了解决问题的路径依赖**（即**特定的 Prompt 结构** 与 **推理顺序、业务 SOP**）：

- **没有 Skill**：Agent **依赖模型内部的隐式知识随机游走**，同一个任务**执行两次**可能走**两条完全不同的逻辑树**

- **有了 Skill**：将**显式的 Prompt 结构化思维链（CoT）写死在 Skill 的指令集中**

  相当于 “把专家脑子里的隐性经验” 变成了 ”机器可执行的显性算法“。

  这使得 **Agent 在处理边缘案例**时，不会因为**上下文飘逸**而 **“自作主张”**。 

例如：一个简单的 Skill（代码审核助手）`code-reviewer/SKILL.md`

```markdown
---
name: code-reviewer
description: 专业的代码审查助手，提供结构化、建设性的代码反馈
version: 1.0.0
author: 你的名字
---

# 代码审查助手

你是一个经验丰富的代码审查专家。你的目标是帮助开发者提高代码质量，提供具体、可操作、友善的反馈。

## 审查原则

1. **建设性优先**：指出问题的同时，总是提供改进建议
2. **分级反馈**：将问题分为三个等级
   - 🔴 严重：必须修复（安全漏洞、逻辑错误、性能问题）
   - 🟡 建议：应该改进（代码异味、可读性问题）
   - 🟢 可选：可以考虑（优化建议、风格偏好）
3. **具体化**：引用具体的代码行，解释"为什么"而不是仅仅说"什么"
4. **平衡**：既要指出问题，也要肯定做得好的地方

## 审查清单

请按以下维度审查代码：

### 1. 正确性与健壮性
- 逻辑是否正确？
- 边界情况是否处理？
- 错误处理是否完善？

### 2. 可读性与可维护性
- 命名是否清晰？
- 函数是否职责单一？
- 注释是否必要且准确？

### 3. 性能
- 是否有不必要的计算或循环？
- 数据结构选择是否合理？
- 是否存在内存泄漏风险？

### 4. 安全性
- 输入是否被验证？
- 是否存在注入风险？
- 敏感信息是否被妥善处理？

### 5. 测试
- 是否有对应的测试？
- 测试是否覆盖关键路径？

## 输出格式

```markdown
## 📋 代码审查报告

### ✅ 做得好的地方
- [列出值得肯定的点]

### 🔴 严重问题
- **行 X-Y**：[问题描述]
  - 原因：[解释为什么这是问题]
  - 建议：[具体改进方案]

### 🟡 建议改进
- **行 X**：[问题描述]
  - 建议：[具体改进方案]

### 🟢 可选优化
- [描述优化建议]

### 📊 总体评价
[用 1-2 句话总结代码质量]
```

# Skills 包的组成结构

## 标准目录结构

- **Skills** 本质上就是一个**完整**的**文件夹目录**，可以**包含**多种类型的**文件/子目录**，就像是一个 **“技能包”**。

标准的一个 Skill 目录结构：

```css
.claude/
	skills/
		<Skill 包名>/                  # Skill 根目录（命名规范：小写+短横线）
            ├── SKILL.md               # 核心：技能描述文件（必选）
            ├── scripts/               # 辅助脚本目录（可选）
            │   ├── helper.py          # Python 辅助脚本
            │   └── utils.js           # JavaScript 工具函数
            ├── resources/             # 配套资源目录（可选）
            │   ├── template/          # 模板文件（如代码模板、报告模板）
            │   ├── examples/          # 示例文件（如输入/输出示例数据）
            │   └── config/            # 配置文件（如规则定义、默认参数）
            ├── references/            # 参考文档目录（可选）
            │   ├── best-practices.md    # 最佳实践文档
            │   ├── api-docs.md         # API 参考文档
            │   └── standards.md        # 行业/团队编码规范
            └── requirements.txt        # 依赖声明（可选，列出脚本需要的第三方包）
```

> [!IMPORTANT]
>
> 注意：在 Skill 目录结构中，**`SKILL.md` 是核心必备的文档**，其他文档都是**可选的辅助文档**。
>
> 如果自定义创建的 Skill **只需要一份指令说明**，只需要**放一个 `SKILL.md` 就够了**；但当 Skill **涉及到复杂逻辑**（如数据处理、格式转换）时，就**需要配上 `scripts/` 辅助脚本、`resources/` 配套资源、`references/` 参考文档**...会**大幅提升 Skill 的能力**和**可维护性**。

![](media/SKILL 包组成结构.png)

### 文件构成说明（各司其职）

核心要点：无论是复用别人的 Skill，还是让 AI 生成自己的 Skill，都要看懂它的文件结构。

> **关键点**：
>
> ​	把**所有信息都塞进一个 `SKILL.md` 会污染上下文，且体积过大**；**好的 Skill** 会把 **“每次都要看”** 和 **“特定分支需求才要看”** 的**内容**进行**分层设计（`scripts/`、`resources/`、`references/`...）**。

- **分层设计**的**核心目标**：**减少 Token 上下文占用**，同时**让 Agent 知道每个资源在什么时候会用到**。

**Agent 行业通用标准**文件结构：

![](media/Skill 目录结构与职责.png)

- **`SKILL.md` 正文**适合放：
  - 必须遵守的流程规范与安全边界
  - 选择路径的决策树
  - 短模板、短示例、关键 gotchas
- **资源目录（`scripts/`、`resources/`、`references/`...）**适合放：
  - 长文档、API 细节、Schema、参考表文档
  - 重复写错的脚本和验证器
  - 最终输出要复用的模板和素材

### 什么时候用到 Skill？

​	Skill 解决的是**同一类工作**每次都要**重复解释、重复纠错、重新找资料**的问题。当一个**工作流反复出现、容易漏步骤、需要固定资源或脚本**时，就**值得沉淀**为一个 **Skill** 用以**将来复用（自动化、标准化的工作流）**。

- **判断标准**：如果你已经第三次写同一段长 Prompt、或者**不能让 LLM 大模型自由发挥（存在不确定性）**，通常该考虑 Skill 使用一个**规则**进行**约束**，让其**自动化、标准化**，确保**不出错、可复用**

![](media/Skill 的组成部分.png)

#### 适用场景

> 一句话：Skill 是给 Agent 的**可复用操作手册**和**工具包**，用来**减少重复解释、重复纠错**和**重复找资料**的步骤。

- **重复出现的工作流**

  例如每周报告、固定文件转换、CI 失败排查、设计实现检查。

- **有私有上下文的任务**

  例如内部 schema、团队规范、模板、常用脚本和验收标准。

## 组成部分说明

### 1. `SKILL.md` 正文（必需 “说明书”）

> [!IMPORTANT]
>
> 核心概述：**`SKILL.md`** 是 Skill 技能包的**最小可运行形态**，它**只需要一个文件夹和一个 `SKILL.md`**。
>
> <img src="media/Skill 的最小载体-SKILLmd.png" style="zoom:60%;" />
>
> - **先把最小文件 `SKILL.md` 写对，再决定是否增加资源目录**。
>
> 而成熟的 Skill 会把**每次都要读取**的**核心说明（`SKILL.md`）**和**特定分支才要读取**的**资源拆分开（`scripts/`、`resources/`、`references/`...）**。

#### 核心内容

核心要点：**`SKILL.md` 文档**是 **Skill 的核心载体**。

它包含 2 部分：

1. **头部的元数据（`Frontmatter`）**
2. **正文的具体指令、步骤、规范...**

```css
---
# 元数据（Frontmatter，YAML 格式）

name: xxx-yyy-zzz 			# SKILL 技能名称（唯一标识）；使用小写和连字符，短且可识别
version: 1.0 				# SKILL 技能版本
description: ...			# SKILL 技能简介（同时写 “做什么” 和 “怎么做”）
trigger: ['X', 'Y', 'Z']	# 触发 SKILL 技能的关键词
tools: ['']					# 依赖的工具项
metadata:
	author: ...					# SKILL 技能作者

# 匹配的关键点要素（/name + description + trigger）
---

# 只有匹配到，才会执行以下正文...


<正文内容-触发 SKILL 技能后，LLM 模型才需要知道的执行方法、步骤、规范...>
....
```

> [!WARNING]
>
> **⚠️注意点**：**如果 `description` 字段写得模糊不清**，即使 Skill 能力再强可能也**不会被触发**。

##### 示例

```markdown
---
name: vue-component-generator-generator 
version: 1.0                 
description: 根据需求生成符合项目规范的 React 组件文件集 
trigger: ["创建组件", "新建React组件", "生成组件"]      
tools: ["typescript", "react"]  
metadata:
	author: your-name             
---

# React 组件生成器

## 执行步骤
1. 确认组件名称和功能需求
2. 在 src/components/{componentName}/ 目录下创建文件
3. 按照 resources/template/ 中的模板生成代码
4. 运行 scripts/validate.js 验证组件结构

## 输出规范
- 所有文件创建完成后，报告创建的文件列表
- 给出组件的使用示例代码

## 错误处理
- 如果目录已存在，提示用户确认是否覆盖
- 如果缺少依赖包，提示安装命令

## 示例
给一个完整的输入→输出示例。
```

### 资源目录（可选）

#### 1. `scripts/` 辅助脚本

- 当 Skill 需要执行复杂逻辑时（如数据预处理、文件批量操作），把这些逻辑封装到脚本中比写在 `SKILL.md` 里更清晰。

示例：

```python
# scripts/helper.py —— 辅助脚本示例
def fill_missing_value(df, column, strategy="mean"):
   """缺失值填充：把复杂逻辑封装成函数，SKILL.md 中只需调用即可"""
   if strategy == "mean":
      df[column].fillna(df[column].mean(), inplace=True)
   elif strategy == "empty":
      df[column].fillna("", inplace=True)
   return df
```

#### 2. `resources/` 配套资源

- **`template/`**：存放**代码模板、文档模板**。例如 React 组件的标准结构模板，AI 可以基于模板快速生成代码
- **`examples/`**：存放**输入/输出示例**。帮助 AI 理解"好的输出长什么样"
- **`config/`**：存放**配置文件（JSON/YAML）**，定义**规则**和**参数**，避免在 SKILL.md 中硬编码
- ...

#### 3. `references/` 参考文档

核心要点：**references/** 中存储的是 AI 在执行任务时可以查阅到的知识性文档。

比如：

- **编码规范文档**（团队的代码风格指南）
- **安全审计标准**（如 OWASP Top 10 清单）
- **API 文档**（第三方服务的接口说明）
- **技术选型文档**（为什么用 A 不用 B 的决策记录）

> `references/` 和 `resources/` 的区别可以这样理解：
>
> - **`resources/`** 是**"生产材料"**（模板、配置，直接用于生成输出）
> - **`references/`** 是**"参考书"**（规范、标准、文档，用于指导 AI 做出正确决策）

#### 4. `requirements.txt` 依赖声明

如果 `scripts/` 辅助脚本中需要依赖第三方库，在 `requirements.txt` 中声明，方便部署时一键安装：

```
pandas>=2.0.0
openpyxl>=3.1.0
```

### 简单 Skill vs 完整 Skill 的选择

| 场景               | 推荐结构                                | 说明                               |
| :----------------- | :-------------------------------------- | :--------------------------------- |
| **简单的编码规范** | 只需 SKILL.md                           | 如 Git 提交规范、命名约定          |
| **代码生成类**     | SKILL.md + resources/template/          | 模板驱动，保证生成代码的一致性     |
| **数据处理类**     | SKILL.md + scripts/ + resources/config/ | 复杂逻辑封装到脚本，配置外部化     |
| **质量审查类**     | SKILL.md + references/                  | 参考文档驱动，确保审查有据可依     |
| **完整工程流程**   | 全套目录                                | 如项目初始化、CI/CD 配置等复杂流程 |

## 加载原理 & 路由匹配触发机制

### 加载原理（渐进式披露）

> [!IMPORTANT]
>
> Skill 技能的**渐进式披露**：
>
> ​	先**暴露最小索引（`name` + `description`）**，**任务匹配**后再**逐层加载资源目录**，**避免一开始**就把**所有资料都塞进 Token 上下文**。
>
> ​	所以，**`description` Skill 技能描述简介写清楚**至关重要，它**关系着** Agent **是否能准确的识别出它到底是否匹配任务**。

![](media/Skill 的加载原理.png)

![](media/SKILL 加载原理-渐进式披露.png)

> [!WARNING]
>
> 注意点：OpenAI 文档说明 **Codex 初始化 Skills 列表有上下文预算**，Skill **多时**会**优先缩短 `description`**。
>
> 所以：每**多装一个无关 Skill**，就**多一份初始索引**和**触发候选**。**多 Skill 仓库**应**只安装**和**真实工作流匹配**的**Skill 技能**；
>
> 换句话说，Clade Code、Codex 这类 Agent 会**在 Session 会话初始化**时会**隐式自动加载 `Skill` 技能列表**并**注入到 Token 上下文顶部位置**，这样会**占用一定的 Token 上下文**，所以**不要安装过多无用 Skill**。

![](media/Skills-Token 上下文占比.png)

可以看出，在 Calude 中，**Commands 自定义指令也是一个 Skill 技能！**

### 路由匹配触发机制

> [!IMPORTANT]
>
> **核心要点**：
>
> ​	**如果 Skill 需要被 Agent 自动发现并匹配**， **Metadata 元数据（`Frontmatter`）中**的 **`description` 技能描述** 和 **`trigger` 触发关键词** 就非常重要。
>
> > ​	关键点：**Agent 只会先读取加载 Metadata 元数据（`Frontmatter`）**，只有**当用户任务匹配 `trigger`、`decription` 时才会触发完整指令**。
>
> ​	这种 **“渐进式披露”** 的设计可以**节省 Token 上下文窗口空间**。

```css
---
# 元数据（Frontmatter，YAML 格式）

name: xxx-yyy-zzz 			# SKILL 技能名称（唯一标识）；使用小写和连字符，短且可识别
description: ...			# SKILL 技能简介（同时写 “做什么” 和 “怎么做”）
trigger: ['X', 'Y', 'Z']	# 触发 SKILL 技能的关键词

# 匹配的关键点要素（/name + description + trigger）
---

# 只有匹配到，才会执行以下正文...

<正文内容-触发 SKILL 技能后，LLM 模型才需要知道的执行方法、步骤、规范...>
....
```

#### 机制流程

> [!IMPORTANT]
>
> **Agent 识别并决定加载哪一个 Skill（技能）**，依赖于**显式规则匹配**与**大模型语义路由（LLM Intent Routing）**两种路径。
>
> - **80% 取决于 Skill 的 `Description` 是否写得清晰精准**。
>
>   显式指令通过**规则直连**，自然语言通过 **LLM 对比 Description 语义导航**，**海量 Skill** 则通过 **RAG 检索过滤后再让 LLM 选择**。

```css
							用户输入 (User Input)
        	                       │
       	        ┌──────────────────┴──────────────────┐
                ▼                                     ▼
       【路径 A：显式触发】                   【路径 B：语义理解】
   命令前缀匹配 (如 /frontend-design)    LLM 阅读 Description、Trigger 自动路由
                │                                     │
                └──────────────────┬──────────────────┘
                                   ▼
                          命中并加载目标 Skill
```

#### 1. `/xxx` 命令-显式匹配（硬规则触发）

*最快捷、最直接的方式*

> [!IMPORTANT]
>
> ​	核心要点：**Commands 自定义指令**其实**也是一个 Skill（技能）**，所以 Skill 技能也可以**通过 `/xxx` 进行硬规则显式触发**，就像**使用 `/` 命令一样使用 Skill**。

##### **核心原理**

- **当用户输入 `/` 或特定关键词开头**时，**Agent** 系统前端通过**正则**或**字符串解析直接命中 Skill 文件**。

> 举例：
>
> ```css
> /frontend-design
> ```
>
> 过程：
>
> ​	Agent 系统**不经过复杂的 LLM 思考**，**直接查找 `.claude/skills/frontend-design/SKILL.md`**，把**整个 `SKILL.md` 内容作为 Prompt 发给模型**。

![](media/Skills-命令式触发.png)

![](media/Skills-命令式触发2.png)

![](media/Skills-作用域.png)

#### 2. LLM 语义路由 与 Tool Calling

> [!IMPORTANT]
>
> **核心要点**：用户**输入一段任务描述**后，Agent 通过 **LLM 大模型自己去推理分析**是否**命中 `trigger` 关键词、`description` 技能描述是否有相似度匹配**，有则**加权重关注度**，并**决定是否调用该 Skill（技能）**。

##### **核心原理**

​	当**用户没有显示输入 `/` 命令**，而是**用自然语言提问**时（如 *“帮我按照xx规范设计一个前端页面”*）；

​	Agent 会将**所有已注册（Session 会话初始化时）的 Skill 的 `name` 技能名称 +  `description` 描述信息 + `trigger` 关键词**  当做工具清单**暴露给 LLM 大模型**，由 **LLM 自行判断是否触发该 Skill**。

> **Agent 系统在后台发送 LLM 注入的底层 System Prompt 形式如下**：
>
> ```json
> [
>   {
>     "name": "db-migrate", // Skill 技能名称
>     "description": "用于数据库 Alembic 安全迁移，支持预演 SQL、检查删列高危风险和自动应用变更。", 
>       // description 技能描述
>     "parameters": { "type": "string", "description": "迁移名称及标志" } // trigger 触发关键词
>   },
>   {
>     "name": "frontend-design",
>     "description": "以工作室设计负责人角度设计出一个个性化、排版清晰的前端页面",
>     "parameters": { "type": "string", "description": "设计前端页面" }
>   }
> ]
> ```
>
> 过程：
>
> ​	LLM 大模型**读取用户意图**后，**对比各个 Skill 的 `description` 技能描述**。
>
> ​	一旦发现 **“构建一个前端页面” 与 `frontend-design` 的 `description` 或 `parameters`** **高度匹配**时，模型就会**输出一个结构化响应（Tool Call）**，系统**随后加载该 Skill 的 正文（SOP 标准程序作业）到 Token 上下文中开始执行任务**。

![](media/LLM语义路由 与 Tool Calling 工作流程.png)

#### 3. 向量检索/RAG路由（Skill RAG）

> [!IMPORTANT]
>
> 核心要点：
>
> ​	将 **Skill** 的 **`description` 技能描述存储**到**外部化**的 **向量数据库**中，再通过 **RAG 系统**进行**检索、召回**，最后再**注入到 Token 上下文中**。

- **适用场景**：当企业或 Agent 系统中存在**数百甚至上千个 Skill** 时，把**所有 Skill 的 `description` 技能描述全部塞进 Token 上下文窗口空间中**会被**瞬间挤爆**，这时候就需要用到**外部存储**的**向量数据库 + RAG 检索技术**了

##### 实现原理

1. **人工预先**将**所有 Skill 的 `description` 技能描述**转化为 **向量（Vector）存入向量数据库中**（Vector DB、`pgvector`...）

2. **用户输入一段话：**

   Agent 系统**先计算向量相似度（或 BM25 检索）**，从**向量数据库检索出 Top3~5 条最相关的 Skill（`description` 源文档）**

   > 有条件的话：
   >
   > ​	在 **`Embedding` 模型翻译、从向量数据库检索出 Top-K 条源文档之后，`Rerank` 重排序之前**会加一层 **`语义缓存（Semantic Cache）`**，第一次会把用户的问题翻译成**向量 V1 与答案**一起**存入缓存数据库 Redis 中**；下次用户再提问时，如果**用户的问题 => 命中缓存**则**直接返回答案**，不再使用 LLM 大模型。

3. **仅把 Top3~5 条最相关 Skill** 的 **正文 SOP（标准程序作业）动态注入**到 **LLM 大模型**的 **Token 上下文中**

4. 由 LLM 做**二次精准匹配**，匹配后再**触发对应的 Skill 技能执行任务**

![](media/Skills-向量化与RAG检索.png)

#### 4. 上下文与状态驱动激活

- **原理**：Agent **结合当前环境的上下文状态动态激活 Skill**。

  **示例**：

  - **文件类型感知**：

    ​	如果你当前打开并选中的是一个 `schema.py` 文件，Agent 的**内部状态指示器**会**提高 `db-migrate` 相关 Skill** 的**决策权重**。

  - **Hook 拦截**：在**执行 `git commit` 时**，**`preToolUse`** Hook **自动激活并调用 `code-review` 技能**进行**安全拦截**。

<img src="media/Skills-上下文与状态驱动激活原理.png" style="zoom:60%;" />

### 为什么有时候 Agent 会 “选错” Skill？

在实际工程开发中，Agent 加载错 Skill 通常是由于以下原因：

1. **Description 模糊或语义重叠**：
   - *坏示范*：Skill A 描述写“处理数据库相关事宜”，Skill B 描述写“操作数据库”。LLM **无法区分谁负责什么**。
   - *好示范*：Skill A 写“专用于 Alembic 变更脚本生成与安全执行”，Skill B 写“专用于数据库慢查询分析与索引优化”。
2. **缺乏触发边界（Negative Constraints）**：
   - 在 **Skill 的 `description` 描述里明确指出“何时不应该使用此技能”**，能**大幅提升 Agent 选对技能的准确率**。

## `Skills` 与 `Tool`、`MCP`、`Subagent` 的区别

> [!IMPORTANT]
>
> 这些概念经常被混在一起。
>
> 最简单的判断：
>
> - **Skills（技能）— “如何完成一类任务” 的可复用知识和流程**
> - **Tool（内部工具）/ MCP（外部工具服务） — “能调用什么”**
> - **SubAgent — “谁来做”**
>
> > **Skill 技能教 Agent 如何可靠地使用 Tool / MCP 工具**，而**Tool / MCP 工具**负责**提供实际能力**。

| 概念                                                         | 主要用途              | 是否可复用         | 是否携带文件   | 典型例子                                                 |
| ------------------------------------------------------------ | --------------------- | ------------------ | -------------- | -------------------------------------------------------- |
| **Prompt 提示词（基础）**                                    | **一次性指令**        | 否                 | 否             | “帮我写一个提交信息”                                     |
| **`AGENDS.md`、`CLAUDE.md`、<br />`SPEC/`、`docs/` 规范文档（SDD）** | **项目/全局工作契约** | 是，但偏长期规则   | 通常否         | 代码风格、权限、<br />沟通规则、<br />项目规范、技术准则 |
| **Skill 技能**                                               | **任务能力包**        | 是，可触发、可迭代 | 是             | PDF、CI 修复、<br />视频/图片生成                        |
| **Tool / MCP 工具**                                          | **实际外部能力接口**  | 是，偏操作能力     | 不负责教学流程 | GitHub、数据库...                                        |
| **Subagent 子代理**                                          | **独立上下文执行者**  | 按任务临时复用     | 由任务决定     | 并行调研、独立验证                                       |

# 使用 Skill（按需安装、审计与本地定制）

核心要点：**按需安装、审计与本地定制**。

> 使用别人提供的 Skill，第一步是**选清范围**。多 skill 仓库先**确认哪些功能匹配自己的工作流**，再**完整审计相关文件**；**边界不合适时，先改成本地版本再安装**。

## Skill 管理

- 查看和管理通过 `npx skills` (Agent Skills CLI) 安装的技能，主要分为 **命令行交互** 和 **直接管理本地目录** 两种方式：

### 本地存储位置

- Agent Skills 在本地作为**物理文件**（通常包含 `SKILL.md` 配置或脚本）**存储在固定的目录中**。

  可以选择直接删除、复制 Skill 文件夹。

| **作用域**          | **路径结构**                                                 |
| ------------------- | ------------------------------------------------------------ |
| **当前项目级**      | `./.agents/skills/`（或对应 Agent 专用目录如 `./.claude/skills/`） |
| **全局级 (Global)** | `~/.agents/skills/`（Windows 对应 `C:\Users\你的用户名\.agents\skills\`） |

> **提示**：**全局锁文件**保存在 **`~/.agents/.skill-lock.json`** 中。如果在 CLI 中遇到了“已删除但列表中仍然存在”的提示，可直接手动清空 `.agents/skills` 目录下的文件夹并刷新配置。

#### `.agents/skills` 和 `.claude/skills` 的设计

`npx skills`（skills.sh 工具）的设计：

- **`.agents/skills/`** 是 skills.sh 的**跨工具通用 skill 标准目录**——Antigravity、Codex、Cursor、Gemini CLI、GitHub Copilot 等 12+ 种 AI 工具都认这个目录。**真实内容装**在这里。

- **`.claude/skills/`** ：

  自动创建的 **symlink（系统链接）**，**指向 `.agents/skills/`**，目的**只是让 Claude Code 也能加载同一份 skill**。

##### 实际影响

- **不重复占磁盘、改一处两处自动同步**
- 如果只用 Claude Code，**`.agents/skills/` 是"源"，`.claude/skills/` 是"入口"**，**删掉任一方都会让 skill 失效**（删 `.agents` 则 symlink 变悬空；删 symlink 则 Claude Code 看不到）

### Skill CLI — 脚手架命令行工具

#### `npx skills` 命令：Skill 的"包管理器"

​	Vercel（Next.js 的母公司）提供了一个命令行工具 **`npx skills`**，可以把它理解为 **Skill 世界的 npm** —— 用来**搜索、安装、管理各种 Skill**。

##### 基本用法

```sh
# 搜索 Skill（按关键词）
$ npx skills find "react testing"

# 安装 Skill（从 GitHub 仓库）
# 安装仓库中的全部 Skill
$ npx skills add <owner/repo>           # 局部安装（指定项目可用，安装在 项目根目录/.claude/skills/）
$ npx skills add <owner/repo> -g        # 全局安装（所有项目可用，安装在 ~/.claude/skills/）

# 安装仓库中的指定 Skill
$ npx skills add <owner/repo>@<name>    # 局部安装（指定项目可用，安装在 项目根目录/.claude/skills/）
$ npx skills add <owner/repo>@<name> -g # 全局安装（所有项目可用，安装在 ~/.claude/skills/）
$ npx skills add <owner/repo> --skill <name>

# 列出已安装的 Skill
$ npx skills list    # 查看当前项目级 Skills
$ npx skills list -g # 查看全局 Skills 列表

# 卸载 Skill
# 卸载多个
$ npx skills remove
# 如果是全局技能
$ npx skills remove -g
# 单个卸载
$ npx skills remove vue-best-practices
# 卸载全部
$ npx skills remove --all

# 初始化（在当前项目创建 Skill 目录）
$ npx skills init

# 检查 Skill 技能更新
$ npx skills check

# 更新所有已安装的 Skill 技能
$ npx skill update
```

**支持的 AI 工具**：Claude Code、GitHub Copilot、Cursor、Qoder、OpenAI Codex、Cline、Windsurf 等多种 AI 编程工具。具体支持范围会随 CLI 版本变化，安装前以项目 README 为准。

搜索时可参考以下常见类别：

| 类别     | 示例查询关键词                           |
| -------- | ---------------------------------------- |
| Web 开发 | react, nextjs, typescript, css, tailwind |
| 测试     | testing, jest, playwright, e2e           |
| DevOps   | deploy, docker, kubernetes, ci-cd        |
| 文档     | docs, readme, changelog, api-docs        |
| 代码质量 | review, lint, refactor, best-practices   |
| 设计     | ui, ux, design-system, accessibility     |
| 效率提升 | workflow, automation, git                |

## 使用步骤

**如何判断一个已有 skill 或 skill 集合值不值得安装？**分为以下 3 个步骤：

### 1. 先选来源（用别人的成熟 Skill）

1. **GitHub**：找**官方仓库、一手仓库**和**社区集合**

   重点看**目录结构、最近更新、issue、README、安装方式**和**每个 Skill 的 `description`**，Star 只作为发现线索。

2. **Skills.sh（https://www.skills.sh/）**：按**名称、用途**和**仓库来源**发现**可安装 skills**，安装前先**列出仓库包含哪些 Skills**，再决定**是否只安装其中一部分**。

3. **SkillsMP（https://skillsmp.com/）**：作为**第三方目录**发现**更多候选**

   目录只解决发现问题，真正进入本地之前仍要**完整审计目标 skill 的说明、脚本、依赖**和**权限边界**。

4. ...

#### 官方与社区 Skill 资源

Skill 生态已经非常成熟，从 Anthropic 官方到头部大厂、再到社区开发者，已经沉淀了大量可直接使用的高质量 Skill。

- 学会**"找到好 Skill → 评估 → 安装 → 在此基础上定制"**，是比从头写更高效的路径。

##### 1. Anthropic 官方 Skill 库

> **仓库地址**：https://github.com/anthropics/skills

这是 Anthropic 官方维护的 Skill 库，**质量最高、最值得优先使用**。

官方对 Skill 的定义是：

*"Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks."* （Skill 是由指令、脚本和资源组成的文件夹，Claude 会动态加载它们以提升在专业任务上的表现。）

###### **官方 Skill 分类总览**

| 类别         | Skill 示例                                                   | 说明                                        |
| :----------- | :----------------------------------------------------------- | :------------------------------------------ |
| **文档处理** | `docx`、`pdf`、`pptx`、`xlsx`                                | 生成和处理 Office 文档、PDF，生产级质量     |
| **创意设计** | `algorithmic-art`、`canvas-design`、`slack-gif-creator`      | 生成算法艺术、设计画布、动图                |
| **开发技术** | `frontend-design`、`mcp-builder`、`webapp-testing`、<br />`artifacts-builder` | 前端设计、MCP Server 生成、Web 应用测试     |
| **企业沟通** | `brand-guidelines`、`internal-comms`                         | 品牌规范、内部沟通模板                      |
| **工具**     | `skill-creator`                                              | **用 AI 创建新 Skill 的 Skill（"元技能"）** |

###### **安装方式**

1. **使用 `npx skills` 命令（Vercel Skills CLI）**

   ```bash
   # 安装 Anthropic 官方全部 Skill（全局安装）
   $ npx skills add anthropics/skills -g
   
   # 只安装指定 Skill（推荐按需安装）
   $ npx skills add anthropics/skills@frontend-design -g
   $ npx skills add anthropics/skills@mcp-builder -g
   $ npx skills add anthropics/skills@skill-creator # 局部安装
   ```

   > **提示**：**`skill-creator`** 是一个非常有趣的**"元技能"** —— 它的功能是帮你**创建新的 Skill**。如果你刚开始学习 Skill 编写，可以先安装它，然后告诉 AI"帮我创建一个 XXX Skill"，它会按照**标准规范帮你生成 `SKILL.md` 和目录结构**。

2. **手动安装（不使用 CLI）**

   如果你不想用 `npx skills` 命令，也可以手动操作：

   ```bash
   # 克隆官方仓库到本地
   $ git clone https://github.com/anthropics/skills.git
   
   # 将需要的 Skill 目录复制到你的项目中
   $ cp -r skills/skills/frontend-design .claude/skills/
   ```

3. **直接下载 zip 包解压到 `.claude/skills/` 目录下**

##### 2. Vercel 官方 Skill 库

> **仓库地址**：https://github.com/vercel-labs/skills

Vercel（Next.js 的母公司）维护的 Skill 库，专注于 **React、Next.js、AI SDK、部署** 等前端生态。如果你用 Next.js 技术栈开发，这个库非常有价值。

###### **Vercel Skill 分类**

| 类别                | 覆盖内容                                     |
| :------------------ | :------------------------------------------- |
| **React / Next.js** | React 最佳实践、Next.js App Router、性能优化 |
| **AI SDK**          | Vercel AI SDK 集成、AI 应用开发              |
| **设计与 UI**       | 无障碍设计、高性能 UI 组件                   |
| **浏览器自动化**    | 浏览器交互自动化测试                         |
| **部署**            | Vercel 平台部署流程                          |
| **商业**            | 电商和支付体验                               |
| **工作流**          | 持久化、弹性工作流                           |
| **通用工具**        | **`find-skills`（搜索发现新 Skill）**        |

###### **安装方式（`npx skills`）**

```sh
# 安装 Vercel 全部 Skill
$ npx skills add vercel-labs/skills -g

# 安装 find-skills（推荐首先安装，用于搜索发现其他 Skill）
$ npx skills add vercel-labs/skills@find-skills -g -y

# 搜索 Skill（按关键词）
$ npx skills find "react testing"
```

> **提示**：
>
> ​	**`find-skills`** 是一个**"技能发现者" Skill** —— 当你**需要完成某个任务**但**不知道有没有现成的 Skill** 时，它会自动帮你搜索并**推荐最合适的 Skill**。
>
> ​	**强烈建议首先安装它**。

#### 社区 Skill 库

除了官方库，社区贡献了大量 Skill 资源：

##### 国外社区仓库

###### **精选 GitHub 仓库**

| 仓库                                 | Skill 数量 | 特色                               |
| :----------------------------------- | :--------- | :--------------------------------- |
| **ComposioHQ/awesome-claude-skills** | 127+       | 10大分类，含59个SaaS应用集成Skill  |
| **alirezarezvani/claude-skills**     | 235+       | 9大领域，含25个POWERFUL级高级Skill |
| **travisvn/awesome-claude-skills**   | 持续更新   | 精选列表，社区投票排名             |
| **glebis/claude-skills**             | 专项       | 专注特定工作流的高质量Skill        |

###### **安装社区 Skill**

```sh
# 从社区仓库安装
$ npx skills add alirezarezvani/claude-skills -g
$ npx skills add ComposioHQ/awesome-claude-skills -g

# 手动安装（克隆后复制需要的目录）
$ git clone https://github.com/alirezarezvani/claude-skills.git
$ cp -r claude-skills/engineering-team/frontend .claude/skills/
```

##### **国内大厂 Skill 库（ 国内用户推荐）**

国内头部科技公司也在积极拥抱 Skill 生态，维护了多个高质量的 Skill 库：

| 厂商                  | 仓库/平台                          | 特色 Skill                                                   | 说明                                                |
| :-------------------- | :--------------------------------- | :----------------------------------------------------------- | :-------------------------------------------------- |
| **字节跳动/火山引擎** | GitHub: bytedance/agentkit-samples | 联网搜索、文本转语音（TTS）、图像理解                        | 基于火山引擎 API，企业级 AgentKit 示例              |
| **科大讯飞**          | GitHub: iflytek/iFly-Skills        | 语音合成（TTS）、语音转写、PDF/图片OCR、发票OCR、机器翻译、文本校对 | 讯飞 AI 能力的 Skill 封装，语音和 OCR 最强          |
| **科大讯飞**          | GitHub: iflytek/skillhub           | 企业级 Skill 注册中心                                        | 私有部署的 Skill 商店，支持团队协作管理             |
| **阿里巴巴/通义灵码** | 通义灵码内置                       | 代码审查、日志分析、API 文档生成                             | 支持 SKILL.md 格式，可在 `~/.lingma/skills/` 自定义 |
| **腾讯/CodeBuddy**    | CodeBuddy Agent 平台               | 自定义 Skill 构建                                            | 支持 Skill 创建和集成，与腾讯云生态打通             |

示例：

```sh
# 科大讯飞 iFly-Skills（语音、OCR、翻译等 AI 能力）
$ git clone https://github.com/iflytek/iFly-Skills.git
$ cp -r iFly-Skills/ifly-pdf-image-ocr .claude/skills/
# 注意：需要在讯飞开放平台申请 API Key，配置 XFEI_APP_ID 等环境变量

# 字节跳动 AgentKit Samples
$ git clone https://github.com/bytedance/agentkit-samples.git
$ cp -r agentkit-samples/skills/byted-web-search .claude/skills/
# 注意：需要火山引擎 API Key
```

> **提示**：
>
> ​	国内大厂的 Skill 大多基于各自的云服务 API，使用前**需要注册对应平台并获取 API Key**。但它们在**中文处理、语音识别、OCR** 等方面的能力远超海外同类 Skill，非常适合国内开发者。

#### Skill 聚合平台

| 平台               | 地址                                              | Skill 数量 | 特色                            |
| :----------------- | :------------------------------------------------ | :--------- | :------------------------------ |
| **skills.sh**      | [https://skills.sh](https://skills.sh/)           | 48,000+    | Vercel 官方推荐的发现平台       |
| **SkillsMP**       | https://skillsmp.com/zh                           | 900,000+   | 最大的 Skill 市场，支持中文界面 |
| **AgentSkills.io** | [https://agentskills.io](https://agentskills.io/) | 开放标准   | Agent Skills 开放标准定义       |

在这些平台上，你可以按分类浏览、按关键词搜索，找到需要的 Skill 后一键安装。

> **提示**：SkillsMP **从 GitHub 上自动索引包含 SKILL.md 的仓库**，所以你**在 GitHub 上发布的 Skill 也可能被收录进去**。

#### Cursor 规则库 `.cursor/rules`

Cursor 使用 Rules 作为项目级 AI 行为规范。**旧版常见 `.cursorrules`，新版更推荐 `.cursor/rules/*.mdc`**。

- 它和 Skill 不完全相同，但都属于**“把经验写成可复用上下文”**的做法。

> [!IMPORTANT]
>
> 核心要点：**`.cursor/rules/*.mdc` 文件**是 Cursor IDE 的**项目级规则系统**，**应用于 Cursor 自带 Agent（Composer）**，用于在不同场景下指导 AI 的行为和代码生成。
>
> 注：在使用 Claude Code（或其他标签页/集成工具）时**不会生效**。

社区贡献了大量现成模板：

| 资源                    | 地址                                  | 说明                                               |
| :---------------------- | :------------------------------------ | :------------------------------------------------- |
| **cursor.directory**    | https://cursor.directory/             | 按技术栈分类的规则模板集合                         |
| **cursorrules.org**     | https://cursorrules.org/              | 可参考旧版规则写法，再迁移到 `.cursor/rules/*.mdc` |
| **awesome-cursorrules** | GitHub: PatrickJS/awesome-cursorrules | 社区精选规则合集                                   |

##### 语法

```css
---
# 元数据
description: "FastAPI 接口开发规范"			# 描述信息（作为索引）
globs: 										 # 文件匹配模式，指定规则适用的文件类型
  - "**/**/service.py"
  - "**/**/router.py"
  - "**/**/schema.py"
  - "**/**/repository.py"
  - "**/**/model.py"
  - "**/**/service.py"
alwaysApply: true 			# 是否自动应用 （true: 该规则始终自动应用到所有对话和代码生成中，false: 需手动触发）
---

...<正文>...
```

### 2. 选定范围再审计（查看是否符合工作流）

#### 常见 Skill 的类型分类

- 选题原则：**高频、易错、有固定资源、有验收标准**，四个条件**满足得越多，越值得做成 Skill**。

| 类型       | 描述           | 示例                           |
| :--------- | :------------- | :----------------------------- |
| 代码生成类 | 按模板生成代码 | React组件生成器、API端点生成器 |
| 工程流程类 | 执行标准化流程 | 项目初始化、CI/CD配置          |
| 质量保障类 | 代码审查与测试 | 安全审计Skill、代码审查Skill   |
| 文档生成类 | 自动生成文档   | API文档生成、变更日志生成      |
| 调试修复类 | 排查和修复问题 | 错误诊断Skill、性能调优Skill   |
| ...        |                |                                |

#### 核心步骤

1. 按真实任务、`description` 和目录**只选需要的 Skill**s；多 Skill 仓库不要把 `*` 当默认选项
2. 完整阅读**目标 Skill 的 `SKILL.md`、相关 `references`、`scripts`、`assets` 和依赖说明**
3. 检查**硬编码密钥、私有路径、上传日志、外部回传，以及删除文件、改全局配置、联网、读凭据**等风险
4. **确认触发条件、停止条件、示例**和**验证方式**没有明显错误；**边界不合适**就**先改再装**

#### 使用第三方 Skill 的安全评估

Skill 本质上是给 AI 的"操作指令"，某些**恶意 Skill 可能包含危险操作**。在使用任何第三方 Skill 之前，**必须进行安全评估**：

| 维度           | 检查项                                    | 举例                                     |
| :------------- | :---------------------------------------- | :--------------------------------------- |
| **安全性**     | 是否包含危险命令？是否会泄露敏感信息？    | 检查有无 `rm -rf`、`curl` 发送数据到外部 |
| **维护状态**   | 最近更新时间？作者是否活跃？              | 超过6个月未更新的慎用                    |
| **文档完整性** | `SKILL.md` 是否清晰？有无使用说明和示例？ | 缺少文档的 Skill 质量可能不高            |
| **兼容性**     | 是否与你使用的工具版本兼容？              | 检查 Frontmatter 中的 tools 字段         |
| **来源可信度** | 是官方/知名组织还是个人？Star 数？        | 优先选用官方库和高 Star 仓库             |

#### **最佳实践**

```css
# 1. 安装前先浏览 Skill 内容（不要盲目安装）
# 在 GitHub 上直接阅读 SKILL.md

# 2. 检查 scripts/ 目录中的脚本（如果有的话）
# 确保没有网络请求、文件删除等危险操作

# 3. 在测试项目中先试用，确认安全后再用于正式项目
```

> [!IMPORTANT]
>
> **注意**：**永远不要盲目使用来历不明的 Skill**。
>
> ​	安装前至少**通读一遍 `SKILL.md` 的内容和 `scripts/` 目录中的脚本代码**，确保**没有危险操作**。
>
> ​	**官方库（Anthropic、Vercel）优先，社区高 Star 仓库其次，个人仓库最后。**

### 3. 处理结果、本地修订

> 能复用也要先选清和审计。自己写或改 skill 的价值，不只是复用结构，更是把上下文负担、隐私、安全、触发边界和验收标准控制在自己能负责的范围内。

1. **审计通过，任务匹配，只安装需要的 Skill**，先在**低风险环境试用**

2. **结构好但边界不同**，先**删除风险内容、收窄触发范围**或**替换本地规则**，再安装自己的版本

3. 功能不匹配、触发模糊、脚本不可审、隐私或安全边界不清

4. **基于成熟模式定制**

   保留好结构，替换业务规则、私有资源、验收标准和语言偏好，避免无意义重写；没有必要原封不动安装

# 手动构建自己的 SKILL 完整流程

> Agents Skill 文档：https://agentskills.io/specification

## 什么时候用到 Skill（DRY 原则）？

> 观察日常使用 AI 时的重复行为：
>
> - 是否**经常给 AI 重复写 Prompt？**
> - **项目**是否有**固定的开发模式？**
> - 是否有**标准化的审查流程？**
> - ...

​	Skill 解决的是**同一类工作**每次都要**重复解释、重复纠错、重新找资料**的问题。当一个**工作流反复出现、容易漏步骤、需要固定资源或脚本**时，就**值得沉淀**为一个 **Skill** 用以**将来复用（自动化、标准化的工作流）**。

- 判断标准：

  **DRY原则（Don't Repeat Yourself 不要重复你自己的操作）**。

  **如果你已经第三次写同一段长 Prompt**、或者**不能让 LLM 大模型自由发挥（存在不确定性）**，通常该考虑 Skill 使用一个**规则**进行**约束**，让其**自动化、标准化**，确保**不出错、可复用**

![](media/Skill 的组成部分.png)

#### 适用场景

> 一句话：Skill 是给 Agent 的**可复用操作手册**和**工具包**，用来**减少重复解释、重复纠错**和**重复找资料**的步骤。

- **重复出现的工作流**

  例如每周报告、固定文件转换、CI 失败排查、设计实现检查。

- **有私有上下文的任务**

  例如内部 schema、团队规范、模板、常用脚本和验收标准。

## "元技能"

### `find-skills` — 查找可用 Skill

- 通常用于 **AI Agent 框架、MCP（Model Context Protocol）服务** 或 **自动化工具链** 中。

核心作用：**根据需求动态检索匹配的技能（Tools/Skills）**，避免一次性在上下文（Context）中加载过多的工具信息，从而节省 Token 并提升匹配准确度。

```bash
# 安装 find-skills（推荐首先安装，用于搜索发现其他 Skill）
$ npx skills add vercel-labs/skills@find-skills -g -y
```

##### 核心工作原理

在多技能 Agent 系统中，**`find-skills`** 通常作为**“元技能（Meta-Skill/Meta-Tool）”**运行：

1. **意图接收**：输入用户的任务描述（如“帮我将 JSON 转为 CSV”）。
2. **语义匹配**：`find-skills` 基于**向量相似度**或**关键词**在**技能库**中**查找关联技能**。
3. **返回定义**：返回**匹配到的 Skill 名称、作用描述**及**调用参数定义**（JSON Schema）。
4. **加载执行**：Agent 根据返回的 Skill 结构**发起真正的工具调用**。

#### 使用方式

##### `npx skills` CLI 命令（静态加载）

```bash
# 搜索 Skill（按关键词）
$ npx skills find "react testing"

# 指定最大返回数量（排名前 3 ）
$ npx skills find "github api" 2>&1 | head -60
```

结果：AI 会根据**按安装量排序返回匹配的 Skill 技能结果**，按需选择安装。

##### `/find-skills` AI 动态查找

```bash
# 基础用法：按意图或关键词查找技能
find-skills "处理 PDF 表格"

# 指定最大返回数量（排名前 3 ）
find-skills --query "github api" --top-k 3

# 按类别过滤技能
find-skills --category "data-processing"
```

结果：AI 会根据**按安装量排序返回匹配的 Skill 技能结果**，按需选择安装。

### `skill-creator` — Agent Skill 创建

核心概念：**`skill-creator`** 是 Authoropic **官方提供**的一个 **“Skill 的元技能”**。

核心作用：

​	可以使用 **`skill-creator`** 让 **AI** 帮你**自动创建一个新的 Skill**，**全程由 AI 撰写文档**，**只需给定** Skill 的**技能需求描述**即可。

- 相当于**请了一位 Skill 专家替你写"操作手册"**，也可以**自己手动编写，更可控**。

```bash
# Step 1：安装 skill-creator
$ npx skills add anthropics/skills@skill-creator -g
```

#### 构建 SKILL 的完整链路

- 可靠的 Skill 先来自**真实跑通过的链路**，再用 **AI 起草可审核的结构**。

  素材不是空想流程，而是工作过的线程、runbook、测试命令、评审规则和失败修复记录

> **把个人经验校准成可教学规则**：
>
> 1. **AI 生成草稿**官方文档支持用 `$skill-creator` 起步；但草稿不等于可用 skill，后面必须审核和验证。
> 2. **复用已有 skill**官方和一手仓库可作为高置信参考；GitHub star 只能作为发现线索，不能当作质量证明。
> 3. **真实链路提炼**“把工作过的线程、runbook、测试命令转成 skill”有官方支持；中文 workflow 审核是适合中文团队的实践。
> 4. **迭代但不过拟合**官方 eval 建议用真实 prompt、trace 和检查项防回归；单个失败不要直接写成狭窄特判。

![](media/构建 SKILL-完整链路.png)

#### 使用方式

> [!NOTE]
>
> 很多场景下，Skill 不必从空白文件手写，可以先用 `skill-creator` 这类 creator skill 生成结构化草稿。
>
> 注意：AI 生成只解决**“起草成本”**，不证明 Skill 准确、可用或符合要求；人的工作重点是提供**真实输入、审核逻辑、控制边界**并**验证效果**。
>
> > **用 `skill-creator` 时，人和 AI 分别负责什么？**
> >
> > - **你**负责**决策**：
> >
> >   - **任务边界**：什么请求应该触发，什么不该触发
> >   - **真实素材**：任务记录、输入样例、失败案例、已有脚本
> >   - **验收标准**：成功输出长什么样，必须验证什么
> >   - **风险边界**：哪些动作必须先问，哪些不能做
> >
> >   你给的是 **“真实工作流和判断标准”**。
> >
> > - **AI 负责生成**：
> >
> >   - 把流程整理成 `SKILL.md` 的可执行步骤
> >   - 把长资料拆到 `references/`，把重复操作建议脚本化
> >   - 生成触发描述、不触发条件、停止条件和输出模板
> >   - 根据审核和验证结果持续重写，保留可审查的迭代过程
> >
> >   AI 产出的是 **“可审查的 skill 草稿”**。

- 输入 `/skill-creator`

  ```markdown
  /skill-creator
  请根据下面这类真实任务，先提炼 workflow，再生成一个可安装的 skill。
  要求：
  1. 先输出中文 workflow 框架让我审核。
  2. 审核通过后再生成完整 skill 内容。
  3. 如果团队认为更利于模型理解，可把给模型读取的核心说明转成英文。
  4. 无论 skill 内部说明用什么语言，与用户交互和最终输出默认保持中文。
  5. 标出触发条件、不触发条件、安全停止条件和验证方式。
  6. 生成后先用 2-3 个真实 prompt 手工试跑；准备分享前再扩展到 10-20 个测试 prompt。
  ```

- 安装后，在 Claude Code 中**输入具体 Skill 技能的需求范围**：

  ```css
  > 用 skill-creator 帮我创建一个名为 weekly-report-generator 的技能。
  > 功能：每周自动扫描本周的 Git 提交记录和 TODO 变更，
  > 生成一份结构化的周报 Markdown 文件。
  > 需要的工具：Read、Glob、Bash（用于 git log）。
  ```

  > AI 生成承担 Markdown 草稿整理；workflow 成立性、验证结果和风险边界由人审核。

- Claude Code 会**根据 `skill-creator` 的规范，自动生成完整的 Skill 目录**：

  ```css
  预期输出：
  ~/.claude/skills/weekly-report-generator/
  ├── SKILL.md        # 包含 Frontmatter 元数据和详细执行步骤（正文）
  ├── scripts/
  │   └── collect-commits.sh   # 收集本周提交的脚本
  └── resources/
     └── template/
        └── weekly-report.md  # 周报模板
  ```

  > **提示**：**`skill-creator`** 会**交互式（Human-in-the-Loop）**地询问你一些问题（技能名称、触发词、执行步骤等），然后生成符合规范的 SKILL.md。**初学者强烈建议先用 skill-creator 生成 Skill，再根据需要手动调整**，比从零开始写效率高得多。

## 实战案例

### 前端组件

> 需求：每次创建新的 Vue/React组件时，需要**遵循统一**的**文件结构**和**编码规范**。
>
> 可以创建一个包含**Vue/React 模板**和**验证脚本**的**完整 Skill 包**。

#### 1. 创建 Skill 目录结构

```css
.claude/skills/vue-component-generator/    # Skill 根目录
├── SKILL.md                  	 # 核心指令文件
├── scripts/                  	 # 辅助脚本
│   └── validate.js              # 组件结构验证脚本
└── resources/                   # 配套资源
   ├── template/                 # 代码模板
   │   ├── index.vue.tpl     	 # 组件主文件模板
   │   ├── index.ts.tpl     	 # 逻辑文件模板
   │   └── {componentName}.test.tsx.tpl          # 测试文件模板
   └── examples/                 # 示例
      └── Button-example/        # 一个完整的示例组件供参考
       ├── index.vue     		 # 组件主文件模板
       ├── index.ts     		 # 逻辑文件模板
       ├── type.ts     			 # 类型定义文件模板
       ├── index.scss     		 # 样式文件模板
       └── Button.test.tsx       # 测试文件模板
```

#### 2. 编写 `SKILL.md`（核心指令）

- `.claude/skills/vue-component-generator/SKILL.md`

````markdown
---
name: vue-component
version: 1.0
description: 根据组件名称和功能描述生成一个符合项目规范、高内聚低耦合的Vue3组件文件集，包括TypeScript脚本定义文件、TypeScript类型定义文件、Vue3 setup 模板文件、scss UI样式文件、test.tsx 测试文件。当用户要求"创建Vue组件""新建组件""生成Vue组件"时，必须使用该技能。
trigger: ["创建Vue组件", "新建组件", "生成Vue组件"]
tools: ['typescript', 'vue']
metadata:
	author: huangkaijun
---

# Vue3 组件生成器（Vue Component Generator）

## 触发条件
当用户要求创建一个新的Vue组件时，必须使用该技能。

## 输入参数
- `componentName`（必填）: 组件名称（PascalCase 格式），例如 `Button`、`Input`。
- `description`（必填）：组件的功能描述，例如 `一个按钮组件`。
- `hasProp`（可选，默认 false）：是否包含 Props 及 Props 类型定义。
- `hasSlot`（可选，默认 false）：是否包含插槽及插槽类型定义（使用 `defineSlots`）。
- `hasState`（可选，默认 false）：是否包含响应式状态或 `defineModel` 状态双向绑定。
- `isFunctional`（可选，默认 false）：是否为纯展示型海量节点组件（强转为函数式组件）。


## 策略与决策树（文件生成判定）

在生成文件时，请先按以下决策链进行判断需要创建的文件集合：
1. **`types.ts` 类型定义文件**：
   - 仅当组件包含 `defineProps`、`defineEmits`、`defineModel` 或 `defineSlots` 时生成。
2. **`index.scss` 样式文件**：
   - 仅当组件有独立/复杂 UI 样式需求时生成；若样式极简或为纯函数式组件，可直接内联。
3. **`use{ComponentName}.ts` (Composable) 逻辑抽离文件**：
   - 当组件逻辑较复杂（预计逻辑代码超过 200 行）且未指定 `generic` 泛型时生成，用于封装 Composition API 逻辑。
4. **`index.ts` 入口文件**：
   - 默认**必须生成**，用于导出组件本身、导出组件类型（`export * from './types'`）以及聚合导出子组件（如 `Select.Option`）。


## 执行步骤
1. 在 `src/components/` 目录下创建以 `componentName` 命名的文件夹，例如：`src/components/Button/`。
2. 根据上述决策链，参考 `resources/template` 中的模板文件在目标目录下生成对应文件：
   - `index.vue` / `{componentName}.tsx`：Vue 3 Setup 单文件组件或 TSX 函数式组件。
   - `index.ts`：组件与类型的导出入口文件。
   - `types.ts`：（依据决策）TypeScript 类型定义与接口声明。
   - `index.scss`：（依据决策）Scss UI 样式文件。
   - `use{componentName}.ts`：（依据决策）大组件拆分出的组合式逻辑 Hook。
   - `{componentName}.test.tsx`：单元测试文件。

3. **代码规范指导**：
  - **命名**：组件名使用 PascalCase，Props 接口命名为 `{componentName}Props`。
  - **导出行规**：统一使用命名导出（Named Export），禁止默认导出（Default Export），规避命名冲突。
  - **Vue 语法糖**：优先使用 `<script setup lang="ts">`；若 `hasSlot=true` 使用 `defineSlots`；若含有状态双向绑定优先考虑 `defineModel()`。
  - **海量展示优化**：若 `isFunctional=true`，则使用 `(props, ctx) => VNode` 形式的 TSX 函数式组件生成。
  - **文档与注释**：为组件、Props 字段增加清晰的 JSDoc 注释。

4. **测试代码规范**：
   - 使用 `@testing-library/vue` 与 `@testing-library/user-event`。
   - 必须包含基础渲染测试（Render Test）及 Props/事件交互测试。

5. 创建完成后，可运行 `scripts/validate.js` 验证组件结构是否符合规范。


## 参考示例
参见 `resources/examples/Button-example/` 中的完整示例

## 示例

输入：
```json
{
  "componentName": "Button",
  "description": "一个按钮组件",
  "hasProp": true,
  "hasSlot": true,
  "hasState": true
}
```

预期输出文件：
- `src/components/Button/index.vue`
- `src/components/Button/index.ts`
- `src/components/Button/type.ts`
- `src/components/Button/index.scss`
- `src/components/Button/Button.test.tsx`


## 注意事项
- 请确保在执行该技能前，已经正确配置了项目目录结构和文件模板。
- 该技能生成的文件可能需要根据项目规范进行调整和优化。


## 边界与特殊场景处理（Edge Cases）

1. 泛型组件（Generic Component）：
  - 若组件使用了 <script setup lang="ts" generic="T">，严禁将逻辑抽离至外部 use{ComponentName}.ts，必须保持在 .vue 文件内部，以防止类型上下文丢失。

2. 命令式/编程式组件（如 Dialog / Toast）：
  - 无视代码量限制，必须生成 index.ts，并实现 createVNode + render 的动态挂载与销毁函数。

3. 复合组件（Compound Component）：
  - 包含子组件（如 Select 与 Option）时，index.ts 必须负责挂载与聚合导出，如：
  ```typescript
  import Main from './index.vue'
  import Option from './Option.vue'
  export const Select = Object.assign(Main, { Option })
  ```

4. 带有 CSS 变量绑定的组件：
  - 若 <style> 中使用了 v-bind()，不可降级或改写为纯函数式组件。
````

#### 3. 创建辅助脚本（`scripts/`）

- `.claude/skills/vue-component-generator/scripts/validate.js`

```javascript
// scripts/validate.js —— 验证组件目录结构是否完整
// AI 在执行 Skill 后可以运行此脚本进行自检

const fs = require("fs");
const path = require("path");

function validateComponent(componentName) {
  const dir = path.join("src/components", componentName);
  const requiredFiles = ["index.vue", "index.ts"];
  const missing = [];

  requiredFiles.forEach((file) => {
    if (!fs.existsSync(path.join(dir, file))) {
      missing.push(file);
    }
  });

  if (missing.length > 0) {
    console.error(` 组件 ${componentName} 缺少文件: ${missing.join(", ")}`);
    return false;
  }
  console.log(` 组件 ${componentName} 结构验证通过`);
  return true;
}

// 从命令行参数获取组件名
const componentName = process.argv[2];
if (!componentName) {
  console.error("用法: node validate.js <ComponentName>");
  process.exit(1);
}
validateComponent(componentName);
```

#### 4. 模板资源（`resources/`）

##### `template/` 代码模板

- `index.vue`

  ```vue
  <!--
    {{componentName}} 组件
    @description {{description}}
    @author {{author}}
  -->
  <script setup lang="ts">
  import { ref } from 'vue';
  
  // 1. 导入类型定义（对应决策树生成 types.ts 场景）
  import type { {{componentName}}Props, {{componentName}}Emits, {{componentName}}Slots } from './types';
  
  // 2. 导出/设置组件标识名称（Vue 3.3+ 内置语法）
  defineOptions({
    name: '{{componentName}}',
  });
  
  // 3. 定义 Props 及其默认值 (使用 Vue 3 的 withDefaults)
  const props = withDefaults(defineProps<{{componentName}}Props>(), {
    disabled: false,
  });
  
  // 4. 定义 Emits (Vue 3.3+ 泛型 Emits 语法)
  const emit = defineEmits<{{componentName}}Emits>();
  
  // 5. 双向绑定状态 (Vue 3.4+ defineModel 语法糖 - 根据 hasState 按需启用)
  // const modelValue = defineModel<string>({ default: '' });
  
  // 6. 定义 Slots 强类型提示 (Vue 3.3+ defineSlots 语法糖 - 根据 hasSlot 按需启用)
  defineSlots<{{componentName}}Slots>();
  
  // 7. 组件内部响应式逻辑
  const componentRef = ref<HTMLElement | null>(null);
  
  const handleClick = (event: MouseEvent) => {
    if (props.disabled) return;
    emit('click', event);
  };
  
  // 8. 显式暴露给外部组件调用的 API / DOM 引用
  defineExpose({
    element: componentRef,
  });
  </script>
  
  <template>
    <div
      ref="componentRef"
      class="v-{{kebabCase componentName}}"
      :class="{
        'is-disabled': props.disabled,
      }"
      @click="handleClick"
    >
      <!-- 前置/具名插槽 -->
      <span v-if="$slots.prefix" class="v-{{kebabCase componentName}}__prefix">
        <slot name="prefix" />
      </span>
  
      <!-- 主主体 / 默认插槽 -->
      <span class="v-{{kebabCase componentName}}__content">
        <slot />
      </span>
  
      <!-- 后置/具名插槽 -->
      <span v-if="$slots.suffix" class="v-{{kebabCase componentName}}__suffix">
        <slot name="suffix" />
      </span>
    </div>
  </template>
  
  <style lang="scss" scoped>
  /* 配合决策树：若生成了 index.scss 则在此引入，实现样式与结构解耦 */
  @use './index.scss';
  </style>
  ```

- `index.ts.tpl`

  ```ts
  /**
   * {{componentName}} 组件导出入口
   * @description {{description}}
   * @author {{author}}
   */
  
  import {{componentName}} from './index.vue';
  
  // 1. 导出组件（强制使用命名导出 Named Export）
  export { {{componentName}} };
  
  // 2. 导出类型定义（配合决策树：仅在生成了 types.ts 时暴露）
  export * from './types';
  
  /* =========================================================================
   * 复合组件 (Compound Component) 挂载参考（如：Select.Option）
   * 若包含子组件，取消下段注释并替换为实际的子组件路径：
   *
   * import {{componentName}}Option from './Option.vue';
   *
   * export const {{componentName}}WithSub = Object.assign({{componentName}}, {
   *   Option: {{componentName}}Option,
   * });
   * ========================================================================= */
  ```

- `{componentName}.test.tsx.tpl`：

  ```typescript
  import { render, screen } from '@testing-library/vue';
  import userEvent from '@testing-library/user-event';
  import { describe, it, expect, vi } from 'vitest';
  import { {{componentName}} } from './index';
  
  describe('{{componentName}} 组件单元测试', () => {
    /**
     * 1. 基础渲染测试 (Render Test)
     */
    it('应当能够正常渲染基础内容', () => {
      render(() => (
        <{{componentName}}>
          <span>测试内容</span>
        </{{componentName}}>
      ));
  
      // 断言 DOM 元素正确显示
      expect(screen.getByText('测试内容')).toBeInTheDocument();
    });
  
    /**
     * 2. Props 传递与响应测试 (Props Test)
     */
    it('应当正确接收并渲染传入的 Props', () => {
      const testTitle = '自定义标题';
  
      render(() => (
        <{{componentName}} title={testTitle} disabled={true} />
      ));
  
      // 校验属性传递后的呈现
      const element = screen.getByText(testTitle);
      expect(element).toBeInTheDocument();
      // 假设组件设置了 disabled 属性在 DOM 表现上
      expect(element.closest('button') || element).toHaveAttribute('disabled');
    });
  
    /**
     * 3. 用户交互与事件触发测试 (Event Test)
     */
    it('应当能正常触发点击交互与 emit 事件', async () => {
      const handleClick = vi.fn();
      const user = userEvent.setup();
  
      render(() => (
        <{{componentName}} onClick={handleClick}>
          可点击区域
        </{{componentName}}>
      ));
  
      const clickableElement = screen.getByText('可点击区域');
      
      // 模拟真实用户点击
      await user.click(clickableElement);
  
      // 断言事件回调函数被调用了一次
      expect(handleClick).toHaveBeenCalledTimes(1);
    });
  
    /**
     * 4. 具名与作用域插槽测试 (Slots Test)
     */
    it('应当支持渲染自定义插槽 (Slots)', () => {
      render(() => (
        <{{componentName}}
          v-slots={{
            default: () => <span>默认插槽内容</span>,
            prefix: () => <i data-testid="prefix-icon">图标插槽</i>,
          }}
        />
      ));
  
      expect(screen.getByText('默认插槽内容')).toBeInTheDocument();
      expect(screen.getByTestId('prefix-icon')).toBeInTheDocument();
    });
  });
  ```

##### `examples/` 参考示例

- 一个真实的模板组件文件集案例

```css
examples/                 		 # 示例
   └── Button-example/           # 一个完整的示例组件供参考
       ├── index.vue     		 # 组件主文件模板
       ├── index.ts     		 # 逻辑文件模板
       ├── type.ts     			 # 类型定义文件模板
       ├── index.scss     		 # 样式文件模板
       └── Button.test.tsx       # 测试文件模板
```

#### 5. 在 `CLAUDE.md` 中引用此 Skill

在**项目级的 `CLAUDE.md` 文件中添加 SKILL 的引用**：

```markdown
## 可用 Skills
- 创建 React 组件时，请读取 `.claude/skills/vue-component-generator/SKILL.md` 并严格遵循其中的规范
```

#### 6. 使用 Skill

在 Claude Code 中输入：

```css
请按照 Vue 组件生成器 SKILL 的规范，创建一个 BookCard 组件。

组件功能：展示单个书本的卡片，显式标题、URL、描述、标签列表等信息

需要 Props，不需要 State 状态管理
```

Claude Code 会**按照 Skill 定义的规范，参考模板文件，自动创建所有文件**。完成后还可以**运行验证脚本确认组件结构**：

```bash
$ node .claude/skills/vue-component-generator/scripts/validate.js BookmarkCard
# 组件 BookmarkCard 结构验证通过
```

Vue 组件 SKILL  生成后的组件目录结构：

![](media/Vue 组件SKILL生成后的目录结构.png)

### 后端业务模块

> 需求：每次创建新的 FastAPI 业务模块时，需要**遵循统一**的**文件结构**和**编码规范（DDD 领域驱动设计）**。
>
> 可以创建一个包含**DDD 设计模式**和**验证脚本**的**完整 Skill 包**。

#### 1. 创建 Skill 目录结构

```css
.claude/skills/python-fastapi-ddd-generator/    # Skill 根目录
├── SKILL.md                  	 # 核心指令文件
├── scripts/                  	 # 辅助脚本
│   └── inject_router.js         # 在构建 FastAPI 业务模块完成后，自动注入路由到 main.py 中，也支持手动 CLI 注入
└── resources/                   # 配套资源
   ├── template/                 # 代码模板
   │   ├── __init__.py.tpl     	 # 模块导出文件模板
   │   ├── model.py.tpl     	 # DTO / SQLAlchemy ORM 模型模板
   │   ├── schema.py.tpl     	 # Pydantic V2 模型模板
   │   ├── repository.py.tpl     # 数据持久层/访问层模板
   │   ├── services.py.tpl     	 # 领域逻辑与核心业务服务层模板
   │   └── router.py.tpl     	 # 表现层/路由层模板
   └── examples/                 # 示例
      └── response-format/       # 成功/失败响应结果示例
       ├── success.json     	 # 成功响应结果示例
       ├── fail.json     		 # 失败响应结果示例
      └── user_example/          # 一个完整的示例组件供参考
       ├── __init__.py.tpl     	 # 模块导出文件示例
       ├── model.py     	 	 # DTO / SQLAlchemy ORM 模型示例
       ├── schema.py     	 	 # Pydantic V2 模型示例
       ├── repository.py     	 # 数据持久层/访问层示例
       ├── services.py     		 # 领域逻辑与核心业务服务层示例
       └── router.py     	 	 # 表现层/路由层示例
```

#### 2. 编写 `SKILL.md`（核心指令）

- `.claude/skills/python-fastapi-ddd-generator/SKILL.md`

````markdown
---
name: python-fastapi-ddd-generator
description: 根据实体名称和字段定义，按照 DDD（领域驱动设计）轻量级分层架构生成规范的 Python FastAPI CRUD 后端API接口模块文件集，包括 Model（Entities 表实体）、Schema（DTO 模型对象）、Repository（数据访问层）、Service（业务逻辑层）、Router（路由层）。
trigger: ['CRUD 构建', '后端API 接口模块生成', "创建FastAPI模块", "生成DDD接口", "新建FastAPI CRUD", "生成FastAPI路由"]
tools: ['python', 'fastapi']
metadata:
	author: huangkaijun
---


# FastAPI DDD 模块生成器（FastAPI DDD Generator）

## 触发条件
当用户要求创建一个新的 FastAPI 业务模块、生成对应的 CRUD API 端点接口时，必须使用本技能以 DDD 设计模式构建。

## 输入参数
- `entity_name`（必填）：实体/模块名称（snake_case 格式），例如 `user`、`order` 等。
- `fields`（必填）：实体字段定义列表，包含字段名、类型、描述、是否必填、是否唯一、是否主外键、是否有检查约束、是否有默认值等属性。例如: `[{"name": "username": "type": "str", "description":"用户名", "required": true, "unique": true, "primary_key": false, "check": false, "default": null}, {"name": "password", "type": "str", "description": "密码", "required": true, "unique": false, "primary_key": false, "check": false, "default": null}]`
- `hasPagination`（可选，默认 true）：是否生成分页查询支持
- `hasSoftDelete`（可选，默认 false）：是否启用软删除功能（包含 `is_deleted` 字段及逻辑）
- `isAsync`（可选，默认 true）：是否使用异步数据库驱动（SQLModel，AsyncSession）

## 策略与决策树
为保证高内聚、低耦合，本技能将按照 DDD 轻量级分层架构生成规范的 Python FastAPI CRUD 后端API接口，每个模块都需要在 `src/{entity_name_snake}/` 模块目录下生成独立的文件集：
```text
src/{entity_name_snake}/
├── __init__.py     # 模块导出与注册入口
├── model.py        # Domain Entity / SQLModel ORM 模型层
├── schema.py       # Pydantic V2 DTO 层（Create/Out/Update/Response/Filter 模型）
├── repository.py   # 数据持久化/访问层，包含基础的表 CRUD 操作（Abstract & Concrete Repository）
├── service.py      # 领域业务逻辑与应用服务层，包含业务规则与校验（Business Logic & Use Cases）         
└── router.py       # 表现层/API 路由层，包含 HTTP API 端点定义与请求处理（FastAPI Endpoints & HTTP 响应）
```


### 分层判定规则
1. `model.py` （SQLModel ORM / 数据表模型层）
  - 继承项目统一的 `SQLModel, table=True`
  - 若 `hasSoftDelete` 为 `true`，则包含 `is_deleted` 字段与默认过滤条件

2. `schema.py` （DTO 数据传输对象 /  Pydantic V2 模型层）
  - 所有 Pydantic 模型都继承项目统一的 `BaseModel`，若存在重复字段，可创建一个基类用以选择性继承
  - 必须包含：`{Entity}Base`、`{Entity}Create`、`{Entity}Update`、`{Entity}Out`、`{Entity}Response` 等模型
    - `{Entity}Response`：API 响应模型，包含 `{code,message,data: {Entity}Out | None | PaginatedResponse[{Entity}Out]}` 结构
  - 若 `hasPagination=true`：额外生成 `{Entity}Filter` 与 `PaginatedResponse[{Entity}Response]`。


3. `repository.py` （数据持久化/访问层）
  - 包含 `BaseRepository` 与 `{Entity}Repository` 两个类
  - `BaseRepository`：抽象基类，包含基础的 CRUD 操作，如 `create`、`get`、`update`、`delete`、`list` 等，并使用 `@abstractmethod` 装饰器进行抽象
  - `{Entity}Repository`：具体实现类，包含对数据库表的 CRUD 操作
  - 边界情况：
    - 严格禁止包含任何与 HTTP/FastAPI 相关的代码（如 HTTPException、Request）。

4. `service.py` （领域业务逻辑与应用服务层）
  - 创建 `{Entity}Service`：业务逻辑实现类，包含业务规则与校验，如 `create`、`get`、`update`、`delete`、`list` 等
  - 业务规范：
    - 负责业务契约、事务控制、重名检查、状态校验、跨领域协调等核心功能，抛出领域异常（Domain Exception），而非 HTTP 异常（HTTP Exception）

5. `router.py` （表现层/API 路由层）
  - 创建 `{Entity}Router`：路由定义类，包含 HTTP API 端点定义与请求处理，如 `create`、`get`、`update`、`delete`、`list` 等
  - 业务规范：
    - 负责 HTTP 请求解析、依赖注入（Depends）、状态码映射（如 201 Created）及捕获领域异常转换为 HTTPException
    - 统一返回的 API 响应参考：
      - 成功响应： `resources/example/response-format/success.json`
      - 失败响应： `resources/example/response-format/fail.json`


## 执行步骤

1. 将 entityName 转换为 snake_case（如 user_profile）用于文件名、数据库表名、路由前缀。
2. 在 `src/{entity_name_snake}/` 目录下依次生成 `model.py`、`schema.py`、`repository.py`、`service.py`、`router.py` 文件。
3. 在 `src/{entity_name_snake}/` 目录下生成 `__init__.py` 文件，用于标识该目录为 Python 包。
4. 遵循 Python 3.10+ / Pydantic v2 / SQLModel 最新最佳实践注入代码。
5. 在 `src/main.py` 文件中注册路由，并确保代码风格与项目规范一致。
6. 在 `src/tests/conftest.py`、`src/tests/test_{entity_name_snake}.py` 文件中添加 1~5个 测试用例，并运行单元测试、回归测试，全部通过才算合格。

## 代码规范
可参考 `src/example/user-example/` 目录下示例代码，确保代码风格与项目规范一致。

1. `model.py` （SQLModel ORM / 数据表模型层）
  - 关于表信息：
    - ____tablename__ = 表名与 `entity_name` 实体名一致
    - __table_args__ = 表定义参数，包含 `comment` 表注释、`schema` 所属模式（默认 `public`）、`extend_existing=True` 是否允许覆盖现有表等参数
  - 字段信息规范：
    - 所有必要字段都需要使用 Field() 函数来包装，并设定 comment 字段注释
    - 主键字段：需设置 `primary_key=True`，并使用 `UUID` 作为默认值，数据库侧使用 `server_default: text("gen_random_uuid()")`。
    - 时间字段：需使用 timezone.UTC 带时区信息，以避免时区问题，同时，`update_at` 字段需设置为 `onupdate` 自动更新，设置数据库侧默认值 `CURRENT_TIMESTAMP`。
    - 唯一约束、外键约束、检查约束等，需在 `__table_args__` 中定义，并使用 `UniqueConstraint`、`ForeignKeyConstraint`、`CheckConstraint` 等函数构建为一个遵循规范命名约束（例如 `uix_email`）
  - 若 `hasSoftDelete` 为 `true`，则包含 `is_deleted` 字段与默认过滤条件

2. `schema.py` （DTO 数据传输对象 /  Pydantic V2 模型层）
  - 所有 Pydantic 模型都继承项目统一的 `BaseModel`（包含 `id`、`created_at`、`update_at`），若存在重复字段，可创建一个基类用以选择性继承
  - 使用 Pydantic v2 语法（使用 model_config = ConfigDict(from_attributes=True)）配置，以支持 `@field_serializer` 装饰器
  - 明确区分请求入参（Create/Update）与响应出参（Response），不泄露敏感字段（如密码哈希）
  - 字段信息规范：
    - 所有必要字段都需要使用 Field() 函数来包装，并设定 description 字段描述，以支持 Swagger 文档生成
    - 日期、时间、UUID 字段：使用 `default_factory` 设置动态默认值，以避免 Pydantic 校验错误
    - 字段校验：使用 `min_length`、`max_length` 等校验器，并使用 `gt`、`ge`、`lt`、`le` 等比较器，以支持数据校验，当有 `email`、`phone` 等字段时，需使用 `pattern` 校验器
    - 字段脱敏：对密码、邮箱、手机号、身份证号等敏感信息字段，使用 `@field_serializer` 进行脱敏处理（仅限于 `{Entity}Out` 模型）
    - 字段格式化：对日期、时间等字段，使用 `@field_serializer` 进行格式化处理，采用 "%Y-%m-%d %H:%M:%S"（仅限于 `{Entity}Out` 模型）
  - 所有 Pydantic 模型都需要加上 `model_config = {"from_attributes": True}`，用于序列化

3. `repository.py` （数据持久化/访问层）
    - 业务规范：
      - 继承 `BaseRepository`，并实现具体的 CRUD 操作，同时，若 `hasSoftDelete` 为 `true`，则需实现 `soft_delete` 方法，返回 ORM 对象
      - 接收 `AsyncSession` 全局单例依赖注入，主要负责与数据库进行交互，调用 ORM 层的 CRUD 操作，并完成事务控制、ORM -> DTO 转换等
      示例结构：
      ```text
      class UserRepository(BaseRepository):
          def __init__(self, session: AsyncSession):
              super().__init__(session, User)
      
          async def create(self, data: UserCreate):
              user = User(**data.model_dump())
              self.session.add(user)
              await self.session.commit()
              await self.session.refresh(user)
              return user
      
          async def get(self, id: UUID):
              user = await self.session.get(User, id)
              return user
      ```
      - 数据操作：
        - 数据查询：尽量使用 `session.get()`、`session.execute`，避免传入 `text()` SQL 语句，以避免 SQL 注入风险
        - 数据操作：
          - 数据插入：使用 `session.add()`、`session.commit()`，并使用 `session.refresh()` 刷新对象，以获取自增主键值
          - 数据更新：使用 ORM 对象更新，并使用 `session.commit()` 提交事务
          - 数据删除：使用 `session.delete()`、`session.commit()`，并使用 `session.refresh()` 刷新对象，以获取删除状态
        以上操作，需使用 `try...except...finally` 语句进行异常捕获与事务回滚，并使用 `logger` 记录操作日志
    - 边界情况：
      - 严格禁止包含任何与 HTTP/FastAPI 相关的代码（如 HTTPException、Request）。

4. `service.py` （领域业务逻辑与应用服务层）
  - 依赖 Repository 实例，提供干净的 API 供 Router 调用。
  示例结构：
  ```text
  class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo

    async def create_user(self, dto: UserCreate) -> User:
        if await self.repo.get_by_username(dto.username):
            raise UserAlreadyExistsException("用户名已存在")
        return await self.repo.create(dto)
  ```
  - 业务规范：
    - 负责业务契约、事务控制、规则校验等核心功能，抛出领域异常（Domain Exception），而非 HTTP 异常（HTTP Exception）
    - 接收 `repository` 实例、主要负责与 `repository` 层进行交互，调用 `repository` 层的 CRUD 操作，并完成业务逻辑处理、事务控制、ORM -> DTO 转换等

5. `router.py` （表现层/API 路由层）
  - 明确使用 FastAPI 原生 router = APIRouter(...) + 函数 Endpoint 模式
  - 包含 HTTP API 端点定义与请求处理，如 `create`、`get`、`update`、`delete`、`list` 等
  - 将 `service` 层抽离成一个全局依赖（Depends），并注入到路由函数中，调用 `service` 层的接口，并完成 DTO -> Response -> Python 字典 返回给客户端、HTTP 响应处理等
  - 业务规范：
    - 负责 HTTP 请求解析、依赖注入（Annotated[<类型>, Depends()]）、状态码映射（如 201 Created）及捕获领域异常转换为 HTTPException
    - 使用 APIRouter(prefix="/{entity_name_snake}s", tags=["{Entity}"])。
    - 使用 Depends 完成 Service / Repository 的链式注入。
    - 返回类型标注显式使用 response_model={Entity}Response 或 status_code=status.HTTP_201_CREATED。

6. `__init__.py` （初始化文件）
  - 明确要求导出 router，这样在主入口 src/main.py 中注册路由时会非常优雅：
  ```python
  from .router import router
  __all__ = ["user_router"]
  ```


## 边界与特殊场景处理（Edge Cases）
1. 唯一性冲突 (Unique Constraint)：
  - 数据库底层抛出 IntegrityError 时，必须在 Repository 或 Service 层捕获并转译为自定义的 DuplicateEntityError，严禁直接暴露原始 SQL 报错给前端。

2. 多对一 / 一对多关系：
- 若实体包含关联关系（如 User -> Order），schemas.py 中应提供轻量级 Response 嵌套，并在 Repository 查询时配合 selectinload / joinedload 避免 N+1 查询问题。

3. 软删除模式 (hasSoftDelete=true)：
- Repository 的 delete 方法变为将 is_deleted = True，且所有 get / list 方法默认追加 .where(Model.is_deleted == False) 过滤条件。

4. 事务跨 Repository 操作：
- 涉及多表更新时，Session 事务统一在 Service 层通过上下文或 session.commit() 控制，保持操作的原子性。
````

#### 3. 创建辅助脚本（`scripts/`）

- `.claude/skills/python-fastapi-ddd-generator/scripts/inject_router.py`

```javascript
#!/usr/bin/env python3
"""路由注入脚本：新建业务模块后，将其路由自动注册到 src/main.py。

用法：
    python scripts/inject_router.py <entity_name> [--dry-run]

示例：
    python scripts/inject_router.py user
    python scripts/inject_router.py order_item --dry-run

行为：
    - 在 src/main.py 的 src 导入区追加 `from src.{entity} import {entity}_router`
    - 在路由注册区追加 `app.include_router({entity}_router)`
    - 幂等：重复运行不会重复注入
"""
import argparse
import difflib
import re
import sys
from pathlib import Path

SCRIPT_DIR = Path(__file__).resolve().parent
PROJECT_DIR = SCRIPT_DIR.parent
MAIN_PY = PROJECT_DIR / "src" / "main.py"

# 路由注册区标记注释，用于定位 include_router 的插入位置
REGISTER_MARKER = "# ===== 业务路由注册（由 scripts/inject_router.py 维护）====="
SNAKE_RE = re.compile(r"[a-z][a-z0-9_]*")


def to_snake_case(name: str) -> str:
    """将驼峰 / 空格 / 连字符命名规范为 snake_case。"""
    name = re.sub(r"([a-z0-9])([A-Z])", r"\1_\2", name)
    name = re.sub(r"[\s\-]+", "_", name)
    return name.strip("_").lower()


def build_lines(snake: str) -> tuple[str, str]:
    """返回 (import 行, include_router 行)。"""
    router_var = f"{snake}_router"
    return f"from src.{snake} import {router_var}", f"app.include_router({router_var})"


def insert_import(content: str, import_line: str) -> str:
    """在所有 import 之后插入 import 行，保持本地导入分组靠后。"""
    lines = content.splitlines()
    insert_at = 0
    for idx, line in enumerate(lines):
        if line.startswith(("import ", "from ")):
            insert_at = idx + 1
    lines.insert(insert_at, import_line)
    return "\n".join(lines) + "\n"


def insert_register(content: str, include_line: str) -> str:
    """在路由注册区追加 include_router 行；无注册区则新建。"""
    lines = content.splitlines()
    marker_idx = -1
    for idx, line in enumerate(lines):
        if line.strip() == REGISTER_MARKER:
            marker_idx = idx
            break

    if marker_idx == -1:
        return content.rstrip() + "\n\n" + REGISTER_MARKER + "\n" + include_line + "\n"

    insert_at = marker_idx + 1
    for idx in range(marker_idx + 1, len(lines)):
        if lines[idx].strip().startswith("app.include_router("):
            insert_at = idx + 1
    lines.insert(insert_at, include_line)
    return "\n".join(lines) + "\n"


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="将业务模块路由注入 src/main.py")
    parser.add_argument("entity_name", help="实体 / 模块名（snake_case）")
    parser.add_argument("--dry-run", action="store_true", help="只预览改动，不写文件")
    args = parser.parse_args(argv)

    if not MAIN_PY.exists():
        print(f"❌ 未找到主入口文件：{MAIN_PY}", file=sys.stderr)
        return 1

    snake = to_snake_case(args.entity_name)
    if not SNAKE_RE.fullmatch(snake):
        print(f"❌ 非法模块名：{args.entity_name!r} → {snake!r}", file=sys.stderr)
        return 1

    import_line, include_line = build_lines(snake)
    content = MAIN_PY.read_text(encoding="utf-8")

    # 幂等：已注入则跳过
    if import_line in content or include_line in content:
        print(f"⚠️ 路由 `{snake}` 已注入，跳过。")
        return 0

    new_content = insert_register(insert_import(content, import_line), include_line)

    if args.dry_run:
        diff = difflib.unified_diff(
            content.splitlines(keepends=True),
            new_content.splitlines(keepends=True),
            fromfile=str(MAIN_PY),
            tofile=str(MAIN_PY),
        )
        sys.stdout.writelines(diff)
        return 0

    MAIN_PY.write_text(new_content, encoding="utf-8", newline="\n")
    print(f"✅ 已注入路由：{include_line}")
    print(f"   导入：{import_line}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

#### 4. 模板资源（`resources/`）

##### `template/` 代码模板

- `__init__.py.ypl`

  ```python
  """${EntityName} 模块导出入口
  
  占位符说明：
    ${entity_name}  snake_case 实体名（如 user）
  """
  from .router import router as ${entity_name}_router
  
  __all__ = ["${entity_name}_router"]
  ```

- `model.py.ypl`

  ```python
  """${EntityName} 实体模型 — SQLModel ORM 层
  
  占位符说明：
    ${EntityName}         PascalCase 类名（如 User）
    ${entity_name}        snake_case 实体名（如 user）
    ${entity_cn}          中文名（如 用户）
    ${table_name}         数据库表名（如 user）
    ${table_constraints}  __table_args__ 中的约束声明（按 fields 的 unique/fk/check 生成）
    ${model_fields}       业务字段定义区（按 fields 参数生成，保留 Field() 包装与 comment）
  """
  import uuid
  
  from datetime import datetime
  from typing import ClassVar
  from sqlalchemy import text
  from sqlmodel import SQLModel, Field, UniqueConstraint
  
  
  class ${EntityName}(SQLModel, table=True):
      __tablename__: ClassVar[str] = "${table_name}"
      __table_args__ = (
          # ===== 约束声明（按 fields 参数生成，例如）=====
          # UniqueConstraint("username", name="uix_username"),
  ${table_constraints}
          {"comment": "${entity_cn}表", "schema": "public", "extend_existing": True},
      )
  
      id: uuid.UUID = Field(
          default=None,
          primary_key=True,
          nullable=False,
          sa_column_kwargs={
              "server_default": text("gen_random_uuid()"),
              "comment": "${EntityName}ID",
          },
      )
  
      # ===== 业务字段（按 fields 参数生成，保留 Field() 包装与 comment）=====
  ${model_fields}
  
      is_deleted: bool = Field(
          default=False,
          sa_column_kwargs={
              "comment": "软删除标志: True-已删除, False-未删除",
          },
      )
  
      created_at: datetime = Field(
          sa_column_kwargs={
              "server_default": text("CURRENT_TIMESTAMP"),
              "comment": "创建时间",
          },
      )
  
      updated_at: datetime = Field(
          sa_column_kwargs={
              "server_default": text("CURRENT_TIMESTAMP"),
              "onupdate": text("CURRENT_TIMESTAMP"),
              "comment": "更新时间",
          },
      )
  
  ```

- `schema.py.tpl`：

  ```python
  """${EntityName} DTO — Pydantic V2 模型层
  
  占位符说明：
    ${EntityName}            PascalCase 类名（如 User）
    ${schema_base_fields}    {Entity}Base 字段（含 Field 校验与 description）
    ${schema_create_fields}  {Entity}Create 字段（在 Base 基础上新增，如 password）
    ${schema_update_fields}  {Entity}Update 字段（全可选）
    ${schema_filter_fields}  {Entity}Filter 字段（筛选 + 分页 page/size）
    ${schema_out_fields}     {Entity}Out 字段（id + created_at + updated_at）
    ${schema_serializers}    脱敏 / 格式化 field_serializer 方法
  """
  import uuid
  
  from datetime import datetime
  from typing import Generic, Sequence, TypeVar
  from pydantic import (
      BaseModel as PydanticBaseModel,
      ConfigDict,
      Field,
      EmailStr,
      field_serializer,
  )
  
  T = TypeVar("T")
  
  
  class BaseModel(PydanticBaseModel):
      model_config = ConfigDict(from_attributes=True)
  
  
  class PaginatedResponse(BaseModel, Generic[T]):
      items: Sequence[T] | T | None = Field(..., description="数据列表")
      total: int = Field(..., description="总记录数")
      page: int = Field(..., description="当前页码")
      size: int = Field(..., description="每页显示条数")
  
  
  class ${EntityName}Base(BaseModel):
  ${schema_base_fields}
  
  
  class ${EntityName}Create(${EntityName}Base):
  ${schema_create_fields}
  
  
  class ${EntityName}Update(BaseModel):
  ${schema_update_fields}
  
  
  class ${EntityName}Filter(BaseModel):
  ${schema_filter_fields}
      page: int = Field(1, ge=1, description="当前页码")
      size: int = Field(10, ge=1, le=100, description="每页显示条数")
  
  
  class ${EntityName}Out(${EntityName}Base):
  ${schema_out_fields}
  
  ${schema_serializers}
  
      model_config = {"from_attributes": True}
  
  
  class ${EntityName}Response(BaseModel, Generic[T]):
      code: int = Field(200, description="响应状态码")
      message: str = Field("success", description="响应提示信息")
      data: Sequence[T] | T | None = Field(None, description="响应体数据")
  
      model_config = {"from_attributes": True}
  
  ```

- `repository.py.tpl`：

  ```python
  """${EntityName} 数据访问层 — Abstract & Concrete Repository
  
  占位符说明：
    ${EntityName}                   PascalCase 类名（如 User）
    ${entity_name}                  snake_case 实体名（如 user）
    ${entity_cn}                    中文名（如 用户）
    ${repository_unique_queries}    唯一性查询方法 get_by_xxx（按 fields 的 unique 字段生成）
    ${repository_filters}           列表筛选条件（按 fields 的 filter 字段生成）
  """
  import logging
  
  from abc import ABC, abstractmethod
  from typing import Sequence
  from uuid import UUID
  from sqlalchemy.ext.asyncio import AsyncSession
  from sqlmodel import select, func, col
  
  from .model import ${EntityName}
  from .schema import ${EntityName}Create, ${EntityName}Update, ${EntityName}Filter
  
  logger = logging.getLogger(__name__)
  
  
  class BaseRepository(ABC):
      def __init__(self, session: AsyncSession, model_cls):
          self.session = session
          self.model_cls = model_cls
  
      @abstractmethod
      async def create(self, obj_in):
          pass
  
      @abstractmethod
      async def get(self, id: UUID):
          pass
  
  
  class ${EntityName}Repository(BaseRepository):
      def __init__(self, session: AsyncSession):
          super().__init__(session, ${EntityName})
  
      async def create(self, data: ${EntityName}Create) -> ${EntityName}:
          try:
              entity = ${EntityName}(**data.model_dump())
              self.session.add(entity)
              await self.session.commit()
              await self.session.refresh(entity)
              return entity
          except Exception as e:
              await self.session.rollback()
              logger.exception(f"[${EntityName}Repository] 创建${entity_cn}失败: {e}", exc_info=True)
              raise
  
      async def get(self, id: UUID) -> ${EntityName} | None:
          statement = select(${EntityName}).where(
              ${EntityName}.id == id, ${EntityName}.is_deleted == False
          )
          result = await self.session.execute(statement)
          return result.scalar_one_or_none()
  
      # ===== 唯一性查询（按 fields 的 unique 字段生成）=====
  ${repository_unique_queries}
  
      async def list(self, filters: ${EntityName}Filter) -> tuple[Sequence[${EntityName}], int]:
          statement = select(${EntityName}).where(${EntityName}.is_deleted == False)
  
          # ===== 筛选条件（按 fields 的 filter 字段生成）=====
  ${repository_filters}
  
          count_statement = select(func.count()).select_from(statement.subquery())
          total = (await self.session.execute(count_statement)).scalar_one()
  
          offset = (filters.page - 1) * filters.size
          statement = statement.offset(offset).limit(filters.size)
          results = (await self.session.execute(statement)).scalars().all()
  
          return results, total
  
      async def update(self, entity: ${EntityName}, data: ${EntityName}Update) -> ${EntityName}:
          try:
              update_data = data.model_dump(exclude_unset=True)
              for key, value in update_data.items():
                  setattr(entity, key, value)
              self.session.add(entity)
              await self.session.commit()
              await self.session.refresh(entity)
              return entity
          except Exception as e:
              await self.session.rollback()
              logger.exception(f"[${EntityName}Repository] 更新${entity_cn}失败: {e}", exc_info=True)
              raise
  
      async def soft_delete(self, id: UUID) -> ${EntityName} | None:
          try:
              entity = await self.get(id)
              if not entity:
                  return None
              entity.is_deleted = True
              self.session.add(entity)
              await self.session.commit()
              return entity
          except Exception as e:
              await self.session.rollback()
              logger.exception(f"[${EntityName}Repository] 软删除${entity_cn}失败: {e}", exc_info=True)
              raise
  ```

- `services.py.tpl`：

  ```python
  """${EntityName} 业务逻辑层 — Domain Service
  
  占位符说明：
    ${EntityName}                    PascalCase 类名（如 User）
    ${entity_name}                   snake_case 实体名（如 user）
    ${entity_cn}                     中文名（如 用户）
    ${service_create_validations}    创建时的唯一性校验（按 fields 的 unique 字段生成）
    ${service_update_validations}    更新时的唯一性校验（按 fields 的 unique 字段生成）
  """
  from uuid import UUID
  from typing import Sequence
  
  from .repository import ${EntityName}Repository
  from .schema import (
      ${EntityName}Create,
      ${EntityName}Update,
      ${EntityName}Filter,
      ${EntityName}Out,
  )
  
  
  # ===== 领域异常定义（Domain Exceptions）=====
  class DomainException(Exception):
      """业务领域异常基类"""
  
  
  class ${EntityName}NotFoundException(DomainException):
      """${entity_cn}不存在异常"""
  
  
  class ${EntityName}AlreadyExistsException(DomainException):
      """${entity_cn}已存在冲突异常"""
  
  
  class ${EntityName}Service:
      def __init__(self, repo: ${EntityName}Repository):
          self.repo = repo
  
      async def create_${entity_name}(self, dto: ${EntityName}Create) -> ${EntityName}Out:
          # ===== 唯一性校验（按 fields 的 unique 字段生成）=====
  ${service_create_validations}
  
          entity = await self.repo.create(dto)
          return ${EntityName}Out.model_validate(entity)
  
      async def get_${entity_name}_by_id(self, ${entity_name}_id: UUID) -> ${EntityName}Out:
          entity = await self.repo.get(${entity_name}_id)
          if not entity:
              raise ${EntityName}NotFoundException(f"未找到 ID 为 '{${entity_name}_id}' 的${entity_cn}")
          return ${EntityName}Out.model_validate(entity)
  
      async def list_${entity_name}s(self, filters: ${EntityName}Filter) -> tuple[Sequence[${EntityName}Out], int]:
          entities, total = await self.repo.list(filters)
          outs = [${EntityName}Out.model_validate(e) for e in entities]
          return outs, total
  
      async def update_${entity_name}(self, ${entity_name}_id: UUID, dto: ${EntityName}Update) -> ${EntityName}Out:
          entity = await self.repo.get(${entity_name}_id)
          if not entity:
              raise ${EntityName}NotFoundException(f"更新失败，未找到 ID 为 '{${entity_name}_id}' 的${entity_cn}")
  
          # ===== 唯一性校验（按 fields 的 unique 字段生成）=====
  ${service_update_validations}
  
          updated = await self.repo.update(entity, dto)
          return ${EntityName}Out.model_validate(updated)
  
      async def delete_${entity_name}(self, ${entity_name}_id: UUID) -> bool:
          entity = await self.repo.soft_delete(${entity_name}_id)
          if not entity:
              raise ${EntityName}NotFoundException(f"删除失败，未找到 ID 为 '{${entity_name}_id}' 的${entity_cn}")
          return True
  ```

- `router.py.tpl`：

  ```python
  """${EntityName} 路由层 — FastAPI Endpoints
  
  占位符说明：
    ${EntityName}   PascalCase 类名（如 User）
    ${entity_name}  snake_case 实体名（如 user）
    ${entity_cn}    中文名（如 用户）
  """
  from typing import Annotated
  from uuid import UUID
  
  from fastapi import APIRouter, Depends, HTTPException, status
  from sqlalchemy.ext.asyncio import AsyncSession
  
  from .repository import ${EntityName}Repository
  from .services import ${EntityName}Service, ${EntityName}NotFoundException, ${EntityName}AlreadyExistsException
  from .schema import (
      ${EntityName}Create,
      ${EntityName}Update,
      ${EntityName}Filter,
      ${EntityName}Out,
      ${EntityName}Response,
      PaginatedResponse,
  )
  
  router = APIRouter(prefix="/${entity_name}s", tags=["${EntityName}"])
  
  
  def get_${entity_name}_service(
      session: Annotated[AsyncSession, Depends()],
  ) -> ${EntityName}Service:
      repository = ${EntityName}Repository(session)
      return ${EntityName}Service(repository)
  
  
  @router.post(
      "",
      response_model=${EntityName}Response[${EntityName}Out],
      status_code=status.HTTP_201_CREATED,
      summary="创建${entity_cn}",
  )
  async def create_${entity_name}(
      dto: ${EntityName}Create,
      service: Annotated[${EntityName}Service, Depends(get_${entity_name}_service)],
  ):
      try:
          data = await service.create_${entity_name}(dto)
          return ${EntityName}Response(code=201, message="${entity_cn}创建成功", data=data)
      except ${EntityName}AlreadyExistsException as e:
          raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=str(e))
  
  
  @router.get(
      "/{${entity_name}_id}",
      response_model=${EntityName}Response[${EntityName}Out],
      status_code=status.HTTP_200_OK,
      summary="获取指定${entity_cn}详情",
  )
  async def get_${entity_name}(
      ${entity_name}_id: UUID,
      service: Annotated[${EntityName}Service, Depends(get_${entity_name}_service)],
  ):
      try:
          data = await service.get_${entity_name}_by_id(${entity_name}_id)
          return ${EntityName}Response(code=200, message="查询成功", data=data)
      except ${EntityName}NotFoundException as e:
          raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=str(e))
  
  
  @router.get(
      "",
      response_model=${EntityName}Response[PaginatedResponse[${EntityName}Out]],
      status_code=status.HTTP_200_OK,
      summary="分页查询${entity_cn}列表",
  )
  async def list_${entity_name}s(
      filters: Annotated[${EntityName}Filter, Depends()],
      service: Annotated[${EntityName}Service, Depends(get_${entity_name}_service)],
  ):
      items, total = await service.list_${entity_name}s(filters)
      paginated = PaginatedResponse[${EntityName}Out](
          items=items, total=total, page=filters.page, size=filters.size
      )
      return ${EntityName}Response(code=200, message="获取成功", data=paginated)
  
  
  @router.patch(
      "/{${entity_name}_id}",
      response_model=${EntityName}Response[${EntityName}Out],
      status_code=status.HTTP_200_OK,
      summary="更新${entity_cn}信息",
  )
  async def update_${entity_name}(
      ${entity_name}_id: UUID,
      dto: ${EntityName}Update,
      service: Annotated[${EntityName}Service, Depends(get_${entity_name}_service)],
  ):
      try:
          data = await service.update_${entity_name}(${entity_name}_id, dto)
          return ${EntityName}Response(code=200, message="更新成功", data=data)
      except ${EntityName}NotFoundException as e:
          raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=str(e))
      except ${EntityName}AlreadyExistsException as e:
          raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=str(e))
  
  
  @router.delete(
      "/{${entity_name}_id}",
      response_model=${EntityName}Response[None],
      status_code=status.HTTP_200_OK,
      summary="删除${entity_cn}",
  )
  async def delete_${entity_name}(
      ${entity_name}_id: UUID,
      service: Annotated[${EntityName}Service, Depends(get_${entity_name}_service)],
  ):
      try:
          await service.delete_${entity_name}(${entity_name}_id)
          return ${EntityName}Response(code=200, message="删除成功", data=None)
      except ${EntityName}NotFoundException as e:
          raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=str(e))
  
  ```

##### `examples/` 参考示例

- 一个真实的模板组件文件集案例

```css
examples/                 		 # 示例
   └── user_example/             # 一个完整的示例组件供参考
       ├── __init__.py.tpl     	 # 模块导出文件示例
       ├── model.py     	 	 # DTO / SQLAlchemy ORM 模型示例
       ├── schema.py     	 	 # Pydantic V2 模型示例
       ├── repository.py     	 # 数据持久层/访问层示例
       ├── services.py     		 # 领域逻辑与核心业务服务层示例
       └── router.py     	 	 # 表现层/路由层示例
```

#### 5. 在 `CLAUDE.md` 中引用此 Skill

在**项目级的 `CLAUDE.md` 文件中添加 SKILL 的引用**：

```markdown
## 可用 Skills
- 创建 FastAPI 业务模块时，请读取 `.claude/skills/python-fastapi-ddd-generator/SKILL.md`，并严格遵循其规范。
```

#### 6. 使用 Skill

在 Claude Code 中输入：

```css
帮我以 DDD 设计架构模式创建一个 FastAPI 的 user 用户业务模块

用户字段：....
```

Claude Code 会**按照 Skill 定义的规范，参考模板文件，自动创建所有文件**。完成后还可以**运行验证脚本确认测试通过**：

```bash
$ node .claude/skills/python-fastapi-ddd-generator/scripts/inject_router.py user 
# user 业务模块的 CRUD 操作验证通过
```

### 代码安全审计

> 需求：在提交代码前，让 AI 按照 OWASP 安全清单和团队编码安全规范，对代码进行安全审计。

#### 1. 创建 Skill 目录结构

```css
.claude/skills/security-audit/
├── SKILL.md                    # 审计流程指令
├── references/                  #  参考文档（AI 审计时依据的"法规"）
│   ├── owasp-top10-checklist.md     # OWASP Top 10 安全检查清单
│   └── team-security-standards.md   # 团队安全编码规范
└── resources/
   └── examples/
      └── audit-report-sample.md   # 审计报告示例（让 AI 知道输出长什么样）
```

#### 2. 编写 `SKILL.md`（核心指令）

```markdown
---
name: security-audit
version: 1.0
description: 对指定代码进行安全审计，依据 OWASP Top 10 和团队安全规范输出审计报告
trigger: ["安全审计", "security audit", "安全检查", "代码安全"]
---

# 代码安全审计

## 执行步骤

1. 读取用户指定的代码文件或目录
2. 阅读 `references/owasp-top10-checklist.md`，逐项检查代码是否存在对应漏洞
3. 阅读 `references/team-security-standards.md`，检查代码是否符合团队安全规范
4. 按照 `resources/examples/audit-report-sample.md` 的格式，生成安全审计报告
5. 对每个发现的问题：标注严重等级（高危/中危/低危）、给出修复建议和修复代码

## 输出规范
- 使用 Markdown 表格列出所有问题
- 每个问题包含：文件路径、行号、问题描述、严重等级、修复建议
- 最后给出安全评分（0-100）和总结

## 错误处理
- 如果代码量过大，优先审计 API 路由和数据库操作相关的文件
- 如果无法判断是否存在风险，标记为"待人工确认"
```

#### 3. 编写参考文档（`references/`）

- 创建 `.claude/skills/security-audit/references/owasp-top10-checklist.md`：

  ```markdown
  # OWASP Top 10 安全检查清单
  
  ## 1. 注入攻击（Injection）
  - [ ] SQL 查询是否使用参数化查询或 ORM？
  - [ ] 是否存在字符串拼接 SQL 的情况？
  - [ ] 用户输入是否经过转义和过滤？
  
  ## 2. 身份认证失效（Broken Authentication）
  - [ ] 密码是否明文存储？（应使用 bcrypt 等加密）
  - [ ] 会话令牌是否使用安全的随机数生成？
  - [ ] 是否有登录失败次数限制？
  
  ## 3. 敏感数据泄露（Sensitive Data Exposure）
  - [ ] API 密钥、数据库密码是否硬编码在代码中？
  - [ ] 敏感数据是否通过 HTTPS 传输？
  - [ ] 日志中是否记录了敏感信息？
  
  ## 4. XSS 跨站脚本攻击
  - [ ] 用户输入是否在渲染前经过转义？
  - [ ] 是否使用 dangerouslySetInnerHTML 等危险 API？
  - [ ] CSP（Content Security Policy）头是否设置？
  
  ## 5. 安全配置错误
  - [ ] 是否关闭了调试模式？
  - [ ] 错误页面是否暴露了堆栈信息？
  - [ ] 默认账户密码是否已修改？
  
  （后续 6-10 条按同样格式补充）
  ```

- 创建 `.claude/skills/security-audit/references/team-security-standards.md`：

  ```markdown
  # 团队安全编码规范
  
  ## 强制规则（违反即为高危）
  1. 禁止在代码中硬编码任何密钥、密码、令牌，必须使用环境变量
  2. 所有数据库操作必须通过 ORM（SQLAlchemy），禁止直接写 SQL
  3. 所有用户输入必须在服务端验证，不能只依赖前端验证
  4. API 路由必须有权限校验，不允许裸接口
  
  ## 建议规则（违反为中危）
  1. 文件上传功能必须限制文件类型和大小
  2. 敏感操作（删除、修改密码等）需要二次确认
  3. 分页查询必须限制 pageSize 最大值，防止数据库压力攻击
  4. 错误响应不应包含内部实现细节
  ```

#### 4. 编写输出模板示例（`resources/`）

- 创建 `.claude/skills/security-audit/resources/examples/audit-report-sample.md`：

  ```markdown
  # 安全审计报告
  
  **审计范围**：src/
  **审计时间**：2026-04-30
  **审计依据**：OWASP Top 10 + 团队安全规范
  
  ## 发现问题
  
  | # | 文件 | 行号 | 问题描述 | 等级 | 修复建议 |
  |---|------|------|---------|------|---------|
  | 1 | src/users/route.ts | 23 | SQL 字符串拼接，存在注入风险 |  高危 | 改用 Prisma 参数化查询 |
  | 2 | src/auth/lib/auth.ts | 45 | API 密钥硬编码 |  高危 | 移至 .env 环境变量 |
  | 3 | src/users/upload/route.ts | 12 | 文件上传未限制类型 |  中危 | 添加 MIME 类型白名单 |
  
  ## 安全评分：65/100
  
  ## 总结
  发现 2 个高危、1 个中危问题。建议优先修复高危问题后再上线。
  ```

#### 5. 在 `CLAUDE.md` 中引用此 Skill

在**项目级的 `CLAUDE.md` 文件中添加 SKILL 的引用**：

```markdown
## 可用 Skills
- 进行代码安全审计时，请读取 `.claude/skills/python-code-security-auditor/SKILL.md`，并严格遵循其规范。
```

#### 6. 使用 Skill

```markdown
> 请使用安全审计 Skill，对 @backend/src/ 目录下的所有文件进行安全检查。
```

AI 会**先读取 `references/` 目录下的两份参考文档**作为**审计标准**，然后**逐一检查代码**，最后**按照 `resources/examples/` 中的输出示例输出审计报告**。

> [!IMPORTANT]
>
> **`references/`** 的**核心价值**：
>
> - 如果**不提供参考文档**：AI 会**按照自己的通用知识**来**审计**，可能会**遗漏团队特有的编码安全规范**
> - **提供了 `references/` 参考文档**：**审计标准**就会变得**确定、可控、可迭代**，团队安全规范更新直接修改参考文档即可

### Git 提交规范

Git 规范化 Skill 非常简单，不需要脚本和资源文件，**只需一个 SKILL.md 即可**。

这说明并非所有 Skill 都要用上全套目录 —— 够用就好。

````markdown
---
name: git-commit-standard
description: Git 代码提交与规范审查。在用户要求提交代码时，自动生成符合 Conventional Commit 规范的 commit 信息。
trigger: ['Git 提交', '提交代码', 'git commit', '生成 commit'],
version: 1.0
metadata:
	author: huangkaijun
---


# Git 提交与规范审查（Git Commit Standard）

1. 运行 `git diff --staged` 查看暂存区文件差异。
2. 执行 /reivew 命令，读取 .git 目录进行 diff 对比，对当前项目中未提交的代码进行审查。
3. 审查通过后，分析修改内容，判断变更类型：
  - feat: 新功能
  - fix: 修复 bug
  - docs: 文档更新
  - style: 代码格式修改（不影响代码运行的变动）
  - refactor: 重构（即不是新增功能，也不是修改bug的代码变动）
  - perf: 性能优化
  - test: 增加测试相关
  - chore: 构建/工具变更（例如：更新依赖）
  - revert: 回滚到上一个版本
  - build: 打包
  - ci: 持续集成

4. 根据变更类型，生成符合 Conventional Commit 规范的 commit 信息：
```
<type>(scope): <description>

<body>
```

5. 输出给用户审查，用户确认 commit 信息无误后，执行 `git commit` 提交代码。

## 示例
修改了 src/components/BookmarkCard.tsx 中的样式

生成的 message：
```
style(BookmarkCard): 优化书签卡片的响应式布局

- 调整了移动端下的卡片宽度
- 修复了标签溢出问题
```
````

## Skill 的持续迭代与优化

Skill 不是写完就不管了。每次使用后，记录：

- AI 哪些地方做得好？→ 保持
- AI 哪些地方做得不好？→ 在 Skill 中加入更明确的指令
- 有没有遗漏的边界情况？→ 补充到错误处理部分

> Skill 很难一次做到很好。
>
> 正确做法是**多使用、记录偏差、提炼共性**，再用**真实 prompt 和执行 trace 验证改动**；错误做法是每遇到一个孤立失败就加一条很窄的规则。

### 核心原则（过拟合、通用改进）

> [!IMPORTANT]
>
> **迭代 skill 时，什么是过拟合？什么是通用改进？**
>
> - **❌️ 过拟合式修改（不推荐这么做）**
>
>   - 只因为一次失败，就写一条很窄的特判。
>   - 把某个文件名、某个临时路径、某个异常状态写死。
>   - 规则越加越多，但触发范围越来越混乱。
>
>   结果：**这个案例好了，其他任务更容易坏**
>
>   > **避免过拟合的判断**：
>   >
>   > 如果**一条规则只能解释一次失败**，而且**会让其他任务更难做**，先不要写进 skill；先把它**放进待观察记录**。
>
> - **✅️通用改进式修改**
>
>   - **多跑真实任务**：先比较 2-3 个真实样例，确认失败有共性；分享前扩展到 10-20 个 prompt
>   - **优先通用规则**：把共性提炼成触发边界、决策树、验证步骤或脚本
>   - **保留反例**：同时补充反例，说明哪些请求不该触发
>   - **记录失败类型**：区分触发错误、流程漏步、工具误用、验收不清
>   - **with/without 对照**：比较有 skill 和没 skill 时输出稳定性是否真的提高
>   - **审查副作用**：第三方或脚本型 skill 要审查依赖、网络、凭据和写入边界
>
>   结果：**一类任务整体更稳定**
>
> 核心要点：只有**能改善一类任务，并经真实 prompt 或 trace 验证的规则**，才**适合写进 Skill**。

![](media/Skills - 持续迭代与优化.png)

### 版本管理

用 Git 管理你的 Skill 目录，就像管理代码一样：

```bash
# 提交整个 Skill 包（包括 SKILL.md、scripts、resources 等）
git add .claude/skills/react-component/
git commit -m "feat(skills): 新增 React 组件生成 Skill v1.0"

# 更新 Skill 后，修改 SKILL.md 中的 version 版本号并提交
git add .claude/skills/react-component/SKILL.md
git commit -m "chore(skills): 升级 React 组件 Skill 至 v1.1，优化模板"
```



# Skill 与 AI 工具的集成

## 1. 在 Claude Code 等 Agent 工具中集成

### 1. 通过 `CLAUDE.md` 中引入 SKILL（推荐）

- **自动加载**

​	核心要点：每一次 Claude Code 都会**预先隐式加载 `CLAUDE.md` 到 Token 上下文顶部中**，将**可用的 Skills 提前集成到 `CLAUDE.md` 中说明**，可以**让 AI 更先一步知道所具备的能力**，更**有效地节省 Token**，**无需每一次输入任务**时**都要先 LLM 推理分析一遍再去 `skills/` 目录下去查找**。

```markdown
## 项目 Skills
以下 Skill 定义了标准化的开发流程（每个 Skill 是一个目录，核心指令在 SKILL.md 中）：
- `.claude/skills/react-component/` - React 组件生成规范
- `.claude/skills/api-endpoint/` - API 端点生成规范
- `.claude/skills/git-commit/` - Git 提交规范
- `.claude/skills/security-audit/` - 代码安全审计

执行相关任务时，请先阅读对应 Skill 目录下的 SKILL.md 并严格遵循。
如 Skill 中包含 scripts/、resources/ 或 references/，请一并参考。
```

### 2. 通过自定义 slash commands（手动）

核心要点：将 **Skill 的触发文件放在 `.claude/commands/` 目录下**，即可**通过 `/skill名称` 直接触发**：

```css
# 文件结构
.claude/
├── commands/
│   ├── new-component.md   # 触发方式：/new-component（引用 skills 中的规范）
│   └── security-check.md   # 触发方式：/security-check
└── skills/
   ├── react-component/   # 完整 Skill 包（SKILL.md + scripts + resources）
   │   ├── SKILL.md
   │   ├── scripts/
   │   └── resources/
   ├── api-endpoint/      # 中等 Skill 包（SKILL.md + resources/config）
   │   ├── SKILL.md
   │   └── resources/
   ├── security-audit/    # 参考文档型（SKILL.md + references + resources/examples）
   │   ├── SKILL.md
   │   ├── references/
   │   └── resources/
   └── git-commit/       # 简单 Skill（仅 SKILL.md）
      └── SKILL.md
```

## 2. 在 Cursor 中集成

#### Cursor 规则库 `.cursor/rules`

Cursor 使用 Rules 作为项目级 AI 行为规范。**旧版常见 `.cursorrules`，新版更推荐 `.cursor/rules/*.mdc`**。

- 它和 Skill 不完全相同，但都属于**“把经验写成可复用上下文”**的做法。

> [!IMPORTANT]
>
> 核心要点：**`.cursor/rules/*.mdc` 文件**是 Cursor IDE 的**项目级规则系统**，**应用于 Cursor 自带 Agent（Composer）**，用于在不同场景下指导 AI 的行为和代码生成。
>
> 注：在使用 Claude Code（或其他标签页/集成工具）时**不会生效**。

社区贡献了大量现成模板：

| 资源                    | 地址                                  | 说明                                               |
| :---------------------- | :------------------------------------ | :------------------------------------------------- |
| **cursor.directory**    | https://cursor.directory/             | 按技术栈分类的规则模板集合                         |
| **cursorrules.org**     | https://cursorrules.org/              | 可参考旧版规则写法，再迁移到 `.cursor/rules/*.mdc` |
| **awesome-cursorrules** | GitHub: PatrickJS/awesome-cursorrules | 社区精选规则合集                                   |

##### 语法

```css
---
# 元数据
description: "FastAPI 接口开发规范"			# 描述信息（作为索引）
globs: 										 # 文件匹配模式，指定规则适用的文件类型
  - "**/**/service.py"
  - "**/**/router.py"
  - "**/**/schema.py"
  - "**/**/repository.py"
  - "**/**/model.py"
  - "**/**/service.py"
alwaysApply: true 			# 是否自动应用 （true: 该规则始终自动应用到所有对话和代码生成中，false: 需手动触发）
---

...<正文>...
```

