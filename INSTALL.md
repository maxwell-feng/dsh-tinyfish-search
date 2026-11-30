# Install Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/INSTALL.zh.md)

## Requirements

- DeepSeek Harness `dsh` with the web seam (for example the `web` profile). Build baseline: `0.2.3-alpha.3` (2026-11-28). `engines.dsh`: `>=0.1.7-alpha.2 <0.3.0`.
- Node.js `^24.22.3 || >=26.13.1`; DSH 0.2.3 needs 24.22.3+ on the 24.x line or 26.13.1+.
- A [TinyFish API key](https://agent.tinyfish.ai/api-keys). Search is free at any wallet balance.
- pnpm `>=10` for git and source-checkout installs, which build `lib/` through `prepare`.

DSH checks `engines.dsh` before loading the row; an outside host is refused with the exact requirement. `dsh plugin --profile <name> allow-version` can exempt that pair; see the [compatibility section](README.md#requirements).

## Install from npm

```sh
dsh plugin --profile web add dsh-tinyfish-search
dsh plugin --profile web add dsh-tinyfish-search@0.24.0   # pin an exact version
```

`--profile <name>` goes before `add`, `remove`, `update` and `allow-version`.

## Install from git

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

Git installs fetch sources; pnpm runs `prepare` (`tsc -p tsconfig.build.json`) to compile `lib/`. The command tracks the default branch, so it also picks up unreleased changes.

## Install from a tarball or checkout

Run `npm pack` in the checkout; it builds `lib/` and writes the `.tgz` below.

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.24.0.tgz
dsh plugin --profile web add ./dsh-tinyfish-search        # source checkout
```

## Set the API key

Set the key before the first search; the environment variable keeps it out of config files.

```sh
export TINYFISH_API_KEY="your_api_key_here"                      # current shell
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.bashrc  # permanent (bash)
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.zshrc   # permanent (zsh)
source ~/.bashrc                                                 # or reopen the terminal
```

```powershell
setx TINYFISH_API_KEY "your_api_key_here"    # permanent — new terminals
$env:TINYFISH_API_KEY = "your_api_key_here"  # current session
```

For a literal `apiKey`, a custom `apiKeyEnv` or the credentials service, see the [Configuration Guide](CONFIG.md).

## Verify

Check that the bundle layer is composed:

```sh
dsh --profile web --dump-config | grep tinyfish   # layer present
```

Open **Plugins → Built-in plugin settings → Web search and fetch → Web search provider** and confirm the menu lists **TinyFish Search** (id `tinyfish`). Ask a live question (for example "What is today's weather in Tokyo?"); the model should call `web_search` and return TinyFish URLs and snippets.

Without a key, `WebSearchProvider.ready()` reports no usable credential and the tool layer withholds `web_search`; a dispatched search that bypasses the gate fails with `WEB_PROVIDER_CREDENTIAL_MISSING`, naming the configured variable. See the [Usage Guide](USAGE.md) error table.
