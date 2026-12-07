# Install Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/INSTALL.zh.md)

## Requirements

- DSH with the `ctx.web` web seam, such as the `web` profile. Build baseline: `0.2.3-alpha.4` (2026-12-05). `engines.dsh`: `>=0.1.7-alpha.2 <0.3.0`.
- Node.js `^24.22.3 || >=26.13.1`. DSH 0.2.3 requires Node.js 24.22.3 or newer on the 24.x line, or 26.13.1 or newer.
- A [TinyFish API key](https://agent.tinyfish.ai/api-keys). Search is free regardless of wallet balance.
- pnpm `>=10` for git and source-checkout installs. Both install methods build `lib/` through the `prepare` script.

DSH checks `engines.dsh` before loading the row. A host outside the range is refused with the exact requirement; `dsh plugin --profile <name> allow-version` can exempt a specific pair. See [Requirements](../README.md#requirements).

## Install from npm

```sh
dsh plugin --profile web add dsh-tinyfish-search
dsh plugin --profile web add dsh-tinyfish-search@0.25.0   # pin an exact version
```

`--profile <name>` goes before `add`, `remove`, `update` and `allow-version`.

## Install from git

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

A git install fetches sources. pnpm runs `prepare` (`tsc -p tsconfig.build.json`) to compile `lib/`. The command tracks the default branch, so it also picks up unreleased changes.

## Install from a tarball or checkout

Run `npm pack` in the checkout. It builds `lib/` and writes the `.tgz` below.

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.25.0.tgz
dsh plugin --profile web add ./dsh-tinyfish-search        # source checkout
```

## Set the API key

Set the key before the first search. The environment variable keeps it out of config files.

```sh
export TINYFISH_API_KEY="your_api_key_here"                      # current shell
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.bashrc  # permanent (bash)
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.zshrc   # permanent (zsh)
source ~/.bashrc                                                 # or reopen the terminal
```

```powershell
setx TINYFISH_API_KEY "your_api_key_here"    # permanent, new terminals
$env:TINYFISH_API_KEY = "your_api_key_here"  # current session
```

For a literal `apiKey`, a custom `apiKeyEnv` or the credentials service, see the [Configuration Guide](CONFIG.md).

## Verify

Confirm that the bundle layer is composed:

```sh
dsh --profile web --dump-config | grep tinyfish   # layer present
```

Open **Plugins → Built-in plugin settings → Web search and fetch → Web search provider** and confirm that the menu lists **TinyFish Search** (id `tinyfish`). Ask a live question, such as "What is today's weather in Tokyo?" The model should call `web_search` and return TinyFish URLs and snippets.

Without a key, `WebSearchProvider.ready()` reports no usable credential and the tool layer withholds `web_search`. A search that bypasses that check fails with `WEB_PROVIDER_CREDENTIAL_MISSING` and names the configured variable. See the [Usage Guide](USAGE.md) error table.
