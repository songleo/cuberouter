# 07 · Windows11-OpenCode配置

[目录](README.md) · [6 · 用户分组与令牌管理](06-用户分组与令牌管理.md) · [8 · 端到端调用验证](08-端到端调用验证.md)

## 路线 A · 直接用首轮配置

只适用于已完成首轮配置的电脑。新环境请走路线 B。

首轮使用 Windows 11 上 OpenCode **2.4.5**。全局配置在 `%USERPROFILE%\.config\opencode\opencode.json`，提供商名为 **CubeRouter OpenAI**，CR 令牌已由 OpenCode 凭据功能保存。原默认模型和 DeepSeek 提供商保持原样。

保存当前工作后，完全退出并重新打开 OpenCode。打开一个空文件夹，在会话输入 `/models`，选择 **GPT-5.4 nano (CR OpenAI)**。直接去第 8 章。第一次试用无需改文件或重新连接。

## 路线 B · 从头配置练习提供商

1. 在文档目录新建空文件夹 `cr-openai-practice`。开启资源管理器的「文件扩展名」显示。
2. 在里面新建 `opencode.json`，确认没有 .txt 后缀。只在这个新文件里填下方配置，保留全局文件。
3. 在 OpenCode 打开这个文件夹。输入 `/connect`，找 **CubeRouter OpenAI Practice**，选择密钥方式，输入第 6 章创建的 **CR 令牌**。不要发到聊天框。
4. 输入 `/models`，选择 **GPT-5.4 nano (CR OpenAI Practice)**。看到同名官方模型时认准括号内的后缀。

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "cuberouter-openai-practice": {
      "name": "CubeRouter OpenAI Practice",
      "package": "@opencode/ai/providers/openai-compatible/responses",
      "settings": {
        "baseURL": "http://127.0.0.1:3000/v1"
      },
      "body": {
        "store": false,
        "reasoning": {
          "effort": "none"
        },
        "max_output_tokens": 2048
      },
      "models": {
        "gpt-5.4-nano": {
          "name": "GPT-5.4 nano (CR OpenAI Practice)"
        },
        "gpt-5.4-mini": {
          "name": "GPT-5.4 mini (CR OpenAI Practice)"
        }
      }
    }
  }
}
```

### 只需看懂四处

- **baseURL** 指向 CR，保留末尾的 /v1。这里没有官方 API Key。
- **responses** 规定 OpenCode 用 Responses 接口。第 10 章讲另一种接口。
- **effort** 初始为 none，先做普通问答。**max_output_tokens** 把单次输出上限控制在 2,048，降低预扣压力。
- **models** 决定选择器里的候选项。括号中的文字方便辨认，真正发送的是型号 ID。

参考 [OpenCode 提供商](https://opencode.ai/docs/providers/) 与[配置位置](https://opencode.ai/docs/config/)。不同版本的字段可能不同。首轮已用桌面版自带的命令行验证，第二轮配置已验证能同时列出原提供商和练习型号。桌面窗口里的点击步骤留给你复现。

## 课后思考

OpenCode 的连接框填官方 Key 还是 CR 令牌？

<details><summary>点击显示答案</summary>

填刚创建的 CR 令牌。官方 Key 留在 CR 的 OpenAI 渠道。

</details>
