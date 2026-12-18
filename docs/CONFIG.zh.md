# 配置指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/CONFIG.md) | 中文

插件 `0.27.0`，已在 DSH `0.3.0-rc.4`（2026-12-17）验证。Node.js `^24.22.3 || >=26.13.1`。

## 配置字段

`Config` 是 `@deepseek-ai/schemastery` 的 schema。宿主据此在 **插件 → TinyFish 网页搜索** 页面渲染 `dsh-tinyfish-search` 表单。五个字段都是可选的 `volatile` 字段。每次搜索开始时读取全部字段的一份快照，因此保存的修改会在下一次搜索时生效，无需重启。

| 字段 | 类型 | 默认值 | 角色 | 含义 |
| :--- | :--- | :--- | :--- | :--- |
| `apiKey` | `string` | `undefined` | `secret` | 字面量 API key。建议留空并优先使用 `apiKeyEnv`，避免把密钥写入配置文件。 |
| `apiKeyEnv` | `string` | `TINYFISH_API_KEY` | `credential-ref` | 保存 API key 的环境变量名。 |
| `baseURL` | `string` | `https://api.search.tinyfish.ai` | 普通 | API 端点基地址。必须使用 `http:` 或 `https:`。本机和私网 IP 会被拒绝。 |
| `location` | `string` | `undefined` | 普通 | 可选地域定向，例如 `US` 或 `CN`。会传给 TinyFish。 |
| `language` | `string` | `undefined` | 普通 | 可选搜索语言，例如 `en` 或 `zh`。会传给 TinyFish。 |

## 在哪里设置密钥

### 环境变量（推荐）

```sh
# Linux、macOS、Android Termux
export TINYFISH_API_KEY="sk-tinyfish-your-api-key"

# Windows PowerShell
$env:TINYFISH_API_KEY = "sk-tinyfish-your-api-key"
```

无需修改 YAML。插件在每次搜索时解析凭据。

### Profile 补丁层

在 `$DSH_HOME/profiles/<profile>/cordis.patch.yml` 中添加覆盖项：

```yaml
- id: dsh-tinyfish-search
  config:
    apiKeyEnv: TINYFISH_API_KEY
    baseURL: https://api.search.tinyfish.ai
    location: US
    language: en
```

行的 `id` 就是配置表单的键。重命名该行会同时重命名它的命名空间。

## 凭据解析顺序

每次搜索按以下顺序取第一个非空值：

1. 插件配置中的字面量 `apiKey`。
2. 凭据服务：`ctx.credentials.resolve(apiKeyEnv)`。
3. 启动环境：`launchEnvironmentOf(ctx).get(apiKeyEnv)`。
4. `process.env[apiKeyEnv]`，用于宿主之外的独立运行。

只要提供方带有解析器，即使尚未保存密钥，也视为可用。缺少密钥会在搜索时报 `WEB_PROVIDER_CREDENTIAL_MISSING`，并指出所配置的变量名。错误表见 [README](../README.zh.md#结果与错误)。

## 就绪判定（`ready()`）

DSH 0.2.2 为 `WebSearchProvider` 增加了可选的 `ready(llmProvider): Promise<boolean>` 方法。`dsh-tool-web` 用它决定是否向模型提供 `web_search`。`tinyfish` 按上面的凭据顺序检查：

- 有字面量 `apiKey` 时立即就绪；否则运行一次解析器。
- 解析出非空值即就绪；空字符串或没有值则未就绪。
- 如果读取凭据存储时抛错，检查会返回 `false`，因为同一次读取也会让搜索失败。
- 该检查只读取配置，不访问 TinyFish，也不校验密钥，因此密钥存在但错误时仍算就绪。
- TinyFish 在所有模型路由上使用同一密钥，所以 `llmProvider` 不影响结果。

`available()` 决定 Web 服务能否选中该提供方。`ready()` 决定是否向模型提供该工具。没有配置凭据时，`available()` 因为存在解析器而返回 `true`，`ready()` 则返回 `false`，因此不会向模型提供 `web_search`，而不是每次调用都失败。
