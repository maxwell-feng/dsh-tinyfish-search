# dsh-tinyfish-search

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/README.md) | 中文

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）的网页搜索插件，把内置 `web_search` 工具接到 [TinyFish Search API](https://docs.tinyfish.ai/search-api)。每次搜索只发一个 GET 请求，不调用模型。

## 功能

- 在 `ctx.web` 上注册 `tinyfish` 搜索提供方。
- 每次搜索调用 `GET https://api.search.tinyfish.ai`，并在请求头中携带 `x-api-key`。
- 把 `results[]` 映射为 `WebSearchSource`，包含链接、标题、摘要和发布日期。
- 没有配置 API key 时不提供 `web_search`。

## 环境要求

- 带 `web` 服务的 DSH，例如 `web` profile。构建基线：`0.2.3-alpha.4`（2026-12-05）。`engines.dsh`：`>=0.1.7-alpha.2 <0.3.0`。
- Node.js `^24.22.3 || >=26.13.1`。
- 一个 [TinyFish API key](https://agent.tinyfish.ai/api-keys)。搜索免费，与钱包余额无关。

DSH 在加载插件行之前检查 `engines.dsh`。版本不在区间内的宿主会被拒绝，并给出确切的版本要求。确认接受风险后可执行：

```sh
dsh plugin --profile web allow-version dsh-tinyfish-search@0.25.0 --dsh-version <your-dsh-version> --accept-risk
```

## 安装

```sh
dsh plugin --profile web add dsh-tinyfish-search
```

从源码目录或本地构建的 tarball 安装（`npm pack` 生成 `.tgz`）：

```sh
dsh plugin --profile web add ./dsh-tinyfish-search
dsh plugin --profile web add ./dsh-tinyfish-search-0.25.0.tgz
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

`--profile <name>` 必须放在 `add`、`remove`、`update`、`allow-version` 之前。

## 配置

推荐通过环境变量设置 API key：

```sh
export TINYFISH_API_KEY="your_api_key_here"
```

Windows PowerShell 可用 `setx TINYFISH_API_KEY "your_api_key_here"` 在新终端中生效，或用 `$env:TINYFISH_API_KEY = "your_api_key_here"` 只对当前会话生效。其他字段（`apiKey`、`apiKeyEnv`、`baseURL`、`location`、`language`）可在 profile 的 `cordis.yml` 或补丁层中设置。

## 升级与卸载

```sh
dsh plugin --profile web add dsh-tinyfish-search@latest   # 升级
dsh plugin --profile web remove dsh-tinyfish-search        # 卸载
```

执行任一命令后重启 profile。

## 结果与错误

`results[]` 映射为 `WebSearchSource`，按 URL 去重，并按 `maxResults` 截断。`date` 与 `publishedAt` 都会写入 `publishedAt`；空字段会被省略。TinyFish 不返回长摘要或生成式答案，所以 `summary` 与 `content` 留空。

| 错误码 | 触发时机 | 处理方法 |
|---|---|---|
| `WEB_PROVIDER_CREDENTIAL_MISSING` | 所有来源都没有密钥 | 设置 `TINYFISH_API_KEY`、通过凭据服务存入密钥，或设置字面量 `apiKey` |
| `WEB_PROVIDER_ERROR` | HTTP 错误，或无法解析的响应体 | 检查密钥、端点和网络 |
| `WEB_ABORTED` | 调用方取消了搜索 | 如仍需要可重试 |

## 指南

[配置](docs/CONFIG.zh.md) · [更新日志](docs/CHANGELOG.zh.md)。两篇都有英文版。

## 开发

```sh
pnpm install
pnpm build     # tsc -> lib/
pnpm test      # node --test，模拟 fetch
pnpm typecheck # tsc --noEmit，覆盖 src + test + scripts
```

运行 `node scripts/check-docs-language.ts` 检查中英双语版本。发布通过 GitHub Actions 的 npm Trusted Publishing（OIDC）完成，见 [`.github/workflows/publish.yml`](./.github/workflows/publish.yml)。

## 许可证

MIT — 见 [LICENSE](./LICENSE)。
