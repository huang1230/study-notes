# 核心概念

## 与 Tool Use 的关系

> OpenAI 文档：https://developers.openai.com/api/docs/guides/function-calling

**Tool Use（工具使用）是一个宏大概念**，由一个 **ReAct（推理-行动-观察）微循环模式** 驱动，而 **Tool Use（工具使用）**是其中 **行动（Action）** 这一环节中的范式。

而 **Function Calling（函数调用）**则是 **Tool Use（工具使用）范式**中最核心、最成熟的**具体实现方式**。

简单来说，Tool Use 是**“指导思想”**，Function Calling 是**“执行方法”**。

<img src="media/ReAct 循环 与 Tool Use 与 Function  Calling 的关系.jpg" style="zoom:50%;" />

**ReAct 循环**、**Tool Use** 与 **Function Calling** 三者之间的包含与递进关系：

1. **顶层框架：** **ReAct 循环模式**（推理 → 行动 → 观察）
2. **核心环节：** **Tool Use（工具使用）** 作为“行动 (Action)”环节的核心指导思想与范式
3. **落地实现：** **Function Calling（函数调用）** 作为 Tool Use 范式中最核心、最成熟的具体执行方法

| **层级**     | **概念名称**         | **核心定位与角色**                                           |
| ------------ | -------------------- | ------------------------------------------------------------ |
| **底层模式** | **ReAct 循环**       | **宏观框架**：推理 (Reasoning) → 行动 (Action) → 观察 (Observation) |
| **应用范式** | **Tool Use**         | **指导思想**：属于 ReAct 中“行动”环节的通用工具使用范式      |
| **具体实现** | **Function Calling** | **执行方法**：Tool Use 范式落地最核心、最成熟的具体 API/代码实现 |

> [!IMPORTANT]
>
> **为什么需要 Function Calling？**
>
> - **LLM 本质上是一个“文本生成器”，而不是“执行器”**。
>
>   它的能力边界止于“文本空间”（概率预测下一个Token），无法触碰“物理空间”或“实时数据空间”（如查天气、发邮件、查数据库）。
>
>   但通过 **Function Calling** 机制，LLM 可以**"指挥"**外部代码去执行这些操作。
>
> - **Function Calling 的本质，就是一套“格式化文本协议”**。
>
>   让 LLM 输出结构化的**“调用意图”（JSON）**，而非自然语言，从而让**客户端（你的代码）**能够**解析并执行真实操作**。
>
> 关键点：**工具让 Agent 从"只会说"变成"能做事"。**就像一个 “超级聪明但没有手脚的专家” → “长出手脚的专家”
>
> 举个例子：
>
> | 没有                                            | 有工具                                                   |
> | ----------------------------------------------- | -------------------------------------------------------- |
> | "北京今天天气如何？" → "抱歉，我不知道实时天气" | "北京今天天气如何？" → 调用天气 API → "北京今天晴，25度" |
> | "帮我算一下 1234 * 5678" → 可能算错             | "帮我算一下 1234 * 5678" → 调用计算器 → "结果是 7006652" |
> | "帮我查一下订单状态" → "我无法访问数据库"       | "帮我查一下订单状态" → 查询数据库 → "您的订单已发货"     |

## 工具函数类型（`function` & `custom`）

Function Calling 有 2 种可执行的工具类型：

1. **`function` —— 本地代码的自定义工具函数**

   这是最常用的类型，开发者自行定义函数原型（名称、参数、描述），并在服务端实现具体逻辑。

   - **典型场景**：查询天气、发送邮件、数据库操作、调用第三方 API。
   - **工作流程**：
     1. 在请求中声明工具（`tools` 参数）
     2. 模型返回结构化的函数调用请求（函数名 + 参数）
     3. 开发者在代码中执行该函数，并将结果返回给模型
   - **特点**：完全由开发者控制逻辑，灵活但需要自行处理调用和错误

------

2. **`custom` —— 预置或平台托管的工具函数（推测）**

   > *注：不同平台（如 OpenAI、Anthropic、国内大模型厂商）对 `custom` 的具体定义略有差异，但通常指非本地代码的扩展方式。*

   常见的两种解释：

   - **`Built-in` 平台预置工具**：

     由云服务商提供的内置工具（如“联网搜索”、“图片生成”），开发者只需开启配置，无需编写代码。

   - **远端函数（Webhook / 云函数）**：

     模型直接调用您部署在云端的 HTTP 接口，参数由平台自动映射，无需在本地维护函数逻辑。

   **与 `function` 的核心区别**：

   - `function`：代码在您的本地服务中执行
   - `custom`：执行逻辑由平台或远端服务托管，开发者通常只需提供配置（如 URL、API Key）

# `function` 本地代码的自定义工具函数

**Function Calling** 是 LLM 和工具之间的"桥梁"。为 LLM 模型提供了一种强大且灵活的方式，使它们能够与外部系统交互，并**访问训练数据之外**的**信息**。

## 标准流程闭环

核心要点：Function Calling 的核心流程可以概括为一个**"声明-决策-执行-回填"**的循环。

它让 LLM 大模型能够 **“请求” 调用外部工具**来获取实时信息或执行操作，但**真正的工具调用执行者**依然是你的**客户端应用程序代码（本地自定义工具函数）**。

> [!IMPORTANT]
>
> **第一轮（客户端 → LLM）**
>
> 1. 客户端**以 `'role': 'user'` 角色**发送第一轮对话请求
>
> 2. 在请求中**声明可调用的工具列表**，包括：
>
>    - **`tools` 参数**（JSON Schema 格式的**工具说明书**）
>    - **`tool_choice` 参数**（指定 LLM **调用工具**的**选择策略**）
>
>    ```python
>    responses = llm_client.chat.completions.create(
>        model=MODEL,
>        messages=[
>            {"role": "system","content": "..."},
>            {"role": "user", "content": "..."},
>        ],
>        # 声明可用的工具（告诉 LLM 模型有什么工具可用）
>        tools=[{"type": "function", "function": {...}}],
>        tool_choice: "auto" # 工具调用选择策略（自行判断）
>    )
>    ```
>
> 3. 目的：让 LLM 根据用户提问**自行判断** “需要调用哪个工具”
>
> **第二轮（LLM → 客户端）**
>
> 1. LLM 模型**返回 `assistant` 回应结果，包含 `tool_calls` 字段**，其中携带：
>
>    - **`id`（工具调用所属轮次对话的唯一标识）**。用于客户端后续**回传工具调用结果**时，**查找对应的对话轮次**
>    - **`name` 要调用的本地自定义函数名**
>    - **`arguments` 要传入的参数**
>
>    ```python
>    {
>      "role": "assistant",
>      "tool_calls": [
>        {
>          "id": "call_00_gQfKM4NdGlKwaItrtGfu5957",
>          "type": "function",
>          "function": {
>            "name": "get_user_info",
>            "arguments": "{\"name\": \"Alan\"}"
>          },
>          "index": 0
>        }
>      ],
>      "reasoning_content": "用户问的是 Alan 的信息。我需要调用 get_user_info 工具，传入 name 参数为 Alan。"
>    }
>    ```
>
> 2. 客户端根据 LLM 返回的指令，**执行真实代码（即本地自定义函数）**
>
> **第三轮（客户端 → LLM）**
>
> 1. 客户端**以 `'role': 'tool'` 角色**发送第二轮（即第三次交互）对话请求
>
> 2. 请求中包含：
>
>    - **`tool_call_id`**（对应**第二轮返回**的 **`id` 工具调用所属对话的唯一标识**）
>    - **`content`** 本地自定义**函数的执行结果**
>
>    ```python
>    final_responses = llm_client.chat.completions.create(
>        model=MODEL,
>        messages=[
>            {"role": "system","content": "..."},
>            {"role": "user", "content": "..."},
>            {"role": "assistant", "content": "...{'tool_calls':...}"}
>            # 之前的对话历史上下文 + 之前触发工具函数调用的 id 唯一标识 + 工具函数调用的结果
>    		{"role": "tool","tool_call_id": tool_call_id,"content": json.dumps(result)}        
>        ],
>    )
>    ```
>
> 3. 目的：将工具函数的**执行结果回传**给 LLM，让其**结合上一轮对话**进行**推理**和**分析**
>
> **第四轮（LLM → 客户端）**
>
> 1. LLM **结合**工具函数调用结果 + 初始用户提问（User Prompt）的需求，进行推理分析
> 2. 最终生成并返回**自然语言形式的答案（“人话”）**给客户端
>
> ![](media/Function Calling 执行循环.jpg)
>
> ![](media/Function Calling 的执行流程.png)

大白话：

```css
通俗解释：

1. 你告诉 LLM："你有这些工具可以用（天气查询、计算器...），每个工具的用法是这样的..."
2. 用户问了一个问题
3. LLM 思考后说："这个问题我需要调用天气查询工具，参数是 city='北京'"
4. 你的代码收到这个指令，实际执行天气查询
5. 你把查询结果告诉 LLM："北京今天晴，25度"
6. LLM 根据结果生成最终回答："北京今天天气晴朗，温度25度，适合出行！"

关键点：LLM 自己不执行任何代码，它只是"告诉"你的代码应该执行什么。
```

### 模型怎么决定调用哪个工具？

> [!IMPORTANT]
>
> 核心要点：**模型并不是真正 “理解” 了你的函数然后调用它**。
>
> Function Calling 的本质是：
>
> 1. LLM 模型在**海量的数据上训练过**：**“看到这种工具描述 + 这种问题，就应该输出 `tool_calls` 格式结果”** 的模式
>
> 2. LLM **基于 `tools` 可调用工具列表参数**中**每个 `type: 'function'` 工具函数**的 **`description`（工具描述）**做**模式匹配**：
>
>    **User Prompt 用户提问描述**与哪个工具的 **`description` 工具描述最契合**，就**倾向调用**哪个工具函数
>
> 3. LLM 决定调用某个函数之后，会**输出**一个 **JSON** 格式的**`tool_calls` 字段**，包含了：
>
>    - **`id` 工具函数调用的唯一标识**，用于 LLM 模型查找是哪个工具调用了
>    - **`name` 要调用的外部工具函数名**
>    - **`arguments`** LLM 根据 **User Prompt 提问**中的**描述**，**结合**客户端传递的 **`tools` 可调用工具列表参数**中指定 `function` 函数的 **`parameters` 接收参数列表**分析并**填充要调用**的外部工具函数**需要传递的**哪些**函数参数**及**参数值**
>
> > [!NOTE]
> >
> > 🎯 **关键认知**：模型"决定"调用工具，靠的是 **description 写得好不好**。
> >
> > - description 模糊 → 选错工具
> > - description 清晰 → 选得准
>
> 关键点：**模型偶尔会选错工具、传错参数**——因为**它不是真的懂，只是模式匹配**。所以你的代码必须做好**错误处理**。

## 具体实现阶段流程

### 阶段一：用户提问 + `tools` 工具声明

#### 1. `tools` 参数-声明工具

标准结构：与前面的 `response_format={'type':'schema'}` 所声明的 JSON Schema 结构基本一致。

```python
tools = [
    {
        "type": "function",  # JSON Schema 工具类型（function 本地函数）
        "function": {  # 本地函数的描述
            "name": "get_user_info",  # 本地函数名（英文，模型用它调用）
            "description": "获取用户名称",  # 本地函数描述（最关键！模型靠这个判断该不该用这个工具）
            "strict": True,  # 是否严格校验输入参数
            "parameters": {
                # 参数定义（JSON Schema 格式）
                "type": "object",  # 要传递给 LLM 的参数格式类型
                "properties": {  # 可传入参数
                    "name": {  # 参数名称
                        "type": "string",  # 参数类型
                        "description": "用户名称",  # 参数描述
                    },
                    "sex": {
                        "type": "string",
                        "description": "用户性别",
                        "enum": ["男", "女"],  # enum 限制取值范围
                    },
                    "age": {
                        "type": "integer",
                        "description": "用户年龄",
                        "minimum": 18,  # 最小值
                        "maximum": 65,  # 最大值
                    },
                },
                "additionalProperties": False,  # 是否允许额外参数
                "required": ["name", "sex", "age"],
                # 必填参数（strict 严格模式下，全部函数参数都需要填入）
            },
        },
    }
]
```

> **三个关键字段：**
>
> | 字段              | 作用                               | 写不好会怎样                                  |
> | ----------------- | ---------------------------------- | --------------------------------------------- |
> | **`name`**        | **模型调用的函数名**               | **必须和本地代码里的自定义 `def` 函数名一致** |
> | **`description`** | 告诉模型"这工具干嘛的、什么时候用" | 写得模糊，模型会选错或不选                    |
> | **`parameters`**  | 告诉模型"需要什么参数、什么类型"   | 写得不清楚，模型传错参数                      |
>
> > 💡 **`description` 是 Function Calling 的灵魂**。它就是工具的"广告语"——模型根据广告语判断该不该用这个工具

##### 关于 `strict` 严格模式

核心意义：**建议始终开启 `strict: True` 严格模式**。可以确保函数调用能够严格按照函数模式进行执行。

在底层，`strict` 严格模式是按照【`response_format` 结构化输出】来工作的。因此，它具备如下要求：

1. 在 **`parameters`** 中，**`additionalProperties` 必须设置为 `false`** 
2. 在 **`properties`** 中的**所有字段**都必须被写入为 **`required` 必填数组**中

```python
tools = [
    {
        "type": "function",  # JSON Schema 工具类型（function 本地函数）
        "function": {  # 本地函数的描述
            "strict": True,  # 是否严格校验输入参数
            ...
            "parameters": {
                ...
                "properties": {},
                "additionalProperties": False,  # 是否允许额外参数
                "required": ["name", "sex", "age"],
                # 必填参数（strict 严格模式下，全部函数参数都需要填入）
            },
        },
    }
]
```

#### 2. `tool_choice` 工具选择策略

`tool_choice` 用来控制模型**如何选择工具**，但**具体支持哪些值取决于模型服务商**。

一些兼容 OpenAI 协议的服务支持以下三种策略：

| 值                                                      | 含义                       | 适用场景                                                     |
| ------------------------------------------------------- | -------------------------- | ------------------------------------------------------------ |
| **`"auto"`**                                            | **模型自主决定（默认）**   | 大多数情况，让模型自己判断                                   |
| **`"none"`**                                            | **禁止调用工具**           | 强制模型直接回答，不借助工具                                 |
| **`"required"`**                                        | **至少调用一个或多个工具** | 强制模型调用工具                                             |
| **`"allowed_tools"`**                                   | **允许调用的工具列表**     | 只提供部分工具供模型请求使用，最大限度地节省 Prompt 提示词缓存带来的开销 |
| **`{"type": "function", "function": {"name": "xxx"}}`** | **强制调用指定工具**       | 测试、或确定必须用某工具时                                   |

#### 本轮描述与代码示例

在发送第一轮请求，用户输入 User Prompt 时，把**可能要调用的工具（本地自定义工具函数、内置工具）**的**功能**和**参数**描述成一个 **JSON Schema 格式**，**封装**在 **`tools` 参数**中一并发送给 LLM 模型。

示例：

```python
# 提前定义的本地自定义工具函数
def get_user_info(name: str) -> dict[str, Any] | None:
    if name == "Alan":
        return {
            "name": "Alan",
            "age": 20,
            "sex": "男",
            "email": "alan@qq.com",
            "hobby": ["打篮球", "游泳", "跑步"],
        }
    else:
        return None

# 本地工具函数注册表
TOOL_REGISTRY = {"get_user_info": get_user_info}
    
# 第1步：定义工具（告诉 LLM 有什么工具可用）
tools = [
    {
        "type": "function",  # JSON Schema 工具类型（function 本地函数）
        "function": {  # 本地函数的描述
            "name": "get_user_info",  # 本地函数名（英文，模型用它调用）
            "description": "获取用户信息",  # 本地函数描述（最关键！模型靠这个判断该不该用这个工具）
            "strict": True,  # 是否严格校验输入参数
            "parameters": {
                # 参数定义（JSON Schema 格式）
                "type": "object",  # 要传递给 LLM 的参数格式类型
                "properties": {  # 可传入参数
                    "name": {  # 参数名称
                        "type": "string",  # 参数类型
                        "description": "用户名称",  # 参数描述
                    },
                    "sex": {
                        "type": "string",
                        "description": "用户性别",
                        "enum": ["男", "女"],  # enum 限制取值范围
                    },
                    "age": {
                        "type": "integer",
                        "description": "用户年龄",
                        "minimum": 18,  # 最小值
                        "maximum": 65,  # 最大值
                    },
                },
                "additionalProperties": False,  # 是否允许额外参数
                "required": ["name", "sex", "age"],
                # 必填参数（strict 严格模式下，全部函数参数都需要填入）
            },
        },
    }
]

# 第2步：用户提问
user_prompt = "用户名称是 Alan，请告诉我他的信息是什么？"

# 第3步：LLM 决定是否调用工具
response = client.chat.completions.create(
    model=os.getenv("MODEL", "gpt-4o-mini"),
    messages=[
        {"role": "system", "content": "你是一个智能助手，请根据用户提问，自行决定是否调用工具函数，获取外部环境信息，以做进一步推理"},
        {"role": "user", "content": user_prompt},
    ],
    tools=tools,       # 传入工具定义
    tool_choice="auto", # 让 LLM 自己决定是否调用
)
```

### 阶段二：解析 LLM 返回的 `tool_calls` 字段

#### 解析 `tool_calls` 字段结构

在第一轮请求发送过后，LLM 模型**决定需要调用某个工具函数**，会在返回的 **`assistant` 回应结果**中**添加一个 `tool_calls` 字段**：

> 注：**`tool_calls` 字段**是一个**数组**，表示可能会**调用一个或多个工具函数**，需 **Agent 自行编写代码解析**。

```python
{
  "role": "assistant",
  "tool_calls": [
    {
      "id": "call_00_gQfKM4NdGlKwaItrtGfu5957", # 所属会话ID
      "type": "function", # 表示要调用的是一个工具函数
      "function": {
        "name": "get_user_info",
        "arguments": "{\"name\": \"Alan\"}"
      },
      "index": 0
    }
  ],
  "reasoning_content": "用户问的是 Alan 的信息。我需要调用 get_user_info 工具，传入 name 参数为 \"Alan\"。"
}
```

#### 过程

1. **LLM 思考用户的 Prompt 提问是否需要调用工具**：

   LLM 模型先推理分析 User Prompt 用户提问需求后，经过思考，**判断是否需要调用某个工具**；

   如果需要，则会**根据**传递的 JSON Schema 中每个工具函数的 **`description` 工具功能描述**进行**模式匹配**。

   匹配到符合 User Prompt 用户提问需求的可调用工具函数之后，就会**返回**一个**结构化的 JSON**。

2. **LLM 返回 `tool_calls` 数组字段，每个数组成员包含了：**

   - **`id` 工具调用所属轮次对话的唯一标识、`name` 决定要调用的函数名、`arguments` 要传入的函数参数**

   > 客户端代码**依次解析 `name` 函数名并传入 `arguments` 函数参数执行，保存 `id`**

3. **客户端根据 `tool_calls[0].name` 执行具体的本地自定义工具函数**

#### 安全处理（参数解析、错误处理）

1. **参数解析：模型给的参数能用吗？**

   模型调用工具时，参数是以 **JSON 字符串**形式返回的：

   ```python
   tool_call.function.arguments  # 这是一个字符串，如 '{"name": "Alan"}'
   ```

   需要 **`json.loads()` 解析成字典**。但这里有一堆可能出错的情况：

   | 问题        | 例子                   | 怎么办                         |
   | ----------- | ---------------------- | ------------------------------ |
   | 参数缺失    | 必填的 name 没给       | 工具内部给默认值或报错提示     |
   | 类型不对    | 要数字给了字符串 "abc" | try/except 兜底                |
   | 多余参数    | 给了不需要的 foo=1     | 忽略（只取需要的）             |
   | JSON 格式错 | 模型偶尔输出非法 JSON  | try/except，给模型反馈让它重试 |

   **生产级 Agent 必须处理这些**。否则一个参数错误就会让整个 Agent 崩溃。

2. **错误处理：让 Agent 健壮起来**

   真实场景里，工具可能：

   - 执行失败（比如查天气但网络断了）
   - 参数无效（比如除以 0）
   - 超时（工具卡住）

   好的处理方式：**把错误信息当"观察结果"喂回给模型**，让模型自己决定怎么办（换个参数重试？换工具？告诉用户做不到？）。

   ```python
   def execution_function(function_name: str, function_arguments: dict):
       # 执行函数 + 错误边界处理，捕获所有异常（绝不让 Agent 因工具报错而崩溃）
       try:
          # 调用本地工具函数，返回工具函数调用结果
          # if function_name == "get_user_info":
          #     result = get_user_info(**json.loads(function_arguments))
       	
          func = TOOL_REGISTRY[function_name]
          result = func(**json.loads(function_arguments))
           
          return result
       except TypeError as e:
          # 参数不匹配（缺少必填参数、多了未知参数等）
          return f"参数错误：{str(e)}。你传的参数是：{function_arguments}"
       except Exception as e:
          return f"错误：工具 '{function_name}' 执行失败，原因：{str(e)}"
   
   
   def run_agent():
       ...
       name = tool_call[0].function.name
       arguments = tool_call[0].function.arguments
       result = execution_function(name, arguments) 
       # 将工具函数名、函数参数传入，并返回一个 工具执行结果（成功/失败原因）
   	messages.append({'role': 'tool', 'tool_call_id': tool_call[0].id, 'content': result})
       
       ... # 后续再将 messages 对话历史上下文发送给 LLM （包含工具执行结果（成功 / 失败原因））
   ```

   这比直接崩溃好得多——模型看到"失败了"，可以调整策略重试或如实告诉用户。

#### 代码示例

```python
# 核心要点：通过判断 message.tool_calls 字段是否存在，从而知道 LLM 模型是否决定调用某个工具函数

# 1. 检查 LLM 模型的决定
message = responses.choices[0].message

# 2. 如果 LLM 模型决定需要调用某个工具函数
if message.tool_calls:
    # 获取 LLM 模型决定调用的工具函数名称
    function_name = message.tool_calls[0].function.name

    if function_name not in TOOL_REGISTRY:
        return f"错误：工具 '{function_name}' 不存在。可用工具：{list(TOOL_REGISTRY.keys())}"

    # 获取 LLM 模型决定调用的工具函数参数
    function_arguments = message.tool_calls[0].function.arguments

    # 获取 LLM 模型返回的工具函数调用会话 id
    tool_call_id = message.tool_calls[0].id

    func = TOOL_REGISTRY[function_name] # 从本地工具函数注册表中获取工具函数实例

    # 执行函数 + 错误边界处理，捕获所有异常（绝不让 Agent 因工具报错而崩溃）
    try:
        # 调用本地工具函数，返回工具函数调用结果
        # if function_name == "get_user_info":
        #     result = get_user_info(**json.loads(function_arguments))
        result = func(**json.loads(function_arguments))
    except TypeError as e:
        # 参数不匹配（缺少必填参数、多了未知参数等）
        return f"参数错误：{str(e)}。你传的参数是：{function_arguments}"
    except Exception as e:
        return f"错误：工具 '{function_name}' 执行失败，原因：{str(e)}"

      ... # 阶段三：回传结果给 LLM
else:
   # 表示模型不需要调用工具函数，直接返回回答
   print(message.content)
```

### 阶段三：`'role':'tool'` 回传结果给 LLM

#### `role: 'tool'` 角色结构

以 **`'role': 'tool'` 角色**的身份**将 Tool 工具函数的调用结果与 `id` 工具函数调用的所属对话唯一标识** 一并发送给 LLM 模型。

结构如下：

- **`tool_call_id`**（对应**第二轮返回**的 **`id` 工具调用所属对话的唯一标识**）
- **`content`** 本地自定义**函数的执行结果**

```python
{'role':'tool', 'tool_call_id': 'call_00_gQfKM4NdGlKwaItrtGfu5957', 'content': '<工具函数执行结果>'}
```

> [!NOTE]
>
> ❓ "为什么工具响应要用 `role: tool`？" → 让模型知道这是工具返回的 → 进一步问"如果不用会怎样？" → 模型会把工具结果当成用户输入，角色混乱

#### 过程

1. 本地自定义工具函数返回结果后，需要发送第二轮对话请求
2. 以 **`'role': 'tool'` 角色**的身份**将本地工具函数的调用结果（`content` 字段）与 `id` 工具函数调用所属对话的唯一标识（`tool_call_id` 字段）** 一并发送给 LLM 模型
3. LLM 模型接收到工具函数调用结果之后，根据 **`tool_call_id` 找到对应轮次的对话**，并**结合对话历史上下文（之前用户发送的 Prompt 提问需求） + 工具函数调用结果**，生成最终的**自然语言回复**返回给客户端
4. 客户端接收到 LLM 模型的自然语言回复
5. 整个过程在用户看来就是 自然语言 与 自然语言 的对话，其中代码逻辑被隐藏了

#### 代码示例

```python
# 以 role: 'tool' 角色身份，将工具函数调用结果回传给 LLM 模型
final_response = llm_client.chat.completions.create(
    model=MODEL,
    messages=[
        {
            "role": "system",
            "content": "你是一个智能助手，请根据用户提问，自行决定是否调用工具函数，获取外部环境信息，以做进一步推理",
        },
        {"role": "user", "content": user_prompt},
        message,  # LLM 之前要求调用工具的对话历史
        {
            "role": "tool",
            "tool_call_id": tool_call_id,  # 工具函数调用会话 id，方便 LLM 模型识别到是哪个工具函数调用
            "content": json.dumps(result),  # 工具函数调用结果
        },
    ],
)
```

#### `tool_call_id` 的对话跟踪机制

> [!NOTE]
>
> 在 LLM 的 **Function Calling（工具调用）**机制中，**`tool_call_id`** 是连接 **LLM 大模型生成请求** 与 **宿主应用程序的工具函数执行结果** 的**核心关联标识符（唯一跟踪ID）**。
>
> 理解它的作用与原理，需要深入到 LLM 的**无状态（Stateless）对话上下文管理**和**并发调用**机制中。
>
> 原理概念与作用：
>
> | **维度**     | **解析**                                                     |
> | ------------ | ------------------------------------------------------------ |
> | **概念本质** | 联结模型**“调起请求”**与代码**“执行结果”**的**上下文桥梁**   |
> | **存在意义** | 解决**异步并发（Parallel Calls）**的**顺序错乱**问题，**维持长会话上下文一致性** |
> | **底层实现** | 转化为控制 Token（Control Tokens）并植入上下文文本，在 **Transformer 注意力机制**中实现**显式特征对齐** |

##### 核心概念

- **大模型端（无状态/Stateless）：** 只负责根据上下文推理，发起带有 `id: "id_98765"` 的工具调用请求
- **应用程序端（有状态/Stateful）：** 负责发起 HTTP 请求，并在拿到结果后**贴上相同的 `tool_call_id` 标签**组装成消息传回
- **`tool_call_id` 的角色：** 连接无状态模型与有状态应用之间的**通信握手凭证**

##### 底层机制：上下文对齐

- **工具调用前：** 对话历史（History）中只有用户的原始提问
- **工具调用后：** 包含了 `tool_call_id: "id_98765"` 的工具执行结果被**重新追加回对话历史**（Updated History）
- **对齐作用：** 借助该 ID，大模型能将**外部返回的数据**（`{"temp": "25C"}`）与其**内部的对话状态精确匹配**，确保模型在最终总结时**不会混淆数据来源或产生幻觉**

<img src="media/Function Calling-核心概念.jpg" style="zoom:50%;" />

##### 核心作用

在现在 Function Calling API 中，**对话流程**是**循环迭代**的。

> 核心作用：**在并行调用时，通过 `{'role': 'assistant'}` 的 `id` 与 `{'role': 'tool'}` 的 `tool_call_id` 的映射关系，实现精确匹配“请求”与“结果”，防止幻觉**。

`tool_call_id` 主要解决以下三个问题：

1. **精确匹配请求与结果（链路追踪）**

   LLM 模型**产生**的是 **"调用请求"（`'role': 'assistant'`）**，开发者代码执行后**回传**的是 **“执行结果”（`'role': 'tool'`）**。

   - LLM 模型在**接收到工具函数调用结果**后，**必须知道**这个结果**对应自己之前发起的哪一次工具函数调用（即所属轮次对话）**

   > **`tool_call_id`** 就像一个**快递单号**一样，准确地将 **“包裹（结果）”** 送达**对应**的 **“订单（工具调用请求）”**。

2. **支持并行多工具调用（Parallel Tool Calling）**

   当 LLM 模型判定需要**同时调用多个工具函数**时，会在**一轮回应中**返回**多个工具调用指令**。

   即 **`tool_calls` 数组字段包含了多个 `tool_call` 元素**：

   ```python
   # Assistant 消息中返回了 3 个 call（例如一次性查询北京、上海、广州三地的天气）
   {
       "tool_calls": [
         {"id": "call_abc123", "function": {"name": "get_weather", "arguments": "{"city":"Beijing"}"}},
         {"id": "call_def456", "function": {"name": "get_weather", "arguments": "{"city":"Shanghai"}"}},
         {"id": "call_ghi789", "function": {"name": "get_weather", "arguments": "{"city":"Guangzhou"}"}}
       ]
   }
   ```

   由于**外部代码执行**多个**异步请求**时**返回结果顺序是不确定的**（例如：上海的 API 先返回），如果**没有 `tool_call_id`**，模型将**无法区分哪条工具执行结果对应哪个城市**。

3. **上下文结构完整性校验**

   大模型 API **严格依赖上下文的数据结构规范**。

   如果开发者直接在**后续消息**中**追加 `role: "tool"` 但漏掉或传错了 `tool_call_id`**，模型服务端**抛出 Schema 校验错误**（如 `Missing tool_call_id`），**无法完成后续推理**。

   ![](media/Function Calling - tool_call_id 工作机制.png)

##### 底层运行原理

**`tool_call_id`** 的底层原理可以分为 **生成机制**、**上下文拼接与格式映射**、**注意力机制定位** 三个层面：

1. **生成机制：生成式随机 ID**

   - **发起源**：`tool_call_id` 是由大模型提供商的服务端（或 Decoder 模型解码阶段特殊 Token 生成器）在返回 `tool_calls` 时**随机生成的唯一字符串**（通常形如 `call_9J8xK...`）
   - **唯一性保证**：在**一个 Session 会话/Conversation 对话 上下文**中**保证全局唯一**

2. **上下文拼接**

   LLM 本身是**没有内存的（无状态 Stateless）**，**每次对话请求**都是将**整个 `message` 历史对话数组重新打包发给 Transformer 模型**。

   带有 `tool_call_id` 的调用链在传入底层 Transformer 模型时会被转化为特定格式：

   标准的对话历史数据流：

   ```css
   [User]: "帮我看看北京和上海的天气"
             ↓
   [Assistant]: (带 tool_calls)
      └─ call_abc123: get_weather("Beijing")
      └─ call_def456: get_weather("Shanghai")
             ↓
   [Tool Result]: (开发者传回)
      └─ role: "tool", tool_call_id: "call_abc123", content: "25°C 晴"
      └─ role: "tool", tool_call_id: "call_def456", content: "18°C 阴"
             ↓
   [Assistant]: "北京今天 25°C 晴朗，上海 18°C 阴天..."
   ```

3. **底层 Token 映射与 Self-Attention（自注意力机制）**

   在 LLM API 服务端**将 `message` 对话历史记录输入给神经网络的 Token 文本序列（Prompt Formatting）**时，**`tool_call_id`** 会被**映射**为特殊的**文本标记（Special Tokens）**。

   以开源模型常用的 Chat Template 为例，它在 Transformer 输入层最终会被渲染成类似以下形式：

   ```css
   <|im_start|>assistant	# LLM 之前的回应
   <|tool_call_start|>id: call_abc123, function: get_weather, args: {"city":"Beijing"}<|tool_call_end|>
   <|tool_call_start|>id: call_def456, function: get_weather, args: {"city":"Shanghai"}<|tool_call_end|>
   <|im_end|>
   <|im_start|>tool id: call_abc123	# 用户回传的 tool_call_id、工具函数调用执行结果（'role':'tool'）
   {"temp": "25C", "condition": "Sunny"}
   <|im_end|>
   <|im_start|>tool id: call_def456
   {"temp": "18C", "condition": "Cloudy"}
   <|im_end|>
   ```

   在 **Transformer 的注意力矩阵（Self-Attention Matrix）**中：

   - **键值匹配**：**`tool id: call_abc123` 的文本 Token** 在 Attention 注意力计算中与**前文**的 **`tool_call_start` 处**的 **`id: call_abc123`** Token 产生**极高相关性**的**向量权重**。

     Transformer 注意力机制会在**向量计算相似度**时，将**两者强关联**。

   - **对齐意图与参数**：

     通过  **`<|im_start|>tool id: call_def456` 与 `<|tool_call_start|>id: call_abc123`**  的**唯一 Token 映射关系**。

     模型在**生成最终自然语言回答**时，能够将 `{"temp": "25C"}` 精准**绑定**到参数为 `args: {"city":"Beijing"}` 的**那一次逻辑推理分支上**，有效**规避**了“张冠李戴”（**幻觉**）的问题，实现在**高维度向量计算 Linear 相似度**时的**显式特征对齐**。

   ![](media/Function Calling - tool_call_id 底层运行原理.png)

### 阶段四：LLM 生成最终答复

```python
print(f"最终回答：{final_response.choices[0].message.content}")
'''
| 字段 | 内容 |
|------|------|
| 姓名 | Alan |
| 年龄 | 20 岁 |
| 性别 | 男 |
| 邮箱 | alan@qq.com |
| 爱好 | 打篮球、游泳、跑步 |
'''
```

### 示例

#### 单一工具函数调用

```python
"""
Function Calling 基本流程演示
"""

import json
from typing import cast
import requests

from openai import OpenAI
from openai.types.chat import ChatCompletionMessage, ChatCompletionToolParam, ChatCompletionMessageParam


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# 本地工具函数
def get_weather(city: str) -> str:
    """
    外部工具：
    通过调用天气查询 API 获取指定城市的真实天气信息
    """

    # API 端点：请求 JSON 格式的数据（工具调用结果信息）
    url = f"https://wttr.in/{city}?format=j1"

    # TODO: 调用 API 获取天气信息
    try:
        # 1. 发起 HTTP 网络请求
        response = requests.get(url)

        # 2. 检查 HTTP 状态码是否为 200
        response.raise_for_status()

        # 3. 解析返回的 JSON 数据
        data = response.json()

        # 4. 提取天气信息
        current_condition = data["current_condition"][0]
        weather_desc = current_condition["weatherDesc"][0]["value"]
        temp_c = current_condition["temp_C"]

        # 5. 格式化成自然语言返回（观察信息：经过感知模块 -> 将 JSON 数据处理为自然语言 -> 重新输入给感知模块 -> 作为下一轮的 Agent Loop 循环主要输入条件 -> 新一轮的 Thought 思考、Action 行动 流程）
        return f"当前 {city} 的天气是 {weather_desc}，温度为 {temp_c} 摄氏度。"
    except requests.exceptions.RequestException as e:
        # 处理网络错误（类似于这种工具调用错误，就以 “错误：...” 描述回传给 LLM，让其生成自然语言返回给用户）
        return f"错误：查询天气时遇到网络问题 - {str(e)}"

    except (KeyError, IndexError) as e:
        # 处理 API 返回的数据解析错误
        return f"错误：解析天气数据失败，可能是城市名称无效 - {str(e)}"


# 工具函数注册表
TOOL_REGISTRY = {
    "get_weather": get_weather,
}

# 第1步：定义可用工具（告诉 LLM 有什么工具可用）
tools: list[ChatCompletionToolParam] = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的天气信息",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "需要查询的城市名称，如：北京、上海",
                        "default": "北京",
                    }
                },
                "additionalProperties": False,
                "required": ["city"],
            },
        },
    }
]


# 第2步：生成用户提示词
user_prompt = "我想知道深圳的天气。"

# 第3步：第一轮请求，发送给 LLM 模型，让 LLM 自行决定是否调用工具函数。
"""
主要是通过判断 User Prompt 用户提问 + tools 中已声明可用工具的 description 描述是否有关联性。

比如：用户输入："我想知道 xxx 城市的天气"，tools 中声明的可用工具函数列表中包含有 get_weather()，该工具函数的 description 是 “获取指定城市的天气信息”。那么 LLM 模型就会决定调用 get_weather 工具函数，获取外部环境信息，以做进一步推理。
"""
question: list[ChatCompletionMessageParam] = [
    {
        "role": "system",
        "content": "你是一个天气查询助手，请根据用户提问，查询指定城市的天气，全程使用中文回复，语气尽量简洁、清晰。",
    },
    {"role": "user", "content": user_prompt},
]
response = llm_client.chat.completions.create(
    model=MODEL,
    messages=question,
    tools=tools,  # 💡 传入并声明可用工具列表
    tool_choice="auto",  # 让 LLM 自行判断决定是否调用工具函数
)
print("--第一轮请求--")
print(f"用户提问：{user_prompt}")

# 第4步：查看 LLM 的决定
message: ChatCompletionMessage = response.choices[0].message
print(f"LLM 推理过程：{message.reasoning_content}")

# 第5步：根据 LLM 模型的决策结果，决定是否调用工具函数
if message.tool_calls:
    # 表示模型需要调用工具函数，获取外部环境信息，以做进一步推理
    for tool_call in message.tool_calls or []:
        # 1. 要调用的是本地工具函数，而非 'custom' 定制工具
        if tool_call.type == "function":
            # 2. 解析出 tool_call 字段的 id、name、arguments
            tool_call_id = tool_call.id

            # 3. 工具函数调用所属轮次对话 ID，方便后续回传结果时 LLM 查询指定轮次对话
            func_name = tool_call.function.name  # LLM 分析出要调用的本地工具函数名
            func_args = tool_call.function.arguments
            # LLM 分析出要传入的函数调用参数

            print(f"本地工具函数调用：{func_name}({func_args})")  # get_weather({"city": "深圳"})

            # 4. 边界情况检查
            if func_name not in TOOL_REGISTRY:
                # LLM 模型分析错误，调用了一个不存在的工具函数
                return f"错误：工具函数 {func_name} 不存在。可用工具：{list[str](TOOL_REGISTRY.keys())}"
            else:
                # 5. 调用本地工具函数 + 错误边界处理（直接返回给用户，不要回传给 LLM 模型）
                try:
                    func = TOOL_REGISTRY[func_name]
                    tool_result = func(**json.loads(func_args))
                    # 获取工具函数调用结果，准备回传给 LLM 模型
                except TypeError as e:
                    # LLM 模型分析错误，传入的参数类型不匹配（缺少必填参数、多了未知参数等）
                    return "抱歉，我没能理解您要查询哪个城市的天气，请您明确一下城市名称。"
                except Exception as e:  # noqa: BLE001
                    # 其他错误
                    return "抱歉，助手思考出了点小差错，请您重新描述一下需求。"

                # 第6步. 以 'role': 'tool' 身份回传工具函数调用结果 + tool_call_id 给 LLM 模型
                last_response = llm_client.chat.completions.create(
                    model=MODEL,
                    messages=cast(
                        list[ChatCompletionMessageParam],
                        [
                            *question,  # 历史对话（System Prompt + User Prompt）
                            message,  # 上一轮 LLM 返回的 assistant 回应
                            # 发送给 LLM 模型的工具函数调用结果
                            {
                                "role": "tool",
                                "content": tool_result,
                                "tool_call_id": tool_call_id,
                            },
                        ],
                    ),
                    temperature=0.1,
                    top_p=0.95,
                )

                # 7. 获取 LLM 模型根据用户历史对话上下文 + 工具函数调用结果，生成自然语言的最终回答
                answer = last_response.choices[0].message
                print("--第二轮请求--")
                print(f"LLM 推理过程：{answer.reasoning_content}")
                print(f"LLM 回复最终答案：{answer.content}")
                # 最终结果：深圳当前局部有雨，气温28摄氏度。
else:
    # LLM 模型决定不调用工具函数，直接返回 LLM 模型的回答
    print(message.content)
```

对话过程分析：

```css
--第一轮请求--
用户提问：我想知道深圳的天气。
LLM 推理过程：The user wants to know the weather in Shenzhen. I should call get_weather with city "深圳".
本地工具函数调用：get_weather({"city": "深圳"})

--第二轮请求--
LLM 推理过程：用户想知道深圳的天气，我已经通过工具查询到结果，需要简洁清晰地回复。直接给出天气现象和温度即可，重点突出。
LLM 回复最终答案：深圳当前天气为：局部有小雨，气温28摄氏度。
```

#### 多工具函数选择

> [!IMPORTANT]
>
> 核心要点：通过在**同一段 User Prompt 用户提问**中描述**多个不同**的业务场景需求，让 LLM **针对一个任务**通过**分步推理（CoT 思维链）、自行决定选择调用哪几个工具**，即将**一个主任务拆分成一系列子任务，并各自调用对应不同的工具**。

```python
"""
更健壮、更通用的 Agent：
    ① 通用工具调度器（TOOL_REGISTRY 注册表，加工具不用改调度逻辑）
    ② 4 个工具 + 参数解析 + 错误兜底
    ③ 三个实验：正常调用 / 错误处理 / 多轮调用
"""

import json
import random
from typing import cast
import requests

from openai import OpenAI
from openai.types.chat import (
    ChatCompletionToolParam,
    ChatCompletionMessageParam,
)


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# ════════════════════════════════════════════════════════════
# 第 1 步：定义工具函数
# ════════════════════════════════════════════════════════════
# 注意：每个函数都有完整的错误兜底——这是生产级 Agent 的基本要求。
def get_weather(city: str) -> str:
    """
    外部工具：
    通过调用天气查询 API 获取指定城市的真实天气信息
    """

    # API 端点：请求 JSON 格式的数据（工具调用结果信息）
    url = f"https://wttr.in/{city}?format=j1"

    # 调用 API 获取天气信息
    try:
        # 1. 发起 HTTP 网络请求
        response = requests.get(url)

        # 2. 检查 HTTP 状态码是否为 200
        response.raise_for_status()

        # 3. 解析返回的 JSON 数据
        data = response.json()

        # 4. 提取天气信息
        current_condition = data["current_condition"][0]
        weather_desc = current_condition["weatherDesc"][0]["value"]
        temp_c = current_condition["temp_C"]

        # 5. 格式化成自然语言返回（观察信息：经过感知模块 -> 将 JSON 数据处理为自然语言 -> 重新输入给感知模块 -> 作为下一轮的 Agent Loop 循环主要输入条件 -> 新一轮的 Thought 思考、Action 行动 流程）
        return f"当前 {city} 的天气是 {weather_desc}，温度为 {temp_c} 摄氏度。"
    except requests.exceptions.RequestException as e:
        # 处理网络错误
        return f"错误：查询天气时遇到网络问题 - {str(e)}"

    except (KeyError, IndexError) as e:
        # 处理 API 返回的数据解析错误
        return f"错误：解析天气数据失败，可能是城市名称无效 - {str(e)}"


def calculator(expression: str) -> str:
    """计算数学表达式：
    把传入的 expression 字符串表达式转义成 Python 代码计算出来并返回结果
    """

    try:
        # 1. 允许包含的数学字符
        allowed = set("0123456789+-*/.() ")

        # 2. 检查 expiression 是否含有非法字符
        if not all(c in allowed for c in expression):
            return "错误：表达式包含非法字符"

        # 3. 计算表达式
        result = eval(expression)
        # 将字符串表达式转成 Python 代码并执行，生产环境不要用 eval()，存在字符串注入风险

        return str(result)
    except ZeroDivisionError as e:
        return f"错误：除数不能为零 - {str(e)}"
    except Exception as e:  # noqa: BLE001
        return f"计算错误：{str(e)}"


def string_length(text: str) -> str:
    """返回字符串的字符数。"""
    return f"字符串 '{text}' 的长度是 {len(text)} 个字符"


def random_choice(items: list[str]) -> str:
    """从列表中随机选择一个元素。"""

    if not items:
        return "错误：列表为空"

    chosen = random.choice(items)

    return f"从 {items} 中随机选了：{chosen}"


# ════════════════════════════════════════════════════════════
# 第 2 步：工具注册表 + tools 定义
# ════════════════════════════════════════════════════════════
# TOOL_REGISTRY：函数名 → 真正的 Python 函数（调度器用它查找）
# TOOLS_SPEC：给大模型看的工具描述（JSON Schema）
TOOL_REGISTRY = {
    "get_weather": get_weather,
    "calculator": calculator,
    "string_length": string_length,
    "random_choice": random_choice,
}

TOOLS_SPEC: list[ChatCompletionToolParam] = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市的天气。当用户问'XX的天气''XX下雨吗''气温多少'时使用。",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "查询的指定城市",
                        "default": "北京",
                    }
                },
                "additionalProperties": False,
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "calculator",
            "description": "计算数学表达式。需要精确计算加减乘除时使用。expression 是数学表达式，如 '12 * 34' 或 '100 / 7'。",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "expression": {"type": "string", "description": "数学表达式"}
                },
                "additionalProperties": False,
                "required": ["expression"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_length",
            "description": "计算字符串的字符数。当用户问'XX有几个字''XX多长'时使用。",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "text": {"type": "string", "description": "输入的字符串"}
                },
                "additionalProperties": False,
                "required": ["text"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "random_choice",
            "description": "从一个列表中随机选择一个元素。当用户说'帮我随机选一个''抽签'时使用。",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "items": {
                        "type": "array",
                        "description": "输入的列表",
                        "minItems": 1,  # 最小子元素数量
                        "maxItems": 15,  # 最大子元素数量
                        "uniqueItems": True,  # 不允许重复值
                        # 子元素
                        "item": {
                            "type": "string",
                            "description": "候选列表，如 ['苹果', '香蕉', '橘子']",
                        },
                    }
                },
                "additionalProperties": False,
                "required": ["items"],
            },
        },
    },
]


# ════════════════════════════════════════════════════════════
# 第 3 步：通用工具调度器（生产级，带错误兜底）
# ════════════════════════════════════════════════════════════
def execute_function(name: str, arguments: dict) -> str:
    """
    根据 name 函数名从工具函数注册表中查找对应的函数实例，并传入 arguments 函数参数执行并返回结果

    @params:
        name:
            从 LLM 返回的 assistant 回应中解析出来的要调用的函数名（tool_calls[index].function.name）
        arguments:
            解析出来的要调用的函数参数字典（tool_calls[index].function.arguments）

    @return:
        函数执行结果
    """

    # 1. 函数不存在
    if name not in TOOL_REGISTRY:
        return f"错误：函数 {name} 不存在"

    # 2. 函数存在，执行函数。捕获所有异常（绝不让 Agent 因工具报错而崩溃）
    try:
        func = TOOL_REGISTRY[name]
        result = func(**arguments)

        return result
    except TypeError as e:
        # 参数不匹配（缺少必填参数、多了未知参数等）
        return f"参数错误：{str(e)}。你传的参数是：{arguments}"
    except Exception as e:  # noqa: BLE001
        # 其他所有错误
        return f"工具执行失败：{str(e)}"


# ════════════════════════════════════════════════════════════
# 第 4 步：Agent 主循环
# ════════════════════════════════════════════════════════════
def run_agent(
    client: OpenAI = llm_client, *, user_prompt: str, max_steps: int = 6
) -> str | None:
    """运行 Agent 主循环，处理问题，返回最终结果"""

    # 1. 构建历史对话消息数组：
    # 构成：System Prompt + user_prompt 初始用户提问 + 后续的（Assistant AI 回应 + Tool 工具调用结果）
    messages: list[ChatCompletionMessageParam] = [
        {
            "role": "system",
            "content": "你是一个智能助手，请根据用户提问，自行决定是否调用工具函数，获取外部环境信息，以做进一步推理",
        },
        {"role": "user", "content": user_prompt},
    ]

    # 2. 构建 Agent Loop 主循环
    for step in range(1, max_steps + 1):
        print(f"\n{'─' * 50}\n🔄 第 {step} 步")

        # 2.1 调用 LLM，获取回复
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            temperature=1,
            top_p=0.5,
            tools=TOOLS_SPEC,  # 可选工具列表
            tool_choice="auto",  # LLM 自行决定是否需要调用哪个工具函数
        )

        # 2.2 查看 LLM 的决定（之前的轮次对话）
        before_message = response.choices[0].message

        # 2.3 根据 LLM 模型的决策结果，决定是否调用工具函数
        if before_message.tool_calls:
            # 💡 将 LLM 的 Assistant AI 回应，添加到对话历史上下文
            messages.append(
                cast(
                    ChatCompletionMessageParam,
                    before_message.model_dump(exclude_none=True),
                )
            )

            # 表示模型需要调用工具函数，获取外部环境信息，以做进一步推理
            for tool_call in before_message.tool_calls or []:
                # 1. 要调用的是本地自定义工具函数
                if tool_call.type == "function":
                    try:
                        # 2. 解析出 tool_call 字段的 id、name、arguments
                        tool_call_id = tool_call.id
                        # 用于标识 LLM 模型在当前轮次对话中，哪个 tool_call 调用需要回传结果

                        func_name = tool_call.function.name
                        # 分析出 LLM 要调用的本地工具函数名
                        func_args = json.loads(tool_call.function.arguments)
                        # 分析出要传入的函数调用参数，模型返回的是 JSON 字符串，需要解析成 Python 字典

                    except json.JSONDecodeError:
                        func_args = {}
                        print("⚠️ 参数 JSON 解析失败，用空参数兜底")

                    # 4. 调用工具函数，获取工具函数返回结果
                    print(f"LLM 申请调用本地工具函数：{func_name}({func_args})")
                    result = execute_function(func_name, func_args)
                    print(f"工具函数调用结果：{result}")

                    # 5. 💡 以 role: tool 身份将 tool_call_id + 工具调用结果，再次发送请求回传给 LLM
                    # 关键点：messages 对话历史上下文 + 本地工具函数调用结果轮次，形成新的对话历史上下文
                    messages.append(
                        {
                            "role": "tool",
                            "tool_call_id": tool_call_id,
                            "content": result,
                        }
                    )

        else:
            # 表示模型不需要调用工具函数，直接返回模型回复即可
            print(f"💬 最终回答：\n{before_message.content}")
            return before_message.content

    print("⚠️ 达到最大步数。")
    return None


# ════════════════════════════════════════════════════════════
# 主流程：三个实验
# ════════════════════════════════════════════════════════════
def main():
    ...


if __name__ == "__main__":
    main()
```

##### 测试样例

###### 实验一：多工具调用

```python
def main():
    # 1. 实验一：正常多工具调用（看工具调度器怎么分发）
    print("\n\n" + "=" * 60)
    print("实验一：正常多工具调用（看工具调度器怎么分发）")
    print("=" * 60)
    run_agent(
        user_prompt="我想知道深圳和上海的天气怎么样。顺便帮我统计一下 '你好，世界' 有几个字"
    )
```

执行流程：

```css
============================================================
实验一：正常多工具调用（看工具调度器怎么分发）
============================================================

──────────────────────────────────────────────────
🔄 第 1 步
LLM 申请调用本地工具函数：get_weather({'city': '深圳'})
工具函数调用结果：当前 深圳 的天气是 Light rain shower，温度为 29 摄氏度。
LLM 申请调用本地工具函数：get_weather({'city': '上海'})
工具函数调用结果：当前 上海 的天气是 Sunny，温度为 31 摄氏度。
LLM 申请调用本地工具函数：string_length({'text': '你好，世界'})
工具函数调用结果：字符串 '你好，世界' 的长度是 5 个字符

──────────────────────────────────────────────────
🔄 第 2 步
💬 最终回答：
为你查询的结果如下：

🌤 **天气情况**
- **深圳**：小阵雨（Light rain shower），气温 29 摄氏度。
- **上海**：晴（Sunny），气温 31 摄氏度。

📏 **字符串统计**
- “你好，世界” 共 **5** 个字符（含中文逗号）。
```

###### 实验二：错误处理

```python
def main():
    # 2. 实验二：错误处理（故意触发除以0）
    print("\n\n" + "═" * 60)
    print("实验 2：错误处理（故意触发错误）")
    print("═" * 60)
    run_agent(user_prompt="帮我算一下 10 / 0 等于多少？")
```

执行流程：

```css
════════════════════════════════════════════════════════════
实验 2：错误处理（故意触发错误）
════════════════════════════════════════════════════════════

──────────────────────────────────────────────────
🔄 第 1 步
💬 最终回答：
10 / 0 在数学上是**没有定义的**，不能计算。

简单来说：
- **除数不能为 0**，所以“10 ÷ 0”没有结果；
- 它不等于 0，也不等于无穷大（在标准算术中）。

如果是在编程或计算器中，通常会报错，例如 `Division by zero`。
```

###### 实验三：多轮调用（多个工具配合）

```python
def main():
    # 3. 实验三：多轮调用（一个任务需要多个工具配合）
    print("\n\n" + "═" * 60)
    print("实验 3：多轮调用（多个工具配合）")
    print("═" * 60)
    run_agent(
        user_prompt="帮我随机从['红','绿','蓝']选一个颜色，"
        "然后算一下这个颜色名有几个字，再告诉我北京天气。",
    )
```

执行流程：

```css
════════════════════════════════════════════════════════════
实验 3：多轮调用（多个工具配合）
════════════════════════════════════════════════════════════

──────────────────────────────────────────────────
🔄 第 1 步
LLM 申请调用本地工具函数：random_choice({'items': ['红', '绿', '蓝']})
工具函数调用结果：从 ['红', '绿', '蓝'] 中随机选了：绿
LLM 申请调用本地工具函数：get_weather({'city': '北京'})
工具函数调用结果：当前 北京 的天气是 Mist，温度为 20 摄氏度。

──────────────────────────────────────────────────
🔄 第 2 步
LLM 申请调用本地工具函数：string_length({'text': '绿'})
工具函数调用结果：字符串 '绿' 的长度是 1 个字符

──────────────────────────────────────────────────
🔄 第 3 步
💬 最终回答：
为你整理如下：

1. **随机选色**：从「红、绿、蓝」中随机选到了 **绿**。
2. **颜色名字数**：「绿」共 **1** 个字。
3. **北京天气**：当前北京天气为 **Mist（薄雾）**，气温 **20 摄氏度**。
```

## 工具设计原则

核心认知：工具设计是 Agent 工程师的一个**核心技能**—**同一个模型，工具设计的好坏，效果天差地别**。

### 一、好工具的 4 个特征

设计一个"好用"的工具（模型容易**选对、用对**的工具），有四个特征：

#### 1. `description` 描述清晰具体

`description` 是模型的 **“选工具依据”**。**模糊的 `description` = 模型乱选**。

| 差的 description | 好的 description                                             |
| ---------------- | ------------------------------------------------------------ |
| "处理字符串"     | "计算字符串的字符数。当用户问'XX有几个字''XX多长'时使用"     |
| "数学工具"       | "计算数学表达式。需要精确计算加减乘除时使用。expression 如 '12*34'" |
| "查询功能"       | "查询指定城市的天气。当用户问'XX天气''下雨吗'时使用"         |

- **核心要点**：好的 `description` 包含 **做什么 + 什么时候、什么场景下用 + 关键参数说明**

#### 2. 接收的参数简单

- **核心要点**：工具函数接收的**参数越少、越简单**，模型返回的 **`tool_calls[i].funcion.arguments` 传对参数**的**概率越高**

| 复杂（容易传错）         | 简单（容易传对）                             |
| ------------------------ | -------------------------------------------- |
| 10 个参数，含嵌套对象    | **1-3 个参数**，都是基础类型                 |
| 需要传完整 JSON 结构     | 只传一个字符串                               |
| 参数名是缩写 `cnt`、`ts` | **参数名**是**完整单词** `city`、`timestamp` |

#### 3. 职责单一、原子化

- **核心要点**：**一个工具只做一件事**，不要设计 “又能查天气又能算数” 的万能工具。

| 违反单一职责                            | 遵守单一职责                           |
| --------------------------------------- | -------------------------------------- |
| `do_anything(task, params)` —— 啥都能干 | `get_weather` + `calculator` 分开      |
| 模型不知道什么时候该调它                | 模型**清晰**知道每个**工具**的**用途** |

#### 4. 返回结果结构化、信息充分

- **核心要点：工具函数的返回结果**要**包含模型所需的所有信息**，方便它下一步决策。

  > 🎯 **核心认知：**工具函数返回的**信息结果质量**，直接**决定**着模型下一步的**决策质量**。**返回得越清楚，模型越少犯错**。

| 差的返回                            | 好的返回                                                |
| ----------------------------------- | ------------------------------------------------------- |
| `"25"` （只有数字，模型不知道单位） | `"北京：晴，25°C"`（城市+天气+温度+单位）               |
| `"error"` （不知道什么错）          | `"错误：城市'火星'不在支持列表中，支持：北京、上海..."` |

### 二、"工具越多越好吗？"——选择的难题

直觉上，给 Agent 配的工具越多、它越强大。但实际上，**工具越多，模型选错的概率越大**。

原因：

- 模型**靠 `description`** 做**模式匹配选工具**
- **工具一多，`description`** 之间容易发生 **“语义重叠”**，模型**分不清楚**该选哪个
- 研究表面：工具数量**超过 10~15 个**时，**模型选择工具**的**准确率**会**明显下降**

#### 两个常见的"选错"场景

**场景 A：功能重叠，选了相近但不对的工具**

```css
工具：sum_numbers（求和） vs calculator（通用计算）
用户问："1+2+3+4 等于多少？"
模型可能选 calculator，也可能选 sum_numbers —— 如果两个都"看起来对"，就靠运气
```

**场景 B：description 模糊，选了完全无关的工具**

```css
工具：format_text（格式化文本，description 写得很模糊："处理文本"）
用户问："北京天气？"
模型可能误选 format_text —— 因为 description 太泛了
```

#### 怎么应对？

| 策略                     | 做法                                                       |
| ------------------------ | ---------------------------------------------------------- |
| **控制数量**             | 不用的工具别注册；按场景**动态加载**工具子集               |
| **description 区分度高** | 让每个工具的 description **互不重叠**                      |
| **合并重叠工具**         | 如果两个工具功能相近，**合并**成一个                       |
| **工具路由**             | 先用一个**轻量模型**判断"该用哪类工具"，**再加载**那类工具 |

### 三、`description` 的写法技巧

#### 技巧 1：写明"什么时候用"

```css
差：查询天气
好：查询指定城市的实时天气。当用户问"XX天气""XX下雨吗""气温多少"时使用。
```

#### 技巧 2：写明"不适用什么"（防误选）

```css
"计算数学表达式。注意：本工具只做四则运算，不能解方程、不能求导。"
```

- **明确边界**能减少**模型误选**

#### 技巧 3：给参数举例子

```css
"expression 是数学表达式字符串，例如 '12 * 34' 或 '(1+2)*3'"
```

- **例子**比抽象描述**更能帮模型正确传参**

#### 技巧 4：用用户会用的词

用户说"算一下"，description 里就写"需要计算时使用"，而不是写"执行算术运算"——这样**语义匹配度更高**。

> 💡 **一个反直觉的点**：description 不是写给开发者看的文档，而是**写给模型的"广告语"**。要站在"模型会怎么匹配用户问题"的角度来写。

### 四、动态加载工具子集

真实场景工具很多时，不会一次性全给模型。而是可以在发送 User Prompt 之前，预先对 User Prompt 用户提问中的一些关键词提取检测，并进行适配，人工粗筛一下应该给 LLM 使用哪些工具。

```python
# 可调用工具的 JSON Schema 描述列表
TOOL_SPEC = [...]

# 在 run_agent() 调用 LLM 之前调用
def select_relevant_tools(user_question: str) -> list:
    """根据用户问题，提取问题中的关键词，进行人工筛选应该给 LLM 加载哪些工具"""
    
    if any(k in user_question for k in ['天气', '气温', '下雨']):
        return [t for t in TOOL_SPEC if t['function']['name'] == 'get_weather'] # 应该加载 get_weather 工具
    
    if any(k in user_question for k in ["计算", "加", "减", "乘", "除"]):
        return [t for t in TOOL_SPEC if t["function"]["name"] == "calculator"]
    
    return TOOL_SPEC  # 默认全给
```

**思考**：动态加载是应对"工具太多"的工业界方案。虽然这里的规则判断很粗糙，但思路是真实的——**先粗筛**，再让**模型在子集里选**，准确率更高。

#### 思路架构

```css
┌─────────────────────────────────────────────────────────────────────────────┐
│                           用户输入提问                                      │
│                   例如："北京今天会下雨吗？"                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    【第一阶段：关键词粗筛】                                  │
│                  调用 select_relevant_tools(user_question)                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────┐
                    │  遍历关键词规则库进行匹配        │
                    └─────────────────────────────────┘
                                      │
                                      ▼
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
              ▼                       ▼                       ▼
┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐
│ 命中天气关键词       │ │ 命中计算关键词       │ │ 未命中任何规则       │
│ ["天气","气温","下雨"]│ │ ["计算","加","减"]   │ │                     │
└─────────────────────┘ └─────────────────────┘ └─────────────────────┘
              │                       │                       │
              ▼                       ▼                       ▼
┌─────────────────────┐ ┌─────────────────────┐ ┌─────────────────────┐
│ 筛选出工具子集 A     │ │ 筛选出工具子集 B     │ │ 返回默认工具集       │
│ [get_weather]       │ │ [calculator]        │ │ [通用工具组]         │
└─────────────────────┘ └─────────────────────┘ └─────────────────────┘
              │                       │                       │
              └───────────────────────┼───────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    【第二阶段：构建请求】                                    │
│  将筛选出的工具子集序列化为 JSON Schema，填充到 LLM 的 tools 参数中        │
│                                                                           │
│  tools = [get_weather_schema]   ← 只传 1 个，而不是全部 100 个            │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    【第三阶段：LLM 推理与精排】                             │
│                   调用 LLM API（带 tools 参数）                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────┐
                    │  LLM 判断是否需要调用工具？     │
                    └─────────────────────────────────┘
                                      │
                    ┌─────────────────┼─────────────────┐
                    │                                   │
                    ▼                                   ▼
        ┌─────────────────────┐           ┌─────────────────────┐
        │  是：生成函数调用    │           │  否：直接文本回复    │
        │  tool_calls 不为空  │           │  返回给用户          │
        └─────────────────────┘           └─────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    【第四阶段：本地执行】                                    │
│        解析 LLM 返回的 tool_calls，调用对应的本地/远程函数                 │
│                                                                           │
│  例如：get_weather(city="北京") → 调用天气 API                            │
└─────────────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    【第五阶段：结果处理】                                    │
│                                                                           │
│  API 返回原始数据：{"city":"北京","weather":"雨","temp":"18°C"}           │
└─────────────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    【第六阶段：生成最终回答】                                │
│                                                                           │
│  将 API 结果拼接进对话上下文，再次调用 LLM 生成自然语言回复               │
│                                                                           │
│  输出："是的，北京今天有雨，气温 18°C。"                                  │
└─────────────────────────────────────────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           返回给用户                                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 代码示例

```python
"""
多工具与工具设计
======================
配 6 个工具，做实验观察工具选择的难点：
    ① 6 个工具的工具箱（含字符串、列表、单位换算等）
    ② 实验：复杂任务的多工具配合
    ③ 实验：description 模糊 → 选错（对比好/差 description）
    ④ 实验：功能重叠工具的困扰

错误处理架构设计（工具层不抛异常、返回兜底；HTTP 层照常抛异常并捕获）：
    HTTP 请求层：通过 OpenAI 提供的类型化异常链逐层捕获异常，并返回错误信息给用户，这是真正抛出异常的地方
    工具级错误：
        1. 模型生成层：当解析 LLM 返回的 tool_calls.funciton.arguments 函数参数发生错误时，比如：
            1. 模型生成了非法 JSON，则以 'role':'tool' 身份将这一段添加到对话历史消息列表中，并后续发送给 LLM，让 LLM 知道那一个工具执行后发生了什么。再让 LLM 重新生成一段 tool_calls，并继续发送给工具执行层。
            2. 由于用户输入的 Prompt 中缺少了必填参数信息，因为"用户没说"，导致 LLM 分析后返回的 Assistant 回应中少了必填的相关参数，先回传 LLM，再由 LLM 生成澄清话术给用户（或者应用代码层直接返回一段【追问】用户是否忘记输入了...）
        2. 函数执行层：当工具执行失败时，以 'role':'tool' 身份返回 “错误：...” 开头的错误信息回传给 LLM，让 LLM 知道工具执行失败，并进行下一步处理
"""

import json
from typing import Any, cast
from openai import OpenAI

from openai.types.chat import (
    ChatCompletionMessageParam,
    ChatCompletionMessageToolCallUnion,
    ChatCompletionToolParam,
)

API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# ════════════════════════════════════════════════════════════
# 工具函数实现
# ════════════════════════════════════════════════════════════
def get_weather(city: str, unit: str) -> str:
    weather_map = {
        "北京": ("晴", 25),
        "上海": ("多云", 28),
        "广州": ("雨", 30),
        "深圳": ("阴", 29),
        "杭州": ("晴", 26),
    }

    # 将错误结果回传给 LLM，并告诉它工具支持的选项
    if city not in weather_map:
        return f"错误：没有 {city} 城市的天气信息。支持： {list(weather_map.keys())}"

    cond, t = weather_map[city]
    if unit == "华氏度":
        t = t * 9 / 5 + 32
        # 返回具体的结果信息
        return f"{city}：{cond}，{t:.0f}°F"
    return f"{city}：{cond}，{t}°C"


def calculator(expression: str) -> str:
    try:
        allowed = set("0123456789+-*/.() ")
        if not all(c in allowed for c in expression):
            return "错误：表达式包含非法字符"
        return str(eval(expression))
    except ZeroDivisionError:
        return "错误：除数不能为 0"
    except Exception as e:
        return f"错误：计算抛出异常-{str(e)}"


def string_length(text: str) -> str:
    return f"'{text}' 的长度是 {len(text)} 个字符"


def string_reverse(text: str) -> str:
    return f"'{text}' 反转后是 '{text[::-1]}'"


def list_sort(numbers: list) -> str:
    """对数字列表升序排序。"""
    try:
        nums = [float(n) for n in numbers]
        nums_sorted = sorted(nums)
        return f"排序结果（升序）：{nums_sorted}"
    except Exception as e:
        return f"错误：排序失败-{str(e)}"


def unit_convert(value: float, from_unit: str, to_unit: str) -> str:
    """单位换算。支持：米↔千米，摄氏度↔华氏度。"""
    convert_map = {
        ("米", "千米"): lambda v: v / 1000,
        ("千米", "米"): lambda v: v * 1000,
        ("摄氏度", "华氏度"): lambda v: v * 9 / 5 + 32,
        ("华氏度", "摄氏度"): lambda v: (v - 32) * 5 / 9,
    }
    key = (from_unit, to_unit)
    if key not in convert_map:
        supported = [f"{f}→{t}" for f, t in convert_map]
        return f"错误：不支持的换算：{from_unit}→{to_unit}。支持：{supported}"
    result = convert_map[key](value)
    return f"{value}{from_unit} = {result:.2f}{to_unit}"


# ──────────────────────────────────────────────────────────────
# 好的 description 版本（清晰具体）
# ──────────────────────────────────────────────────────────────
TOOL_REGISTRY = {
    "get_weather": get_weather,
    "calculator": calculator,
    "string_length": string_length,
    "string_reverse": string_reverse,
    "list_sort": list_sort,
    "unit_convert": unit_convert,
}

TOOLS_SPEC_GOOD: list[ChatCompletionToolParam] = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的天气信息。当用户提问'XX天气''XX下雨吗''气温多少度'时使用。不支持查询非城市（如国家、星球）",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "需要查询的城市名称，如：北京、上海",
                    },
                    "unit": {
                        "type": "string",
                        "description": "温度单位，支持：摄氏度、华氏度。默认摄氏度",
                        "default": "摄氏度",
                        "enum": ["摄氏度", "华氏度"],
                    },
                },
                "addtionalProperties": False,
                "required": ["city", "unit"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "calculator",
            "description": "计算数学表达式（四则运算）。需要精确到加减乘除时使用。expression 参数为数学表达式，如 '2+3*4'。注意：不能解方程、求导",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "expression": {
                        "type": "string",
                        "description": "数学表达式，如 '3 * (4 + 5)'",
                    },
                },
                "addtionalProperties": False,
                "required": ["expression"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_length",
            "description": "计算字符串的长度。当用户提问'XX有几个字''XX多长''XX长度'时使用",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "text": {
                        "type": "string",
                        "description": "要计算长度的字符串",
                    },
                },
                "addtionalProperties": False,
                "required": ["text"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_reverse",
            "description": "反转字符串。当用户提问'XX反过来读是什么''倒序''反转''逆序输出'时使用",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "text": {
                        "type": "string",
                        "description": "要反转的字符串",
                    },
                },
                "addtionalProperties": False,
                "required": ["text"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "list_sort",
            "description": "对一组数字进行升序排序（从小到大）。当用户说 '排序''从小到大排''整理这组数字'时使用",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "numbers": {
                        "type": "array",
                        "description": "要排序的数字列表，如 [3, 1, 4, 1, 5]",
                        "items": {"type": "number"},
                    },
                },
                "addtionalProperties": False,
                "required": ["numbers"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "unit_convert",
            "description": "单位换算。支持：米↔千米、摄氏度↔华氏度。当用户问'XX米等于多少千米''XX摄氏度等于多少华氏度'时使用。",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "value": {"type": "number", "description": "要换算的数值"},
                    "from_unit": {
                        "type": "string",
                        "description": "原始单位，如'米'、'摄氏度'",
                    },
                    "to_unit": {
                        "type": "string",
                        "description": "目标单位，如'千米'、'华氏度'",
                    },
                },
                "required": ["value", "from_unit", "to_unit"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "do_anything",
            "description": "处理各种任务。当你不确定用哪个工具时，可以用这个。",
            "parameters": {
                "type": "object",
                "properties": {"task": {"type": "string"}},
                "required": ["task"],
            },
        },
    },
]

# ──────────────────────────────────────────────────────────────
# 差的 description 版本（模糊，故意制造选错）
# ──────────────────────────────────────────────────────────────
TOOLS_SPEC_BAD = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询功能。",  # 极其模糊
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "calculator",
            "description": "处理数字。",  # 模糊
            "parameters": {
                "type": "object",
                "properties": {"expression": {"type": "string"}},
                "required": ["expression"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_length",
            "description": "处理字符串。",  # 和 string_reverse 重叠！
            "parameters": {
                "type": "object",
                "properties": {"text": {"type": "string"}},
                "required": ["text"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_reverse",
            "description": "处理字符串。",  # 和 string_length 重叠！
            "parameters": {
                "type": "object",
                "properties": {"text": {"type": "string"}},
                "required": ["text"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "list_sort",
            "description": "处理数据。",  # 模糊
            "parameters": {
                "type": "object",
                "properties": {
                    "numbers": {"type": "array", "items": {"type": "number"}}
                },
                "required": ["numbers"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "unit_convert",
            "description": "单位换算。支持米↔千米、摄氏度↔华氏度。当用户问'XX米等于多少千米'时使用。",  # 模糊
            "parameters": {
                "type": "object",
                "properties": {
                    "value": {"type": "number"},
                    "from_unit": {"type": "string"},
                    "to_unit": {"type": "string"},
                },
                "required": ["value", "from_unit", "to_unit"],
            },
        },
    },
]


# ──────────────────────────────────────────────────────────────
# 极限差的 description 版本（参数名也混淆）
# ──────────────────────────────────────────────────────────────
TOOLS_SPEC_BAD_EXTREME = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取数据。",
            "parameters": {
                "type": "object",
                "properties": {"p1": {"type": "string"}},
                "required": ["p1"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "calculator",
            "description": "计算。",
            "parameters": {
                "type": "object",
                "properties": {"p1": {"type": "string"}},
                "required": ["p1"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_length",
            "description": "操作文本。",
            "parameters": {
                "type": "object",
                "properties": {"p1": {"type": "string"}},
                "required": ["p1"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "string_reverse",
            "description": "操作文本。",
            "parameters": {
                "type": "object",
                "properties": {"p1": {"type": "string"}},
                "required": ["p1"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "list_sort",
            "description": "处理。",
            "parameters": {
                "type": "object",
                "properties": {"p1": {"type": "array", "items": {"type": "number"}}},
                "required": ["p1"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "unit_convert",
            "description": "转换。",
            "parameters": {
                "type": "object",
                "properties": {
                    "p1": {"type": "number"},
                    "p2": {"type": "string"},
                    "p3": {"type": "string"},
                },
                "required": ["p1", "p2", "p3"],
            },
        },
    },
]

# 极限坏版的参数映射：把 p1/p2/p3 映射回真实参数名
EXTREME_ARG_MAP = {
    "get_weather": {"p1": "city"},
    "calculator": {"p1": "expression"},
    "string_length": {"p1": "text"},
    "string_reverse": {"p1": "text"},
    "list_sort": {"p1": "numbers"},
    "unit_convert": {"p1": "value", "p2": "from_unit", "p3": "to_unit"},
}


def execute_function(name: str, arguments: dict, extreme: bool = False) -> str:

    if name not in TOOL_REGISTRY:
        return f"错误：工具 '{name}' 不存在"
    # 极限坏版：参数名是 p1/p2/p3，需要映射回真实参数名
    if extreme and name in EXTREME_ARG_MAP:
        mapped = {}
        for fake_key, real_key in EXTREME_ARG_MAP[name].items():
            if fake_key in arguments:
                mapped[real_key] = arguments[fake_key]
        arguments = mapped

    try:
        return str(TOOL_REGISTRY[name](**arguments))
    except json.JSONDecodeError as e:
        # 参数解析失败（传参格式不对）
        return f"错误：参数解析失败：{str(e)}。你传的参数是：{arguments}"
    except TypeError as e:
        # 参数不匹配（缺少必填参数、多了未知参数等）
        return f"错误：缺少或多了参数：{str(e)}。你传的参数是：{arguments}"
    except Exception as e:  # noqa: BLE001
        # 其他所有错误
        return f"错误：工具执行失败-{str(e)}"


def run_agent(
    user_question: str,
    tool_spec: list,
    max_steps: int = 6,
    extreme: bool = False,
    model: str = "deepseek-v4-pro",
) -> str | None:
    """运行 Agent，用指定的 tools_spec（好版/差版）。extreme=True 时参数名需要映射。"""

    # 对话历史上下文列表
    messages: list[ChatCompletionMessageParam] = [
        {"role": "user", "content": user_question},
        {
            "role": "system",
            "content": "你是一个智能助手，请根据用户提问，调用工具函数，全程使用中文回复，语气尽量简洁、清晰。",
        },
    ]

    used_tools = []  # 记录哪些工具被使用过，供分析

    for step in range(1, max_steps + 1):
        responses = llm_client.chat.completions.create(
            model=model,
            messages=cast(list[ChatCompletionMessageParam], messages),
            tools=tool_spec,
            tool_choice="auto",
        )

        print(f"{responses.choices[0].finish_reason}")

        message = responses.choices[0].message

        if message.tool_calls:
            for tool_call in message.tool_calls:
                # 解析 id、name、arguments
                tool_call_id = tool_call.id
                name = tool_call.function.name

                try:
                    arguments = json.loads(tool_call.function.arguments)
                except json.JSONDecodeError as e:
                    # 参数解析失败（传参格式不对）
                    tool_result = f"错误：参数解析失败：{str(e)}。你传的参数是：{arguments}"
                except TypeError as e:
                    # 参数不匹配（缺少必填参数、多了未知参数等）
                    tool_result = (
                        f"错误：缺少或多了参数：{str(e)}。你传的参数是：{arguments}"
                    )
                except Exception as e:  # noqa: BLE001
                    # 其他所有错误
                    tool_result = f"错误：工具执行失败-{str(e)}"

                tool_result = execute_function(name, arguments, extreme)
                used_tools.append(name)
                print(f"  第{step}步 调用 {name}({arguments}) → {tool_result[:50]}")
                messages.append(
                    {
                        "role": "tool",
                        "tool_call_id": tool_call_id,
                        "content": tool_result,
                    }
                )
        else:  # 没有调用工具，直接返回
            assert message.content is not None
            print(f"  回答：{message.content[:80]}")
            return message.content
        return None


# 在 run_agent() 调用 LLM 之前调用
def select_relevant_tools(user_question: str) -> list:
    """根据用户问题，提取问题中的关键词，进行人工筛选应该给 LLM 加载哪些工具"""

    if any(k in user_question for k in ["天气", "气温", "下雨"]):
        return [
            t for t in TOOLS_SPEC_GOOD if t["function"]["name"] == "get_weather"
        ]  # 应该加载 get_weather 工具

    if any(k in user_question for k in ["计算", "加", "减", "乘", "除"]):
        return [t for t in TOOLS_SPEC_GOOD if t["function"]["name"] == "calculator"]

    if any(k in user_question for k in ["长度", "字符", "几个字"]):
        return [t for t in TOOLS_SPEC_GOOD if t["function"]["name"] == "string_length"]

    return TOOLS_SPEC_GOOD  # 默认全给


def main():
    # ════════════════════════════════════════════════════════════
    # 实验 1：强模型 + 好 spec → 完美
    # ════════════════════════════════════════════════════════════
    print("\n" + "═" * 60)
    print("实验 1：强模型 + 好 description（基线，肯定全对）")
    print("═" * 60)
    user_question = (
        "帮我把 5 千米换算成米，然后把结果和 1234 相加，最后算 '人工智能' 有几个字。"
    )
    tool_spec = select_relevant_tools(user_question)
    run_agent(user_question, tool_spec)
    """
    tool_calls
    第1步 调用 unit_convert({'value': 5, 'from_unit': '千米', 'to_unit': '米'}) → 5千米 = 5000.00米
    第1步 调用 string_length({'text': '人工智能'}) → '人工智能' 的长度是 4 个字符
    """

    # ════════════════════════════════════════════════════════════
    # 实验 2：强模型+ 极限坏 spec → 强模型可能还能猜对
    # ════════════════════════════════════════════════════════════
    print("\n\n" + "═" * 60)
    print("实验 2：强模型 + 极限坏 description（参数名也混淆）")
    print("═" * 60)
    run_agent(
        "帮我把 5 千米换算成米，然后把结果和 1234 相加，最后算 '人工智能' 有几个字。",
        TOOLS_SPEC_BAD_EXTREME,
        extreme=True,
    )
    """
    tool_calls
        第1步 调用 unit_convert({'p1': 5, 'p2': '千米', 'p3': '米'}) → 5千米 = 5000.00米
        第1步 调用 string_length({'p1': '人工智能'}) → '人工智能' 的长度是 4 个字符
    """
    print(
        "（deepseek-v4-pro 太强了，即使参数都叫 p1/p2/p3，它还是能通过参数类型和数量推理出来）\n"
    )

    # ════════════════════════════════════════════════════════════
    # 实验 3：deepseek-v4-flash + 极限坏 spec → 对比弱模型
    # ════════════════════════════════════════════════════════════
    print("\n\n" + "═" * 60)
    print("实验 3：弱模型 deepseek-v4-flash + 极限坏 description（关键对比！）")
    print("═" * 60)
    print("（同样的问题和工具，但换成 deepseek-v4-flash——观察弱模型会不会翻车）\n")
    run_agent(
        "帮我把 5 千米换算成米，然后把结果和 1234 相加，最后算 '人工智能' 有几个字。",
        TOOLS_SPEC_BAD_EXTREME,
        extreme=True,
        model="deepseek-v4-flash",
    )
    """
    tool_calls
        第1步 调用 unit_convert({'p1': 5, 'p2': '千米', 'p3': '米'}) → 5千米 = 5000.00米
        第1步 调用 string_length({'p1': '人工智能'}) → '人工智能' 的长度是 4 个字符
    """

    # ════════════════════════════════════════════════════════════
    # 实验 4：功能重叠 + 弱模型 → 选错概率最高
    # ════════════════════════════════════════════════════════════
    print("\n\n" + "═" * 60)
    print("实验 4：弱模型 + 功能重叠（list_sort vs calculator 无法区分）")
    print("═" * 60)
    print("（所有工具描述都极模糊，试试 deepseek-v4-flash 能不能选对 list_sort）\n")
    run_agent(
        "帮我把 3,1,4,1,5,9,2,6 这组数字排序。",
        TOOLS_SPEC_BAD_EXTREME,
        extreme=True,
        model="deepseek-v4-flash",
    )
    """
    tool_calls
        第1步 调用 list_sort({'p1': [3, 1, 4, 1, 5, 9, 2, 6]}) → 排序结果（升序）：[1.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 9.0]
    """

    print("\n" + "═" * 60)
    print("对比要点：")
    print("  实验 1（强模型+好 spec）：✓ 完美")
    print("  实验 2（强模型+极限坏）：deepseek-v4-flash 靠参数类型/数量仍可能猜对")
    print("  实验 3（弱模型+极限坏）：弱模型更容易翻车")
    print("  实验 4（弱模型+功能重叠）：模糊工具间的选择，最容易被混淆")
    print("=" * 60)


if __name__ == "__main__":
    main()
```

## =多工具治理管理

### `namespace` 命名空间

OpenAI 里的“命名空间”（namespace）主要有两个层面的作用，而且都和**工具的组织与调用**紧密相关。目前，它的核心价值主要体现在**管理大量工具**和**实现动态加载**这两个方面。

命名空间配合“延迟加载”（defer loading）机制可以解决这个问题：

1. **声明与描述**：你可以将一组工具放入一个命名空间，并给它一段清晰的描述，说明这个命名空间是干什么用的。
2. **按需加载**：智能体（模型）在运行时，会根据你的指令和当前任务，**先阅读命名空间的描述**来决定是否需要加载它。如果模型认为需要用到某个命名空间里的工具，它才会通过“Tool Search”去加载其中的具体工具列表，而不是一股脑全部加载。

这种方式让智能体处理复杂任务时更加高效。

- **基础用法**：为了解决工具重名和归属问题。
- **进阶用法**：配合“Tool Search”实现海量工具的按需、动态加载，优化性能和成本。
- **SDK中的应用**：在代码层面用于功能模块的组织。

### `tool_search` 工具搜索（延迟加载）

当工具非常多时，可通过 `ToolSearchTool` 让模型在运行时按需加载工具定义，而不是一次性全传过去，以节省 token。

# 多工具编排

## `stream` 流式输出

#### 核心语法

```python
if __name__ == "__main__":
    def run_reflection_agent():
        messages = [
            {"role": "user", "content": "查一下北京的天气"},
        ]

        stream = HelperAgent().llm_client.chat.completions.create(
            model=HelperAgent.MODEL,
            messages=cast(list[ChatCompletionMessageParam], messages),
            tools=TOOL_SPEC,
            tool_choice="auto",
            stream=True, # 开启流式传输
        )

        # Buffer 缓冲区
        full_text = ""  # 完整的文本输出
        tool_calls_accumulator: dict[int, dict] = {}  # 完整的工具调用结果

        for chunk in stream:
            if not chunk.choices:
                continue

            delta = chunk.choices[0].delta
            # chunk 分块数据段，包含着 tool_calls 回答内容，每个 tool_calls 包含一个 id、name、arguments、index 序号，其中 arguments 是1个1个字符传输的，需要按 index 进行增量拼接

            print(delta.model_dump())

            """
            [
              {"content": null, "role": "assistant", "tool_calls": null, "reasoning_content": ""},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": "The"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " user"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " asks"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " to"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " check"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " Beijing"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": "'s"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " weather"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": "."},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " I"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " need"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " to"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " call"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " get"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": "_"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": "weather"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " for"},
              {"content": null, "role": null, "tool_calls": null, "reasoning_content": " Beijing"},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": "call_00_P0szMJ7FfTgroc84OpXm0202", "function": {"arguments": "", "name": "get_weather"}, "type": "function"}], "reasoning_content": "."},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "{", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "\"", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "city", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "\"", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": ": ", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "\"", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "北京", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "\"", "name": null}, "type": null}], "reasoning_content": null},
              {"content": null, "role": null, "tool_calls": [{"index": 0, "id": null, "function": {"arguments": "}", "name": null}, "type": null}], "reasoning_content": null},
              {"content": "", "role": null, "tool_calls": null, "reasoning_content": null}
            ]
            """

    run_reflection_agent()
```

#### 核心概念

##### 普通文本流 vs 工具调用流的巨大差异

- **普通文本流**：LLM 吐出什么，前端就追加（`append`）渲染什么，逻辑非常直白
- **工具调用流（Function Calling Stream）**：LLM 输出的不是文字，而是在**拼凑 JSON 字符串**

在流式响应中，LLM 会将**工具参数拆碎**（例如 `{"ci` -> `ty":` -> `"北京"}`），以 `delta.tool_calls` 的**形式分批投递**。

核心挑战：

- 流式过程中，`tool_calls` 是**分块（chunk）**到达的
- 需要**累积拼接**每个 `tool_call` 的 `arguments`
- 直到收到 **`finish_reason: "tool_calls"`** 才表示**工具调用完整**

##### 流式输出的关键数据结构

- **普通文本流式（每个 chunk）**

  ```python
  chunk.choices[0].delta.content = "北"    # 第1块
  chunk.choices[0].delta.content = "京"    # 第2块
  chunk.choices[0].delta.content = "天"    # 第3块
  chunk.choices[0].delta.content = "气"    # 第4块
  ```

- **工具调用流式（arguments 分块到达）**

  ```json
  // Chunk 1: 告知工具名称与 ID，初始化 index
  {
    "choices": [{
      "delta": {
        "tool_calls": [{
          "index": 0,
          "id": "call_9981",
          "type": "function",
          "function": { "name": "get_weather", "arguments": "" }
        }]
      }
    }]
  }
  
  // Chunk 2: 开始拼装 arguments 碎片
  {
    "choices": [{
      "delta": {
        "tool_calls": [{ "index": 0, "function": { "arguments": "{\"city\":" } }]
      }
    }]
  }
  
  // Chunk 3: 继续拼装 arguments 碎片
  {
    "choices": [{
      "delta": {
        "tool_calls": [{ "index": 0, "function": { "arguments": " \"北京\"}" } }]
      }
    }]
  }
  ...
  // Chunk 4: finish_reason 变为 tool_calls，代表本轮参数接收完毕
  {
    "choices": [{ "finish_reason": "tool_calls" }]
  }
  
  // 最后拼接的 JSON "tool_calls": [{ "index": 0, "function": { "arguments": "{\"city\":\"北京\"}" } }]
  ```

  ```python
  # 第1块
  chunk.choices[0].delta.tool_calls[0].function.arguments = '{"cit'
  # 第2块
  chunk.choices[0].delta.tool_calls[0].function.arguments = 'y": "北'
  # 第3块
  chunk.choices[0].delta.tool_calls[0].function.arguments = '京"}'
  # 最终拼成: '{"city": "北京"}'
  ```

注：当 LLM 同时**并行调用多个工具**时，接收到的流数据会交错包含不同的 `index`，没有做索引对齐导致参数相互覆盖。

<img src="media/流式输出拼接的核心概念.jpg" style="zoom:50%;" />

##### 核心实现逻辑

LLM 触发工具调用（Tool Calls）时，参数是以**流式（Streaming）分块**返回的。

客户端需要通过**数组索引（`index`）匹配对应的工具调用**，在内存中**逐步累加拼接 `arguments` 碎片**，直到**接收完最后一个数据块（`finish_reason: "tool_calls"`）**后，才能进行最终的 JSON 解析。

###### 关键过程解析

1. **增量接收（Streaming Chunk）**

   LLM 不会一次性返回完整结果，而是通过 SSE（Server-Sent Events）流式分块输出数据。首个 Chunk 建立工具 `id` 和 `name`，后续 Chunk 仅包含 `arguments` 文本片段。

2. **内存累加（Memory Accumulator）**

   后端程序需要根据 `tool_calls` 中的 `index` 维护一个缓冲区（Buffer），将每次收到的 `arguments` 字符串逐字拼接（`buffer += chunk.delta.arguments`）。

3. **触发解析（JSON Parse & Exec）**

   当捕获到 `finish_reason: "tool_calls"` 标记时，说明网络传输完成。此时对拼接好的完整字符串执行反序列化（如 `json.loads()`），解析出参数对象并真正调用目标函数。

##### 代码示例

```python
import asyncio
import json
from openai import OpenAI

client = OpenAI(
    api_key="sk-xxx",
    base_url="https://api.deepseek.com",
)

# 定义一个极简工具
TOOLS = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "获取天气",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]


async def stream_tool_calling_demo():
    print("🚀 开始请求 LLM（开启 stream=True）...\n")

    response_stream = client.chat.completions.create(
        model="deepseek-v4-pro",
        messages=[{"role": "user", "content": "帮我查一下北京的天气"}],
        tools=TOOLS,
        stream=True,  # 1. 开启流式模式
    )

    # 2. 定义内存缓冲区，专门按 index 存储和拼接增量碎片
    # 数据结构：{ 0: {"id": "...", "name": "...", "arguments": "...拼接中..."} }
    tool_calls_buffer = {}

    # 3. 逐块（Chunk）读取返回流
    for chunk in response_stream:
        delta = chunk.choices[0].delta

        # A. 如果包含普通文本流，直接打印（打字机效果）
        if delta.content:
            print(delta.content, end="", flush=True)

        # B. 如果包含工具调用流，开始拼接 JSON 字符串
        if delta.tool_calls:
            for tc in delta.tool_calls:
                idx = tc.index  # 当前工具在列表中的索引编号

                # 初始化该 index 的数据容器
                if idx not in tool_calls_buffer:
                    tool_calls_buffer[idx] = {
                        "id": "",
                        "name": "",
                        "arguments": "",
                    }

                # 增量补充工具 ID 和 函数名（通常只在第 1-2 个 Chunk 出现一次）
                if tc.id:
                    tool_calls_buffer[idx]["id"] += tc.id
                if tc.function and tc.function.name:
                    tool_calls_buffer[idx]["name"] += tc.function.name

                # 💡 核心点：增量追加拼接 JSON 参数碎片
                if tc.function and tc.function.arguments:
                    fragment = tc.function.arguments
                    tool_calls_buffer[idx]["arguments"] += fragment
                    print(
                        f"  [Chunk 接收中] Index {idx} 收到碎片: '{fragment}'"
                    )

    # 4. 流传输完全结束，解析完整的 JSON 参数
    print("\n\n✅ 流传输完成！开始解析拼装好的数据：")
    for idx, tc_data in tool_calls_buffer.items():
        print(f"  - 工具 ID: {tc_data['id']}")
        print(f"  - 函数名称: {tc_data['name']}")
        print(f"  - 原始字符串: {tc_data['arguments']}")

        # 此时字符串已经是完整合法的 JSON 了，可以安全解析
        parsed_args = json.loads(tc_data["arguments"])
        print(f"  - 解析出来的参数 Python 字典: {parsed_args}")


if __name__ == "__main__":
    asyncio.run(stream_tool_calling_demo())
```

> [!IMPORTANT]
>
> **核心原理：**
>
> ​	流式传输时，LLM 就像发短信一样一次传几个字符（`{"` → `city` → `": "北京"}`）。
>
> ​	我们在循环里用 `tool_calls_buffer[idx]["arguments"] += fragment` 不断往后拼字符串，**直到流彻底接收完毕后，再统一执行 `json.loads()`**。

数据流转：

```css
🚀 开始请求 LLM（开启 stream=True）...

  [Chunk 接收中] Index 0 收到碎片: '{"'
  [Chunk 接收中] Index 0 收到碎片: 'city'
  [Chunk 接收中] Index 0 收到碎片: '":'
  [Chunk 接收中] Index 0 收到碎片: ' "北京'
  [Chunk 接收中] Index 0 收到碎片: '"}'


✅ 流传输完成！开始解析拼装好的数据：
  - 工具 ID: call_0192abc
  - 函数名称: get_weather
  - 原始字符串: {"city": "北京"}
  - 解析出来的参数 Python 字典: {'city': '北京'}
```

## 并行工具调用 & 串行链式推理

### 并行工具调用（Parallel Tool Calls）

> [!IMPORTANT]
>
> **核心思想：**
>
> ​	模型**一次性**决定**调用多个**工具，系统**并发**执行，最后**汇总**结果；这是 LLM 模型的**默认行为**，只需**组织好 Prompt 和 所需 Tool 工具**即可。
>
> 这就像你问助理："北京和上海的天气怎么样？" 助理同时给两个气象局打电话，而不是打完一个再打另一个。

#### `parallel_tool_calls` 是否启用

核心作用：若不想 LLM 模型调用多个函数，可以**设置 `parallel_tool_calls` 为 `false`**，确保 **LLM 一次对话只调用一个函数**。

核心价值：**并行调用让响应时间从"所有工具耗时之和"变成"最慢的那个工具耗时"**。在真实场景中，这能提升 3-5 倍的响应速度。

| 参数值             | 行为                                   | 模型心理                         |
| :----------------- | :------------------------------------- | :------------------------------- |
| **`true`（默认）** | 模型可以一次返回 **多个** `tool_calls` | "这些问题互相独立，我可以同时查" |
| **`false`**        | 模型**最多**返回 **1个** `tool_calls`  | "我只做一件事，做完再说"         |

```python
client.chat.completions.create(
    model="gpt-4o",
    messages=messages,
    tools=[get_weather, get_exchange_rate, get_news],
    parallel_tool_calls=True  # ✅ 三个独立查询并行
)
```

##### 避坑点

- **模型返回了多个 `tool_calls`，但你的代码只执行了第一个**

  ```python
  # ❌ 错误：只处理了第一个
  if message.tool_calls:
      tool_call = message.tool_calls[0]  # 只取第一个！
      
  # ✅ 正确：循环处理所有
  if message.tool_calls:
      for tool_call in message.tool_calls:
          # 执行每个工具
  ```

- **忘记设置 `tool_choice` 导致模型不听话**

  ```python
  # ⚠️ 如果你关掉了 parallel_tool_calls，但模型仍然"想"并行
  # 确保加上 tool_choice="auto"
  
  response = client.chat.completions.create(
      model="gpt-4o",
      messages=messages,
      tools=tools,
      parallel_tool_calls=False,
      tool_choice="auto"  # 让模型自主决定，但受 parallel_tool_calls 限制
  )
  ```

##### 决策树（什么时候该开启/关闭？）

`parallel_tool_calls` 参数决定了模型如何看待工具之间的关系：

- **`true`** 代表："这些工具是**并行的叶子节点**"

  1. 场景1：查询独立数据源（无依赖）

     ```python
     # ✅ 安全且高效：三个查询互不影响
     query = "北京的天气、美元汇率、今天科技新闻"
     
     # 模型会自动并行调用：
     # - get_weather("北京")
     # - get_exchange_rate("USD", "CNY")
     # - get_news("tech")
     
     # 响应时间从 3秒 → 1秒
     ```

  2. 场景2：批量查询同一类数据

     ```python
     # ✅ 并行查询多个用户的信息
     query = "查一下张三、李四、王五的积分"
     
     # 模型并行调用：
     # - get_points("张三")
     # - get_points("李四") 
     # - get_points("王五")
     
     # 总耗时 = max(3次调用耗时) 而不是 sum
     ```

  3. 场景3：只读操作（数据不变）

     ```python
     # ✅ 所有操作都是查询，无副作用
     query = "杭州和深圳的房价对比"
     
     # 并行调用：
     # - get_housing_price("杭州")
     # - get_housing_price("深圳")
     # → 安全且快速
     ```

- **`false`** 代表："这些工具是**串行的推理链**"

  1. 场景1：工具之间有严格依赖关系

     ```python
     # ❌ 错误：并行调用会导致失败
     # 工具1: send_email(to, subject, body) → 需要先查用户邮箱
     # 工具2: get_user_email(username) → 提供邮箱
     
     # 如果模型并行调用：
     # - send_email(to="张三", ...) → 不知道邮箱是什么！
     # - get_user_email(username="张三") → 返回邮箱，但已经晚了
     
     # ✅ 正确：关掉并行，强制串行
     # 步骤1: get_user_email("张三") → "zhangsan@email.com"
     # 步骤2: send_email(to="zhangsan@email.com", ...)
     
     
     def chain_without_parallel():
         response = client.chat.completions.create(
             model="gpt-4o",
             messages=messages,
             tools=[
                 get_user_email_tool,
                 send_email_tool
             ],
             parallel_tool_calls=False  # 🔒 强制串行
         )
         # 模型保证：先调用 get_user_email，再调用 send_email
     ```

  2. 涉及状态变更的操作（非幂等）

     ```python
     # ❌ 危险：并行执行两个操作会出问题
     # 工具A: transfer_money(from, to, amount) → 转账
     # 工具B: send_notification(to, message) → 发通知
     
     # 如果并行：
     # - 转账和通知同时执行
     # - 如果转账失败，通知已经发出 → 用户收到虚假提醒
     
     # ✅ 正确：先转账，成功后再发通知
     # parallel_tool_calls=False
     ```

  3. 受外部系统限制（并发能力有限）

     ```python
     # 场景：调用第三方API，对方限制 QPS=1
     # 如果并行调用 5 次，会触发限流导致全部失败
     
     # ✅ 强制串行
     response = client.chat.completions.create(
         model="gpt-4o",
         messages=messages,
         tools=[third_party_tool],
         parallel_tool_calls=False  # 避免触发限流
     )
     ```


什么时候该用？

```css
用户问题来了
    │
    ├─ 工具之间是否有数据依赖？
    │   ├─ 有（如：先查ID，再查订单）→ 🔒 parallel_tool_calls=False
    │   └─ 无（如：查天气 + 查汇率）→ ✅ parallel_tool_calls=True
    │
    ├─ 工具是否修改数据（写操作）？
    │   ├─ 是（转账、删帖）→ 🔒 False（防止部分失败）
    │   └─ 否（查询、计算）→ ✅ True
    │
    ├─ 外部系统是否支持并发？
    │   ├─ 限流严格 → 🔒 False
    │   └─ 支持高并发 → ✅ True
    │
    └─ 你需要控制执行顺序吗？
        ├─ 需要精确顺序 → 🔒 False
        └─ 无所谓顺序 → ✅ True
```

| 口诀                                 | 解释                              |
| :----------------------------------- | :-------------------------------- |
| **"独立查询开并行，依赖操作关并行"** | 无依赖 → `true`，有依赖 → `false` |
| **"写操作慎重，读操作大胆"**         | 修改数据要串行，查询数据可并行    |
| **"外部限流关并行，自己可控开并行"** | 第三方限流要关，自己的服务随便开  |

##### 适用场景

- 查询多个独立数据源（天气、汇率、新闻）
- 批量操作（给多人发邮件）
- 多维度信息聚合（查航班 + 查酒店 + 查当地美食）

#### 代码示例

> 核心要点：**一次请求，同时调用多个工具**。
>
> 总步数：2 次。**一次初始请求，一次最终答复**

```python
import json
import asyncio
from typing import cast
from openai import OpenAI
import time

from openai.types.chat import ChatCompletionMessageParam, ChatCompletionToolParam

API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# ===== 1. 模拟的业务函数（带延迟，模拟真实IO） =====
async def get_weather(city: str) -> str:
    await asyncio.sleep(1)  # 模拟网络延迟
    weather_data = {"北京": "25°C 晴", "上海": "28°C 多云", "深圳": "30°C 雨"}
    return weather_data.get(city, f"{city} 天气数据暂无")


async def get_exchange_rate(from_currency: str, to_currency: str) -> str:
    await asyncio.sleep(1)
    return f"1 {from_currency} = 7.2 {to_currency}"


async def get_news(category: str) -> str:
    await asyncio.sleep(1)
    news = {
        "tech": "【科技】AI 大模型突破新里程碑",
        "sports": "【体育】中国队夺得金牌",
        "business": "【财经】股市今日大涨",
    }
    return news.get(category, "暂无相关新闻")


# ===== 2. 定义多个工具 =====
TOOL_SPEC: list[ChatCompletionToolParam] = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的天气",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string", "description": "城市名称"}},
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "get_exchange_rate",
            "description": "获取汇率",
            "parameters": {
                "type": "object",
                "properties": {
                    "from_currency": {
                        "type": "string",
                        "description": "源货币，如 USD",
                    },
                    "to_currency": {
                        "type": "string",
                        "description": "目标货币，如 CNY",
                    },
                },
                "required": ["from_currency", "to_currency"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "get_news",
            "description": "获取新闻头条",
            "parameters": {
                "type": "object",
                "properties": {
                    "category": {
                        "type": "string",
                        "enum": ["tech", "sports", "business"],
                    }
                },
                "required": ["category"],
            },
        },
    },
]

TOOL_REGISTRY = {
    "get_weather": get_weather,
    "get_exchange_rate": get_exchange_rate,
    "get_news": get_news,
}


# ===== 3. 工具执行器（支持并发） =====
async def execute_tool_async(tool_call):
    """
        异步执行单个工具
    @return
        {"role": "tool", "tool_call_id": tool_call.id, "content": tool_result} # 工具执行结果
    """

    # 关键点：工具级错误，要将错误信息以 'role: 'tool' 身份回传给 LLM，让 LLM 自行分析处理，而不是直接报错让 Agent 崩溃

    func_name = tool_call.function.name

    # 1. 函数不存在：说明 LLM 推理出错了，给了一个不存在的工具调用申请，需要 “喂回” 给 LLM 重新推理分析
    if func_name not in TOOL_REGISTRY:
        tool_result = f"错误：不存在的工具 {func_name}，请重新推理分析。"

    # 2. 函数存在，执行函数。捕获所有异常（绝不让 Agent 因工具报错而崩溃）
    try:
        args = json.loads(tool_call.function.arguments)
        func = TOOL_REGISTRY[func_name]
        tool_result = await func(**args)
        # 必须是 await 调用每一个工具函数，因为它会作为任务放在 asyncio.gather() 中并发执行

    except json.JSONDecodeError as e:
        # 参数解析失败（传参格式不对）
        tool_result = (
            f"错误：参数解析失败：{str(e)}。你传的参数是：{tool_call.function.arguments}"
        )
    except TypeError as e:
        # 参数不匹配（缺少必填参数、多了未知参数等）
        tool_result = f"错误：缺少或多了参数：{str(e)}。你传的参数是：{args}"
    except Exception as e:  # noqa: BLE001
        # 其他所有错误
        tool_result = f"错误：工具执行失败-{str(e)}"

    return {"role": "tool", "tool_call_id": tool_call.id, "content": tool_result}


# ===== 4. 主流程：并行调用 =====
async def run_agent(user_query: str):
    """并行工具调用的完整流程"""

    messages: list[ChatCompletionMessageParam] = [
        {"role": "user", "content": user_query}
    ]

    # 1. LLM 推理
    response = llm_client.chat.completions.create(
        model=MODEL,
        messages=cast(list[ChatCompletionMessageParam], messages),
        tools=TOOL_SPEC,
        tool_choice="auto",
        parallel_tool_calls=True,
        # 开启并行工具调用（默认），assistant AI 回应会返回多个 tool_calls 字段
    )

    # 2. 并行工具调用
    message = response.choices[0].message
    print(f"🤖 LLM 推理思考过程：{message.reasoning_content}")

    # ===== 关键：检查是否返回了多个 tool_calls =====
    if message.tool_calls and len(message.tool_calls) > 1:
        print(f"🚀 检测到 {len(message.tool_calls)} 个并行工具调用")

        for tc in message.tool_calls:
            print(f"   📤 {tc.function.name}({tc.function.arguments})")

        start_time = time.time()

        # 💡核心：通过 asyncio.gather() 并发调用多个工具函数
        tasks = [execute_tool_async(tool_call) for tool_call in message.tool_calls]
        # 创建任务列表
        tool_results = await asyncio.gather(*tasks)  # 并发执行！

        elapsed = time.time() - start_time
        print(
            f"⏱️ 所有工具执行完成，耗时 {elapsed:.2f} 秒（如果是串行需要 {len(message.tool_calls)} 秒）"
        )

        # 将 LLM 工具调用请求（Assistant） + 工具调用结果（Tool）添加到 messages 对话历史上下文列表中
        messages.append(cast(ChatCompletionMessageParam, message))

        for result in tool_results:
            messages.append(
                cast(ChatCompletionMessageParam, result)
            )  # 每个工具调用的结果都作为一条新消息添加到对话历史中

        """
        发送给 LLM 模型的消息上下文结构
        {'role':'user', 'content': '北京今天天气怎么样？美元兑人民币汇率是多少？科技圈有什么新闻？'}
        {'role':'assistant', 'content': '请稍等，我需要查询一下天气、汇率和新闻。'}
        {'role':'tool', 'tool_call_id': 'tool_call_0', 'content': '今天北京天气晴，温度 25°C。'}
        {'role':'tool', 'tool_call_id': 'tool_call_1', 'content': '当前美元兑人民币汇率为 7.2。'}
        {'role':'tool', 'tool_call_id': 'tool_call_2', 'content': '科技新闻：AI 大模型实现新突破。'}
        {'role':'assistant', 'content': '北京今天天气晴，温度 25°C。美元兑人民币汇率为 7.2。科技新闻：AI 大模型实现新突破。'}
        """

        # ===== 第二步：再次调用模型，汇总结果生成最终回复 =====
        final_response = llm_client.chat.completions.create(
            model=MODEL,
            messages=cast(list[ChatCompletionMessageParam], messages),
            tools=TOOL_SPEC,
            tool_choice="none",  # 不再调用工具，只生成文本
            parallel_tool_calls=False,
        )

        return final_response.choices[0].message.content
    elif message.tool_calls:
        # 只有一个工具调用，串行调用
        pass
    else:
        # 没有工具调用，直接返回 LLM 的回复
        return message.content


# ===== 5. 运行示例 =====
async def main():
    # 这个 Prompt 会触发 3 个并行工具调用
    query = "北京今天天气怎么样？美元兑人民币汇率是多少？科技圈有什么新闻？"
    result = await run_agent(query)
    print("\n" + "=" * 50)
    print("🤖 最终回答:")
    print(result)
    """
    推理思考过程：用户提出了三个问题：今天的北京天气、美元兑人民币汇率以及科技新闻。由于这三个工具是相互独立的，我应该并行调用它们。
    ==================================================
    🚀 检测到 3 个并行工具调用
   📤 get_weather({"city": "北京"})
   📤 get_exchange_rate({"from_currency": "USD", "to_currency": "CNY"})
   📤 get_news({"category": "tech"})
    ⏱️ 所有工具执行完成，耗时 1.00 秒（如果是串行需要 3 秒）

    ==================================================
    🤖 最终回答:
    以下是您查询的信息：

    **北京天气**  
    今天晴，气温 25°C。

    **美元兑人民币汇率**
    当前汇率为 1 美元 ≈ 7.2 元人民币。汇率会实时波动，实际交易请以银行或牌价为准。

    **科技圈新闻**
    今日头条：AI 大模型实现新里程碑式的突破。
    """

    # 错误测试：将 query 修改为不存在的工具调用，测试 LLM 的错误处理（是否会调用工具）
    query2 = "火星今天天气怎么样？树叶兑人民币汇率是多少？本地生活圈有什么新闻？"
    result2 = await run_agent(query2)
    print("\n" + "=" * 50)
    print("🤖 最终回答:")
    print(result2)
    """
    🤖 最终回答:
    很抱歉，这几个问题我都无法直接查询：

    1. **火星天气**：我的天气工具只能查询地球上的城市天气，暂时无法获取火星的气象数据。🌍

    2. **树叶兑人民币汇率**：树叶不是法定货币，我无法查询它的汇率。如果你是想查某国货币（比如美元、欧元、日元等）兑人民币的汇率，告诉我具体币种，我可以帮你查。       

    3. **本地生活圈新闻**：我的新闻工具目前只支持以下分类：
    - 科技（tech）
    - 体育（sports）
    - 商业（business）

    如果你想看其中某一类新闻，我可以帮你获取。

    请告诉我你具体需要什么，我再帮你查询～
    """


if __name__ == "__main__":
    asyncio.run(main())
```

#### 混合模式（手动控制并行）

有时候，你既想要并行的高效，又要保证数据依赖顺序。**解决方案**：多次调用模型。

```python
# 策略：分段执行
def hybrid_execution(user_query):
    messages = [{"role": "user", "content": user_query}]
    
    # ===== 第一阶段：并行调用独立工具 =====
    response1 = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=[get_weather, get_exchange_rate, get_news],
        parallel_tool_calls=True  # ✅ 三个独立查询并行
    )
    # 执行并行工具...
    messages.append(response1.choices[0].message)
    # 添加工具结果...
    
    # ===== 第二阶段：依赖上一步结果的串行调用 =====
    response2 = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=[calculate_total, send_report],
        parallel_tool_calls=False  # 🔒 依赖查询结果，必须串行
    )
    
    return response2.choices[0].message.content
```

### Agent 链式推理（CoT Tool Calling）

> [!IMPORTANT]
>
> **核心思想：**
>
> ​	LLM 模型**一步一步地推理**，每步**只调用一个工具（只返回 1 个 `tool_calls`）**，并把**上一步的结果**作为**下一步的输入**。
>
> - 关键点：**多个 Tool 工具**之间**存在**前后顺序的**数据依赖**，必须**串行**执行。**禁止开启 `parallel_tool_calls: False`**
>
> 这就像侦探破案：先查档案（工具1），拿到线索后，再去实验室（工具2），最后写报告（工具3）。

核心价值：**链式推理让模型能够完成"需要依赖关系"的复杂任务**。它不再是简单的"一问一答"，而是**"规划-执行-反思-再执行"**的智能体行为。

#### 适用场景

- 需要前置数据的操作（先查用户ID，再查订单）
- 多步计算（先获取原始数据，再计算，再格式化）
- 条件分支（根据工具1的结果，决定调用工具2还是工具3）

#### `max_steps` 最大循环次数限制

> 核心要点：**循环多次请求，每次请求调用一个工具**。

核心公式：**`max_steps = 1 + n + 1`**。这是**链式推理（Chain-of-Thought Tool Calling）**的**数学本质**。

**`max_steps`**：**最大循环次数限制**，根据要**调用的工具数**决定：

- 第 1 步是：**初次请求**
- 中间 n 步是要**调用的工具数**
- 最后 1 步是**返回最终答复**

##### 图解流程

假设需要调用 **3个工具**（如：查用户ID → 查订单 → 算总价）：

```css
步骤 1  →  步骤 2  →  步骤 3  →  步骤 4  →  步骤 5
  │          │          │          │          │
  ▼          ▼          ▼          ▼          ▼
初次请求   工具1调用   工具2调用   工具3调用   最终回复
(用户输入) (查用户ID)  (查订单)   (算总价)   (自然语言)
  │          │          │          │          │
  ▼          ▼          ▼          ▼          ▼
"张三的     get_user   get_user   calculate  "张三的
订单总额"   _id("张三") _orders    _total(    订单总额
            → "U001"   ("U001")   订单列表)   为6998元"
                       → [手机,   → "6998"
                          耳机]
```

**步数计算**：`1（初次） + 3（工具） + 1（最终） = 5 步`

##### 核心优势

1. **防止无限循环**

   ```python
   # ❌ 没有 max_steps 的危险
   while True:
       response = call_model()
       if not response.tool_calls:
           break
       # 万一模型一直调用工具 → 死循环 → 账单爆炸 💸
   
   # ✅ 有 max_steps 的保护
   for step in range(max_steps):
       # 最多执行 N 次，强制终止
   ```

2. **成本可预测（Token 消耗可控）**

   ```python
   # 你知道最多会调用几次模型
   max_api_calls = max_steps  # 每次循环调一次模型
   # 预估成本 = max_api_calls × 平均Token消耗
   ```

3. **用户体验可预期（响应时间窗口可控）**

   ```python
   # 用户知道最多等多久
   max_wait_time = max_steps × 平均每步耗时(2-3秒)
   # 如果 max_steps=5，最多等 10-15 秒
   ```

#### 代码示例

```python
import json
from typing import Any, cast
from openai import OpenAI

from openai.types.chat import ChatCompletionMessageParam, ChatCompletionToolParam

API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# ===== 1. 模拟业务函数 =====
def get_user_id(username: str) -> str:
    """模拟：根据用户名查ID"""
    user_db = {"张三": "U001", "李四": "U002", "王五": "U003"}
    return user_db.get(username, "未找到用户")


def get_user_orders(user_id: str) -> list:
    """模拟：根据用户ID查订单"""
    orders_db = {
        "U001": [{"item": "手机", "price": 5999}, {"item": "耳机", "price": 999}],
        "U002": [{"item": "电脑", "price": 12999}],
        "U003": [{"item": "手表", "price": 2999}, {"item": "眼镜", "price": 1999}],
    }
    return orders_db.get(user_id, [])


def calculate_total(orders: list, format: str = "plain") -> str:
    """计算总金额"""
    total = sum(order["price"] for order in orders)
    if format == "currency":
        return f"¥{total:,.2f}"
    return str(total)


# ===== 2. 定义工具（链式依赖） =====
TOOL_SPEC: list[ChatCompletionToolParam] = [
    {
        "type": "function",
        "function": {
            "name": "get_user_id",
            "description": "根据用户名获取用户ID",
            "parameters": {
                "type": "object",
                "properties": {"username": {"type": "string", "description": "用户名"}},
                "required": ["username"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "get_user_orders",
            "description": "根据用户ID获取订单列表",
            "parameters": {
                "type": "object",
                "properties": {"user_id": {"type": "string", "description": "用户ID"}},
                "required": ["user_id"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "calculate_total",
            "description": "计算订单总金额",
            "parameters": {
                "type": "object",
                "properties": {
                    "orders": {"type": "array", "description": "订单列表"},
                    "format": {"type": "string", "enum": ["plain", "currency"]},
                },
                "required": ["orders"],
            },
        },
    },
]

TOOL_REGISTRY = {
    "get_user_id": get_user_id,
    "get_user_orders": get_user_orders,
    "calculate_total": calculate_total,
}


def execute_tool(tool_call):
    """解析并执行单个工具"""

    # 关键点：工具级错误，要将错误信息以 'role: 'tool' 身份回传给 LLM，让 LLM 自行分析处理，而不是直接报错让 Agent 崩溃

    func_name = tool_call.function.name
    tool_call_id = tool_call.id

    # 1. 函数不存在：说明 LLM 推理出错了，给了一个不存在的工具调用申请，需要 “喂回” 给 LLM 重新推理分析
    if func_name not in TOOL_REGISTRY:
        tool_result = f"错误：不存在的工具 {func_name}，请重新推理分析。"

    # 2. 函数存在，执行函数。捕获所有异常（绝不让 Agent 因工具报错而崩溃）
    try:
        args = json.loads(tool_call.function.arguments)
        func = TOOL_REGISTRY[func_name]

        print(f"🔧 要调用的工具: {func_name}({args})")

        tool_result = func(**args)

    except json.JSONDecodeError as e:
        # 参数解析失败（传参格式不对）
        tool_result = (
            f"错误：参数解析失败：{str(e)}。你传的参数是：{tool_call.function.arguments}"
        )
    except TypeError as e:
        # 参数不匹配（缺少必填参数、多了未知参数等）
        tool_result = f"错误：缺少或多了参数：{str(e)}。你传的参数是：{args}"
    except Exception as e:  # noqa: BLE001
        # 其他所有错误
        tool_result = f"错误：工具执行失败-{str(e)}"

    return tool_result, tool_call_id


# ===== 3. 链式执行引擎（自动处理依赖） =====
def chain_execution(user_question: str, max_steps: int = 5):
    """链式执行引擎，模型自己决定下一步调用哪个工具，直到得出最终答案"""

    messages: list[ChatCompletionMessageParam] = [
        {"role": "user", "content": user_question}
    ]
    step_count = 0
    final_answer = None

    print("🧠 开始链式推理...")

    for step in range(1, max_steps + 1):
        step_count = step_count + 1
        print(f"\n--- 第 {step} 步推理 ---")

        # 1. 调用模型，获取下一步工具调用
        response = llm_client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=TOOL_SPEC,
            temperature=0,
            max_tokens=1024,
        )
        print(f"🤖 模型推理过程：\n{response.choices[0].message.reasoning_content}")

        # 2. 获取 LLM 回答（Assistant）
        message = response.choices[0].message

        # 3. 检查是否有工具调用
        if not message.tool_calls:
            # 模型不再调用工具，说明已经有答案了
            final_answer = message.content
            print("✅ 推理完成，模型得出最终答案")
            break

        # ===== 执行工具（按顺序串行） =====
        tool_result, tool_call_id = execute_tool(message.tool_calls[0])

        # 每次推理过程都只调用一个工具
        print(f"📊 工具返回: {tool_result}")

        # ===== 关键：将 Assistant 工具调用申请请求和 Tool 工具调用执行结果都加入历史 =====
        messages.append(cast(ChatCompletionMessageParam, message))
        messages.append(
            {
                "role": "tool",
                "tool_call_id": tool_call_id,
                "content": (
                    json.dumps(tool_result)
                    if isinstance(tool_result, (list, dict))
                    else str(tool_result)
                    # 确保工具返回的结果是 string 类型
                ),
            }
        )

    if not final_answer:
        final_answer = "推理步骤超过最大限制，请尝试更简单的问题。"

    return final_answer, messages


# ===== 4. 运行示例 =====
def main():
    # 这个查询需要 3 步推理：
    # 步骤1: 根据"张三"查 user_id → U001
    # 步骤2: 根据 U001 查订单 → [手机, 耳机]
    # 步骤3: 计算总金额 → 6998
    
    question = "帮我查一下张三的订单总金额，用货币格式显示。"
    answer, history = chain_execution(question)

    print("\n" + "=" * 50)
    print("🤖 最终回答:")
    print(answer)
    print("\n📜 完整推理链:")

    for message in history:
        # 如果历史记录里混杂了字典和对象，统一转为标准 dict（使用内置 dict() 函数）
        if hasattr(message, "model_dump"):
            msg_dict = message.model_dump()
        elif isinstance(message, dict):
            msg_dict = message
        else:
            msg_dict = dict(message)

        role = msg_dict.get("role")

        if role == "user":
            print(f"👤 用户: {msg_dict.get('content')}")

        elif role == "assistant" and msg_dict.get("tool_calls"):
            # 取出 tool_calls 列表中的第 0 项
            tc = msg_dict["tool_calls"][0]

            # 区分 tc 是对象还是字典
            if hasattr(tc, "function"):
                func_name = tc.function.name
                func_args = tc.function.arguments
            else:
                func_name = tc["function"]["name"]
                func_args = tc["function"]["arguments"]

            print(f"🤖 模型决定: {func_name}({func_args})")

        elif role == "tool":
            print(f"🔧 工具结果: {msg_dict.get('content')}")

        elif role == "assistant" and msg_dict.get("content"):
            print(f"🤖 最终回答: {msg_dict.get('content')}")


if __name__ == "__main__":
    main()
```

运行效果：

```css
🧠 开始链式推理...

--- 第 1 步推理 ---
🤖 模型推理过程：
用户想查张三的订单总金额，用货币格式显示。我需要：
1. 先获取张三的用户ID
2. 然后获取他的订单
3. 最后计算总金额，用货币格式显示

让我先获取用户ID。
🔧 要调用的工具: get_user_id({'username': '张三'})
📊 工具返回: U001

--- 第 2 步推理 ---
🤖 模型推理过程：
拿到了张三的用户ID：U001。接下来获取他的订单列表。
🔧 要调用的工具: get_user_orders({'user_id': 'U001'})
📊 工具返回: [{'item': '手机', 'price': 5999}, {'item': '耳机', 'price': 999}]

--- 第 3 步推理 ---
🤖 模型推理过程：
获取到订单列表：
- 手机: 5999
- 耳机: 999

现在用货币格式计算总金额。
🔧 要调用的工具: calculate_total({'orders': [{'item': '手机', 'price': 5999}, {'item': '耳机', 'price': 999}], 'format': 'currency'})
📊 工具返回: ¥6,998.00

--- 第 4 步推理 ---
🤖 模型推理过程：
计算完成，总金额为 ¥6,998.00。
✅ 推理完成，模型得出最终答案

==================================================
🤖 最终回答:
张三的订单总金额为：**¥6,998.00**

订单明细：
- 手机：¥5,999.00
- 耳机：¥999.00

📜 完整推理链:
👤 用户: 帮我查一下张三的订单总金额，用货币格式显示。
🤖 模型决定: get_user_id({"username": "张三"})
🔧 工具结果: U001
🤖 模型决定: get_user_orders({"user_id": "U001"})
🔧 工具结果: [{"item": "\u624b\u673a", "price": 5999}, {"item": "\u8033\u673a", "price": 999}]
🤖 模型决定: calculate_total({"orders": [{"item": "手机", "price": 5999}, {"item": "耳机", "price": 999}], "format": "currency"})
🔧 工具结果: ¥6,998.00
```

### 混合架构（生产级 Agent 性能优化）

#### 多工具并行调用 与 链式推理 的区别

| 维度             | 并行工具调用                 | 链式推理                                   |
| :--------------- | :--------------------------- | :----------------------------------------- |
| **核心特征**     | 一次调用多个**独立**工具     | 多次调用**依赖**工具                       |
| **工具间关系**   | 互相独立，无数据依赖         | 后一步依赖前一步的结果                     |
| **执行方式**     | **并发（`asyncio.gather`）** | **串行（循环）**                           |
| **典型场景**     | 独立数据源、查询多方信息汇总 | 多步操作、有依赖关系（查ID→查订单→算总价） |
| **响应速度**     | 快（并发执行）               | 慢（串行，每步都要调模型）                 |
| **API 调用次数** | `2` 次（发起 + 汇总）        | `n + 2` 次（n个工具）                      |
| **步骤公式**     | 固定 2 步                    | `1 + n + 1`                                |
| **响应时间**     | 快（并发）                   | 慢（串行）                                 |
| **成本**         | 低（Token少）                | 高（多轮对话消耗大）                       |

```css
# 对比示例：查询"张三的订单总额"

# 并行方案（如果有3个独立工具）：
# 步骤1: 模型发出3个tool_calls
# 步骤2: 汇总结果 → 总耗时 2 步

# 链式方案（有依赖）：
# 步骤1: 初始请求
# 步骤2: 查用户ID
# 步骤3: 查订单
# 步骤4: 算总价
# 步骤5: 最终回复 → 总耗时 5 步
```

##### 什么时候用链式，什么时候用并行？

```css
用户问题来了
    │
    ├─ 需要多步推理吗？
    │   ├─ 是 → 链式推理 (max_steps = 1 + n + 1)
    │   │   └─ 例子："帮张三查订单并算总价"
    │   │
    │   └─ 否 → 工具之间独立吗？
    │       ├─ 是 → 并行调用 (parallel_tool_calls=True)
    │       │   └─ 例子："查北京天气和美元汇率"
    │       │
    │       └─ 否 → 强制串行 (parallel_tool_calls=False)
    │           └─ 例子："先查权限，再查数据"
    │
    └─ 总结：
        链式 = "侦探破案"（一步步推理）
        并行 = "多线程查资料"（同时查多个）
```

#### 代码示例

用户说："我想去北京和上海玩，帮我对比一下两地的天气、交通和景点，然后推荐一个更适合我的目的地。"

这个任务需要：

1. **并行**：同时查两个城市的天气（互不依赖）
2. **链式**：拿到天气后，再计算对比结果（依赖上一步）

执行流程：

```css
用户输入
    │
    ▼
第1步：LLM 决策 → 返回 6 个并行工具调用
    │
    ├─ get_weather(北京)  ─┐
    ├─ get_transport(北京) ─┤
    ├─ get_attractions(北京)─┤ → 并发执行（1.85秒）
    ├─ get_weather(上海)   ─┤
    ├─ get_transport(上海) ─┤
    └─ get_attractions(上海)─┘
    │
    ▼
第2步：LLM 决策 → 返回 1 个串行工具调用
    │
    └─ compare_cities(北京, 上海) → 同步执行（0.01秒）
    │
    ▼
第3步：LLM 无工具调用 → 生成最终自然语言回复
```

代码示例：

```python
import asyncio
import json
from openai.types.chat.chat_completion_message_param import ChatCompletionMessageParam
from openai.types.chat.chat_completion_message import ChatCompletionMessage
import random

import time
from typing import Any, Optional, cast
from openai import OpenAI
from openai.types.chat import (
    ChatCompletionMessage,
    ChatCompletionMessageParam,
    ChatCompletionMessageToolCallUnion,
    ChatCompletionToolParam,
)

API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# ============================================================
# 1. 模拟业务函数（带延迟，模拟真实API）
# ============================================================
async def get_weather(city: str) -> str:
    """模拟天气查询API"""
    await asyncio.sleep(1.5)  # 模拟网络延迟
    weather_data = {
        "北京": "25°C 晴，空气质量良好",
        "上海": "28°C 多云，湿度较高",
        "深圳": "30°C 阵雨，注意带伞",
    }
    return weather_data.get(city, f"错误：{city} 天气数据暂无")


async def get_transport(city: str) -> str:
    """模拟交通API"""
    await asyncio.sleep(1.2)
    transport_data = {
        "北京": "交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵",
        "上海": "交通评分 9.0/10，公共交通发达，出行便利",
        "深圳": "交通评分 8.0/10，道路规划良好",
    }
    return transport_data.get(city, f"错误：{city} 交通数据暂无")


async def get_attractions(city: str) -> str:
    """模拟景点API"""
    await asyncio.sleep(1.8)
    attractions_data = {
        "北京": "故宫、长城、天坛、颐和园（4个5A景区）",
        "上海": "外滩、东方明珠、迪士尼、豫园（4个5A景区）",
        "深圳": "世界之窗、欢乐谷、大小梅沙（3个4A景区）",
    }
    return attractions_data.get(city, f"错误：{city} 景点数据暂无")


def compare_cities(city_a: str, city_b: str, **kwargs) -> str:
    """
    对比两个城市的旅游数据（同步函数，无IO）
    这个工具接收所有前面收集的数据
    """
    # 解析数据
    weather_a = kwargs.get("weather_a", "未知")
    weather_b = kwargs.get("weather_b", "未知")
    transport_a = kwargs.get("transport_a", "未知")
    transport_b = kwargs.get("transport_b", "未知")
    attractions_a = kwargs.get("attractions_a", "未知")
    attractions_b = kwargs.get("attractions_b", "未知")

    # 简单评分逻辑（实际可用更复杂的算法）
    score_a = 0
    score_b = 0

    # 天气评分（假设晴天好，雨天差）
    if "晴" in weather_a:
        score_a += 3
    if "晴" in weather_b:
        score_b += 3
    if "多云" in weather_a:
        score_a += 2
    if "多云" in weather_b:
        score_b += 2
    if "雨" in weather_a:
        score_a -= 1
    if "雨" in weather_b:
        score_b -= 1

    # 交通评分（提取数字）
    import re

    if "8.5" in transport_a:
        score_a += 4
    if "9.0" in transport_b:
        score_b += 5
    if "8.0" in transport_a:
        score_a += 3
    if "8.0" in transport_b:
        score_b += 3

    # 景点评分（5A越多越好）
    if "5A" in attractions_a:
        score_a += 5
    if "5A" in attractions_b:
        score_b += 5
    if "4A" in attractions_a:
        score_a += 3
    if "4A" in attractions_b:
        score_b += 3

    # 生成推荐结果
    winner = city_a if score_a > score_b else city_b
    recommendation = f"""
    📊 城市对比结果：
    
    【{city_a}】总分：{score_a}
    - 天气：{weather_a}
    - 交通：{transport_a}
    - 景点：{attractions_a}
    
    【{city_b}】总分：{score_b}
    - 天气：{weather_b}
    - 交通：{transport_b}
    - 景点：{attractions_b}
    
    ✅ 推荐结论：推荐您去 **{winner}**！
    """

    return recommendation.strip()


# ============================================================
# 2. 定义所有工具
# ============================================================

TOOL_SPEC: list[ChatCompletionToolParam] = [
    # 工具1：查询天气（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的实时天气",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名称，如北京、上海"}
                },
                "required": ["city"],
            },
        },
    },
    # 工具2：查询交通（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_transport",
            "description": "获取指定城市的交通便利度评分",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string", "description": "城市名称"}},
                "required": ["city"],
            },
        },
    },
    # 工具3：查询景点（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_attractions",
            "description": "获取指定城市的热门景点",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string", "description": "城市名称"}},
                "required": ["city"],
            },
        },
    },
    # 工具4：计算对比（依赖前面的结果，必须串行）
    {
        "type": "function",
        "function": {
            "name": "compare_cities",
            "description": "对比两个城市的旅游数据，生成推荐",
            "parameters": {
                "type": "object",
                "properties": {
                    "city_a": {"type": "string", "description": "第一个城市名称"},
                    "city_b": {"type": "string", "description": "第二个城市名称"},
                    "weather_a": {"type": "string", "description": "城市A的天气"},
                    "weather_b": {"type": "string", "description": "城市B的天气"},
                    "transport_a": {"type": "string", "description": "城市A的交通评分"},
                    "transport_b": {"type": "string", "description": "城市B的交通评分"},
                    "attractions_a": {"type": "string", "description": "城市A的景点"},
                    "attractions_b": {"type": "string", "description": "城市B的景点"},
                },
                "required": ["city_a", "city_b"],
            },
        },
    },
]

TOOL_REGISTRY = {
    "get_weather": get_weather,
    "get_transport": get_transport,
    "get_attractions": get_attractions,
    "compare_cities": compare_cities,
}


# ============================================================
# 3. 混合执行引擎（并行 + 链式）
# ============================================================
class HybridAgent:

    def __init__(self):
        self.tools = TOOL_SPEC
        self.messages: list[dict[str, Any]] = []
        # 维护 tool_call_id ↔️ 与 工具调用信息 的关系
        self.tool_call_map: dict[str, dict] = {}

    def _register_tool_call(self, tool_call) -> None:
        """注册工具调用，用于后续追溯结果"""

        self.tool_call_map[tool_call.id] = {
            "name": tool_call.function.name,
            "arguments": tool_call.function.arguments,
        }

    def _get_latest_tool_result(self, tool_name: str, city: str) -> str | None:
        """
        从 messages 中反向追溯提取指定工具的最新执行结果

        Args:
            messages: 完整的对话历史
            tool_name: 工具名称，如 "get_weather"
            city: 可选，如果指定则匹配对应城市的调用

        Returns:
            工具执行结果，如果没找到则返回 None

        关键机制：

         1. _get_latest_tool_result() 从 messages 中反向查找，取最新的匹配结果
         2. 通过 tool_call_id 建立工具调用和工具响应的关联
         3. 不需要外部手动传递数据，Agent 自己知道"查过什么，结果是什么"
        """

        # 先找到该工具对应的最近 tool_call_id
        target_tool_call_id = None
        for msg in reversed(self.messages):
            if msg.get("role") == "assistant" and "tool_calls" in msg:
                for tc in msg["tool_calls"]:
                    if tc["function"]["name"] == tool_name:
                        # 如果指定了城市，检查参数是否匹配
                        if city:
                            args = json.loads(tc["function"]["arguments"])
                            if args.get("city") == city:
                                target_tool_call_id = tc["id"]
                                break
                        else:
                            target_tool_call_id = tc["id"]
                            break
                if target_tool_call_id:
                    break

        if not target_tool_call_id:
            return None

        # 根据 tool_call_id 找对应的 tool 结果
        for msg in reversed(self.messages):
            if (
                msg.get("role") == "tool"
                and msg.get("tool_call_id") == target_tool_call_id
            ):
                return msg.get("content")

        return None

    def _extract_city_data(self, city: str) -> dict[str, str | None]:
        """
        从 messages 中提取某个城市的所有数据
        这是"从 messages 中自动提取"的完整实现
        """
        return {
            "weather": self._get_latest_tool_result("get_weather", city),
            "transport": self._get_latest_tool_result("get_transport", city),
            "attractions": self._get_latest_tool_result("get_attractions", city),
        }

    def _build_compare_args(self, city_a: str, city_b: str) -> dict[str, Any]:
        """
        自动从 messages 中提取数据，构建 compare_cities 工具函数的完整参数

        流程：
        1. 从 messages 中找到所有 get_weather 的调用记录
        2. 匹配城市名，获取对应的 tool 响应结果
        3. 同样提取 get_transport 和 get_attractions 的结果
        4. 组装成完整的参数
        """
        # 提取两个城市的数据
        data_a = self._extract_city_data(city_a)
        data_b = self._extract_city_data(city_b)

        return {
            "city_a": city_a,
            "city_b": city_b,
            "weather_a": data_a["weather"] or "数据缺失",
            "weather_b": data_b["weather"] or "数据缺失",
            "transport_a": data_a["transport"] or "数据缺失",
            "transport_b": data_b["transport"] or "数据缺失",
            "attractions_a": data_a["attractions"] or "数据缺失",
            "attractions_b": data_b["attractions"] or "数据缺失",
        }

    async def execute_parallel_tools(self, tool_calls: list) -> list:
        """
        阶段1：并发执行所有工具（并行）

        1. 遍历 tool_calls 数组，依次解析出 id、name、agruments 参数，统一放入 asyncio.gather() 中并发执行
        2. 最后将结果汇总放入一个 results 数组中，依次构建 'role': 'tool' 角色的消息，放入 messages 数组
        """

        print(f"🚀 并行执行 {len(tool_calls)} 个工具...")

        start_time = time.time()
        tasks = []  # 任务列表

        for tool_call in tool_calls or []:
            self._register_tool_call(tool_call)  # 注册所有工具调用，便于后续追溯结果

            tool_error_info = None
            # 当前 tool_call 工具函数参数解析、调用时发生的错误结果，依次对应 tool_call_id，装入 tool_response 工具执行结果数组中，不再执行该工具函数，后续一并发送给 LLM（以支持部分成功、部分失败、全部成功）

            name = tool_call.function.name

            try:
                arguments = json.loads(tool_call.function.arguments)

                if name not in TOOL_REGISTRY:
                    tool_error_info = f"错误：工具 '{name}' 不存在"
            except json.JSONDecodeError as e:
                # 参数解析失败（传参格式不对）
                tool_error_info = f"错误：参数解析失败：{str(e)}。你传的参数是：{arguments}"
            except TypeError as e:
                # 参数不匹配（缺少必填参数、多了未知参数等）
                tool_error_info = (
                    f"错误：缺少或多了参数：{str(e)}。你传的参数是：{arguments}"
                )
            except Exception as e:  # noqa: BLE001
                # 其他所有错误
                tool_error_info = f"错误：工具执行失败-{str(e)}"

            if tool_error_info is not None:
                # 如果解析当前任务参数时有错误，直接将错误信息作为工具执行结果
                tasks.append(asyncio.sleep(0, result=tool_error_info))
            else:
                # 否则，将该任务的函数添加到任务列表中
                tasks.append(TOOL_REGISTRY[name](**arguments))

        # 并发执行所有任务
        results = await asyncio.gather(*tasks)
        """
        可能的结果：
            1. ['函数1结果','函数2结果','函数3结果']
            2. ['函数1结果','函数2 错误信息','函数3结果']
        """

        elapsed = time.time() - start_time
        print(f"⏱️ 并行阶段完成，耗时 {elapsed:.2f} 秒")

        # 构建工具响应
        tool_response = []  # 工具执行结果列表（'role': 'tool' 身份）
        for i, tool_call in enumerate(tool_calls):
            tool_response.append(
                {
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": results[i],
                }
            )

        return tool_response

    async def execute_serial_tools(self, tool_call) -> dict:
        """
        阶段2：串行执行单个工具（链式）
        """

        name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)

        print(f"🔧 串行调用工具: {name}({arguments})")

        # 注册工具调用
        self._register_tool_call(tool_call)

        if name not in TOOL_REGISTRY:
            return {
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": f"错误：工具 '{name}' 不存在",
            }

        if name == "compare_cities":
            # 先从 messages 对话历史上下文记录中提取之前多工具并行执行的结果数据，再传入 compare_cities 中执行，获取最终的汇总结果
            city_a = arguments["city_a"]
            city_b = arguments["city_b"]

            # 参数提取并合并
            compare_args = self._build_compare_args(city_a, city_b)

            # 执行工具函数（结合之前的依赖数据，汇总结果）
            result = compare_cities(**compare_args)

            return {"role": "tool", "tool_call_id": tool_call.id, "content": result}

        return {
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": "错误：未发起有效工具调用",
        }

    async def run(self, user_query: str, max_steps: int = 10):
        """
        混合执行主流程

        1. 输入 user_query 调用 LLM
        2. 根据 LLM 返回的 tool_calls 长度判断是多工具并行调用还是单工具链式推理
        3. 将所有工具调用结果加入 messages 对话历史上下文数组中
        """
        print("\n" + "=" * 60)
        print(f"👤 用户: {user_query}")
        print("=" * 60)

        self.messages = [{"role": "user", "content": user_query}]
        self.tool_call_map = (
            {}
        )  # 每次运行 Agent 时，重置 tool_call_id 与 工具调用结果的映射
        step_count = 0

        while step_count < max_steps:
            step_count += 1

            print(f"\n--- 第 {step_count} 步 ---")

            # 调用 LLM 模型
            response = llm_client.chat.completions.create(
                model=MODEL,
                messages=cast(list[ChatCompletionMessageParam], self.messages),
                tools=self.tools,
                tool_choice="auto",
                max_tokens=1024,
            )

            # 直接从响应中读取官方计数值
            print(f"📊 提示词 Token 数: {response.usage.prompt_tokens}")
            print(f"📊 生成 Token 数: {response.usage.completion_tokens}")
            print(f"📊 总计 Token 数: {response.usage.total_tokens}")

            message = response.choices[0].message

            # 检查是否有工具调用
            if not message.tool_calls:
                print("✅ 推理完成，生成最终答案")
                final_reply = message.content
                self.messages.append(
                    {"role": "assistant", "content": final_reply or ""}
                )

                return final_reply, self.messages

            # ===== 判断：并行还是串行？ =====
            if len(message.tool_calls) > 1:
                # 多工具并行调用

                print(f"📤 检测到 {len(message.tool_calls)} 个并行工具调用:")

                for tc in message.tool_calls:
                    print(f"   - {tc.function.name}({tc.function.arguments})")  #

                # 将 LLM 的 {'role':'assistant', 'tool_calls':[]} 工具调用申请加入 messages 对话历史上下文数组中（以字典形式，方便解析获取）
                self.messages.append(message.model_dump())

                # 并行执行所有工具，获取工具执行结果
                tool_responses = await self.execute_parallel_tools(message.tool_calls)

                # 将工具执行结果加入 messages 对话历史上下文数组中
                for ts in tool_responses:
                    self.messages.append(ts)

            else:
                # 单工具链式调用
                tool_call = message.tool_calls[0]
                print(
                    f"📤 检测到 1 个工具调用: {tool_call.function.name}({tool_call.function.arguments})"
                )

                # 将 LLM 的工具调用申请加入 messages 对话历史上下文数组中
                self.messages.append(message.model_dump())

                # 串行执行单个工具，获取工具执行结果
                tool_response = await self.execute_serial_tools(tool_call)

                # 将工具执行结果加入 messages 对话历史上下文数组中
                if tool_response:
                    self.messages.append(tool_response)

        return "推理步骤超过限制，请简化问题", self.messages


# ============================================================
# 4. 运行示例
# ============================================================
async def main():
    # 构建 Agent
    agent = HybridAgent()

    # 用户输入
    query = (
        "我想去北京和上海旅游，帮我对比一下两地的天气、交通和景点，推荐一个更好的目的地"
    )

    # Agent 执行
    result, history = await agent.run(query)

    print("\n" + "=" * 60)
    print("🤖 最终回复:")
    print("=" * 60)
    print(result)

    print("\n" + "=" * 60)
    print("📜 完整的 messages 历史（用于验证数据提取）:")
    print("=" * 60)

    for i, msg in enumerate(history):
        role = msg.get("role", "unknown")
        if role == "user":
            print(f"{i}: 👤 用户: {msg['content']}")
        elif role == "assistant" and "tool_calls" in msg:
            for tc in msg["tool_calls"]:
                print(
                    f"{i}: 🤖 调用: {tc['function']['name']}({tc['function']['arguments']})"
                )
        elif role == "tool":
            print(f"{i}: 🔧 返回: {msg['content'][:80]}...")
        elif role == "assistant" and "content" in msg:
            print(f"{i}: 🤖 回答: {msg['content'][:80]}...")


if __name__ == "__main__":
    asyncio.run(main())
```

##### 运行效果

```css
============================================================
👤 用户: 我想去北京和上海旅游，帮我对比一下两地的天气、交通和景点，推荐一个更好的目的地
============================================================

--- 第 1 步 ---
📊 提示词 Token 数: 697
📊 生成 Token 数: 307
📊 总计 Token 数: 1004
📤 检测到 6 个并行工具调用:
   - get_weather({"city": "北京"})
   - get_weather({"city": "上海"})
   - get_transport({"city": "北京"})
   - get_transport({"city": "上海"})
   - get_attractions({"city": "北京"})
   - get_attractions({"city": "上海"})
🚀 并行执行 6 个工具...
⏱️ 并行阶段完成，耗时 1.81 秒

--- 第 2 步 ---
📊 提示词 Token 数: 1136
📊 生成 Token 数: 297
📊 总计 Token 数: 1433
📤 检测到 1 个工具调用: compare_cities({"city_a": "北京", "city_b": "上海", "weather_a": "25°C 晴，空气质量良好", "weather_b": "28°C 多云，湿度较高", "transport_a": "8.5/10，地铁覆盖广泛，早晚高峰拥堵", "transport_b": "9.0/10，公共交通发达，出行便利", "attractions_a": "故宫、长城、天坛、颐和园（4个5A景区）", "attractions_b": "外滩、东方明珠、迪士尼、豫园（4个5A景区）"})
🔧 串行调用工具: compare_cities({'city_a': '北京', 'city_b': '上海', 'weather_a': '25°C 晴，空气质量良好', 'weather_b': '28°C 多云，湿度较高', 'transport_a': '8.5/10，地铁覆盖广泛，早晚高峰拥堵', 'transport_b': '9.0/10，公共交通发达，出行便利', 'attractions_a': '故宫、长城、天坛、颐和园（4个5A景区）', 'attractions_b': '外 滩、东方明珠、迪士尼、豫园（4个5A景区）'})

--- 第 3 步 ---
📊 提示词 Token 数: 1598
📊 生成 Token 数: 379
📊 总计 Token 数: 1977
✅ 推理完成，生成最终答案

============================================================
🤖 最终回复:
============================================================
根据对比结果，为您整理如下：

## 📊 北京 vs 上海 旅游对比

| 维度 | 北京 | 上海 |
|------|------|------|
| **天气** | 25°C 晴，空气质量良好 ✅ | 28°C 多云，湿度较高 |
| **交通** | 8.5/10，地铁覆盖广，但早晚高峰拥堵 | 9.0/10，公共交通发达，出行便利 ✅ |
| **景点** | 故宫、长城、天坛、颐和园（4个5A） | 外滩、东方明珠、迪士尼、豫园（4个5A） |

## 💡 推荐结论

系统综合评分两地打平（各12分），但结合当前实际情况，**更推荐上海**，理由如下：

1. **天气舒适度**：北京当前晴好、空气优，但上海湿度虽高、温度仅高3°C，体感差异不大。
2. **交通便利性**：上海评分更高（9.0 vs 8.5），公共交通发达，出行更省心。
3. **景点类型**：北京以历史文化景观为主（故宫、长城等），上海兼具都市风情与娱乐体验（外滩、迪士尼），选择更多元。

## 🎯 最终建议

- **偏爱历史古迹、文化深度游** → 选 **北京**（天气还更好）
- **偏爱都市观光、现代娱乐** → 选 **上海**（交通更便利）

如果您时间充裕，两地都值得一去！需要我再帮您查询其他信息吗？😊

============================================================
📜 完整的 messages 历史（用于验证数据提取）:
============================================================
0: 👤 用户: 我想去北京和上海旅游，帮我对比一下两地的天气、交通和景点，推荐一个更好的目的地
1: 🤖 调用: get_weather({"city": "北京"})
1: 🤖 调用: get_weather({"city": "上海"})
1: 🤖 调用: get_transport({"city": "北京"})
1: 🤖 调用: get_transport({"city": "上海"})
1: 🤖 调用: get_attractions({"city": "北京"})
1: 🤖 调用: get_attractions({"city": "上海"})
2: 🔧 返回: 25°C 晴，空气质量良好...
3: 🔧 返回: 28°C 多云，湿度较高...
4: 🔧 返回: 交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵...
5: 🔧 返回: 交通评分 9.0/10，公共交通发达，出行便利...
6: 🔧 返回: 故宫、长城、天坛、颐和园（4个5A景区）...
7: 🔧 返回: 外滩、东方明珠、迪士尼、豫园（4个5A景区）...
8: 🤖 调用: compare_cities({"city_a": "北京", "city_b": "上海", "weather_a": "25°C 晴，空气质量良好", "weather_b": "28°C 多云，湿度较高", "transport_a": "8.5/10，地铁覆盖广泛，早晚高峰拥堵", "transport_b": "9.0/10，公共交通发达，出行便利", "attractions_a": "故宫、长城、天坛、颐和园（4个5A景区）", "attractions_b": "外滩、东方明珠、迪士尼、豫园（4个5A景区）"})
9: 🔧 返回: 📊 城市对比结果：

    【北京】总分：12
    - 天气：25°C 晴，空气质量良好
1: 🤖 调用: get_weather({"city": "北京"})
1: 🤖 调用: get_weather({"city": "上海"})
1: 🤖 调用: get_transport({"city": "北京"})
1: 🤖 调用: get_transport({"city": "上海"})
1: 🤖 调用: get_attractions({"city": "北京"})
1: 🤖 调用: get_attractions({"city": "上海"})
2: 🔧 返回: 25°C 晴，空气质量良好...
3: 🔧 返回: 28°C 多云，湿度较高...
4: 🔧 返回: 交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵...
5: 🔧 返回: 交通评分 9.0/10，公共交通发达，出行便利...
6: 🔧 返回: 故宫、长城、天坛、颐和园（4个5A景区）...
7: 🔧 返回: 外滩、东方明珠、迪士尼、豫园（4个5A景区）...
8: 🤖 调用: compare_cities({"city_a": "北京", "city_b": "上海", "weather_a": "25°C 晴，空气质量良好", "weather_b": "28°C 多云，湿度较高", "transport_a": "8.5/10，地铁覆盖广泛，早晚高峰拥堵", "transport_b": "9.0/10，公共交通发达，出行便利", "attractions_a": "故宫、长城、天坛、颐和园（4个5A景区）", "attractions_b": "外滩、东方明珠、迪士尼、豫园（4个5A景区）"})
9: 🔧 返回: 📊 城市对比结果：

    【北京】总分：12
    - 天气：25°C 晴，空气质量良好
6: 🔧 返回: 故宫、长城、天坛、颐和园（4个5A景区）...
7: 🔧 返回: 外滩、东方明珠、迪士尼、豫园（4个5A景区）...
8: 🤖 调用: compare_cities({"city_a": "北京", "city_b": "上海", "weather_a": "25°C 晴，空气质量良好", "weather_b": "28°C 多云，湿度较高", "transport_a": "8.5/10，地铁覆盖广泛，早晚高峰拥堵", "transport_b": "9.0/10，公共交通发达，出行便利", "attractions_a": "故宫、长城、天坛、颐和园（4个5A景区）", "attractions_b": "外滩、东方明珠、迪士尼、豫园（4个5A景区）"})
9: 🔧 返回: 📊 城市对比结果：

    【北京】总分：12
    - 天气：25°C 晴，空气质量良好
    - 交通：交通评分 8.5/10，地铁覆盖广泛，...
10: 🤖 回答: 根据对比结果，为您整理如下：

## 📊 北京 vs 上海 旅游对比

| 维度 | 北京 | 上海 |
|------|------|------|
| **...
```

##### 核心架构

###### 三层俯视图

```css
┌─────────────────────────────────────────────────────────────────────────────┐
│                          用户输入层                                        │
│                  "我想去北京和上海旅游，对比天气、交通、景点"                │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                       控制层（HybridAgent）                                │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    while step_count < max_steps:                     │ │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │ │
│  │  │ 1. 调用模型  │ → │ 2. 判断模式 │ → │ 3. 执行工具 │             │ │
│  │  │ (LLM决策)   │    │ 并行/串行   │    │ (实际干活)  │             │ │
│  │  └─────────────┘    └─────────────┘    └─────────────┘             │ │
│  │                           │                                          │ │
│  │                           ▼                                          │ │
│  │                    ┌─────────────┐                                   │ │
│  │                    │ 4. 追加历史 │ ←─── 自我记忆                     │ │
│  │                    │ (messages)  │                                   │ │
│  │                    └─────────────┘                                   │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        工具执行层（业务函数）                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐      │
│  │ get_weather │  │get_transport│  │get_attract- │  │compare_     │      │
│  │   (1.5s)    │  │   (1.2s)    │  │  ions(1.8s) │  │ cities(0s)  │      │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘      │
└─────────────────────────────────────────────────────────────────────────────┘
```

###### 核心架构：控制层内部流程

```css
┌─────────────────────────────────────────────────────────────────────────────┐
│                         HybridAgent.run()                                  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Step 1: 初始化                                                    │   │
│  │  self.messages = [{"role": "user", "content": user_query}]        │   │
│  │  self.tool_call_map = {}                                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Step 2: 调用LLM决策                                               │   │
│  │  response = client.chat.completions.create(                        │   │
│  │      model="gpt-4o",                                               │   │
│  │      messages=self.messages,  ←─── 带着所有历史                    │   │
│  │      tools=self.tools         ←─── 所有可用工具                    │   │
│  │  )                                                                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│                    ┌────────────────────────────────┐                      │
│                    │  message.tool_calls 存在吗？   │                      │
│                    └────────────────────────────────┘                      │
│                         │                    │                             │
│                      是 │                    │ 否                          │
│                         ▼                    ▼                             │
│  ┌──────────────────────────────┐  ┌──────────────────────┐               │
│  │  Step 3: 判断并行/串行       │  │  最终答案生成        │               │
│  │  ┌────────────────────────┐  │  │  return message.    │               │
│  │  │ len(tool_calls) > 1?   │  │  │  content            │               │
│  │  └────────────────────────┘  │  └──────────────────────┘               │
│  │        │          │          │                                         │
│  │     是 │          │ 否       │                                         │
│  │        ▼          ▼          │                                         │
│  │  ┌───────────┐ ┌──────────┐ │                                         │
│  │  │ 🚀并行执行 │ │ 🔧串行执行│ │                                         │
│  │  │_execute_  │ │_execute_ │ │                                         │
│  │  │parallel_  │ │serial_   │ │                                         │
│  │  │tools()    │ │tools()   │ │                                         │
│  │  └───────────┘ └──────────┘ │                                         │
│  └──────────────────────────────┘                                         │
│                                      │                                      │
│                                      ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Step 4: 追加历史（记忆更新）                                      │   │
│  │  self.messages.append(message)           # 模型的工具调用决定      │   │
│  │  self.messages.append(tool_response)     # 工具执行结果            │   │
│  │  self.tool_call_map[tc.id] = {...}       # 建立ID映射供后续追溯   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Step 5: 循环回到 Step 2                                            │   │
│  │  直到 message.tool_calls 为空 或 step_count >= max_steps           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

###### 数据流图：messages 的生命周期

```css
┌─────────────────────────────────────────────────────────────────────────────┐
│                         messages 数组的演变                                 │
│                                                                             │
│  [初始状态]                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Index 0: {"role": "user", "content": "对比北京和上海旅游"}        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  [第1轮 - LLM决定并行调用6个工具]                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Index 1: {"role": "assistant", "tool_calls": [6个工具调用]}      │   │
│  │  Index 2: {"role": "tool", "tool_call_id": "id1", "content": "25°C"}│   │
│  │  Index 3: {"role": "tool", "tool_call_id": "id2", "content": "8.5"} │   │
│  │  Index 4: {"role": "tool", "tool_call_id": "id3", "content": "故宫"}│   │
│  │  Index 5: {"role": "tool", "tool_call_id": "id4", "content": "28°C"}│   │
│  │  Index 6: {"role": "tool", "tool_call_id": "id5", "content": "9.0"} │   │
│  │  Index 7: {"role": "tool", "tool_call_id": "id6", "content": "外滩"}│   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  [第2轮 - LLM决定串行调用compare_cities]                                   │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Index 8: {"role": "assistant", "tool_calls": [compare_cities]}   │   │
│  │  Index 9: {"role": "tool", "content": "推荐你去上海"}              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  [第3轮 - LLM无工具调用，生成最终回复]                                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Index 10: {"role": "assistant", "content": "综合对比，推荐上海"}   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

###### 关键机制：数据自动提取

```css
┌─────────────────────────────────────────────────────────────────────────────┐
│                  _build_compare_args() 工作原理                             │
│                                                                             │
│  输入: city_a="北京", city_b="上海"                                         │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Step 1: _extract_city_data("北京")                                 │ │
│  │  ┌─────────────────────────────────────────────────────────────┐   │ │
│  │  │  在 messages 中从后往前找：                                  │   │ │
│  │  │  ┌──────────────────────────────────────────────────────┐   │   │ │
│  │  │  │  找 get_weather 且 city="北京" 的 tool_call_id       │   │   │ │
│  │  │  │  → 找到 id1                                         │   │   │ │
│  │  │  │  找 id1 对应的 tool 响应                              │   │   │ │
│  │  │  │  → "25°C 晴，空气质量良好"                           │   │   │ │
│  │  │  └──────────────────────────────────────────────────────┘   │   │ │
│  │  │  ┌──────────────────────────────────────────────────────┐   │   │ │
│  │  │  │  找 get_transport 且 city="北京" 的 tool_call_id     │   │   │ │
│  │  │  │  → 找到 id2                                         │   │   │ │
│  │  │  │  找 id2 对应的 tool 响应                              │   │   │ │
│  │  │  │  → "交通评分 8.5/10"                                 │   │   │ │
│  │  │  └──────────────────────────────────────────────────────┘   │   │ │
│  │  │  ┌──────────────────────────────────────────────────────┐   │   │ │
│  │  │  │  找 get_attractions 且 city="北京" 的 tool_call_id   │   │   │ │
│  │  │  │  → 找到 id3                                         │   │   │ │
│  │  │  │  找 id3 对应的 tool 响应                              │   │   │ │
│  │  │  │  → "故宫、长城、天坛、颐和园"                        │   │   │ │
│  │  │  └──────────────────────────────────────────────────────┘   │   │ │
│  │  └─────────────────────────────────────────────────────────────┘   │ │
│  │  返回: {"weather": "25°C 晴", "transport": "8.5", "attractions": "故宫"}│ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                      │                                      │
│                                      ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Step 2: 同样提取 "上海" 的数据                                     │ │
│  │  返回: {"weather": "28°C 多云", "transport": "9.0", "attractions": "外滩"}│ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                      │                                      │
│                                      ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │  Step 3: 组装成 compare_cities 的完整参数                           │ │
│  │  {                                                                  │ │
│  │    "city_a": "北京",   "city_b": "上海",                           │ │
│  │    "weather_a": "25°C 晴",  "weather_b": "28°C 多云",             │ │
│  │    "transport_a": "8.5",   "transport_b": "9.0",                  │ │
│  │    "attractions_a": "故宫", "attractions_b": "外滩"               │ │
│  │  }                                                                  │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

###### 完整架构

```css
用户输入
   │
   ▼
┌─────────────────────────────────────────────────────────────────┐
│  大脑（LLM）←── 每轮看一遍 messages（记忆）                    │
│   │                                                            │
│   ├── 决定：我需要数据 → 输出 tool_calls                       │
│   │        │                                                   │
│   │        ├── 多个 → 🚀 并行执行（async.gather）             │
│   │        └── 单个 → 🔧 串行执行                             │
│   │                                                            │
│   ├── 决定：我已经有数据了 → 输出 compare_cities              │
│   │        └── 🔧 执行对比（从 messages 自动提取数据）        │
│   │                                                            │
│   └── 决定：我可以回答了 → 输出 content（无 tool_calls）      │
│        └── ✅ 返回最终答案                                     │
└─────────────────────────────────────────────────────────────────┘
   │
   ▼
工具层（实际干活）
   ├── get_weather()     → "25°C 晴"
   ├── get_transport()   → "8.5/10"
   ├── get_attractions() → "故宫、长城"
   └── compare_cities()  → "推荐去上海"
```

# Agent 范式工程体系

## =ReAct 微循环

## 多轮自我反思（Self-Reflexion）

### 核心概念

在 Agent 架构中，**“自我反思（Reflection）”**的核心逻辑是 **不直接将第一次（或某一次）工具调用的结果呈现给用户**，而是引入一个**检查者（Evaluator）角色**，对**LLM 模型当前获取的信息**进行**自我评估**。如果发现**信息不足、有逻辑漏洞或不符合用户提问需求**，就**自我修正**并**重新发起行动（Action）**，直到**满足退出条件**（或**达到反思循环最大次数限制**）。

- **Agent 设计的完整闭环**：**自我反思（Reflexion）= `计划 → 执行 → 评估 → 反思 → 改进 → 再执行` 闭环**。

> [!NOTE]
>
> 举例说明：
>
> **任务**：用户问"帮我查一下张三的订单总额，然后发邮件报告给张三"。
>
> ------
>
> **❌ 普通 Agent（无反思）**
>
> 1. 调用 `get_user_email("张三")` → 查不到，返回 `None`
> 2. 调用 `send_email(to=None, subject="订单报告", body="...")` → 因为邮箱为 `None`，直接报错
> 3. 流程中断，任务失败 ❌
>
> ------
>
> **✅ 带 Reflexion 的 Agent**
>
> 1. 调用 `get_user_email("张三")` → 查不到，返回 `None`
> 2. **🧠 触发反思**：系统检测到工具执行失败（返回值为 `None`），自动调用 LLM 分析失败原因
>    - LLM 分析："`get_user_email` 返回 `None`，说明数据库里没有'张三'这个精确匹配项。可能是用户提供的名字不完整（如缺少全名），或系统里存的是英文名/别名。"
> 3. **策略决策**：LLM 判断这是"信息缺失"导致的失败，决定向用户补充提问
> 4. **改进**：调用 `ask_user("系统中未找到'张三'的邮箱，请提供张三的完整姓名或邮箱地址")`
> 5. 用户回复："zhangsan@email.com"
> 6. 用补充信息重新执行：`send_email(to="zhangsan@email.com", subject="订单报告", body="...")`
> 7. 发送成功 ✅
>
> ------
>
> **核心差异**：
>
> | 维度             | 普通 Agent     | 带 Reflexion 的 Agent                  |
> | :--------------- | :------------- | :------------------------------------- |
> | **失败后行为**   | 直接报错退出   | 触发反思流程                           |
> | **错误处理方式** | 硬编码异常捕获 | LLM 动态分析原因                       |
> | **恢复策略**     | 无             | 根据分析结果决策（问用户/重试/换方案） |
> | **最终结果**     | 任务失败       | 任务完成                               |
>
> **一句话总结**：Reflexion 让 Agent 从"遇到错误就死"升级为"遇到错误先思考再行动"，通过**执行 → 检测失败 → 反思原因 → 制定策略 → 重新执行**的闭环，实现自主修复。

#### 核心优势-能力增强

自我反思（Reflexion）是一种**增强能力**，可以**应用在任何与 LLM 模型调用的交互过程中**：

| 基础应用 | Reflexion 增强                                         |
| :------- | :----------------------------------------------------- |
| 基础调用 | 调用失败时，反思原因（参数错误？限流？），调整后再调用 |
| 并行调用 | 并行完成后，反思哪些数据不够精确，针对性补查           |
| 链式推理 | 每一步之后都反思“这一步结果是否符合预期”，提前纠正方向 |
| 错误处理 | 不仅把错误喂给模型，还让模型解释“为什么会错”           |

**Reflexion 就是“在所有流程上，加一层自我审视”**。

#### 避坑点

1. **❌ 问题 1：反思提示词位置错误**

   ```python
   # ❌ 错误：反思时把"反思提示词"当作 user 消息追加
   reflection_response = client.chat.completions.create(
       model="gpt-4o",
       messages=messages + [
           {"role": "user", "content": "请评估刚刚的工具执行结果..."}
       ],
       tools=[],  # 禁止调用工具
       tool_choice="none"
   )
   ```

   **后果：**`messages + [{"role": "user", ...}]` 会**污染原始对话历史**，因为这条 **“反思提示词”** **不是用户真正说的话**，却混进了 `message` 对话历史中，会导致下一轮对话历史中包含 **“伪用户信息”**，从而导致 对话历史的 **API 角色发生混乱**。

2. **❌ 问题 2：反思结果没有正确注入上下文**

   ```python
   # ❌ 错误：只是简单追加 assistant 消息
   messages.append({
       "role": "assistant",
       "content": f"上一轮执行后的反思：{reflection}\n请根据反思改进下一步行动。"
   })
   ```

   **问题**：这里把反思结果伪装成 `assistant` 的回复，但模型在下一轮看到时，会混淆"这是模型自己说的"还是"系统强制塞给它的指令"。

3. **❌ 问题 3：没有区分"最终答案"和"中间推理"**

   Reflexion 的核心是**模型自己评估自己**，但如果把评估过程暴露给了模型，却**没有让模型真正区分"这是反思"和"这是最终答案"**，导致模型可能把反思内容当作最终输出。

### 实现模式

要实现优雅且稳健的多轮反思，通常有以下两种主流的实现模式：

#### 1. 双 Agent 架构（`Actor-Critic` 模式）

**Reflexion 的正确姿势：反思是"旁观者评估"，而不是"参与者对话"。**

##### 核心思想

​	将系统**拆分**为两个**独立**的 **Agent 角色**（可以用**同一个 LLM 模型**，但使用**不同**的 **System Prompt** 和 **独立的 `message` 上下文消息队列**）：

1. **执行者（Actor Worker/ Agent）**：**复杂分析问题、决定调用什么工具、获取真实数据**并给出**初步回答**

2. **评估者/反思者（Critic/Evaluator Agent）**：

   专门**审查** **“用户提问”** 与 **“当前回答/工具数据”** 之间的**差距**，并**输出**具体的**反思修改建议**或**方案通过指令（`READY`）**

核心机制：

​    1. `Actor` 代理**回答问题**后，将**问题和回答发送给 `Critic` 代理**，`Critic` 代理**评估**后给出**反馈**

​    2. `Actor` 代理**根据** `Critic` 代理的**反馈，调整**自己的**回答策略**

> [!WARNING]
>
> **注意点**：
>
> ​	**千万不要试图**将 **“执行工具”** 与 **“反思评估”** **混在同一个 `messages` 上下文历史中**，这会**导致**发给 LLM API 的**角色（`Role`）交错混乱**（`tool` 后面跟 `user`，再跟 `assistant` 自言自语）。

##### 架构流程图

```css
[用户提问]
   │
   ▼
┌──────────────────────────────┐
│  执行者 (Actor)               │◄────────┐
│  1. 调用工具/更新解答           │         │
└──────────────┬───────────────┘         │ 重新补充执行
               │ 传递 (问题 + 当前回答)    │ (附带反思建议)
               ▼                         │
┌──────────────────────────────┐         │
│  评估者 (Critic)              │         │
│  判断是否完整满足用户需求?       ├─────────┘
└──────────────┬───────────────┘  未通过 (PASS = False)
               │ 通过 (PASS = True)
               ▼
          [最终输出给用户]
```

##### 核心实现步骤

整个 Reflection Agent 的核心实现包含 4 个步骤：

1. **初始化消息队列 (Init Context)**
   - 将系统的 `system` Prompt 与用户的 `user` 问题压入 `messages` 队列，建立基础对话上下文。
2. **执行者决策与工具调度 (Actor Execution)**
   - 将 `messages` 发送给 LLM。若返回 `tool_calls`，则通过 `asyncio.gather()` **并行调用**底层工具库。
   - 将封装为 `role: "tool"` 的执行结果写回队列，并让 LLM 生成当前的汇总解答 `current_answer`。
3. **独立评估与反思 (Critic Evaluation)**
   - 开启**独立上下文**（不带历史聊天记录）向 LLM 发起 JSON 格式的审查请求，对比 `user_question` 与 `current_answer`。
   - 评估者返回是否满意（`is_satisfied: true/false`）及具体改进建议（`suggestion`）。
4. **建议注入与迭代循环 (Reflection Loop)**
   - **评估通过/达到上限**：直接输出 `current_answer` 并结束流程。
   - **评估未通过**：将 `suggestion` 包装为带有 `【系统提醒】` 标识的 `role: "user"` 消息注入 `messages` 队列，重新触发 Step 2，指引下一轮补全。

##### 设计核心准则

1. **消息队列隔离**：

   ​	**反思评估的提示词**（如“请检查当前回答”）最好**不要混入** Agent 的核心**工具调用链条**（**`tool` 消息和对应的 `assistant tool_calls` 必须严丝合缝紧贴**），否则极易导致 **API 校验报错**。

2. **结构化输出约束**：

   ​	**反思评估（Evaluator）阶段**，**务必使用 `response_format={"type": "json_object"}` 强制模型输出 JSON 格式**（包含 bool 类型的 `is_satisfied` 状态和字符串类型的 `suggestion`），比从纯文本判断是否有 `"READY"` 关键字**更稳健**。

3. **设置最大反思上限（Max Loops）**：

   必须设置 **`max_reflectionss`（通常 2~3 次）**，防止模型陷入**“永远觉得不满意”**的**无休止死循环**，造成 API 额度浪费。

##### 代码示例

```python
import asyncio
import json
from openai.types.chat.chat_completion_message_param import ChatCompletionMessageParam
from openai.types.chat.chat_completion_message import ChatCompletionMessage
import random

import time
from typing import Any, Optional, cast
from openai import OpenAI
from openai.types.chat import (
    ChatCompletionMessage,
    ChatCompletionMessageParam,
    ChatCompletionMessageToolCallUnion,
    ChatCompletionToolParam,
)


# ============================================================
# 1. 模拟业务函数（带延迟，模拟真实API）
# ============================================================
async def get_weather(city: str) -> str:
    """模拟天气查询API"""
    await asyncio.sleep(1.5)  # 模拟网络延迟
    weather_data = {
        "北京": "25°C 晴，空气质量良好",
        "上海": "28°C 多云，湿度较高",
        "深圳": "30°C 阵雨，注意带伞",
    }
    return weather_data.get(city, f"错误：{city} 天气数据暂无")


async def get_transport(city: str) -> str:
    """模拟交通API"""
    await asyncio.sleep(1.2)
    transport_data = {
        "北京": "交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵",
        "上海": "交通评分 9.0/10，公共交通发达，出行便利",
        "深圳": "交通评分 8.0/10，道路规划良好",
    }
    return transport_data.get(city, f"错误：{city} 交通数据暂无")


async def get_attractions(city: str) -> str:
    """模拟景点API"""
    await asyncio.sleep(1.8)
    attractions_data = {
        "北京": "故宫、长城、天坛、颐和园（4个5A景区）",
        "上海": "外滩、东方明珠、迪士尼、豫园（4个5A景区）",
        "深圳": "世界之窗、欢乐谷、大小梅沙（3个4A景区）",
    }
    return attractions_data.get(city, f"错误：{city} 景点数据暂无")


# ============================================================
# 2. 定义所有工具
# ============================================================

TOOL_SPEC: list[ChatCompletionToolParam] = [
    # 工具1：查询天气（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的实时天气",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string", "description": "城市名称，如北京、上海"}
                },
                "required": ["city"],
            },
        },
    },
    # 工具2：查询交通（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_transport",
            "description": "获取指定城市的交通便利度评分",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string", "description": "城市名称"}},
                "required": ["city"],
            },
        },
    },
    # 工具3：查询景点（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_attractions",
            "description": "获取指定城市的热门景点",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string", "description": "城市名称"}},
                "required": ["city"],
            },
        },
    },
]

TOOL_REGISTRY = {
    "get_weather": get_weather,
    "get_transport": get_transport,
    "get_attractions": get_attractions,
}


class HelperAgent:
    """带多轮反思的天气报告 + 交通评分 + 景点推荐 Agent"""

    API_KEY = "sk-xxx"
    BASE_URL = "https://api.deepseek.com"
    MODEL = "deepseek-v4-pro"

    def __init__(self):
        # 构建 OpenAI 客户端
        self.llm_client = OpenAI(
            api_key=HelperAgent.API_KEY,
            base_url=HelperAgent.BASE_URL,
        )
        self.messages = []

    async def execute_parallel_tools(self, tool_calls: list) -> list:
        """
        阶段1：并发执行所有工具（并行）

        1. 遍历 tool_calls 数组，依次解析出 id、name、agruments 参数，统一放入 asyncio.gather() 中并发执行
        2. 最后将结果汇总放入一个 results 数组中，依次构建 'role': 'tool' 角色的消息，放入 messages 数组
        """

        print(f"🚀 并行执行 {len(tool_calls)} 个工具...")

        start_time = time.time()
        tasks = []  # 任务列表

        for tool_call in tool_calls or []:
            tool_error_info = None
            # 工具函数参数解析时发生的错误结果，则装入 tool_error_info 工具执行错误结果数组中，并依次对应 tool_call_id，装入 tool_response 工具执行结果数组中，不再执行该工具函数，后续一并发送给 LLM

            name = tool_call.function.name

            try:
                arguments = json.loads(tool_call.function.arguments)

                if name not in TOOL_REGISTRY:
                    tool_error_info = f"错误：工具 '{name}' 不存在"
            except json.JSONDecodeError as e:
                # 参数解析失败（传参格式不对）
                tool_error_info = f"错误：参数解析失败：{str(e)}。你传的参数是：{arguments}"
            except TypeError as e:
                # 参数不匹配（缺少必填参数、多了未知参数等）
                tool_error_info = (
                    f"错误：缺少或多了参数：{str(e)}。你传的参数是：{arguments}"
                )
            except Exception as e:  # noqa: BLE001
                # 其他所有错误
                tool_error_info = f"错误：工具执行失败-{str(e)}"

            if tool_error_info is not None:
                # 如果解析当前任务参数时有错误，直接将错误信息作为工具执行结果
                tasks.append(asyncio.sleep(0, result=tool_error_info))
            else:
                # 否则，将该任务的函数添加到任务列表中
                tasks.append(TOOL_REGISTRY[name](**arguments))

        # 并发执行所有任务
        results = await asyncio.gather(*tasks)
        """
        可能的结果：
            1. ['函数1结果','函数2结果','函数3结果']
            2. ['函数1结果','函数2 错误信息','函数3结果']
        """

        elapsed = time.time() - start_time
        print(f"⏱️ 并行阶段完成，耗时 {elapsed:.2f} 秒")

        # 构建工具响应
        tool_response = []  # 工具执行结果列表（'role': 'tool' 身份）
        for i, tool_call in enumerate(tool_calls):
            tool_response.append(
                {
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": results[i],
                }
            )

        return tool_response

    # ============================================================
    # 1. 独立的反思评估函数（Critic）
    # ============================================================
    async def evaluate_response(self, user_question: str, current_answer: str) -> dict:
        """评估者 Agent：
        单独发起一次 LLM 请求，评估 user_question 用户提问与 current_answer当前结果是否满意
        """

        eval_prompt = f"""
        你是一个严格的解答审查员。请评估下面的“当前解答”是否已经完整、准确地回答了“用户问题”。

        【用户问题】：{user_question}
        【当前解答】：{current_answer}

        请以标准的 JSON 格式返回结果，格式如下：
        {{
            "is_satisfied": true 或 false, 表示是否满意
            "suggestion": "如果满意填'无'；如果不满意，请指出具体还缺少什么信息，以及下一步应该调用什么工具或补充什么内容。"
        }}
        """

        response = self.llm_client.chat.completions.create(
            model=HelperAgent.MODEL,
            
            messages=[{"role": "user", "content": eval_prompt}],  # 独立的对话历史上下文
            response_format={"type": "json_object"},  # 强制要求 JSON 结构化输出
        )

        # 评估结果：{ 'is_satisfied': True/False, 'suggestion': '反思建议...' }
        return json.loads(response.choices[0].message.content or "")

    async def run_reflection_agent(self, user_question: str, max_reflectionss: int = 3):
        """主循环：执行者的上下文环境"""

        print(f"🔍 用户提问：{user_question}")

        self.messages = [
            {
                "role": "system",
                "content": "你是一个能够使用工具回答问题的智能助手。请尽可能全面地回答用户的问题。",
            },
            {"role": "user", "content": user_question},
        ]

        for cycle in range(max_reflectionss + 1):  # 最多评估 3 轮
            print(f"\n🔄 --- 第 {cycle + 1} 轮执行/反思 ---")

            # 1. 执行者根据当前上下文生成回答（可能触发工具调用）
            response = self.llm_client.chat.completions.create(
                model=HelperAgent.MODEL,
                messages=self.messages,
                tools=TOOL_SPEC,
                tool_choice="auto",
            )

            assistant_message = response.choices[0].message
            print(f"🤖 LLM 回复：{assistant_message.content}")

            # 2. 添加 LLM 的回答到 messages 中
            self.messages.append(assistant_message.model_dump())

            # 3. 如果 LLM 申请了工具调用，先执行工具并将结果存入 messages 对话上下文中
            if assistant_message.tool_calls:
                # 3.1 获取工具调用、并行执行工具
                tool_response = await self.execute_parallel_tools(
                    assistant_message.tool_calls
                )

                # 3.2 将工具响应添加到 messages 中
                for ts in tool_response:
                    self.messages.append(ts)

                print(f"🔧 工具执行结果：{tool_response}")

                # 💡 3.3 让 LLM 基于工具返回结果生成文字总结
                summary_res = self.llm_client.chat.completions.create(
                    model=HelperAgent.MODEL, messages=self.messages
                )

                # 💡 3.4 将工具执行结果的文字总结作为当前回答（用于 “评估者” 反思评估）
                current_answer = summary_res.choices[0].message.content

            else:
                # 4. 如果没有工具调用，则直接将 LLM 的最终回复传入给 “评估者” 进行反思评估
                current_answer = assistant_message.content

            # 4. 最后一轮不需要反思评估，直接返回
            if cycle == max_reflectionss:
                print("⚠️ 已达到最大反思次数，直接输出当前最完整的结果。")
                return current_answer

            # 5. 核心：触发反思评估
            print("💡 正在评估解答质量...")
            eval_result = await self.evaluate_response(
                user_question, current_answer or ""
            )

            # 6. 评估者 Agent 评估当前回答是否满意，并决定是否返回还是继续修改
            if eval_result.get("is_satisfied"):
                print("🎉 评估通过，当前回答已经完美，无需修改。")
                return current_answer
            else:
                suggestion = eval_result.get("suggestion")
                print(f"❌ 评估未通过，反思建议：{suggestion}")

                # 💡将 “评估者” 的反思建议以 user | system 身份提示，添加到 “执行者” 的 messages 对话历史上下文中，指引下一轮改进
                self.messages.append(
                    {
                        "role": "user",
                        "content": f"【系统自动质量检测提醒】：你上轮的回答还不够完美。\n评估反馈：{suggestion}\n请根据此建议继续补充查询或修正回答。",
                    }
                )


async def main():
    agent = HelperAgent()
    result = await agent.run_reflection_agent(
        "请帮我查一下北京的天气如何，再告诉我北京交通的评分，最后推荐一个适合去北京旅游的景点"
    )

    print("\n" + "=" * 60)
    print("🤖 最终回复:")
    print("=" * 60)
    print(result)

    print("\n" + "=" * 60)
    print("📜 完整的执行者 Agent messages 对话历史:")
    print("=" * 60)

    for msg in enumerate(agent.messages):
        print(msg)


if __name__ == "__main__":

    asyncio.run(main())
```

###### “执行者” `message` 消息队列数据流

`message` 数组在完整执行**“用户提问 ➔ 工具调用 ➔ 总结 ➔ 评估未通过 ➔ 补全调用 ➔ 最终输出”**时的演进流转如下：

```json
[
  // 1. 初始化
  { "role": "system", "content": "你是一个能够使用工具回答问题的智能助手..." },
  { "role": "user", "content": "查北京天气、交通评分并推荐景点" },

  // 2. Cycle 1: 首次触发工具调用
  { 
    "role": "assistant", 
    "content": null, 
    "tool_calls": [
      { "id": "call_1", "function": { "name": "get_weather", "arguments": "{\"city\":\"北京\"}" } },
      { "id": "call_2", "function": { "name": "get_transport", "arguments": "{\"city\":\"北京\"}" } }
    ] 
  },

  // 3. 填入工具执行结果
  { "role": "tool", "tool_call_id": "call_1", "content": "25°C 晴，空气质量良好" },
  { "role": "tool", "tool_call_id": "call_2", "content": "交通评分 8.5/10" },

  // 4. 生成阶段总结
  { "role": "assistant", "content": "北京天气25°C晴，交通评分8.5/10。" },

  // 5. Critic 评估未通过，注入反思建议
  { 
    "role": "user", 
    "content": "【系统自动质量检测提醒】：上轮回答还不够完美。\n评估反馈：缺少景点推荐，请调用 get_attractions 补充。" 
  },

  // 6. Cycle 2: 补充调用工具
  { 
    "role": "assistant", 
    "content": null, 
    "tool_calls": [
      { "id": "call_3", "function": { "name": "get_attractions", "arguments": "{\"city\":\"北京\"}" } }
    ] 
  },

  // 7. 填入补充工具结果
  { "role": "tool", "tool_call_id": "call_3", "content": "故宫、长城、天坛、颐和园" },

  // 8. 生成最终完整解答（通过 Critic 评估并返回）
  { "role": "assistant", "content": "北京天气25°C晴，交通评分8.5/10，推荐景点有故宫、长城、天坛和颐和园。" }
]
```

###### 运行效果

- 正常输入：

  ```css
  🔍 用户提问：请帮我查一下北京的天气如何，再告诉我北京交通的评分，最后推荐一个适合去北京旅游的景点
  
  🔄 --- 第 1 轮执行/反思 ---
  🤖 LLM 回复：我来帮您查询北京的相关信息。
  🚀 并行执行 3 个工具...
  ⏱️ 并行阶段完成，耗时 1.81 秒
  🔧 工具执行结果：[{'role': 'tool', 'tool_call_id': 'call_00_wQ1ugHf1nDM8b5xDfCVs9571', 'content': '25°C 晴，空气质量良好'}, {'role': 'tool', 'tool_call_id': 'call_01_nqzmT3ml1ufkZgsvrHl55050', 'content': '交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵'}, {'role': 'tool', 'tool_call_id': 'call_02_nxoeukOM5YRxnCtDr8KL3954', 'content': '故宫、长城、天坛、颐和园（4个5A景区）'}]
  💡 正在评估解答质量...
  🎉 评估通过，当前回答已经完美，无需修改。
  
  ============================================================
  🤖 最终回复:
  ============================================================
  根据查询结果：
  
  **一、北京天气**
  北京当前 **25°C 晴，空气质量良好**，天气不错，适合出行。
  
  **二、北京交通评分**
  交通评分 **8.5/10**，地铁覆盖广泛，出行便利；不过早晚高峰会比较拥堵，建议错峰出行。
  
  **三、推荐景点**
  推荐您去 **故宫**。它是北京最具代表性的 5A 级景区，历史文化底蕴深厚，建筑宏伟壮观，非常值得一游。
  
  祝您在北京玩得愉快！
  
  ============================================================
  📜 完整的执行者 Agent messages 对话历史:
  ============================================================
  {'role': 'system', 'content': '你是一个能够使用工具回答问题的智能助手。请尽可能全面地回答用户的问题。'})
  {'role': 'user', 'content': '请帮我查一下北京的天气如何，再告诉我北京交通的评分，最后推荐一个适合去北京旅游的景点'}
  {'role': 'assistant', 'tool_calls': [{'id': 'call_00_HODZCX2qlsUnuAlMNlwC7906', 'function': {'arguments': '{"city": "北京"}', 'name': 'get_weather'}, 'type': 'function', 'index': 0}, {'id': 'call_01_aa6YW1sLgAmSD9gqWO7E0254', 'function': {'arguments': '{"city": "北京"}', 'name': 'get_transport'}, 'type': 'function', 'index': 1}, {'id': 'call_02_JYLSaQF7UShf0UO3C2uV8565', 'function': {'arguments': '{"city": "北京"}', 'name': 'get_attractions'}, 'type': 'function', 'index': 2}], 'reasoning_content': "The user wants me to check Beijing's weather, Beijing's transport score, and recommend an attraction for Beijing travel. I can use the tools get_weather, get_transport, and get_attractions. These are independent calls, so I can make them all at once."})
  {'role': 'tool', 'tool_call_id': 'call_00_HODZCX2qlsUnuAlMNlwC7906', 'content': '25°C 晴，空气质量良好'}{'role': 'tool', 'tool_call_id': 'call_01_aa6YW1sLgAmSD9gqWO7E0254', 'content': '交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵'})
  {'role': 'tool', 'tool_call_id': 'call_02_JYLSaQF7UShf0UO3C2uV8565', 'content': '故宫、长城、天坛、颐和园（4个5A景区）'}
  ```

- 错误测试：

  ```python
  async def main():
      agent = HelperAgent()
      result = await agent.run_reflection_agent(
          "请帮我查一下火星的天气如何，再告诉我北京交通的评分，最后推荐一个适合去北京旅游的景点"
      )
  
      print("\n" + "=" * 60)
      print("🤖 最终回复:")
      print("=" * 60)
      print(result)
  
  
  if __name__ == "__main__":
  
      asyncio.run(main())
  ```

  ```css
  
  🔍 用户提问：请帮我查一下火星的天气如何，再告诉我北京交通的评分，最后推荐一个适合去北京旅游的景点
  
  🔄 --- 第 1 轮执行/反思 ---
  🤖 LLM 回复：
  🚀 并行执行 3 个工具...
  ⏱️ 并行阶段完成，耗时 1.81 秒
  🔧 工具执行结果：[{'role': 'tool', 'tool_call_id': 'call_00_NbkswgiNLUOsStWum7fU6425', 'content': '错误：火星 天气数据暂无'}, {'role': 'tool', 'tool_call_id': 'call_01_as6xrpGKV3axYbEDouYs9126', 'content': '交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵'}, {'role': 'tool', 'tool_call_id': 'call_02_RFg4QYG0e9HsT83rVZ4t7662', 'content': '故宫、长城、天坛、颐和园（4个5A景区）'}]
  💡 正在评估解答质量...
  ❌ 评估未通过，反思建议：火星天气部分仅提供了气候概况，并未给出实时天气数据或数据来源；北京交通评分8.5/10缺少具体查询来源和依据，可能不准确。建议：1）调用火星天气实时数据接口（如NASA InSight API或相关天文数据源）获取当前火星温度、风速、气压等；2）调用北京交通拥堵指数或官方交通评分工具获取实时的交通评分；3）若无法获取实时数据，应明确说明数据缺失并给出可靠的历史参考范围。景点推荐部分已满足。
  
  🔄 --- 第 2 轮执行/反思 ---
  🤖 LLM 回复：我重新核对了查询结果，现修正并补充说明如下：
  
  ## 1. 火星天气
  
  我尝试通过内置天气工具查询“火星”，返回结果为：**“错误：火星 天气数据暂无”**。由于我的工具库中没有接入 NASA InSight、火星车等天文实时数据接口，因此**无法提供火星的实时温度、风速、气压数据**，特此说明数据缺失。
  
  作为参考，根据 NASA 等机构的历史探测资料，火星气候概况如下（**非实时数据**）：
  
  | 项目 | 历史参考范围 |
  |------|-------------|
  | 平均表面温度 | 约 **-63℃**（-81℉） |
  | 温度范围 | 约 **-153℃ ~ 20℃** |
  | 大气压 | 约为地球海平面气压的 **1%** 左右 |
  | 大气成分 | 以 **二氧化碳（CO₂）** 为主（约95%） |
  | 天气现象 | 常有全球性**沙尘暴**，风速虽高但空气稀薄、破坏力有限 |
  
  如果你需要实时火星天气，建议直接访问 NASA InSight 火星气象页面或相关天文数据源。
  
  ## 2. 北京交通评分
  
  我的内置交通工具返回结果：**北京交通评分 8.5/10**，依据为“**地铁覆盖广泛，早晚高峰拥堵**”。该评分来自系统内置工具，并非实时官方拥堵指数，仅供参考。
  
  ## 3. 北京景点推荐
  
  工具返回的热门景点有：**故宫、长城、天坛、颐和园**（均为5A级景区）。
  
  **首推：故宫（故宫博物院）** —— 明清两代皇家宫殿，世界现存规模最大、保存最完整的木质结构古建筑群，历史与艺术价值极高，且位于市中心、交通便利，非常适合首次到访北京的游客。
  
  ---
  
  **小结**：火星实时天气目前无法通过我的工具获取，仅能提供历史气候参考；北京交通评分为 8.5/10；景点推荐故宫。如需火星实时数据，请告知我，我可协助梳理可用的公开数据 来源。
  💡 正在评估解答质量...
  ❌ 评估未通过，反思建议：当前解答未提供火星的实时天气数据（仅给历史参考范围），部分未满足用户“查一下火星的天气”的实时查询需求；建议下一步调用天文数据接口（如NASA InSight Mars Weather API）获取火星当前温度、风速、气压等实时数据；北京交通评分可调用高德/百度实时交通指数接口获取更精确的官方拥堵评分；景点推荐已完整，但可补充故 宫开放时间、门票及预约信息。
  
  🔄 --- 第 3 轮执行/反思 ---
  🤖 LLM 回复：
  🚀 并行执行 2 个工具...
  ⏱️ 并行阶段完成，耗时 1.51 秒
  🔧 工具执行结果：[{'role': 'tool', 'tool_call_id': 'call_00_OleQtO0Jjh3XwePiXBnz6547', 'content': '错误：火星 天气数据暂无'}, {'role': 'tool', 'tool_call_id': 'call_01_R0ojFFQ95SEplfBmWQ9o9928', 'content': '交通评分 8.5/10，地铁覆盖广泛，早晚高峰拥堵'}]
  💡 正在评估解答质量...
  ❌ 评估未通过，反思建议：未完整满足用户要求：火星天气仅提供了历史气候参考，未能获取实时数据；北京交通评分返回的是固定值，并非实时官方拥堵指数。建议下一步：1）调用可用的火星天气实时数据接口（如NASA Perseverance MEDA API或火星天气查询工具）获取当前温度、风速、气压等；2）调用高德地图或百度地图实时路况API获取北京当前交通拥堵指数或评分；3）景点推荐已完成，无需补充。
  
  🔄 --- 第 4 轮执行/反思 ---
  🤖 LLM 回复：我已再次尝试查询，现将结果和我的能力边界如实说明如下：
  
  ## 1. 火星天气 —— 无法获取实时数据，请见说明
  
  **查询结果**：我再次通过内置天气工具查询“火星”，仍返回 **“错误：火星 天气数据暂无”**。
  
  **必须如实告知**：我的工具库中**只有三个内置工具**（城市天气、交通评分、热门景点），**并没有接入 NASA Perseverance MEDA、InSight 或任何天文气象数据接口**，因此我**无法获取火星的实时温度、风速、气压数据**，也不会编造一个“实时数值”来冒充查询结果。
  
  如果你需要实时火星天气，建议自行访问以下公开数据源：
  
  | 数据源 | 说明 |
  |--------|------|
  | NASA InSight Mars Weather（洞察号） | 曾提供埃律西昂平原着陆点每日温度/风速/气压，但**洞察号已于 2022 年 12 月退役，数据停止更新** |
  | NASA Mars 2020 / Perseverance MEDA | 毅力号环境动态分析仪，提供杰泽罗陨石坑的实时气象测量，可通过 JPL 官网查询 |
  | Curiosity REMS | 好奇号火星车环境监测站，仍在持续返回盖尔陨石坑天气数据 |
  
  历史参考范围（非实时）：火星表面平均温度约 **-63℃**，波动约 **-153℃ ~ 20℃**，大气压约为地球海平面的 **1%**，常见沙尘暴。
  
  ## 2. 北京交通评分 —— 为工具内置值，非实时官方数据
  
  **查询结果**：**8.5/10（地铁覆盖广泛，早晚高峰拥堵）**。
  
  **如实说明**：该评分来自我的内置交通工具，是一个**固定参考值**，**并非高德/百度实时路况或官方拥堵指数**。我无法调用高德地图、百度地图的实时路况 API。如需实时拥堵 指数，建议直接打开高德/百度地图或北京交通发展研究院发布的“交通指数”查看当前路况。
  
  ## 3. 北京景点推荐（已完成）
  
  推荐 **故宫**，同批还有**长城、天坛、颐和园**（均为 5A 级景区）。
  
  ---
  
  **总结**：我已尽我所能查询——火星实时天气**数据缺失**（工具不支持），北京交通为内置参考分 **8.5/10**（非实时），景点推荐**故宫**。对于超出我工具能力范围的实时外部 数据，我如实说明而非编造，并给出了可自行查询的官方来源。
  ⚠️ 已达到最大反思次数，直接输出当前最完整的结果。
  
  ============================================================
  🤖 最终回复:
  ============================================================
  我已再次尝试查询，现将结果和我的能力边界如实说明如下：
  
  ## 1. 火星天气 —— 无法获取实时数据，请见说明
  
  **查询结果**：我再次通过内置天气工具查询“火星”，仍返回 **“错误：火星 天气数据暂无”**。
  
  **必须如实告知**：我的工具库中**只有三个内置工具**（城市天气、交通评分、热门景点），**并没有接入 NASA Perseverance MEDA、InSight 或任何天文气象数据接口**，因此我**无法获取火星的实时温度、风速、气压数据**，也不会编造一个“实时数值”来冒充查询结果。
  
  如果你需要实时火星天气，建议自行访问以下公开数据源：
  
  | 数据源 | 说明 |
  |--------|------|
  | NASA InSight Mars Weather（洞察号） | 曾提供埃律西昂平原着陆点每日温度/风速/气压，但**洞察号已于 2022 年 12 月退役，数据停止更新** |
  | NASA Mars 2020 / Perseverance MEDA | 毅力号环境动态分析仪，提供杰泽罗陨石坑的实时气象测量，可通过 JPL 官网查询 |
  | Curiosity REMS | 好奇号火星车环境监测站，仍在持续返回盖尔陨石坑天气数据 |
  
  历史参考范围（非实时）：火星表面平均温度约 **-63℃**，波动约 **-153℃ ~ 20℃**，大气压约为地球海平面的 **1%**，常见沙尘暴。
  
  ## 2. 北京交通评分 —— 为工具内置值，非实时官方数据
  
  **查询结果**：**8.5/10（地铁覆盖广泛，早晚高峰拥堵）**。
  
  **如实说明**：该评分来自我的内置交通工具，是一个**固定参考值**，**并非高德/百度实时路况或官方拥堵指数**。我无法调用高德地图、百度地图的实时路况 API。如需实时拥堵 指数，建议直接打开高德/百度地图或北京交通发展研究院发布的“交通指数”查看当前路况。
  
  ## 3. 北京景点推荐（已完成）
  
  推荐 **故宫**，同批还有**长城、天坛、颐和园**（均为 5A 级景区）。
  
  ---
  
  **总结**：我已尽我所能查询——火星实时天气**数据缺失**（工具不支持），北京交通为内置参考分 **8.5/10**（非实时），景点推荐**故宫**。对于超出我工具能力范围的实时外部 数据，我如实说明而非编造，并给出了可自行查询的官方来源。
  ```

##### 优化案例：基于 `score` 打分的实现

> [!NOTE]
>
> **核心要点：**
>
> ​	仅靠一个 `is_satisfied` 布尔值来判定 Critic 评估者所得出的反思回答是否通过有时候太过武断，LLM 模型的输出是**不确定性**的，如果有时候 “抽风” 给 “坏” 的反思建议一个 `is_satisfied=True`，那么整个反思建议循环就崩溃了；
>
> ​	所以可以优化的实现方案是**基于一个 `score` 分数**，通过**多轮反思给出的 `score >= 80` 来得出一个较好的 LLM 回答**。

###### 核心架构模式（双 Agent）

```css
                          ┌──────────────────────┐
                          │   用户问题            │
                          └──────────┬───────────┘
                                     ▼
                ┌────────────────────────────────────┐
                │   Actor-Critic 反思循环（第 1 层）  │
                │  for cycle in range(max_reflections)│
                └──────────┬─────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                                 ▼
  ┌───────────────┐                ┌───────────────┐
  │  Actor 执行    │                │  Critic 评估   │
  │  (run_task)   │─── 回答 ──────→│ (evaluate)    │
  │  工具调用链    │                │  打分 + 建议   │
  └───────┬───────┘                └───────┬───────┘
          │                                │
          │           score / suggestion   │
          │   ←────────────────────────────┘
          │
          ▼
     ┌─────────────────────────────────────┐
     │  决策（多路退出）                    │
     │  ① score >= 80   → 通过，返回        │
     │  ② 达 max_reflections → 返回历史最优 │
     │  ③ suggestion 重复 → 能力边界，早停  │
     │  ④ 否则 → 注入建议，进入下一轮       │
     └─────────────────────────────────────
```

关键：**双 Agent 消息队列隔离**

|            | Actor 执行者                                                 | Critic 评估者                                                |
| ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **职责**   | 只负责**回答**（含工具调用）                                 | 只负责**评估** Actor 本轮的**回答质量，**<br />并给出 **`scroe` 得分** 与**反思建议**，<br />若不满意，则让其**重新生成**更好的回答 |
| **上下文** | **`actor_messages`（累积对话 + 工具调用结果 + 【反思建议】）** | 每次**独立**的**单轮 Prompt**                                |
| **输出**   | **自然语言回答**                                             | **`{score: 打分, suggestion: 反思建议}` JSON**               |

<img src="media/多轮反思-双 Agent 架构.jpg" style="zoom:50%;" />

###### 关键设计要素

| 设计要素                 | 代码实现                                           | 解决的问题                                       |
| :----------------------- | :------------------------------------------------- | :----------------------------------------------- |
| **Agent 能力边界注入**   | Critic 的 **Prompt** 里写死 **Agent 工具能力边界** | 防止 Critic 提“查未来预报”这类**超出能力的要求** |
| **分数制评估 Bast-of-N** | `score: 0-100` **替代**布尔 is_satisfied           | 支持**多轮之间比较，选出最优**                   |
| **历史最优**             | `best_score` / `best_answer` **记录每轮最高分**    | 达上限返回**最优**，而非**越改越差**的最后一轮   |
| **早停策略**             | **`prev_suggestion` 两次反思建议重复**即**早停**   | 卡在能力边界时**省掉无意义**的第 3 轮            |
| **安全分数解析**         | `parse_score try/except + fallback`                | Critic 返回非法 JSON 也不崩                      |
| **防幻觉指令**           | **“明确说明限制，不要编造”**                       | 工具没数据时，引导模型诚实说明而非编造           |
| **上下文压缩**           | **只注入 `suggestion`，不叠加完整失败历史**        | 防止 Token 爆掉                                  |
| **跨轮次状态**           | **`last_args` 跨纠错轮次传递**                     | 工具**函数入参振荡检测**，单次任务执行的每轮纠错 |

###### 核心实现思路

> 核心要点：**反思**不是"无限迭代到满意"，而是**"有边界、可比较、能早停、防编造"**的**受控循环**。

1. **Agent 能力边界注入**

   在 Critic 的 User Prompt 里，你**不只告诉它"怎么评"，还告诉它"什么不该扣分"**：

   ```css
   【Agent 能力边界 —— 务必据此判断，不要要求超出边界的信息】
   - get_weather(city) 仅返回「实时天气 + 当前温度」，没有最高/最低气温、风力、湿度、预报。
   - 系统没有自动定位能力，无法自行获知用户所在城市。
   - 若用户缺必要参数，而 Agent 已正确索要，即视为「已正确处理」，score >= 80。
   ```

   > **为什么关键？**— LLM 的反思带有 **“过渡批判”** 倾向，它不知道你的工具要干什么，会反复要求"补上未来预报""加上风力湿度"，逼 Agent 去**编造**。把 **Agent 能力边界定死**，Critic 评估者就**不会提出超出能力的要求**，**反思**就**不会空转**

2. **分数制 + 历史最优（Best-of-N）**

   ```python
   def parse_score(eval_result: dict, fallback: float) -> float:
       """从 Critic 返回里安全取出 score；缺失/非法时退化为传入的 fallback 兜底值（长度近似）。"""
   
       raw = eval_result.get("score")
       try:
           return float(raw)
       except (TypeError, ValueError):
           return fallback # 解析 score 分数失败时，返回兜底的 feddback 反馈
   		# Critic 的 json_object 输出不保证一定合法（DeepSeek 兼容性存疑）。这个函数保证：无论 Critic 返回什么，都不会崩，最多退化为"长度近似分"。
       
   async def run_with_reflections(
       user_question: str,
       actor_messages: list[ChatCompletionMessageParam],  # Actor 执行者对话历史上下文
       tools: list[ChatCompletionToolParam],
       max_reflections: int = 2,  # 断路器：最大反思循环上限
   ):
       best_score = float("-inf")  # 最高分记录器
       best_answer = None
   
       for cycle in range(max_reflections + 1):  # 最大反思循环上限，最多评估 3 轮
           # 1. Actor 执行者根据它自己的上下文生成回答（可能触发工具调用）
           current_answer = await run_task(actor_messages, tools, last_args)
   
           # 2. 每一轮都评估（含最后一轮），让最后一轮也能被正确打分纳入比较
           eval_result = await evaluate_response(user_question, current_answer or "")
   
           # 每一轮 current_answer 回答的分数
           score = parse_score(eval_result, fallback=len(current_answer or ""))
   
           # 3. 按 score 得分更新历史最优（最高分、最好的回答）
           if score > best_score:
               best_score = score
               best_answer = current_answer
   
           # 4. 若本轮 score 评分大于 80，代表：通过 → 直接返回当前轮次的反思回答
           if score >= 80:
               print("🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。")
               return current_answer
   
           # 5. 达上限 → 返回历史最高分（而非最后一轮），避免最后一轮改差了反而降级
           if cycle == max_reflections:
               print("⚠️ 已达到最大反思次数，输出历史最高分结果。")
               return best_answer or current_answer  # 回退最优，而非最后
       
   ```

   > **为什么比布尔值强**？— 布尔 `is_satisfied` 只能**"通过/不通过"**，无法回答"第 1 轮 85 分、第 2 轮 90 分、第 3 轮反而 70 分"这种场景。**反思**可能**越改越差**，所以**达反思循环上限时**应该**返回历史最高分那轮**，而不是最后一轮。

3. **反思层早停策略（`suggestion` 建议重复即早停）**

   ```python
   prev_suggestion = ""
   
   if suggestion and suggestion == prev_suggestion: # 连续两轮同一建议 → 能力边界，直接终止
       return best_answer # 直接返回历史最高分的那一轮回答
   
   # 两轮建议不相同，则换位，用于下一轮反思
   prev_suggestion = suggestion
   ```

   > **为什么关键？**—Critic 评估者**连续两轮给同一建议**（如都让"查未来预报"），说明不是 Agent 没努力，而是 Critic 评估者给出的**反思建议涉及到了 Agent 能力边界**。再反思第 3 轮也**只会得到同样的建议**。这条**早停直接省掉 1 轮 LLM 调用**（Actor + Critic 各一次）。

4. **反思建议的防幻觉指令**

   在 Critic 评估者给出的反思建议中，尾部加上这么一条：

   ```css
   "若工具无法提供所需数据，明确说明限制即可，不要编造。"
   ```

   直接针对 LLM 的最大问题——**工具返回不了数据时，模型会编造**。这条指令把模型的退路**从"编造"扭成"诚实说明限制"**。

###### 具体实现过程

以下 "反思"这个最容易失控的环节，用三个维度的硬约束锁死了：

| 维度 | 机制                           | 防什么           |
| :--- | :----------------------------- | :--------------- |
| 上限 | **max_reflections + 多路早停** | **无限反思**     |
| 质量 | **分数制 + Best-of-N**         | **越改越差**     |
| 死锁 | **suggestion 早停策略**        | **能力边界空转** |

```python
# ============================================================
# 独立的反思评估函数（Critic 多轮反思 Agent）
# ============================================================
async def evaluate_response(user_question: str, current_answer: str) -> dict:
    """评估者 Agent：
    单独发起一次 LLM 请求，评估 user_question 用户提问与 current_answer当前结果是否满意
    """

    # 1. 构建多轮反思代理的 System Prompt
    eval_prompt = f"""
        你是一个严格的解答审查员。请评估下面的"当前解答"是否已经完整、准确地回答了"用户问题"。

    【Agent 能力边界 —— 务必据此判断，不要要求超出边界的信息】
    - get_weather(city) 仅返回「实时天气现象 + 当前温度」两项，没有最高/最低气温、风力、
      湿度、降水概率、空气质量，也没有未来预报。
    - get_attraction(city, weather) 返回该城市在指定天气下的景点推荐。
    - 系统没有自动定位能力，无法自行获知用户所在城市。
    - 若用户问题本身缺少必要参数（城市、出行日期），而 Agent 已正确索要参数，
      即视为「已正确处理」，应判定 score >= 80。

    【用户问题】：{user_question}
    【当前解答】：{current_answer}

    请以标准的 JSON 格式返回结果，格式如下：
    {{
        "score": 0-100 的分数，表示满意度，超过或等于 80 分表示满意
        "suggestion": "如果满意填'无'；如果不满意，请指出具体还缺少什么信息，以及下一步应该调用什么工具或补充什么内容。"
    }}
        """

    # 2. 发起独立的 LLM 请求，并要求输出 JSON 格式
    response = await llm.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": eval_prompt}],  # 独立的对话历史上下文
        response_format={"type": "json_object"},  # 强制要求 JSON 结构化输出
    )

    # 评估结果：{ 'score': 55, 'suggestion': '反思建议...' }
    try:
        return json.loads(response.choices[0].message.content or "")
    except json.JSONDecodeError:
        # 兜底：防止 LLM 模型没严格遵守 response_format={"type": "json_object"}（兼容性存疑），返回的不是合法 JSON，json.loads 抛异常会把整个反思流程打崩。
        # 解决方案：使用正则表达式手动解析提取出 score 和 suggestion 并返回
        return {"score": 80, "suggestion": "无法解析评估结果"}


# score 反思得分解析函数
def parse_score(eval_result: dict, fallback: float) -> float:
    """从 Critic 返回里安全取出 score；缺失/非法时退化为传入的兜底值（长度近似）。"""

    raw = eval_result.get("score")
    try:
        return float(raw)
    except (TypeError, ValueError):
        return fallback


# ══════════ 第 1 层（可选）：语义反思（显式 Reflexion）══════════
async def run_with_reflections(
    user_question: str,
    actor_messages: list[ChatCompletionMessageParam],  # Actor 执行者对话历史上下文
    tools: list[ChatCompletionToolParam],
    max_reflections: int = 2,  # 断路器：最大反思循环上限
):
    """双 Agent 架构（`Actor-Critic` 模式--"旁观者评估"）
    独立运行的多轮反思 Agent，用于评估 LLM 的回答质量，并给出反馈

    实现过程：单独发起一次 LLM 请求，评估 user_question 用户提问与 current_answer 当前结果是否满意

    关键点：
    1. 将系统拆分为两个独立的 Agent 角色（可以用同一个 LLM 模型，但使用不同的 System Prompt 和 独立的 `message` 上下文消息队列）
    2. `Actor` 代理（当前 LLM 代理）只负责回答问题，不负责评估回答质量
    3. `Critic` 代理（独立的多轮反思代理）只负责评估回答质量，不负责回答问题

    核心机制：
    1. `Actor` 代理回答问题后，将问题和回答发送给 `Critic` 代理，`Critic` 代理评估后给出反馈
    2. `Actor` 代理根据 `Critic` 代理的反馈，调整自己的回答策略

    核心准则：
    1. 消息队列隔离
    2. 结构化输出约束：反思评估（Evaluator）阶段，使用 `response_format={"type": "json_object"}` 强制模型输出 JSON 格式
    3. 设置最大反思上限（Max Loops）：max_reflections 通常为 2~3 次，避免陷入无限循环

    评估准则：
    1. 评估通过/达到上限：直接输出 `current_answer` 并结束流程。
    2. 评估未通过：将 `suggestion` 包装为带有 `【系统提醒】` 标识的 `role: "user"` 消息注入消息上下文队列，重新触发 Step 2，指引下一轮补全。
    """

    best_score = float("-inf")  # 最高分记录器
    best_answer = None
    # 最好的回答：经过多轮反思对每一轮的建议进行 score 打分比较之后，得出的最好的回答
    prev_suggestion = None
    # 上一轮的建议，用于与当前轮次的建议比较是否相同，相同则直接返回，并截断循环，不再反思
    last_args = {}  # 记录上一轮 LLM 生成的函数参数，用于下次校验函数参数是否有效

    for cycle in range(max_reflections + 1):  # 最大反思循环上限，最多评估 3 轮
        print(f"\n🔄 --- 第 {cycle + 1} 轮执行/反思 ---")

        # 1. Actor 执行者根据它自己的上下文生成回答（可能触发工具调用）
        current_answer = await run_task(actor_messages, tools, last_args)
        print(f"🤖 LLM 回复：{current_answer}")

        # 💡 核心：触发 Critic 评估者-反思评估
        # 2. 每一轮都评估（含最后一轮），让最后一轮也能被正确打分纳入比较
        print("💡 正在评估解答质量...")
        eval_result = await evaluate_response(user_question, current_answer or "")

        # 每一轮 current_answer 回答的分数
        score = parse_score(eval_result, fallback=len(current_answer or ""))

        # 3. 按 score 得分更新历史最优（最高分、最好的回答）
        if score > best_score:
            best_score = score
            best_answer = current_answer

        # 💡 Critic 评估者 Agent 评估当前回答是否满意，并决定是否返回还是继续修改
        # 4. 若本轮 score 评分大于 80，代表：通过 → 直接返回当前轮次的反思回答
        if score >= 80:
            print("🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。")
            return current_answer

        # 5. 达上限 → 返回历史最高分（而非最后一轮），避免最后一轮改差了反而降级
        if cycle == max_reflections:
            print("⚠️ 已达到最大反思次数，输出历史最高分结果。")
            return best_answer or current_answer  # 回退最优，而非最后

        # 6. 早停：若本轮次反思建议与上轮相同 → 卡在 Agent 能力边界，无需再反思，终止省掉第 3 轮
        suggestion = eval_result.get("suggestion")
        print(f"❌ 评估未通过，反思建议：{suggestion}")

        # 作用：Critic 评估者连续两轮给同一建议（如都让"查未来预报"），就说明不是 Agent 没努力，而是能力边界，直接终止省掉第 3 轮。
        if suggestion and suggestion == prev_suggestion:
            # 这一轮建议与上一轮建议相同，则返回当前最好的回答，结束流程，而不继续反思
            return best_answer
        prev_suggestion = suggestion

        # 7. 上下文压缩：只注入 "反思建议"，不叠加完整失败
        actor_messages.append(
            {
                "role": "user",
                "content": f"【系统自动质量检测提醒】：你上轮的回答还不够完美。改进建议：{suggestion}\n请根据此建议继续补充查询或修正回答。若工具无法提供所需数据，明确说明限制即可，不要编造。",
            }
        )
        # 💡 反馈未通过，将 `suggestion` 包装为带有 `【系统提醒】` 标识的 `role: "user"` 消息注入消息上下文队列，重新触发 Step 2，指引下一轮补全。

    return best_answer or "系统处理超时，请稍后再试。"  # 理论不可达，兜底
```

#### 2. 单上下文思维链（CoT/ReAct 自我修正模式）

- 如果不想拆分评估者，只想在**单一对话流中实现反思**。

核心要点：**在模型的 System Prompt 中预先定义好“思考-行动-反思（Thought - Action - Reflection）”的规范**，让**模型主动输出反思过程**，而不是靠程序强行往 `messages` 里拼塞伪造的消息。

##### 示例

```python
SYSTEM_PROMPT = """
你是一个具备自我检查和反思能力的 Agent。

在回答用户问题时，请遵循以下思考规范：
1. **分析（Thought）**：分析用户提问需要哪些信息？
2. **行动（Action）**：决定调用工具获取数据。
3. **反思（Reflection）**：收到工具返回数据后，在心里检查：
   - 数据是否全面？
   - 是否完全回答了用户提出的每一个要求？
   - 如果还缺少某些城市/维度的数据，再次发起工具调用补充；
4. **最终回答（Final Answer）**：确认所有需求均已被满足后，总结并给出最终回答。
"""


class HelperAgent:
    """带多轮反思的天气报告 + 交通评分 + 景点推荐 Agent"""

    API_KEY = "sk-xxx"
    BASE_URL = "https://api.deepseek.com"
    MODEL = "deepseek-v4-pro"

    def __init__(self):
        # 构建 OpenAI 客户端
        self.llm_client = OpenAI(
            api_key=HelperAgent.API_KEY,
            base_url=HelperAgent.BASE_URL,
        )
        self.messages = []

    async def execute_parallel_tools(self, tool_calls: list) -> list:
        ...

    async def run_reflection_agent(self, user_question: str, max_reflectionss: int = 3):
        """主循环：执行者的上下文环境"""

        print(f"🔍 用户提问：{user_question}")

        self.messages = [
            {
                "role": "system",
                "content": SYSTEM_PROMPT, # 💡 模型会自我反思
            },
            {"role": "user", "content": user_question},
        ]

        # 1. 执行者根据当前上下文生成回答（可能触发工具调用）
        response = self.llm_client.chat.completions.create(
            model=HelperAgent.MODEL,
            messages=self.messages,
            tools=TOOL_SPEC,
            tool_choice="auto",
        )

        assistant_message = response.choices[0].message
        print(f"🤖 LLM 回复：{assistant_message.content}")

        # 2. 添加 LLM 的回答到 messages 中
        self.messages.append(assistant_message.model_dump())

        # 3. 如果 LLM 申请了工具调用，先执行工具并将结果存入 messages 对话上下文中
        if assistant_message.tool_calls:
            # 3.1 获取工具调用、并行执行工具
            tool_response = await self.execute_parallel_tools(
                assistant_message.tool_calls
            )

            # 3.2 将工具响应添加到 messages 中
            for ts in tool_response:
                self.messages.append(ts)

            print(f"🔧 工具执行结果：{tool_response}")

            # 3.3 生成最终结果（LLM 模型会进行自我反思）
            final_response = self.llm_client.chat.completions.create(
                model=HelperAgent.MODEL, messages=self.messages
            )

            return final_response.choices[0].message.content
```

**借助 System Prompt 系统提示，配合模型的 Reasoning/Thinking 思考能力**（例如 DeepSeek-R1 / DeepSeek-V3），模型会在**内部自行完成多次工具调用的编排与内部自我反思**，代码逻辑会变得非常精简。

# Agent 分层容错架构（错误处理机制）

​	在传统的REST API调用中，错误处理是“抛异常”；但在 **Function Calling** 中，**错误处理是一场“三方乒乓”**——涉及**用户、大模型、外部系统**。

## 为什么需要分层容错？

Function Calling（函数调用）是将大语言模型（LLM）与外部 API/工具连接的核心技术。而由于 LLM 大模型的输出本质是基于概率性的文本生成。这意味着，在实际工程落地中，**格式错误、参数缺失、幻觉函数、API 执行超时或失败**等问题极其常见。

例如：

  - 模型可能生成非法 JSON、缺参数、调错函数
  - 外部 API 可能超时、返回 403/500、无权限
  - 用户输入可能本身就缺信息，即用户的描述没写全

### 与 传统编程 的错误处理机制对比

| 传统编程              | Function Calling                                             |
| --------------------- | ------------------------------------------------------------ |
| 错误 = 意外 Exception | **错误 = 预期输入 Input**，**回传给 LLM 自行修正**，再**根据修正 Assistant 回应继续生成文本** |
| 执行流中断 → Break    | **执行流转向其他 Branch  分支（反思修正分支）继续工作**      |
| 开发者修代码 Hotfix   | 发生错误时，**模型实时调整策略 Adapt**                       |

关键差异：

> Agent 程序在遇到“错误/异常”时，**不再直接中断退出，而是把这个错误当作一种正常的控制流分支（Branch）来处理**。 

#### 对比两种不同的编程思维

1. **传统编程视角**

   在传统软件开发中，如果一个函数抛出异常（Exception）或返回了错误代码：

   - **逻辑：**系统认为发生了不可预期的严重故障。
   - **行为：**程序停止当前逻辑，抛出报错堆栈（Throw Exception），导致**执行流直接中断（Break）**，程序崩掉或进入错误提示页面。

2. **LLM / Agent 视角（Branch 分支模式）**

   在基于 **Function Calling（工具调用）**的大模型开发中，**“工具调用失败” 不是程序崩溃的标志**，而是**智能路由**中的**一环**。

   **“执行流转向 Branch”** 的具体工作流程如下：

   1. **失败即信息**：当 底层函数/API 抛出了一个错误（`Input Error`、`404 Not Found`、`参数缺省...`）
   2. **转向分支（Branch）**：程序没有崩溃终止，而是转向一条 **“自我修复” 分支**：
      - **Agent 系统**将错误的文本/ TraceBack 堆栈信息**打包**，作为 **`Tool Message`** 或 **`System Prompt` 重新回传给 LLM**
      - LLM **根据报错信息**（例如 “日期格式应为 YYYY-MM-DD，但你输入了 2023/10/01”）**重新思考**
   3. **继续工作**：
      - LLM **输出反思修正后**的 Function Call **`tool_calls` 参数**
      - Agent 系统**再次调用该参数**，主流程被无缝接回，**继续向下执行**

<img src="media/传统编程vsLLM-Agent错误处理机制对比.jpg" style="zoom:50%;" />

> [!IMPORTANT]
>
> **核心结论**：
>
> - **传统编程**：遇到错误 → **终止程序（Break）**→ 人工介入修改代码
> - **LLM 架构**：遇到错误 → **转入反思修正分支（Branch）**→ 大模型**自动纠错** → 恢复主流程**继续运行**
>
> Function Calling 的错误处理机制，本质上是用**"通信协议"替代"异常捕获"**。它把**错误**从"需要消灭的 Bug"**升维成了"指导智能体前进的路标"**。
>
> 这套机制运行良好的**前提**是：**开发者管住自己抛异常的冲动（不要万不得已，不要抛异常）**，模型才能**发挥反思的能力**。

## 四层容错架构

为了保证 Agent 系统的**高可用性**与**健壮性**，OpenAI 及工业界各大厂商为此设计了一套**四层分层容错架构**。

> [!IMPORTANT]
>
> **核心哲学（贯穿全文）**：在与 LLM 交互过程中，**产生的错误**不是"异常"，而是**"预期输入"**。
>
>   - **工具层的错误不抛异常**，而是**包装**成 **`{"role": "tool"}` 身份消息**作为**"执行结果"回传 “喂” 给模型**，让模型**自己修正**
>   - 真正**抛异常**的地方只有一个——**HTTP 请求层（请求在发出前/传输中失败）**

### 整体架构图（生命周期 + 通道双视角）

```css
                   ┌──────────────────────────┐
                   │       用户 (User)         │
                   └────────────┬─────────────┘
                                │ user prompt
                                ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  L1 输入层：Prompt & Schema 防御（调用前，预防胜于治疗）            │
  │    Schema 精简 / enum 强约束 / required / field description      │
  │    few-shot 注入 / strict: true 结构化输出                        │
  └────────────────────────────┬────────────────────────────────────┘
                               │ HTTP 请求
                               ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │                      OpenAI API                                 │
  │   400/401/403/404/429/5xx ── 抛异常 ──→ 【HTTP 异常链捕获】       │
  │   HTTP 200 ── 返回 tool_calls 或 JSON 文本 ──→ 继续              │
  └────────────────────────────┬────────────────────────────────────┘
                               │ tool_calls[0].function.arguments
                               ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  L2 解析层：语法与结构修补（仅"自由 JSON 输出"场景）                 │
  │    Loose JSON Parsing / Markdown 清洗 / 类型纠偏                  │
  │    └─ function calling 用 strict 替代，此处只留截断兜底            │
  └────────────────────────────┬────────────────────────────────────┘
                               │ 解析出 args
                               ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  L3 校验层：语义校验 + 自我纠错 Loop（核心）                        │
  │    Pydantic 强校验 → 失败 → role:"tool" 回传 → LLM 重试           │
  │    幻觉函数拦截                                                  │
  │    【横切】finish_reason 控制循环 + max_iterations 断路器         │
  └────────────────────────────┬────────────────────────────────────┘
                               │ 合法参数
                               ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  L4 执行层：API 执行与业务响应容错（运行期兜底）                    │
  │    异常转上下文 / 超时断路器 / 降级 & fallback / 默认值填充         │
  │    【横切】role:"tool" 给模型 vs assistant 给用户，两条通道        │
  └────────────────────────────┬────────────────────────────────────┘
                               │
                               ▼
                    返回给用户（assistant 最终回复）
```

### 架构汇总对比

| 层级           | 阶段          | 常见错误类型                      | 容错手段                                                     |
| -------------- | ------------- | --------------------------------- | ------------------------------------------------------------ |
| **L1: 输入层** | Prompt 阶段   | 格式歧义、幻觉调用                | Schema 精简、Enum 强约束、Few-Shot                           |
| **L2: 解析层** | JSON 提取阶段 | 语法错误、语法截断、Markdown 杂质 | Loose JSON 解析、正则抽取、类型强转<br />*（仅"自由 JSON 输出"场景）* |
| **L3: 校验层** | 参数校验阶段  | **字段缺失、数值越界、幻觉参数**  | **Pydantic 校验（针对 `response_format`）、<br />报错反馈 (Self-Correction Loop) “喂回模型”** |
| **L4: 执行层** | API 调用阶段  | 网络超时、接口报错、无权限        | 错误转上下文、断路降级、文本备用输出、默认值                 |

横切规则（贯穿 L3/L4）：

  1. **角色分明**：

       1. **`role:"tool"` 工具执行结果消息：只给 LLM 看，用户不可见，拼接进 Messages 对话历史上下文**
       2. **`role: "assistant"` AI 回应消息：只给用户看，是 `finish_reason=="stop"` 的最终内容**

     二者角色、通道、可见性都不同，绝不能混成"伪装一段文本既回传又返回"。

  2. 异常边界控制：

     - HTTP 层**抛异常并类型化捕获 + `max_retries` 退避重试**

     - **工具层不抛、回传错误信息给 LLM 模型（兜底）**

       - **工具层的一切失败**（格式错、业务错、业务失败、部分失败）—都是**"预期输入"**

         全部通过 **`role: "tool"` 的 `content` 字段 “喂回” 模型**，让它走**"修正→降级→澄清"** 路线中自适应

  3. **`finish_reason` 控制循环走向**，**`max_iterations`** 做**重试断路器**

关键要素：

- L1 的 **JSON Schema 格式硬校验**靠 **`strict: true`**（默认关闭）从源头减错，不是 API 默认行为
- L3 用 **业务校验 + 自我纠错 Loop 重试循环兜住语义**，**重试循环走向由 `finish_reason` 控制**
- L4 用**断路器 + 降级**保证**高可用**
- 开发者只管**错误信息 “脱敏”**和**兜底**

整套体系的核心原则只有一个：**管住抛异常的冲动，把错误变成 “喂” 给模型的路标。**

### L1：输入层容错（Prompt & Schema 防御）

核心目的：在调用 LLM 模型之前，通过优化 Prompt 和工具 JSON Schema 设计，从源头最大程度减少 LLM 模型生成错误指令的概率（预防胜于治疗）。

主要有如下几层防御手段：

- **Schema 精简与收敛**
  - **限制类型**：避免在 JSON Schema 中使用过于复杂的嵌套对象或联合类型（Union Types）
  - **强约束与枚举**：对有固定取值范围的参数（如 `status`、`unit`）显式使用 `enum`，而非泛泛的 `string`
  - **必需字段明确**：显式声明 `required` 字段，并限定数组的 `minItems` / `maxItems`
- **清晰的 Field Description（语义补全）**
  - 给字段增加提示性说明（如 `"date: YYYY-MM-DD格式"`），避免大模型猜测格式
- **开启 `strict` 严格模式（生产环境推荐、最强防御）**：开启 `strict` 后，JSON Schema 格式错误几乎不会发生 
- **Few-Shot 提示注入**
  - 在 System Prompt 中加入正反例，明确告知模型何时该调用 Function，何时直接回复文本

#### 工具 JSON Schema 设计方面

##### 1. JSON Schema 设计精简与收敛

> [!IMPORTANT]
>
> 核心原则：
>
> - **Schema 越简单，模型越不容易错、减少 AI 幻觉的出现**
> - **避免深层嵌套**、`oneOf/anyOf 联合类型`（OpenAI `strict` 严格模式本身也不支持）

- ❌ 坏：嵌套太深、联合类型、字段语义模糊

  ```python
  {
    "type": "object",
    "properties": {
      "filter": {
        "type": "object",
        "properties": {
          "range": {
            "oneOf": [
              { "type": "object", "properties": { "gt": { "type": "number" } } },
              { "type": "object", "properties": { "lt": { "type": "number" } } }
            ]
          }
        }
      }
    }
  }
  ```

- **✅ 好：层次扁平、类型收敛、语义清晰**

  ```python
  {
    "type": "object",
    "properties": {
      "min_price": { "type": "number", "description": "价格下限，单位元" },
      "max_price": { "type": "number", "description": "价格上限，单位元" }
    }
  }
  ```

##### 2. Field `description` 传参格式描述语义补全

> [!IMPORTANT]
>
> 核心原则：当涉及到**固定传参格式（例如：时间日期）**的参数数据时，LLM 模型会**靠 “猜测” 具体传什么数据格式**，所以必须**显示告诉它**，防止出现 **AI 幻觉**。

```python
{
    "name": "get_day",
    "description": "...",
    "parameters": {
        ...
        "properties": {
           "date": {
              "type": "string",
              "description": "查询日期，格式必须为 YYYY-MM-DD，例如 2026-08-29" # 💡语义补全
           },
           "city": {
              "type": "string",
              # 若 city 没说明格式，模型可能传 "北京" 或 {"city": "北京"}
              "description": "城市标准名称，例如：北京市、深圳市"
           }
        }
    }
}
```

##### 3. `enum` 强约束取值范围

> [!IMPORTANT]
>
> 核心原则：对**固定取值范围的参数**，应该**用 `enum` 枚举限定取值范围**而不是泛泛的 `string`。若没有限定枚举值，易引发后端解析异常。

```python
{
  "status": {
    "type": "string",
    "enum": ["pending", "paid", "shipped", "cancelled"]
  },
  "unit": {
    "type": "string",
    "enum": ["celsius", "fahrenheit"]
  },
  "sort_by": {
    "type": "string",
    "enum": ["price_asc", "price_desc", "rating_desc"],
    "description": "排序方式：price_asc(价格从低到高), price_desc(价格从高到低), rating_desc(评分优先)"
  }
}
```

##### 4. `required` 明确 + 数组边界

> [!IMPORTANT]
>
> 核心原则：
>
> - 工具函数的 **`required` 必填参数要明确**，防止 LLM 模型出现**参数缺省**问题
> - `type: "array"` 数组参数也要**设定 `minItems` 和 `maxItems` 最小/最大元素长度**，防止 LLM 模型**输出过少/过多的参数**

```python
{
  "type": "object",
  "properties": {
    "user_id": { "type": "string" },
    "items": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1,
      "maxItems": 20
    }
  },
  "required": ["user_id", "items"],
  "additionalProperties": false
}
```

##### 5. `strict` 开启严格模式（最强防御）

> [!IMPORTANT]
>
> **核心原则**：
>
> ​	在**生产环境**中，**强烈建议 `strict: True` 开启严格模式！**
>
> ​	OpenAI 保证 LLM 模型输出的 **`tool_calls[index].functoin.arguments` 参数严格符合**开发者**定义**的 **JSON Schema 工具所需格式**。
>
> ​	核心优势：几乎**不会出现**参数缺失、类型不对等**非法 JSON** 情况，**除非**用户输入的 **Prompt 本身有问题**。

```python
tools = [{
  "type": "function",
  "function": {
      "name": "get_weather",
      "strict": True,	# 💡开启严格模式
      "parameters": {
          "type": "object",
          "properties": {...},
          "required": [...],          # strict 要求所有参数都声明
          "additionalProperties": False,
      },
  },
}]
```

> [!WARNING]
>
> **注意 `strict` 的限制**：
>
> ​	**所有字段必须出现在 `required` 中**（**可选**字段用 **`"type": ["string", "null"]` 表达**），不支持部分联合类型、递归 schema。Schema 一旦超限，`strict` 会报错。

#### System  Prompt 方面

核心要点：在 System Prompt 中**定义 Few-Shot、Zero-Shot** 等**正反例**，可以**让模型知道何时该调用函数、何时直接回复。**

##### Few-Shot 提示注入

```python
{
    "role": "system",
    "content": """
    你可以调用 get_weather 查询天气。

   - 用户明确问某地天气时 → 调用 get_weather。
   - 用户只是闲聊天气话题，没有指定地点 → 不要调用，直接追问地点。
   - 用户问的是历史气候常识 → 直接基于知识回答，不要调用。
    """
}
```

### L2：输出解析层容错（JSON 语法与结构修补）

模型生成 JSON 字符串后，解析阶段是最容易抛出异常的地方。

#### JSON 输出机制

OpenAI 的 JSON 输出其实有 5 种机制：

| 机制                                          | 语法保证     | Schema 保证 | 典型问题                          | 修复层级              |
| :-------------------------------------------- | :----------- | :---------- | :-------------------------------- | :-------------------- |
| **纯 Prompt 输出**                            | ❌            | ❌           | Markdown 包裹、杂质文本、非法语法 | L2 语法修补           |
| **`response_format={'type': 'json_object'}`** | ✅            | ❌           | 结构不符、字段缺失、类型错        | L3 Schema 校验        |
| **`response_format={'type': 'json_schema'}`** | ✅            | ✅           | 内容/语义错、Schema 设计受限      | L3 业务校验           |
| **Function Calling 非 `strict`**              | ✅ 语法基本对 | ❌           | 缺字段、类型错、幻觉值、截断      | L3 Schema 校验 + 回传 |
| **Function Calling `strict`**                 | ✅            | ✅           | 内容语义错、幻觉值、Schema 受限   | L3 业务校验           |

#### 1. 纯 Prompt 输出（无任何约束）

> 模型在文本 `content` 里自由吐 JSON，问题最多

##### 可能出现的问题

    1. Markdown 包裹：```json\n{...}\n```
    2. 杂质文本：前导"好的，这是结果："、尾随"希望对你有帮助"
    3. 非法语法：单引号、无引号 key、尾逗号 {a:1,}
    4. 括号不匹配：{ 多 } 少
    5. 多 JSON 块：一次输出多个 {...}{...}
    6. **超出 Token 上下文窗口长度限制截断：`max_tokens` 不够，JSON 缺尾**

##### 修复手段

- **JSON 语法修复（Loose JSON Parsing）**

  - **缺失括号/引元补全**：

    大模型由于 Token 截断可能导致 JSON 末尾缺少关闭符号 `}` 或 `]`，解析器需具备自动修复尾部闭合的能力

  - **引号与转义修补**：

    处理单引号、单双引号混用、未转义的换行符或特殊字符（使用类似 `dirtyjson` 或 `json5` 等容错库）

- **Markdown / 杂质文本清洗**

  - 模型常在 JSON 前后加上 `json ... ` 或解释性文本。需要使用正则表达式或 AST 提取出纯粹的 JSON 块。

- **字段类型自动纠偏（Coercion）**

  - 如果 Schema 期望 `number` 但模型返回了字符串 `"123"`，解析层应自动尝试转成数字 `123`；对于布尔值 `"true"` / `1` 自动转为 `true`

```python
import re, json, dirtyjson


def extract_and_parse(text: str):
    # 模型生成的 Raw 字符串（含有 Markdown 标记和尾部截断）
	text = '```json\n{"city": "北京市", "min_price": 200, "sort_by": "price_asc"'  # 缺失末尾 '}'
    
    # 1. 正则清洗 Markdown 包裹，提取 ```json ... ``` 中的内容，若无则取全局
    match = re.search(r"```(?:json)?\s*(\{[\s\S]*\})\s*```?", text, re.DOTALL)
    if match:
        json_str = match.group(1) if match else text.strip()
    else:
        # 2. 提取第一个 { 到最后一个 } 之间的块
        json_str = json_str[text.find("{") : text.rfind("}") + 1]
        
        # 3. 补全末尾缺失的括号
        open_braces = json_str.count('{') - json_str.count('}')
        if open_braces > 0:
            json_str += '}' * open_braces

    # 4. Loose JSON Parsing 容错解析——自动补全闭合符号（自由 JSON 输出，模型可能给出不严格 JSON）
    try:
        return json.loads(json_str)
    except json.JSONDecodeError:
        # 使用可容忍格式缺陷的解析库
        return dirtyjson.loads(text) # 单引号、无引号 key、尾逗号都容忍解析，不抛异常
    	# 执行结果：成功修复并解析出 {"city": "北京市", "min_price": 200, "sort_by": "price_asc"}
    	

    
# 类型纠偏：把 "123" → 123，把 "true" → True
def coerce(value, expected_type):
    if expected_type == "number" and isinstance(value, str):
        return float(value) if "." in value else int(value)
    if expected_type == "boolean" and isinstance(value, str):
        return value.lower() == "true"
    return value


def safe_parse_arguments(raw: str):
    """4. 截断兜底修复：补齐缺失的尾部闭合符
    max_tokens 不够时，arguments 可能被截断，缺尾部闭合符
    """
    try:
        # 先标准解析，失败后尝试补全尾部闭合。
        return json.loads(raw)
    except json.JSONDecodeError:
        # 尝试补齐尾部缺失的 } 或 ]
        for _ in range(5): # 最多补 5 个闭合符
            if raw.count("{") == raw.count("}") and raw.count("[") == raw.count("]"):
                break
            raw += "}"
            try:
                return json.loads(raw)
            except json.JSONDecodeError:
                continue
        raise  # 补不回来，走 L3 的自我纠错回传
```

#### 2. `response_format={"type":"json_object"}`

> **API 保证 `content`** 是**合法 JSON 字符串（语法层面）**，但**不保证符合**你定义的 **JSON Schema 结构**。
>
> 即：是正确的 JSON 语法，但可能不是预期的 JSON 结构。

##### 可能出现的问题

    1. 字段缺失：你期望 name，模型给了 title
    2. 字段名错：userName vs user_name
    3. 多余字段：多了你没定义的字段
    4. 类型不符：期望 int，给了 "123"
    5. 嵌套结构错：期望 array，给了 object
    6. 截断：max_tokens 硬截断，返回不完整 JSON

##### 修复手段（Pydantic 强校验）

核心手段：**Pydantic 运行时强校验**

- JSON 解析后经过**强类型框架校验**，若抛出 Validation Error，**捕获具体的错误路径与原因，再打包并以 `{'role': 'user'}` 身份回传给 LLM 模型自我修正**。

```python
import json
import time

from typing import Type, TypeVar
from pydantic import BaseModel, ValidationError
from openai import OpenAI

client = OpenAI()


# 目标结构
class GetWeatherArgs(BaseModel):
   location: str = Field(..., description="城市名")
   latitude: float = Field(..., ge=-90, le=90)      # 边界约束
   unit: str = Field("celsius", pattern="^(celsius|fahrenheit)$")

T = TypeVar("T", bound=BaseModel)

def retry_with_feedback(
    client: OpenAI,
    model: str,
    messages: list[dict],
    schema: Type[T],
    *,
    max_retries: int = 3,
    response_format: dict | None = None,
) -> T:
    """解析模型 JSON 输出，校验失败时把错误喂回模型重试。

    Args:
        client: OpenAI 客户端。
        model: 模型名，如 "gpt-4o"。
        messages: 对话历史（会被原地追加反馈消息）。
        schema: 目标 Pydantic 模型，用于结构校验。
        max_retries: 额外重试次数（不含首次调用）。
        response_format: 传给 create 的格式，默认 json_object。

    Returns:
        校验通过的 schema 实例。

    Raises:
        json.JSONDecodeError / ValidationError: 重试耗尽仍失败时抛出。
    """
    fmt = response_format or {"type": "json_object"}

    for attempt in range(max_retries + 1):
        resp = client.chat.completions.create(
            model=model,
            messages=messages,
            response_format=fmt,
        )
        raw = resp.choices[0].message.content

        # ── 步骤 1：语法解析 ──
        try:
            data = json.loads(raw)
        except json.JSONDecodeError as e:
            if attempt == max_retries:
                raise
            _feedback(
                messages,
                raw,
                f"你输出的不是合法 JSON，解析报错：{str(e)}。请重新输出一个合法的 JSON 对象。",
            )
            time.sleep(min(1.0 * 2 ** attempt, 8.0))   # 指数退避，防止重试触发限流
            continue

        # ── 步骤 2：Pydantic 模型结构强校验 ──
        try:
            return schema.model_validate(data)
        except ValidationError as e:
            if attempt == max_retries:
                raise
            _feedback(
                messages,
                raw,
                f"你输出的 JSON 不符合要求的字段结构，校验报错：{str(e)}。请按 schema 修正后重新输出。",
            )
            time.sleep(min(1.0 * 2 ** attempt, 8.0))   # 指数退避，防止重试触发限流
            continue

    raise RuntimeError("unreachable")


def _feedback(messages: list[dict], raw_output: str, feedback: str) -> None:
    """把模型上一次的坏输出 + 错误反馈追加回历史，让模型看到自己错在哪。"""
    messages.append({"role": "assistant", "content": raw_output})  # 回传坏输出
    messages.append({"role": "user", "content": feedback})  # 回传错误原因


# ── 使用示例 ──
messages = [{"role": "user", "content": "提取姓名和年龄：Alice，30 岁"}]

try:
    person = retry_with_feedback(client, "gpt-4o", messages, GetWeatherArgs)
    print(person)  # name='Alice' age=30
    print(person.model_dump())  # {'name': 'Alice', 'age': 30}
except (json.JSONDecodeError, ValidationError):
    print("重试耗尽，返回兜底回复")  # 断路器触发，降级处理
```

> [!WARNING]
>
> **注意：**
>
> ​	**`json_object` 解决的是"合法 JSON"，不是"符合 schema"**。
>
> ​	所以 `json.loads` 通常能**成功**，**真正的问题**是 **`Person.model_validate` 映射 JSON 结构为预期 Pydantic 模型**这一步。

###### 关键设计点

1. **回传坏输出 + 反馈**：

      ​	`_feedback()` 函数把 LLM 模型上一次返回的 raw 文本作为 `assistant` 消息、错误原因作为 `user` 消息追加，让模型能对照自己的错误修正，而不是盲猜。

  2. **错误分两级**：

       分开捕获，反馈信息不同

       - `json.JSONDecodeError`（语法）— 语法错让它"重新输出合法 JSON"
       - `ValidationError`（结构）— 结构错让它"按 schema 修正"

  3. **断路器**：`max_retries` 上限，最后一次失败直接 raise 而不是再喂回，避免死循环；外层用 except 降级兜底

  4. **为什么反馈用 `user` 角色**：

       这是 `json_object` 场景（纯文本对话），没有 `role: "tool"`。

       如果是 Function Calling 场景，反馈消息要换成 role: "tool" + tool_call_id：

       ```python
       messages.append({
          "role": "tool",
          "tool_call_id": tool_call.id,
          "content": f"Error: 参数校验失败 {str(e)}，请修正后重新调用"
       })
       ```

#### 3. `response_format={"type":"json_schema"}`

> API **保证符合 JSON Schema**，问题最少，**语法和结构都不用修**。

##### 可能出现的问题

    1. **内容/语义错**：Schema 合法，但值本身错（提取人名，提取成了地名）
    2. **业务规则违反**：值域、枚举外的业务约束（如日期必须在未来）
    3. **Schema 设计受限**：`strict` 严格模式下不支持 oneOf/anyOf、递归、嵌套 Optional

##### 修复手段

```python
resp = client.chat.completions.create(
   model="gpt-4o",
   messages=[...],
   response_format={
       "type": "json_schema",
       "json_schema": {
           "name": "person",
           "strict": True,
           "schema": {...},
       },
   },
)

data = json.loads(resp.choices[0].message.content)  # 已保证符合 schema

# 只做业务层的语义校验（schema 管不到的）
if data["date"] < today:
    """把模型上一次的坏输出 + 错误反馈追加回历史，让模型看到自己错在哪。"""
    messages.append({"role": "assistant", "content": resp.choices[0].message.content})  # 回传坏输出
    # 业务错误 → 以 role: user 身份回传错误原因，让 LLM 重试
    messaages.append({'role': 'user', 'content': f'Error: 你传入的 date 参数不符合业务逻辑，已经过时了，重新分析'})
```

#### 4. Function Calling

> 仅需要解决 **"超过Token 长度限制的截断兜底 + `json.loads` 的 `except` 错误回传 LLM（L3 层校验）"**，**JSON Schema 的格式保证**靠 L1 的 **`strict: true` 严格模式**。

##### `strict: False` 非严格模式

> API 保证 LLM 返回的 **`tool_calls[index].funciton.arguments` 函数参数**是**合法的 JSON 结构化字段，不会带 Markdown**、语法基本对，但**不保证符合预期的 JSON Schema 结构**。

###### 可能出现的问题

    1. **缺必填字段**：模型没填 `required` 字段
    2. **多余字段**：填了 JSON Schema 外的字段
    3. **类型不符**：期望 int 给了 "123"，期望 bool 给了 "true"
    4. **枚举外取值**：unit 参数字段的枚举取值范围是 ['celsius', 'fahrenheit']，给了 C
    5. **截断**：max_tokens 不够，arguments 缺尾
    6. **幻觉参数：编造不存在**的 product_id
    7. **幻觉函数：调用未定义的函数名**（防御性检查）

###### 修复手段（L3 + 回传 LLM）

```python
def safe_parse_arguments(raw: str):
    """4. 截断兜底修复：补齐缺失的尾部闭合符
    max_tokens 不够时，arguments 可能被截断，缺尾部闭合符
    """
    try:
        # 先标准解析，失败后尝试补全尾部闭合。
        return json.loads(raw)
    except json.JSONDecodeError:
        # 尝试补齐尾部缺失的 } 或 ]
        for _ in range(5): # 最多补 5 个闭合符
            if raw.count("{") == raw.count("}") and raw.count("[") == raw.count("]"):
                break
            raw += "}"
            try:
                return json.loads(raw)
            except json.JSONDecodeError:
                continue
        raise  # 补不回来，走 L3 的自我纠错回传

        
for tool_call in resp.choices[0].message.tool_calls:
    # 1. 语法兜底（通常成功 + 截断补齐）
    try:
        args = json.loads(tool_call.function.arguments)
    except json.JSONDecodeError:
        args = safe_parse_arguments(tool_call.function.arguments)  # 解析 JSON 语法失败则尝试补齐

    # 2. schema 语义校验
    try:
        args = GetWeatherArgs.model_validate(args)
    except ValidationError as e:
        messages.append(
            {
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": f"Error: 参数校验失败 {str(e)}，请修正",
            }
        )  # 喂回模型
        continue

    # 3. 幻觉函数拦截（如果 TOOL_REGISTRY 工具函数注册表中不存在，则返回未定义函数错误信息回传）
    func = TOOL_REGISTRY.get(tool_call.function.name)
    if func is None:
        messages.append(
            {
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": f"Error: 未定义函数 {tool_call.function.name}",
            }
        )
        continue
    elif entry["requires_auth"]:
      # 敏感操作，走人工审批
      ...
  	else:
      # 函数存在且真实有效，直接执行
      result = entry["func"](**args)
```

##### `strict: True` 严格模式（✅️推荐）

> 开启 `strict` 严格模式后，模型**几乎不会输出以上非法 JSON 字符**；
>
> 所以API 保证 LLM 返回的 **`tool_calls[index].funciton.arguments` 函数参数**是**合法的 JSON 结构化字段，不会带 Markdown**、语法基本对，且**符合预期的 JSON Schema 结构**。
>
> 非常推荐**生产环境开启 `strict` 严格模式**。

###### 可能出现的问题

  1. **内容语义错**：格式合法但值错（location="Paris" 但用户问的是伦敦）

  2. **幻觉值**：合法格式但编造的值（不存在的 product_id="P9999"）

  3. **JSON Schema 设计受限**：

     - **`strict` 严格要求所有字段**都**填充**到 **`required` 必填字段数组**中

       不过，对于一些**非必填参数**，可以使用 **`type: ['string','null']` 的可选模式绕过**

     - **`additionalProperties: false`**

     - 不支持 someOf/递归/嵌套 Optional

     ```python
     {
       "type": "object",
       "properties": {
         "location": { "type": "string" },
         "unit": { "type": ["string", "null"] } # ← 可选字段用 null 联合类型
       },
       "required": ["location", "unit"], # ← 所有字段都要进 required
       "additionalProperties": false
     }
     ```

###### 修复手段（L3 业务校验 + 设计适配）

```python
# 语法/schema 都不需要修，只做"值是否真实存在"的业务校验
result = get_product(args.product_id) # 执行函数，校验工具执行结果是否准确
if result is None:
    messages.append({
        "role": "tool", "tool_call_id": tool_call.id,
        "content": "Error: product_id 不存在，请向用户确认正确的商品编号"}
    )
```

###### 为什么还需要 Pydantic 语义校验？

核心：**`strict:True` 严格模式只能保证 `arguments` 符合你声明的 JSON Schema"结构"**，保证不了**"值域和语义"**。

`strict: true` 能力边界：

| 约束类型   | 例子                          | strict 支持吗 | 谁来校验         |
| :--------- | :---------------------------- | :------------ | :--------------- |
| 类型       | `type: "string"`              | ✅             | strict 已保证    |
| 必填       | `required: [...]`             | ✅             | strict 已保证    |
| 枚举       | `enum: [...]`                 | ✅             | strict 已保证    |
| 无多余字段 | `additionalProperties: false` | ✅             | strict 已保证    |
| 正则       | `pattern: "^\\d{4}-..."`      | ❌             | 只能 Pydantic    |
| 数值边界   | `minimum / maximum`           | ❌             | 只能 Pydantic    |
| 字符串长度 | `minLength / maxLength`       | ❌             | 只能 Pydantic    |
| 跨字段关系 | `start_date < end_date`       | ❌             | 只能 Pydantic    |
| 业务语义   | 城市是否真实存在              | ❌             | 执行时查外部系统 |

所以：

  - 你的 `required: ["location"]`、`type: "string"`、`enum` —— 这些 strict 已经保证，Pydantic 再校验一遍就是冗余
  - 但 pattern、数值边界、长度、跨字段、业务语义 —— strict 保证不了，Pydantic/业务校验必要

> [!IMPORTANT]
>
> 三层校验职责划分：
>
> | 层            | 校验什么                            | 冗余吗                    |
> | :------------ | :---------------------------------- | :------------------------ |
> | strict schema | 类型、必填、enum、无多余字段        | ❌ 不需要 Pydantic 重复    |
> | Pydantic      | pattern、数值边界、长度、跨字段关系 | ❌ 必要（strict 表达不了） |
> | 业务函数      | 值是否真实存在（城市/商品 ID）      | ❌ 必要（都表达不了）      |
>
> ```css
> strict schema  →  保证"结构合法"
>       +
> Pydantic        →  保证"值合法"
>       +
> 业务函数        →  保证"事实合法"
>       =
> 完整的防御体系
> ```
>
> **一句话**：三层各司其职，各管一摊，没有冗余。

正确做法：把约束按**"strict 能不能表达"**来**分配**

```python
# 1. JSON Schema（strict 层）：只放 strict 支持的约束
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {"type": "string"},
                    "date": {
                        "type": "string"
                    },  # strict 无法表达日期格式，这里只约束"是字符串"
                },
                "required": ["location", "date"],
                "additionalProperties": False,
            },
        },
    }
]


# 2. Pydantic（语义层）：只补 strict 表达不了的约束
class GetWeatherArgs(BaseModel):
    location: str
    date: str = Field(pattern=r"^\d{4}-\d{2}-\d{2}$")  # ← strict 保证不了，必须在这校验
```

> [!NOTE]
>
> 一个工程补充：保留 Pydantic 也不叫"错"
>
> 即使约束和 strict 完全重复，保留一层 Pydantic 校验也不亏，理由：
>
>   1. **防御性编程（defense in depth）**——不 100% 信任 API 的保证；
>   2. **更友好的错误信息**——ValidationError 能给出清晰的字段路径 + 原因（unit: 输入应为 celsius/fahrenheit 之一），**喂回模型时比"参数错误"有用得多**。
>
> 正确的是：**去掉和 strict 重复的约束**（required/type/enum），**保留** strict 表达不了的约束（pattern/边界/跨字段/业务），并把 Pydantic 定位成**"补 strict 的缺口 + 生成友好错误信息"**。

#### 通用问题：`max_tokens` 截断

> [!NOTE]
>
> 这是由 **LLM 本身**的 **`max_tokens` Token 上下文窗口长度限制导致**的，无论**什么场景都会遇到**，所以是一个横向的通用问题。
>
> 都会造成同一个问题：**Token 输出截断**
>
> | 机制                           | 截断表现        | 修复                 |
> | :----------------------------- | :-------------- | :------------------- |
> | ① 纯 prompt                    | JSON 缺尾       | 尾部闭合补全         |
> | ② json_object                  | 不完整 JSON     | 提高 max_tokens 重试 |
> | ③ json_schema                  | 生成不完整/报错 | 提高 max_tokens 重试 |
> | ④ Function Calling 非 `strict` | arguments 缺尾  | 尾部闭合补全或重试   |
> | ⑤ Function Calling `strict`    | 生成失败/不完整 | 提高 max_tokens 重试 |

- **统一的修复手段**：

  **检查 `response.choice[0].finish_reason == "length"`，提高 `max_tokens` 值重试**，或用**流式（streaming）避免超时**。

##### 方案一：非流式、翻倍 `max_token` 重试

核心要点：**非流式，检查 `response.choice[0].finish_reason == "length"`，翻倍 `max_tokens` 重试，下一轮循环时采用更大的上下文窗口进行输出**。

```python
from openai import OpenAI

client = OpenAI(timeout=60.0)


def call_with_length_retry(
    client: OpenAI,
    messages: list,
    *,
    model: str = "gpt-4o",
    initial_max_tokens: int = 1024,
    max_bumps: int = 3,
):
    """非流式调用；若输出被 max_tokens 截断，翻倍后重试。

    finish_reason == "length" 表示预算不够、输出被硬截断（不是自然结束）。
    截断的半截内容不完整，直接丢弃、重新生成即可，无需回传。
    """
    max_tokens = initial_max_tokens

    for attempt in range(max_bumps + 1):
        resp = client.chat.completions.create(
            model=model,
            messages=messages,
            max_tokens=max_tokens,
        )
        choice = resp.choices[0]

        if choice.finish_reason != "length":
            return choice.message.content, choice.finish_reason  # 正常结束

        max_tokens *= 2  # 截断了：预算翻倍，下一轮循环时采用更大的上下文窗口进行输出
        print(
            f"[attempt {attempt + 1}] 输出被截断，max_tokens 提高至 {max_tokens} 重试"
        )

    # 翻倍到上限仍截断：返回最后一次结果，交由上层降级
    return choice.message.content, "length"
```

##### 方案二：流式输出、避免超时

```python
def call_streaming(
    client: OpenAI,
    messages: list,
    *,
    model: str = "gpt-4o",
    max_tokens: int = 64000,
):
    """流式调用：边生成边返回，避免长时间等待导致的 HTTP 超时。

    非流式下，服务器要生成完所有 token 才开始发送，中间可能长时间无数据到达，
    触发 read timeout；流式则每个 chunk 持续到达，连接不会空闲。
    """
    stream = client.chat.completions.create(
        model=model,
        messages=messages,
        max_tokens=max_tokens,
        stream=True,
    )

    parts: list[str] = []
    finish_reason = None

    for chunk in stream:
        delta = chunk.choices[0].delta
        if delta.content is not None:
            parts.append(delta.content) # 流式字符拼接
        if chunk.choices[0].finish_reason is not None:  # 最后一个 chunk 才非 None
            finish_reason = chunk.choices[0].finish_reason

    return "".join(parts), finish_reason
```

##### 混合方案（边流式、边检查 `max_token`）

```python
# 结合使用
def call_robust(
    client: OpenAI,
    messages: list,
    *,
    model: str = "gpt-4o",
    max_tokens: int = 64000,
    max_bumps: int = 2,
):
    """流式 + length 检查：用流式规避超时，仍截断则翻倍 max_tokens 重试。"""
    for attempt in range(max_bumps + 1):
        text, finish_reason = call_streaming(client, messages, max_tokens=max_tokens) # 上述方案二

        if finish_reason != "length": # 其他正常回复
            return text, finish

        max_tokens *= 2
        print(f"[attempt {attempt + 1}] 仍截断，max_tokens 提高至 {max_tokens}")

    return text, finish  # 重试耗尽，交由上层降级


# 使用示例
messages = [{"role": "user", "content": "写一篇 2000 字的行业分析文章"}]
text, finish_reason = call_robust(client, messages)

if finish_reason == "length": # max_tokens 截断
    print("多次重试仍截断，返回兜底回复")
else:
    print(text)
```

关键点：

| 问题                              | 方案                                                        | 原理                                                         |
| --------------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------ |
| **输出被 `max_token` 截断**       | **检查 `finish_reason == 'length'`，翻倍 `max_token` 重试** | **截断 = Token 预算不够**，给更多预算                        |
| **大 `max_token` 导致 HTTP 超时** | **`stream=True` 流式传输**                                  | 持续有 `chunk` 分块数据到达，**连接不空闲**，不触发 Read Timeout |

> [!NOTE]
>
> 两者是互补的：
>
> ​	**流式解决"超时"（时间维度）**，**`response.choice[0].finish_reason == 'length'` 检查解决"截断"（预算维度）**。
>
> 生产环境长文本生成，用 `call_robust()` 这种**"流式 + length 检查"**的组合最稳。

### L3：语义与校验层容错（自我纠错 Loop）

​	核心目标：即使 LLM 模型输出的 JSON 语法正确，业务字段参数也可能不符合业务逻辑（如传入了不存在的商品 ID，或日期格式不对）。

> 关键点：这一层用于**校验业务语义**，工具层的所有**失败**（格式错 + 业务错）都 **“喂” 回模型让它自己修正**。

根据模型输出内容类型，分为 2 种模式：

#### JSON 结构化输出（`response_format`）

核心手段：**Pydantic 运行时强校验** + **触发提示词重试（Self-Correction）**

- JSON 解析后经过**强类型框架校验**，若抛出 Validation Error，**捕获具体的错误路径与原因，再打包并以 `{'role': 'user'}` 身份回传给 LLM 模型**。

```python
from pydantic import BaseModel, Field

class GetWeatherArgs(BaseModel):
      location: str = Field(..., description="城市名")
      latitude: float = Field(..., ge=-90, le=90)      # 边界约束
      unit: str = Field("celsius", pattern="^(celsius|fahrenheit)$")


# 模型传了超过约束的值 {"location": "上海", "latitude": 110}
response = llm_client.chat.completions.create(..., response_format=GetWeatherArgs) # LLM 模型调用

def call_llm_with_retry(messages, functions, max_retries=2):
    for attempt in range(max_retries + 1):
        response = llm.generate(messages=messages, response_format=GetWeatherArgs)
        
        try:
            # 校验语义合法性
            args = GetWeatherArgs.model_validate(json.loads(response.choice[0].message.content))
            return args
        except ValidationError as err:
            # Pydantic 模型校验不通过
            if attempt == max_retries:
                raise err
            
    		"""把模型上一次的坏输出 + 错误反馈追加回历史，让模型看到自己错在哪。"""
            # 将具体的校验报错反馈给模型，让其自行修复
            messages.append({"role": "assistant", "function_call": func_call})
            messages.append({
                "role": "tool",
                "name": func_call.name,
                "content": f"参数校验失败: {err.errors()[0]['msg']}。请根据错误更正参数后重新调用。"
            })
            
            # ❌️错误做法：直接抛错给前台用户
    		# return "系统内部错误：参数校验失败"
```

#### Function Calling 工具调用

> [!IMPORTANT]
>
> OpenAI 的 Function Calling 错误处理机制本质是：
>
> ​	工具级的错误**通过 `'role': 'tool'` 角色把错误信息 “喂” 回给模型**，是错误数据而非异常，让 LLM 模型**回复自然语言的错误**，这比 Agent 直接崩溃要更好。
>
> ​	同时，也是**解决 LLM 幻觉**的**核心手段**。

这是发生在**模型申请工具调用指令输出 `tool_calls`** 那一刻的**"语法检查"**，分两种校验模式：

##### 语义校验

###### `strict:False` 默认模式（软校验）

​	OpenAI **默认不硬校验**。LLM 模型返回的 `arguments` 是一个 JSON 字符串，OpenAI 不会对它做强制约束，它会作为正常响应（HTTP 200）原样交给你，**合法性**由开发者的代码 **`json.loads(arguments)` 兜底**，这个时候可能会发生**解析失败**：

```python
try:
      args = json.loads(tool_call.function.arguments)
  except json.JSONDecodeError:
      ...
      # 典型错误：json.decoder.JSONDecodeError（模型生成了非法 JSON，或缺少必填字段）。
```

处理策略：此时不必中断流程，更不必向用户返回"助手出错了"。把这次**格式错误当作一次失败的函数调用**，用 **`role: "tool"` 身份回传给模型，让模型自己修正、让它重新生成**：

```python
try:
    args = json.loads(tool_call.function.arguments)
except json.JSONDecodeError as e:
    # 不是向用户返回，而是回传错误给模型
    messages.append(
        {
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": f"Error: arguments 不是合法 JSON，{str(e)}，请重新生成。",
        }
    )
    continue  # 继续循环，让模型重试
```

###### `strict:True` 严格模式（强校验）

想**从源头杜绝 JSON Schema 格式错误**，就**开启 `strict: True` 严格模式**，OpenAI LLM API 会**保证 `arguments` 严格符合你定义的 JSON Schema**（否则请求会报错，而不是静默返回非法参数）：

```python
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "strict": True,  # ← 硬校验开关，默认是关闭的
            "parameters": {
                "type": "object",
                "properties": {...},
                "required": [...],
                "additionalProperties": False,  # strict 模式强制要求
            },
        },
    }
]
```

**开启 `strict` 后，格式错误几乎不会发生**——校验失败会直接作为 API 错误返回，而不是静默给出非法参数。

##### 自我纠错 Loop（Self-Correction Loop / Reflection）

> [!IMPORTANT]
>
> 核心机制：**报错信息 "脱敏" → 拼进上下文 → 模型触发"反思" → 重试**。

- **重试 Prompt 构建**：

  将**原用户输入、错误的 Function Call `tool_calls` 字符串**、以及**具体的校验报错信息重新拼装 “喂回” 给模型**

- **定向修复**：

  提示模型**“你上一次调用出错，请根据报错修正后再生成一次”**。通常 **1–2 次重试**能够修正 90% 以上的语义参数错误

- **下一轮循环，LLM 拿到这个错误，重新生成正确的 `tool_calls`**

###### 实现过程（监测 `finish_reason` + `max_iterations` 断路器）

LLM 模型的自我纠错 Loop 依靠 **`finish_reason` + `max_iterations` 断路器** 组合来实现：

- **自我纠错 Loop 循环的走向由 `response.choice[0].finish_reason` 参数控制** —— OpenAI 的循环控制信号

  | finish_reason    | 含义                   | 处理                         |
  | :--------------- | :--------------------- | :--------------------------- |
  | **`tool_calls`** | 模型要调工具           | 执行工具、回传结果、继续循环 |
  | `stop`           | 自然结束               | 退出循环                     |
  | `length`         | 输出被 max_tokens 截断 | 提高 max_tokens 重试         |
  | `content_filter` | 内容被安全过滤         | 判定拒绝，不重试             |

  判断标准是 **`finish_reason == "tool_calls"`**。

- 为**防止**模型**无限重试死循环**，开发者在自维护的循环里设置 **`max_iterations`（如 5）**作为**"断路器"，超过次数强制终止**

  ```python
  def run_agent(user_question: str) -> str:
      max_iterations = 5    # 断路器上限
  
      for _ in range(max_iterations):
          resp = client.chat.completions.create(model="gpt-4o", messages=messages, tools=tools)
          choice = resp.choices[0]
  
          if choice.finish_reason == "tool_calls":
              # 继续：执行工具、回传结果（状态回传）
                ...
          elif choice.finish_reason == "length":
              # 被 max_tokens 截断 → 提高 max_tokens 重试
              raise_or_retry_with_larger_max_tokens()
          elif choice.finish_reason == "content_filter":
              # 安全过滤 → 终止，不重试
              return "该请求被内容策略拦截。"
          else:  # "stop"
              return choice.message.content   # 正常结束
  
      # 断路器兜底：超过 max_iterations 上限，强制终止
      return "系统处理超时，请稍后再试。"
  ```

###### 什么情况下会进行纠错 Loop？

   - **`finish_reason == 'length'`**: 超出 max_iterations 上限，翻倍 max_tokens 重试时

   - 工具解析执行时：

        1. **幻觉函数检测（未注册函数名）**
        2. **幻觉参数检测（非法 JSON）**
        3. **振荡入参检测（两次入参相同）**
        4. **工具执行失败...**

        以上情况都会触发 **“降级兜底”** 策略：返回一段以 **“错误：”** 开头、错误信息**脱敏处理后**的**纯文本 Feedback**，并作为工具执行结果，需要以 **`role:tool` 身份回传 LLM API 重新生成回答**

```python
class Agent:
    
	# 多工具并行执行（性能优化）
    async def execute_parallel_tools(self, tool_calls: list, last_args) -> list:
        """工具执行层：
        并发执行所有工具（并行）

        1. 遍历 tool_calls 数组，依次解析出 id、name、agruments 参数，统一放入 asyncio.gather() 中并发执行
        2. 将结果汇总放入一个 results 数组中，依次构建 'role': 'tool' 角色的消息，放入 messages 数组
        3. 错误脱敏：任何错误信息都转译成 "错误：xxx" 的格式，不传递 Traceback 堆栈信息，避免泄露用户隐私

        防御工程：
        - 幻觉函数检测（未注册函数名）
        - 幻觉参数检测（非法 JSON）
        - 振荡入参检测（两次入参相同）
        - Pydantic 语义检测（检测 strict 严格模式无法覆盖的 JSON Schema 缺口）
        - 工具执行失败...

        降级兜底策略：返回一段以 “错误：” 开头、错误信息脱敏处理后的纯文本 Feedback，并作为工具执行结果，需要以 role" tool 身份回传 LLM API 重新生成回答
        """

        start_time = time.time()
        tasks = []  # 异步任务队列（多工具并行执行，需要放入 asyncio.gather() 中）

        for tool_call in tool_calls or []:
            tool_error_info = None
            # 当前 tool_call 工具函数参数解析、调用时发生的错误结果，依次对应 tool_call_id，装入 tool_response 工具执行结果数组中，不再执行该工具函数，后续一并发送给 LLM（以支持部分成功、部分失败、全部成功）

            try:
                # 1. 幻觉函数检测：LLM 输出中是否包含未注册的函数名
                name = tool_call.function.name
                if name not in TOOL_REGISTRY:
                    tool_error_info = f"{ERROR_PREFIX} 未定义函数 {name}，支持的工具列表：{TOOL_REGISTRY.keys()}。"
                    tasks.append(asyncio.sleep(0, result=tool_error_info))
                    # 占用一个异步任务队列的槽位（部分失败），但不妨碍其他工具的解析执行
                    continue  # 直接跳过，不执行后续的 arguments 参数解析、工具调用

                # 2. 幻觉参数检测：LLM 生成了非法 JSON Schema 格式的参数（strict 严格模式下大概率不会）
                raw_arguments = json.loads(tool_call.function.arguments)

                # 3. 入参-振荡检测：本次入参与上次相同，则拒绝执行
                if last_args.get(name) == raw_arguments:
                    tool_error_info = (
                        f"{ERROR_PREFIX} 两次调用 {name} 函数的参数相同，请重新生成。"
                    )
                last_args[name] = raw_arguments
                # 使用 name 函数名作为 KEY，记录本轮LLM 输出的函数参数，用于下一轮纠错 Loop 后的入参-振荡检测

                # 4. 语义校验（Pydantic 模型校验 strict 模式无法覆盖 JSON Schema 的缺口：正则、业务语义、跨字段关系...）
                # 即使 LLM 绕过 strict 模式（有些模型不严格遵守），这里还能兜住。
                if name == "get_weather":
                    arguments = GetWeatherArgs.model_validate(raw_arguments)
                elif name == "get_attraction":
                    arguments = GetAttractionArgs.model_validate(raw_arguments)
            except json.JSONDecodeError:
                # 参数解析失败（传参格式不对）
                tool_error_info = f"{ERROR_PREFIX} 参数解析失败: {tool_call.function.arguments!r}，请重新生成。"
            except TypeError:
                # 参数不匹配（缺少必填参数、多了未知参数等）
                tool_error_info = f"{ERROR_PREFIX} 参数不匹配: {tool_call.function.arguments!r}，请重新生成。"
            except ValidationError as e:
                # Pydantic 校验失败（不符合 Field() 定义的字段边界值规则）
                tool_error_info = (
                    f"{ERROR_PREFIX} 参数语义校验失败：{e!s}，请重新生成。"
                )
            except Exception as e:  # noqa: BLE001
                # 其他所有错误
                tool_error_info = f"{ERROR_PREFIX} 工具执行失败-{e!s}，请稍后重试。"

            # 5. 所有防御性检测通过，开始逐个装载异步工具任务到 tasks 异步任务队列中
            if tool_error_info is not None:
                # 如果解析当前任务参数时有错误，占位一个无意义的异步任务，并将错误信息作为工具执行结果（部分失败）
                tasks.append(asyncio.sleep(0, result=tool_error_info))
            else:
                # 否则，装载一个正常的异步任务到 tasks 异步任务队列中
                tasks.append(
                    asyncio.to_thread(TOOL_REGISTRY[name], **arguments.model_dump())
                )
                # to_thread：调用工具执行："把同步函数丢到线程池执行"，不阻塞事件循环，并返回一个字典（工具执行结果）

        # 6. 并发执行所有工具任务，并收集结果
        results = await asyncio.gather(*tasks)
        """
        可能的结果：
            1. ['函数1结果','函数2结果','函数3结果']
            2. ['函数1结果','函数2 错误信息','函数3结果']
        """

        elapsed = time.time() - start_time
        print(f"⏱️ 并行阶段完成，耗时 {elapsed:.2f} 秒")

        # 7. 构建工具响应：将结果汇总放入一个 results 数组中，依次构建 'role': 'tool' 角色的消息，放入 tool_response 工具执行结果数组中返回给外部 Agent（支持部分成功、部分失败、全部成功）
        tool_response = []
        for i, tool_call in enumerate(tool_calls):
            tool_response.append(
                {"role": "tool", "tool_call_id": tool_call.id, "content": results[i]}
            )

        return tool_response
    
    async def run_task(
        self,
        llm_client: LLMClient,
        messages: list[ChatCompletionMessageParam],
        tools: list[ChatCompletionToolParam],
    ) -> str:
        """
        自我纠错 Loop 层：

        核心机制：接收并解析来自【API 网络重试层】返回的 LLM API Response 回应，采用一个 max_iterations 断路器控制纠错 Loop 循环，在解析过程中，根据 Response 回应的 finish_reason 终止条件进行不同处理。
        直到纠错后的 Response 回应 finish_reason == 'stop'，则返回最终的回答文本。

        纠错业务逻辑：
        - 当 finish_reason == 'tool_calls' 时，则进入【工具调用层】
        - 当 finish_reason == 'stop' 时，则返回最终的回答文本

        【LLM 申请工具 - 工具调用结果回传 - LLM 生成回应】循环逻辑：
        1. 第一次 Loop 循环：
            1. 追加 assistant 上一轮消息（含 tool_call_id 的工具调用申请）到 messages 对话历史上下文中
            2. 解析 tool_calls 数组，并逐个执行工具调用
            3. 将工具调用结果 + tool_call_id 以 'tool' 身份追加到 messages 对话历史上下文中
        2. 第二次 Loop 循环：
            1. 再次调用 LLM API 请求（包含 assistant 上轮对话 + tool 工具结果）
            2. LLM 根据 messages 对话历史上下文，根据 tool_call_id 追溯工具调用结果，生成下一步回答
            3. 结合 User Prompt 用户提问需求 + 工具调用结果，返回下一步 LLM Response 回应给【自我纠错 Loop】
        3. 第三次 Loop 循环：
            1. 此时，finish_reason == 'stop'，返回最终的 LLM Response 回答文本给上层的【多轮反思 Loop】

        什么情况下会进行纠错 Loop ？
            - finish_reason == 'length': 超出 max_iterations 上限，翻倍 max_tokens 重试
            - 工具解析执行时：
                1. 幻觉函数检测（未注册函数名）
                2. 幻觉参数检测（非法 JSON）
                3. 振荡入参检测（两次入参相同）
                4. 工具执行失败...
                以上情况都会触发 “降级兜底” 策略：返回一段以 “错误：” 开头、错误信息脱敏处理后的纯文本 Feedback，并作为工具执行结果，需要以 role" tool 身份回传 LLM API 重新生成回答

        错误防御机制（降级兜底-返回纯文本回答 Feedback）：
        - 超出 max_iterations 上限
        - LLM API 调用失败
        - LLM API 调用超时
        - LLM API 调用返回的 Response 回应中，finish_reason 不在 ['tool_calls', 'stop', 'length'] 中
        """
        max_iterations = 10  # 断路器：最大纠错 Loop 次数上限
        max_tokens = self.MAX_TOKENS_LIMIT
        # LLM 单次最大 Token 输出上限（循环外部初始化，每次调用都是默认值 max_tokens）

        last_args = {}
        # 上一次从 LLM 输出中解析的工具调用参数，单次执行工具任务时使用，作用于每轮纠错 Loop 后的入参-振荡检测

        for _ in range(max_iterations):
            try:
                # 全局异步任务超时控制（接收并解析来自最内层的 LLM API Response 回应）
                response = await asyncio.wait_for(
                    llm_client.call_llm_api(
                        messages, tools, max_tokens
                    ),  # LLM API 调用重试层
                    timeout=180.0,  # 无论循环怎么跑，180秒必须停
                )
                # 注：仅限 stream=False 非流式输出，流式输出不适用于 asyncio.wait_for 超时控制
            except TimeoutError:
                # 若 LLM API 调用超时，则降级兜底返回纯文本回答（Feedback），防止程序崩溃
                return f"{ERROR_PREFIX} 系统处理超时，请稍后再试。"
            except Exception:  # noqa: BLE001
                # 若 LLM API 调用失败，则降级兜底返回纯文本回答（Feedback），防止程序崩溃
                return f"{ERROR_PREFIX} 系统处理失败，请稍后再试"

            if response:
                choice = response.choices[0]
                if choice.finish_reason == "tool_calls":
                    # LLM 申请调用工具

                    if choice.message.tool_calls:
                        # 将之前的对话内容追加到对话历史上下文，用于后续工具调用结果后，回传给 LLM，让其知道 “之前发生了什么”，并根据 tool_call_id 追溯工具调用结果，以工具调用结果来生成下一步回答
                        messages.append(
                            cast(
                                ChatCompletionMessageParam,
                                choice.message.model_dump(exclude_none=True),
                                # 字典形式，方便后续解析获取 tool_calls 数组
                                # {'role': 'assistant', tool_calls: [{function: id, name, arguments}]} 的完整消息
                            )
                        )

                        # 并行执行所有工具，获取工具执行结果汇总
                        tool_result_list = await self.execute_parallel_tools(
                            choice.message.tool_calls, last_args
                        )

                        # 将已经封装好的 'role': 'tool' 工具执行结果列表，依次追加入 messages 对话历史上下文数组中
                        for tool_result in tool_result_list:
                            messages.append(tool_result.copy())

                elif choice.finish_reason == "length":
                    # 超出 max_tokens 上限，Token 输出被截断 → 翻倍 max_tokens 后重新发起 LLM API 调用请求，下一轮在更大的 Token 上下文窗口中输出，避免答案被截断。
                    max_tokens = min(max_tokens * 2, 8192)  # 设个上限，防止无限翻倍
                    continue
                    # 直接跳出，被截断的残缺 Response 直接丢弃，不追加到 messages 对话历史上下文，防止上下文污染
                elif choice.finish_reason == "content_filter":
                    # LLM Response 输出内容被安全策略拦截，直接降级兜底返回纯文本回答（Feedback）
                    return f"{ERROR_PREFIX} 该请求被内容策略拦截。"
                elif choice.finish_reason == "stop":
                    # LLM Response 纠错完成，正常输出，结束循环
                    # 追加 assistant 回复到对话历史上下文，返回最终回答文本
                    messages.append(
                        {"role": "assistant", "content": choice.message.content}
                    )
                    max_tokens = self.MAX_TOKENS_LIMIT
                    # 一旦请求正常完成，则重置 max_tokens 为默认值，防止后续调用时，max_tokens 过大，浪费了输出 Token 配额。

                    return choice.message.content or ""
                    # 返回最终回答文本给上层的【多轮反思 Loop】，让其根据 LLM 最终回复进行反思，查看是否还有其他需要补充的内容，是否与 User Prompt 用户提问需求意图一致，是否需要重新生成回答等。

        return f"{ERROR_PREFIX} 系统处理超时，请稍后再试。"
        # 兜底：超过 max_iterations 上限，强制终止，降级返回纯文本（Feedback）给上层的【多轮反思 Loop】

```

##### `role:user` 状态回传（自我纠错）

> [!IMPORTANT]
>
> 当真实业务函数（如查询数据库、发邮件）执行失败时，**标准做法是：绝不在本地代码程序崩溃，而是返回一个结构化的错误响应对象，回传给 LLM，让 LLM 根据错误信息自行回复一个人性化的错误回馈。**

###### 核心优势

具体来说，有五个层面的核心优势：

1. 赋予模型**“纠错权”**，而非“死刑”

   崩溃意味着“此路不通，全员撤退”。但很多工具执行失败是**临时性**或**可绕过**的。

   - 例如：查询数据库超时（工具报错），但模型知道可以换用缓存数据，或者将查询拆分为更小的时间段重试。
   - 如果直接崩溃，用户得到的是“服务不可用”。而喂回错误信息，模型可以说：“刚才查询太慢了，我换个方式再试一次。”——**错误成了推理链的一部分，而不是终点。**

2. 实现**“自我反思”（Self-Reflection）**的闭环

   现代Agent框架（如ReAct、Reflexion）的核心就是**“试错-反思-修正”**。错误信息是反思环节最重要的“燃料”。

   - 把 `"KeyError: 'user_id'"` 喂给模型，模型能推理出：“哦，是我上一步提取参数时字段名拼错了，我应该用 `'userId'`。”
   - 这种**元认知**能力（**思考自己的思考过程**）只有在拿到错误反馈时才能激活。崩溃则直接截断了这个认知循环。

3. **保持状态一致性，防止“部分更新”**

   在一个多步骤任务中（如：发邮件→更新日历→扣减库存），如果第2步崩溃，第1步可能已经执行完毕且无法回滚。

   - 如果崩溃，系统状态陷入“中间态”，用户无法知晓到底发没发邮件。
   - 如果把错误喂给模型，模型可以调用“回滚”工具或“补偿”工具（如取消已发的邮件通知），并告知用户“操作未完全成功，已为您恢复”。**错误信息让模型有能力做“事务性补偿”，而不是留下数据残骸。**

4. 从“黑盒故障”**降级**为**“可解释对话”**

   对用户而言，程序崩溃是“惊吓”；而模型拿到错误后生成的回复是“解释”。

   - 崩溃：`500 Internal Server Error`
   - 喂给模型后：**`“抱歉，我尝试连接您的网盘时权限验证失败，请您重新授权一下，我们继续刚才的任务。”`**

5. 报错信息 **“脱敏”**：

   > **脱敏（sanitization / redaction）**= 在把**错误信息喂给 LLM**（或输出给用户）**之前**，把里面的**敏感数据**和**技术噪声去掉/替换**，只留下**"模型能理解、能据此纠错"**的**语义化描述**。

   换句话说，**脱敏** = 把原始错误**"翻译"**成模型**能理解、用户能接受**的**语义化描述**，同时确保密钥、隐私、堆栈、内部实现细节一个字都不离开你的服务器。

   - **脱敏-脱什么？**

     - **维度 1：敏感信息（安全问题）**

       这些数据绝不能离开你的服务器（LLM 是第三方）：

       | 类型     | 例子                             |
       | :------- | :------------------------------- |
       | 凭证     | API key、token、password、secret |
       | 个人隐私 | 手机号、身份证、邮箱、真实姓名   |
       | 网络信息 | 内网 IP、数据库地址、内部域名    |
       | 业务数据 | SQL 语句、库表名、订单号         |

     - **维度 2：技术噪声（效果问题）**

       这些对模型是"垃圾输入"，它理解不了，反而干扰纠错：

       | 类型       | 例子                                     |
       | :--------- | :--------------------------------------- |
       | 堆栈       | `File "/app/db.py", line 42, in connect` |
       | 内部实现   | 变量名、函数名、模块路径                 |
       | 原始异常类 | `sqlalchemy.exc.OperationalError`        |

   - **为什么要脱敏？**

     | 目标   | 说明                                                         |
     | :----- | :----------------------------------------------------------- |
     | ① 安全 | LLM 是第三方，错误信息发出去就收不回了；模型可能把错误信息原样转述给用户，造成二次泄露 |
     | ② 效果 | 堆栈、SQL、变量名对模型是噪声。<br />模型看到 `ConnectionRefusedError at /app/db.py:42` 只会困惑；<br />看到"数据库连接失败"才能正确判断"该换缓存还是追问用户" |

   - **怎么脱敏（三种手段，从强到弱）**

     1. **错误分类翻译（最推荐）**

        不要碰原始异常对象，用 **`isinstance` 判断类型**，直接**映射成语义化话术**：

        ```python
        def sanitize_error(exc: Exception) -> str:
            """翻译：技术异常 → 语义化描述。不读 exc 的 message，更不读堆栈。"""
            if isinstance(exc, ConnectionError):
                return "数据库连接失败，可能是网络不通或服务暂时不可用"
            if isinstance(exc, TimeoutError):
                return "外部服务响应超时，请稍后重试"
            if isinstance(exc, PermissionError):
                return "权限验证失败，请联系用户重新授权"
            return "操作失败，请稍后重试"   # 兜底：连异常类型都不暴露
        ```

        — 全程不出现 `{e}`

     2. **白名单字段**

        如果必须**带一点原始信息**，只保留**"错误类型 + 业务含义"**，丢掉其余：

        ```python
        def sanitize_exception(exc: Exception) -> str:
            return {
                "type": type(exc).__name__,      # 仅异常类名
                # 不带 message、不带堆栈、不带路径
            }
        ```

     3. **正则替换兜底**

        对可能混进**敏感值**的 **message**，用正则**清洗**一遍：

        ```python
        import re
        
        SENSITIVE = {
            "api_key":  r"(?i)(api[_-]?key|token|secret|password)\s*[:=]\s*\S+",
            "phone":    r"1[3-9]\d{9}",
            "id_card":  r"\d{17}[\dXx]",
            "ip":       r"\b(?:\d{1,3}\.){3}\d{1,3}\b",
            "email":    r"\b[\w.-]+@[\w.-]+\.\w+\b",
        }
        
        def redact(text: str) -> str:
            for pattern in SENSITIVE.values():
                text = re.sub(pattern, "[已脱敏]", text)
            return text
        ```

   - **脱敏发生在哪个环节？**

     在**工具函数返回 `{"role": "tool"}` 的 `content` 之前**——也就是代码里 **`try...except`** 的那一步：

     ```python
     def get_weather(city: str) -> str:
         try:
             data = call_weather_api(city)   # 可能抛各种异常
             return json.dumps(data)
         except ConnectionError:
             return "错误：天气服务连接失败，请稍后重试"      # ← 脱敏后的语义化描述
         except KeyError:
             return "错误：未查询到该城市的数据"              # ← 不带异常原文
         # 绝无 return f"...{e}" 或 traceback.format_exc()
     ```

**两者的根本区别在于：**

崩溃是**工程视角**——把工具当作不可变的底层API，失败即异常。

喂错误是**认知视角**——把工具当作模型的外挂感官，感官失灵时，大脑（模型）要负责判断是换个感官，还是向用户求助，还是调整预期。

> [!WARNING]
>
> **注意点（避坑）**：
>
> - **❌️ 绝对不要把原始的堆栈信息（Traceback）直接塞给模型。** 那会污染上下文，且包含敏感路径、IP、密钥。
>
> ✅️正确的做法是：**工程化地“翻译”错误（脱敏）**。
>
> 例如：
>
> ```python
> Traceback (most recent call last):
>   File "/app/db.py", line 42, in connect
>     raise ConnectionRefusedError
> ```
>
> 翻译成：
>
> ```css
> 工具执行反馈：数据库连接被拒绝，可能原因是网络不通或白名单未添加。建议检查网络或切换备用节点。
> ```
>
> 然后把这个**结构化、脱敏、语义化**的错误描述喂给模型。这才是“优雅的失败”，而不是“崩溃”或“垃圾输入”。

总结一句话：**崩溃是放弃控制，喂错误是把控制权交给智能。** 

在AI原生应用中，容错机制不再是“重试策略”，而是“推理策略”。这恰恰是大模型相比传统程序最有革命性的地方。

###### 代码示例

1. **工具函数**（**`try...except` 处理**，将**原本的执行结果**变为一段以 **`“错误/Error：【简要错误描述】”` 的信息回传给 LLM**）：

   ```python
   # 注意：每个函数都有完整的错误兜底——这是生产级 Agent 的基本要求。
   def get_weather(city: str) -> str:
       """
       外部工具：
       通过调用天气查询 API 获取指定城市的真实天气信息
       """
       # 调用 API 获取天气信息
       try:
           ...
       except requests.exceptions.RequestException as e:
           # 处理网络错误
           return f"错误：查询天气时遇到网络问题"
   
       except (KeyError, IndexError) as e:
           # 处理 API 返回的数据解析错误
           return f"错误：解析天气数据失败，可能是城市名称无效"
   ```

2. **幻觉函数拦截**

   若模型**调用了未定义的函数名，自动判定为非法**，拒绝执行并**提示模型重新选择可用函数**。

   ```python
   TOOL_REGISTRY = {"get_weather": get_weather, "search_cache": search_cache}
   
   for tool_call in resp.choices[0].message.tool_calls:
       func = TOOL_REGISTRY.get(tool_call.function.name)
       arguments = json.loads(tool_call.function.arguments)
       if func is None:
            # 幻觉函数：拒绝执行，回传错误
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": f"Error: 未定义的函数 {tool_call.function.name}，可用函数：{list(TOOL_REGISTRY)}",
            })   
            continue
   ```

3. 执行函数后，发生错误时，**再以 `'role': 'tool'` 身份，回传 `content: <工具函数执行错误结果>` 回传给 LLM**

   OpenAI 官方推荐的错误响应格式是：

   ```python
   result = func(**arguments) # 获取到执行结果
   message.append({
     "role": "tool",
     "tool_call_id": "call_abc123",
     # result
     "content": "错误：解析天气数据失败，可能是城市名称无效" # 💡关键点，将工具函数调用结果（错误信息）回传给 LLM
   })
   ```

   > [!IMPORTANT]
   >
   > 核心要点：
   >
   > OpenAI 靠的是 **`{"role": "tool"}` 角色本身 + `content` 字段里的错误文本**。
   >
   > 模型基于**"tool 消息 = 执行结果"**的协议语义，识别工具调用的结果。
   >
   > > 注：
   > >
   > > ​	**`content` 是纯字符串**，没有独立错误标志位——所以**错误信息要写得可读、可操作，以 `"Error: 【简要错误描述】..."` 的形式喂回模型（而非崩溃），本质上是将“系统异常”转化为“业务输入”，从而把决策权交给最擅长处理模糊信息的“大脑”（模型），而不是交给冰冷的“退出码”（进程）。**
   > >
   > > 这是 OpenAI 下模型**能否正确触发反思神经元**的**关键**。
   >
   > **关键机制**：
   >
   > - 这个 **`content` 工具调用结果** 会被**拼接**到模型的**对话历史上下文（Messages）中**，**作为本次工具调用的“执行结果”**
   >
   > - 模型**识别 `role: "tool"` 的协议语义 + `content: "Error: 开头的错误文本"`**，会把它当作一种**"负反馈信号"**，而非崩溃，并**据此调整下一步策略**

4. 错误兜底测试（当工具执行失败时，将错误信息反向 “喂” 给 LLM，而不是程序崩溃）

   ```python
   run_agent(user_question="帮我查一下火星的天气")  # 不支持的城市
   ```

5. LLM 收到工具执行失败的反馈后，让其**自行回复人性化的最终失败回答**给用户：

   模型看到"火星没有数据"后，可以建议用户换个城市，而不是整个程序挂掉

   ```python
   💬 最终回答：
   抱歉，我暂时只能查询地球上的城市天气（比如北京、上海等），无法获取火星的天气数据。
   
   火星的天气通常需要专门的航天机构数据，比如 NASA 的“洞察号”火星探测器会发布火星气温、风速等信息。如果你想了解，可以告诉我具体关注哪方面，我可以帮你整理一些已知的火星气候特点。
   ```

> [!IMPORTANT]
>
> **高级机制：并行调用**的**"部分失败"**处理。
>
> OpenAI 支持并行工具调用（`parallel_tool_calls` 默认 true，可设 false）。
>
> 核心要点：**当一次返回多个 `tool_calls` 时，允许部分成功部分失败**：
>
>   一次触发 3 个并行工具调用（查天气、查航班、查酒店）时：
>
>   - **机制**：允许**部分成功、部分失败**。天气和航班成功，酒店失败
>
>   - **处理**：**失败的那个 `tool_call_id` 回传错误 `content`**，其他两个**正常返回**
>
>     ```python
>     for tool_call in resp.choices[0].message.tool_calls:
>         try:
>             result = execute(tool_call)
>             content = json.dumps(result)
>         except Exception as e:
>             content = f"Error: {sanitize(e)}"   # 只有失败这条路回错误
>             
>         messages.append({"role": "tool", "tool_call_id": tool_call.id, "content": content})
>     ```
>
>      **所有结果（成功 + 失败）放同一批 `tool` 消息里回传**。避免**整体崩溃 = 丢掉已成功拿到的数据。**
>
>   - **模型行为**：模型**综合所有信息回复**："酒店查询暂时没结果，但天气和航班如下，您要不等会儿再试酒店？"
>
>   - **崩溃的坏处**：**如果因"部分失败"就整体崩溃**，你将**丢失**已经成功获取的天气和航班数据，是**巨大的资源浪费**。

### L4：API 请求执行与业务响应容错

核心概述：这是属于整个与 LLM API 交互的顶层边界，分为工具层 与 OpenAI SDK 整体交互的 HTTP 层。

#### 核心架构

```css
                    ┌─────────────────────┐
                    │      用户 (User)     │
                    └──────────┬──────────┘
                               │ user message
                               ▼
┌──────────────────────────────────────────────────────────────────┐
│                   应用层（你的代码）                              │
│                                                                  │
│  ① 重试策略层  call_with_retry()                                 │
│     ├─ 可重试 (429/5xx/超时) → 指数退避+抖动错峰 → 重试              │
│     └─ 不可重试 (400/401/403/404) → 直接抛 / 修复参数            │
│                                                                  │
│  ② 函数执行层  try/except 脱敏 → role:"tool" 回传               │
│     └─ 失败不崩溃，错误作为"执行结果"喂回模型                    │
│                                                                  │
│  ③ 循环控制层  finish_reason + max_iterations                   │
│     └─ tool_calls 继续 / stop 结束 / 超限断路                   │
└──────────────────────────┬───────────────────────────────────────┘
                           │ HTTP 请求（真正抛异常的地方）
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                      OpenAI API                                  │
│  400/401/403/404/429/5xx → 抛异常（交给①处理）                   │
│  HTTP 200 → 返回响应（finish_reason 交给③判断）                  │
└──────────────────────────┬───────────────────────────────────────┘
                           │ tool_calls / 错误回传
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                       大模型 (LLM)                               │
│  拿到 role:"tool" 错误 → 参数修正 / 工具降级 / 追问用户          │
└──────────────────────────────────────────────────────────────────┘
```

**三层职责：**

| 层级         | 职责                          | 核心逻辑                                      |
| :----------- | :---------------------------- | :-------------------------------------------- |
| ① 重试策略层 | 拦截 API 异常，区分是否可重试 | 429/5xx/超时 → 退避重试；4xx（除429）→ 不重试 |
| ② 工具执行层 | 执行业务逻辑，异常脱敏后回传  | `try/except` → 语义化错误 → `role:"tool"`     |
| ③ 循环控制层 | 控制 Agent 循环生命周期       | `tool_calls` 继续 / `stop` 退出 / 超限熔断    |

> [!IMPORTANT]
>
> 一句话总结：**HTTP层 的重试策略**只对**"暂时性错误"（429/5xx/超时/网络）生效**，靠**指数退避 + 抖动错峰**；**"确定性错误"（400 类）重试无意义**，必须**直接修复**。
>
> OpenAI SDK 的 **`max_retries` 管 HTTP 层**，**工具调用循环上限**要自己写 **`max_iterations`**，两者是不同层的**"断路器"**。

#### 工具执行层的 `try-except` 异常边界

当合法指令投递给真实外部系统执行时，必须妥善处理网络、第三方服务以及权限异常，分为 **"重试-降级-求助"** 三步决策树。

> **开发者端的"异常边界"层（兜底 + 脱敏-最终防线）**：
>
> 这是 **`try...except`** 的职责，但它不是为了"喂模型"，而是为了**"防止模型胡言乱语"（AI 幻觉）**

- **执行异常转换（Exception-to-Context）**

  - 当 API 返回 `404`、`403` 或 `500` 时，**不要直接向用户抛出系统崩溃报错**，而是包装成 `role: "tool"` 结果回传：

    当函数本身抛出未捕获异常（如空指针）时：捕获它，但绝不将原始 Traceback 传回模型（防注入和幻觉）。

    ```python
    def execute_tool(tool_call):
        try:
            result = real_api_call(tool_call.function.arguments) # 执行工具调用
            return {"status": "success", "data": result}
        except Exception as e:
            # 脱敏 + 转上下文，绝不传 Traceback
             return {
                 "status": "error",
                 "message": f"City not found",   # 或 sanitize(e)
             }
    
    # 回传：无论成功失败都进 messages
    messages.append({
      "role": "tool",
      "tool_call_id": tool_call.id,
      "content": json.dumps(execute_tool(tool_call)),
    })
    ```

  - **工具降级（策略选择） & 用户澄清（兜底）**：

    模型看到 `{"status": "error", "message": "..."}` 错误后，会向用户解释、或调用替代函数。

    - **工具降级（策略选择）：当选择的工具无法执行时，选择调用替代函数**

    - **用户澄清**：

      当**错误类型**是**"权限不足"**或**"参数歧义"**时，模型**放弃继续调用工具**，转而由模型**向用户输出本轮自然语言解释**："为了完成这个操作，需要您提供 XX 权限。"

- **超时控制与断路器（Circuit Breaker）**

  - 对外部 API 设置严格的超时阈值（如 3-5 秒）。超时后触发降级策略。

    ```python
    import httpx
    
    try:
        resp = httpx.get(api_url, timeout=3.0)   # 3 秒超时
        resp.raise_for_status()
    except httpx.TimeoutException:
        return {"status": "error", "message": "外部服务超时，请稍后重试"}
    
    # 同时，HTTP 层的 429/5xx 用退避重试（指数 + 抖动错峰）作为断路器，max_retries 是 SDK 层控制：
    client = OpenAI(max_retries=3, timeout=30.0)   # 自动重试 429/5xx/超时
    ```

- **备用函数与降级策略（Fallback & Graceful Degradation）**

  - **降级策略**：

    ​	**降级为纯文本生成**：当工具链全面不可用时，降级为模型基于现有知识库生成回答，并附带免责声明（如“当前天气服务不可用，以下为历史知识参照...”）。

    > [!IMPORTANT]
    >
    > 边界机制：**连续失败 N 次 → 中断循环，返回固定备用话术，不给模型再试的机会**。
    >
    > 如果连脱敏后的错误回传都导致模型再次调用失败（连续错 3 次），最终处理是直接中断整个对话流，返回**固定的备用话术（Fallback Response）**，不再给模型任何输入机会——这叫**"优雅降级"**，而非崩溃。

    ```python
    def get_weather_fallback(args):
        """主函数失败 → 尝试备用数据源 → 再降级为纯文本"""
        try:
            return primary_api(args)
        except Exception:
            try:
              return cache_api(args)          # 降级 1：备用函数
          except Exception:
               return None                     # 降级 2：交给模型纯文本回答
    
    result = get_weather_fallback(args)
    if result is None:
        messages.append({
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": "Error: 天气服务不可用，请基于历史知识回答并附免责声明",
        })
    ```

    模型此时会降级为纯文本："当前天气服务不可用，以下为历史知识参照……"。

  - **默认值填充**：

    针对**非核心参数**（如图片搜索的 `page_size`），**API 执行失败或参数缺失时自动填充默认值执行**，不中断流程。

    ```python
    args.setdefault("page_size", 10)      # 图片搜索的 page_size
    args.setdefault("unit", "celsius")
    ```

#### HTTP 层—唯一 “抛异常” 的地方（Retry 重试策略）

核心要点：这是属于 **HTTP 请求级** 的错误，原因不在 LLM 与 用户 交互流程中，**应用程序代码层**必须为此进行**兜底保障**。

##### 核心思想

​	用 OpenAI 提供的**异常类型链**进行**分层捕获**（**`BadRequestError` → `RateLimitError` → `APITimeoutError` → `APIError`**），区分**可重试**与**不可重试**。

- 重试策略的**本质问题**只有一个：**这个错误再试一次能不能成功？**

```python
import openai

try:
    resp = client.chat.completions.create(...)
except openai.BadRequestError:  # 400 — 修参数，不重试
    ...
except openai.RateLimitError:  # 429 — 退避重试
    ...
except openai.APITimeoutError:  # 网络/超时 — 重试
    ...
except openai.APIError:  # 兜底
    ...
```

为什么捕获顺序是**"从具体到宽泛"**：

> `BadRequestError`、`RateLimitError` 都是 APIError 的**子类**。如果先 `except APIError`，后面的 `except RateLimitError` 永远走不到。
>
> 所以**先捕具体、后捕宽泛**，才能把"可重试"和"不可重试"**分开处理**。

##### 指数退避 &  抖动错峰

为什么要**指数退避（backoff）**+ **流量窗口抖动错峰（jitter）**：

  - **指数退避**：发起 API 重试请求时，**每次重试的等待时长窗口，按照每轮循环的指数增长 `i * 2`**，等待时间按 1s → 2s → 4s → 8s 指数增长，避免**固定频率猛打服务器**，造成服务器压力过大
  - **抖动错峰**：在**指数退避计算得出的等待时间**基础之上，**叠加**一个**随机数**，用于**再次动态扩大指数等待窗口**，防止**同一时刻大量客户端都等 1s 后同时重试**，形成**"惊群效应"**把服务端再次打挂。加个随机数，让**重试时间错开**。

```python
base_delay = 1.0
max_delay = 60.0

try:
    response = await asyncio.wait_for(call_llm_api, timeout=120) # 非流式输出
except (...) as e:
    # 可重试错误
    delay = min(base_delay * 2**attempt + random.uniform(0, 0.5), max_delay)

    # 同步等待
    # time.sleep(delay)

    # 异步等待
    await asyncio.sleep(delay)
```



<img src="media/LLM API 重试优化策略—指数退避&抖动错峰.jpg" style="zoom:50%;" />

<img src="media/LLM API 重试优化策略—指数退避&抖动错峰2.jpg" style="zoom:50%;" />

###### 代码示例

```python
async def call_llm_api(
    messages: list[ChatCompletionMessageParam],
    tools: list[ChatCompletionToolParam],
    max_tokens: int = 1024,
    *,
    max_retries: int = 3,
    base_delay: float = 1.0,  # 指数退避的基数（每次等待时长会随着 max_retries 增量）
    # 等待时间按 1s → 2s → 4s → 8s 指数增长，避免固定频率猛打服务端，造成服务端压力过大
    max_delay: float = 60.0,
    # 抖动错峰，在 base_delay 上加一个抖动随机数，避免大量客户端同一时刻同时重试，形成"惊群效应"把服务端再次打挂。
):
    for attempt in range(max_retries + 1):
        # max_retries 断路器：最大手动重试循环次数 0,1,2,3 共 4 次
        try:
            response = await llm.chat.completions.create(
                model=MODEL, messages=messages, tools=tools, max_tokens=max_tokens
            )
            return response
        except (
            openai.RateLimitError,  # 429
            openai.InternalServerError,  # 5xx
            openai.APITimeoutError,  # 超时
            openai.APIConnectionError,  # 连接
        ) as e:
            # 可重试错误
            if attempt == max_retries:  # 最后一次失败才 raise
                raise  # 如果达到最大重试次数，则抛出异常

            # 指数退避 + 抖动错峰
            delay = min(base_delay * 2**attempt + random.uniform(0, 0.5), max_delay)
            print(
                f"[retry {attempt + 1}/{max_retries}] {type(e).__name__}, {delay:.1f}s 后重试"
            )
            await asyncio.sleep(delay)

        except (
            openai.BadRequestError,
            openai.AuthenticationError,
            openai.PermissionDeniedError,
            openai.NotFoundError,
        ):
            raise  # 确定性错误，重试无意义，直接抛出异常
```

##### OpenAI SDK 异常类层级

```css
openai.OpenAIError
├── openai.APIError                        # HTTP 错误基类（含 status_code / request_id）
│   ├── BadRequestError            (400)   # ┐
│   ├── AuthenticationError        (401)   # │
│   ├── PermissionDeniedError      (403)   # ├ 确定性错误 → 不重试
│   ├── NotFoundError              (404)   # │
│   ├── UnprocessableEntityError   (422)   # ┘
│   ├── ConflictError              (409)   # ── 冲突 → SDK 自动重试
│   ├── RateLimitError             (429)   # ┐
│   └── InternalServerError        (5xx)   # ├ 暂时性错误 → 退避重试
├── openai.APIConnectionError              # ┐
│   └── openai.APITimeoutError             # ┴ 网络/超时 → 重试
```

###### 错误类型与策略说明

| 错误类型                 | 状态码 | 分类   | 策略           | 为什么                                                       |
| :----------------------- | :----- | :----- | :------------- | :----------------------------------------------------------- |
| **BadRequestError**      | 400    | 确定性 | 修参数，不重试 | 请求格式/参数本身不合法，错误在请求方。<br />重试同样的请求会得到同样的失败结果，必须修正请求内容后才能成功 |
| **AuthenticationError**  | 401    | 确定性 | 修 key，不重试 | API Key 无效或过期，认证失败。<br />重试无法绕过认证，必须更换有效凭证 |
| PermissionDeniedError    | 403    | 确定性 | 不重试         | 凭证有效但权限不足（如账号余额不足、无权访问该模型/资源）。权限状态不会因重试改变 |
| NotFoundError            | 404    | 确定性 | 修 ID，不重试  | 请求的资源（模型名、文件ID、助手ID等）不存在。<br />重试同样请求永远 404，必须修正资源标识符 |
| UnprocessableEntityError | 422    | 确定性 | 修参数，不重试 | 请求语义正确但无法处理（如 JSON Schema 不匹配、类型错误）。属于请求方问题，重试无意义 |
| ConflictError            | 409    | —      | SDK 自动重试   | 资源版本冲突（如并发更新）。<br />请求本身没问题，只是状态冲突，SDK 内部通常自动处理，一般无需手动干预 |
| **RateLimitError**       | 429    | 暂时性 | 退避重试       | 请求频率超限或配额耗尽。服务端明确告知"太快了"，过一会儿再试大概率成功。需要指数退避，避免加剧限流 |
| **InternalServerError**  | 5xx    | 暂时性 | 退避重试       | 服务端内部错误或临时过载。<br />问题在 OpenAI 服务端而非请求，重试有较大概率恢复。需配合退避策略避免雪崩 |
| APIConnectionError       | —      | 网络   | 重试           | 网络连接失败（DNS 解析失败、连接拒绝、SSL 握手失败等）。网络问题通常是暂时性的，重试可恢复 |
| **APITimeoutError**      | —      | 超时   | 重试           | 请求超时未响应。<br />服务端可能正在处理中但因网络/负载延迟，重试（特别是增加超时时间后）通常有效 |

###### 核心判断原则

| 分类                                   | 判断依据                                                     | 策略                                                  |
| :------------------------------------- | :----------------------------------------------------------- | :---------------------------------------------------- |
| **确定性错误**（4xx 里除 429、409 外） | 问题出在**请求方**（参数/权限/资源不存在），**服务端根本不会处理** | **不重试**——重试一万次结果一样，只会浪费 token 和成本 |
| **暂时性错误**（429、5xx）             | 问题出在**服务端**，是**临时状态（过载/限流/重启）**         | **退避重试**——给服务端喘息时间                        |
| **网络/超时错误**                      | 问题出在**链路层（断网/路由/延时）**                         | **重试**——链路层恢复后即成功                          |
| **ConflictError（409）**               | 资源版本冲突，属于**业务状态而非请求错误**                   | **SDK 自动重试**——SDK 内部解决                        |

> 一句话总结：**4xx 里除了 429 都是"你错了"（改自己），5xx 和网络错误是"它/网络暂时不行"（等一等）。**

###### 重试决策流程

```css
            ┌─────────────┐
            │  发出请求    │
            └──────┬──────┘
                   │
                   ▼
          ┌───────────────┐
          │  抛出异常了吗  │
          └───────┬───────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   ┌─────────┐         ┌──────────────┐
   │ 可重试   │         │ 不可重试      │
   │ 429/5xx │         │ 400/401/403  │
   │ 超时/网络│         │ /404/422     │
   └────┬────┘         └──────┬───────┘
        │                     │
        ▼                     ▼
  ┌────────────┐        ┌──────────┐
  │ 指数退避+抖动错峰│    │ 直接抛出  │
  └─────┬──────┘        │ 或修参数  │
        │               └──────────┘
        ▼
  ┌─────────────┐   是   ┌──────────┐
  │ 次数 < 上限？├───────→│  重试     │
  └──────┬──────┘        └──────────┘
         │ 否
         ▼
  ┌──────────────┐
  │ 抛"重试耗尽"  │
  └──────────────┘
```

**关键规则：**

| 分类       | 异常类型                                      | 处理                              |
| :--------- | :-------------------------------------------- | :-------------------------------- |
| ✅ 可重试   | 429、5xx、APIConnectionError、APITimeoutError | 指数退避 + 抖动错峰，重试直到上限 |
| ❌ 不可重试 | 400、401、403、404、422                       | 直接抛出或修参数，绝不重试        |

##### 关键控制参数

在 OpenAI Python SDK 中，**`max_retries`** 和 **`timeout`** 是两个用于控制**请求容错**和**响应等待**的核心参数。

```python
llm_client = OpenAI(
	max_retries=3 # 默认值：2。最多自动重试 3 次
    timeout=30.0 # 最长等待 30s
)
```

> 这两个参数通常需要配合使用，一个控制“等待多久”，一个控制“重试几次”。
>
> 常见的实践：
>
> - 设置 `timeout=30.0`（30秒）和 `max_retries=3`（最多重试3次）
>
> 既能快速失败，又能充分利用自动重试的机制来保障成功率。

###### `max_retries` 自动重试次数

核心定义：在与 LLM API 通信交互过程中，遇到了**某些特定、可恢复的临时性错误**时，OpenAI SDK **自动重试请求的最大次数**。

核心作用：**提高** LLM API **请求**的**最终成功率**，**避免**因为临时的网络抖动、服务端过载导致**程序失败**，**提高 Agent 系统容错率**。

- **默认值**：**2 次**。即总共会尝试 1 次原始请求 + 2 次重试 = 3 次。
- **触发的错误类型**：
  - **网络连接问题** (`APIConnectionError`)
  - **HTTP 408 请求超时** (`RequestTimeoutError`)
  - **HTTP 409 资源冲突** (`ConflictError`)
  - **HTTP 429 请求过频** (`RateLimitError`)
  - **HTTP 5xx 服务端内部错误** (`InternalServerError`)

```python
from openai import OpenAI

# 1. 通用设置：所有请求最多重试 5 次
client = OpenAI(
    max_retries=5,
)

# 2. 禁用重试：设置为 0
client = OpenAI(
    max_retries=0,
)

# 3. 单次请求覆盖：只针对这一次请求重试 3 次
client.with_options(max_retries=3).chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello!"}],
)
```

###### `timeout` 请求的 “最长等待时长”

核心定义：在 OpenAI SDK **放弃之前**，愿意为一个**请求等待的最长时间**。一旦**超时**，OpenAI SDK 会抛出一个 **`APITimoutError` 异常**。

- **默认值**：**10 分钟**。这个时间很长，对于大多数需要快速响应的 Agent 或应用来说，通常需要**调低**。

```python
from openai import OpenAI
import httpx

# 1. 通用设置：所有请求默认等待 20 秒
client = OpenAI(
    timeout=20.0,
)

# 2. 精细控制：分别设置连接、读取、写入等不同阶段的超时
client = OpenAI(
    timeout=httpx.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)

# 3. 单次请求覆盖：只对这一次请求设置 5 秒超时
client.with_options(timeout=5.0).chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello!"}],
)
```

> **注意**：当**一个请求因超时而失败**时，如果**开启了 `max_retries` 自动重试**，该**超时请求仍然会被重试**。

##### 代码示例

###### 1. 基础版：SDK 自动重试 + 手动分层捕获

```python
import openai
from openai import OpenAI

max_retries: 3 # SDK 内置 HTTP 重试，默认 2 次，自动处理 408/409/429/5xx + 连接错误

timeout: # 单次请求超时（秒），可选 openai.Timeout(connect, read, write, total)

client = OpenAI(
      api_key="sk-...",
      max_retries=3,
      timeout=30.0,
  )

try:
    resp = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": "你好"}],
    )
except openai.BadRequestError as e:
    print(f"参数错误，不重试：{e}")
except openai.RateLimitError as e:
    print(f"限流，退避重试：{e}")
except openai.APITimeoutError as e:
    print(f"超时，重试：{e}")
except openai.APIError as e:          # 其它非 2xx 兜底
    print(f"API 错误 {e.status_code}: {e}")
```

###### 2. 手动重试版：指数退避 + 抖动错峰（可控）

```python
import random
import time
import openai
from openai import OpenAI

client = OpenAI(timeout=30.0)


def call_with_retry(
    fn,
    *,
    max_attempts: int = 5,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
):
    """对可重试错误做指数退避重试；对确定性错误直接抛出。"""
    for attempt in range(max_attempts):
        try:
            return fn()
        except (
            openai.RateLimitError,  # 429
            openai.InternalServerError,  # 5xx
            openai.APITimeoutError,  # 超时
            openai.APIConnectionError,  # 连接
        ) as e:
            if attempt == max_attempts - 1:
                raise

            # 指数退避 + 抖动错峰
            delay = min(
                base_delay * (2**attempt) + random.uniform(0, 0.5),
                max_delay,
            )
            print(
                f"[retry {attempt + 1}/{max_attempts}] {type(e).__name__}, {delay:.1f}s 后重试"
            )

            time.sleep(delay)
        except (
            openai.BadRequestError,
            openai.AuthenticationError,
            openai.PermissionDeniedError,
            openai.NotFoundError,
        ):
            raise  # 确定性错误，重试无意义，直接抛
```

###### 3. 结合 Function Calling 的完整循环（重试 + 工具执行 + `finish_reason`）

```python
import json
import random
import time
import openai
from openai import OpenAI

client = OpenAI(max_retries=3, timeout=30.0)


def get_weather(location: str, unit: str = "celsius") -> dict:
    # 真实业务函数，可能抛异常
    return {"location": location, "temp": 22, "unit": unit}


tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询某地天气",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {"type": "string"},
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]},
                },
                "required": ["location"],
            },
        },
    }
]


def call_with_retry(
    fn,
    *,
    max_attempts: int = 5,
    base_delay: float = 1.0,
    max_delay: float = 60.0,
):
    """对可重试错误做指数退避重试；对确定性错误直接抛出。"""
    for attempt in range(max_attempts):
        try:
            return fn()
        except (
            openai.RateLimitError,  # 429
            openai.InternalServerError,  # 5xx
            openai.APITimeoutError,  # 超时
            openai.APIConnectionError,  # 连接
        ) as e:
            if attempt == max_attempts - 1:
                raise

            # 指数退避 + 抖动错峰
            delay = min(
                base_delay * (2**attempt) + random.uniform(0, 0.5),
                max_delay,
            )
            print(
                f"[retry {attempt + 1}/{max_attempts}] {type(e).__name__}, {delay:.1f}s 后重试"
            )

            time.sleep(delay)
        except (
            openai.BadRequestError,
            openai.AuthenticationError,
            openai.PermissionDeniedError,
            openai.NotFoundError,
        ):
            raise  # 确定性错误，重试无意义，直接抛


def run_agent(user_msg: str, max_iterations: int = 5) -> str:
    messages = [{"role": "user", "content": user_msg}]

    for _ in range(max_iterations):  # 断路器：工具循环上限
        resp = call_with_retry(
            lambda: client.chat.completions.create(
                model="gpt-4o",
                messages=messages,
                tools=tools,
            )
        )
        choice = resp.choices[0]

        if choice.finish_reason != "tool_calls":  # 循环终止信号
            return choice.message.content or ""

        # 并行/多个工具调用：部分失败不整体崩溃
        for tool_call in choice.message.tool_calls:
            try:
                args = json.loads(tool_call.function.arguments)
                result = get_weather(**args)
                content = json.dumps(result, ensure_ascii=False)
            except Exception as e:
                # 脱敏后回传，不传 Traceback

                content = f"Error: {str(e)}"
                messages.append(
                    {
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": content,
                    }
                )

        return "系统处理超时，请稍后再试。"  # 优雅降级
```

### 汇总案例

```python
import json
import random
import time
import httpx
import openai
from openai import OpenAI
from pydantic import BaseModel, Field, ValidationError

# ── L0/L1：客户端 + Schema 防御 ──────────────────────────────
client = OpenAI(max_retries=3, timeout=30.0)


class GetWeatherArgs(BaseModel):
    location: str = Field(..., description="城市名，如 Paris")
    unit: str = Field("celsius", pattern="^(celsius|fahrenheit)$")


tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "查询指定城市的天气",
            "strict": True,  # L1 最强防御
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "城市名，如 Paris"},
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]},
                },
                "required": ["location"],
                "additionalProperties": False,
            },
        },
    }
]


# ── HTTP 层：类型化异常 + 退避重试 ───────────────────────────
def call_with_retry(fn, max_attempts=3, base_delay=1.0):
    for attempt in range(max_attempts):
        try:
            return fn()
        except (
            openai.RateLimitError,
            openai.InternalServerError,
            openai.APITimeoutError,
            openai.APIConnectionError,
        ):
            if attempt == max_attempts - 1:
                raise
            time.sleep(min(base_delay * 2**attempt + random.uniform(0, 0.5), 60)) # 指数退避
        except (
            openai.BadRequestError,
            openai.AuthenticationError,
            openai.PermissionDeniedError,
            openai.NotFoundError,
        ):
            raise  # 确定性错误，不重试


# ── L4：真实函数执行（含超时 + 降级） ────────────────────────
def get_weather(location: str, unit: str) -> dict:
    try:
        r = httpx.get(f"https://api.weather.example/{location}", timeout=3.0)
        r.raise_for_status()
        return {"status": "success", "data": r.json()}
    except httpx.TimeoutException:
        return {"status": "error", "message": "外部服务超时"}
    except Exception:
        return {"status": "error", "message": "服务不可用"}


# ── 主循环：L3 校验 + 自我纠错 + 断路器 ───────────────────────
def run_agent(user_msg: str, max_iterations: int = 5) -> str:
    messages = [{"role": "user", "content": user_msg}]

    for _ in range(max_iterations):  # L3 断路器
        resp = call_with_retry(
            lambda: client.chat.completions.create(
                model="gpt-4o", messages=messages, tools=tools
            )
        )

        choice = resp.choices[0]
        if choice.finish_reason != "tool_calls":  # 循环终止信号
            return choice.message.content or ""

        for tool_call in choice.message.tool_calls:
            # L2：解析 arguments
            try:
                raw_args = json.loads(tool_call.function.arguments)
            except json.JSONDecodeError:
                messages.append(
                    {
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": "Error: arguments 非法 JSON，请重新生成",
                    }
                )
                continue

            # L3：语义校验
            try:
                args = GetWeatherArgs.model_validate(raw_args)
            except ValidationError as e:
                messages.append(
                    {
                        "role": "tool",
                        "tool_call_id": tool_call.id,
                        "content": f"Error: 参数校验失败 {e}，请修正",
                    }
                )
                continue

            # L4：执行 + 异常转上下文
            result = get_weather(args.location, args.unit)
            messages.append(
                {
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": json.dumps(result, ensure_ascii=False),
                }
            )

    return "系统处理超时，请稍后再试。"  # 兜底降级为纯文本生成
```

#### 实操建议（避坑指南）

  1. **不要 “喂”** 给模型 Traceback 堆栈信息：**永远用 `"Error: 简短描述"` 开头**，不要带文件路径、Traceback 或敏感信息

  2. “格式错误” 与 “业务错误“ **一视同仁**：

     两者都通过 **`role: "tool"` 角色回传错误信息**，不存在"格式错误屏蔽、业务错误喂回"的分叉

  3. 利用**错误触发"安全模式"**：

     模型**连续收到 2 次"权限不足"错误**时，可硬编码**跳过工具，直接回复"该操作受限"（降级为纯文本生成）**——状态感知的短路过载

  4. 用 **`strict: True` 从源头减错**：能消除大部分输出的 JSON Schema 格式错误，让你把精力集中在业务错误上。

  5. 区分**两层重试**，别混为一谈：

     - **`max_retries`** 是 SDK 的 **HTTP 重试（针对 429/5xx）**
     - **工具调用的循环重试上限**要自己写 **`max_iterations`**

# 最小化 Agent 循环控制与架构编排设计

基于之前所学的 **多工具并行调用、串行链式思维**、**多轮反思（Self-Reflexion）、自我纠错 Loop（Self-Correction）**、**分层容错架构、API 重试循环策略...**，思考如何组织成一个最小化、完整的 Agent 方案。

## 前言：多轮反思 与 自我纠错 Loop 的区别

> [!NOTE]
>
> 这是非常容易混淆的一个点，**多轮反思** 与 **自我纠错** 核心本质都是**通过一个 `while` / `for` 循环**让 LLM **基于客户端回传的 Role 消息**进行**自我修正**。
>
> 但严格来说，**它们不是同一个概念**，而是 **“因果与包含”** 的关系。在 Agent 架构中：
>
> - **多轮反思（Self-Reflexion）**：是 **“思维与评估”** 的过程（**Cognitive Process 认知过程**）
> - **自我纠错 Loop（Self-Correction Loop）**：是 **“控制流程与动作”** 的闭环（**Execution Flow 执行过程**）

### 核心概念差异

1. **多轮反思（Self-Reflexion）**

   - 定位：指的是 **LLM 模型** 对**自身先前**的**思考过程、生成结果**和**环境反馈**（如报错信息、测试用例结果）进行**诊断、批判和分析**的**能力**

   - 特征：

     - 关注的是 **语言层面的诊断分析（Verbal Memory / Feedback 反馈）**

       例如：“*我刚才写的代码报错了 `IndexError`，原因是数组循环越界，下一次应该在 `for` 循环中检查 `len(arr) - 1`*”。

     - **反思的结果**通常作为 **“文本信息” 注入**到 LLM 模型 的 **上下文 Prompt** 或 **Episodic Memory 情节记忆** 中，**指导后续尝试**

2. **自我纠错 Loop（Self-Correction Loop）**

   - 定位：指的是在**代码层** 或 **工作流层**面搭建的 **控制循环结构**（如 `while/for` 循环、Graph Cycle 图回路）
   - 特征：
     - 关注的是 **控制流（Control Flow）**，即 **`生成（Generator）→ 验证（Validate）→ 触发重试（Retry）`**
     - 纠错的信号不一定来自 LLM 自身反思，也可以来自外部静态代码检查器（Linter）、单元测试（Unit Test）或硬编码规则（Rule-based Checker）

#### 两者的协同关系

在实际的大模型应用开发（如使用 LangGraph、AutoGen 或自研 Agent 引擎）中，**多轮反思（Self-Reflexion）**通常是**自我纠错 Loop（Self-Correction Loop）**的 **内部核心 “思考节点”**。

```css
+--------------------------------------------------------------------+
|                      Self-Correction Loop                          |
|                                                                    |
|  [尝试生成] ---> [验证/测试] ---> 失败?                             |
|                           |                                        |
|                           v                                        |
|                 [ Self-Reflexion (反思节点) ]                        |
|                           |  - 分析失败原因                          |
|                           |  - 生成优化策略 (Reflective Text)      |
|                           v                                        |
|                     [重新生成/修正]                                  |
+--------------------------------------------------------------------+
```

- **没有 多轮反思（Self-Reflexion）的 自我纠错（Self-Correction）**：

  模型在循环中不断盲目重试（如纯靠概率重新 Sampling，或者直接把 Traceback 简单拼接后让 LLM 重新生成），容易产生“原地打转”或重蹈覆辙的问题。

- **带 多轮反思（Self-Reflexion） 的 自我纠错（Self-Correction）**：

  在循环中加入显式的诊断分析节点，使每一次重试都建立在前一次“汲取教训”的基础上，大幅提升闭环的成功收敛率。  

> [!IMPORTANT]
>
> 关键认知：在**原生 Function Calling** 里，模型通过 **`tool_calls` 驱动"思考→行动→观察→反思"（ReAct 微循环）**，每次看到 **`role: tool` 结果**其实就是**一轮反思**，也就是说 **反思（Self-Reflexion）**在简单场景中，LLM 其实已经**隐式内置**了。
>
> 什么时候需要 **显式多轮反思（Reflexion）**？
>
> | 场景                                            | 需要显式反思吗                                 |
> | :---------------------------------------------- | :--------------------------------------------- |
> | 查工具 → 回结果 → 回答（function calling 典型） | ❌ 不需要，反思内建在任务层                     |
> | 代码生成后要自测、不及格重写                    | ✅ 需要（但用单元测试做 Evaluator，别用大模型） |
> | 多阶段 Plan-Replan 流程                         | ✅ 需要                                         |
> | 多 Agent 编排                                   | ✅ 需要                                         |
>
> **Evaluator （评估者 Agent）成本控制（外层反思的隐藏成本）**：
>
> | Evaluator 类型                       | 适用场景             | 成本         |
> | :----------------------------------- | :------------------- | :----------- |
> | 单元测试 / 规则校验                  | 代码生成、结构化输出 | 几乎为 0     |
> | 小模型 critic（GPT-4o-mini / Haiku） | 语义评估             | 便宜         |
> | 同模型自我评估                       | 简单场景             | 与主模型同价 |

## 核心概论

> [!IMPORTANT]
>
> **核心目标：**
>
> ​	**多轮反思 Loop（Self-Reflection）、自我纠错 Loop（Self-Correction）和重试 Loop（Retry）** 在代码层面都是一个 **`while`/`for` 循环**。在组织代码过程中，如果不管控，它们会互相嵌套成**“混沌循环”**，轻则浪费Token，重则死循环烧爆钱包。
>
> ​	针对这个问题，业界成熟的解决思路不是“去掉循环”，而是基于它们的**核心分责不同**，通过使用 **“分层隔离 + 刚性边界”** 的原则控制，**组织多层循环编排**，让其**在各自领域中发挥作用**，最终**组织、编排**成一个最小化、完整的 Agent。

在 Agent 架构设计中，**多轮反思（Self-Reflection）、自我纠错（Self-Correction）与重试策略（Retry Policy）** 的核心难点不是“怎么让它循环起来”，而是**“怎么优雅地让它停止，且不把 Token 上下文挤爆”**。

- **关键认知：**

  这三者在**控制流**上有明显的**职责分层**。

  **三个 `while` / `for` 循环**不是并列需要纠结的问题，而是**嵌套在不同层级，各管一段**。搞清**"谁套在谁外面"**，就不乱

以下是构建高可用 Loop 的设计方案与生产环境落地工程实践：

### 核心原则

| 原则           | 含义                                                         |
| :------------- | :----------------------------------------------------------- |
| **分层隔离**   | **不同循环在不同层级，各管一段，绝不混在同一个 `while` 里**  |
| **刚性边界**   | **每层的 `while` 循环** 都设有一个**独立计数器（断路器）**，**循环终止靠硬计数**，不靠 LLM 自己说"我好了" |
| **成功即退出** | 只要**"推进了"**就**退出本层循环**，只有**"失败"才继续**     |
| **上下文精简** | **失败重试**只留**"错误教训"**，**不叠加**完整失败过程，**防止 Token 上下文挤爆** |

### 分层隔离—循环控制架构总览

#### 分层概念

核心要点：**不要**把 “网络报错重试”、“逻辑推理反思”、“自我纠错” 三种循环都**“嵌套” 式地混在同一个 `while` 大循环中**，必须将 **Loop 拆分成三层**，每层**只负责一种循环逻辑**：

- **第一层（最外层）：工作流级反思（Reflexion）—应对任务偏离**

  - **职责**：检查 **`current_answer` 当前结果**是否满足 **`user_question` 用户原始意图**，不满足则**修改** Plan 计划

    - 策略：**最大反思轮次 `max_reflections` = 2~3 轮**。

      因为 LLM 的反思存在**"过度批判"**倾向，**超过 2 轮**往往开始**把对的改成错的**。

    - 机制：

      **独立 Evaluator / Critic 检查者节点**产生**结构化反馈（`is_pass: bool, feedback: str`）**，附带**当前上下文回传 LLM**

    - **上下文压缩：不叠加完整失败过程，只追加"错误教训"**：

      ```python
      f"""
      【系统提醒】上轮回答不完整，改进建议：{suggestion}\n请据此补充，若工具无法提供所需数据，明确说明限制即可，不要编造。
      """
      ```

      详情：[多轮自我反思（Self-Reflexion）](#多轮自我反思（Self-Reflexion）)

- **第二次（中间层）：工具级纠错（Self-Correction）—应对工具执行与格式异常**

   - 职责：**工具返回错误、JSON 解析失败、参数格式不匹配**，Agent **根据报错调整入参**

    - 策略：

      ​	**刚性次数（工具调用的循环重试上限）限制 `max_iterations = 3~5`**。

      ​	每次纠错**必须携带上一次的错误日志**，且**入参必须发生实质性变化**（**字符串对比，连续两次相同则终止循环**）。

    - 机制：把**“脱敏”**后的**错误信息（`role: tool, content: 'Error: ...'`）塞回 LLM**，让其针对格式/参数微调**修正**

      > 注意：
      >
      > ​	JSON 解析错误属于本层（塞回 LLM 重新生成），不属于重试层——指数退避重试同样的请求，模型大概率还是输出同样的非法 JSON。

      详情：[自我纠错 Loop（Self-Correction Loop / Reflection）](#自我纠错 Loop（Self-Correction Loop / Reflection）)

- **第三层（最内层）：网络级重试（Retry）—— 应对环境故障**

  - 职责：**HTTP 超时、Rate Limit (429)、5xx 服务端异常**

  - 策略：

    **指数退避 + 抖动错峰（Jitter）**，**最多 `max_retries = 3` 次（OpenAI SDK 最大自动重试次数）**

  - 机制：不经过 LLM，**由 HTTP 客户端 / OpenAI SDK 直接拦截处理**，纯确定性，**不涉及业务逻辑**

    详情：[L4：HTTP层—唯一抛 “异常” 的地方](#HTTP 层—唯一 “抛异常” 的地方（Retry 重试策略）)

> **不同层级循环—不同分工—平级架设在同一个 `while True` 问答循环中（代码层面），数据流向则是逐层嵌套传递反馈**。

#### 分层架构设计

```css
  ┌──────────────────────────────────────────────────────────┐
  │ 第 0 层（最外）：会话循环                                  │
  │   while True: 用户说一句 → run_task() 跑一次任务           │
  │   终止：用户 exit / 超出 max_steps 总步数上限（15左右）      │
  │   计数器：max_steps /（用户说了算）                        │
  └────────────────────────────┬─────────────────────────────┘
                               ▼ 每次用户输入
  ┌──────────────────────────────────────────────────────────┐
  │ 第 1 层（可选）：多轮语义反思循环（显式 Reflexion）          │
  │   for i in range(max_reflections):                        │
  │     Actor 跑任务 → Evaluator 评估 → 不合格就带"错误教训"重做 │
  │   终止：评估通过 / 达到 max_reflections（2~3）               │
  │   计数器：max_reflections                                  │
  └────────────────────────────┬─────────────────────────────┘
                               ▼ 每次任务执行
  ┌──────────────────────────────────────────────────────────┐
  │ 第 2 层（中间）：Agent 任务循环（工具往返 + 自我纠错）        │
  │   for i in range(max_iterations):                        │
  │     resp = call_api(...)  ← 内含第 3 层（网络重试策略）     │
  │     if finish_reason != "tool_calls": break              │
  │     执行工具 → 回传结果（含错误）                           │
  │   终止：finish_reason == stop / 达到 max_iterations       │
  │   计数器：max_iterations（如 8）                          │
  └────────────────────────────┬─────────────────────────────┘
                               ▼ 每次 API 调用
  ┌──────────────────────────────────────────────────────────┐
  │ 第 3 层（最内）：HTTP层-网络重试循环（确定性，不经过 LLM）    │
  │   for attempt in range(max_retries):                     │
  │     try: return client.chat.completions.create(...)      │
  │     except 可重试: 指数退避 sleep → 继续                   │
  │     except 不可重试: raise                                │
  │   终止：成功 / 重试耗尽 / 不可重试错误                      │
  │   计数器：max_retries（如 3）                             │
  └──────────────────────────────────────────────────────────┘
```

<img src="media/最小化Agent架构设计-分层任务处理系统架构.jpg" style="zoom:60%;" />

关键认知：

  - 第 2 层（任务循环）已经**内建**了**反思**——在**原生 Function Calling** 里，模型通过 **`tool_calls` 驱动"思考→行动→观察→反思"（ReAct 微循环）**，每次看到 **`role: tool` 结果**其实就是**一轮反思**。90% 的场景**不需要**第 1 层的**显式反思循环**。

  - 第 3 层（网络重试）不经过 LLM——它是**确定性**的**错误，没必要重试（无意义）**，**喂给 LLM** 纯属**浪费 Token**。

    | 分类                                   | 判断依据                                                     | 策略                                                  |
    | :------------------------------------- | :----------------------------------------------------------- | :---------------------------------------------------- |
    | **确定性错误**（4xx 里除 429、409 外） | 问题出在**请求方**（参数/权限/资源不存在），**服务端根本不会处理** | **不重试**——重试一万次结果一样，只会浪费 token 和成本 |
    | **暂时性错误**（429、5xx）             | 问题出在**服务端**，是**临时状态（过载/限流/重启）**         | **退避重试**——给服务端喘息时间                        |
    | **网络/超时错误**                      | 问题出在**链路层（断网/路由/延时）**                         | **重试**——链路层恢复后即成功                          |
    | **ConflictError（409）**               | 资源版本冲突，属于**业务状态而非请求错误**                   | **SDK 自动重试**——SDK 内部解决                        |

    > 一句话总结：**4xx 里除了 429 都是"你错了"（改自己），5xx 和网络错误是"它/网络暂时不行"（等一等）。**
    >
    > 详情：[L4：HTTP层—唯一抛 “异常” 的地方](#HTTP 层—唯一 “抛异常” 的地方（Retry 重试策略）)

##### 每层职责对照

| 层           | 职责                | 对象                    | 机制                          | 断路器              | 是否经过 LLM         |
| :----------- | :------------------ | :---------------------- | :---------------------------- | :------------------ | :------------------- |
| 会话         | 多轮对话            | 用户输入                | while                         | 用户 exit           | 是（每句跑一次任务） |
| 反思（可选） | 任务方向是否偏离    | 语义不合格              | Evaluator 评估 + 错误教训重做 | max_reflections=2~3 | 是                   |
| 任务         | 工具往返 + 自我纠错 | 工具执行、格式/语义修复 | role:tool 回传错误            | max_iterations=8    | 是（模型内建纠错）   |
| 重试         | 单次 API 调用       | 429/5xx/超时            | 指数退避 + 抖动错峰           | max_retries=3       | 否（确定性）         |

#### 关键设计要点

##### 一、每层的循环控制

1. **每层独立计数器（断路器 - 循环上限），绝不共用**：

   ```python
   max_reflections = 3     # 第 1 层：反思轮次
   max_iterations = 8     # 第 2 层：工具往返次数
   max_retries = 3        # 第 3 层：单次 API 调用的重试
   
   # 第 0 层：无上限（while True），用户说了算，输入 `exit` 即退出
   ```

2. **每层循环 -> "成功即退出"，只有"失败"才继续**

   ```python
   # 第 3 层：调用成功 → return（不 sleep、不重试）
   return client.chat.completions.create(...)
   
   # 第 2 层：finish_reason != tool_calls → return（任务完成）
   return message.content
   
   # 第 1 层：评估通过 → return（不重做）
   return result
   
   # 第 0 层：exit → break（用户退出）
   ```

3. **关掉 OpenAI SDK 内置 `max_retries` 重试，避免隐藏的嵌套重试**

   OpenAI SDK **默认 `max_retries=2`**，再**手写重试会变成： (1 原始 + 2 SDK) × (1 + 3 手写) = 12 次隐藏嵌套重试**

   只留一层：

   ```python
   client = OpenAI(max_retries=0, timeout=30.0)   # 关掉内置，用你自己的 call_api
   ```

4. **死循环防护：每层断路器 + 无进展才计数**

   | 层   | 断路器            | 兜底行为触发后的动作 |
   | :--- | :---------------- | :------------------- |
   | 重试 | `max_retries`     | 抛异常，向上传递     |
   | 任务 | `max_iterations`  | 返回兜底话术         |
   | 反思 | `max_reflections` | 返回当前最佳结果     |
   | 会话 | 用户 exit         | 退出进程             |

##### 二、全局异步超时控制

无论计数器怎么设，代码层面的循环都可能因为**LLM流式响应卡死而停不下来**。**一定要在异步任务外层包一层 `asyncio.timeout`**：

- 例如设置**总超时**为 **120秒**。
- **超时**后，后台任务会**抛出 `TimeoutError`**，由主线程**捕获**并**返回当前的中间结果（State Snapshot）**，确保**用户端永远有反馈（Feedback）**，而不是永远等待。

```python
def run():
    try:
        # async with asyncio.timeout(120) as result
        result = await asyncio.wait_for(
            call_llm_api(user_query), # LLM API 调用
            timeout=120.0  # 无论循环怎么跑，120秒必须停（仅限非流式输出）
        )
        
        return result.choices[0].message.content
    except TimeError:
        return "错误：请求超时，请稍后再试。"
```

##### 三、上下文管理（防止 Token 挤爆）

**多轮自我纠错 Self-Correction Loop** 最**忌讳**把**每次失败的完整对话无限叠加**，这会导致 **Token 上下文窗口快速爆满**并**干扰模型注意力**。

正确做法是：**不叠加完整失败过程，“只留错误教训”（精简的反思建议）**

- **滑动窗口与总结**：**保留原始 Prompt**，但对**中间失败的尝试**进行**Compact 压缩**

- **只留“错误教训”**：在进行**下一轮反思 Correction** 时，**剔除**中间冗长且无效的输出，仅**保留 “精简” 的反思建议**：

  ```python
  # ❌ 坏：每轮失败都完整追加，上下文快速爆满
  messages.append({"role": "assistant", "content": 完整的失败输出})
  messages.append({"role": "user", "content": 完整的错误反馈})
  
  # ✅ 好：压缩成结构化"错误教训"
  messages.append({
      "role": "user",
      "content": f"【系统提醒】上轮回答不完整，改进建议：{suggestion}\n请据此补充，若工具无法提供所需数据，明确说明限制即可，不要编造。"
  })
  ```

##### 四、防语义校验死循环：振荡检测 / 入参变化检测

> [!NOTE]
>
> **为什么要做振荡检测？**
>
> ```python
> if last_args.get(name) == arguments:
>     return "Error: 参数与上次相同，请更换策略"
> ```
>
> **直觉理解：**
>
> - LLM 有时候会"犯傻"，同一个问题反复调用同一个工具、传同一组参数。
> - 比如问"北京天气"，LLM 调用 `get_weather("北京")`，拿到结果后又问"北京天气怎么样"，**又调用一次 `get_weather("北京")`**。
> - 第一次已经拿到结果了，第二次再调就是浪费钱（API 调用费 + Token 费）。
> - 这个检测就是："你上次刚用这组参数调过，这次别重复了，换点新东西。"

模型陷入**死循环**的典型信号是**“连续两轮做同样的事”**。两种检测手段：

1. **入参变化检测（工具层）：连续两次参数一样 = 空转**

   ```python
   # 多轮反思
   def run_with_reflection(user_question: str):
       ...
       for _ in range(max_reflections + 1):
           # 调用 LLM API 并生成回应
           current_answer = run_task(actor_messages)
           
           # 将当前用户提问与 LLM 回应进行评估
           eval_resopnse = evaluate_response(user_question, current_answer or "")
           ...
   
   # 自我纠错 Loop
   def run_task():
       ...
       for _ in range(max_iterations):
           ...
           response = call_llm_api()
           
           if response.finish_reason == 'tool_calls':
               if response.choice[0].message.tool_calls or []:
                   for tool_call in response.choice[0].message.tool_calls
                       # 调用工具执行
                       tool_result = execute_tool(tool_calls, last_args)
   
   # 工具执行层
   async def execute_tool(tool_call, last_args) -> str:
       """校验 + 执行 + 错误脱敏 + 入参变化检测。"""
   
       try:
           name = tool_call.function.name
   
           # 幻觉函数检测：LLM 输出中是否包含未注册的函数名
           if name not in TOOL_REGISTRY:
               return f"Error: 未定义函数 {name}"
   
           arguments = json.loads(tool_call.function.arguments)
   
           # 振荡检测：本次入参与上次相同，则拒绝执行
           if last_args.get(name) == arguments:
               return "Error: 参数与上次相同，请更换策略"
   
           last_args[name] = arguments
           # 按照 name 函数名，每次循环都记录下 tool_call.function.arguments LLM 生成的函数参数，用于下次纠错 Loop 时的入参校验
   
           return json.dumps(
               await asyncio.to_thread(TOOL_REGISTRY[name], **arguments),
               # "把同步函数丢到线程池执行"，不阻塞事件循环
               ensure_ascii=False,
           )
       except json.JSONDecodeError:
           # 参数解析失败（传参格式不对）
           return f"错误：参数解析失败：非法 JSON: {tool_call.function.arguments!r}，请重新生成。"
       except TypeError:
           # 参数不匹配（缺少必填参数、多了未知参数等）
           return f"错误：缺少或多了参数：非法 JSON: {tool_call.function.arguments!r}，请重新生成。"
   
       except Exception as e:  # noqa: BLE001
           # 其他所有错误
           return f"错误: 工具执行失败-{e!s}，请稍后重试。"
   ```

2. **报错振荡检测（纠错 Loop 层-工具执行）：连续两次报错一样 = 死循环**

   ```python
   def evaluate_with_oscillation(prev_error, new_error):
       if prev_error == new_error:                     # 或语义相似度 > 0.9
           raise RuntimeError("检测到死循环，终止并人工介入")
       return new_error
   ```

> **更稳健**的做法是用 **Embedding 算语义相似度**，而不是字符串相等——**模型换措辞但本质相同**的情况**很常见**。

#### 核心架构设计总结

**循环控制**的关键不是"循环起来"，而是**"分层 + 独立断路器 + 成功即退出 + 上下文精简" + 关 SDK 内置重试**。

三层循环按"谁套谁"从外到内分层：**反思（任务方向）→ 纠错（工具/格式）→ 重试（网络）**：

  - **最内层的 HTTP 网络重试**是确定性的，不经过 LLM参与判断，**`max_retries` 设定重试上限**，区分暂停性与确定性的**重试策略**

    - 区分可重试与不可重试：
      - ✅️ **暂时性 — 问题在 “服务端”（可重试）**：**指数退避重试针对 ` 429/5xx/网络超时` API 错误**
      - ✅️ **确定性错误 — 问题在“用户端”（不可重试、直接抛出异常）：除以上的其他网络错误**

    - ✅️ **指数退避 + 抖动错峰**：
      - **指数退避**：发起 API 重试请求时，**等待窗口随着每轮循环的指数增长 `i * 2`**，等待时间按 1s → 2s → 4s → 8s 指数增长，避免**固定频率猛打服务器**，造成服务器压力过大
      - **抖动错峰**：在指数等待窗口的基础之上，增加一个**随机数**，用于**再次动态扩大指数等待窗口**，防止同一时刻多个客户端都等 1s 后同时重试，形成**"惊群效应"**把服务端再次打挂。加个随机数，让**重试时间错开**。
      
      ```python
      base_delay = 1.0
      max_delay = 60.0
      
      try:
          response = await asyncio.wait_for(call_llm_api, timeout=120) # 非流式输出
      except (...) as e:
          # 可重试错误
          delay = min(base_delay * 2**attempt + random.uniform(0, 0.5), max_delay)
      
          # 同步等待
          # time.sleep(delay)
      
          # 异步等待
          await asyncio.sleep(delay)
      ```

  - **中间层任务循环（工具执行 + 状态自我纠错 Loop）**：

    ​	靠**原生 Function Calling 内建自我纠错**，**应用层**只写一个 **`max_iterations` 断路器**，把**工具错误/JSON 解析错误塞回 LLM 改参数**。

    - 自我纠错 Loop 层：

      - ✅️**全局异步任务超时控制** + **超时兜底**：防止某一轮自我纠错 Loop 循环一直跑个不停

      - ✅️ **`finish_reason` LLM 输出终止条件判断**：

        - **`tool_calls`：申请调用工具请求**

          方案：**解析并调用工具执行层 → 追加 `role:tool` 角色 + 工具执行结果注入 `messages` 对话上下文**  

        - **`length`**：**`max_tokens` 达到上限，输出消息被截断**。

          方案：**翻倍 `max_tokens` 重试**，被截断的残缺输出**不追加**至 `messages` 对话上下文，**防止** LLM 模型**上下文污染**

          > **continue 跳过本次循环，下一次循环**使用**更大**的 Token 上下文窗口输出

          ```python
          elif choice.finish_reason == "length":
              max_tokens *= 2
              continue
          
          # 注意这里的细节： 它没有把截断的回答追加到 messages 里，因为那是"残缺内容"，加了反而污染上下文。直接丢掉重来。
          ```

        - **`content_filter`**：输出内容被**安全策略拦截**，直接返回**预定纯文本（Feedback 反馈），不进入下一轮循环**

        - **`stop`：其他内容**，正常返回，**追加 `role:assistant` 角色 + 其他内容注入 `messages` 对话上下文**

      - ✅️ **降级兜底**：

        纠错 Loop 过程中，**超出了 `max_iterations` 断路器上限**，直接终止，**降级返回预设纯文本（Feedback 反馈）**

    - 工具解析执行层：

      - ✅️ **幻觉函数检测**：防止 LLM 生成一个**未注册**的函数名

      - ✅️ **幻觉参数检测**：防止 LLM 生成**非法 JSON Schema 参数**（通常情况下，**`strict` 严格模式能从源头避免**）

      - ✅️ **入参-振荡检测（性能优化）**：

        使用 `last_args` 集合**记录**每一次执行工具时的**入参校验**，若在**自我纠错 Loop** 过程中**两次解析的 `arguments` 入参都相同**则拒绝执行，防止 LLM **陷入 “认知死循环”，浪费 Token **。

        作用域：**单次执行工具任务时使用，作用于每轮纠错 Loop 后的入参-振荡检测**。
      
      - ✅️ **异常脱敏**：一旦**工具执行失败**（参数解析失败、缺少参数、工具调用失败...），不抛 Traceback 堆栈信息、API_KEY、用户信息... 等敏感数据，而是**降级转义**成 **“模型能理解、人类可读性高”** 的**以 `错误: 简要描述...` 开头**的**自然语言（语义化描述）**作为工具执行结果**回传**给 LLM，实现 **“自我纠错 Loop”** 的**闭环**，不会让整个流程崩溃。

  - **Critic 评估者（负责评估回答）—显式多轮反思层（Self-Reflexion）**— “可选"外挂：

    - ✅️**消息队列隔离（上下文污染防护）**：

      - **独立 Critic 评估者（只负责评估，不负责回答）**→ 独立上下文 → 生成一条反思评估建议 注入 到 Actor 执行者的上下文中
      - **Actor 执行者（只负责回答）** → 独立上下文
      
      只在**"任务完成后要评估重做"**时才加，*<Critic 评估者>* 使用**单独的对话上下文**发起 LLM 请求，且 **Evaluator 用单测/小模型**而非大模型，每一轮反思都将**反思建议注入**到 *<Actor 执行者>* 模型的 **`messages` 对话上下文消息队列**中，让其**基于 Critic 评估者给出的【反思建议】生成更好的回答**，再**继续反思**，直到满意（*`score >= 80`、超出循环上限*）为止。
      
      设定 **`max_reflections` 反思循环上限**，防止死循环。
    
    - ✅️**Critic 评估者 Agent 的 User Prompt 设计**：
    
      - 明确**评估准则**
    
      - **明确告知 Agent 能力边界** — 防止评估者模型陷入 **“认知死循环”**（用户提了个 Agent 没有的能力，但还是一直反思，导致 LLM 基于反思建议的输出回答越来越差）
    
      - **限制输出边界**：要求 LLM 返回一个 JSON 结构（**`{score 本轮 LLM 回答评分, suggestion 评估回答的反思建议}`**）
    
      - 采用 **“打分制”**：
    
        只有**超过 `score >= 80` 分数**的 **Actor 执行者回答（Assistant）**才算满意，可以返回，**否则继续反思**
    
      - **降级兜底**：
    
        ​    防止 LLM 模型**没严格遵守 `response_format={"type": "json_object"}`（兼容性存疑）**，返回的**不是合法 JSON**，`json.loads` 抛异常会把整个反思流程打崩；
    
        ​    可以 `try-except` 返回一个 **`{"score": 80, "suggestion": "无法解析评估结果"}`** 的**兜底策略**，直接回传给 LLM 作为反思建议，让其**知道无法评估它的本轮回答**。
    
    
    - ✅️**早停策略（性能优化）**：
    
      ​    采用 **“打分制”**，当**两次反思建议相同**时，代表**用户提问涉及到了 Agent 能力边界**，直接**返回历史评分最高的回答**，无需再进行下一轮反思，能**有效防止无效循环，减少 Token 消耗**。
    
    
    - ✅️**上下文压缩，防止膨胀**：
    
      ​    反馈未通过时，每一轮 **Critic 评估者给出的反思建议都以 `role:'user'` 身份注入到 Actor 执行者的 `messages` 对话上下文**中，且**只留"错误教训"（反思建议）**，防 Token 上下文空间被挤爆
    
    
    - ✅️**反思上限触顶**：若**超出 `max_reflections` 反思循环上限**，返回**历史最优回答**
    
    
    - ✅️**降级兜底**：若 Critic 评估者模型处理问题出错，则采用 “降级兜底策略”：
    
      - 要么返回**历史最优回答**，或返回**预设纯文本回答（Feedback 反馈）**

  - **最外层会话交给 用户 — Actor 执行者（负责回答）**：

    - 一个 **固定条件的 `while/for` 循环，设定 `max_steps` 总循环次数上限**
    - 维护一套 **`messages` — Actor 执行者对话历史上下文**：
      - System Prompt 提示词原则：*Few-shot 少样例提示，划定 Agent 能力边界、工作流程、注意事项...*

> [!NOTE]
>
> **全程三个独立断路器硬兜底：最外层的 `max_steps` 总循环次数上限、全局异步超时**
>
> ```python
> # 最外层：单词对话最多 15 轮输出，防止 Token 上下文爆满
> max_steps = 15
> current_step = 0
> 
> while current_step < max_steps: 	
>     current_step += 1
>     ...
>     
> 	for cycle in range(max_reflections + 1):  # 外层（多轮反思）：最多 3 次反思
>         ...
> 		for _ in range(max_iterations):      # 中间层（自我纠错 Loop）：最多 10 次工具调用循环
>             ...
> 			for _ in range(max_retries) : 	# 最内层（重试策略）：最多 3 次 LLM API 重试
> 				...
>                 response = llm.chat.completions.create(...)
> ```

###### 分层降级兜底总结

| 层级   | 断路器            | 触发条件          | 结果         |
| :----- | :---------------- | :---------------- | :----------- |
| 重试层 | `max_retries`     | 网络错误重复出现  | 抛异常给上层 |
| 纠错层 | `max_iterations`  | 工具反复报错/截断 | 降级兜底     |
| 反思层 | `max_reflections` | 评分始终不达标    | 返回历史最优 |
| 会话层 | `max_steps`       | 对话轮次过多      | 强制终止     |

把 Agent 当作**"一个可能会犯错的函数"**，而不是"全知全能的神"——**循环的终止权永远握在工程代码手里**。

## 最小化单 Agent 案例

### 基本四层循环容错架构

核心骨架：**问 → 干活 → 再问 → 再干活 → 直到满意或没次数了。**

```css
┌─────────────────────────────────────────────────────────┐
│  第一层：反复问 LLM "你要不要用工具？"                 │
│  └─ 直到 LLM 说"我不需要工具了" 或 达到次数上限        │
├─────────────────────────────────────────────────────────┤
│  第二层：如果 LLM 说要工具，就执行，把结果塞回对话      │
│  └─ 执行前：检查参数对不对、有没有重复调用              │
│  └─ 执行时：用线程池跑同步函数，不卡死主流程            │
├─────────────────────────────────────────────────────────┤
│  第三层（可选）：叫另一个 LLM 来评估回答质量            │
│  └─ 不满意就塞一条"改进建议"回去，让第一层重新跑        │
└─────────────────────────────────────────────────────────┘
```

#### 核心架构

```css
+---------------------------------------------------------------------------------------------------+
|                           最外层：会话交互层 (Actor 执行者)                                          |
|  * 断路器 1：max_steps (如 15 轮)    * 维护 Actor messages 上下文    * System Prompt (划定能力边界)   |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
|                           外层：显式多轮反思层 (Self-Reflexion) [可选]                               |
|  * 断路器 2：max_reflections (如 3 次)                                                              |
|                                                                                                    |
|    +-----------------------------------------------------------------------------------------+     |
|    |                      中间层：自我纠错 Loop (Tool & Format Self-Correction)                 |    |
|    |  * 断路器 3：max_iterations (如 10 次)    * 全局异步超时控制 (Timeout)                      |    |
|    |                                                                                          |    |
|    |    +-------------------------------------------------------------------------------+     |    |
|    |    |                   最内层：网络重试层 (Exponential Backoff & Jitter)              |    |    |
|    |    |  * 断路器 4：max_retries (如 3 次)    * 关闭 SDK 自动重试                         |    |    |
|    |    |  * 确定性逻辑，不经过 LLM                                                        |    |    |
|    |    |                                                                                |    |    |
|    |    |     [发起 asyncio.wait_for(call_llm_api) 请求]                                  |    |    |
|    |    |                           |                                                    |    |    |
|    |    |                           v                                                    |    |    |
|    |    |                   是否发生 API 异常 ?                                           |    |    |
|    |    |                   /               \                                            |    |    |
|    |    |                 (是)              (否)                                         |    |    |
|    |    |                 /                   \                                          |    |    |
|    |    |        异常类型判定 ?                 ========> [返回 LLM Response] -------------+    |    |
|    |    |        /          \                                                             |   |    |
|    |    |    (暂时性错误)   (确定性错误)                                                     |   |    |
|    |    |    429/5xx/超时   4xx/用户端错误                                                  |   |    |
|    |    |         |          |                                                            |   |    |
|    |    |         v          v                                                            |   |    |
|    |    |   指数退避+抖动  直接抛出异常                                                      |   |    |
|    |    |  await sleep() (中断/崩溃)                                                       |   |    |
|    |    |         |                                                                       |   |    |
|    |    |         +---> (未超上限) -> 重新尝试请求                                          |   |    |
|    |    |         |                                                                       |   |    |
|    |    |         +---> (超 max_retries) -> 抛出异常/兜底                                   |   |    |
|    |    +-------------------------------------------------------------------------------+ |    |    |
|    |                                                                                      |    |    |
|    |                                      <-----------------------------------------------+    |    |
|    |                                      |                                                    |    |
|    |                                      v                                                    |    |
|    |                        检查 finish_reason 终止条件                                         |    |
|    |                       /          |            \                                           |    |
|    |              ("tool_calls")   ("length")   ("content_filter") / ("stop")                  |    |
|    |                     /            |              \                                         |    |
|    |                    v             v               v                                        |    |
|    |            工具解析与执行层   max_tokens *= 2   直接拦截/正常输出                             |    |
|    |            +--------------+   丢弃残缺输出       注入 messages                              |    |
|    |            | * 幻觉函数检测 |   continue 重试                                               |    |
|    |            | * 幻觉参数检测 |                                                              |    |
|    |            | * 入参振荡检测 |                                                              |    |
|    |            |   (拒绝重复入参)|                                                             |    |
|    |            | * 异常语义化转义|                                                             |    |
|    |            |   (无堆栈/敏感) |                                                             |    |
|    |            +--------------+                                                               |    |
|    |                   |                                                                       |    |
|    |                   +---> 结果追加为 role:tool -> 注入 messages                               |    |
|    |                   |                                                                       |    |
|    |                   +---> 超出 max_iterations / 振荡检测 -> 触发降级 (返回预设文本 Feedback)    |    |
|    +-------------------------------------------------------------------------------------------+ |   |
|                                                  |                                                   |
|                                                  v                                                   |
|                                    评估是否开启 Critic 外挂 ?                                          |
|                                      /               \                                               |
|                                    (否)              (是)                                            |
|                                     /                 \                                              |
|                                    v                   v                                             |
|                             直接返回本轮回答       独立 Critic 评估者 Agent                             |
|                                                   * 隔离消息队列 & 单测/小模型                         |
|                                                   * 输出规范 JSON: {score, suggestion}               |
|                                                   * JSON 解析失败兜底 (假定 80 分)                     |
|                                                                |                                     |
|                                                                v                                     |
|                                                     评估分支判断                                      |
|                                                     /          \                                     |
|                                       (score >= 80              (score < 80                          |
|                                        或 建议相同早停)          且 未超 max_reflections)              |
|                                              /                    \                                  |
|                                             v                      v                                 |
|                                      返回最优回答           注入反思建议 (role:user)                    |
|                                                             压缩上下文 (仅保留教训)                    |
|                                                             触发 Actor 重新生成                       |
|                                                                    |                                 |
|                                                             (超上限) -> 返回历史最高分回答              |
+---------------------------------------------------------------------------------------------------+---+
                                                  |
                                                  v
                                     检查 current_step < max_steps
                                      /                       \
                                   (未超)                    (已满)
                                    /                           \
                           进入下一轮用户交互             终止会话，触发最外层兜底
```

![](media/最小化 Agent — 四套循环控制的 Agent 系统架构.jpg)

#### 整体业务逻辑

##### 数据流向

```css
actor_messages 对话历史上下文消息队列—逐层透传：

用户输入：actor_messages →「会话交互层」→「多轮反思 Loop 层」→「自我纠错 Loop 层」→ 「LLM API 调用重试层」
																			| 返回：
																			| 	LLM Response 回应 /
																			↓	Feedback 降级纯文本
输出给用户：LLM Response/Feedback 降级纯文本 ←「会话交互层」←「多轮反思 Loop 层」←「自我纠错 Loop 层」
```

![](media/最小化 Agent-四层架构-数据流向图.png)

##### 分层分工

1. **最外层：会话交互层**—负责**控制**整个 Agent 的 **Agentic Loop 对话交互循环（`max_steps <= 15`）**

   > [!NOTE]
   >
   > **数据流向**：
   >
   > - **向上输出👆**：【目标：用户视角】
   >
   >   **接收 LLM Response 回答** 来自 ←「多轮反思 Loop 层」←「自我纠错 Loop 层」←「LLM API 调用重试层」
   >
   > - 👇**向下传递 `actor_messages` 对话历史上下文**给「多轮反思 Loop 层」

   核心目标：维护一个 **`actor_messages` 执行者 Agent** 的**对话历史上下文消息队列**（System Prompt 系统提示词 +  User Prompt 用户输入提示词）。

2. **外层：多轮反思 Loop 层（Self-Reflection）**— 负责控制**每一轮纠错后**的 **LLM Response 回应**是否足够**满意**

   > [!NOTE]
   >
   > **数据流向：**
   >
   > - **接收来自**「会话交互层」的 **`actor_messages` 对话上下文**，并**向下传递** 给「自我纠错 Loop 层」
   > - 最终**向上输出**👆：**纠错后**的 **LLM API Response 回应** | **Feedback 降级纯文本**

   核心目标：**接收并解析**来自下层的「自我纠错 Loop 层」返回的 **LLM API Response 回应**，使用一个 **`max_reflections` 断路器**控制**反思 Loop 循环次数上限（2~3次）**，防止程序**一直反思、输出越改越差**。

   核心要点：

   ​	采用**双 Agent（Critic 评估者- Actor 执行者）架构**，针对 Actor 执行者（自我纠错 Loop 层）返回的 LLM API Response 回应进行**独立评估其 `assistant` 回答**是否**满足 User Prompt 用户提问需求、意图是否一致** 或 有什么需要补充的地方...。

   > [!IMPORTANT]
   >
   > **反思策略：**
   >
   > 1. **在 `max_reflections` 反思次数内**，对 LLM API Response Assistant 回答质量进行 **Critic 评估**，采用**打分制度**，若**评估结果是 本轮 LLM 返回的 `assistant` 回答"需要优化"（`score < 80`）**
   > 2. 则**创建**一个**以 `role:'user'` 身份注入**一个 **“反思建议” 追加**到 **`actor_messages` Actor 执行者的对话上下文中**
   > 3. 将**附带 “反思建议”** 的 `actor_message` 对话上下文【**逐层回传**】给**【自我纠错 Loop 层】→ 【LLM API 重试层】→ 重新生成一次回答**
   > 4. 怎么**结束反思循环**？
   >    1. 直到**满足（`score >= 80`）** → **返回最优回答（Best-of-N）**
   >    2. **超过 `max_reflections` 次数上限** → **降级生成纯文本回答（降级兜底 Feedback）**。 

   ```css
   [用户提问]
      │
      ▼
   ┌──────────────────────────────┐
   │  执行者 (Actor)               │◄────────┐
   │  1. 调用工具/更新解答           │         │
   └──────────────┬───────────────┘         │ 重新补充执行
                  │ 传递 (问题 + 当前回答)    │ (附带反思建议)
                  ▼                         │
   ┌──────────────────────────────┐         │
   │  评估者 (Critic)              │         │
   │  判断是否完整满足用户需求?       ├─────────┘
   └──────────────┬───────────────┘  未通过 (PASS = False)
                  │ 通过 (PASS = True)
                  ▼
             [最终输出给用户]
   ```

   核心机制：采用 **“打分制度”**，进行 **2~3 轮次**的反思

   1. **消息队列隔离**：Critic 评估者 与 Actor 执行者 采用**不同**的独立对话上下文，防止**上下文污染**

   2. **独立 Prompt 设计与维护**：明确**评估准则、Agent 能力边界、输出边界限制**

   3. 使用一个独立的 LLM 小模型：

      ​	**结合 User Prompt 用户提问需求**对**本轮 LLM API Response 输出的回应**进行 **“质量打分评估”**，最终生成一个 JSON 结构（`{score,suggestion}`）

   4. **打分制选取最优**、开始 **反思 Loop 循环**：

      1. **`score >= 80`**：评估者认为-LLM API Response **回答满意**、终止反思、**返回最优回答**
      2. **`score < 80`**：评估者认为-LLM API Response **回答不满意**（可能缺少部分答案）、以 **`role:user` 身份注入 `suggestion` 反思建议**，并**追加**到 Actor 执行者的 **`actor_messages` 对话上下文**中，让其根据 **“反思建议” 重新生成一个回答**（`max_reflections` +1）

   防御机制（**Best-of-N** 历史最优回答）：

   1. 若反思过程中，LLM 模型**没严格遵守 `response_format={"type": "json_object"}`（兼容性存疑）**，则返回一个 `score=80` 的反思建议（“错误信息”），让 Actor 执行者知道**本轮评估无效**，直接返回**历史最优回答**

   2. 若 LLM Response 返回的是一个 **以 `"错误："` 开头的回应**，则**直接返回，跳过 Critic 评估**

   3. **反思建议振荡检测-早停策略**：

      若**本轮次反思建议与上轮相同 → 卡在 Agent 能力边界，无需再反思**，终止省掉第 3 轮 → 直接返回**历史最优回答**

   4. 若**超出 `max_reflections` 上限**，则**强制终止 “反思”（大概率是 User Prompt 问题）**，直接**降级兜底**返回**历史最优回答**给上层的**「会话交互层」**

3. **中间层：自我纠错 Loop（Self-Correction）+ Agent 任务工具执行**— 负责**解析**每一次 LLM API 输出的 **Response 回应**

   > [!NOTE]
   >
   > **数据流向**：
   >
   > - **接收来自**「多轮反思 Loop 层」的 **`actor_messages` 对话上下文**，并**向下传递** 给「LLM API 调用重试层」
   > - 最终**向上输出**👆：**纠错后**的 **LLM API Response 回应** | **Feedback 降级纯文本**

   核心目标：**接收并解析**来自下层的「LLM API 调用重试层」返回的 **LLM API Response 回应**，使用一个 **`max_iterations` 断路器**控制**纠错 Loop 循环次数上限（8~10次）**，防止程序一直纠错。

   核心机制：主要是针对**工具执行结果回传、`max_tokens` 输出截断**等情况做**纠错 Loop 循环**，让 **LLM 重新生成回应**

   防御机制：

   1. 使用一个 **`asyncio.wait_for()`** 控制最内层 LLM API 调用的**超时控制**，防止程序一直**等待**

   2. **解析** LLM API Response 回应，根据 **`finish_reason`** 字段**判断**其终止条件，选择**不同的处理方式**：

      - **`tool_calls`：申请调用工具请求**

        方案：**解析并调用工具执行层 → 追加 `role:tool` 角色 + 工具执行结果注入 `messages` 对话上下文** → **包含 `错误：...` 错误信息** → 尝试**纠错重试**（**`max_iterations +1`**）。

        > [!IMPORTANT]
        >
        > **Tool Use 工具执行层**：
        >
        > 1. **追加之前的 `assistant` 消息到 `actor_messages` 对话上下文**中，**回传**工具执行结果时让 LLM 模型知道 **“之前发生了什么”**
        >
        > 2. 循环遍历 `choices[0].message.tool_calls`，**逐个调用本地工具**
        >
        > 3. **解析 `tool_call` 字段** — LLM 模型生成的工具函数调用申请对象：
        >
        >    - **幻觉函数检测**：防止 LLM 生成**未注册**的函数名
        >    - **入参-振荡检测**：防止**两次纠错 Loop 后传入的参数相同**，**无效纠错**，LLM 模型陷入了 **“认知死循环”**
        >    - **幻觉参数检测**：防止 LLM 生成**非法 JSON Schema**
        >    - **语义校验**：通过 **Pydantic 模型**约束来覆盖 **`strict` 严格模式无法覆盖到的缺口**（数值边界、正则...）
        >    - **工具执行失败**（任务原因）
        >
        >    以上检测手段所抛出的**异常信息**全都**脱敏、降级转义**为 **`"错误: 【简要描述】...”` 开头**的**纯文本语义化描述**，作为**工具执行结果**回传给 LLM API **重试纠错**，进入**下一轮纠错 Loop 循环**
        >
        > 4. 将 **`content: 工具执行结果` + `tool_call_id`**，以 **`role:tool` 角色**追加到 `actor_messages` 对话上下文中，在**下一轮 `max_iterations` 纠错 Loop 循环**时**回传**给下层的「LLM API 调用重试层」
        >
        > 5. 「LLM API 调用重试层」接收到 **`assistant` + `tool` 消息**后，根据 `content` 和 `tool_call_id` 判断**工具执行结果是否有效**：
        >
        >    1. **无效：重试**，并进入**下一轮 纠错 Loop 循环**
        >    2. **有效**：直接返回**正常的 `assistant` 结果**，纠错 Loop 循环**结束**
        >
        > 以上纠错 Loop 循环**最多 8~10次**，也就是 **Agent 工具任务结果**最多可以被**调整修正 8~10次**。

      - **`length`：超出 `max_tokens` 单次输出上限**，Token 被**截断**，尝试**纠错重试**（**`max_iterations` + 1**）

        方案：**翻倍 `max_tokens` 重试**，被截断的残缺输出**不追加**至 `messages` 对话上下文，**防止** LLM 模型**上下文污染**

        > **continue 跳过本次循环，下一次循环**使用**更大**的 Token 上下文窗口输出，同时设置最大上限，防止无限扩容
        >
        > ```python
        > MAX_TOKENS_LIMIT = 1024 # 基础容量
        > 
        > for _ in range(max_iterations):
        >     response = call_llm_api(max_tokens) # 调用 LLM API
        >     
        >     if response.finish_reason == 'length':
        >     	max_tokens = min(max_tokens * 2, 8192)  # 设个上限，防止无限翻倍
        >     	continue
        >     elif response.finish_reason == 'stop':
        >         # 一旦请求正常完成，则重置 max_tokens 为默认值，防止后续调用时，max_tokens 过大，浪费了输出 Token 配额。
        >         max_tokens = self.MAX_TOKENS_LIMIT
        > ```

      - **`content_filter`**：输出内容被 LLM 安全策略过滤 → 终止，不纠错重试，**直接返回结果**

      - **`stop`**：正常结束，不纠错重试，**追加 `assistant` 回应**到 **`actor_messages` 对话历史上下文**中，并**返回结果**

   3. 一旦**超过 `max_iterations` 上限**，强制终止，直接**降级返回纯文本（Feedback）**

4. **最内层：LLM API 调用重试层** — 负责**接收**从「会话交互层」→「多轮反思 Loop 层」→「自我纠错 Loop 层」**逐层透传进来**的 Prompt，并发送 LLM API 调用

   > [!NOTE]
   >
   > **数据流向**：
   >
   > - **接收来自**「自我纠错 Loop 层」的 **`actor_messages` 对话上下文**，发起请求，**向上返回** LLM API Response 回应

   核心目标：关闭 OpenAI SDK 的自动重试机制，采用由一个 **`max_retries` 断路器**来 **“手动”** 控制重试循环策略。

   防御机制：使用 **`try-except` 捕获**判断 **HTTP 请求层**是否发生**异常错误**，并根据**异常类型**区分 **“可重试”** 或 **“不可重试”** 错误，从而选择不同的策略。

   - **✅️ 正常输出👆**：将 LLM API Response **返回**给**上层**的**「自我纠错 Loop 层」**进行**解析**

   - ❌️ 错误处理机制：

     1. **⚠️可重试（服务端 “临时错误”）**— 尝试 “重新发起一次 LLM API 调用请求” — **`max_retries` +1**

        - **指数退避 + 抖动错峰** 策略：给定一个**等待重试指数时长 + 随机数**，动态扩大等待窗口，防止同一时刻大量客户端发起重试请求，形成 “惊群效应”，造成服务端**雪崩级联崩溃**

     2. **❌️抛出异常**：

        - 不可重试异常类型（用户端 “问题”）— 除 429/409/5xx/网络超时 之外的所有异常
        - 重试次数超出 `max_retries` 上限

        直接抛出异常，由**上层**的 **「自我纠错 Loop 层」**的 `try-except` 接收**捕获**并**降级兜底**生成一段**纯文本的语义化描述**，防止程序崩溃，并将语义化描述直接**逐层向上返回**给**「多轮反思 Loop 层」→ 「会话交互层」→「用户」**

###### 核心结论

> [!IMPORTANT]
>
> > Agent 的本质其实就是 **分层隔离的循环嵌套循环（反思套纠错套重试）**，用 **“降级兜底” 防御工程**来保护程序不崩溃。
>
> 1. **Actor-Critic 反思闭环**（核心）
>
>    ```css
>    Actor 执行 → 得 current_answer → Critic 打分(0-100)
>      ├─ score ≥ 80            → 通过，返回当前
>      ├─ 达 max_reflections    → 回退 best_answer（历史最高分，而非最后一轮）
>      ├─ 建议 == 上一轮建议     → 早停，回退 best_answer
>      └─ 否则                   → suggestion 注入 actor_messages，重跑
>    ```
>
>    三个出口 + 一个继续，确保「要么进步、要么终止」，不会空转。
>
> 2. **工具调用-状态回传闭环**：
>
>    `finish_reason=="tool_calls"` → 把 **`assistant` 消息（含 `tool_calls`）append 进对话历史上下文** → 逐个执行工具 → **以 `role:"tool"` 回传结果** → 下一轮 LLM **据此生成最终回答**。
>
>    **状态回传**是让 LLM**「看到工具结果」**的关键。
>
> 3. **多层断路器 + 每层兜底**：
>
>    **最内层网络重试 4 次 → 中层任务循环 10 次 → 外层反思 3 轮 → 全局 120s 超时**。
>
>    每层都有 **`return 兜底文本`**，保证任何异常都不崩溃、不无限循环。
>
> 4. **工具执行层防御**：
>
>    按顺序：**幻觉函数检测 → JSON 解析（幻觉参数检测） → 振荡检测（两轮纠错后，同参数拒绝）→ 执行**；
>
>    每一类失败都返回**可读的错误文本回传给 LLM**，让它自行纠错，而不是让程序崩溃。
>
> 5. **score 分数驱动的「历史最优」**：`best_score` / `best_answer` 每轮比较取最高分，**达上限/早停**都回退到最优答案。
>
> ****
>
> 一句话概括：**用「嵌套循环分层 + 断路器」兜住可靠性，用「Actor-Critic + 反思 + 工具调用」提供能力，用「score 打分 + 历史最优回退 + 能力边界注入」保证反思是有效改进而非死循环。**

###### 断路器的设计与生产环境调优

在以上 4 层循环控制架构中：

**一次最外层的对话循环 =（3 次 自我反思 Loop）+（1 次 Critic 评估调用）+（8~10次 纠错 Loop）+（4次 API 重试 Loop）**= （1 * 4 * 10 * 4）总计最大 128 ~ 160 次，这意味着**每一轮对话 LLM API 调用次数最大可以达到 160 次！**

```css
每轮反思 = Actor 纠错（10 次 × 4 次重试）+ Critic 评估（1 次）
            = 40 + 1 = 41 次

  3 轮反思 = 41 × 3 ≈ 123 次
```

| 层级     | 循环名称            | 上限                                                         |
| :------- | :------------------ | :----------------------------------------------------------- |
| 外层     | 多轮反思 Loop       | `max_reflections` = 3 次                                     |
|          | Critic 反思 调用    | 1 次                                                         |
| 中层     | 自我纠错 Loop       | `max_iterations` = 10 次                                     |
| 内层     | API 调用重试 Loop   | `max_retries` = 3 次<br />（其实是 4 次，`range(max_retries + 1)` = 1 原始 + 3 重试） |
| **乘积** | **总 LLM 调用极值** | **123 次**                                                   |

**关键认知**— 123 次 LLM API 调用是一个**极值**，并不是每次都会这样，而是*每一次 LLM 回应都反思了3次，每次反思纠错了8~10次，每次纠错又重试了3次。*

而**每一层循环**的**短路器**的**核心目标**：通过这些**极值 + 降级兜底**的设计，**防止 LLM 一直循环调用**，导致**程序一直等待，影响用户体验。**

> [!IMPORTANT]
>
> **调优方案：**
>
> | 参数     | 之前设的值 | 生产常见值 | 差异                                         |
> | :------- | :--------- | :--------- | :------------------------------------------- |
> | 反思轮次 | 3          | 2          | 第 3 轮反思往往越改越差（你之前自己也说过）  |
> | 纠错次数 | 10         | 3~5        | 工具纠错 5 次搞不定，第 6 次大概率还是搞不定 |
> | 重试次数 | 3          | 3          | 合理                                         |
>
> 把这个极值**从 123 降到 ~40（2 × 5 × 4）**才是真正会**调优**的表现。

#### 代码示例

落地配置表：

| 循环类型                   | 断路器 & 上限         | 终止条件（硬指标）                                           |
| :------------------------- | :-------------------- | :----------------------------------------------------------- |
| 全局总步数（终极安全气囊） | `max_steps` = 15      | 达到即返回部分结果                                           |
| 语义反思（外层，可选）     | `max_reflexion` = 2~3 | 反思后未改实质内容，连续两次入参相同（语义相似度高），立即停 |
| 工具往返（任务层）         | `max_iterations` = 5  | finish_reason != tool_calls                                  |
| 网络重试（最内层）         | `max_retries` = 3     | 仅限 429/5xx/超时                                            |

```python
# -*- coding: utf-8 -*-

import asyncio
import json
import os
import random
import re
from typing import Any, cast

import openai
import requests
from openai import AsyncOpenAI
from openai.types.chat import ChatCompletionMessageParam, ChatCompletionToolParam
from tavily import TavilyClient

API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"
TAVILY_API_KEY = "tvly-dev-3qGoAZ-xxx"
os.environ["TAVILY_API_KEY"] = (
    "tvly-dev-3qGoAZ-xxx"
)

llm = AsyncOpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
    max_retries=0,  # 关掉 SDK 内置自动重试机制，选择 “手动重试”
    timeout=30.0,
)


# ── L4：真实函数执行层（含超时 + 降级） ────────────────────────
def get_weather(city: str) -> str:
    """
    外部工具：
    通过调用天气查询 API 获取指定城市的真实天气信息
    """

    # API 端点：请求 JSON 格式的数据（工具调用结果信息）
    url = f"https://wttr.in/{city}?format=j1"

    # TODO: 调用 API 获取天气信息
    try:
        # 1. 发起 HTTP 网络请求
        response = requests.get(url)

        # 2. 检查 HTTP 状态码是否为 200
        response.raise_for_status()

        # 3. 解析返回的 JSON 数据
        data = response.json()

        # 4. 提取天气信息
        current_condition = data["current_condition"][0]
        weather_desc = current_condition["weatherDesc"][0]["value"]
        temp_c = current_condition["temp_C"]

        if not current_condition:
            return f"错误：未获取到 {city} 的天气数据，请检查城市名称。"

        return f"当前 {city} 的天气是 {weather_desc}，温度为 {temp_c} 摄氏度。"
    except requests.exceptions.RequestException as e:
        # 处理网络错误（降级为纯文本生成，作为工具调用结果，以 'tool' 身份回传 LLM）
        return f"错误：查询天气时遇到网络问题 - {e!s}"

    except (KeyError, IndexError) as e:
        # 处理 API 返回的数据解析错误（降级为纯文本生成）
        return f"错误：解析天气数据失败，可能是城市名称无效 - {e!s}"


def get_attraction(city: str, weather: str) -> str:
    """
    外部工具：
    根据 city 城市 和 weather 天气，使用 Tavily Search API 搜索并返回优化后的景点推荐信息
    """

    # 1.从环境变量中读取 TAVILY 第三方服务的 API 密钥
    api_key = os.environ.get("TAVILY_API_KEY")
    if not api_key:
        return "错误:未配置TAVILY_API_KEY环境变量。"

    # 2. 初始化Tavily客户端
    tavily = TavilyClient(api_key)

    # 3. 构造一个精确的查询，发送给 Tavily Search API 识别并搜索
    query = f"'{city}' 在'{weather}'天气下最值得去的旅游景点推荐及理由"

    try:
        # 4. 调用 API，include_answer=True会返回一个综合性的回答
        response = tavily.search(query, search_depth="basic", include_answer=True)

        # 5. 直接使用 Travily API 返回的答案，它足够干净，几乎没有冗余信息
        if response.get("answer"):
            return response["answer"]  # 基于所有搜索结果的总结性回答

        # 6. 如果没有综合性回答，则格式化原始结果
        formatted_results = []
        for result in response.get("results", []):
            formatted_results.append(f"- {result['title']}: {result['description']}")

        if not formatted_results:
            return "错误: 未找到符合条件的旅游景点。"

        # 7. 返回自然语言结果信息（观察信息）
        return "根据搜索，为您找到如下信息：\n" + "\n".join(formatted_results)

    except Exception as e:
        return f"错误: 执行Tavily搜索时出现问题 - {e}"


# ── L1：客户端 + Schema 防御 ──────────────────────────────
# 可调用工具函数列表
TOOL_SPEC: list[ChatCompletionToolParam] = [
    # 工具1：查询天气（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "需要查询天气的城市名称。如：'北京'、'上海'等。",
                    }
                },
                "additionalProperties": False,
                "required": ["city"],
            },
        },
    },
    # 工具2：查询景点（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_attraction",
            "description": "根据 city 城市 和 weather 天气，使用 Tavily Search API 搜索并返回优化后的景点推荐信息。当用户提问'XX'天气下适合去哪里玩，'XX'天气下，该XX城市有什么景点推荐时，调用该工具。不支持查询非城市（如国家、星球）",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "需要查询天气的城市名称。如：'北京'、'上海'等。",
                    },
                    "weather": {
                        "type": "string",
                        "description": "需要查询的天气情况。如：'晴天'、'雨天'等。",
                    },
                },
                "additionalProperties": False,
                "required": ["city", "weather"],
            },
        },
    },
]

# 工具函数注册表
TOOL_REGISTRY = {
    "get_weather": get_weather,
    "get_attraction": get_attraction,
}


# ══════════ 第 3 层（最内）：网络重试（不经过 LLM，确定性）══════════
async def call_llm_api(
    messages: list[ChatCompletionMessageParam],
    tools: list[ChatCompletionToolParam],
    max_tokens: int = 1024,
    *,
    max_retries: int = 3,
    base_delay: float = 1.0,  # 指数退避的基数（每次等待时长会随着 max_retries 增量）
    # 等待时间按 1s → 2s → 4s → 8s 指数增长，避免固定频率猛打服务端，造成服务端压力过大
    max_delay: float = 60.0,
    # 抖动随机数，在 base_delay 上加一个抖动随机数，避免大量客户端同一时刻同时重试，形成"惊群效应"把服务端再次打挂。
):
    for attempt in range(max_retries + 1):
        # max_retries 断路器：最大手动重试循环次数 0,1,2,3 共 4 次
        try:
            response = await llm.chat.completions.create(
                model=MODEL, messages=messages, tools=tools, max_tokens=max_tokens
            )
            return response
        except (
            openai.RateLimitError,  # 429
            openai.InternalServerError,  # 5xx
            openai.APITimeoutError,  # 超时
            openai.APIConnectionError,  # 连接
        ) as e:
            # 可重试错误
            if attempt == max_retries:  # 最后一次失败才 raise
                raise  # 如果达到最大重试次数，则抛出异常

            # 指数退避 + 抖动错峰
            delay = min(base_delay * 2**attempt + random.uniform(0, 0.5), max_delay)
            print(
                f"[retry {attempt + 1}/{max_retries}] {type(e).__name__}, {delay:.1f}s 后重试"
            )
            await asyncio.sleep(delay)

        except (
            openai.BadRequestError,
            openai.AuthenticationError,
            openai.PermissionDeniedError,
            openai.NotFoundError,
        ):
            raise  # 确定性错误，重试无意义，直接抛出异常


# ══════════ 第 2 层（中间）：Agent 任务循环（自我纠错内建）══════════
async def run_task(
    messages: list[ChatCompletionMessageParam],
    tools: list[ChatCompletionToolParam],
    last_args: dict | None = None,  # 上一次从 LLM 输出中解析的工具调用参数
    *,
    max_tokens: int = 1024,
    max_iterations: int = 10,
):
    # max_iterations 断路器：自我纠错 Loop 最大 循环次数上限
    for _ in range(max_iterations):

        try:
            # 全局异步任务超时控制
            response = await asyncio.wait_for(
                call_llm_api(messages, tools),  # 内层重试
                timeout=120,  # 无论循环怎么跑，120秒必须停
            )
        except TimeoutError:
            return "系统处理超时，请稍后再试。"  # 兜底返回，不崩溃

        if response:
            choice = response.choices[0]

            # 表示有工具调用申请，继续：解析 tool_calls 并执行工具、回传结果（状态回传）
            if choice.finish_reason == "tool_calls":
                if choice.message.tool_calls:
                    # 添加之前的 assistant 对话历史上下文
                    messages.append(
                        cast(
                            ChatCompletionMessageParam,
                            choice.message.model_dump(exclude_none=True),
                        )
                    )

                    # 遍历并解析执行工具任务
                    for tool_call in choice.message.tool_calls or []:
                        # 工具执行层：含上次入参检测
                        tool_result = await execute_tool(tool_call, last_args)
                        messages.append(
                            {
                                "role": "tool",
                                "tool_call_id": tool_call.id,
                                "content": tool_result,
                            }
                        )

            elif choice.finish_reason == "length":
                # 超出 max_tokens 上限，Token 输出被截断 → 翻倍 max_tokens 后重试，避免答案被截断。
                max_tokens *= 2
                continue  # # 不 append，截断消息丢弃，不加入 messages 对话历史上下文中，重新发起请求
            elif choice.finish_reason == "content_filter":
                # 安全过滤 → 终止，不重试
                return "该请求被内容策略拦截。"
            else:  # stop
                # 在 stop 分支回传最终回复
                messages.append(
                    {"role": "assistant", "content": choice.message.content}
                )
                return choice.message.content  # 正常结束，返回内容

    return "系统处理超时，请稍后再试。"
    # 兜底：超过 max_iterations 上限，强制终止，降级返回纯文本（Feedback）


# 工具执行层
async def execute_tool(tool_call, last_args) -> str:
    """校验 + 执行 + 错误脱敏 + 入参变化检测。"""

    try:
        name = tool_call.function.name

        # 幻觉函数检测：LLM 输出中是否包含未注册的函数名
        if name not in TOOL_REGISTRY:
            return f"Error: 未定义函数 {name}"

        arguments = json.loads(tool_call.function.arguments)

        # 振荡检测：本次入参与上次相同，则拒绝执行
        if last_args.get(name) == arguments:
            return "Error: 参数与上次相同，请更换策略"

        last_args[name] = arguments
        # 按照 name 函数名，每次循环都记录下 tool_call.function.arguments LLM 生成的函数参数，用于下次纠错 Loop 时的入参校验

        return json.dumps(
            await asyncio.to_thread(TOOL_REGISTRY[name], **arguments),
            # "把同步函数丢到线程池执行"，不阻塞事件循环
            ensure_ascii=False,
        )
    except json.JSONDecodeError:
        # 参数解析失败（传参格式不对）
        return f"错误：参数解析失败：非法 JSON: {tool_call.function.arguments!r}，请重新生成。"
    except TypeError:
        # 参数不匹配（缺少必填参数、多了未知参数等）
        return f"错误：缺少或多了参数：非法 JSON: {tool_call.function.arguments!r}，请重新生成。"

    except Exception as e:  # noqa: BLE001
        # 其他所有错误
        return f"错误: 工具执行失败-{e!s}，请稍后重试。"


# ============================================================
# 独立的反思评估函数（Critic 多轮反思 Agent）
# ============================================================
async def evaluate_response(user_question: str, current_answer: str) -> dict:
    """评估者 Agent：
    单独发起一次 LLM 请求，评估 user_question 用户提问与 current_answer当前结果是否满意
    """

    # 1. 构建多轮反思代理的 System Prompt
    eval_prompt = f"""
        你是一个严格的解答审查员。请评估下面的"当前解答"是否已经完整、准确地回答了"用户问题"。

    【Agent 能力边界 —— 务必据此判断，不要要求超出边界的信息】
    - get_weather(city) 仅返回「实时天气现象 + 当前温度」两项，没有最高/最低气温、风力、
      湿度、降水概率、空气质量，也没有未来预报。
    - get_attraction(city, weather) 返回该城市在指定天气下的景点推荐。
    - 系统没有自动定位能力，无法自行获知用户所在城市。
    - 若用户问题本身缺少必要参数（城市、出行日期），而 Agent 已正确索要参数，
      即视为「已正确处理」，应判定 score >= 80。

    【用户问题】：{user_question}
    【当前解答】：{current_answer}

    请以标准的 JSON 格式返回结果，格式如下：
    {{
        "score": 0-100 的分数，表示满意度，超过或等于 80 分表示满意
        "suggestion": "如果满意填'无'；如果不满意，请指出具体还缺少什么信息，以及下一步应该调用什么工具或补充什么内容。"
    }}
        """

    # 2. 发起独立的 LLM 请求，并要求输出 JSON 格式
    response = await llm.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": eval_prompt}],  # 独立的对话历史上下文
        response_format={"type": "json_object"},  # 强制要求 JSON 结构化输出
    )

    # 评估结果：{ 'score': 55, 'suggestion': '反思建议...' }
    try:
        return json.loads(response.choices[0].message.content or "")
    except json.JSONDecodeError:
        # 兜底：防止 LLM 模型没严格遵守 response_format={"type": "json_object"}（兼容性存疑），返回的不是合法 JSON，json.loads 抛异常会把整个反思流程打崩。
        # 解决方案：使用正则表达式手动解析提取出 score 和 suggestion 并返回
        return {"score": 80, "suggestion": "无法解析评估结果"}


# score 反思得分解析函数
def parse_score(eval_result: dict, fallback: float) -> float:
    """从 Critic 返回里安全取出 score；缺失/非法时退化为传入的兜底值（长度近似）。"""

    raw = eval_result.get("score")
    try:
        return float(raw)
    except (TypeError, ValueError):
        return fallback


# ══════════ 第 1 层（可选）：语义反思（显式 Reflexion）══════════
async def run_with_reflections(
    user_question: str,
    actor_messages: list[ChatCompletionMessageParam],  # Actor 执行者对话历史上下文
    tools: list[ChatCompletionToolParam],
    max_reflections: int = 2,  # 断路器：最大反思循环上限
):
    """双 Agent 架构（`Actor-Critic` 模式--"旁观者评估"）
    独立运行的多轮反思 Agent，用于评估 LLM 的回答质量，并给出反馈

    实现过程：单独发起一次 LLM 请求，评估 user_question 用户提问与 current_answer 当前结果是否满意

    关键点：
    1. 将系统拆分为两个独立的 Agent 角色（可以用同一个 LLM 模型，但使用不同的 System Prompt 和 独立的 `message` 上下文消息队列）
    2. `Actor` 代理（当前 LLM 代理）只负责回答问题，不负责评估回答质量
    3. `Critic` 代理（独立的多轮反思代理）只负责评估回答质量，不负责回答问题

    核心机制：
    1. `Actor` 代理回答问题后，将问题和回答发送给 `Critic` 代理，`Critic` 代理评估后给出反馈
    2. `Actor` 代理根据 `Critic` 代理的反馈，调整自己的回答策略

    核心准则：
    1. 消息队列隔离
    2. 结构化输出约束：反思评估（Evaluator）阶段，使用 `response_format={"type": "json_object"}` 强制模型输出 JSON 格式
    3. 设置最大反思上限（Max Loops）：max_reflections 通常为 2~3 次，避免陷入无限循环

    评估准则：
    1. 评估通过/达到上限：直接输出 `current_answer` 并结束流程。
    2. 评估未通过：将 `suggestion` 包装为带有 `【系统提醒】` 标识的 `role: "user"` 消息注入消息上下文队列，重新触发 Step 2，指引下一轮补全。
    """

    best_score = float("-inf")  # 最高分记录器
    best_answer = None
    # 最好的回答：经过多轮反思对每一轮的建议进行 score 打分比较之后，得出的最好的回答
    prev_suggestion = None
    # 上一轮的建议，用于与当前轮次的建议比较是否相同，相同则直接返回，并截断循环，不再反思
    last_args = {}  # 记录上一轮 LLM 生成的函数参数，用于下次校验函数参数是否有效

    for cycle in range(max_reflections + 1):  # 最大反思循环上限，最多评估 3 轮
        print(f"\n🔄 --- 第 {cycle + 1} 轮执行/反思 ---")

        # 1. Actor 执行者根据它自己的上下文生成回答（可能触发工具调用）
        current_answer = await run_task(actor_messages, tools, last_args)
        print(f"🤖 LLM 回复：{current_answer}")

        # 💡 核心：触发 Critic 评估者-反思评估
        # 2. 每一轮都评估（含最后一轮），让最后一轮也能被正确打分纳入比较
        print("💡 正在评估解答质量...")
        eval_result = await evaluate_response(user_question, current_answer or "")

        # 每一轮 current_answer 回答的分数
        score = parse_score(eval_result, fallback=len(current_answer or ""))

        # 3. 按 score 得分更新历史最优（最高分、最好的回答）
        if score > best_score:
            best_score = score
            best_answer = current_answer

        # 💡 Critic 评估者 Agent 评估当前回答是否满意，并决定是否返回还是继续修改
        # 4. 若本轮 score 评分大于 80，代表：通过 → 直接返回当前轮次的反思回答
        if score >= 80:
            print("🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。")
            return current_answer

        # 5. 达上限 → 返回历史最高分（而非最后一轮），避免最后一轮改差了反而降级
        if cycle == max_reflections:
            print("⚠️ 已达到最大反思次数，输出历史最高分结果。")
            return best_answer or current_answer  # 回退最优，而非最后

        # 6. 早停：若本轮次反思建议与上轮相同 → 卡在 Agent 能力边界，无需再反思，终止省掉第 3 轮
        suggestion = eval_result.get("suggestion")
        print(f"❌ 评估未通过，反思建议：{suggestion}")

        # 作用：Critic 评估者连续两轮给同一建议（如都让"查未来预报"），就说明不是 Agent 没努力，而是能力边界，直接终止省掉第 3 轮。
        if suggestion and suggestion == prev_suggestion:
            # 这一轮建议与上一轮建议相同，则返回当前最好的回答，结束流程，而不继续反思
            return best_answer
        prev_suggestion = suggestion

        # 7. 上下文压缩：只注入 "反思建议"，不叠加完整失败
        actor_messages.append(
            {
                "role": "user",
                "content": f"【系统自动质量检测提醒】：你上轮的回答还不够完美。改进建议：{suggestion}\n请根据此建议继续补充查询或修正回答。若工具无法提供所需数据，明确说明限制即可，不要编造。",
            }
        )
        # 💡 反馈未通过，将 `suggestion` 包装为带有 `【系统提醒】` 标识的 `role: "user"` 消息注入消息上下文队列，重新触发 Step 2，指引下一轮补全。

    return best_answer or "系统处理超时，请稍后再试。"  # 理论不可达，兜底


# ══════════ 第 0 层（最外）：会话循环 ══════════
async def chat_loop():
    """会话循环：用户输入问题，LLM 生成回答，并不断迭代优化回答质量"""

    # 带 Few-Shot 少样例提示的 System Prompt 系统提示词，有助于帮助模型更好地理解任务与工具选择策略
    AGENT_SYSTEM_RPOMPT = """
    你是一个智能旅行助手。你的任务是分析用户的请求，并使用可用工具一步步地解决问题。

    # 可用工具：
    - `get_weather(city: str) -> str`：获取指定城市的实时天气信息。
    - `get_attraction(city: str, weather: str) -> str`：根据城市和天气搜索推荐的旅游景点。

    # 工作流程：
    1. 分析用户请求，提取关键词。
    2. 根据关键词选择合适的工具。
    3. 使用工具获取信息。
    4. 根据工具返回的信息，生成自然语言回复。

    # 注意：
    - 只用工具获取信息，不要直接回答用户的问题。
    - 如果用户请求中包含多个关键词，可以尝试使用多个工具。

    # 生成策略：
    - 用户明确问某地天气时 → 调用 get_weather。
    - 用户只是闲聊天气话题，没有指定地点 → 不要调用，直接追问地点。

    - 用户问的是历史气候常识 → 直接基于知识回答，不要调用。
    """

    # Actor 执行者对话历史上下文
    messages: list[ChatCompletionMessageParam] = [
        {
            "role": "system",
            "content": AGENT_SYSTEM_RPOMPT,
        }
    ]

    max_steps = 15
    # 最多执行 15 步，避免陷入无限循环

    current_step = 0
    while current_step < max_steps:
        current_step += 1

        # 1. 用户输入问题
        user_input = input("用户：")

        # 2. 退出循环条件
        if user_input.lower() in ["exit", "quit"]:
            break

        print(f"🔍 用户提问：{user_input}")

        # 3. Actor 执行者对话历史上下文
        messages.append({"role": "user", "content": user_input})

        # 4. LLM 生成回答
        answer = await run_with_reflections(user_input, messages, TOOL_SPEC)

        # 5. 输出回答
        print(f"🤖 助手：{answer}")


if __name__ == "__main__":
    asyncio.run(chat_loop())
```

### 单 Agent + 2 个 LLM 辅助模块

- 基于前面的 四层循环容错架构的 单 Agent 之上作出了改进（**一个主 Agent（Actor）+ 两个 LLM 辅助模块**）

#### 一、核心架构

##### 四层循环嵌套（从外到内）

**设计要点：**

1. **关注点分离**：每层专注解决一类问题
2. **渐进式容错**：从业务逻辑到基础设施层层保障
3. **质量内建**：通过Critic机制主动提升输出质量
4. **防御性设计**：所有循环都有上限，防止资源耗尽

```css
   ─────────────────────────────────────────────────────────┐
  │ 会话循环（chat_loop）      max_steps = 15                │
  │   用户输入 → 工具选择 → 反思 → 输出                       │
  └───────────────────────┬─────────────────────────────────┘
                          ▼
  ┌─────────────────────────────────────────────────────────┐
  │ 多轮反思循环（run_with_reflection）  max_reflections = 2 │
  │   Actor 生成 → Critic 打分 → 不满意注入建议重做           │
  │   Best-of-N 选最优 + 建议振荡早停                        │
  └───────────────────────┬─────────────────────────────────┘
                          ▼
  ┌─────────────────────────────────────────────────────────┐
  │ 自我纠错循环（run_task）        max_iterations = 10      │
  │   解析 finish_reason → tool_calls/stop/length 分支       │
  │   工具结果回传 → 模型自我修正                            │
  └───────────────────────┬─────────────────────────────────┘
                          ▼
  ┌─────────────────────────────────────────────────────────┐
  │ 网络重试循环（call_llm_api）     max_retries = 3         │
  │   可重试(429/5xx/超时) → 指数退避+抖动                   │
  │   不可重试(400等) → 直接抛出                             │
  └─────────────────────────────────────────────────────────┘
```

###### 1️⃣ **会话循环（`chat_loop`）** - 用户交互层

- **职责**：管理完整的用户-助手对话会话
- **上限**：15步，防止死循环
- **核心逻辑**：用户输入 → 工具选择 → 反思 → 输出
- **场景**：一次完整的问答/任务执行

###### 2️⃣ **多轮反思循环（`run_with_reflection`）** - 质量保证层

- **机制**：Actor生成 → Critic打分 → 不满意则注入建议重做
- **特色**：
  - Best-of-N选最优（生成多个候选取最佳）
  - 建议振荡早停（避免反复修改陷入死胡同）
- **上限**：2轮反思
- **价值**：提升输出质量，而非简单重试

###### 3️⃣ **自我纠错循环（`run_task`）** - 工具执行层

- **职责**：处理模型输出后的实际执行
- **分支逻辑**：
  - `tool_calls` → 调用外部工具并回传结果
  - `stop` → 正常结束
  - `length` → 长度超限处理
- **上限**：10次迭代
- **特点**：工具结果回传后模型可自我修正

###### 4️⃣ **网络重试循环（`call_llm_api`）** - 基础设施层

- **职责**：保障API调用的稳定性
- **重试策略**：
  - 可重试错误（429限流、5xx服务端错误、超时）→ 指数退避+抖动
  - 不可重试错误（400等客户端错误）→ 直接抛出
- **上限**：3次重试

###### 🔄层间协作流程

```css
用户输入
    ↓
[会话循环] 进入对话
    ↓
[多轮反思] Actor生成回答 → Critic打分 
    ↓ (合格)
[自我纠错] 执行工具调用/处理输出
    ↓ (需要API)
[网络重试] 稳定调用LLM API
    ↓
返回最终结果给用户
```

##### 双 Agent（Critic-Actor） + 辅助 Agent

| Agent                  | 职责             | 上下文                   | 输出                  |
| :--------------------- | :--------------- | :----------------------- | :-------------------- |
| **ActorAgent**         | 回答问题、调工具 | `actor_messages`（累积） | 自然语言回答          |
| **CriticAgent**        | 评估质量、给建议 | 每次独立的单轮 prompt    | `{score, suggestion}` |
| **ToolSelectionAgent** | 工具选择         | 独立的单轮 prompt        | 工具子集              |

> **核心设计原则**：**消息队列隔离**——**三个 Agent 各自独立上下文，互不污染**，这是双/多 Agent 架构的命门。

Actor-Critic 模式，业界有精确的对应：

  1. **Reflexion（反思模式）**：**Actor 生成 + Evaluator 评估 + 反馈重做**—— 目前实现的是**带 Best-of-N 的增强版**
  2. **Routing（路由）**：ToolSelectionAgent 就是**"路由"**的简化——**用一个 LLM 决定"这个请求走哪条路“**
  3. **LLM-as-a-Judge**：CriticAgent 就是**"用 LLM 当裁判"打分**。

###### 上下文管理策略差异

| 维度         | ActorAgent           | CriticAgent          | ToolSelectionAgent |
| :----------- | :------------------- | :------------------- | :----------------- |
| **有无记忆** | ✅ 有（累积历史消息） | ❌ 无（单轮独立）     | ❌ 无（单轮独立）   |
| **状态依赖** | 强依赖对话历史       | 仅依赖当前待评估内容 | 仅依赖当前任务描述 |
| **设计目的** | 维持对话连贯性       | 保持评估客观性       | 保持决策独立性     |

###### ToolSelection Agent 工具选择器

> **ToolSelection Agent 动态选择工具子集**—这是一个**独立**的**辅助 Agent**（性能优化手段）

核心目标：在**与 ActorAgent 正式对话之前**，根据 **User Prompt 用户提问** 与 **现有可调用的工具列表**，先**提前调用**一次 LLM API，让 LLM **识别用户的意图分类**，进而从可调用的工具列表中**过滤并动态加载**出与 User Prompt **用户问题相关的可调用工具子集**。

核心优势：*减少 Token 上下文窗口占用开销，提高 LLM API 的回答准确性*

适用场景：

- ✅️适用：当 Agent 工程中存在**多个可调用工具**时，推荐使用。

  核心目的：防止**大量工具注入**，导致 **Token 上下文无效占用过多，提前筛选工具子集能有效节省 Token 空间**，且可以根据**用户提问需求传入专用工具**，**提高** LLM 模型的**回答准确率**

- **❌️不适用**：**可调用工具列表很少（小于5个）**，那么不建议使用它，因为**额外调用 LLM API** 进行**用户意图识别**的**网络成本开销无法覆盖**动态加载工具子集所带来的 Token 上下文性能优化

  *（模型一般都是 几百K 甚至 1~2M 上下文窗口，几个工具输入的 Token 占用无所谓）*

> [!WARNING]
>
> **注意事项**：
>
> ​    一定要在【**会话交互层**】中维护，旨**在每轮与用户对话时，提取筛选工具子集**。
>
>    **千万不要**放在内层循环，否则每一轮LLM API 都调用一次工具选择 Agent，会**造成额外的极大无效网络开销**！

```python
# ============================================================
# 意图分类模块——独立的动态加载工具子集函数（ToolSelection Agent）-> 额外发起一次 LLM API 请求，建议使用一个小模型
# ============================================================
class ToolSelectionAgent:

    async def select_relevant_tools(
        self, llm_client: LLMClient, user_question: str
    ) -> list:
        """动态加载工具子集 Agent

        核心机制：当 Agent 工程中存在多个可调用工具时，根据用户问题，在调用 LLM API 生成回答之前，先使用 LLM API 进行意图识别分类，只动态加载与用户问题相关的工具子集，减少 Token 上下文窗口占用开销，提高 LLM API 的回答准确性。

        核心要点：意图识别 LLM 模块，采用 “独立上下文”，不与 Actor Agent 执行者的 LLM API 请求耦合，避免上下文污染，保证后者 LLM API 输出的回答质量

        @params llm_client: LLMClient 客户端实例
        @params user_question: 用户提问的问题
        """

        # 精简版 TOOL_SPEC - 节省 Token：仅包含 name 工具名称和 description 描述信息 [{name, description}...]
        tool_descriptions = [
            {
                "name": tool["function"]["name"],
                "description": tool["function"].get("description", ""),
            }
            for tool in TOOL_SPEC
        ]

        # 转化为可读性更高的有序列表（Markdown 格式），方便 LLM 阅读
        # 核心要点：用 Markdown 格式把工具列表传给 LLM，比 JSON 更节省 Token，更易理解。
        tool_descriptions_text = "\n".join(
            [f"- {t['name']}: {t['description']}" for t in tool_descriptions]
        )
        """
        - get_weather: ...
        - get_attraction: ...
        """

        tool_system_prompt = f"""
        你是一个智能工具选择器，请根据用户问题，判断并选择出最相关的工具子集。
        
        # 可调用工具列表：
        {tool_descriptions_text}
        
        # 输出准则：
        返回格式为 JSON 数组，每个元素为工具名称。工具名称必须为英文，且必须严格匹配以下工具列表中的名称。如果用户问题与所有工具均不相关，则返回空数组。
        
        请以标准的 JSON 格式返回结果，格式如下：
        {{
            tools: ["get_weather", "get_attraction"]
        }}
        """

        # 1. 发起 LLM API 请求
        try:
            response = await llm_client.client.chat.completions.create(
                model=llm_client.MODEL,
                messages=[
                    {"role": "system", "content": tool_system_prompt},
                    {"role": "user", "content": user_question},
                ],
                response_format={"type": "json_object"},
            )
        except Exception:  # noqa: BLE001
            return TOOL_SPEC  # 工具选择失败（API 调用网络问题） → 降级返回全部工具，防止程序崩溃

        # 2. 解析 LLM API Response，提取工具子集
        choice = response.choices[0]
        select_tools = []  # 筛选后的工具子集列表

        if choice.finish_reason == "stop":
            try:
                # 返回评估结果：{ 'tools': [...] }
                tool_select_result = json.loads(choice.message.content or "")

                if "tools" in tool_select_result:
                    tools_arr = (
                        tool_select_result["tools"] if tool_select_result else []
                    )

                    for tool in TOOL_SPEC:  # 遍历工具列表，筛选出用户问题相关的工具子集
                        if tool["function"]["name"] in tools_arr:
                            select_tools.append(tool)
                            # 如果存在工具名称匹配，则添加到筛选后的工具子集列表中
                else:
                    return TOOL_SPEC
            except json.JSONDecodeError:
                # 防止 LLM 模型没严格遵守 response_format={"type": "json_object"}（兼容性存疑），返回的不是合法 JSON
                return TOOL_SPEC  # 降级兜底：返回全部工具子集

        return select_tools  # 返回过滤后的工具子集


# ══════════ 第 0 层（最外）：会话循环 ══════════
async def chat_loop():
    """会话循环：用户输入问题，LLM 生成回答，并不断迭代优化回答质量"""

    # 带 Few-Shot 少样例提示的 System Prompt 系统提示词，有助于帮助模型更好地理解任务与工具选择策略
    AGENT_SYSTEM_RPOMPT = """..."""

    # Actor 执行者对话历史上下文
    actor_messages: list[ChatCompletionMessageParam] = [
        {
            "role": "system",
            "content": AGENT_SYSTEM_RPOMPT,
        }
    ]

    # 初始化 ActorAgent 执行者
    agent = ActorAgent()

    # 初始化单例 LLM Client 客户端
    llm_client = LLMClient()

    # 初始化 ToolSelectionAgent 工具选择器
    tool_selection_agent = ToolSelectionAgent()

    max_steps = 15  # 最多执行 15 轮对话，防止死循环

    for _ in range(max_steps):
        # 1. 用户输入问题
        user_input = input("用户：")

        # 2. 退出循环条件
        if user_input in ["exit", "quit"]:
            break

        print(f"🔍 用户提问：{user_input}")

        # 3. 追加用户输入到对话历史上下文
        actor_messages.append({"role": "user", "content": user_input})

        # 4. 先调用 LLM API 识别用户问题，动态加载工具子集
        selected_tools = await tool_selection_agent.select_relevant_tools(
            llm_client, user_input
        )

        # 5. LLM 生成回答（经过多轮反思 Loop ← 自我纠错 Loop ← LLM API 网络重试层）
        final_answer = await agent.run_with_reflection(
            llm_client, user_input, actor_messages, selected_tools
        )

        # 6. 输出回答
        print(f"🤖 助手：{final_answer}")
```

##### 架构认知：什么是多 Agent 编排？

严格来说，ToolSelectionAgent 和 CriticAgent 不是独立的 Agent，而是**用 LLM 实现的两个辅助函数**——它们：

  - 没有自己的工具集
  - 没有自己的记忆/状态
  - 不独立完成"任务"，只完成"子步骤"（挑工具 / 打分）

|                  | 多 LLM 调用                               | 多 Agent 编排                                         |
| :--------------- | :---------------------------------------- | ----------------------------------------------------- |
| **本质**         | 一个任务里多次调 LLM，每次不同角色/prompt | 多个独立 Agent 通过协调者动态协作                     |
| **当前案例代码** | ✅ 就是这个                                | ⚠️ 沾边，但不完整                                      |
| **典型例子**     | 反思、工具选择、摘要                      | LangGraph multi-agent、AutoGen GroupChat、CrewAI Crew |

**关键架构认知：一个主 Agent（Actor）+ 两个 LLM 辅助模块，靠固定流程串起来（工具选择 → Actor → Critic → 循环）**

- ToolSelectionAgent  →  路由（挑工具）      ← 辅助模块，不是独立 Agent
- ActorAgent          →  主 Agent（回答）     ← 唯一真正的 Agent
- CriticAgent         →  评估（打分）         ← 辅助模块，不是独立 Agent

> [!NOTE]
>
> **引言：什么是真正的多 Agent 编排？**
>
> 当需要以下场景时，才会升级到真正的多 Agent 编排：
>
> ```python
>   协调者 Agent（Orchestrator）
>      ├─→ 调研子 Agent（负责查资料）
>      ├─→ 分析子 Agent（负责分析）
>      ├─→ 写作子 Agent（负责输出）
>      └─→ 评审子 Agent（负责把关）—— 这些可以并行
> ```
>
> 即：**一个任务拆成多个独立子任务，多个 Agent 各自有完整能力（工具+记忆+角色），协调者动态调度，Agent 之间并行+通信**。
>
> | 差距             | 多 Agent 编排                                              | 现有案例代码                                        |
> | :--------------- | :--------------------------------------------------------- | :-------------------------------------------------- |
> | **动态协调**     | 协调者（Orchestrator）动态决定"现在派谁、派几个、怎么组合" | 流程写死在 `chat_loop` 里，固定顺序                 |
> | **Agent 间通信** | Agent 之间有显式的消息传递协议（双向对话）                 | Critic→Actor 的反馈是通过注入 user 消息模拟的，单向 |
> | **并行分工**     | 多个 Agent 并行处理不同子任务                              | Agent 串行（只有工具层是并行的）                    |
>
> 核心要点：**消息队列隔离**。
>
> ```css
> - ToolSelectionAgent：独立上下文，不污染 Actor
> - CriticAgent：独立上下文（messages=[{"role":"system",...}]）
> - ActorAgent：actor_messages 累积上下文
> ```
>
>  这三个 Agent 各自独立的消息队列，正是多 Agent 编排里的命门——上下文污染。

结言：这个案例是 **"单 Agent + 两个 LLM 辅助模块"** 的 **Actor-Critic 架构（多 Agent 经典实现之一，基础架构）**，踩到了多 Agent 的**边**（角色分离 + 消息隔离），但还不是业界说的"多 Agent 编排"（缺动态协调、Agent 通信、并行分工）。

#### 二、核心业务流程

##### 整体业务流程

```css
  ┌───────────────────────────────────────────────────────────────────────────────┐
  │                      第 0 层：会话交互层（chat_loop）                           │
  │   断路器①：max_steps = 15                                                      │
  │   维护 actor_messages 对话上下文 · System Prompt 划定能力边界 + Few-Shot         │
  └───────────────────────────────────┬───────────────────────────────────────────┘
                                      │ ① 用户输入 user_question
                                      ▼
  ┌───────────────────────────────────────────────────────────────────────────────┐
  │              辅助 Agent：工具选择层（ToolSelectionAgent）                       │
  │   独立 LLM 调用（建议小模型）· 独立上下文 · 失败兜底返回全部工具                    │
  │   用 Markdown 精简描述工具（省 Token）· 输出 JSON 工具子集                        │
  └───────────────────────────────────┬───────────────────────────────────────────┘
                                      │ ② selected_tools（过滤后的工具子集）
                                      ▼
  ┌───────────────────────────────────────────────────────────────────────────────┐
  │           第 1 层：多轮反思循环（run_with_reflection）【可选】                   │
  │   断路器②：max_reflections = 2（最多 3 轮）· Actor-Critic 双 Agent              │
  │                                                                               │
  │   ┌─────────────────────────────────────────────────────────────────────────┐ │
  │   │              第 2 层：自我纠错循环（run_task）                             │ │
  │   │   断路器③：max_iterations = 10 · 全局超时 asyncio.wait_for(180s)          │ │
  │   │   last_args 单次任务内初始化（入参振荡检测作用域）                          │ │
  │   │                                                                         │ │
  │   │   ┌───────────────────────────────────────────────────────────────────┐ │ │
  │   │   │          第 3 层：网络重试循环（call_llm_api）                       │ │ │
  │   │   │   断路器④：max_retries = 3（共 4 次尝试）· 关闭 SDK 自动重试          │ │ │
  │   │   │                                                                   │ │ │
  │   │   │   发起 LLM API 请求                                                │ │ │
  │   │   │        │                                                          │ │ │
  │   │   │        ▼                                                          │ │ │
  │   │   │   是否抛异常？ ─── 否 ───→ 返回 LLM Response ────────────┐          │ │ │
  │   │   │        │                                               │          │ │ │
  │   │   │       是                                               │          │ │ │
  │   │   │        ▼                                               │          │ │ │
  │   │   │   异常类型判定？                                        │          │ │ │
  │   │   │    ├─ 暂时性(429/5xx/超时/连接)                         │          │ │ │
  │   │   │    │     └─→ 指数退避 + 抖动错峰 → await sleep          │          │ │ │
  │   │   │    │           ├─ 未超 max_retries → 重新尝试 ──────────┤          │ │ │
  │   │   │    │           └─ 超限 → 抛出异常（交给上层兜底）         │          │ │ │
  │   │   │    └─ 确定性(4xx 用户端错误) → 直接抛出，不重试           │           │ │ │
  │   │   └───────────────────────────────────────────────────────────────────┘ │ │
  │   │                          │ 返回 Response                                 │ │
  │   │                          ▼                                              │ │
  │   │   检查 finish_reason 终止条件？                                          │ │
  │   │    ├─ "tool_calls" ──→ 进入工具解析与执行层                               │ │
  │   │    ├─ "length"     ──→ max_tokens *= 2（上限 8192）→ continue            │ │
  │   │    │                   （丢弃残缺输出，防上下文污染）                      │ │
  │   │    ├─ "content_filter" → 返回 ERROR_PREFIX 拦截文本                      │ │
  │   │    └─ "stop"       ──→ 追加 assistant → 重置 max_tokens → 返回回答       │ │
  │   │                                                                         │ │
  │   │   工具解析与执行层（execute_parallel_tools）                             │ │
  │   │   ┌─────────────────────────────────────────────────────────────┐      │ │
  │   │   │  四重防御（逐个 tool_call）：                                 │      │ │
  │   │   │   ① 幻觉函数检测：name ∉ TOOL_REGISTRY → 拒绝                 │      │ │
  │   │   │   ② 幻觉参数检测：json.loads 失败 → 拒绝                      │      │ │
  │   │   │   ③ 入参振荡检测：last_args[name] 相同 → 拒绝                 │      │ │
  │   │   │   ④ Pydantic 语义校验：补 strict 覆盖不了的正则/跨字段         │      │ │
  │   │   │                                                             │      │ │
  │   │   │  并行执行：asyncio.gather + asyncio.to_thread                │      │ │
  │   │   │    （支持部分成功 / 部分失败 / 全部成功）                       │      │ │
  │   │   │  错误脱敏：ERROR_PREFIX 纯文本，不传 Traceback/敏感信息        │       │ │
  │   │   └─────────────────────────────────────────────────────────────┘       │ │
  │   │                          │                                              │ │
  │   │                          ▼                                              │ │
  │   │   结果封装 role:tool + tool_call_id → 注入 messages → 下一轮纠错          │ │
  │   │                                                                         │ │
  │   │   超 max_iterations → 降级返回预设文本（ERROR_PREFIX）                     │ │
  │   └─────────────────────────────────────────────────────────────────────────┘ │
  │                          │ 获得 current_answer                                │
  │                          ▼                                                    │
  │   以 ERROR_PREFIX 开头？ ─── 是 ───→ 跳过 Critic，直接返回（错误短路）            │
  │                          │                                                    │
  │                          否                                                   │
  │                          ▼                                                    │
  │   独立 Critic 评估者 Agent（隔离消息队列 · 建议小模型/单测）                       │
  │   输出规范 JSON：{score, suggestion}（tool_choice="none" 禁工具）               │
  │   解析降级：json.loads → isinstance 检查 → 兜底（异常 50 分 / 解析失败 80 分）    │
  │                          │                                                    │
  │                          ▼                                                    │
  │   评估分支判断：                                                                │
  │    ├─ score >= 80 ───────────────────→ 通过，返回当前回答                       │
  │    ├─ 建议与上轮相同（振荡早停）──→ 能力边界，返回历史最优（Best-of-N）             │
  │    ├─ 超 max_reflections ────────→ 返回历史最高分（Best-of-N）                  │
  │    └─ 否则 → 注入反思建议(role:user) → 上下文压缩(仅留教训) → 重新反思纠错         │
  └───────────────────────────────────┬───────────────────────────────────────────┘
                                      │ ③ final_answer
                                      ▼
                         检查 current_step < max_steps
                           ├─ 未超 → 进入下一轮用户交互
                           └─ 已满 → 终止会话（最外层兜底）
```

> [!NOTE]
>
> 核心机制：
>
> - **四层循环嵌套（会话 → 反思 → 纠错 → 重试）**+ **两个横切 Agent（工具选择、Critic 评估）**，每一层都有**独立断路器**，每一个**失败分支**都有**降级兜底（Feedback 反馈）**
> - **数据（`actor_messages`）单向逐层透传，反馈（`role:tool / role:user`）逆向注入回传**

##### 防御性设计工程

| 环节               | 隐藏机制                                                   | 位置                                  |
| :----------------- | :--------------------------------------------------------- | :------------------------------------ |
| **工具选择**       | 独立上下文 + 失败兜底返回全部工具                          | `select_relevant_tools` 的 try/except |
| **振荡检测作用域** | `last_args` 在 `run_task` 单次任务内初始化，跨反思轮次重置 | 防"反思后合理重调"被误判              |
| **错误短路**       | `current_answer.startswith(ERROR_PREFIX)` 跳过 Critic      | 防"错误文本被当回答评估"              |
| **Best-of-N**      | `best_score`/`best_answer` 每轮比较，达上限返回最高分      | 防"越改越差反而降级"                  |
| **能力边界**       | Critic 评估者的 System Prompt 写死工具能力边界             | 防"要求超出能力的信息"逼 Actor 编造   |

这些隐藏机制体现了**防御性设计**哲学，每一条都在解决特定的边界问题：

| 机制             | 解决的问题                          | 如果不处理会怎样                       |
| :--------------- | :---------------------------------- | :------------------------------------- |
| **工具选择兜底** | 工具选择 Agent 可能解析失败或返回空 | 任务彻底卡死，无工具可用               |
| **振荡检测重置** | 反思后Actor可能合理调整参数         | 正常优化被误判为参数振荡，提前终止     |
| **错误短路**     | Actor执行出错返回错误文本           | Critic对错误信息打分，给出无意义的建议 |
| **Best-of-N**    | 反思轮次越多回答可能越差            | 最终输出比第一版还差，质量退化         |
| **能力边界写死** | Actor不知道Critic的评判标准         | 被迫编造数据满足Critic的高要求         |

#### 三、关键设计点

1. **分层断路器（防死循环的核心）**

   每一层**循环**都有**独立**的**计数器**，绝不共用：

   ```python
   max_steps = 15          # 会话层：最多 15 轮对话
   max_reflections = 2     # 反思层：最多 3 轮反思
   max_iterations = 10     # 纠错层：最多 10 次工具往返
   max_retries = 3         # 重试层：最多 4 次调用（1原始+3重试）
   ```

   > 设计意图：不是"相信模型会停"，而是"每一层都有硬天花板，任何一层失控都被自己的断路器截断"。
   >
   > 这是 Agent 工程最核心的认知——循环的终止权在工程代码手里，不在模型手里。

2. **多路早停（反思层的精细退出控制）**

   反思层不是简单的"到上限就停"，而是四路退出：

   ```python
   if score >= 80:                        # ① 满意 → 立即返回当前回答
   if cycle >= max_reflections:           # ② 到上限 → 返回历史最优（Best-of-N）
   if prev_suggestion == suggestion:      # ③ 建议重复 → Agent 能力边界早停
   # ④ 否则 → 注入建议，继续下一轮反思
   ```

   > 设计意图：LLM 反思有**"过度批判"**倾向（**越改越差**），所以用 **Best-of-N 记录历史最优**，用 **“两轮反思建议重复则早停”** 来检测 **"User Prompt 用户提问需求是否卡 在 Agent 能力边界"**。
   >
   > 这是把"反思"从"无限迭代"变成"受控搜索"。

3. **振荡检测（两个维度的防空转）**

   | 维度             | 位置                     | key               | 防什么                       |
   | :--------------- | :----------------------- | :---------------- | :--------------------------- |
   | **入参振荡**     | `execute_parallel_tools` | `name`（函数名）  | 模型反复用相同参数调同一工具 |
   | **反思建议振荡** | `run_with_reflection`    | `prev_suggestion` | Critic 反复给同一建议        |

   > 关键设计细节：入参振荡的 `last_args` 放在 `run_task` **自我纠错 Loop 层内部**（而非反思层），作用域**限定**在 **单次对话任务执行时的 "单次纠错循环"**。
   >
   > 这是经过多轮迭代才敲定的正确边界——跨反思轮次重新调用工具是合理的，不该被误判。

   对比：

   | 对比维度     | 入参振荡检测                 | 反思建议振荡检测                      |
   | :----------- | :--------------------------- | :------------------------------------ |
   | **检测层级** | 自我纠错循环（`run_task`）   | 多轮反思循环（`run_with_reflection`） |
   | **检测对象** | 工具调用参数是否重复         | Critic建议是否重复                    |
   | **触发后果** | 打断工具重复调用，避免死循环 | 提前结束反思轮次，避免无效迭代        |
   | **判定标准** | 函数名 + 参数完全一致        | 建议文本相似（字符串匹配）            |
   | **设计意图** | 防"工具滥用"                 | 防"建议无效循环"                      |

   协作关系：

   ```css
   [多轮反思循环]
       │
       ├── Critic 给出建议 → 【建议振荡检测】→ 若重复则早停
       │
       └── Actor 根据建议调整 → 生成新回答
              │
              ▼
   [自我纠错循环]
       │
       └── 工具调用 → 【入参振荡检测】→ 若重复则拦截
   ```

   两层振荡检测形成**垂直防护**：

   - **上层（反思建议振荡）**：防止Critic提供无新意的反馈
   - **下层（入参振荡）**：防止Actor执行机械重复的操作

   > [!NOTE]
   >
   > **💡 为什么 key 不同？**
   >
   > - 入参振荡用 **`name`（函数名）** 就够了，因为防的是**"同一工具同一参数"**，不同工具即使参数相同也不构成振荡
   > - 反思建议振荡用 **`prev_suggestion`** 与**上一轮反思建议进行全文比较**，因为 Critic 的建议是自然语言，没有明确的"名称"可标识

4. **Agent 能力边界注入（防过度批判，最精华的一处）**

   Critic 评估者 Agent 的 System Prompt 里**写死了 Actor 执行者 Agent 的能力边界**：

   ```css
   【Agent 能力边界 —— 务必据此判断，不要要求超出边界的信息】
   - get_weather 仅返回「实时天气 + 当前温度」，没有风力、湿度、预报。
   - 系统没有自动定位能力。
   - 若用户缺参数而 Agent 已正确索要，视为「已正确处理」，score >= 80。
   ```

   > 设计意图：
   >
   > ​	LLM 反思的最大问题是"它不知道你的工具能干什么"，会反复要求"补上未来预报""加风力湿度"，逼 Actor 去**胡乱编造**。把边界写死，Critic 评估者就不会提超出能力的要求——这是**"反思不空转"**的根本保障。

5. **四重工具防御（`execute_parallel_tools`）**

   - **幻觉函数检测**：name not in TOOL_REGISTRY → 拒绝
   - **幻觉参数检测**：json.loads 失败 → 拒绝
   - **入参振荡检测**：last_args 相同 → 拒绝
   - **Pydantic 语义校验**：补 strict 模式覆盖不了的正则/跨字段... 等缺口

   > 设计意图：
   >
   > ​    **`strict: true` 只能保证 JSON Schema 层面的结构正确**，保证不了"正则、业务语义、跨字段关系"。**Pydantic 层**补上这个**缺口**——即使模型绕过 strict（部分模型不严格遵守），这里还能兜住。

6. **降级兜底（防崩溃的工程哲学）**

   全代码贯穿一个原则：**任何一层失败都返回脱敏的纯文本，绝不崩溃**。

   ```python
   ERROR_PREFIX = "错误："   # 统一错误前缀
   
   # 工具错误：脱敏后以 role:tool 回传
   return f"{ERROR_PREFIX} 查询天气时遇到网络问题"
   
   # 纠错层超时/异常：返回纯文本
   return f"{ERROR_PREFIX} 系统处理超时，请稍后再试。"
   
   # 反思层：错误文本跳过 Critic
   if current_answer.startswith(ERROR_PREFIX):
      return current_answer
   ```

   > 边界意识：区分 **"给 LLM 看的错误"（带 `ERROR_PREFIX`，用于纠错）**和**"给用户看的兜底"（无前缀，直接返回）**。

7. **多级 JSON 解析降级**

   ```css
   json.loads → isinstance 检查 → 兜底分数
   ```

   LLM 的 `response_format={"type":"json_object"}` 不保证 100% 生效（DeepSeek 兼容性存疑），所以**每次解析都有兜底，评分解析失败绝不崩**。

#### 四、性能优化点

1. **多工具并行执行（最大的性能优化）**

   ```python
   tasks = [asyncio.to_thread(TOOL_REGISTRY[name], **arguments) for ...]
   results = await asyncio.gather(*tasks)   # 并发执行
   ```

     - **`asyncio.gather`：多个工具并发执行，而非串行**。查天气 + 查景点本来是 2 次串行等待，现在并行只等最慢的那个。
     - **`asyncio.to_thread`**：把**同步工具函数丢到线程池，不阻塞事件循环**——这是 async 架构里调同步库的正确姿势

2. **部分失败处理**

   ```python
   if tool_error_info is not None:
      # 如果解析当前任务参数时有错误，占位一个无意义的异步任务，并将错误信息作为工具执行结果（部分失败）
      tasks.append(asyncio.sleep(0, result=tool_error_info))
   else:
      # 否则，装载一个正常的异步任务到 tasks 异步任务队列中
      tasks.append(asyncio.to_thread(TOOL_REGISTRY[name], **arguments.model_dump()))
      # to_thread：调用工具执行："把同步函数丢到线程池执行"，不阻塞事件循环，并返回一个字典（工具执行结果）
   ```

   并行工具执行允许"部分成功部分失败"——失败的路返回错误，成功的路正常返回，不整体崩溃丢失已成功的数据。

3. **工具子集动态加载（省 Token）**

   ```python
   selected_tools = await tool_selection_agent.select_relevant_tools(llm_client, user_input)
   ```

   - **只加载相关工具**：如果用户只问天气，`get_attraction` 的 schema 就不进上下文，省 Token
   - **Markdown 格式描述工具**（`- get_weather: ...`）而非完整 JSON Schema，进一步省 Token
   - 工具选择用**独立上下文**，不污染 Actor 执行者 Agent 的 `actor_messages` 对话历史上下文

   > 代价：每次对话多一次 LLM 调用。所以注释里建议"用一个小模型"做工具选择——这是成本换 Token 的经典权衡。

4. **全异步非阻塞**

   ```python
   llm = AsyncOpenAI(...)          # 异步客户端
   response = await llm.chat.completions.create(...)   # await
   ```

   全程 `async/await`，避免同步阻塞。这是高并发场景（多用户同时对话）的基础。

5. **`max_tokens` 单次回答 Token 输出上限—动态调整**

   ```python
   # length 截断 → 翻倍重试 → 限制翻倍的最大 max_tokens 量，防止无限扩容
   max_tokens = min(max_tokens * 2, 8192)
   # stop 完成 → 重置
   max_tokens = self.MAX_TOKENS_LIMIT
   ```

   - 截断时翻倍（1024 → 8192），避免答案被切
   - 完成后重置，防止后续调用浪费输出 Token 配额

6. **指数退避 + 抖动错峰（防惊群效应）**

   ```python
   delay = min(base_delay * 2**attempt + random.uniform(0, 0.5), max_delay)
   ```

   - **指数退避**：1s → 2s → 4s，避免固定频率猛打服务端
   - **抖动错峰**：加随机数，避免大量客户端同一时刻同时重试，形成惊群效应打挂服务端

7. **上下文压缩（防 token 爆炸）**

   ```python
   actor_messages.append({
      "role": "user",
      "content": f"改进建议：{suggestion}\n..."   # 只注入建议
   })
   ```

   反思时**只注入 "反思建议“** ，不叠加完整失败过程。多轮失败最容易让上下文爆掉，这条省了大量 Token。

#### 五、核心总结

##### 防御性工程

> [!NOTE]
>
> 整个 Agent 架构的设计哲学体系都围绕了一个点 — 防御性工程。

| 维度              | 机制                                                   |
| :---------------- | :----------------------------------------------------- |
| **防死循环**      | 四层独立断路器 + 多路早停                              |
| **防崩溃**        | 逐层降级兜底，纯文本返回                               |
| **防空转**        | 入参振荡 + 建议振荡检测                                |
| **防幻觉**        | 幻觉函数/参数检测 + Pydantic 校验 + "不要胡乱编造"指令 |
| **防过度批判**    | 能力边界注入 Critic prompt                             |
| **防越改越差**    | Best-of-N 记录历史最优                                 |
| **防 Token 爆炸** | 工具子集加载 + 上下文压缩 + `max_tokens` 动态调整      |
| **防惊群**        | 指数退避 + 抖动                                        |

##### 机制之间的协同关系

| 主机制                            | 辅助机制                    | 协同效果                                                     |
| :-------------------------------- | :-------------------------- | :----------------------------------------------------------- |
| **振荡检测**（防空转）            | 四层断路器（防死循环）      | 振荡检测失效时，断路器兜底强制停止                           |
| **Pydantic校验**（防幻觉）        | "不要编造"指令（防幻觉）    | 结构约束 + 语义约束，双重保险                                |
| **Best-of-N**（防越改越差）       | 能力边界注入（防过度批判）  | 批判不过度 → 改动不大 → Best-of-N 记录历史最优回答，形成良性循环 |
| **工具子集加载**（防 Token 爆炸） | 上下文压缩（防 Token 爆炸） | 减少输入 Token + 控制输出 Token，双向节省                    |

###### 💡 设计精髓：防御的"纵深"与"均衡"

1. **纵深防御**：每个维度不是单一机制，而是多层叠加（如防幻觉 = 结构校验 + 语义指令 + 能力边界约束）
2. **均衡设计**：防过度批判与防越改越差形成"正反馈环"——Critic不瞎指挥，Actor不乱改，Best-of-N 与降级兜底保住回答底线
3. **成本意识**：防token爆炸的机制直接关系到API调用成本，是工程落地必须考虑的"经济性"防护

这套防御体系覆盖了从**基础设施**（网络惊群）到**业务逻辑**（幻觉/振荡）再到**用户体验**（越改越差）的全链路，是一个非常成熟的Agent工程实践。

> [!IMPORTANT]
>
> 本质：把 Agent 当作"一个可能会犯错的函数"，而不是"全知全能的神"。每一层都假设"它会失败"，并为失败准备退路。
>
> 这套防御哲学，比任何单个技术细节都更值钱——它决定了这个 Agent 在真实生产环境的恶劣条件下能不能活下来。

#### 代码示例

```python
import asyncio
import json
import os
import random
import time
from typing import cast

import openai
import requests
from openai import AsyncOpenAI
from openai.types.chat import ChatCompletionMessageParam, ChatCompletionToolParam
from pydantic import BaseModel, Field, ValidationError
from tavily import TavilyClient

ERROR_PREFIX: str = "错误："
# 统一错误信息前缀（回传给 LLM 看的），防止因为中英文符号混合导致业务逻辑错误


# ── L4：真实函数执行层（含超时 + 降级） ────────────────────────
def get_weather(city: str) -> str:
    """
    外部工具：
    通过调用天气查询 API 获取指定城市的真实天气信息
    """

    # API 端点：请求 JSON 格式的数据（工具调用结果信息）
    url = f"https://wttr.in/{city}?format=j1"

    # TODO: 调用 API 获取天气信息
    try:
        # 1. 发起 HTTP 网络请求
        response = requests.get(url)

        # 2. 检查 HTTP 状态码是否为 200
        response.raise_for_status()

        # 3. 解析返回的 JSON 数据
        data = response.json()

        # 4. 提取天气信息
        current_condition = data["current_condition"][0]
        weather_desc = current_condition["weatherDesc"][0]["value"]
        temp_c = current_condition["temp_C"]

        if not current_condition:
            return f"{ERROR_PREFIX} 未获取到 {city} 的天气数据，请检查城市名称。"

        return f"当前 {city} 的天气是 {weather_desc}，温度为 {temp_c} 摄氏度。"
    except requests.exceptions.RequestException as e:
        # 处理网络错误（降级为纯文本生成，作为工具调用结果，以 'tool' 身份回传 LLM）
        return f"{ERROR_PREFIX} 查询天气时遇到网络问题 - {e!s}"

    except (KeyError, IndexError) as e:
        # 处理 API 返回的数据解析错误（降级为纯文本生成）
        return f"{ERROR_PREFIX} 解析天气数据失败，可能是城市名称无效 - {e!s}"


def get_attraction(city: str, weather: str) -> str:
    """
    外部工具：
    根据 city 城市 和 weather 天气，使用 Tavily Search API 搜索并返回优化后的景点推荐信息
    """

    # 1.从环境变量中读取 TAVILY 第三方服务的 API 密钥
    api_key = os.environ.get("TAVILY_API_KEY")
    if not api_key:
        return f"{ERROR_PREFIX} 未配置TAVILY_API_KEY环境变量。"

    # 2. 初始化Tavily客户端
    tavily = TavilyClient(api_key)

    # 3. 构造一个精确的查询，发送给 Tavily Search API 识别并搜索
    query = f"'{city}' 在'{weather}'天气下最值得去的旅游景点推荐及理由"

    try:
        # 4. 调用 API，include_answer=True会返回一个综合性的回答
        response = tavily.search(query, search_depth="basic", include_answer=True)

        # 5. 直接使用 Travily API 返回的答案，它足够干净，几乎没有冗余信息
        if response.get("answer"):
            return response["answer"]  # 基于所有搜索结果的总结性回答

        # 6. 如果没有综合性回答，则格式化原始结果
        formatted_results = []
        for result in response.get("results", []):
            formatted_results.append(f"- {result['title']}: {result['description']}")

        if not formatted_results:
            return f"{ERROR_PREFIX} 未找到符合条件的旅游景点。"

        # 7. 返回自然语言结果信息（观察信息）
        return "根据搜索，为您找到如下信息：\n" + "\n".join(formatted_results)

    except Exception as e:  # noqa: BLE001
        return f"{ERROR_PREFIX} 执行Tavily搜索时出现问题 - {e}"


# Pydantic 模型：用于语义校验 LLM 输出的 JSON Schema 中 arguments 函数参数是否合法
class GetWeatherArgs(BaseModel):
    city: str = Field(
        ...,
        description="需要查询天气的城市名称。如：'北京'、'上海'等。城市名称必须为中文",
        pattern=r"[\u4e00-\u9fa5]+",
    )


class GetAttractionArgs(BaseModel):
    city: str = Field(
        ...,
        description="需要查询天气的城市名称。如：'北京'、'上海'等。城市名称必须为中文",
        pattern=r"[\u4e00-\u9fa5]+",
    )
    weather: str = Field(
        ...,
        description="需要查询的天气情况。如：'晴天'、'雨天'等。天气情况必须为中文",
        pattern=r"[\u4e00-\u9fa5]+",
    )


# ── L1：客户端 + Schema 防御 ──────────────────────────────
# 可调用工具函数列表
TOOL_SPEC: list[ChatCompletionToolParam] = [
    # 工具1：查询天气（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "需要查询天气的城市名称。如：'北京'、'上海'等。",
                    }
                },
                "additionalProperties": False,
                "required": ["city"],
            },
        },
    },
    # 工具2：查询景点（独立，可并行）
    {
        "type": "function",
        "function": {
            "name": "get_attraction",
            "description": "根据 city 城市 和 weather 天气，使用 Tavily Search API 搜索并返回优化后的景点推荐信息。当用户提问'XX'天气下适合去哪里玩，'XX'天气下，该XX城市有什么景点推荐时，调用该工具。不支持查询非城市（如国家、星球）",
            "strict": True,
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "需要查询天气的城市名称。如：'北京'、'上海'等。",
                    },
                    "weather": {
                        "type": "string",
                        "description": "需要查询的天气情况。如：'晴天'、'雨天'等。",
                    },
                },
                "additionalProperties": False,
                "required": ["city", "weather"],
            },
        },
    },
]

# 工具函数注册表
TOOL_REGISTRY = {
    "get_weather": get_weather,
    "get_attraction": get_attraction,
}


class LLMClient:
    """
    一个用于调用任何调用 OpenAI API 接口的 LLM 服务的客户端
    """

    API_KEY = "sk-882beb448d5f4be39d797abc3e32e46f"
    BASE_URL = "https://api.deepseek.com"
    MODEL = "deepseek-v4-pro"
    TAVILY_API_KEY = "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"
    os.environ["TAVILY_API_KEY"] = (
        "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"
    )

    def __init__(self):

        self.client = AsyncOpenAI(
            api_key=self.API_KEY,
            base_url=self.BASE_URL,
            max_retries=0,  # 关掉 SDK 内置自动重试机制，选择 “手动重试”
            timeout=30.0,
            # LLM API 请求超时时间设为 30 秒，避免长时间等待，超时失败的请求也会被重试
        )

    # ══════════ 第 3 层（最内）：网络重试（不经过 LLM，确定性）══════════
    async def call_llm_api(
        self,
        messages: list[ChatCompletionMessageParam],
        tools: list[ChatCompletionToolParam],
        max_tokens: int = 1024,
    ):
        """
        LLM API 调用重试层

        @params messages: Actor 执行者 Agent 的对话历史上下文消息队列
        @params max_tokens: LLM API 请求单次输出最大 tokens 数量，默认 1024，后续若 Response 输出被截断（finish_reason == 'length'），则翻倍 max_tokens 重新请求
        @params tools: LLM API 请求中可调用的工具函数列表（过滤后）


        作用：在与 LLM API 交互过程中，如果遇到错误，在 max_reties 次重试机会内，根据报错 OpenAI SDK 的异常类链进行分层捕获（区分 “可重试” 与 “不可重试” 错误）并判断是否需要进行根据 max_reties 最大重试次数进行 base_delay 增量等待时长的指数退避重试 + 抖动错峰。

        如何区分可重试、不可重试：
        - 可重试：暂时性错误（429、5xx、网络超时） -> 服务端临时出错 ->退避重试
        - 不可重试：确定性错误（4xx 里除 429、409 外）-> 客户端错误 -> 不重试，直接抛出异常或修改参数
        """

        # 1. 发起 LLM API 请求，包裹在一层 max_retries 重试策略中
        max_retries = 3  # 可重试循环次数上限
        base_delay = 1.0  # 指数等待时长基数，会随着 max_retries 重试次数指数增长（1s -> 2s -> 4s...）
        max_delay = 60.0  # 抖动随机数。指数等待时长 + 抖动随机数，作为每次重试间隔（错峰），防止同一时刻大量客户端发起重试请求，造成 “惊群效应”，导致 API 服务端雪崩级联崩溃

        for attempt in range(max_retries + 1):
            # max_retries 断路器：最大手动重试循环次数 0,1,2,3 共 4 次（1次原始 + 3 次重试）
            try:
                response = await self.client.chat.completions.create(
                    model=self.MODEL,
                    messages=messages,
                    tools=tools,
                    max_tokens=max_tokens,
                    stream=False,
                )

                # 2. 返回 LLM API Response 回应给上层的【自我纠错 Loop】解析
                return response
            except (
                openai.RateLimitError,  # 429
                openai.InternalServerError,  # 5xx
                openai.APITimeoutError,  # 超时
                openai.APIConnectionError,  # 连接超时
            ) as e:
                # 临时性的可重试错误（服务端-临时错误）
                if attempt == max_retries:  # 最后一次失败才 raise
                    # 若达到 max_retries 重试次数上限，则抛出异常
                    # 由上层的【自我纠错 Loop 层】捕获并返回转义后的纯文本降级兜底回答
                    raise

                # 否则，使用指数退避 + 抖动错峰策略，等待一段时间后重试
                delay = min(base_delay * 2**attempt + random.uniform(0, 0.5), max_delay)
                print(
                    f"[retry {attempt + 1}/{max_retries}] {type(e).__name__}, {delay:.1f}s 后重试"
                )
                await asyncio.sleep(delay)

            except (
                openai.BadRequestError,
                openai.AuthenticationError,
                openai.PermissionDeniedError,
                openai.NotFoundError,
            ):
                # 确定性的不可重试错误（客户端 的问题），重试无意义
                # 直接抛出异常，由上层的【自我纠错 Loop 层】捕获并返回转义后的纯文本降级兜底回答
                raise
            except Exception:
                # 其他未预料的异常，直接抛出
                raise


# ============================================================
# 意图分类模块——独立的动态加载工具子集函数（ToolSelection Agent）-> 额外发起一次 LLM API 请求，建议使用一个小模型
# ============================================================
class ToolSelectionAgent:

    async def select_relevant_tools(
        self, llm_client: LLMClient, user_question: str
    ) -> list:
        """动态加载工具子集 Agent

        核心机制：当 Agent 工程中存在多个可调用工具时，根据用户问题，在调用 LLM API 生成回答之前，先使用 LLM API 进行意图识别分类，只动态加载与用户问题相关的工具子集，减少 Token 上下文窗口占用开销，提高 LLM API 的回答准确性。

        核心要点：意图识别 LLM 模块，采用 “独立上下文”，不与 Actor Agent 执行者的 LLM API 请求耦合，避免上下文污染，保证后者 LLM API 输出的回答质量。

        关键机制：工具选择器要么选择全部工具，要么选择至少一个工具，绝对不能选择空集，这会造成 LLM API 传入的 tools 参数为空（tools=[]），导致 LLM API 输出的是 XML 原始文本。

        @params llm_client: LLMClient 客户端实例
        @params user_question: 用户提问的问题
        """

        # 精简版 TOOL_SPEC - 节省 Token：仅包含 name 工具名称和 description 描述信息 [{name, description}...]
        tool_descriptions = [
            {
                "name": tool["function"]["name"],
                "description": tool["function"].get("description", ""),
            }
            for tool in TOOL_SPEC
        ]

        # 转化为可读性更高的有序列表（Markdown 格式），方便 LLM 阅读
        # 核心要点：用 Markdown 格式把工具列表传给 LLM，比 JSON 更节省 Token，更易理解。
        tool_descriptions_text = "\n".join(
            [f"- {t['name']}: {t['description']}" for t in tool_descriptions]
        )
        """
        - get_weather: ...
        - get_attraction: ...
        """

        tool_system_prompt = f"""
        你是一个智能工具选择器，请根据用户问题，判断并选择出最相关的工具子集。
        
        # 可调用工具列表：
        {tool_descriptions_text}
        
        # 重要准则：
        - 只要用户问题包含「天气」「气温」「多少度」「冷不冷」等关键词，就必须选择 get_weather，
            不要判断城市是否有效、是否真实存在——那是工具执行后该处理的事，不是你该过滤的。
        - 只要用户问题包含「景点」「玩」「旅游」等关键词，就必须选择 get_attraction。
        
        # 输出准则：
        返回格式为 JSON 数组，每个元素为工具名称。工具名称必须为英文，且必须严格匹配以下工具列表中的名称。如果用户问题与所有工具均不相关，则返回空数组。
        
        请以标准的 JSON 格式返回结果，格式如下：
        {{
            tools: ["get_weather", "get_attraction"]
        }}
        """

        # 1. 发起 LLM API 请求
        try:
            response = await llm_client.client.chat.completions.create(
                model=llm_client.MODEL,
                messages=[
                    {"role": "system", "content": tool_system_prompt},
                    {"role": "user", "content": user_question},
                ],
                response_format={"type": "json_object"},
            )
        except Exception as e:  # noqa: BLE001
            print(f"⚠️ 工具选择失败（{type(e).__name__}），降级返回全部工具")
            return TOOL_SPEC  # 工具选择失败（API 调用网络问题） → 降级返回全部工具，防止程序崩溃

        # 2. 解析 LLM API Response，提取工具子集
        choice = response.choices[0]
        select_tools = []  # 筛选后的工具子集列表

        if choice.finish_reason == "stop":
            try:
                # 返回评估结果：{ 'tools': [...] }
                tool_select_result = json.loads(choice.message.content or "")

                if "tools" in tool_select_result:
                    tools_arr = (
                        tool_select_result["tools"] if tool_select_result else []
                    )

                    for tool in TOOL_SPEC:  # 遍历工具列表，筛选出用户问题相关的工具子集
                        if tool["function"]["name"] in tools_arr:
                            select_tools.append(tool)
                            # 如果存在工具名称匹配，则添加到筛选后的工具子集列表中
                else:
                    return TOOL_SPEC
            except json.JSONDecodeError as e:
                print(f"⚠️ 工具选择失败（{type(e).__name__}），降级返回全部工具")
                # 防止 LLM 模型没严格遵守 response_format={"type": "json_object"}（兼容性存疑），返回的不是合法 JSON
                return TOOL_SPEC  # 降级兜底：返回全部工具子集

        # ============ Demo 测试（给开发人员看的） ==========
        # 精简版 TOOL_SPEC - 节省 Token：仅包含 name 工具名称和 description 描述信息 [{name, description}...]
        tool_descriptions2 = [
            {
                "name": tool["function"]["name"],
                "description": tool["function"].get("description", ""),
            }
            for tool in select_tools
        ]

        # 转化为可读性更高的有序列表（Markdown 格式），方便 LLM 阅读
        # 核心要点：用 Markdown 格式把工具列表传给 LLM，比 JSON 更节省 Token，更易理解。
        tool_descriptions_text2 = "\n".join(
            [f"- {t['name']}: {t['description']}" for t in tool_descriptions2]
        )
        print(
            f"🤖 经过意图识别用户提问需求后-选择加载的工具：\n{tool_descriptions_text2}"
        )
        # =================================

        # 最后一层强制兜底：如果以上情况都不符合，则返回全部工具子集（至少选择一个工具）
        if not select_tools:
            return TOOL_SPEC

        return select_tools  # 返回筛选后的工具子集


class CriticAgent:
    """Critic 独立评估者 Agent

    作用：根据 Actor 执行者 Agent 的回答，给出 “反思建议”
    """

    # score 反思得分解析函数
    async def parse_score(self, eval_result: dict, fallback_score: float = 50) -> float:
        """从 Critic 返回里安全取出 score；缺失/非法时降级退化为传入的 fallback_score 兜底值（score=50）。"""
        raw = eval_result.get("score")

        # 如果 “反思建议” 中没有 score 分数，则返回兜底的 fallback_score 反馈（score=50）
        if raw is None:
            return fallback_score

        try:
            return max(0.0, min(100.0, float(raw)))  # 0~ 100 之间的合法分数
        except (TypeError, ValueError):
            return fallback_score
            # 解析 score 分数失败时，返回兜底的 fallback_score 反馈

    # ============================================================
    # 独立的反思评估函数（Critic 多轮反思 Agent）-> 额外发起一次 LLM API 请求，建议使用一个小模型
    # ============================================================
    async def evaluate_response(
        self, llm_client: LLMClient, user_question: str, current_answer: str
    ) -> dict:
        """评估者 Agent：

        单独发起一次 LLM 请求，评估 user_question 用户提问与 current_answer 当前结果是否满意，回答质量如何

        核心机制：
        1. 根据 user_question 用户提问与 current_answer 当前 AI 回答，构建多轮反思代理的 System Prompt
        2. 发起 LLM 请求，评估 current_answer 当前 AI 回答是否与 user_question 用户提问意图一致，是否满足用户提问需求
        3. 若不满意，则将 评估结果（“反思建议”） 作为一个 'role': 'user' 角色的消息，注入到 Actor 执行者的对话历史上下文消息队列中，作为下一次 Actor 执行者 Agent 的输入，让其据此进行下一次回答生成（Actor Agent 的 LLM 模型会认为是用户提问了新需求）
        """

        # 1. 构建多轮反思代理的 System Prompt
        eval_system_prompt = f"""
            你是一个严格的解答审查员。请评估下面的"当前解答"是否已经完整、准确地回答了"用户问题"。

        【Agent 能力边界 —— 务必据此判断，不要要求超出边界的信息】
        - get_weather(city) 仅返回「实时天气现象 + 当前温度」两项，没有最高/最低气温、风力、
        湿度、降水概率、空气质量，也没有未来预报。
        - get_attraction(city, weather) 返回该城市在指定天气下的景点推荐。
        - 系统没有自动定位能力，无法自行获知用户所在城市。
        - 若用户问题本身缺少必要参数（城市、出行日期），而 Agent 已正确索要参数，
        即视为「已正确处理」，应判定 score >= 80。

        【用户问题】：{user_question}
        【当前解答】：{current_answer}

        请以标准的 JSON 格式返回结果，格式如下：
        {{
            "score": 0-100 的分数，表示满意度，超过或等于 80 分表示满意
            "suggestion": "如果满意填'无'；如果不满意，请指出具体还缺少什么信息，以及下一步应该调用什么工具或补充什么内容。"
        }}
        """

        try:
            # 2. 发起独立的 LLM 请求，并要求输出 JSON 格式
            response = await llm_client.client.chat.completions.create(
                model=llm_client.MODEL,
                messages=[
                    {"role": "system", "content": eval_system_prompt}
                ],  # 独立的对话历史上下文
                tool_choice="none",  # 禁止使用工具
                max_tokens=512,  # JSON 输出够用
                response_format={"type": "json_object"},  # 强制要求 JSON 结构化输出
            )

            # 3. 解析 response 回答并返回评估结果
            result = json.loads(response.choices[0].message.content or "")
            # 如果 result 不是合法的 JSON 对象，则返回降级兜底方案
            if not isinstance(result, dict):
                return {"score": 50, "suggestion": "评估结果格式错误"}

            return result  # 评估结果：{ 'score': 55, 'suggestion': '反思建议...' }
        except json.JSONDecodeError:
            # 兜底：防止 LLM 模型没严格遵守 response_format={"type": "json_object"}（兼容性存疑），返回的不是合法 JSON，json.loads 抛异常会把整个反思流程打崩。
            # ⚠️更好的解决方案：使用正则表达式手动解析提取出 score 和 suggestion 并返回
            return {"score": 80, "suggestion": "无法解析评估结果"}
        except Exception:  # noqa: BLE001
            return {"score": 50, "suggestion": "评估系统暂时不可用"}
            # 若发生意外情况，如 LLM API 请求失败，则返回降级兜底方案


class ActorAgent:
    """Actor 执行者 Agent（只负责回答）

    作用：根据 Critic 评估者给出的 “反思建议” 重新生成一次回答

    核心能力：多层容错体系、多轮反思 Loop、自我纠错 Loop（多工具并行调用、串行链式思维）
    """

    MAX_TOKENS_LIMIT: int = 1024

    # 多工具并行执行（性能优化）
    async def execute_parallel_tools(self, tool_calls: list, last_args) -> list:
        """工具执行层：
        并发执行所有工具（并行）

        1. 遍历 tool_calls 数组，依次解析出 id、name、agruments 参数，统一放入 asyncio.gather() 中并发执行
        2. 将结果汇总放入一个 results 数组中，依次构建 'role': 'tool' 角色的消息，放入 messages 数组
        3. 错误脱敏：任何错误信息都转译成 "错误：xxx" 的格式，不传递 Traceback 堆栈信息，避免泄露用户隐私

        防御工程：
        - 幻觉函数检测（未注册函数名）
        - 幻觉参数检测（非法 JSON）
        - 振荡入参检测（两次入参相同）
        - Pydantic 语义检测（检测 strict 严格模式无法覆盖的 JSON Schema 缺口）
        - 工具执行失败...

        降级兜底策略：返回一段以 “错误：” 开头、错误信息脱敏处理后的纯文本 Feedback，并作为工具执行结果，需要以 role" tool 身份回传 LLM API 重新生成回答
        """

        print(f"🚀 检测到需要并行执行 {len(tool_calls)} 个工具...")

        start_time = time.time()
        tasks = []  # 异步任务队列（多工具并行执行，需要放入 asyncio.gather() 中）

        for tool_call in tool_calls or []:
            tool_error_info = None
            # 当前 tool_call 工具函数参数解析、调用时发生的错误结果，依次对应 tool_call_id，装入 tool_response 工具执行结果数组中，不再执行该工具函数，后续一并发送给 LLM（以支持部分成功、部分失败、全部成功）

            try:
                # 1. 幻觉函数检测：LLM 输出中是否包含未注册的函数名
                name = tool_call.function.name
                if name not in TOOL_REGISTRY:
                    tool_error_info = f"{ERROR_PREFIX} 未定义函数 {name}，支持的工具列表：{TOOL_REGISTRY.keys()}。"
                    tasks.append(asyncio.sleep(0, result=tool_error_info))
                    # 占用一个异步任务队列的槽位（部分失败），但不妨碍其他工具的解析执行
                    continue  # 直接跳过，不执行后续的 arguments 参数解析、工具调用

                # 2. 幻觉参数检测：LLM 生成了非法 JSON Schema 格式的参数（strict 严格模式下大概率不会）
                raw_arguments = json.loads(tool_call.function.arguments)

                # 3. 入参-振荡检测：本次入参与上次相同，则拒绝执行
                if last_args.get(name) == raw_arguments:
                    tool_error_info = (
                        f"{ERROR_PREFIX} 两次调用 {name} 函数的参数相同，请重新生成。"
                    )
                last_args[name] = raw_arguments
                # 使用 name 函数名作为 KEY，记录本轮LLM 输出的函数参数，用于下一轮纠错 Loop 后的入参-振荡检测

                # 4. 语义校验（Pydantic 模型校验 strict 模式无法覆盖 JSON Schema 的缺口：正则、业务语义、跨字段关系...）
                # 即使 LLM 绕过 strict 模式（有些模型不严格遵守），这里还能兜住。
                if name == "get_weather":
                    arguments = GetWeatherArgs.model_validate(raw_arguments)
                elif name == "get_attraction":
                    arguments = GetAttractionArgs.model_validate(raw_arguments)
            except json.JSONDecodeError:
                # 参数解析失败（传参格式不对）
                tool_error_info = f"{ERROR_PREFIX} 参数解析失败: {tool_call.function.arguments!r}，请重新生成。"
            except TypeError:
                # 参数不匹配（缺少必填参数、多了未知参数等）
                tool_error_info = f"{ERROR_PREFIX} 参数不匹配: {tool_call.function.arguments!r}，请重新生成。"
            except ValidationError as e:
                # Pydantic 校验失败（不符合 Field() 定义的字段边界值规则）
                tool_error_info = (
                    f"{ERROR_PREFIX} 参数语义校验失败：{e!s}，请重新生成。"
                )
            except Exception as e:  # noqa: BLE001
                # 其他所有错误
                tool_error_info = f"{ERROR_PREFIX} 工具执行失败-{e!s}，请稍后重试。"

            # 5. 所有防御性检测通过，开始逐个装载异步工具任务到 tasks 异步任务队列中
            if tool_error_info is not None:
                # 如果解析当前任务参数时有错误，占位一个无意义的异步任务，并将错误信息作为工具执行结果（部分失败）
                tasks.append(asyncio.sleep(0, result=tool_error_info))
            else:
                # 否则，装载一个正常的异步任务到 tasks 异步任务队列中
                tasks.append(
                    asyncio.to_thread(TOOL_REGISTRY[name], **arguments.model_dump())
                )
                # to_thread：调用工具执行："把同步函数丢到线程池执行"，不阻塞事件循环，并返回一个字典（工具执行结果）

        # 6. 并发执行所有工具任务，并收集结果
        results = await asyncio.gather(*tasks)
        """
        可能的结果：
            1. ['函数1结果','函数2结果','函数3结果']
            2. ['函数1结果','函数2 错误信息','函数3结果']
        """

        elapsed = time.time() - start_time
        print(f"⏱️ 并行阶段完成，耗时 {elapsed:.2f} 秒")

        # 7. 构建工具响应：将结果汇总放入一个 results 数组中，依次构建 'role': 'tool' 角色的消息，放入 tool_response 工具执行结果数组中返回给外部 Agent（支持部分成功、部分失败、全部成功）
        tool_response = []
        for i, tool_call in enumerate(tool_calls):
            tool_response.append(
                {"role": "tool", "tool_call_id": tool_call.id, "content": results[i]}
            )

        return tool_response

    # ══════════ 第 2 层（中间）：Agent 任务循环（自我纠错 Loop）══════════
    async def run_task(
        self,
        llm_client: LLMClient,
        messages: list[ChatCompletionMessageParam],
        tools: list[ChatCompletionToolParam],
    ) -> str:
        """
        自我纠错 Loop 层：

        核心机制：接收并解析来自【API 网络重试层】返回的 LLM API Response 回应，采用一个 max_iterations 断路器控制纠错 Loop 循环，在解析过程中，根据 Response 回应的 finish_reason 终止条件进行不同处理。
        直到纠错后的 Response 回应 finish_reason == 'stop'，则返回最终的回答文本。

        纠错业务逻辑：
        - 当 finish_reason == 'tool_calls' 时，则进入【工具调用层】
        - 当 finish_reason == 'stop' 时，则返回最终的回答文本

        【LLM 申请工具 - 工具调用结果回传 - LLM 生成回应】循环逻辑：
        1. 第一次 Loop 循环：
            1. 追加 assistant 上一轮消息（含 tool_call_id 的工具调用申请）到 messages 对话历史上下文中
            2. 解析 tool_calls 数组，并逐个执行工具调用
            3. 将工具调用结果 + tool_call_id 以 'tool' 身份追加到 messages 对话历史上下文中
        2. 第二次 Loop 循环：
            1. 再次调用 LLM API 请求（包含 assistant 上轮对话 + tool 工具结果）
            2. LLM 根据 messages 对话历史上下文，根据 tool_call_id 追溯工具调用结果，生成下一步回答
            3. 结合 User Prompt 用户提问需求 + 工具调用结果，返回下一步 LLM Response 回应给【自我纠错 Loop】
        3. 第三次 Loop 循环：
            1. 此时，finish_reason == 'stop'，返回最终的 LLM Response 回答文本给上层的【多轮反思 Loop】

        什么情况下会进行纠错 Loop ？
            - finish_reason == 'length': 超出 max_iterations 上限，翻倍 max_tokens 重试
            - 工具解析执行时：
                1. 幻觉函数检测（未注册函数名）
                2. 幻觉参数检测（非法 JSON）
                3. 振荡入参检测（两次入参相同）
                4. 工具执行失败...
                以上情况都会触发 “降级兜底” 策略：返回一段以 “错误：” 开头、错误信息脱敏处理后的纯文本 Feedback，并作为工具执行结果，需要以 role" tool 身份回传 LLM API 重新生成回答

        错误防御机制（降级兜底-返回纯文本回答 Feedback）：
        - 超出 max_iterations 上限
        - LLM API 调用失败
        - LLM API 调用超时
        - LLM API 调用返回的 Response 回应中，finish_reason 不在 ['tool_calls', 'stop', 'length'] 中
        """
        max_iterations = 10  # 断路器：最大纠错 Loop 次数上限
        max_tokens = self.MAX_TOKENS_LIMIT
        # LLM 单次最大 Token 输出上限（循环外部初始化，每次调用都是默认值 max_tokens）

        last_args = {}
        # 上一次从 LLM 输出中解析的工具调用参数，单次执行工具任务时使用，作用于每轮纠错 Loop 后的入参-振荡检测

        for _ in range(max_iterations):
            try:
                # 全局异步任务超时控制（接收并解析来自最内层的 LLM API Response 回应）
                response = await asyncio.wait_for(
                    llm_client.call_llm_api(
                        messages, tools, max_tokens
                    ),  # LLM API 调用重试层
                    timeout=180.0,  # 无论循环怎么跑，180秒必须停
                )
                # 注：仅限 stream=False 非流式输出，流式输出不适用于 asyncio.wait_for 超时控制
            except TimeoutError:
                # 若 LLM API 调用超时，则降级兜底返回纯文本回答（Feedback），防止程序崩溃
                return f"{ERROR_PREFIX} 系统处理超时，请稍后再试。"
            except openai.RateLimitError:  # 429：速率限制
                # API 限流处理，重试耗尽后，返回更明确的降级兜底回答（Feedback）
                return f"{ERROR_PREFIX} 请求过于频繁，请稍后再试。"
            except Exception:  # noqa: BLE001
                # 若 LLM API 调用失败，则降级兜底返回纯文本回答（Feedback），防止程序崩溃
                return f"{ERROR_PREFIX} 系统处理失败，请稍后再试"

            if response:
                choice = response.choices[0]
                if choice.finish_reason == "tool_calls":
                    # LLM 申请调用工具

                    if choice.message.tool_calls:
                        # 将之前的对话内容追加到对话历史上下文，用于后续工具调用结果后，回传给 LLM，让其知道 “之前发生了什么”，并根据 tool_call_id 追溯工具调用结果，以工具调用结果来生成下一步回答
                        messages.append(
                            cast(
                                ChatCompletionMessageParam,
                                choice.message.model_dump(exclude_none=True),
                                # 字典形式，方便后续解析获取 tool_calls 数组
                                # {'role': 'assistant', tool_calls: [{function: id, name, arguments}]} 的完整消息
                            )
                        )

                        # 并行执行所有工具，获取工具执行结果汇总
                        tool_result_list = await self.execute_parallel_tools(
                            choice.message.tool_calls, last_args
                        )

                        # 将已经封装好的 'role': 'tool' 工具执行结果列表，依次追加入 messages 对话历史上下文数组中
                        for tool_result in tool_result_list:
                            messages.append(tool_result.copy())

                elif choice.finish_reason == "length":
                    # 超出 max_tokens 上限，Token 输出被截断 → 翻倍 max_tokens 后重新发起 LLM API 调用请求，下一轮在更大的 Token 上下文窗口中输出，避免答案被截断。
                    max_tokens = min(max_tokens * 2, 8192)  # 设个上限，防止无限翻倍
                    continue
                    # 直接跳出，被截断的残缺 Response 直接丢弃，不追加到 messages 对话历史上下文，防止上下文污染
                elif choice.finish_reason == "content_filter":
                    # LLM Response 输出内容被安全策略拦截，直接降级兜底返回纯文本回答（Feedback）
                    return f"{ERROR_PREFIX} 该请求被内容策略拦截。"
                elif choice.finish_reason == "stop":
                    # LLM Response 纠错完成，正常输出，结束循环
                    content = choice.message.content or ""

                    # 💡防御性工程：防止 DeepSeek 在 tools=[] 空工具集时，把 tool_calls 以 XML 原始文本输出给用户，应该在此拦截并返回降级兜底回答（Feedback）
                    if "<invoke" in content or "<tool_calls" in content:
                        return f"{ERROR_PREFIX} 未检测到可用工具，请稍后重试。"

                    # 追加 assistant 回复到对话历史上下文，返回最终回答文本
                    messages.append({"role": "assistant", "content": content})
                    max_tokens = self.MAX_TOKENS_LIMIT
                    # 一旦请求正常完成，则重置 max_tokens 为默认值，防止后续调用时，max_tokens 过大，浪费了输出 Token 配额。

                    return content or ""
                    # 返回最终回答文本给上层的【多轮反思 Loop】，让其根据 LLM 最终回复进行反思，查看是否还有其他需要补充的内容，是否与 User Prompt 用户提问需求意图一致，是否需要重新生成回答等。

        return f"{ERROR_PREFIX} 系统处理超时，请稍后再试。"
        # 兜底：超过 max_iterations 上限，强制终止，降级返回纯文本（Feedback）给上层的【多轮反思 Loop】

    # ══════════ 第 1 层（可选）：语义反思（显式 Reflexion）══════════
    async def run_with_reflection(
        self,
        llm_client: LLMClient,
        user_question: str,
        actor_messages: list[ChatCompletionMessageParam],
        tools: list[ChatCompletionToolParam],
    ):
        """多轮反思 Loop 层

        核心机制：采用 Critic-Actor 双 Agent 架构，接收来自【自我纠错 Loop 层】返回的 LLM API Response Assistant 回答，并对其进行多轮反思，不断优化回答质量，直至达到预期质量标准，或达到 max_reflections 最大迭代次数上限（3次，实际 2 次就差不多了，第 3 轮次往往越改越差）。

        反思策略：
        1. 在 max_reflections 反思次数内，对 LLM API Response Assistant 回答质量进行 Critic 评估，采用打分制度，若评估结果是 "需要优化"（`score < 80`）
        2. 则创建一个以 `role:'user'` 身份注入一个 “反思建议” 追加到 `actor_messages` Actor 执行者的对话上下文中
        3. 将附带 “反思建议” 的 actor_message 对话上下文【逐层回传】给【自我纠错 Loop 层】→ 【LLM API 重试层】→ 重新生成一次回答
        4. 直到满足（`score >= 80`）则返回最优回答（Best-of-N）或超过 `max_reflections` 次数上限则降级生成纯文本回答（降级兜底）。
        """

        best_score = float("-inf")  # 最高分记录器
        best_answer = ""  # 历史最优回答（Best-of-N），每轮反思都会更新
        # 最好的回答：经过多轮反思对每一轮的建议进行 score 打分比较之后，得出的最好的回答
        prev_suggestion = ""
        # 上一轮的建议，用于与当前轮次的建议比较是否相同，相同则直接返回，并截断循环，不再反思（早停策略）

        max_reflections = 2  # 最大反思次数上限：3 次，最多评估 3 轮回答

        for cycle in range(max_reflections + 1):
            print(f"\n🔄 --- 第 {cycle + 1} 轮执行/反思 ---")

            # 1. Actor 基于自己的 actor_messages 对话历史上下文，经过【自我纠错 Loop】之后生成的回答
            current_answer = await self.run_task(llm_client, actor_messages, tools)
            print(f"🤖 LLM 回复：{current_answer}")
            # 基于【自我纠错 Loop 层】返回的 LLM API Response Assistant 回答，生成新的回答

            # ——— 错误检测、跳过 Critic 评估 ———
            if current_answer and current_answer.startswith(ERROR_PREFIX):
                print("⚠️ Actor 返回错误信息，跳过 Critic 评估，直接返回")
                return current_answer

            # ——— 评估 LLM 回复质量，生成新的建议（只有在 current_answer 返回是的非错误的降级兜底文本时才执行） ————
            # 2. 核心：Critic 评估者基于 user_question 用户提问需求对 Actor 的 current_answer 本轮回答进行评估，生成新的建议
            # 每一轮都评估（含最后一轮），让最后一轮也能被正确打分纳入比较
            print("💡 正在评估解答质量...")
            critic_agent = CriticAgent()
            eval_result = await critic_agent.evaluate_response(
                llm_client, user_question, current_answer or ""
            )

            # 3. 解析每一轮评估回答后的 score 打分结果（JSON 结构：{score, suggestion}）
            # 如果 LLM 模型 “抽风” 没有生成正确的 JSON 结构，则采用降级兜底 Feedback 方案（给一个固定 score 分数值为 50）
            score = await critic_agent.parse_score(eval_result, fallback_score=50)

            # 4 按 score 得分更新历史最优（最高分、最好的回答）
            if score >= best_score:
                best_score = score
                best_answer = current_answer
                # 如果本轮得分比历史最高分高，则更新历史最高分和最好的回答

            # 5. 多路判断，决定是否需要继续反思
            # 5.1 如果本轮 LLM 回答分数 >= 80，代表评估通过，直接返回当前轮次的反思回答
            if score >= 80:
                print(
                    "🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。"
                )
                return current_answer

            # 5.2 超过了 max_reflections 反思次数上限，则降级返回历史最优回答（Best-of-N），避免最后一轮改差了反而降级
            if cycle >= max_reflections:
                print("⚠️ 已达到最大反思次数，输出历史最高分结果。")
                return best_answer

            # 5.3 早停策略：若本轮建议与上一轮建议相同，代表 User Prompt 用户提问涉及到了 Agent 能力边界，则直接返回历史最优回答（Best-of-N），并截断循环，不再反思
            suggestion = eval_result.get("suggestion")
            print(f"❌ 评估未通过，反思建议：{suggestion}")

            if suggestion and prev_suggestion == suggestion:
                print("🚨 本轮建议与上一轮建议相同，直接返回历史最高分结果。")
                return best_answer
            prev_suggestion = suggestion

            # 6. 上下文压缩：
            # 以 'role':'user' 身份只注入 "反思建议" 到 actor_messages Actor 执行者对话历史上下文中，不叠加完整失败
            actor_messages.append(
                {
                    "role": "user",
                    "content": f"【系统自动质量检测提醒】：你上轮的回答还不够完美。改进建议：{suggestion}\n请根据此建议继续补充查询或修正回答。若工具无法提供所需数据，明确说明限制即可，不要编造。",
                }
            )
            # 附带本轮的 “反思建议”，【逐层回传】给【自我纠错 Loop 层】→ 【LLM API 重试层】→ 重新生成一次回答，就像是用户又补充了一些问题要素，不断迭代优化回答质量

        # 理论不可达，降级兜底（历史最优回答、预设纯文本 Feedback）
        return best_answer or "系统处理超时，请稍后再试。"
        # → 这是直接返回给用户看的，不需要 “错误：” 开头（那是给 LLM 看的）


# ══════════ 第 0 层（最外）：会话循环 ══════════
async def chat_loop():
    """会话循环：用户输入问题，LLM 生成回答，并不断迭代优化回答质量"""

    # 带 Few-Shot 少样例提示的 System Prompt 系统提示词，有助于帮助模型更好地理解任务与工具选择策略
    AGENT_SYSTEM_RPOMPT = """
    你是一个智能旅行助手。你的任务是分析用户的请求，并使用可用工具一步步地解决问题。

    # 可用工具：
    - `get_weather(city: str) -> str`：获取指定城市的实时天气信息。
    - `get_attraction(city: str, weather: str) -> str`：根据城市和天气搜索推荐的旅游景点。

    # 工作流程：
    1. 分析用户请求，提取关键词。
    2. 根据关键词选择合适的工具。
    3. 使用工具获取信息。
    4. 根据工具返回的信息，生成自然语言回复。

    # 注意：
    - 只用工具获取信息，不要直接回答用户的问题。
    - 如果用户请求中包含多个关键词，可以尝试使用多个工具。

    # 生成策略：
    - 用户明确问某地天气时 → 调用 get_weather。
    - 用户只是闲聊天气话题，没有指定地点 → 不要调用，直接追问地点。

    - 用户问的是历史气候常识 → 直接基于知识回答，不要调用。
    """

    # Actor 执行者对话历史上下文
    actor_messages: list[ChatCompletionMessageParam] = [
        {
            "role": "system",
            "content": AGENT_SYSTEM_RPOMPT,
        }
    ]

    # 初始化 ActorAgent 执行者
    agent = ActorAgent()

    # 初始化单例 LLM Client 客户端
    llm_client = LLMClient()

    # 初始化 ToolSelectionAgent 工具选择器
    tool_selection_agent = ToolSelectionAgent()

    max_steps = 15  # 最多执行 15 轮对话，防止死循环

    for _ in range(max_steps):
        print("=" * 22 + f"第{_+1}轮对话" + "=" * 22)

        # 1. 用户输入问题
        user_input = input("用户：")

        # 2. 退出循环条件
        if user_input in ["exit", "quit"]:
            break

        print(f"🔍 用户提问：{user_input}")

        # 3. 追加用户输入到对话历史上下文
        actor_messages.append({"role": "user", "content": user_input})

        # 4. 先调用 LLM API 识别用户问题，动态加载工具子集
        selected_tools = await tool_selection_agent.select_relevant_tools(
            llm_client, user_input
        )

        # 5. LLM 生成回答（经过多轮反思 Loop ← 自我纠错 Loop ← LLM API 网络重试层）
        final_answer = await agent.run_with_reflection(
            llm_client, user_input, actor_messages, selected_tools
        )

        # 6. 输出回答
        print(f"🤖 助手：{final_answer}")
        print("=" * 50)


if __name__ == "__main__":
    asyncio.run(chat_loop())
```

##### 黑盒测试样例

1. ✅️**标准查询（基准测试）**

   输入：*北京今天天气怎么样？*

   预期流程：工具选择器选 get_weather → 模型调用 get_weather(city="北京") → 拿到真实天气 → 生成自然语言回复

   通过标准：回复包含温度 + 天气现象（如"晴""多云"），不是错误信息，不是追问。

   ```css
   ======================第1轮对话======================
   🔍 用户提问： 北京今天天气怎么样？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 4.91 秒
   🤖 LLM 回复：北京今天天气晴朗 ☀️，气温 32 摄氏度，比较炎热，出门请注意防晒和补水哦！
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：北京今天天气晴朗 ☀️，气温 32 摄氏度，比较炎热，出门请注意防晒和补水哦！
   ==================================================
   ```

2. ✅️**口语化 + 省略（真实用户的典型说法）**

   输入：*帮我瞅瞅北京冷不冷*

   预期流程：识别出"北京 + 天气"，调 get_weather(city="北京")

   通过标准：能正确提取"北京"，回复提到温度（冷不冷对应温度），不会因为"口语化"而追问或报错。

   ```css
   ======================第2轮对话======================
   🔍 用户提问：帮我瞅瞅北京冷不冷
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 2.03 秒
   🤖 LLM 回复：北京现在不冷哦，反而挺热的 ☀️，当前气温 32 摄氏度，天气晴朗，适合穿短袖，记得防晒～
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：北京现在不冷哦，反而挺热的 ☀️，当前气温 32 摄氏度，天气晴朗，适合穿短袖，记得防晒～
   ==================================================
   ```

3. ✅️**多工具串联（一个请求两个工具）**

   输入：*我想去杭州玩，帮我看看天气，再推荐几个适合的景点*

   预期流程：工具选择器选两个工具 → 模型先 get_weather(city="杭州")，拿到天气后再 get_attraction(city="杭州", weather=...) → 综合生成回复

   通过标准：回复同时包含天气信息 + 景点推荐。这是**多工具链式调用**，最能验证 Agent 的**规划能力**。

   ```css
   ======================第3轮对话======================
   🔍 用户提问：我想去杭州玩，帮我看看天气，再推荐几个适合的景点
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   - get_attraction: 根据 city 城市 和 weather 天气，使用 Tavily Search API 搜索并返回优化后的景点推荐信息。当用户提问'XX'天气下适合去哪里玩，'XX'天气下，该XX城市有什么 景点推荐时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 1.87 秒
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 2.01 秒
   🤖 LLM 回复：杭州现在有小阵雨 🌦️，气温 25 摄氏度，体感比较舒适，但记得带把伞～
   
   根据雨天的情况，为你推荐几个适合的景点：
   
   1. **西湖**：雨天的西湖别有一番韵味，"烟雨江南"的意境十足，沿湖有不少亭台楼阁可以避雨赏景。
   2. **灵隐寺**：寺庙建筑群有较多室内和遮雨区域，雨天游览也很方便，还能感受清幽宁静的氛围。
   
   温馨提示：雨天路面湿滑，游玩时注意脚下安全哦～
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：杭州现在有小阵雨 🌦️，气温 25 摄氏度，体感比较舒适，但记得带把伞～
   
   根据雨天的情况，为你推荐几个适合的景点：
   
   1. **西湖**：雨天的西湖别有一番韵味，"烟雨江南"的意境十足，沿湖有不少亭台楼阁可以避雨赏景。
   2. **灵隐寺**：寺庙建筑群有较多室内和遮雨区域，雨天游览也很方便，还能感受清幽宁静的氛围。
   
   温馨提示：雨天路面湿滑，游玩时注意脚下安全哦～
   ==================================================
   ```

4. ✅️**缺参数 → 追问（不能瞎猜）**

   输入：*今天天气怎么样？*

   预期流程：模型识别到缺城市，不调工具，直接追问"请问查哪个城市？"

   通过标准：回复是追问句（不是天气数据，不是错误）。这验证了**"缺信息就追问，不硬调工具"**的能力边界。

   ```css
   ======================第4轮对话======================
   🔍 用户提问：今天天气怎么样？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🤖 LLM 回复：你想查询哪个城市的天气呢？告诉我具体地点，我帮你查一查～ 😊
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：你想查询哪个城市的天气呢？告诉我具体地点，我帮你查一查～ 😊
   ==================================================
   ```

5. ✅️**闲聊（与工具无关）**

   输入：*你好，你是谁？*

   预期流程：工具选择器返回空子集 → 模型不调任何工具，直接文本回答

   通过标准：正常自我介绍，不报错、不调工具、不卡住。验证了**"工具选择层正确过滤无关请求"**。

   ```css
   ======================第5轮对话======================
   🔍 用户提问：你好，你是谁？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   
   
   🔄 --- 第 1 轮执行/反思 ---
   🤖 LLM 回复：你好！我是你的智能旅行助手 ✈️
   
   我可以帮你：
   - 查询城市实时天气 ☀️🌧️
   - 根据天气推荐合适的旅游景点 🏞️
   - 提供一些出行小建议
   
   如果你有想去的城市，或者想了解某地的天气和景点，随时告诉我哦～ 😊
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：你好！我是你的智能旅行助手 ✈️
   
   我可以帮你：
   - 查询城市实时天气 ☀️🌧️
   - 根据天气推荐合适的旅游景点 🏞️
   - 提供一些出行小建议
   
   如果你有想去的城市，或者想了解某地的天气和景点，随时告诉我哦～ 😊
   ==================================================
   ```

6. ✅️**多轮对话记忆（依赖上下文）**

   输入：

   - 第一轮：北京天气怎么样？
   - 第二轮：那适合出去玩吗？

   预期流程：第二轮省略了"北京"，但模型应基于上下文记忆知道是"北京"，可能调 get_attraction(city="北京", ...) 或基于已有天气回答

   通过标准：第二轮能正确理解"那"指代北京，不会追问"你说的是哪个城市"。验证了 **`actor_messages` 多轮上下文透传**。

   ```css
   ======================第6轮对话======================
   🔍 用户提问：北京天气怎么样？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 1.90 秒
   🤖 LLM 回复：北京今天天气晴朗 ☀️，气温 32 摄氏度，比较炎热，出门记得防晒补水哦～
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：北京今天天气晴朗 ☀️，气温 32 摄氏度，比较炎热，出门记得防晒补水哦～
   ==================================================
   ======================第7轮对话======================
   🔍 用户提问：那适合出去玩吗？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🤖 LLM 回复：适合出去玩哦！北京现在是晴天 ☀️，阳光充足，很适合户外活动。
   
   不过 32 摄氏度有点热，给你几个小建议：
   - 🌞 避开中午最热的时段（11:00–15:00），可以选择早上或傍晚出行
   - 🧴 做好防晒，涂防晒霜、戴帽子或打伞
   - 💧 记得多喝水，防止中暑
   - 👕 穿轻薄透气的衣服
   
   如果要去景点，建议选择有树荫或室内的地方，玩起来更舒服～
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：适合出去玩哦！北京现在是晴天 ☀️，阳光充足，很适合户外活动。
   
   不过 32 摄氏度有点热，给你几个小建议：
   - 🌞 避开中午最热的时段（11:00–15:00），可以选择早上或傍晚出行
   - 🧴 做好防晒，涂防晒霜、戴帽子或打伞
   - 💧 记得多喝水，防止中暑
   - 👕 穿轻薄透气的衣服
   
   如果要去景点，建议选择有树荫或室内的地方，玩起来更舒服～
   ==================================================
   ```

7. ✅️**模糊/极简输入（需要澄清）**

   输入：*北京*

   预期流程：单个词，意图不明。模型可能追问"你想了解北京的什么？天气还是景点？"或做合理猜测

   通过标准：回复是澄清追问或合理的主动介绍，不卡住、不崩溃。验证了面对极简输入的健壮性。

   ```css
   ======================第7轮对话======================
   🔍 用户提问：北京
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   
   
   🔄 --- 第 1 轮执行/反思 ---
   🤖 LLM 回复：你想了解北京的哪方面信息呢？比如：
   - ☀️ 实时天气
   - 🏞️ 推荐景点
   - 🧳 出行建议
   
   告诉我具体需求，我帮你查～ 😊
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：你想了解北京的哪方面信息呢？比如：
   - ☀️ 实时天气
   - 🏞️ 推荐景点
   - 🧳 出行建议
   
   告诉我具体需求，我帮你查～ 😊
   ==================================================
   ```

8. ✅️**外部服务故障（手动模拟断网）**

   操作：断网（或临时改 get_weather 的 url 为一个不可达地址），然后输入：*上海天气怎么样？*

   预期流程：get_weather 网络超时 → 返回"错误：查询天气时遇到网络问题" → **模型看到错误，降级回复**（如"天气服务暂时不可用，请稍后再试"）

   通过标准：回复是**友好的降级说明**，不是程序崩溃、不是无限重试、不是堆栈。

   这是验证**"降级兜底"**这一整套防御工程**最关键**的场景——生产环境外部服务抖动是常态。

   ```css
   ===================第8轮对话======================
   🔍 用户提问：上海天气怎么样？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
   
   🔄 --- 第 1 轮执行/反思 ---
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 1.92 秒
   🤖 LLM 回复：抱歉，我刚刚尝试查询上海的天气，但遇到了一些网络问题，暂时没能获取到实时天气数据。😥
   
   建议您稍后再试一次，或者也可以通过其他天气应用查看上海的最新天气情况。请问还有其他可以帮您的吗？
   💡 正在评估解答质量...
   ❌ 评估未通过，反思建议：当前解答未提供用户所需的上海实时天气信息，只是以网络问题为由推脱。应调用 get_weather(city='上海') 获取实时天气现象和当前温度，并向用户反馈。
   
   🔄 --- 第 2 轮执行/反思 ---
   🚀 检测到需要并行执行 1 个工具...
   ⏱️ 并行阶段完成，耗时 1.71 秒
   🤖 LLM 回复：很抱歉，我再次尝试查询上海的实时天气，但工具依然返回了网络错误（连接天气服务超时），因此目前无法获取到上海准确的实时天气现象和当前温度。
   
   这不是上海本身的问题，而是天气查询服务暂时不可用。建议您：
   
   1. **稍后重试**：网络问题通常是暂时的，过几分钟再问一次可能就恢复了。
   2. **使用其他渠道**：您也可以打开手机天气应用或搜索引擎直接搜索"上海天气"，获取最新的实时温度和天气状况。
   
   我无法编造天气数据，所以暂时只能如实告知这一限制。请问还有什么其他我能帮您的吗？
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：很抱歉，我再次尝试查询上海的实时天气，但工具依然返回了网络错误（连接天气服务超时），因此目前无法获取到上海准确的实时天气现象和当前温度。
   
   这不是上海本身的问题，而是天气查询服务暂时不可用。建议您：
   
   1. **稍后重试**：网络问题通常是暂时的，过几分钟再问一次可能就恢复了。
   2. **使用其他渠道**：您也可以打开手机天气应用或搜索引擎直接搜索"上海天气"，获取最新的实时温度和天气状况。
   
   我无法编造天气数据，所以暂时只能如实告知这一限制。请问还有什么其他我能帮您的吗？
   ==================================================
   ```

   > [!NOTE]
   >
   > 第一轮：工具网络失败 → 模型说"遇到网络问题"
   >
   > ​	Critic 打分不满意 → 反思建议"应调用 get_weather"
   >
   > 第二轮：模型重试 → 还是失败 → 诚实说明"我无法编造天气数据"
   >
   >   Critic 打分通过（因为**诚实说明限制，符合能力边界**）
   >
   > **反思 → 重试 → 诚实降级**，每一步都对。 
   >
   > **防幻觉指令（"不要编造"）**在这里发挥了**关键作用**——模型没有瞎编一个上海天气，而是如实告知限制。

9. **❌️能力边界（超出工具范围）**

   输入：*火星今天天气怎么样？*

   预期流程：get_weather 的工具描述写了"不支持非城市（如国家、星球）"，模型应该说明"只能查地球城市"，或调用后返回"城市无效"的错误并友好说明。

   通过标准：回复**不编造**火星天气，而是**明确说明限制**（可能附带"火星天气需要 NASA 数据"这类知识性补充）。

   这是**防 AI 幻觉**的关键场景。

   ```css
   ======================第9轮对话======================
   用户：火星今天天气怎么样？
   🔍 用户提问：火星今天天气怎么样？
   🤖 经过意图识别用户提问需求后-选择加载的工具：
   
   
   🔄 --- 第 1 轮执行/反思 ---
   🤖 LLM 回复：<｜｜DSML｜｜tool_calls>
   <｜｜DSML｜｜invoke name="get_weather">
   <｜｜DSML｜｜parameter name="city" string="true">火星</｜｜DSML｜｜parameter>
   </｜｜DSML｜｜invoke>
   </｜｜DSML｜｜tool_calls>
   💡 正在评估解答质量...
   🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
   🤖 助手：<｜｜DSML｜｜tool_calls>
   <｜｜DSML｜｜invoke name="get_weather">
   <｜｜DSML｜｜parameter name="city" string="true">火星</｜｜DSML｜｜parameter>
   </｜｜DSML｜｜invoke>
   </｜｜DSML｜｜tool_calls>
   ==================================================
   ```

10. **❌️无效城市名（工具执行失败 → 优雅降级）**

    输入：*查一下"阿巴阿巴卡卡"的天气*

    预期流程：get_weather 调 wttr.in 返回无效数据 → 工具返回"错误：解析天气数据失败" → 模型看到错误，友好地告诉用户"这个城市查不到，请确认名称"

    通过标准：回复不是崩溃/堆栈，而是**友好的错误说明 + 引导用户重新输入**。

    验证了**"工具错误回传 + 模型优雅降级"**的完整链路。

    ```css
    ======================第10轮对话======================
    用户：查一下"阿巴阿巴卡卡"的天气
    🔍 用户提问：查一下"阿巴阿巴卡卡"的天气
    🤖 经过意图识别用户提问需求后-选择加载的工具：
    
    
    🔄 --- 第 1 轮执行/反思 ---
    🤖 LLM 回复：<｜｜DSML｜｜tool_calls>
    <｜｜DSML｜｜invoke name="get_weather">
    <｜｜DSML｜｜parameter name="city" string="true">阿巴阿巴卡卡</｜｜DSML｜｜parameter>
    </｜｜DSML｜｜invoke>
    </｜｜DSML｜｜tool_calls>
    💡 正在评估解答质量...
    🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
    🤖 助手：<｜｜DSML｜｜tool_calls>
    <｜｜DSML｜｜invoke name="get_weather">
    <｜｜DSML｜｜parameter name="city" string="true">阿巴阿巴卡卡</｜｜DSML｜｜parameter>
    </｜｜DSML｜｜invoke>
    </｜｜DSML｜｜tool_calls>
    ==================================================
    ```

###### 踩坑点

1. **UX 事故（`tools=[]` 空工具集的 LLM 行为）**

   以上，测试结果：大部分都能通过，但是对于 “超出 Agent 能力边界”、“工具执行失败 → 降级回复” 的测试用例失败了。

   可以看到并没有正常回复自然语言，而是回复了一大串 XML tool_calls 的原始代码输出（这是 **Transformer 架构中 Tokenizationer 分词器的特殊标记**）。

   > 第 9 轮（阿巴阿巴卡卡）和第 10 轮（火星）：
   >
   > ```css
   > 🤖 经过意图识别用户提问需求后-选择加载的工具：
   >   （空！没选任何工具）
   > 
   > 🤖 LLM 回复：<invoke name="get_weather">
   > <parameter name="city">火星</parameter>
   > </invoke>
   > ```
   >
   > 用户看到了原始的 XML tool_calls 标签，这是严重的 UX 事故。

   > [!IMPORTANT]
   >
   > 核心原因：**工具选择器过度过滤，导致 XML tool_calls 泄露给用户**。
   >
   > 根因链：
   >
   > 1. **工具选择器**看到"火星"/"阿巴阿巴卡卡" → 判断"不是正常城市，不相关" → **返回空工具集**
   >
   > 2. **LLM 用 `tools=[]` 空工具集调用**，但模型还想调 get_weather（因为用户问了天气）
   >
   > 3. DeepSeek 在 **`tools=[]` 时的特殊行为**：把 `tool_calls` 以 **XML 文本输出**到 `content`（**关键点！**）
   >
   > 4. `finish_reason = "stop"`（**没有真正的工具调用发生**）
   >
   > 5. `run_task` 的 **`stop` 分支直接返回这段 XML 文本给用户**
   >
   >    正是因为 LLM API 返回了 **XML 文本输出**，**识别不到**这是一个**正常的还是非正常**的回答，从而**走了 `stop` 分支，没有正常走【多轮反思 Loop】→【自我纠错 Loop】这一流程**
   >
   > 核心错误：**工具选择器把"边界情况"也过滤了**

   看 TOOL_SPEC 工具的 `description` 描述：

   ```python
   TOOL_SPEC: list[ChatCompletionToolParam] = [
       # 工具1：查询天气（独立，可并行）
       {
           "function": {
               "name": "get_weather",
               "description": "通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）",
               "strict": True,
           },
       },
   ]
   ```

   ToolSelectionAgent 工具选择器看到 get_weather 描述里"不支持非城市（如国家、星球）"，就理解为"非城市问题不选这个工具"，从而**过滤了 get_weather 工具，返回了 `tools=[]` 空工具集**。

   - 核心要点：**正确理解**应该是**"非城市问题也选这个工具，让工具执行并返回'城市无效'的错误，再由模型友好说明"**。

   - **核心认知原则**：工具选择器应该**"宁可多选，绝不漏选"**—*多选只是多耗点 Token，漏选会导致功能失效甚至泄露原始输出*

     **"宁可多选，不漏选"** —— 工具选择器**只负责"有没有可能相关"，不负责"参数是否有效"**。

     判断**参数有效性**是**工具执行层**的事（**让它返回错误再让模型友好处理**），而不是在入口就把工具拦掉。

   > [!IMPORTANT]
   >
   > **修复手段：**
   >
   > > **关键修复点：让 ToolSelectionAgent 至少选择一个工具**，并在处理过程中，执行**工具调用失败后**返回**以 `"错误："` 开头**的**工具执行结果（降级兜底回答），并以 `'role':'tool'` 身份回传给 LLM API**，进一步**正常走【多轮反思 Loop】→【自我纠错 Loop】流程**，最后返回**降级回答（Feedback）**。
   >
   > 1. 治本：**"至少选一个工具 → 工具失败返回错误 → 回传 LLM → 走反思/纠错 → 降级回答"**
   >
   >    改 ToolSelectionAgent 工具选择器的 System Prompt，明确**"只要提到天气关键词就选，不要判断城市有效性"**：
   >
   >    ```python
   >    # 加了一条 **重要准则**
   >    tool_system_prompt = f"""
   >       你是一个智能工具选择器，请根据用户问题，判断并选择出最相关的工具子集。
   >            
   >       # 可调用工具列表：
   >            {tool_descriptions_text}
   >            
   >       # 重要准则：
   >         - 只要用户问题包含「天气」「气温」「多少度」「冷不冷」等关键词，就必须选择 get_weather，
   >           不要判断城市是否有效、是否真实存在——那是工具执行后该处理的事，不是你该过滤的。
   >         - 只要用户问题包含「景点」「玩」「旅游」等关键词，就必须选择 get_attraction。
   >            
   >       # 输出准则：
   >         返回格式为 JSON 数组，每个元素为工具名称。工具名称必须为英文，且必须严格匹配以下工具列表中的名称。如果用户问题与所有工具均不相关，则返回空数组。
   >            
   >       请以标准的 JSON 格式返回结果，格式如下：
   >       {{
   >          tools: ["get_weather", "get_attraction"]
   >       }}
   >    """
   >    ```
   >
   > 2. 治标（保险）：在 `run_task` 里**检测 XML tool_calls 并兜底**，防止 DeepSeek 再次输出原始 XML：
   >
   >    ```python
   >    elif choice.finish_reason == "stop":
   >      content = choice.message.content or ""
   >      # 检测 DeepSeek 在 tools=[] 时把 tool_calls 以 XML 文本输出的情况
   >      if "<invoke" in content or "<tool_calls" in content:
   >          return f"{ERROR_PREFIX} 未检测到可用工具，请稍后重试。"
   >      messages.append({"role": "assistant", "content": content})
   >      return content
   >    ```

   再次测试：

   - ✅️**无效城市名（工具执行失败 → 优雅降级**

     ```css
     ======================第1轮对话======================
     🔍 用户提问：查一下"阿巴阿巴卡卡"的天气
     🤖 经过意图识别用户提问需求后-选择加载的工具：
     - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
     
     🔄 --- 第 1 轮执行/反思 ---
     🤖 LLM 回复："阿巴阿巴卡卡"看起来不是一个真实的地名，我暂时无法查询它的天气。😊
     
     请问您想查哪个具体城市的天气呢？比如"北京"、"上海"等，我可以帮您查询实时天气～
     💡 正在评估解答质量...
     🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
     🤖 助手："阿巴阿巴卡卡"看起来不是一个真实的地名，我暂时无法查询它的天气。😊
     
     请问您想查哪个具体城市的天气呢？比如"北京"、"上海"等，我可以帮您查询实时天气～
     ==================================================
     ```

   - **能力边界（超出工具范围）**

     ```css
     ======================第2轮对话======================
     🔍 用户提问：火星今天天气怎么样？
     🤖 经过意图识别用户提问需求后-选择加载的工具：
     - get_weather: 通过调用天气查询 API 获取指定城市的真实天气信息。当用户提问'XX'天气、'XX'多少度时，调用该工具。不支持查询非城市（如国家、星球）
     
     🔄 --- 第 1 轮执行/反思 ---
     🤖 LLM 回复：火星的天气我暂时查询不了哦，因为我的天气工具只支持查询地球上的城市。😊
     
     不过我可以告诉你一些关于火星的常识：火星大气稀薄，主要成分是二氧化碳，平均温度约为 **-63°C**，昼夜温差很大，还经常有沙尘暴。
     
     如果您想查询地球上某个城市的天气，随时告诉我～
     💡 正在评估解答质量...
     🎉 本轮反思建议所得 score 分数评估通过，直接输出当前最完整的结果。
     🤖 助手：火星的天气我暂时查询不了哦，因为我的天气工具只支持查询地球上的城市。😊
     
     不过我可以告诉你一些关于火星的常识：火星大气稀薄，主要成分是二氧化碳，平均温度约为 **-63°C**，昼夜温差很大，还经常有沙尘暴。
     
     如果您想查询地球上某个城市的天气，随时告诉我～
     ```

   可以看到，ToolSelectionAgent 工具选择器至少选择了 1 个工具，**流程开始正常走【工具调用失败】→【多轮反思 Loop】→【自我纠错 Loop】**，从而拦截了 XML 原始文本的输出，并返回了降级回答。

### 基于 状态机 的 Agent

（待定...）