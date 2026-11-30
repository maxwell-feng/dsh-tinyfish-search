# Update Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/UPDATE.zh.md)

Current release: `0.24.0`. Build baseline: DeepSeek Harness `0.2.3-alpha.3` (2026-11-28); Node.js `^24.22.3 || >=26.13.1`.

## Before you upgrade

- Check the host and Node versions: DSH 0.2.3 requires Node.js 24.22.3+ on the 24.x line, or 26.13.1+.
- Keep a copy of your profile `cordis.patch.yml` if you have custom row overrides.

0.24.0 updates dependencies and documentation only. Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.3-alpha.2` to `0.2.3-alpha.3`; `@deepseek-ai/cordis` moves to `4.2.0-alpha.2` and `@deepseek-ai/schemastery` to `3.20.0-alpha.2`. `USER_AGENT` becomes `dsh-tinyfish-search/0.24.0`. `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0` and `engines.node` stays `^24.22.3 || >=26.13.1`. API, configuration and search behavior are unchanged, so a host on DSH 0.2.3-alpha.2 can stay on 0.23.0.

## Upgrade commands

From npm:

```sh
dsh plugin --profile web add dsh-tinyfish-search@latest
dsh plugin --profile web add dsh-tinyfish-search@0.24.0   # exact version
```

From git:

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

From a tarball:

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.24.0.tgz
```

`--profile <name>` goes before `add`, `remove`, `update` and `allow-version`.

## After you upgrade

Restart the profile and run one search to confirm `web_search` still returns TinyFish results. No configuration changes are needed. See [CHANGELOG.md](CHANGELOG.md) for details.

## Rollback

Install the previous version again:

```sh
dsh plugin --profile web add dsh-tinyfish-search@0.23.0
```

Rollback leaves configuration unchanged; restart the profile afterward.

## If the plugin does not load

Check `dsh --profile web --dump-config | grep tinyfish` first. A row outside `engines.dsh` is refused at load with the exact requirement; `allow-version` can exempt that pair. See the [compatibility section](README.md#requirements).
