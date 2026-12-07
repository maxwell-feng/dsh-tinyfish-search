# Release notes — v0.25.0

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/RELEASE.zh.md)

Release date: 2026-12-07

dsh-tinyfish-search 0.25.0 targets DeepSeek Harness `0.2.3-alpha.4` (released 2026-12-05). This is a dependency and documentation release. The provider API, configuration fields and search behavior do not change.

## Changes

- Move every `@deepseek-ai/dsh-*` devDependency from `0.2.3-alpha.3` to `0.2.3-alpha.4`.
- Move `@deepseek-ai/cordis` to `4.2.0-alpha.3` and `@deepseek-ai/schemastery` to `3.20.0-alpha.3`.
- Bump `USER_AGENT` to `dsh-tinyfish-search/0.25.0`; the test assertion is updated.
- Keep `engines.dsh` at `>=0.1.7-alpha.2 <0.3.0` and `engines.node` at `^24.22.3 || >=26.13.1`.
- Refresh the lockfile and workspace supply-chain exemptions for the new package set.

## Documentation

- Update every current-version and DSH-baseline reference to `0.25.0` / `0.2.3-alpha.4`.
- Rewrite the English and Chinese guides in plain, direct language; shorten repeated explanations.
- Present the provider fallback versions in the uninstall guide in chronological order.

## Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass against DeepSeek Harness 0.2.3-alpha.4.
- `node scripts/check-docs-language.ts` reports no problems.
- No live profile boot and no live TinyFish request were performed.

## Upgrade

```sh
dsh plugin --profile web add dsh-tinyfish-search@0.25.0
```

The API and configuration are unchanged. A host on DSH 0.2.3-alpha.3 can stay on 0.24.0.
