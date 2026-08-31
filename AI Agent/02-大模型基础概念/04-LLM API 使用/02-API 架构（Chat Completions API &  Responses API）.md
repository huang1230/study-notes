# 为什么会有两套 API？

# Chat Completions API（“无状态”）

OpenAI 的 Chat Completions API是一个**对话式AI接口**，通过传入消息列表并指定模型来获取AI响应。它支持**流式输出、函数调用、多模态输入**和**结构化输出**，是最常用的LLM API之一。

> [!TIP]
>
> OpenAI 现在在大力提倡使用新的 **[Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses)**，并将其定位为未来构建 AI 应用（尤其是 AI 智能体）的核心接口。

## `chat.completions.create` 构建对话消息

- 发起一个请求，最核心的是指定**使用哪个模型**以及**对话内容是什么**。

```python
from openai import OpenAI

# ============================================================
# 第一步：构建 OpenAI 客户端
# ============================================================
llm_client = OpenAI(
    api_key=API_KEY, # API KEY
    base_url=BASE_URL, # 调用的 API 地址
)

# ============================================================
# 第二步：构建对话消息
# ============================================================
messages = [
    {
        "role": "system",
        "content": "你是一位有20年经验的资深软件架构师。回答时请从技术架构的角度分析，使用专业但易懂的语言，并给出实际建议。",
    },
    {"role": "user", "content": "Python 和 JavaScript 有什么区别？"},
]


# ============================================================
# 第三步：调用 LLM 对话 API
# ============================================================
response = llm_client.chat.completions.create(
    model=MODEL,  # 底层选用的模型名称
    messages=cast(list[ChatCompletionMessageParam], messages),  # 传递的 Prompt 提示词
    max_tokens=1024,  # 生成回应的最大 token 数量
    temperature=0.7,  # 温度参数：生成回应的随机性，0.7 表示随机性适中（0~2）
    stop=["\n\n\n"],  # 停止生成回应的标记（结束符）
    stream=False,  # 是否流式返回
)
```

### `response` AI 回应结果

在 Chat Completions 中，你会得到一个包含 `choices` 的数组，每个 `choices` 又包含一个 **`message` 回话的消息**。

```python
print(response)

{
    "id": "7d35c1b9-ce06-4de1-aaf1-597f6aac229f",
    "choices": [
        {
            "finish_reason": "stop",
            "index": 0,
            "logprobs": null,
            "message": {
                "content": "\u5df2\u4e3a\u60a8\u529e\u7406\u9000\u8d27\uff0c\u5e76\u8865\u507f\u4f18\u60e0\u5238\u4e00\u5f20\uff0c\u7a0d\u540e\u5230\u8d26\uff0c\u8bf7\u7559\u610f\u67e5\u6536\u3002",
                "refusal": null,
                "role": "assistant",
                "annotations": null,
                "audio": null,
                "function_call": null,
                "tool_calls": null,
                "reasoning_content": "\u6211\u4eec\u9700\u8981\u56de\u7b54\u7528\u6237\u3002\u9700\u8981\u6839\u636e\u4e1a\u52a1\u89c4\u5219\uff1a\u9000\u8d27\u539f\u56e0\u201c\u7834\u635f\u201d\uff1a\u7acb\u5373\u529e\u7406\u9000\u8d27\u5e76\u8865\u507f\u4f18\u60e0\u5238\u3002\u8f93\u51fa\u76f4\u63a5\u56de\u590d\u6587\u6848\u4e0d\u8d85\u8fc750\u5b57\u3002\u7528\u6237\u8bf4\u201c\u6211\u7684\u8ba2\u5355\u7834\u635f\u4e86\u201d\uff0c\u5e94\u5224\u65ad\u4e3a\u7834\u635f\u3002\u9700\u8981\u7ed9\u51fa\u56de\u590d\u6587\u6848\uff0c\u529e\u7406\u9000\u8d27\u5e76\u8865\u507f\u4f18\u60e0\u5238\u3002\u7b80\u6d01\u3002\u6ce8\u610f\u4e0d\u8d85\u8fc750\u5b57\u3002\u53ef\u4ee5\uff1a\u201c\u5df2\u4e3a\u60a8\u529e\u7406\u9000\u8d27\uff0c\u5e76\u5c06\u8865\u507f\u4f18\u60e0\u5238\uff0c\u7a0d\u540e\u5230\u8d26\uff0c\u8bf7\u6ce8\u610f\u67e5\u6536\u3002\u201d \u5b57\u6570\u5c11\u3002"
            }
        }
    ],
    "created": 1787571898,
    "model": "deepseek-v4-pro",
    "object": "chat.completion",
    "metadata": null,
    "moderation": null,
    "service_tier": null,
    "system_fingerprint": "a307abda487cd1b463329ccb945ce396",
    "usage": {
        "completion_tokens": 109,
        "prompt_tokens": 169,
        "total_tokens": 278,
        "completion_tokens_details": {
            "accepted_prediction_tokens": null,
            "audio_tokens": null,
            "reasoning_tokens": 87,
            "rejected_prediction_tokens": null,
            "text_tokens": null
        },
        "prompt_tokens_details": {
            "audio_tokens": null,
            "cache_write_tokens": null,
            "cached_tokens": 128,
            "image_tokens": null,
            "text_tokens": null
        },
        "prompt_cache_hit_tokens": 128,
        "prompt_cache_miss_tokens": 41
    }
}
```

整个响应结构可以被看作一个信封：

- **信封上层**（`id`, `created`, `model`, `usage`）：**这次通信的元数据**，包括唯一 ID、时间、用了哪个模型、花了多少钱
- **信封内部**（`choices`）包含**实际的通信内容**，即模型生成的文本（`message.content`），以及生成结束的原因（`finish_reason`）

#### 字段解读

| 字段路径                                           | 作用                                          | 本例值/可能值                                                |
| :------------------------------------------------- | :-------------------------------------------- | :----------------------------------------------------------- |
| **顶层**                                           |                                               |                                                              |
| `id`                                               | 请求唯一标识，用于追踪和调试                  | `"7d35c1b9-..."` (UUID)                                      |
| `object`                                           | 对象类型，固定为 `chat.completion`            | `"chat.completion"`                                          |
| `created`                                          | 响应生成的Unix时间戳                          | `1787571898`                                                 |
| `model`                                            | 实际响应的模型名称                            | `"deepseek-v4-pro"`                                          |
| `system_fingerprint`                               | 后端配置指纹，用于调试                        | `"a307ab..."`                                                |
| **计费用量 (`usage`)**                             |                                               |                                                              |
| `usage.total_tokens`                               | 本次请求总Token消耗                           | `278`                                                        |
| `usage.prompt_tokens`                              | 输入（提示词）消耗Token                       | `169`                                                        |
| `usage.completion_tokens`                          | 输出（回复）消耗Token                         | `109`                                                        |
| `usage.prompt_tokens_details.cached_tokens`        | 命中缓存的输入Token数（价格更低）             | `128`                                                        |
| `usage.completion_tokens_details.reasoning_tokens` | 推理模型内部思考消耗Token                     | `87`                                                         |
| **核心回复 (`choices[0]`)**                        |                                               |                                                              |
| **`choices[0].finish_reason`**                     | **生成结束原因**                              | **`"stop"` (正常结束) <br />`"length"` (超长截断) `"content_filter"` (被过滤)<br />`tool_calls`（申请调用工具）<br />`function_call`（工具调用）** |
| `choices[0].message.role`                          | 回复角色                                      | `"assistant"`                                                |
| **`choices[0].message.content`**                   | **实际可见的文本回复**                        | `"已为您办理退货..."`                                        |
| `choices[0].message.refusal`                       | 若因安全政策拒绝回答，则此字段有内容          | `null` 或拒绝理由                                            |
| `choices[0].message.reasoning_content`             | 推理模型的 CoT 思维链内部思考过程（仅调试用） | `"我们需要回答用户..."`                                      |

## 基本对话

### `model` 模型选择

核心作用：指定要使用的 AI 模型ID，例如 `gpt-4o`、`gpt-4o-mini` 等。不同模型在能力、性能和价格上有所差异。

### `messages` 数组（对话历史上下文）

核心作用：**一个消息对象的数组**，代表了**整个对话的上下文**。每个消息对象都包含 **`role`** 和 **`content` 字段**。

#### `role` 角色

LLM 基本都是 **`提问-对话`** 的来回环节，它分为 4 种角色：

> **输入给 LLM 模型的上下文结构：`[System Prompt] + [User Prompt] + [Assistant Prompt]`**

| 角色                   | 发送者      | 用途                     | 是否必需       |
| :--------------------- | :---------- | :----------------------- | :------------- |
| `system` / `developer` | 开发者/系统 | 设定AI的全局行为指令     | 否（但推荐）   |
| `user`                 | 终端用户    | 提出请求、问题或指令     | **是**         |
| `assistant`            | AI模型      | 保存历史回复，传递上下文 | 多轮对话时必需 |
| `tool`                 | 你的程序    | 将函数执行结果返回给模型 | 函数调用时必需 |

> [!IMPORTANT]
>
> 核心原则：
>
> - **`messages` 消息数组**必须按**时间顺序**排列：
>
>   **`system/developer` → 最早的 `user` → 对应的 `assistant` → 下一个 `user` → ...**
>
>   - `system`/`developer` 角色只能出现在消息数组的**最开头**，且**只能有一条**
>
> - 在使用 `tool` 时，**`assistant` 的 `tool_calls` 消息**必须出现**在对应的 `tool` 消息之前**

- **`system` / `developer`**

  描述：**System Prompt 系统提示词**-**每一轮对话**都会**前置**到**对话上下文顶部**

  作用：常用于**角色设定、规则约束、背景指令**...，对于o1等新模型，建议使用 `developer` 角色。

  ```typescript
  {
    "messages": [
      {
        "role": "system",
        "content": "你是一位资深Python工程师，擅长用简洁清晰的语言解释技术概念。回答时请尽量使用中文，并附带代码示例。"
      },
      {
        "role": "user",
        "content": "什么是闭包？"
      }
    ]
  }
  
  
  {
    "model": "o1-mini",
    "messages": [
      {
        "role": "developer",
        "content": "你是一位数学教授，回答需要严谨、分步骤推导，并鼓励学生提问。"
      },
      {
        "role": "user",
        "content": "请证明勾股定理。"
      }
    ]
  }
  ```

- **`user`**

  描述：**User Prompt 终端用户输入的提示词**，可以有**多个**

  ```typescript
  {
    "messages": [
      {
        "role": "user",
        "content": "给我写一首关于春天的五言绝句。"
      }
    ]
  }
  ```

- **`assistant`**

  描述：**Assistant Prompt 由 LLM 模型之前回复的内容**，可**添加**到**对话历史上下文**继续发送，用于**保存多轮对话的历史记录**

  作用：**短期记忆，防止 LLM “遗忘” 之前的内容**

  ```python
  {
    "messages": [
      {
        "role": "system",
        "content": "你是一位友好的导游。"
      },
      {
        "role": "user",
        "content": "北京有哪些必去的景点？"
      },
      {
        "role": "assistant",
        "content": "北京有很多著名景点，比如故宫、长城、天坛和颐和园。您对哪一类景点更感兴趣呢？"
      },
      {
        "role": "user",
        "content": "我对历史遗迹比较感兴趣。"
      }
    ]
  }
  ```

  > 加上 **CoT 思维链**，给出 **`reasoning_content`** ：模型的推理步骤

  ```python
  # CoT Chain-of-Thought Prompt 链式思维提示
  messages = [
      {
          "role": "system",
          "content": "一个商店打8折促销，某商品原价250元。小明有该商店的会员卡，可以额外享受折上9折。请问小明买这件商品需要付多少钱？",
      },
      {
          "role": "user",
          "content": "请一步一步地思考，展示计算过程。",
      },
  ]
  
  answer = response.choices[0].message.content
  print(response.choices[0].dict())
  # {"role": "assistant", "content": '...', "reasoning_content": '...' }
  ```

##### `system` 与 `user` 的关系（设计哲学）

在编程语言中，可以把 **`system` 系统提示词**与 **`user` 用户提示词** 比喻成 **“函数”** 与 **“函数参数”** 的关系。

> 优先级：**`system` > `user`**

1. **分离 “规则” 与 ”数据“**：

   | 编程概念                    | LLM API 概念         | 核心作用                                           |
   | --------------------------- | -------------------- | -------------------------------------------------- |
   | **函数定义 `def...`**       | **`role: 'system'`** | 定义**不变、可复用的业务逻辑与规则**，相当于“代码” |
   | **函数参数 `arguments...`** | **`role: 'user'`**   | 提供**动态变化的输入数据**，相当于 “数据”          |

   关键点：LLM **根据 `system` 定义的规则，分析 `user` 用户输入的内容**，从而**得出一个 `assistant` 带有一定随机性的结果**。

   > 就像：程序调用一个 `def` 函数，传入对应的参数数据，最终得到一个函数调用结果。

   分离带来的关键好处：

   - **可维护性**：**修改业务规则**只需要**改 `system` 消息部分**，无需动 `user` 消息部分
   - **可复用性**：**同一个 `system` 规则**可以**处理**成千上万个**不同的 `user` 用户输入**

2. 多轮对话的启示：

   ```python
   # 第一轮：定义函数 + 传入参数
   messages = [
       {"role": "developer", "content": """
           你是一个智能客服，负责处理退货请求。
           业务规则：
           1. 如果退货原因为"破损"：立即办理退货并补偿优惠券
           2. 如果退货原因为"不合适"：可退货但需自行承担运费
           3. 其他情况：要求用户提供更多信息
           输出格式：直接给出回复文案，不超过50字
           """
       },  # 函数定义
       {"role": "user", "content": "我的订单破损了"}     # 参数1
   ]
   # 模型返回："立即为您办理退货"
   
   # 第二轮：调用同一个函数，传入新参数
   messages = [
       {"role": "developer", "content": "你是客服..."},  # 函数定义保持不变
       {"role": "user", "content": "我的订单破损了"},    # 历史参数
       {"role": "assistant", "content": "立即为您办理退货"},  # 历史返回值
       {"role": "user", "content": "那什么时候能退款？"}     # 新参数
   ]
   # 模型返回："将在3-5个工作日内退回..."
   ```

#### `content` 消息内容类型

`content` 字段不仅可以是简单的文本字符串，也支持更复杂的结构，实现**多模态交互**。

- **文本**：最常用的形式，**直接传入字符串**即可
- **图片**：通过数组形式的消息内容（`content`为数组），可以传入图片的URL或Base64编码数据。这使得模型能够“看懂”图像，进行描述、分析或基于图像回答问题
- **音频**：支持输入和输出音频，可用于构建语音对话应用

#### 底层原理

**`system`、`user`、`assistant`** 这个结构不是随意设计的，它直接对应了模型在**训练**时接触的**数据格式**。

> 核心要点：**`system` 系统提示词**一定要**放在最前面**。

- **底层逻辑**：**`system` 指令被放在对话最前面**，是因为模型在**训练**时，已经**习惯**了这种 **“指令-示例-问题”** 的格式。

  关键点：Prompt 提示词不是在跟模型 “对话”，而是给它**一段精心组织过的文本上下文。**

- **为什么重要？**

  给 LLM 模型发送的 **`[System Prompt] + [User Prompt] + [Assistant Prompt]`** 上下文本质上就是 **“数据结构设计”**。

  通过**排列 `system`、`user`、`assistant`** 的**顺序**和**内容**，来**引导模型**进行 **“角色扮演”** 和 **“分步推理”**（如 **CoT 思维链**，就是通过 **`assistant` AI 回应的消息**来**展示推理过程**）。

### 最小化 LLM API 调用示例

```python
"""
调用 LLM API
支持 OpenAI / DeepSeek / 通义千问 等兼容接口
"""

from typing import cast
from openai import OpenAI
from openai.types.chat import ChatCompletionMessageParam


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# ============================================================
# 第一步：构建 OpenAI 客户端
# ============================================================
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


# ============================================================
# 第二步：构建对话消息
# ============================================================
# messages 是一个列表，每个元素是一个字典，包含 role 和 content
# role 有三种：
#   - "system"：系统提示词，设定 AI 的角色和行为规则
#   - "user"：用户输入的消息
#   - "assistant"：AI 的回复（用于多轮对话时提供上下文）

# Prompt Engineering 提示工程
#  角色设定
messages = [
    {
        "role": "system",
        "content": "你是一位有20年经验的资深软件架构师。回答时请从技术架构的角度分析，使用专业但易懂的语言，并给出实际建议。",
    },
    {"role": "user", "content": "Python 和 JavaScript 有什么区别？"},
]


# Few-Shot Prompt 少样本提示
messages = [
    {
        "role": "system",
        "content": "你是一个情感分析助手。请判断用户评论的情感倾向，并给出情感倾向的分数（1-100分，100表示非常正面，1表示非常负面）。",
    },
    {"role": "user", "content": "这个产品太棒了，我非常喜欢！"},
    {
        "role": "assistant",
        "content": "正面",
    },
    # assistant -> AI 的回复，用于提供对话上下文
    {"role": "user", "content": "质量很差，退货了，再也不买。"},
    {"role": "assistant", "content": "负面"},
    {"role": "user", "content": "还行吧，中规中矩。"},
    {"role": "assistant", "content": "正面"},
    # 现在让 LLM 判断一条新的评论
    {"role": "user", "content": "包装破损，客服态度也不好，差评！"},
]

# CoT Chain-of-Thought Prompt 链式思维提示
messages = [
    {
        "role": "system",
        "content": "一个商店打8折促销，某商品原价250元。小明有该商店的会员卡，可以额外享受折上9折。请问小明买这件商品需要付多少钱？",
    },
    {
        "role": "user",
        "content": "请一步一步地思考，展示计算过程。",
    },
]

# ============================================================
# 第三步：调用 LLM 对话 API
# ============================================================
response = llm_client.chat.completions.create(
    model=MODEL,  # 底层选用的模型名称
    messages=cast(list[ChatCompletionMessageParam], messages),  # 传递的 Prompt 提示词
    max_tokens=1024,  # 生成回应的最大 token 数量
    temperature=0.7,  # 温度参数：生成回应的随机性，0.7 表示随机性较高（0~2）
    stop=["\n\n\n"],  # 停止生成回应的标记（结束符）
    stream=False,  # 是否流式返回
    seed=0,  # 随机种子，用于生成一致的随机结果
)


# ============================================================
# 第四步：获取并打印结果
# ============================================================
# response.choices 是一个列表，每个元素代表一个可能的回复
# 我们通常只取第一个（choices[0]）
answer = response.choices[0].message.content
print(answer)
```

## 多轮对话（保持对话历史上下文）

### 手动保持 “记忆”（“无状态” 与 上下文窗口）

> [!IMPORTANT]
>
> 核心要点：Chat Completions API 是一个**无状态（Stateless）**的接口。这意味着**模型本身不记住任何对话**。每次请求都必须**将整个对话历史（`messages` 数组）一次性完整地发送给 LLM 模型**，让 LLM 在每次循环中**读取完整对话上下文**，明白**当前所处的环境 “状态”**。
>
> 核心要点：通过使用**交替的 `user` 和 `assistant` 消息**，可以在**一次模型请求中捕获之前的对话状态**。
>
> - 若需在生成的回复**中共享上下文信息**，可以将**模型之前的 `assistant` 回复内容**作为**输入参数**，然后将其**添加**到**下一次请求的数据中**
>
> ```python
> [
>     # 第一轮对话
>     {"role": "user", "content": "What's the highest mountain in the world?"},
>     {"role": "assistant", "content": "The highest mountain in the world is Mount Everest."},
>     # 第二轮对话（包含之前的上下文）
>     {"role": "user", "content": "What is the second?"}
> ]
> ```
>
> <img src="media/Chat Completions API - 多轮对话-手动保持记忆.jpg" style="zoom:50%;" />

- **底层逻辑**：**Context Window 上下文窗口**。

  ​	每发一次请求，都是在 **“喂” 给模型**一串**完整的文本**，模型根据这串文本 **“预测” 下一个 Token 词**。它**本身没有 “记忆”，只有当下的 “输出”**。

- **为什么重要？**

  ​	所有像 **“记忆”、“多轮对话”** 这些高级功能，本质上都是开发者在**客户端**通过**文本拼接**和**管理历史消息队列**实现的。

> 后续被 Response API 给隐藏了，但建议优先理解如何手动编写 Chat Completions API，有助于帮助理解**大语言模型（LLM）的底层运行逻辑**。它就像一个“裸机”接口，让你直接和模型的本质对话。

### 示例

基于大模型的**自回归生成**特性，每次对话都把**上一次的结果**一并发送给模型 API，能让大模型在**同一个上下文环境**中推理。

核心要点：LLM 的**多轮对话**本质上就是**一个 `while` 循环**，在循环内通过**发送多次 LLM API 的请求调用**，并**手动维护一个 `messages` 对话历史上下文列表**，每次都通过 `append()` **拼接全部对话历史上下文文本**，从而达到**保持当前会话历史记录**的效果。

```python
"""
调用 LLM API
支持 OpenAI / DeepSeek / 通义千问 等兼容接口
"""

from typing import cast
from openai import OpenAI
from openai.types.chat import ChatCompletionMessageParam


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)

# 维护一个消息列表，用于存储对话历史
system_prompt = """
你是一个编程导师，擅长用简单的语言解释技术概念。你需要用中文回答用户的问题，并尽量简洁明了。

当用户说"结束"或“over”时，回复"好的，结束了"并结束对话。
"""
messages = [
    # 系统提示词
    {
        "role": "system",
        "content": system_prompt,
    },
]

# 建立一个对话轮数限制，防止意外陷入死循环
max_rounds = 5
rounds = 0

# 建立一个循环
while rounds < max_rounds:
    rounds += 1

    # 读取用户输入：
    user_input_prompt = input("请输入你的问题：")

    # 判断用户是否输入了结束标识
    if user_input_prompt.strip() == "结束" or user_input_prompt.strip() == "over":
        print("对话结束！！！")
        break  # 跳出循环

    # ✅️ User Prompt: 将用户输入添加到消息列表中
    messages.append({"role": "user", "content": user_input_prompt})

    # 构建一个用户请求，发送给 LLM 去推理
    response = llm_client.chat.completions.create(
        model=MODEL,  # 底层选用的模型名称
        messages=cast(
            list[ChatCompletionMessageParam], messages
        ),  # 传递的 Prompt 提示词
        max_tokens=1024,  # 生成回应的最大 token 数量
        temperature=0.7,  # 温度参数：生成回应的随机性，0.7 表示随机性较高（0~2）
        stop=["\n\n\n"],  # 停止生成回应的标记（结束符）
        stream=False,  # 是否流式返回
        seed=0,  # 随机种子，用于生成一致的随机结果
    )

    # 获取 AI 回复并打印结果
    answer = response.choices[0].message.content
    print(answer)

    # ✅️ Assistant Prompt: 每轮对话完之后，将 AI 的回复添加到消息列表中，否则上下文会丢失（重要！！！）
    messages.append({"role": "assistant", "content": answer or ""})

    # 后续对话，会将 System Prompt + User Prompt + 上一轮的 AI 回复作为下一轮对话的上下文发送给 LLM

print(f"已达到最大对话轮数 {max_rounds}，对话结束")
```

## 输出控制与交互模式

### `stream` 交互模式-是否流式传输

#### 核心概念

​	**默认**情况下，当向 LLM 模型发起调用请求时，它会**先生成所有输出**，再**一次性将其作为单个响应返回给客户端**，这意味着在生成较长的输出时，客户端**等待响应**的时间也会随之变**长**。

​	如果希望在 LLM 模型**继续生成响应输出**的同时，就能**开始打印和处理 LLM 模型已经生成的输出内容**，则**需要开启流式传输功能（边生成、边处理）**。

> 核心要点：流式输出是**提升用户体验**的关键技术——让用户**实时看到**模型生成的内容，而不是等待漫长的完整响应。

##### 非流式 与 流式

```css
┌─────────────────────────────────────────────────────────────────┐
│                     非流式（等待全部完成）                      │
│  用户: "推荐旅游" → 🤖 [思考 5 秒] → 一次性输出完整内容        │
│  用户感受：😴 等得好无聊...                                     │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                     流式（逐字输出）                            │
│  用户: "推荐旅游" → 🤖 推 → 荐 → 您 → 去 → 上 → 海...        │
│  用户感受：😮 哇，它在实时回复！                               │
└─────────────────────────────────────────────────────────────────┘
```

| 维度             | 非流式             | 流式               |
| :--------------- | :----------------- | :----------------- |
| **响应速度感知** | 慢（等待全部完成） | 快（实时显示）     |
| **用户体验**     | 差（空白等待）     | 好（看到进度）     |
| **工具调用处理** | 简单（一次性拿到） | 复杂（需累积拼接） |
| **Token 消耗**   | 相同               | 相同               |
| **适用场景**     | 后台处理、API 对接 | 前端交互、聊天界面 |

##### 核心优势（为什么要用它）

- **显著缩短“首字延迟”**：流式输出让客户端在 200-300 毫秒内就能收到第一个字。这种即时反馈让用户的平均等待感知时间大幅缩短，极大提升了 AI 应用的“爽感”和交互流畅度。
- **降低内存与网络压力**：对于后端服务器来说，流式输出不用一次性把几千个 Token 的巨大字符串全存在内存里再发送，而是“生成一点，发送一点”，内存占用极低。对客户端来说，数据是持续小包接收，而不是一次性下载一个大文件，减少了网络波动带来的风险。
- **支持“停止生成”功能**：当用户觉得 AI 答非所问或胡说八道时，可以点击“停止”按钮（这在 ChatGPT 中很常见）。这个功能的前端实现，就是直接中断了正在进行的流式请求。如果是非流式，这个请求已经开始就无法中断了。

##### 核心语法

###### `stream=True` 开启流式传输

OpenAI 的 Chat Completions API 中，提供了一个 **`stream` 参数**。

取值：

- **`true`：流式传输** -> 接收 **`response.choice[0].delta`** 字段
- **`false`：非流式传输** -> 接收 **`response.choice[0].message`** 字段

```python
from openai import OpenAI

llm_client = OpenAI(...)

stream = llm_client.chat.completions.create(
	model="deepseek-v4-pro",
    messages=[...],
    stream=Treu # 核心参数：启动流式传输
)
```

###### `choice[0].delta` 字段-分块响应

核心概念：

​	当**开启 `stream=True` 流式传输**时，LLM 的回应会以 **分块** 的形式通过 **SSE 事件流逐步返回**，可以通过 **`for` 循环来遍历这个事件流**，**逐个拿取**到**每个 `chunk` 分块数据（1~5个字左右）**。

> [!IMPORTANT]
>
> **关键点**：LLM 的 **`chunk` 分块数据**会被**装入 `stream.choice[0].delta` 数组字段中**，而非普通非流式的 `message`。
>
> - `delta` 是流式响应中**每个 chunk 的核心字段**，它包含了**增量数据**
>
> **存储的格式**如下：
>
> - 第一个（**`role: 'assistant'`**）：**模型开始返回响应**
> - 第二段、持续生成（**`reasoning_content`**）：**思维链，逐字"思考"**
> - 第三段、持续生成（**`content`**）：最终答案，**逐字"回答"**
> - 最后一个（**空**）：表示**传输完毕**
>
> ```json
> // stream.choice[0].delta
> [
>     // 第一个：模型开始返回响应
>     {"content": null, "role": "assistant", "tool_calls": null, "reasoning_content": ""},
>     
>     // 第二段：模型开始逐字 “思考”
>     {"content": null, "role": null, "tool_calls": null, "reasoning_content": "我们需要"},
>     {"content": null, "role": null, "tool_calls": null, "reasoning_content": "回答"},
>     {"content": null, "role": null, "tool_calls": null, "reasoning_content": "用户"},
>     {"content": null, "role": null, "tool_calls": null, "reasoning_content": "中文"},
>     {"content": null, "role": null, "tool_calls": null, "reasoning_content": "问题"},
>     ....
>     
>     // 第三段：模型开始逐字 “回答”
>     {"content": "你好", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "！", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "我", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "暂时", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "无法", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "知道", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "你是谁", "role": null, "tool_calls": null, "reasoning_content": null},
>     {"content": "，", "role": null, "tool_calls": null, "reasoning_content": null},
>     ...
> 
> 	// 最后一个：空。表示传输完成
>     {"content": "", "role": null, "tool_calls": null, "reasoning_content": null}
> ]
> ```
>
> 核心要点：**每一个 `chunk` 分块数据**都**相当于是一个 `message` 消息！**

```python
from openai import OpenAI


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


stream = llm_client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "user", "content": "你好，我是谁？"},
    ],
    stream=True,
)

print("开始生成文本：")

for chunk in stream:
    # 思考内容
    if chunk.choices[0].delta.reasoning_content is not None:
        print(chunk.choices[0].delta.reasoning_content)
    '''
    我们需要
    回答
    用户
    中文
    “
    你好
    ，
    我是
    谁
    ？”
    这是一个
    ...
    '''

    # 生成内容
    if chunk.choices[0].delta.content is not None:
        print(chunk.choices[0].delta.content)
    '''
    你
    好
    ！
    我
    无法
    知道
    你是谁
    ，
    因为你
    没有
    提供
    个人信息
    。
    ...
    '''
    
    # （可选）检查是否结束
    if chunk.choices[0].finish_reason:
        print("\n[生成完毕]")
```

#### 流式应用

##### 传输协议（SSE、WebSocket）

​	LLM 模型与客户端主要通过 **SSE（Server-Send-Events）服务器发送事件、WebSocket 全双工通信协议** 两种**传输协议**进行**响应内容**的**流式传输**。

###### 区别

| 维度           | SSE (Server-Sent Events)        | WebSocket                         |
| :------------- | :------------------------------ | :-------------------------------- |
| **通信方向**   | 单向（服务器 → 客户端）         | 双向（服务器 ↔ 客户端）           |
| **连接方式**   | 基于 HTTP（长连接）             | 独立协议（升级自 HTTP）           |
| **协议标准**   | `text/event-stream`             | `ws://` 或 `wss://`               |
| **自动重连**   | ✅ 内置（自动恢复）              | ❌ 需手动实现                      |
| **二进制数据** | ❌ 仅支持文本（UTF-8）           | ✅ 支持文本和二进制                |
| **实现复杂度** | 简单（浏览器原生支持）          | 复杂（需要额外库）                |
| **适用场景**   | 单向数据推送（如 LLM 流式输出） | 双向交互（如 ChatGPT 的实时对话） |
| **典型应用**   | OpenAI API 流式输出             | ChatGPT Web 端（用户可中断生成）  |

> **当前 LLM API 的主流**（OpenAI、DeepSeek、Anthropic）都是**基于 SSE**，因为 LLM 场景主要是**"服务器生成→客户端展示"**，不需要客户端频繁发送控制信号。而 ChatGPT Web 端使用 WebSocket 是为了提供"停止生成"等交互功能。

- SSE：

  ```css
  ┌──────────┐                    ┌──────────┐
  │  客户端   │  →  HTTP 请求  →   │  服务器   │
  │  (浏览器) │                    │  (LLM)   │
  │          │  ←  data: "北" ←   │          │
  │          │  ←  data: "京" ←   │          │
  │          │  ←  data: "天" ←   │          │
  │          │  ←  data: "气" ←   │          │
  │          │  ←  [DONE]     ←   │          │
  └──────────┘                    └──────────┘
            连接保持开启，只推送数据
  ```

- WebSocket：

  ```css
  ┌──────────┐                    ┌──────────┐
  │  客户端   │  →  WS 握手请求  →  │  服务器   │
  │  (浏览器) │  ←  连接建立   ←   │          │
  │          │  →  "生成文本"  →   │          │
  │          │  ←  "北"      ←   │          │
  │          │  ←  "京"      ←   │          │
  │          │  →  "停止"    →   │   ← 用户可中断！
  │          │  ←  确认停止  ←   │          │
  │          │  ←  连接关闭   ←   │          │
  └──────────┘                    └──────────┘
            全双工：双方随时可发送消息
  ```

| 协议          | 一句话                                                    |
| :------------ | :-------------------------------------------------------- |
| **SSE**       | "我只管推送，你只管接收" — 适合纯粹的流式输出             |
| **WebSocket** | "你说话我听着，我说你随时能打断" — 适合需要控制的交互场景 |

##### Token 使用统计

###### `stream_options` 参数

在开启 `stream=True` 的流式传输时，OpenAI API 默认**不会**在每个 chunk 中返回 Token 使用统计。要获取实际使用的 Token 数量，需要在调用 API 时传入参数 **`stream_options={"include_usage": True}`**。

开启该选项后，API 会在流的**最后一个 chunk**（此时 `chunk.choices` 通常为空数组 `[]`）中**包含一个 `usage` 字段**。

核心实现要点：

1. **请求参数**：添加 `stream_options={"include_usage": True}`
2. **提取数据**：在 `async for chunk in stream:` 循环中，判断是否存在 `chunk.usage` 并提取

```python
from openai import OpenAI

llm_client = OpenAI(...)

stream = llm_client.chat.completions.create(
	model="deepseek-v4-pro",
    messages=[...],
    stream=Treu # 核心参数：启动流式传输
    # 1. 关键参数：开启流式输出中的 Token 使用统计
    stream_options={"include_usage": True},
)


full_content = [] # 收集所有内容
useage_info = None # 记录 Token 使用情况

for chunk in stream:
    # 2. 从流的最后一个 chunk 中捕获 usage 信息
    if chunk.useage is not None:
        usage_info = chunk.usage
      
    # 如果当前 chunk 只有 usage 没有 choices（通常是最后一个额外包），跳过内容处理
    if not chunk.choices:
        continue
    
    # 处理思考过程
    if chunk.choices[0].delta.reasoning_content is not None:
        # 处理常规内容输出
        print(delta.content, flush=True, end="")
        full_content.append(delta.reasoning_content)
    
    # 处理常规内容输出
    if chunk.choices[0].delta.content is not None:
        print(delta.content, flush=True, end="")
        full_content.append(delta.content)

        
# 在循环结束时打印 Token 使用统计
if usage_info is not None:
   print("\n\n--- Token 使用情况 ---")
   print(f"输入提示词消耗的 Token 数 (Prompt): {usage_info.prompt_tokens}")
   print(f"模型生成回答（及思考过程）消耗的 Token 数 (Completion): {usage_info.completion_tokens}")
   print(f"本次请求消耗的总 Token 数 (Total): {usage_info.total_tokens}")

return "".join(full_content) if full_content else ""
```

##### 应用场景

在 OpenAI 规范中，针对如下不同场景，有不同的流式响应处理方式：

- **纯文本（Text）**
- Stream Function Calling（**流式工具函数调用 - `stream + tools`**）
- Stream Structured Output（**流式结构化输出** - **`stream + response_format`**）

##### 基础用法-纯文本流式传输

```python
from openai import OpenAI


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


stream = llm_client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "user", "content": "你好，我是谁？"},
    ],
    stream=True,
)

print("🤖 助手: ", end="")

full_response = ""

for chunk in stream:
    # 生成内容
    if chunk.choices[0].delta.content is not None:
        content = chunk.choices[0].delta.content
        print(content, end="", flush=True)  # 实时打印
        full_response += content
```

##### 异步流式输出

###### 注意事项

- **流式输出不推荐添加 `asynio.wait_for`、`async with asyncio.timeout()` 全局耗时控制**，这会导致**还处于正常输出过程中**因为**时间一到便截断 Token 输出**

- **不要手动 `break` 跳出循环**：在处理流式响应时使用了 `break` 提前退出了 `async for` 循环，会**导致抛出异常 `RuntimeError`**

  ```python
  if chunk.choices[0].finish_reason == "stop":
      break  # ❌ 触发报错的主因
  ```

###### 代码示例

```python
import asyncio
from typing import cast
from openai import AsyncOpenAI
from openai.types.chat import ChatCompletionMessageParam


class LLMClient:
    """一个通用型的 LLMClient"""

    API_KEY = "sk-xxx"
    BASE_URL = "https://api.deepseek.com"
    MODEL = "deepseek-v4-pro"

    def __init__(self):
        self.client = AsyncOpenAI(api_key=self.API_KEY, base_url=self.BASE_URL)
        self.max_tokens = 1024

    async def generator(self, user_question: str, system_prompt: str):
        message = [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_question},
        ]

        try:
            stream = await self.client.chat.completions.create(
                model=self.MODEL,
                messages=cast(list[ChatCompletionMessageParam], message),
                stream=True,
                max_tokens=self.max_tokens,  # 传入 max_tokens
                stream_options={"include_usage": True},
            )

            full_content = []
            usage_info = None

            async with stream:
                async for chunk in stream:
                    # 捕获 Token 使用情况（通常在最后一个空 choices 的 chunk 中）
                    if chunk.usage is not None:
                        usage_info = chunk.usage

                    if not chunk.choices:
                        continue

                    delta = chunk.choices[0].delta

                    # 1. 思考/推理过程 (Reasoning)
                    if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
                        print(delta.reasoning_content, flush=True, end="")

                    # 2. 正文回答内容
                    if delta.content is not None:
                        content = delta.content
                        print(content, flush=True, end="")
                        full_content.append(content)

                    # 提示：如果因达到 Token 长度限制而被截断，可以在此处记录标记
                    if chunk.choices[0].finish_reason == "length":
                        print("\n[警告：输出达到 max_tokens 限制，内容已截断]", flush=True)

            # 在流正常遍历结束后打印 Token 统计
            if usage_info is not None:
                print("\n\n--- Token 使用情况 ---")
                print(f"输入提示词 (Prompt): {usage_info.prompt_tokens}")
                print(f"模型输出 (Completion): {usage_info.completion_tokens}")
                print(f"总计消耗 (Total): {usage_info.total_tokens}")

            return "".join(full_content) if full_content else ""

        except TimeoutError:
            return "错误：请求超时，请稍后再试。"
        except Exception as e:
            return f"错误：{e!s}"


class Agent:
    """一个通用型的 Agent"""

    async def run(self, user_question: str):
        llm = LLMClient()
        system_prompt = "你是一个智能助手，请根据用户的问题生成对应的回答。"
        return await llm.generator(user_question, system_prompt)


if __name__ == "__main__":
    agent = Agent()
    user_question = "帮我输出一个50000字的小说"
    answer = asyncio.run(agent.run(user_question))
```



### `response_format` 输出格式控制

核心作用：**强制模型按照指定的结构（如 JSON）输出内容**，而不是以自然语言的形式自由发挥。

核心本质：一个 **“格式约束器”**，确保 LLM 模型吐出的**内容**能被本地代码**直接、稳定、无歧义地解析**，从而让 AI 的**输出**真正成为**可编程、可自动化处理的数据**，**而不是**需要人工阅读的**文本**。

#### 核心价值：从 “对话” 到 “数据”

- OpenAI 提供的 **`response_format` 参数** 支持**让 LLM 模型返回**一段 **JSON 格式的回应**，方便编程。

##### 区别体现

- **没有 `response_format`** 或 **`type: 'text'`** 时，**LLM 默认输出**的结果是**自然语言（纯文本）**，需要靠自己去**“猜”**和**“提取“**：

  ```css
  用户：帮我查一下北京的天气
  
  模型输出（无格式约束）：
  "好的，北京今天的天气是晴天，温度在25°C左右，空气质量良好，适合户外活动。"
  ```

  > [!WARNING]
  >
  > **核心缺陷**：
  >
  > ​	本地代码要从中**提取** “晴天”、“25℃”... 这样的**文本**，需要**依赖安全性脆弱**的**正则表达式** 或 **NLP 解析**，一旦模型的措辞**稍微有点变化**（比如说“晴朗”而非“晴天”），那么本地程序的处理就会**崩溃**，**维护起来也极其麻烦**（需编写多套正则表达式）。

- **有了 `response_format` 之后**，LLM 模型会返回**标准的 JSON 格式数据**：

  ```python
  {
    "city": "北京",
    "weather": "晴天",
    "temperature": 25,
    "air_quality": "良好",
    "advice": "适合户外活动"
  }
  ```

  核心优势：本地代码只需要使用 `json.loads()` 解析，然后按 `key` 取值即可。**稳定、可靠、零歧义**。

  这标志着 AI 输出从“需要人类解读的文本”升级为“可以被机器直接消费的数据”。

| 维度               | 无 `response_format`       | 有 `response_format`             |
| :----------------- | :------------------------- | :------------------------------- |
| **输出内容**       | 自由的、人类可读的文本     | 符合 Schema 的结构化数据         |
| **程序如何读取**   | 正则 / NLP / 人工确认      | `json.loads()` + 按 key 取值     |
| **出错率**         | 高（措辞变化导致解析失败） | 极低（结构固定）                 |
| **适用场景**       | 创意写作、聊天、总结       | 数据抽取、自动化流程、Agent 开发 |
| **生产环境推荐度** | ❌ 不推荐                   | ✅ **强烈推荐**                   |

#### 1. `text` 自然语言文本（默认）

核心语法：

```python
responses = llm_client.chat.completions.create(
    model=MODEL,
    messages=[{'role':'user', 'content': '...'}],
    response_format={"type": "text"},
)
```

#### 2. JSON 格式

*OpenAI API 提供了两种 JSON 模式，其中**第二种是强烈推荐的生产环境标准**。*

##### `"json_object"` 随机基础模式

核心概述：**仅保证**模型**返回合法的 JSON 对象**，但**不保证其结构和字段名**。

> [!WARNING]
>
> 注意事项：
>
> 1. 在**使用 `"json_object"` 格式**时，发送的 Prompt **必须包含 `JSON`、`json` 字样**，并**给出**希望模型输出的 JSON 格式的**样例**
> 2. 需要**合理设置 `max_tokens` 参数**，防止 JSON 字符串被中途截断

###### 核心语法

```python
responses = llm_client.chat.completions.create(
    model=MODEL,
    messages=[
        {
            'role': 'user', # 或 system
            'content': '...以JSON格式...' # Prompt 提示词内容必须包含 JSON/json 词的描述
        }
    ],
    response_format: {'type':'json_object'}
)
```

- **局限**：你**无法控制 JSON 里有哪些字段**。程序仍然**存在不确定性**。

  例如：模型可能返回 `{"weather": "晴"}`，也可能返回 `{"today": "晴"}`

- **适用场景**：快速原型验证，或暂时不关心具体字段名的场景

示例：

```python
def generator(user_prompt: str):
    responses = llm_client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "system",
                "content": "从用户输入中提取关键信息，以JSON格式输出。只输出JSON，不要任何额外文字。",
            },
            {"role": "user", "content": user_prompt},
        ],
        response_format={"type": "json_object"},
    )

    # 处理边界情况：
    if responses.choices[0].finish_reason == "stop":  # 正常结束
        answer = responses.choices[0].message.content
        print(answer)
    elif responses.choices[0].finish_reason == "length":  # 输出长度超过限制
        print("错误：模型响应长度超出限制。")
    elif responses.choices[0].finish_reason == "content_filter":  # 输出内容被过滤
        print("错误：模型响应内容已被过滤。")
    else:  # 其他错误
        print("错误：模型未完成响应的生成。")


generator("我叫张三，今年28岁，住在上海")
# {"name": "张三", "age": 28, "city": "上海"}

generator("我叫张三，今年28岁，现在居住在上海")
# {"姓名": "张三", "年龄": 28, "居住地": "上海"}

generator("我叫王五，今年22岁，爱好是打篮球，住在北京")
"""
{
  "name": "王五",
  "age": 22,
  "hobby": "打篮球",
  "city": "北京"
}
"""
```

可以看出，只要换个描述，LLM 模型返回的 JSON 结果就完全不一样了，这种代码既难维护，也容易漏掉边界情况。

> **什么时候用？**
>
> 基础模式唯一的适用场景是：**快速验证想法**，例如：
>
> - 你刚开始探索某个功能，不想花时间写复杂的 Schema
> - 你只是临时看看模型会不会输出 JSON
> - 后续处理有人工参与（如展示给运营人员确认）
>
> **一旦进入生产环境，务必切换到严格模式。** 它能帮你在第一时间消除大量潜在 bug。

###### 输出不确定性的缓解方案—给样例

> [!NOTE]
>
> 核心要点：
>
> ​	由于**目前 DeepSeek 仅支持 `type: 'json_object'`**，无法使用更严格的 `json_schema` 模式，所以对于 JSON 格式的输出结果**一直存在不确定性**；
>
> ​	但可以通过在 **System、User Prompt 提示词**中给出**样例、注意事项**，让 **AI 自行去判断分析**，从而**缓解** AI 回应 JSON 格式**输出结果的不确定性问题**，但始终建议采用 GPT 模型。

- **JSON Schema 校验：**

  为了弥补 DeepSeek 缺少严格校验的短板，强烈建议在代码中**自行增加一次 JSON Schema 校验**：

  - `jsonschema` 库：

    ```python
    import jsonschema
    
    # 定义你期望的 JSON 结构
    schema = {
        "type": "object",
        "properties": {
            "name": {"type": "string", "pattern": "^[\\u4e00-\\u9fa5]+$"},
            "age": {"type": "integer", "minimum": 0, "maximum": 25},
            "sex": {"type": "string", "enum": ["男", "女"]},
            "email": {"type": "string", "format": "email"},
            "hobby": {"type": "array", "minItems": 0, "maxItems": 3}
        },
        "required": ["name", "age", "sex"]
    }
    
    # 在获取模型返回 result JSON 结果后，对其进行校验
    try:
        jsonschema.validate(json.loads(result), schema)
        # 校验通过，再使用数据
    except jsonschema.ValidationError as e:
        # 处理格式不符的情况，例如重试或返回错误
        print(f"模型输出格式校验失败: {e}")
    ```

  - 手动校验：

    ```python
    import re
    from email_validator import validate_email, EmailNotValidError
    
    # 获取模型输出
    result = json.loads(response.choices[0].message.content)
    
    # 应用层校验
    if not re.match(r'^[\u4e00-\u9fa5]+$', result['name']):
        raise ValueError("姓名必须为中文")
    
    try:
        validate_email(result['email'])
    except EmailNotValidError:
        raise ValueError("邮箱格式不正确")
    ```

示例：

```python
import json
import jsonschema

from typing import cast
from openai import OpenAI
from openai.types.chat import ChatCompletionMessageParam


API_KEY = "sk-xxx"
BASE_URL = "https://api.deepseek.com"
MODEL = "deepseek-v4-pro"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


def generator(user_prompt: str):
    responses = llm_client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "system",
                "content": """
                从用户输入中提取关键信息，并以 JSON 格式输出。不要包含任何额外文字。
                请确保输出 JSON 包含以下字段：name (姓名), age (年龄), sex (性别), email (电子邮件), hobby (爱好列表)。
                
                注意事项：没有的属性可以留空字符串，不要给 null。
                
                示例输出格式：
                {"name": "张三", "age": 25, "sex": "男", "email": "zhangsan@example.com", "hobby": ["阅读", "游泳"]}
                """,
            },
            {"role": "user", "content": user_prompt},
        ],
        # 核心修正点：使用基础的 json_object 模式
        response_format={"type": "json_object"},
    )

    # 处理边界情况：
    if responses.choices[0].finish_reason == "stop":  # 正常结束
        answer = responses.choices[0].message.content
        return answer
    elif responses.choices[0].finish_reason == "length":  # 输出长度超过限制
        print("错误：模型响应长度超出限制。")
    elif responses.choices[0].finish_reason == "content_filter":  # 输出内容被过滤
        print("错误：模型响应内容已被过滤。")
    else:  # 其他错误
        print("错误：模型未完成响应的生成。")


# 定义期望获取的 JSON Schema 格式
schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string", "pattern": "^[\\u4e00-\\u9fa5]+$"},
        "age": {"type": "integer", "minimum": 0, "maximum": 25},
        "sex": {"type": "string", "enum": ["男", "女"]},
        "email": {"type": "string", "format": "email"},
        "hobby": {"type": "array", "minItems": 0, "maxItems": 3},
    },
    "required": ["name", "age", "sex"],
}


# 给了样例之后：
answer = generator("我叫张三，今年28岁，性别男，住在上海")
print(answer)
# {"name": "张三", "age": 28, "sex": "", "email": "", "hobby": []}

# 对 answer 进行 JSON Schema 验证
try:
    jsonschema.validate(json.loads(answer or ""), schema)
    # 校验通过，再使用数据

except jsonschema.ValidationError as e:
    # 处理格式不符的情况，例如重试或返回错误
    print(f"模型输出格式校验失败: {e}")

answer1 = generator("我叫李四，今年15岁，性别女，现在居住在杭州")
print(answer1)
# {"name": "李四", "age": 15, "sex": "", "email": "", "hobby": []}

answer2 = generator("我叫王五，今年22岁，性别男，爱好是打篮球，住在北京")
print(answer2)
# {"name": "王五", "age": 22, "sex": "", "email": "", "hobby": ["打篮球"]}
```

可以看到，在 Prompt 中给了样例与注意事项之后，**JSON 格式的结果输出稳定了许多**，但并**不能100%保证不会出错**，所以想要**更严格、安全的场景**，需要**切换到更高版本的 GPT 模型**使用 `json_schema`。

##### `"json_schema"` 严格定制模式

OpenAI 想要设定 LLM 模型输出回应的 JSON 内容格式，主要有 2 种场景：

- **Function Calling 函数调用**时：需要将**模型连接到**系统中的各种**工具**、**函数**和**数据**等组件

- 返回一个特定的 **JSON Schema 类型**时：希望**控制模型在响应用户请求时的输出方式是特定的 JSON Schema 格式**

  > 当使用 `tools` 参数时，模型返回的其实是结构化的工具调用参数，这与 `response_format` 有异曲同工之妙。
  >
  > 可以把 `response_format` 理解为**“没有函数名，只有参数的工具调用”**，两者是**同一个设计哲学思想**的不同应用：
  >
  > - **函数调用**：用于“模型决定要做什么”（动作）
  > - **`response_format`**：用于“模型输出什么数据”（状态）

核心作用：在保证合法 JSON 的基础上，**强制模型输出的 JSON 完全符合自定义 Schema 模式**（包括字段名、类型、是否必填、枚举值等）。

###### 核心语法

> 关键点：`"json_schema"` 严格模式的 **JSON Schema 校验**是**基于 `jsonschema` 库**的，所以对于一些可用参数，可参考它。

- **`json_schema`** 整体可以理解为**给一个无名函数定义参数**的定义。 

```python
def generator(user_prompt: str):
    responses = llm_client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "system",
                "content": "从用户输入中提取关键信息，以JSON Schema 格式输出，不要任何额外文字。",
            },
            {"role": "user", "content": user_prompt},
        ],
        response_format={
            # 核心要点：可以理解为是函数参数
            "type": "json_schema",  # 指定输出格式为 JSON Schema
            "json_schema": {  # 定义 JSON Schema
                "name": "person",  # JSON Schema 的名称
                "strict": True,  # 是否严格验证 JSON
                "description": "个人信息",  # JSON Schema 的描述
                "schema": {  # JSON Schema 的结构
                    "type": "object",  # JSON 的类型为对象
                    "properties": {  # 对象的属性
                        "name": {
                            "type": "string",  # 字段类型
                            "description": "姓名",  # 字段描述
                            "pattern": "^[\\u4e00-\\u9fa5]+$",  # 字段值校验规则（字符串）
                        },
                        "age": {
                            "type": "integer",
                            "description": "年龄",
                            # 字段值校验规则（数值）
                            "minimum": 0,  # 最小值
                            "maximum": 25,  # 最大值
                        },
                        "sex": {
                            "type": "string",
                            "description": "性别",
                            "enum": [
                                "男",
                                "女",
                            ],
                            # 字段值校验规则（枚举），必须是 "男" 或 "女"
                        },
                        "email": {
                            "type": "string",
                            "description": "电子邮件",
                            # "format": "email",  # 字段值校验规则（电子邮件格式）
                        },
                        "hobby": {
                            "type": ["array", None], # 可选的 list | None
                            "description": "爱好",
                            "items": {
                                # 子元素的类型
                                "type": "string",
                                "description": "爱好名称",
                            },
                            # 字段值校验规则（数组）
                            "minItems": 1,  # 最小长度
                            "maxItems": 3,  # 最大长度
                        },
                    },
                    "additionalProperties": False,  # 不允许有其他属性
                    "required": ["name", "age", "sex", "email", "hobby"],
                    # strict 严格模时，必须包含所有属性
                },
            },
        },
    )

    # 处理边界情况：
    if responses.choices[0].finish_reason == "stop":  # 正常结束
        answer = responses.choices[0].message.content
        print(answer)
    elif responses.choices[0].finish_reason == "length":  # 输出长度超过限制
        print("错误：模型响应长度超出限制。")
    elif responses.choices[0].finish_reason == "content_filter":  # 输出内容被过滤
        print("错误：模型响应内容已被过滤。")
    else:  # 其他错误
        print("错误：模型未完成响应的生成。")

```

- **优点**：
  - **100% 确定性**：模型永远不会输出你 Schema 之外的字段
  - **类型安全**：`temperature` 一定是数字，不会变成字符串
  - **零解析错误**：你的代码可以放心直接使用，完全无需容错逻辑
- **适用场景**：**所有生产级应用**，尤其是数据抽取、表单填写、API 调用参数生成、RAG 检索结果格式化等自动化流程
- **实践建议**：
  1. 在编写 Schema 前，先查阅所使用平台（OpenAI / DeepSeek / Azure 等）的官方文档，确认支持的字段子集
  2. 如果**平台支持有限**（如 DeepSeek），优先使用 `enum`、`minimum`/`maximum`、`minItems`/`maxItems` 等基础校验字段，将 `pattern`、`format` 等复杂校验放在**应用层**（如 Pydantic 或 `jsonschema` 库）进行**二次校验**
  3. **开启 `strict` 模式是生产环境的首选**：它能将格式要求从“建议”变为“硬性约束”，极大地提升了输出可靠性。但代价是需要遵守更严格的规则，例如 `additionalProperties` 必须为 `false`，且所有 `properties` 都必须列入 `required` 数组中。对于可选字段，可以通过 `anyOf` 配合 `{"type": "null"}` 来实现
  4. **关于 `$ref` 和 `definitions`**：这组关键字用于创建可重用的 Schema 组件，避免重复定义，是构建复杂 JSON Schema 的利器。但请注意，在部分平台的严格模式下，`$ref` 功能可能受限或不被支持
  5. **注意 Token 消耗**：使用 `response_format` 会略微增加模型的推理负担，因为它在生成过程中需要实时校验结构。但相比它带来的可靠性提升，这点成本增加通常可以忽略不计

###### 核心字段详解

根据 OpenAI 的官方文档和相关技术规范，当在 `response_format` 中使用 `json_schema` 模式时，可以定义**一系列字段**来**精确控制模型输出结果的 JSON 结构**。

下表列出了常用的核心字段及其用法，可以把它当作一份速查手册：

- **元数据字段**

  这类字段用于**描述 Schema 本身，不参与数据校验**，主要服务于**模型理解**和 **Schema 管理**。

  - **`name`**
    - **作用**：Schema 的**唯一标识名称**，用于**在 API 调用中引用这个 Schema**
    - **取值**：字符串，建议使用有意义的英文标识符，如 `"product_info"`、`"user_profile"`
    - **是否必填**：✅ 必填
  - **`description`**
    - **作用**：对 **Schema 的功能**进行**自然语言描述**，帮助模型理解它需要生成什么样的数据结构。虽然不参与校验，但**对生成质量有明显影响**
    - **取值**：字符串，如 `"从用户输入中提取个人信息"`
    - **是否必填**：❌ 可选，但强烈推荐填写
  - **`strict`**
    - **作用**：是否开启**严格模式**。开启后，**模型保证输出完全符合 Schema 定义**，且会**禁用**某些不支持的校验关键字
    - **取值**：**`true`（推荐生产环境）**或 `false`
    - **是否必填**：❌ 可选，默认为 `false`

  *****

- **JSON Schema 核心结构字段**

  这些字段定义了**数据的形状和层次结构**，是 Schema 的**主体部分**。

  - **`schema`**

    - **作用**：定义 **JSON 数据的完整结构**，是**整个 `json_schema` 的主体**

      它是一个对象，内部包含 `type`、`properties`、`required` 等字段

    - **取值**：一个 JSON 对象

    - **是否必填**：✅ 必填

    子项：

    - **`type`**
      - **作用**：指定**模型返回**的 **JSON Schema 的数据类型**，是所有数据结构定义的起点
      - **取值**：
        - `"object"`：对象
        - `"string"`：字符串
        - `"number"`：数字（浮点）
        - `"integer"`：整数
        - `"array"`：数组
        - `"boolean"`：布尔值
        - `"null"`：空值
      - **是否必填**：✅ 在每个字段定义中必填

    - **`properties`**
      - **作用**：当 `type` 为 `"object"` 时，定义该对象包含哪些具体属性。它是一个键值对集合，每个键是属性名，值是属性的 Schema 定义
      - **取值**：对象，如 `{"name": {"type": "string"}, "age": {"type": "integer"}}`
      - **是否必填**：当 `type` 为 `"object"` 时必填

  - **`required`**

    - **作用**：指**定 `properties` 中哪些字段**是**必须包含**的

      在 **`strict: true` 严格模式**下，`properties` 中的**所有字段**都**必须列入 `required` 数组**。

    - **取值**：字符串数组，如 `["name", "age"]`

    - **是否必填**：❌ 可选，但强烈推荐填写。在 `strict: true` 模式下实际上等同于必填

  - **`additionalProperties`**

    - **作用**：规定**对象是否允许包含 `properties` 中未定义的额外字段**。
    - **取值**：
      - **`false`：不允许额外字段**（**`strict: true` 严格模式下必须为 `false`**）
      - **`true`：允许额外字段**（**不推荐**）
      - 对象：定义额外字段的 Schema（较少使用）
    - **是否必填**：❌ 可选，但**建议显式设置为 `false`**

  - **`items`**

    - **作用**：当 **`type` 为 `"array"`** 时，定义**数组中每个元素**的**类型**和**结构**
    - **取值**：一个 Schema 对象，如 `{"type": "string"}` 表示字符串数组；或 `{"type": "object", "properties": {...}}` 表示对象数组
    - **是否必填**：当 `type` 为 `"array"` 时**必填**

  ****

- **JSON 字段-数据校验字段**

  这类字段用于**对 JSON 结构中每个字段值**进行**更精细的约束**，确保数据的**合法性**和**一致性**。

  - **`enum`**

    - **作用**：将 JSON 字段的值**限定**在一个预定义的**枚举选项**列表中，确保输出是**预期的几个选项之一**，**超出列表的值会被拒绝**
    - **取值**：数组，如 `["男", "女"]`、`["pending", "approved", "rejected"]`
    - **适用类型**：`string`、`number`、`integer`

  - **`number`、`integer` 数值类型**：

    - **`minimum` / `maximum`**
      - **作用**：定义数值字段的**最小值**和**最大值**，**`minimum` 包含边界值，`maximum` 包含边界值**
      - **取值**：数字，如 `"minimum": 0, "maximum": 100`
    - **`exclusiveMinimum` / `exclusiveMaximum`**
      - **作用**：与 `minimum`/`maximum` 类似，但**不包含边界值**。例如 `"exclusiveMinimum": 0` 表示值必须大于 0
      - **取值**：数字
    - **`const`** 固定数字为**常数**
    - **`default`** 数字的**默认值**
    - **`multipleOf`** 数字输出为这个值的**倍数**

  - **`string` 字符串类型**：

    - **`minLength` / `maxLength`**

      - **作用**：定义字符串字段的**最小**和**最大字符长度**
      - **取值**：整数，如 `"minLength": 1, "maxLength": 50`

    - **`pattern`**

      - **作用**：使用正则表达式**约束**字符串字段的**内容格式**。例如中文字符、手机号、身份证号等。

      - **取值**：正则表达式字符串，如 `"^[\\u4e00-\\u9fa5]+$"`（纯中文）

        ⚠️ **注意**：在 OpenAI 的 `strict: true` 模式下，此字段可能不被支持或效果有限；部分平台（如最新版 gpt-4o）已逐步支持，但需以具体 API 文档为准

    - **`format`**

      - **作用**：对字符串字段提供**预定义的格式校验**，比 `pattern` 更简洁、语义更清晰

      - **取值**：

        - `"email"`：电子邮件地址
        - `"date-time"`：ISO 8601 日期时间格式（如 `2024-01-01T12:00:00Z`）
        - `"date"`：日期格式（如 `2024-01-01`）
        - `"time"`：时间格式（如 `12:00:00`）
        - `"uri"`：URI 链接
        - `"uuid"`：UUID 格式
        - `"ipv4"` / `"ipv6"`：IP 地址

        ⚠️ **注意**：与 `pattern` 类似，在 `strict: true` 模式下可能受限于平台支持情况

  - **`array` 数组类型**：

    - **`minItems` / `maxItems`**
      - **作用**：定义**数组列表字段中**的**最小**和**最大元素数量**
      - **取值**：整数，如 `"minItems": 1, "maxItems": 3`
    - **`uniqueItems`**
      - **作用**：规定**数组中**的**元素是否必须唯一**，即不允许重复值
      - **取值**：`true` 或 `false`

  ****

- **其他高级字段**

  这类字段用于处理更复杂的逻辑，如**条件组合、引用复用**等。

  > [!WARNING]
  >
  > 注意：**`json_schema` 的根元素绝对不能是 `anyOf`、`allOf`、`oneOf`，必须是一个唯一的对象**。

  - **`anyOf` / `allOf` / `oneOf`**

    - **作用**：**组合多个 Schema 条件**

      - **`anyOf`：满足其中任意一个 Schema** 即可
      - **`allOf`**：必须同时**满足所有 Schema**
      - **`oneOf`**：必须恰好**满足其中一个 Schema**

    - **取值**：数组，元素为 Schema 对象

    - **典型用途**：实现可选字段（配合 `{"type": "null"}`）、联合类型等。例如 `"anyOf": [{"type": "string"}, {"type": "null"}]` 表示该字段可以是字符串或空值

      ```python
      {
          "type": "object",
          "properties": {
              "item": {
                  # 其中一个 Schema 
                  "anyOf": [
                      {
                          "type": "object",
                          "description": "The user object to insert into the database",
                          "properties": {
                              "name": {
                                  "type": "string",
                                  "description": "The name of the user"
                              },
                              "age": {
                                  "type": "number",
                                  "description": "The age of the user"
                              }
                          },
                          "additionalProperties": false,
                          "required": [
                              "name",
                              "age"
                          ]
                      },
                      {
                          "type": "object",
                          "description": "The address object to insert into the database",
                          "properties": {
                              "number": {
                                  "type": "string",
                                  "description": "The number of the address."
                              },
                              "street": {
                                  "type": "string",
                                  "description": "The street name."
                              },
                              "city": {
                                  "type": "string",
                                  "description": "The city of the address"
                              }
                          },
                          "additionalProperties": false,
                          "required": [
                              "number",
                              "street",
                              "city"
                          ]
                      }
                  ]
              }
          },
          "additionalProperties": false,
          "required": [
              "item"
          ]
      }
      ```

      ⚠️ **注意**：OpenAI `strict: true` 模式下对此支持有限，使用前需确认平台能力

  - **`$ref` 和 `definitions`（或 `$defs`）**

    - **作用**：`definitions` 用于定义**可复用的 Schema 组件**；**`$ref` 用于引用这些组件，避免重复定义**

    - **取值**：`"$ref": "#/definitions/Address"`

    - **示例**：

      ```json
      {
          "type": "object",
          "properties": {
              "report_date": {
                  "type": "string",
                  "description": "The date when the report was published"
              },
              "authors": {
                  "type": "array",
                  "description": "The authors of the report",
                  "items": {
                      "$ref": "#/$def/author"
                  }
              }
          },
          "required": ["report_date", "authors"],
          "additionalProperties": false,
          "$def": {
              "author": {
                  "type": "object",
                  "properties": {
                      "name": {
                          "type": "string",
                          "description": "author's name"
                      },
                      "institution": {
                          "type": "string",
                          "description": "author's institution"
                      },
                      "email": {
                          "type": "string",
                          "format": "email",
                          "description": "author's email"
                      }
                  },
                  "additionalProperties": false,
                  "required": ["name", "institution", "email"]
              }
          }
      }
      ```

    ⚠️ **注意**：OpenAI `strict: true` 模式下对 `$ref` 的支持有限，部分场景可能无法使用。DeepSeek 等第三方模型更可能不支持。

  - **`const`**

    - **作用**：将**字段的值固定为一个常量**，不允许其他值。
    - **取值**：任意 JSON 值，如 `"const": "active"`。
    - **适用类型**：所有类型

  - **`default`**

    - **作用**：为**字段指定默认值**，当模型输出中**未包含该字段时使用**

    - **取值**：任意 JSON 值

      ⚠️ **注意**：在 `strict: true` 模式下，由于所有字段都必须包含在输出中，`default` 的实际意义有限

  > [!IMPORTANT]
  >
  > **⚠️ 平台差异提醒**
  >
  > 上述字段是 JSON Schema 标准规范的能力全集，但**不同的 LLM API 平台对 `json_schema` 的支持程度差异极大**：
  >
  > | 字段                    | OpenAI `strict: true` | DeepSeek `json_schema` | 标准 JSON Schema |
  > | :---------------------- | :-------------------- | :--------------------- | :--------------- |
  > | `enum`                  | ✅ 支持                | ⚠️ 需验证               | ✅ 支持           |
  > | `minimum`/`maximum`     | ✅ 支持                | ⚠️ 需验证               | ✅ 支持           |
  > | `minItems`/`maxItems`   | ✅ 支持                | ⚠️ 需验证               | ✅ 支持           |
  > | `pattern`               | ⚠️ 部分模型支持        | ❌ 不支持               | ✅ 支持           |
  > | `format`                | ⚠️ 部分模型支持        | ❌ 不支持               | ✅ 支持           |
  > | `anyOf`/`allOf`/`oneOf` | ❌ 不支持              | ❌ 不支持               | ✅ 支持           |
  > | `$ref` / `definitions`  | ❌ 不支持              | ❌ 不支持               | ✅ 支持           |

###### 注意事项

> [!NOTE]
>
> 核心要点：由于 OpenAI 的 **Structured Outputs（`json_schema` 严格模式）** 目前只支持**有限的 JSON Schema 子集**，并非所有校验关键字都可用。
>
> > [!WARNING]
> >
> > 📌 **注意**：从 2025 年 2 月起，OpenAI 开始逐步支持 `pattern` 和 `format`，但**仅限部分模型和 API 版本**。如果你使用的是较早的 API 版本或某些不支持的模型（例如 DeepSeek），这些功能可能仍不可用；
> >
> > 这意味着“严格模式”（Structured Outputs，即指定 `json_schema`）的字段校验功能（如 `pattern`、`format`、`minItems` 等）在 DeepSeek 这边是**不生效**的。
> >
> > | 特性                     | OpenAI `json_schema` 模式                     | DeepSeek `json_object` 模式                              |
> > | :----------------------- | :-------------------------------------------- | :------------------------------------------------------- |
> > | **输出保证**             | 语法合法的 JSON + **完全符合你定义的 Schema** | **仅保证**是语法合法的 JSON                              |
> > | **是否校验字段**         | 是（`pattern`, `format` 等）                  | **否**                                                   |
> > | **你的代码如何获取数据** | 可以绝对信任其结构，直接取值                  | **必须自己校验**，因为模型可能不遵守你的提示词定义的结构 |

OpenAI 的 **`strict: True` 模式（即 `json_schema` 模式）**对其支持的 JSON Schema 语法有严格限制：

| 关键字                      | 是否支持     | 说明                                                  |
| :-------------------------- | :----------- | :---------------------------------------------------- |
| `type`                      | ✅ 支持       | object, string, number, integer, array, boolean, null |
| `properties`                | ✅ 支持       | 定义对象属性                                          |
| `required`                  | ✅ 支持       | 必填字段列表                                          |
| `additionalProperties`      | ✅ 支持       | 必须为 `False`                                        |
| `description`               | ✅ 支持       | 仅作为注释，不参与校验                                |
| `enum`                      | ✅ 支持       | 字符串枚举值                                          |
| `minimum` / `maximum`       | ✅ 支持       | 数值范围校验                                          |
| `minItems` / `maxItems`     | ✅ 支持       | 数组长度校验                                          |
| **`pattern`**               | ❌ **不支持** | 正则表达式校验                                        |
| **`format` (email)**        | ❌ **不支持** | 格式校验                                              |
| `anyOf` / `allOf` / `oneOf` | ❌ 不支持     | 组合校验                                              |
| `$ref`                      | ❌ 不支持     | 引用外部定义                                          |
| `default`                   | ❌ 不支持     | 默认值                                                |

###### 示例

```python
import json
from typing import cast
from openai import OpenAI
from openai.types.chat import ChatCompletionMessageParam


API_KEY = "sk-xxx"
BASE_URL = "https://xiaomuai.cn/v1/"
MODEL = "gpt-5.4"

# 构建 OpenAI 客户端
llm_client = OpenAI(
    api_key=API_KEY,
    base_url=BASE_URL,
)


def generator(user_prompt: str):
    responses = llm_client.chat.completions.create(
        model=MODEL,
        messages=[
            {
                "role": "system",
                "content": "从用户输入中提取关键信息，以JSON Schema 格式输出，不要任何额外文字。",
            },
            {"role": "user", "content": user_prompt},
        ],
        response_format={
            # 核心要点：可以理解为是函数参数
            "type": "json_schema",  # 指定输出格式为 JSON Schema
            "json_schema": {  # 定义 JSON Schema
                "name": "person",  # JSON Schema 的名称
                "strict": True,  # 是否严格验证 JSON
                "description": "个人信息",  # JSON Schema 的描述
                "schema": {  # JSON Schema 的结构
                    "type": "object",  # JSON 的类型为对象
                    "properties": {  # 对象的属性
                        "name": {
                            "type": "string",  # 字段类型
                            "description": "姓名",  # 字段描述
                            "pattern": "^[\\u4e00-\\u9fa5]+$",  # 字段值校验规则（字符串）
                        },
                        "age": {
                            "type": "integer",
                            "description": "年龄",
                            # 字段值校验规则（数值）
                            "minimum": 0,  # 最小值
                            "maximum": 25,  # 最大值
                        },
                        "sex": {
                            "type": "string",
                            "description": "性别",
                            "enum": [
                                "男",
                                "女",
                            ],
                            # 字段值校验规则（枚举），必须是 "男" 或 "女"
                        },
                        "email": {
                            "type": "string",
                            "description": "电子邮件",
                            # "format": "email",  # 字段值校验规则（电子邮件格式）
                        },
                        "hobby": {
                            "type": "array",
                            "description": "爱好",
                            "items": {
                                # 子元素的类型
                                "type": "string",
                                "description": "爱好名称",
                            },
                            # 字段值校验规则（数组）
                            "minItems": 1,  # 最小长度
                            "maxItems": 3,  # 最大长度
                        },
                    },
                    "additionalProperties": False,  # 不允许有其他属性
                    "required": ["name", "age", "sex", "email", "hobby"],
                    # strict 严格模时，必须包含所有属性
                },
            },
        },
    )

    # 处理边界情况：
    if responses.choices[0].finish_reason == "stop":  # 正常结束
        answer = responses.choices[0].message.content
        print(answer)
    elif responses.choices[0].finish_reason == "length":  # 输出长度超过限制
        print("错误：模型响应长度超出限制。")
    elif responses.choices[0].finish_reason == "content_filter":  # 输出内容被过滤
        print("错误：模型响应内容已被过滤。")
    else:  # 其他错误
        print("错误：模型未完成响应的生成。")


generator("我叫张三，今年20岁，性别男，邮箱是102qq.com，爱好是打篮球、游泳、跑步，")
# {"age":20,"email":"102qq.com","hobby":["打篮球","游泳","跑步"],"name":"张三","sex":"男"}

generator("我叫张三，今年28岁，现在居住在上海")
# {"age":0,"email":"","hobby":[""],"name":"张三","sex":"男"}

generator("我叫王五，今年22岁，爱好是打篮球，住在北京")
# {"age":22,"email":"","hobby":["打篮球"],"name":"王五","sex": "男"}
```

#### 3. 自定义 Pydantic 结构化输出（✅️）

核心概述：它是对 `"json_schema"` 的**高层封装**。当不想手动为 `response_format` 定义非常复杂、可读性差的 `"json_schema"` 约束时，OpenAI 提供了一个可以通过自定义 Pydantic 模型来实现同等功能，方便维护。

核心要点：OpenAI 提供了一个 **`chat.completions.parse()` 方法**，支持**配合使用 Pydantic 模型**，实现**类型安全的结构化输出**。

##### 对比 `"json_schema"`

| 维度            | 传统方式                                | `parse()` + Pydantic 方式                       |
| :-------------- | :-------------------------------------- | :---------------------------------------------- |
| **定义 Schema** | 手写 JSON 字典，容易出错                | 用 Python 类定义，IDE 自动补全                  |
| **类型安全**    | `data["steps"][0]["output"]` 无类型检查 | `result.steps[0].output` 有完整类型提示         |
| **解析输出**    | `json.loads()`，可能抛出异常            | `completion.choices[0].message.parsed` 已解析好 |
| **错误处理**    | 需要手动校验字段是否存在                | Pydantic 自动校验，不符合 Schema 会抛异常       |
| **IDE 支持**    | 字典键名是字符串，无提示                | 属性名有自动补全和重构支持                      |
| **代码量**      | 需要写大量 JSON 定义和异常处理          | 简洁、声明式                                    |

##### `completions.parse()` 方法

这是 OpenAI 官方**极力推荐**的生产环境最佳实践，能极大提升代码的可维护性和健壮性。

###### 核心作用

1. **自动生成 JSON Schema**
2. 自动**解析返回为 Python 对象**
3. 提供**完整类型提示**

###### 具体实现过程

1. **定义 Pydantic 模型（数据蓝图）**

   核心要点：**定义** LLM 模型输出的 **JSON Schema** 格式**约束**

   ```python
   from pydantic import BaseModel
   
   # 1. 定义 Pydantic 模型（LLM 要输出的 JSON Schema 模式）
   class UserInfo(BaseModel):
       name: str
       age: int
       sex: str
       email: str
       hobby: list[str]  # 必须明确子元素指定类型，否则会报错
   ```

   这相当于定义了一个**嵌套的 JSON Schema**，`parse()` 方法会在底层**自动将其转换**为：

   ```python
   {
       "type": "json_schema",
       "json_schema": {
           "name": "userinfo",
           "strict": True,
           "properties": {
               "name": {"type": "string"},
               "age": {"type": "integer"},
               "sex": {"type": "string"},
               "email": {"type": "string"},
               "hobby": {"type": "array"}
           },
           "required": ["name", "age", "sex", "email", "hobby"],
         	"additionalProperties": false
       }
   }
   ```

2. **调用 `parse()` 方法传入 `response_format` 为一个 Pydantic 模型类并解析**

   ```python
   completion = client.chat.completions.parse(
       model="gpt-5.6",
       messages=[...],
       response_format=UserInfo,  # 👈 直接传 Pydantic 模型类
   )
   ```

3. **LLM 输出结果：`message.parsed` 是一个符合 Pydantic 模型约束，字段映射过滤、解析后的 Python 对象**

   > 关键点：**无需手动校验**，`parse()` 方法会按照 Pydantic 模型字段映射**自动过滤**掉不符合的 JSON 字段。

   ```python
   # 获取解析后的对象（无需手动 json.loads）
   userinfo = completion.choices[0].message.parsed
   
   # 直接访问属性，类型安全，IDE有智能提示
   for field in userinfo:
       print(f"用户信息: {field}")
   ```

   - 注意：在使用结构化输出时，**输出的 JSON Schema 字段顺序将与 Pydantic 模式中 Key 键的排序顺序相同**。

###### `Field()` 字段值约束

在 Pydantic 中定义 JSON Schema 的值约束非常灵活，主要通过 **`Field` 函数**、**类型注解** 和 **`Field` 的 `json_schema_extra` 参数**三种方式实现。

1. **使用 Field 函数**

   `Field` 是 Pydantic 提供的核心工具，用于为字段添加校验规则和元数据，这些规则会自动映射到 JSON Schema 的对应关键字。

   | Pydantic `Field` 参数 | JSON Schema 关键字 | 适用类型       | 说明               |
   | :-------------------- | :----------------- | :------------- | :----------------- |
   | `min_length`          | `minLength`        | `str`          | 最小字符长度       |
   | `max_length`          | `maxLength`        | `str`          | 最大字符长度       |
   | `pattern`             | `pattern`          | `str`          | 正则表达式校验     |
   | `ge`                  | `minimum`          | `int`, `float` | 大于等于（≥）      |
   | `le`                  | `maximum`          | `int`, `float` | 小于等于（≤）      |
   | `gt`                  | `exclusiveMinimum` | `int`, `float` | 大于（>）          |
   | `lt`                  | `exclusiveMaximum` | `int`, `float` | 小于（<）          |
   | `multiple_of`         | `multipleOf`       | `int`, `float` | 倍数约束           |
   | `enum`                | `enum`             | 任意类型       | 枚举值列表         |
   | `min_items`           | `minItems`         | `list`         | 数组最小元素数     |
   | `max_items`           | `maxItems`         | `list`         | 数组最大元素数     |
   | `unique_items`        | `uniqueItems`      | `list`         | 元素是否唯一       |
   | `default`             | `default`          | 任意类型       | 默认值             |
   | `description`         | `description`      | 任意类型       | 字段描述（元数据） |
   | `title`               | `title`            | 任意类型       | 字段标题（元数据） |

   ```python
   from pydantic import BaseModel, Field
   from typing import List, Optional
   
   class UserInfo(BaseModel):
       # 字符串约束
       name: str = Field(
           min_length=1,           # 对应 minLength
           max_length=50,          # 对应 maxLength
           pattern=r'^[\u4e00-\u9fa5]+$',  # 对应 pattern（中文）
           description="用户姓名"
       )
       
       # 数值约束
       age: int = Field(
           ge=0,                   # 对应 minimum（≥ 0）
           le=150,                 # 对应 maximum（≤ 150）
           description="年龄"
       )
       
       # 枚举约束
       sex: str = Field(
           enum=["男", "女"],       # 对应 enum
           description="性别"
       )
       
       # 字符串 + 格式约束
       email: str = Field(
           min_length=5,
           max_length=100,
           pattern=r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$',
           description="电子邮件"
       )
       
       # 数组约束
       hobby: List[str] = Field(
           min_items=1,            # 对应 minItems
           max_items=5,            # 对应 maxItems
           description="爱好列表"
       )
       
       # 可选字段 + 默认值
       phone: Optional[str] = Field(
           default=None,
           pattern=r'^1[3-9]\d{9}$',
           description="手机号"
       )
   ```

###### 示例

> 注意点：LLM 本质上是 **“文字生成器”**，一切都**靠 Prompt 提示词描述来生成结果**，所以 **Prompt 描述一定要贴合业务语境**

- 数据提取：

  ```python
  from openai import OpenAI
  from pydantic import BaseModel
  
  API_KEY = "sk-xxx"
  BASE_URL = "https://xiaomuai.cn/v1/"
  MODEL = "gpt-5.4"
  
  # 构建 OpenAI 客户端
  llm_client = OpenAI(
      api_key=API_KEY,
      base_url=BASE_URL,
  )
  
  
  # 1. 定义 Pydantic 模型（LLM 要输出的 JSON Schema 模式）
  class UserInfo(BaseModel):
      name: str
      age: int
      sex: str
      email: str
      hobby: list[str]  # 必须明确子元素指定类型，否则会报错
  
  
  def generator(user_prompt: str) -> UserInfo | None:
  
      responses = llm_client.chat.completions.parse(
          model=MODEL,
          messages=[
              {
                  "role": "system",
                  "content": "从用户输入中提取关键信息，以JSON Schema 格式输出，不要任何额外文字。",
              },
              {"role": "user", "content": user_prompt},
          ],
          response_format=UserInfo,
      )
  
      answer = responses.choices[0].message.parsed
      print(type(answer))  # <class '__main__.UserInfo'> 返回的是解析后的 Pydantic 模型类
      return answer
  
  
  userinfo = generator(
      "我叫张三，今年20岁，性别男，邮箱是102qq.com，爱好是打篮球、游泳、跑步，"
  )
  # name='张三' age=20 sex='男' email='102qq.com' hobby=['打篮球', '游泳', '跑步']
  
  assert userinfo is not None
  for field in userinfo:
      print(f"用户信息: {field}")
      """
      用户信息: ('name', '张三')
      用户信息: ('age', 20)
      用户信息: ('sex', '男')
      用户信息: ('email', '102qq.com')
      用户信息: ('hobby', ['打篮球', '游泳', '跑步'])
      """
  
  
  userinfo2 = generator("我叫张三，今年28岁，现在居住在上海")
  # name='张三' age=28 sex='' email='' hobby=[]
  
  userinfo3 = generator("我叫王五，今年22岁，爱好是打篮球，住在北京")
  # name='王五' age=22 sex='' email='' hobby=['打篮球']
  ```

- CoT 思维链流程：要求模型以结构化的、分步骤的方式输出答案，并每一步都按照指定的 JSON Schema 格式输出

  ```python
  import json
  from openai import OpenAI
  from pydantic import BaseModel
  
  API_KEY = "sk-xxx"
  BASE_URL = "https://xiaomuai.cn/v1/"
  MODEL = "gpt-5.4"
  
  # 构建 OpenAI 客户端
  llm_client = OpenAI(
      api_key=API_KEY,
      base_url=BASE_URL,
  )
  
  
  # 1. 定义 Pydantic 模型（LLM 要输出的 JSON Schema 模式）
  class Step(BaseModel):
      explanation: str  # 每一步的解释
      output: str  # 每一步的具体输出
  
  
  class Reasoning(BaseModel):
      steps: list[Step]  # 步骤列表（包含多个 Step 对象）
      final_answer: str  # 最终答案
  
  
  """
  会被解析成如下 JSON Schema 模式
  {
    "type": "json_schema",
    "json_schema": {
      "name": "Reasoning",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "steps": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "explanation": {"type": "string"},
                "output": {"type": "string"}
              },
              "required": ["explanation", "output"],
              "additionalProperties": false
            }
          },
          "final_answer": {"type": "string"}
        },
        "required": ["steps", "final_answer"],
        "additionalProperties": false
      }
    }
  }
  """
  
  
  def generator(user_prompt: str) -> Reasoning:
  
      responses = llm_client.chat.completions.parse(
          model=MODEL,
          messages=[
              {
                  "role": "system",
                  "content": "您是一位非常有帮助的数学辅导老师。请逐步指导用户解决难题。",
              },
              {"role": "user", "content": user_prompt},
          ],
          response_format=Reasoning,
      )
  
      answer = responses.choices[0].message.parsed
      print(type(answer))  # <class '__main__.Reasoning'> 返回的是解析后的 Pydantic 模型类
      assert answer is not None
      return answer
  
  
  math_result = generator("如何求解方程 8x + 7 = -23？")
  print(json.dumps(math_result.dict()))  # 输出的结果是一个 Pydantic 模型对象
  """
  {
    "steps": [
      {
        "explanation": "Start with the equation 8x + 7 = -23.",
        "output": "8x + 7 = -23"
      },
      {
        "explanation": "Subtract 7 from both sides to isolate the term with the variable.",
        "output": "8x = -23 - 7"
      },
      {
        "explanation": "Simplify the right side of the equation.",
        "output": "8x = -30"
      },
      {
        "explanation": "Divide both sides by 8 to solve for x.",
        "output": "x = -30 / 8"
      },
      {
        "explanation": "Simplify the fraction.",
        "output": "x = -15 / 4"
      }
    ],
    "final_answer": "x = -15 / 4"
  }
  """
  
  # 直接访问属性，类型安全，IDE有智能提示
  for step in math_result.steps:
      print(f"步骤说明: {step.explanation}")
      print(f"步骤结果: {step.output}")
  
  print(f"最终答案: {math_result.final_answer}")
  ```

- ...

## 思考模式

核心要点：在输出最终回答之前，LLM 模型会**先输出一段 CoT 思维链内容**，以提升最终答案的准确性。

### `thinking` 开关

核心概述：默认情况下，LLM 的 **`thinking` 思考模式**是 **`enable` 开启**的，**且 `reasoning_effort` 为 `high`**。

核心语法：

- 在 OpenAI SDK 中使用 Chat Completion 设置 `thinking` 参数时，需要将 `thinking` 参数传入 **`extra_body` 参数中**

  `extra_body` 是你与标准 OpenAI API 生态之外的世界连接的桥梁，它让你在享受 OpenAI API 客户端便利性的同时，也能灵活地使用各种第三方推理引擎和模型的高级特性。

```python
response = client.chat.completions.create(
  # ...
  reasoning_effort="high",
  extra_body={"thinking": {"type": "enabled"}}
)
```

取值：

- **`enabled`：开启（默认）**
- **`disabled`：关闭**

> [!WARNING]
>
> 注意：`thinking` 思考模式**不支持 `temperature`、`top_p`、`presence_penalty`、`frequency_penalty` 参数**

#### `assistant` LLM 输出结果

在每一轮对话过程中，模型会以 `assistant` 角色输出**思维链内容（`reasoning_content`）**和**最终回答（`content`）**。

```python
# response.choices[0]
{"role": "assistant", "content": '...', "reasoning_content": '...',... }
```

在**后续轮次**的**对话上下文拼接**中，可以选择性地返回 `reasoning_content` 给 LLM API：

- 如果请求**未携带 `tools` 参数**，则在下一轮对话中，上一轮输出的 CoT 思维链内容**不会被拼接到上下文中**

  <img src="media/思考模式的多轮对话上下文拼接.jpeg" style="zoom:40%;" />

- 反之，如果请求**携带了 `tools` 参数（工具调用）**，则**中间 `assistant` 的 `reasoning_content` 需参与上下文拼接**，在后续所有 user 交互轮次中必须**回传给 API**，否则会报 `400` 错误

<img src="media/思考模式的多轮对话上下文拼接-使用了tools参数.jpeg" style="zoom:25%;" />

### `reasoning_effort` 推理深度

核心作用：主要用于o1等推理模型。调节模型在“思考”上花费的算力和时间，以**平衡性能与成本**。

> 注意：推理深度根据底层选择的 `model` 模型有所不同，不一定全部对应。

#### 取值

OpenAI SDK 提供了如下几个推理深度选项：

| **推理深度**  | **核心作用**                                           | **适用场景**                                            | **速度与成本**      |
| :------------ | :----------------------------------------------------- | :------------------------------------------------------ | :------------------ |
| **`none`**    | **完全禁用推理**。跳过思考链，直接给出答案             | 极简单任务（如“1+1=？”）、对延迟要求极高                | **最快** / **最低** |
| **`minimal`** | **最小强度**。<br />仅使用最少的推理预算，优先保证速度 | 简单事实性问答、基础分类                                | **极快** / **极低** |
| **`low`**     | **低强度**。进行基础水平的推理                         | 日常对话、简单摘要、基础信息提取。                      | **快** / **低**     |
| **`medium`**  | **中等强度**。标准推理水平，兼顾质量与速度             | **通用场景**、普通代码生成、日常分析                    | **适中** / **适中** |
| **`high`**    | **高强度**。花费更多计算资源进行深入思考               | 复杂编码、多步推理、逻辑分析...<br />需要高准确率的任务 | **慢** / **较高**   |
| **`xhigh`**   | **极高强度**。<br />在 `high` 基础上进一步加大推理投入 | 研究级难题、复杂数学证明、系统架构设计                  | **很慢** / **高**   |
| **`max`**     | **最大强度**。启用模型最高级别的推理能力               | 极限挑战、学术研究、需要穷举所有可能性的复杂任务        | **最慢** / **最高** |

#### 性能权衡

核心要点：

​	在**较低**的 **`reasoning_effort` 推理强度**上，模型会**更注重速度和减少 Token 的使用量**；而在**较高**的 **`reasoning_effort` 推理强度**上，模型则会更全面地考虑问题，以提供**更高质量的响应（速度减慢、增加 Token 的使用量）**。

​	此外，模型还能根据推理的复杂程度进行**自适应调整**，在简单任务中使用较少的 Token ，而在复杂任务中则需要更多的 Token  来处理。

## Token Context 上下文窗口管理

核心要点：理解上下文窗口的概念有助于创建多线程对话，并管理**模型交互**中的**状态变化**。

#### 安全与限制

Token 限制

Compact 压缩

#### `store` 状态管理

## 随机采样策略控制

### `temperature` 温度参数（结果多样性）

作用：**生成结果的多样性，取值 0-2 之间，越大越随机，越小越固定**。

### `top_p` 从累加概率中选取

作用：**从概率最高的词开始，逐个累加概率，直到累加的总概率达到设定的阈值 P（如 0.9），然后只从这一组“概率核”（最小词集合）中采样下一个词。**

取值：0~1。

#### 与 `temperature` 的配合使用

| 维度                 | **Temperature（温度）**                               | **Top-P（核采样）**                                |
| :------------------- | :---------------------------------------------------- | :------------------------------------------------- |
| **管什么**           | 管 **“概率分布的陡峭程度”**                           | 管 **“候选词的选取范围”**                          |
| **动作**             | **重塑** 所有词的相对概率（全局拉伸或压缩）           | **切除** 概率总和低于 P 的那部分长尾词（物理剔除） |
| **能否消除低概率词** | **不能**。即使 T 很低，低概率词仍然有微小机会被选中。 | **能**。低于阈值 P 的词直接被排除，根本没机会选。  |
| **对排名的影响**     | 不改变排名顺序（原来最高的还是最高）                  | 可能改变候选池（剩下哪些词参与竞争）               |

- **Temperature** 负责 **“重塑概率分布的形状”**（高温拉平分布，让低概率词更有机会；低温拉高峰值，让高概率词更突出）
- **Top-P** 负责 **“切除分布的长尾”**（把概率极低的垃圾词直接砍掉）

**最佳实践顺序：** 先应用 Temperature 重新计算概率，再应用 Top-P 做截断。

##### 组合建议

| 应用场景                            | Temperature      | Top-P           | 理由                                                     |
| :---------------------------------- | :--------------- | :-------------- | :------------------------------------------------------- |
| **代码生成 / 数学推理 / 事实问答**  | **0.1 ~ 0.3**    | **0.8 ~ 0.9**   | 低温保证确定性，Top-P 剔除极低概率的干扰词。             |
| **通用对话 / 客服 / 邮件撰写**      | **0.7 ~ 0.8**    | **0.9 ~ 0.95**  | 最平衡区间，既自然又可控。                               |
| **创意故事 / 营销文案 / 头脑风暴**  | **0.9 ~ 1.2**    | **0.95 ~ 0.98** | 高温带来用词惊喜，高 Top-P 保留足够多的候选以防跑题。    |
| **极度追求确定性（如 API 自动化）** | **0（或 0.01）** | **1.0**         | 此时直接退化为**贪心搜索（Greedy）**，输出**完全固定**。 |

> [!WARNING]
>
> 注意事项：
>
> 1. **Temperature 不是“创造力开关”**：它只是“随机性开关”。真正的创造力需要模型本身的质量，调高 T 只会让它胡说八道，不会让它变聪明。
> 2. **Temperature=0 时，Top-P 失效**：因为每次都选最高概率词，候选池截断没有意义。此时设置 Top-P 再低也没用。
> 3. **调参顺序**：建议**先固定 Top-P（如 0.9），再微调 Temperature**。因为 Top-P 的物理意义更直观（保留多少概率质量的词），调起来比温度容易感知。

### `seed` 随机数种子

作用：每个大模型 API 内部都会有一个 **`seed` 属性**，默认为 `None`，代表设定**大模型每次生成的结果都不一致**；**就算把 `temperature` 温度参数为 0 也会有随机性，只不过是最小随机性；**

要想**限制大模型每次生成的结果都要一致**，完全没有随机性，则需要 **Prompt、`temperature:0`、`seed:0`** 三者共同协作。

```python
response = llm_client.chat.completions.create(
    model=MODEL,  # 底层选用的模型名称
    messages=cast(list[ChatCompletionMessageParam], messages),  # 传递的 Prompt 提示词
    temperature=0,  # 温度参数：0 表示生成的结果完全固定
    seed=0,  # 随机种子，用于生成一致的随机结果
)
```

## 多模态

...

# Responses API（“有状态”）

