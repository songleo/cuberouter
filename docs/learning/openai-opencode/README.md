# 用 OpenCode 经 CubeRouter 访问 OpenAI

Windows 11 · CubeRouter · OpenCode 2.4.5

## 用一句话验证整条线路

完成配置后，在 Windows 11 的 OpenCode 里选择 **CubeRouter OpenAI → GPT-5.4 nano (CR OpenAI)**，发「只回复 OAK-73」。随后用管理员打开[通用日志](http://127.0.0.1:5173/usage-logs/common)，找到刚才那笔消费。能说清楚谁发起、走哪条渠道、哪个模型回答、扣了多少钱，就掌握了这次练习的核心。

本文用示例名称代替真实的渠道、用户和令牌。若是第一次配置，请走从头配置路线。下方的地址使用本机开发环境的示例端口。

## 选一条路线

- **先看已有记录，不花钱。** 按第 9 章找首轮日志，读第 11 章的缓存示例。查看和筛选记录无需调用模型。
- **试用已配置的 OpenCode。** 从第 7 章的首轮入口开始。第 8 章每发一条消息都可能产生真实费用。
- **自己从头配置。** 按第 2 至 9 章依次操作，全程使用下表右列。已经核对过的全站价格、供应商和模型资料可以复用。完成后回到第 14 章逐项检查。

| 对象 | 首轮 | 自己练习 |
| --- | --- | --- |
| 渠道名、分组、普通用户名 | `demo-openai` | `demo-openai-practice` |
| CR 令牌名 | `demo-openai-opencode` | `demo-openai-practice-opencode` |
| OpenCode 提供商 ID | `cuberouter-openai` | `cuberouter-openai-practice` |
| 设置范围 | 全局 | 仅练习文件夹 |

两轮练习共用本机 CubeRouter。每列中三个对象同名只是为了好记，创建时仍要分别选定分组。本文的「令牌」指登录网关的 CR 凭证，「Token 数」指模型处理的文字用量。

## 章节导航

- [1 · 整体架构与调用流程](01-整体架构与调用流程.md)
- [2 · 环境准备与安全检查](02-环境准备与安全检查.md)
- [3 · OpenAI官方渠道接入](03-OpenAI官方渠道接入.md)
- [4 · 模型价格与计费配置](04-模型价格与计费配置.md)
- [5 · 模型元数据](05-模型元数据.md)
- [6 · 用户分组与令牌管理](06-用户分组与令牌管理.md)
- [7 · Windows11-OpenCode配置](07-Windows11-OpenCode配置.md)
- [8 · 端到端调用验证](08-端到端调用验证.md)
- [9 · 消费日志与费用核对](09-消费日志与费用核对.md)
- [10 · Chat与Responses协议对比](10-Chat与Responses协议对比.md)
- [11 · 推理Token与缓存计费](11-推理Token与缓存计费.md)
- [12 · 常见问题与故障排查](12-常见问题与故障排查.md)
- [13 · 配置备份与回滚](13-配置备份与回滚.md)
- [14 · 模型接入验收清单](14-模型接入验收清单.md)
- [15 · DeepSeek与OpenAI接入对比](15-DeepSeek与OpenAI接入对比.md)

## 课后思考

只想回看首轮账单，需要再发一条消息吗？

<details><summary>点击显示答案</summary>

不需要。筛选已有消费记录就能看清渠道、模型和扣费。

</details>
