# 15 · DeepSeek与OpenAI接入对比

[目录](README.md) · [14 · 模型接入验收清单](14-模型接入验收清单.md)

## 两套练习放在一起看

下表描述本次两套配置。模型供应商还能支持其他接口和参数，不能从一套练习推断全部能力。

| 项目 | DeepSeek 练习 | OpenAI 练习 |
| --- | --- | --- |
| 渠道名 | demo-deepseek | demo-openai |
| 渠道类型 | DeepSeek | OpenAI |
| 上游地址 | `https://api.deepseek.com` | `https://api.openai.com` |
| CR 令牌 | demo-deepseek-opencode | demo-openai-opencode |
| OpenCode 提供商 ID | cuberouter | cuberouter-openai |
| 首选练习模型 | deepseek-flash | gpt-5.4-nano |
| 另一款模型 | deepseek-v4-pro | gpt-5.4-mini |
| 客户端调用接口 | Chat Completions | Responses |
| 练习中的定价 | 按原练习的人民币分时价格换算 | 本文两款模型采用标准美元价格 |
| 初始推理设置 | 练习中关闭思考 | effort 为 none，另测 low |

## 再接一个供应商时怎么做

先确定官方地址、可用模型、接口和价格。接着建立独立渠道与分组，核对价格、资料和令牌权限，最后在 OpenCode 增加提供商。选择模型后，用一笔最小消费验证全程。

两个客户端配置都指向本机 CR。切换时选择对应提供商和模型即可，保留各自的凭据。不要把 DeepSeek 的思考开关直接带到 OpenAI，也不要把某一款模型的价目表复制给另一款。

**比较练习**　只看历史记录也能完成。分别筛选两张令牌，各挑一条记录写下渠道、接口和计价单位。比较费用时先统一币种，再看输入长度、缓存与输出量。不同任务的总价无法直接代表同一任务的成本。

## 课后思考

两个提供商的 baseURL 相同，CR 如何区分这两条线路？

<details><summary>点击显示答案</summary>

请求携带不同的 CR 令牌和模型名。网关校验令牌限制，并在相应分组中寻找支持该型号的渠道。

</details>
