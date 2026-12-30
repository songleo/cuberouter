# 07 · Windows11-OpenCode配置

[目录](README.md) · [6. 用户分组与令牌管理](06-用户分组与令牌管理.md) · [8. 端到端调用验证](08-端到端调用验证.md)

## 在 Windows 11 里添加本机网关

首轮的全局设置在 `%USERPROFILE%\.config\opencode\opencode.json`。提供商叫 CubeRouter，令牌由 OpenCode 的凭据功能保存。首轮没有改变原来的默认模型。已打开的桌面端若看不到新配置，先保存工作，再完全退出并重开。

第二轮用独立文件夹，更容易撤回。这份示例适用于本次测试的 OpenCode **2.4.5**，使用[新版提供商格式](https://opencode.ai/docs/providers/)。旧版示例里的字段可能不同。

1. 在自己的文档目录下新建一个空的 `cr-practice` 文件夹。用资源管理器打开「文件扩展名」显示。
2. 在里面新建 `opencode.json`，确认末尾没有 .txt。只把下面的配置写进**练习文件夹**。这里没有任何密钥。
3. 在 OpenCode 打开该文件夹。按[配置加载规则](https://opencode.ai/docs/config/)，练习提供商与全局提供商共存。
4. 在会话里输入 `/connect`，找 CubeRouter Practice，选密钥方式，填第二轮用户生成的 CR Token。不要把令牌当成聊天消息发送。若已有首轮 CubeRouter，保留其连接。首轮用户只想试用现成配置时直接执行第 5 步。
5. 输入 `/models`，选 **DeepSeek Flash (Practice)**。首轮验收则选 **DeepSeek Flash (CR)**。看清后缀，避免直接选到官方提供商。

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "cuberouter-practice": {
      "name": "CubeRouter Practice",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:3000/v1"
      },
      "body": {
        "thinking": {
          "type": "disabled"
        }
      },
      "models": {
        "deepseek-flash": {
          "name": "DeepSeek Flash (Practice)"
        },
        "deepseek-v4-pro": {
          "name": "DeepSeek V4 Pro (Practice)"
        }
      }
    }
  }
}
```

这里的地址是本机 CR 接口，末尾保留 `/v1`。浏览器管理端口 5173 和客户端直连接口端口 3000 有不同的用途。

第一次测试先关闭思考模式。根据[DeepSeek 思考模式说明](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode/)，带工具的思考模式多轮对话对历史信息回传有额外要求，应单独验证。

## 如何确认程序已读取配置

桌面端查看模型选择器。也可在练习目录里打开 PowerShell，使用安装包自带的命令行列出模型。以下操作不发送模型请求。

```powershell
$oc = Join-Path $env:LOCALAPPDATA 'Programs\ai.opencode.desktop\resources\opencode-cli.exe'
& $oc --version
& $oc models --standalone | Select-String 'cuberouter'
```

本机已用隔离目录核对这份配置能加载两个练习型号并保留原提供商。实际桌面端的手动连接步骤仍需复现。密钥仅由应用保存，不写进这份可分享的配置。

## 课后思考

为什么 OpenCode 的地址写本机，而 CR 渠道里写 DeepSeek 官网？

<details><summary>点击显示答案</summary>

OpenCode 的下一站是 CR，CR 的下一站才是 DeepSeek。写反会导致绕过网关或请求失败。

</details>
