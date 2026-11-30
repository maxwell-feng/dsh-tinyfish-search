# 配置指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/CONFIG.md) | 中文

当前插件版本：`0.24.0`。构建基线：DeepSeek Harness `0.2.3-alpha.3`（2026-11-28）；Node.js `^24.22.3 || >=26.13.1`。

## 配置字段

`Config` 是用 `@deepseek-ai/schemastery` 定义的 schema。宿主在 **插件 → TinyFish 网页搜索** 页面据此渲染 `dsh-tinyfish-search` 表单。所有字段均可选，修改后即时生效。每次搜索开始时读取五个字段的同一份快照，因此已提交的修改会在下一次搜索时生效，无需重启。

| 字段 | 类型 | 默认值 | 角色 | 含义 |
| :--- | :--- | :--- | :--- | :--- |
| `apiKey` | `string` | `undefined` | `secret` | 字面量 API key。建议留空并优先使用 `apiKeyEnv`，避免把密钥写入配置文件。 |
| `apiKeyEnv` | `string` | `TINYFISH_API_KEY` | `credential-ref` | 承载 API key 的环境变量名。 |
| `baseURL` | `string` | `https://api.search.tinyfish.ai` | 普通 | API 端点基地址。必须使用 `http:` 或 `https:`。本机与私网 IP 会被拒绝。 |
| `location` | `string` | `undefined` | 普通 | 可选地区定位（例如 `US`、`CN`），会转发给 TinyFish。 |
| `language` | `string` | `undefined` | 普通 | 可选搜索语言（例如 `en`、`zh`），会转发给 TinyFish。 |

## 在哪里设置密钥

### 环境变量（推荐）

```sh
# Linux / macOS / Android Termux
export TINYFISH_API_KEY="sk-tinyfish-your-api-key"

# Windows PowerShell
$env:TINYFISH_API_KEY = "sk-tinyfish-your-api-key"
```

无需修改 YAML；插件在每次搜索时解析凭据。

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

行的 `id` 就是配置表单的键；重命名该行会同时重命名它的命名空间。

## 凭据解析顺序

每次搜索按以下顺序取第一个非空值：

1. 插件配置中的字面量 `apiKey`。
2. 凭据服务：`ctx.credentials.resolve(apiKeyEnv)`。
3. 启动环境：`launchEnvironmentOf(ctx).get(apiKeyEnv)`。
4. `process.env[apiKeyEnv]`，用于宿主之外的独立使用。

带解析器的提供方即使还没存入密钥也算 `available`；缺密钥时会在搜索阶段以 `WEB_PROVIDER_CREDENTIAL_MISSING` 报错，并指出所配置的变量名。错误表见[使用说明](USAGE.zh.md)。

## 就绪判定（`ready()`）

DeepSeek Harness 0.2.2 为 `WebSearchProvider` 增加了可选的 `ready(llmProvider): Promise<boolean>`。`dsh-tool-web` 用它决定是否向模型提供 `web_search`。`tinyfish` 按上面的凭据顺序检查：

- 有字面量 `apiKey` 时立即就绪；否则运行一次解析器。
- 解析出非空值即就绪；空字符串或没有值则未就绪。
- 凭据存储读取时抛错则返回 `false`，因为同一次读取也会让搜索失败。
- 该检查只读取配置，不访问 TinyFish，也不校验密钥，因此有值但错误的密钥也算就绪。
- TinyFish 在所有模型路由使用同一把密钥，所以 `llmProvider` 不影响结果。

`available()` 决定 `ctx.web` 能否选中该提供方；`ready()` 决定模型是否获得该工具。没有配置凭据时，`available()` 因为存在解析器而返回 `true`，`ready()` 则返回 `false`，因此工具会被收起，而不是每次调用都失败。
