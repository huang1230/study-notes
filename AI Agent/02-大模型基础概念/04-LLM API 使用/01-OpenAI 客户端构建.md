> [!IMPORTANT]
>
> 核心要点：Agent 的本质就是调用 LLM API，外接其他模型做不到的事情（外部工具、MCP、Skills、多状态管理等等）。

# 环境准备

> OpenAI API 文档：https://developers.openai.com/api/docs

首先，安装 OpenAI 的 Python SDK：

```
pip install openai
```

> **说明**：虽然叫它"OpenAI SDK"，但它支持所有兼容 OpenAI API 格式的服务，包括 DeepSeek、通义千问等国产模型。

# `OpenAI()` 构建客户端

- 不同平台的配置参考

| 平台     | BASE_URL                                            | MODEL           | 获取 API Key                                                 |
| -------- | --------------------------------------------------- | --------------- | ------------------------------------------------------------ |
| OpenAI   | `https://api.openai.com/v1`                         | `gpt-4o-mini`   | [platform.openai.com](https://platform.openai.com/)          |
| DeepSeek | `https://api.deepseek.com/v1`                       | `deepseek-chat` | [platform.deepseek.com](https://platform.deepseek.com/)      |
| 通义千问 | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-turbo`    | [dashscope.console.aliyun.com](https://dashscope.console.aliyun.com/) |
| 智谱 AI  | `https://open.bigmodel.cn/api/paas/v4`              | `glm-4-flash`   | [open.bigmodel.cn](https://open.bigmodel.cn/)                |

> [!NOTE]
>
> **核心端点与请求方式：**
>
> Chat Completions API通过指定的HTTPS端点访问，通常使用官方提供的客户端库进行调用。
>
> - **端点地址**: `POST https://api.openai.com/v1/chat/completions` 。
> - **请求方式**: 需要在HTTP请求头中携带 API Key 进**行身份认证**，并在请求体中提供JSON格式的参数，其中 `model` 和`messages` 是必需的。
> - **官方客户端库**: OpenAI为多种编程语言提供了官方SDK，如Python、JavaScript/TypeScript、.NET、Go、Java和Ruby等，简化了API调用过程，这些SDK基于OpenAPI规范生成。

```python
from openai import OpenAI

# ============================================================
# 第一步：构建 OpenAI 客户端
# ============================================================
llm_client = OpenAI(
    api_key=API_KEY, # API KEY
    base_url=BASE_URL, # 调用的 API 地址
)
```

