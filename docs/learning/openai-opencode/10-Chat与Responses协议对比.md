# 10 · Chat与Responses协议对比

[目录](README.md) · [9 · 消费日志与费用核对](09-消费日志与费用核对.md) · [11 · 推理Token与缓存计费](11-推理Token与缓存计费.md)

## 两个接口都能得到回答

| 看哪里 | Chat Completions | Responses |
| --- | --- | --- |
| CR 请求路径 | `/v1/chat/completions` | `/v1/responses` |
| 简单理解 | 把一组对话消息交给模型 | 把输入提交给模型，返回文字、工具动作等不同类型的结果 |
| 本次用途 | 短问答、流式分片验证 | OpenCode 日常对话、读文件、推理测试 |
| 验收方法 | 看回答、结束标志和用量 | 看输出是否完成、工具动作和用量 |

[OpenAI 的迁移指南](https://developers.openai.com/api/docs/guides/migrate-to-responses)建议新项目优先考虑 Responses。两种接口都可以处理多轮对话和流式输出，具体能力要看客户端和模型。

## 先看现有日志，避免重复花钱

在第 9 章的日志里打开两笔 nano 请求。Chat 测试收到了 3 个非空文字分片、结束标志和用量。Responses 测试正确算出 173 × 29 = 5,017。两款模型均通过这两个接口。首轮 OpenCode 实际用的是 Responses，单独的 Chat 测试使用同一张 CR 令牌发给本机网关。

若想对比客户端的 Chat 模式，只改副本中的练习提供商。在第 7 章的 package 末尾去掉 `/responses`，删除原有整个 body 配置块，避免沿用 Responses 专用参数。重新加载、用 nano 试一句，再在日志核对路径。结束后恢复第 7 章配置。这个可选切换步骤未在桌面窗口实测。

## 课后思考

看到 /v1/responses，就能确定是 OpenAI 官方密钥吗？

<details><summary>点击显示答案</summary>

不能。这是接口格式。还需核对实际渠道、上游地址、密钥归属和用量。

</details>
