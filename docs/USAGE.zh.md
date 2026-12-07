# 使用指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/USAGE.md) | 中文

当前插件版本：`0.25.0`。构建基线：DSH `0.2.3-alpha.4`（2026-12-05）；Node.js `^24.22.3 || >=26.13.1`。

## 搜索流转路径

在组合本插件包的 profile 上，模型调用 `web_search`，DSH 通过 `ctx.web` 服务把请求路由到本插件。一次搜索就是一次 HTTP 请求：

```text
model → web_search → ctx.web → tinyfish → GET https://api.search.tinyfish.ai
```

```text
GET https://api.search.tinyfish.ai/?query=hello+world&location=US&language=en
x-api-key: <your TinyFish key>
user-agent: dsh-tinyfish-search/0.25.0
accept: application/json
```

仅在配置了 `location` 和 `language` 时发送这两个参数；否则请求只带 `query`。每次搜索不调用模型。

## 补丁行

`cordis.patch.yml` 组合三行：插件行和两个宿主行覆盖。提供方以 `tinyfish`（`TINYFISH_PROVIDER_ID`）注册；表单以 profile 行 id `dsh-tinyfish-search` 为键。

| 行 | 作用 |
|---|---|
| `dsh-tinyfish-search` | 注册 `tinyfish` 提供方 |
| `web` | 设置 `searchProvider: tinyfish`，并重述 `fetchProvider: http` |
| `tool-web` | 重新启用面向模型的工具：`disabled: false`、`search: true`、`fetch: true`，并重述超时值 |

## 示例

### 会话内搜索

```text
What is today's weather in Tokyo?
```

模型调用 `web_search`，DSH 把请求路由到 TinyFish 并返回归一化后的来源。在界面中打开 **插件 → 内置插件配置 → 网页搜索与获取 → 网页搜索提供方**，菜单会列出 **TinyFish Search**（id `tinyfish`）。

### 结果结构

`results[]` 映射为 `WebSearchSource`，按 URL 去重，并按 `maxResults` 截断。此结果中的 `truncated` 为 `false`。`date` 与 `publishedAt` 都会写入 `publishedAt`；空字段会被省略。TinyFish 不返回长摘要或生成式答案，所以 `WebSearchSource.summary` 与 `WebSearchResult.content` 留空。

### 地区与语言定向

```yaml
- id: dsh-tinyfish-search
  config:
    location: US
    language: en
```

这会发送 `?query=...&location=US&language=en`。留空或未设置则不发送。

## 错误与取消

| 错误码 | 触发时机 | 处理方法 |
|---|---|---|
| `WEB_PROVIDER_CREDENTIAL_MISSING` | 所有来源都没有密钥 | 设置 `TINYFISH_API_KEY`、通过凭据服务存入密钥，或设置字面量 `apiKey` |
| `WEB_PROVIDER_ERROR` | HTTP 错误，或无法解析的成功响应体；HTTP 错误时保留上游返回的信息 | 检查密钥、端点和网络 |
| `WEB_ABORTED` | 调用方取消了搜索 | 如仍需要可重试 |

缺密钥的报错会指出所配置的变量名：`dsh-tinyfish-search has no API key for "TINYFISH_API_KEY"; set the environment variable, store it through the credentials service, or set a literal "apiKey" in the dsh-tinyfish-search config`。

TinyFish 返回畸形响应（`results` 不是数组，或条目缺少字符串 `url`）时会退化为零个来源，不抛异常。绕过 `ready()` 直接发起的搜索会以 `WEB_PROVIDER_CREDENTIAL_MISSING` 失败；正常情况下工具会先被收起。
