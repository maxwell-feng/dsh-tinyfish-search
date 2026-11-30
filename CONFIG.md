# Configuration Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/CONFIG.zh.md)

Current plugin version: `0.24.0`. Build baseline: DeepSeek Harness `0.2.3-alpha.3` (2026-11-28); Node.js `^24.22.3 || >=26.13.1`.

## Fields

`Config` is a `@deepseek-ai/schemastery` schema. The Host renders the `dsh-tinyfish-search` form from it on **Plugins → TinyFish web search**. Every field is optional and volatile. Each search reads one snapshot of all five fields at its start, so a committed edit reaches the next search without a restart.

| Field | Type | Default | Role | Meaning |
| :--- | :--- | :--- | :--- | :--- |
| `apiKey` | `string` | `undefined` | `secret` | Literal API key. Leave it empty and prefer `apiKeyEnv` to keep secrets out of config files. |
| `apiKeyEnv` | `string` | `TINYFISH_API_KEY` | `credential-ref` | Environment variable that carries the API key. |
| `baseURL` | `string` | `https://api.search.tinyfish.ai` | Normal | API endpoint base. Must use `http:` or `https:`. Localhost and private IP ranges are blocked. |
| `location` | `string` | `undefined` | Normal | Optional geo targeting (for example `US`, `CN`), forwarded to TinyFish. |
| `language` | `string` | `undefined` | Normal | Optional search language (for example `en`, `zh`), forwarded to TinyFish. |

## Where to set the key

### Environment variable (recommended)

```sh
# Linux / macOS / Android Termux
export TINYFISH_API_KEY="sk-tinyfish-your-api-key"

# Windows PowerShell
$env:TINYFISH_API_KEY = "sk-tinyfish-your-api-key"
```

No YAML change is needed; the plugin resolves the credential on every search.

### Profile patch layer

Add an override in `$DSH_HOME/profiles/<profile>/cordis.patch.yml`:

```yaml
- id: dsh-tinyfish-search
  config:
    apiKeyEnv: TINYFISH_API_KEY
    baseURL: https://api.search.tinyfish.ai
    location: US
    language: en
```

The row `id` is the key for the configuration form; renaming the row renames its namespace.

## Credential resolution order

Each search resolves the API key from the first non-empty source:

1. Literal `apiKey` in the plugin config.
2. The credentials service: `ctx.credentials.resolve(apiKeyEnv)`.
3. The launch environment: `launchEnvironmentOf(ctx).get(apiKeyEnv)`.
4. `process.env[apiKeyEnv]`, for standalone use outside the host.

A provider with a resolver counts as `available` before a key is stored; a missing key surfaces at search time as `WEB_PROVIDER_CREDENTIAL_MISSING`, naming the configured variable. See the [Usage Guide](USAGE.md) for the error table.

## Readiness (`ready()`)

DeepSeek Harness 0.2.2 added optional `ready(llmProvider): Promise<boolean>` to `WebSearchProvider`. `dsh-tool-web` uses it to decide whether a model step gets `web_search`. `tinyfish` checks the credential chain above:

- A literal `apiKey` is ready immediately. Otherwise the resolver runs once.
- A non-empty resolved value means ready; an empty string or no value means not ready.
- A credential store that throws while read answers `false`, because the search would fail on the same read.
- The check reads configuration only. It never contacts TinyFish or validates the key, so a wrong-but-present key still counts as ready.
- TinyFish uses one key on every route, so `llmProvider` never changes the answer.

`available()` decides whether the web seam can select this provider; `ready()` decides whether the model is offered the tool. With no configured credential, `available()` returns `true` because a resolver exists, while `ready()` returns `false`, so the tool is withheld instead of failing on every call.
