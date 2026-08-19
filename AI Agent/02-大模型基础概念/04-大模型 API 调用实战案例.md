# 大模型 API 调用

以本地编码的方式调用大模型开发平台提供的 API，实现一个对话程序，以 `deepseek-v3` 为例。

> [!NOTE]
>
> 概念：我们所使用到的 DeepSeek 都是通过 `deepseek-v3`、`deepseek-v...` 等大模型训练出来的 AI 工具，我们也可以通过该大模型提供的 API 训练出自己的小模型，只不过成本高。（对比 OpenAI 公司的基于 GPT 大模型所开发的 Chat GPT 工具）

## Deepseek

API 文档：https://api-docs.deepseek.com/zh-cn/

开放平台：https://platform.deepseek.com/usage

### 首次调用 API

使用 Node.js 调用：

```javascript
// Please install OpenAI SDK first: `npm install openai`
import OpenAI from "openai";
import "dotenv/config"; // 自动将 .env 文件导入到 process 对象中，不对外暴露

const openai = new OpenAI({
  baseURL: "https://api.deepseek.com/v1",
  apiKey: process.env.OPENAI_API_KEY,
});

let content = `
【角色设定】你是一个有3年前端开发经验的前端开发工程师。
【任务】帮我写一个前端代码，实现一个简单的聊天界面，包括发送消息和接收消息的功能。
`;

async function main() {
  const completion = await openai.chat.completions.create({
    model: "deepseek-chat", // 模型名称
    messages: [{ role: "system", content: content }], // 输入内容 prompt
    temperature: 0.7, // 温度参数 0 - 2，默认为 1 。用于控制生成文本的随机性，值越高生成的文本越随机
    max_completion_tokens: 2000, // 最大生成 token 数，超过这个数量会截断
    stream: true, // 是否流式返回结果，默认为 false
    top_p: 1, // 随机采样时，只考虑概率最高的 top_p 个 token
  });

  console.log(completion.choices[0].message);
}

main();
```

`.env`：环境变量文件（建议把环境变量的隐私配置放在外部文件，不随着 Git 提交）

```makefile
OPENAI_API_KEY="sk-2ab5a52bf4aa408bb0648eb3a76ae35e" # 必须命名为 OPENAI_API_KEY
```

### 重要参数

#### messages 返回内容

`deepseek-chat` 是大语言模型，所以基本都是 **`提问-对话`** 的来回环节，它分为两种角色：

- 用户端：

  ```javascript
  { 
      role: "system", 
          content: `
              用户将提供一些考试文本。请解析“问题”和“答案”并以杨森格式输出。
              示例输入：
              世界上最高的山是哪座？珠穆朗玛峰。
              示例SON输出：
              {
                  “问题”：“世界上最高的山是哪座？",
                  “答案”：“珠穆朗玛峰”
          	}
          ` 
  } 
  // 专门用于定义 Prompt 中【角色设定】、【输出格式】、Few-shot 等边界约束，只编写一次，每次对话都会携带
  ```

  ```typescript
  { role: "user", content: '...' }
  // 用户的对话内容，可编写多次
  ```

- 模型给的反馈端：

  - **`deepseek-chat`** 模型：

    ```typescript
    { role: "assistant", content: '...' }
    ```

  - **`deekseek-reasoner`** 模型：

    > 这个模型会加上 **CoT 思维链**，给出 **`reasoning_content`** ：模型的推理步骤

    ```typescript
    { role: "assistant", content: '...', reasoning_content: '...' }
    ```

#### temperature 温度参数

作用：**生成结果的多样性，取值 0-2 之间，越大越随机，越小越固定**。

#### seed 随机数种子

作用：每个大模型 API 内部都会有一个 **`seed` 属性**，默认为 `None`，代表设定**大模型每次生成的结果都不一致**；**就算把 `temperature` 温度参数为 0 也会有随机性，只不过是最小随机性；**

要想**限制大模型每次生成的结果都要一致**，完全没有随机性，则需要 **Prompt、`temperature:0`、`seed:0`** 三者共同协作。

```typescript
async function main() {
  const completion = await openai.chat.completions.create({
    model: "deepseek-chat", // 模型名称
    messages: [{ role: "system", content: "Hello World" }], // 输入内容 prompt
    temperature: 0, // 温度参数 0 - 2，默认为 1 。用于控制生成文本的随机性，值越高生成的文本越随机
    seed: 1, // 随机种子，用于生成一致的随机结果
  });

  console.log(completion.choices[0].message);
}
```

### 多轮对话

基于大模型的**自回归生成**特性，每次对话都把上一次的结果一并发送给模型 API，能让大模型在同一个上下文环境中推理。

```typescript
import OpenAI from "openai";
import "dotenv/config";

const openai = new OpenAI({
  baseURL: "https://api.deepseek.com/v1",
  apiKey: process.env.OPENAI_API_KEY,
});

// 背景定义
let instruction = `
给定一段用户与手机流量客服的对话，你的任务是判断客服介绍产品信息的准确性：

当向用户介绍流量套餐产品时，客服人员必须准确提及产品名称、月费价格和月流量总量等信息，并确保信息与实际产品一致。如果客服人员介绍的信息与实际产品不符，则认为客服介绍不准确。

已知产品包括：

【套餐A】
名称：A套餐
月费：50元
月流量：5GB

【套餐B】
名称：B套餐
月费：100元
月流量：10GB

【套餐C】
名称：C套餐
月费：150元
月流量：15GB

【套餐D】
名称：D套餐
月费：200元
月流量：20GB
`;

// 输出格式约束
let outputFormat = `
以JSON格式输出，包含以下字段：
{
  "status": "accurate" | "inaccurate",
  "reason": "客服介绍信息与实际产品不符" | "客服介绍信息与实际产品一致"
}
`;

const messages = [{ role: "system", content: `${instruction} ${outputFormat}` }]; // 对话内容上下文 Token
async function main(prompt) {
  messages.push({ role: "user", content: prompt });
  const completion = await openai.chat.completions.create({
    model: "deepseek-reasoner", // 模型名称
    messages: messages, // 输入内容 prompt
    temperature: 0, // 温度参数 0 - 2，默认为 1 。用于控制生成文本的随机性，值越高生成的文本越随机
    seed: 1, // 随机种子，用于生成一致的随机结果
    max_completion_tokens: 2000, // 最大生成 token 数，超过这个数量会截断
    top_p: 1, // 随机采样时，只考虑概率最高的 top_p 个 token
  });

  messages.push(completion.choices[0].message); // 把每次对话的 Token 内容添加到 messages 数组中，用于下一次对话 Token

  console.log(completion.choices[0].message);
}

// 对话内容
let prompt1 = `
用户：你好，我想了解一下你们的流量套餐。
客服：您好，我们这里有A套餐、B套餐、C套餐和D套餐，您想了解哪一款呢？
用户：我想了解一下A套餐。
客服：好的，A套餐是150元一个月，包含5GB的流量。
用户：好的，谢谢。
`;

let prompt2 = `
用户：你好，我想了解一下你们的流量套餐。
客服：您好，我们这里有A套餐、B套餐、C套餐和D套餐，您想了解哪一款呢？
用户：我想了解一下B套餐。
客服：好的，B套餐是100元一个月，包含10GB的流量。
用户：好的，谢谢。
`;

let prompt3 = `
用户：你好，我想了解一下你们的流量套餐。
客服：您好，我们这里有A套餐、B套餐、C套餐和D套餐，您想了解哪一款呢？
用户：我想了解一下C套餐。
客服：好的，C套餐是50元一个月，包含15GB的流量。
用户：好的，谢谢。
`;

main(prompt1);
main(prompt2);
main(prompt3);
```

