# Usage Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/USAGE.zh.md)

Current plugin version: `0.24.0`. Build baseline: DeepSeek Harness `0.2.3-alpha.3` (2026-11-28); Node.js `^24.22.3 || >=26.13.1`.

## How a search flows

On a profile that composes this bundle, the model calls `web_search`, and the harness routes it through the web seam to this plugin. One search is one HTTP request:

```text
model → web_search → ctx.web → tinyfish → GET https://api.search.tinyfish.ai
```

```text
GET https://api.search.tinyfish.ai/?query=hello+world&location=US&language=en
x-api-key: <your TinyFish key>
user-agent: dsh-tinyfish-search/0.24.0
accept: application/json
```

`location` and `language` are sent only when configured; otherwise the request carries only `query`. No model call is made per search.

## Bundle rows

`cordis.patch.yml` composes three rows: the plugin row and two host-row overrides; the provider registers as `tinyfish` (`TINYFISH_PROVIDER_ID`) and the form is keyed by the profile row id `dsh-tinyfish-search`.

| Row | Effect |
|---|---|
| `dsh-tinyfish-search` | Registers the `tinyfish` provider |
| `web` | Sets `searchProvider: tinyfish` and restates `fetchProvider: http` |
| `tool-web` | Re-enables the model-facing tools: `disabled: false`, `search: true`, `fetch: true`, timeouts restated |

## Examples

### In-session search

```text
What is today's weather in Tokyo?
```

The model calls `web_search`; the harness routes it to TinyFish and returns normalized sources. In the GUI, open **Plugins → Built-in plugin settings → Web search and fetch → Web search provider**; the menu lists **TinyFish Search** (id `tinyfish`).

### Result shape

`results[]` maps to `WebSearchSource`, deduplicated by URL and capped to `maxResults`. `truncated` is `false` in this result. `date` and `publishedAt` both feed `publishedAt`; empty fields are omitted. TinyFish returns no long-form summary or generated answer, so `WebSearchSource.summary` and `WebSearchResult.content` stay empty.

### Geo and language targeting

```yaml
- id: dsh-tinyfish-search
  config:
    location: US
    language: en
```

This sends `?query=...&location=US&language=en`; blank or unset values send nothing.

## Errors and cancellation

| Code | When | What to do |
|---|---|---|
| `WEB_PROVIDER_CREDENTIAL_MISSING` | No key from any source | Set `TINYFISH_API_KEY`, store the key through the credentials service, or set a literal `apiKey` |
| `WEB_PROVIDER_ERROR` | HTTP error, or a success body that cannot be parsed; the upstream message is preserved for HTTP errors | Check the key, endpoint and network |
| `WEB_ABORTED` | The caller cancelled the search | Retry if still needed |

The missing-key message names the configured variable: `dsh-tinyfish-search has no API key for "TINYFISH_API_KEY"; set the environment variable, store it through the credentials service, or set a literal "apiKey" in the dsh-tinyfish-search config`.

A malformed TinyFish response (non-array `results`, items without a string `url`) degrades to zero sources instead of throwing. A dispatched search that bypasses `ready()` fails with `WEB_PROVIDER_CREDENTIAL_MISSING`; normally the tool is withheld first.
