# dsh-tinyfish-search

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/README.zh.md)

Web search provider for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH). It routes the built-in `web_search` tool to the [TinyFish Search API](https://docs.tinyfish.ai/search-api). Each search is one GET request; no model call is involved.

## What it does

- Registers the `tinyfish` provider on `ctx.web`.
- Calls `GET https://api.search.tinyfish.ai` with the `x-api-key` header for every search.
- Maps `results[]` to `WebSearchSource` with URL, title, snippet and publication date.
- Withholds `web_search` when no API key is configured.

## Requirements

- DSH with the `ctx.web` seam, such as the `web` profile. Verified on DSH `0.3.0-rc.2` (2026-12-14); `engines.dsh` is `>=0.1.7-alpha.2 <0.4.0`.
- Node.js `^24.22.3 || >=26.13.1`.
- A [TinyFish API key](https://agent.tinyfish.ai/api-keys). Search is free regardless of wallet balance.

DSH checks `engines.dsh` before loading the plugin. A host outside the range is refused with the exact requirement. To accept the risk:

```sh
dsh plugin --profile web allow-version dsh-tinyfish-search@0.26.0 --dsh-version <your-dsh-version> --accept-risk
```

## Install

```sh
dsh plugin --profile web add dsh-tinyfish-search
```

From a checkout or a locally built tarball (`npm pack` writes the `.tgz`):

```sh
dsh plugin --profile web add ./dsh-tinyfish-search
dsh plugin --profile web add ./dsh-tinyfish-search-0.26.0.tgz
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

Put `--profile <name>` before the subcommand (`add`, `remove`, `update`, `allow-version`).

## Configure

Set the API key in the environment (recommended):

```sh
export TINYFISH_API_KEY="your_api_key_here"
```

In Windows PowerShell, use `setx TINYFISH_API_KEY "your_api_key_here"` for new terminals, or `$env:TINYFISH_API_KEY = "your_api_key_here"` for the current session. The other fields (`apiKey`, `apiKeyEnv`, `baseURL`, `location`, `language`) can be set in the profile `cordis.yml` or a patch layer.

## Upgrade and uninstall

```sh
dsh plugin --profile web add dsh-tinyfish-search@latest   # upgrade
dsh plugin --profile web remove dsh-tinyfish-search        # uninstall
```

Restart the profile after either command.

## Result and errors

`results[]` maps to `WebSearchSource`, deduplicated by URL and capped at `maxResults`. `publishedAt` is used when present and `date` is the fallback; empty fields are omitted. TinyFish returns no long-form summary or generated answer, so `summary` and `content` stay empty.

| Code | When | What to do |
|---|---|---|
| `WEB_PROVIDER_CREDENTIAL_MISSING` | No key from any source | Set `TINYFISH_API_KEY`, store the key through the credentials service, or set a literal `apiKey` |
| `WEB_PROVIDER_ERROR` | HTTP error, or a response body that cannot be parsed | Check the key, endpoint and network |
| `WEB_ABORTED` | The caller cancelled the search | Retry if still needed |

## Guides

[Configuration](docs/CONFIG.md) · [Changelog](docs/CHANGELOG.md). Both have a Chinese edition.

## Development

```sh
pnpm install
pnpm build     # tsc -> lib/
pnpm test      # node --test, mocked fetch
pnpm typecheck # tsc --noEmit, src + test + scripts
```

Run `node scripts/check-docs-language.ts` to check both language editions. Publishing uses npm Trusted Publishing (OIDC) through GitHub Actions; see [`.github/workflows/publish.yml`](./.github/workflows/publish.yml).

## License

MIT — see [LICENSE](./LICENSE).
