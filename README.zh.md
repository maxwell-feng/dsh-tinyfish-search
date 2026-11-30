# dsh-tinyfish-search

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/README.md) | 中文

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 插件：把内置 `web_search` 工具接到 [TinyFish Search API](https://docs.tinyfish.ai/search-api)。每次搜索只发一次 GET 请求，不调用模型。

## 插件作用

- 在 `ctx.web` 上注册 `tinyfish` 搜索提供方。
- 每次 `web_search` 调用发送一次 `GET https://api.search.tinyfish.ai`，携带 `x-api-key`。
- 把 `results[]` 映射为 `WebSearchSource`。
- 结果包含链接、标题、摘要与发布日期（如有）。
- 未配置 API key 时不提供 `web_search`。

## 环境要求

- 带 `ctx.web` 服务的 DeepSeek Harness `dsh`（例如 `web` profile）。构建基线：`0.2.3-alpha.3`（2026-11-28）。`engines.dsh`：`>=0.1.7-alpha.2 <0.3.0`。
- Node.js `^24.22.3 || >=26.13.1`。
- 一个 [TinyFish API key](https://agent.tinyfish.ai/api-keys)。搜索在任意钱包余额下免费。

DSH 在加载插件行前校验 `engines.dsh`；区间外的宿主会被拒绝，并显示确切要求。要接受风险：

```sh
dsh plugin --profile web allow-version dsh-tinyfish-search@0.24.0 --dsh-version <your-dsh-version> --accept-risk
```

## 安装

```sh
dsh plugin --profile web add dsh-tinyfish-search
```

从源码目录或本地构建的 tarball 安装（`npm pack` 生成 `.tgz`）：

```sh
dsh plugin --profile web add ./dsh-tinyfish-search
dsh plugin --profile web add ./dsh-tinyfish-search-0.24.0.tgz
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

`--profile <name>` 必须放在 `add`、`remove`、`update`、`allow-version` 前。

## 配置

设置 API key（推荐）：

```sh
export TINYFISH_API_KEY="your_api_key_here"
```

Windows PowerShell 可用 `setx TINYFISH_API_KEY "your_api_key_here"` 对新终端生效，或用 `$env:TINYFISH_API_KEY = "your_api_key_here"` 仅对当前会话生效。其他字段（`apiKey`、`apiKeyEnv`、`baseURL`、`location`、`language`）可在 profile 的 `cordis.yml` 或补丁层中设置。

## 指南

[安装](INSTALL.zh.md) · [配置](CONFIG.zh.md) · [使用](USAGE.zh.md) · [更新](UPDATE.zh.md) · [卸载](UNINSTALL.zh.md) · [更新日志](CHANGELOG.zh.md)；每篇都有英文版。

## 开发

```sh
pnpm install
pnpm build     # tsc -> lib/
pnpm test      # node --test，模拟 fetch
pnpm typecheck # tsc --noEmit，覆盖 src + test + scripts
```

运行 `node scripts/check-docs-language.ts` 检查双语文档。发布使用 GitHub Actions 的 npm Trusted Publishing（OIDC）；见 [`.github/workflows/publish.yml`](./.github/workflows/publish.yml)。

## 许可证

MIT — 见 [LICENSE](./LICENSE)。
