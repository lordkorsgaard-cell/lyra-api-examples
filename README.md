# lyra-api-examples
Lyra API 接入指南与 Python 调用示例，包含 Codex、Cursor、Claude Code 和 OpenCode 的配置方法
<img width="2549" height="1242" alt="Lyra01" src="https://github.com/user-attachments/assets/f37f9f70-48d5-433a-9717-c4c579526fa2" />
<img width="2549" height="1242" alt="Lyra02" src="https://github.com/user-attachments/assets/73398945-30b2-40d9-84be-22b7e4657c53" />
# Lyra API 接入指南与示例

Lyra 是面向开发者的 AI API 网关，提供 OpenAI 兼容接口和按量计费。你可以在接入指南里选用 Codex、Cursor、Claude Code 或 OpenCode 的配置，也可以用下面的 Python 示例发起请求。

[官网](https://lyra-ai.cn/) · [客户端接入指南](https://lyra-ai.cn/doc) · [公开模型与价格](https://lyra-ai.cn/model-plaza)

## 接入客户端

1. 登录 Lyra 控制台，创建 API Key。 [登录 Lyra](https://lyra-ai.cn/login)
2. 从模型广场复制你的令牌分组可用的模型 ID。页面按分组展示模型和价格，登录后可查看账户对应的分组与倍率。 [模型广场](https://lyra-ai.cn/model-plaza)
3. 在接入指南中选择你的客户端，按页面生成的配置填写 API Key 和模型 ID。支持自定义 OpenAI 接口地址的客户端可填入 Base URL `https://lyra-ai.cn/v1`。 [客户端接入指南](https://lyra-ai.cn/doc)

## 用 Python 验证连接

安装 OpenAI Python SDK。

```bash
python -m pip install openai
```

将下面的代码保存为 `example.py`，运行 `python example.py`。按提示输入 Lyra API Key 和当前分组中支持 Responses 接口的模型 ID。请求会消耗站点额度。

```python
from getpass import getpass

from openai import OpenAI

client = OpenAI(
    base_url="https://lyra-ai.cn/v1",
    api_key=getpass("Lyra API Key: "),
)
model = input("模型 ID: ").strip()
response = client.responses.create(
    model=model,
    input="请用一句话介绍你能帮我做什么。",
)
print(response.output_text)
```

## 接入排查

- 遇到 `401` 时，核对 API Key 是否由 Lyra 控制台生成，以及客户端是否加载了新配置。
- 遇到 `403` 或找不到模型时，核对模型 ID、令牌分组和访问权限。 [接入指南常见问题](https://lyra-ai.cn/doc#faq-title)
- 分享问题时，可以提供客户端版本、模型 ID 和错误码。请将密钥和请求中的私密内容脱敏。
