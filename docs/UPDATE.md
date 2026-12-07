# Update Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/UPDATE.zh.md)

Current release: `0.25.0`. Build baseline: DSH `0.2.3-alpha.4` (2026-12-05); Node.js `^24.22.3 || >=26.13.1`.

## Before you upgrade

- Check the host and Node versions. DSH 0.2.3 requires Node.js 24.22.3 or newer on the 24.x line, or 26.13.1 or newer.
- Back up your profile `cordis.patch.yml` if you have custom row overrides.

0.25.0 updates dependencies and documentation only. Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.3-alpha.3` to `0.2.3-alpha.4`; `@deepseek-ai/cordis` moves to `4.2.0-alpha.3` and `@deepseek-ai/schemastery` to `3.20.0-alpha.3`. `USER_AGENT` becomes `dsh-tinyfish-search/0.25.0`. `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0` and `engines.node` stays `^24.22.3 || >=26.13.1`. The API, configuration and search behavior are unchanged, so a host on DSH 0.2.3-alpha.3 can stay on 0.24.0.

## Upgrade commands

From npm:

```sh
dsh plugin --profile web add dsh-tinyfish-search@latest
dsh plugin --profile web add dsh-tinyfish-search@0.25.0   # exact version
```

From git:

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

From a tarball:

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.25.0.tgz
```

`--profile <name>` goes before `add`, `remove`, `update` and `allow-version`.

## After you upgrade

Restart the profile and run one search to confirm that `web_search` still returns TinyFish results. No configuration changes are needed. See [CHANGELOG.md](CHANGELOG.md) for details.

## Rollback

Install the previous version again:

```sh
dsh plugin --profile web add dsh-tinyfish-search@0.24.0
```

Rollback leaves the configuration unchanged; restart the profile afterward.

## If the plugin does not load

Check `dsh --profile web --dump-config | grep tinyfish` first. A row outside `engines.dsh` is refused at load with the exact requirement; `allow-version` can exempt a specific pair. See [Requirements](../README.md#requirements).
