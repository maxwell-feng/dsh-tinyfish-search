# dsh-tinyfish-search

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/README.zh.md)

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) plugin that runs the built-in `web_search` tool on the [TinyFish Search API](https://docs.tinyfish.ai/search-api). One search is one GET request; no model call.

## What it does

- Registers the `tinyfish` search provider on `ctx.web`.
- Sends one `GET https://api.search.tinyfish.ai` per `web_search` call with `x-api-key`.
- Maps `results[]` to `WebSearchSource`.
- Returns URL, title, snippet and publication date when present.
- Withholds `web_search` when no API key is configured.

## Requirements

- DeepSeek Harness `dsh` with the web seam (for example the `web` profile). Build baseline: `0.2.3-alpha.3` (2026-11-28). `engines.dsh`: `>=0.1.7-alpha.2 <0.3.0`.
- Node.js `^24.22.3 || >=26.13.1`.
- A [TinyFish API key](https://agent.tinyfish.ai/api-keys). Search is free at any wallet balance.

DSH checks `engines.dsh` before loading the row; an outside host is refused with the exact requirement. To accept the risk:

```sh
dsh plugin --profile web allow-version dsh-tinyfish-search@0.24.0 --dsh-version <your-dsh-version> --accept-risk
```

## Install

```sh
dsh plugin --profile web add dsh-tinyfish-search
```

From a checkout or a locally built tarball (`npm pack` writes the `.tgz`):

```sh
dsh plugin --profile web add ./dsh-tinyfish-search
dsh plugin --profile web add ./dsh-tinyfish-search-0.24.0.tgz
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

`--profile <name>` goes before `add`, `remove`, `update` and `allow-version`.

## Configure

Set the API key (recommended):

```sh
export TINYFISH_API_KEY="your_api_key_here"
```

Windows PowerShell: use `setx TINYFISH_API_KEY "your_api_key_here"` for new terminals, or `$env:TINYFISH_API_KEY = "your_api_key_here"` for the current session. Other fields (`apiKey`, `apiKeyEnv`, `baseURL`, `location`, `language`) can be set in the profile `cordis.yml` or a patch layer.

## Guides

[Install](INSTALL.md) · [Configuration](CONFIG.md) · [Usage](USAGE.md) · [Update](UPDATE.md) · [Uninstall](UNINSTALL.md) · [Changelog](CHANGELOG.md); each has a Chinese edition.

## Development

```sh
pnpm install
pnpm build     # tsc -> lib/
pnpm test      # node --test, mocked fetch
pnpm typecheck # tsc --noEmit, src + test + scripts
```

Run `node scripts/check-docs-language.ts` to check the docs pairs. Publishing uses npm Trusted Publishing (OIDC) through GitHub Actions; see [`.github/workflows/publish.yml`](./.github/workflows/publish.yml).

## License

MIT — see [LICENSE](./LICENSE).
