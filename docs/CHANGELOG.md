# Changelog

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/CHANGELOG.zh.md)

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [0.28.1] - 2027-01-01

DeepSeek Harness 0.4.1-alpha.2 compatibility. Dependencies and documentation only; API, configuration and search behavior are unchanged.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency to `0.4.1-alpha.2`.
- Moved `@deepseek-ai/cordis` to `4.3.1-alpha.3` and `@deepseek-ai/schemastery` to `3.21.1-alpha.3`.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.28.1`; test assertion updated.
- Widened the DSH range to `>=0.1.7-alpha.2 <0.5.0` in `engines.dsh` and the DSH peerDependencies.
- Regenerated the lockfile and refreshed the workspace supply-chain exemptions.

### Documentation

- Updated current-version and DSH-baseline references to `0.28.1` / `0.4.1-alpha.2`.
- Tightened the English and Chinese guides and fixed wording and word-order issues.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass on DSH 0.4.1-alpha.2.
- `node scripts/check-docs-language.ts` passes.

## [0.27.0] - 2026-12-19

DeepSeek Harness 0.3.0-rc.4 compatibility. Dependencies and documentation only; API, configuration and search behavior are unchanged.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency to `0.3.0-rc.4`.
- Moved `@deepseek-ai/cordis` to `4.2.1` and `@deepseek-ai/schemastery` to `3.20.1`.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.27.0`; test assertion updated.
- Regenerated the lockfile and refreshed the workspace supply-chain exemptions.

### Documentation

- Updated current-version and DSH-baseline references to `0.27.0` / `0.3.0-rc.4`.
- Tightened the English and Chinese guides and fixed wording and word-order issues.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass on DSH 0.3.0-rc.4.
- `node scripts/check-docs-language.ts` passes.

## [0.26.0] - 2026-12-15

DeepSeek Harness 0.3.0-rc.2 compatibility. Dependencies and docs only; API, configuration and search behavior are unchanged.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency to `0.3.0-rc.2`.
- Moved `@deepseek-ai/cordis` to `4.2.0` and `@deepseek-ai/schemastery` to `3.20.0`.
- Widened the DSH range to `>=0.1.7-alpha.2 <0.4.0` in `engines.dsh` and the DSH peerDependencies.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.26.0`; test assertion updated.
- Regenerated the lockfile and refreshed the workspace supply-chain exemptions.

### Documentation

- Updated current-version and DSH-baseline references to `0.26.0` / `0.3.0-rc.2`.
- Tightened the English and Chinese guides and fixed the date fallback wording.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass on DSH 0.3.0-rc.2.
- `node scripts/check-docs-language.ts` passes.

## [0.25.0] - 2026-12-07

**DeepSeek Harness 0.2.3-alpha.4 alignment** — dependency and documentation release. API, configuration and search behavior are unchanged.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency from `0.2.3-alpha.3` to `0.2.3-alpha.4`.
- Moved `@deepseek-ai/cordis` to `4.2.0-alpha.3` and `@deepseek-ai/schemastery` to `3.20.0-alpha.3`.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.25.0`; test assertion updated.
- Kept `engines.dsh` at `>=0.1.7-alpha.2 <0.3.0` and `engines.node` at `^24.22.3 || >=26.13.1`.
- Regenerated the lockfile and refreshed the workspace supply-chain exemptions.

### Documentation

- Updated every current-version and DSH-baseline reference to `0.25.0` / `0.2.3-alpha.4`.
- Rewrote both language editions in plain, concise language.
- Fixed the provider fallback list in the uninstall guide to follow version order.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass against DeepSeek Harness 0.2.3-alpha.4.
- `node scripts/check-docs-language.ts` reports no problems.
- No live profile boot and no live TinyFish request were performed.

## [0.24.0] - 2026-12-01

**DeepSeek Harness 0.2.3-alpha.3 alignment** — dependency and documentation release. API, configuration and search behavior are unchanged.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency from `0.2.3-alpha.2` to `0.2.3-alpha.3`.
- Moved `@deepseek-ai/cordis` to `4.2.0-alpha.2` and `@deepseek-ai/schemastery` to `3.20.0-alpha.2`.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.24.0`; test assertion updated.
- `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`; `engines.node` stays `^24.22.3 || >=26.13.1`.
- Regenerated the lockfile and refreshed the workspace supply-chain exemption for the new package set.

### Documentation

- Rewrote the English and Chinese guides in plain, concise language.
- Updated every current-version and DSH-baseline reference to `0.24.0` / `0.2.3-alpha.3` (released 2026-11-28).
- Fixed numbered-list indentation, list markers, table alignment and Chinese word order.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass against DeepSeek Harness 0.2.3-alpha.3.
- `node scripts/check-docs-language.ts` reports no problems.
- No live profile boot and no live TinyFish request were performed.

## [0.23.0] - 2026-11-24

**DeepSeek Harness 0.2.3-alpha.2 alignment** — dependency, Node.js requirement and documentation release. API and configuration are unchanged; malformed-response handling is hardened.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency from `0.2.2-rc.5` to `0.2.3-alpha.2`.
- Moved `@deepseek-ai/cordis` to `4.2.0-alpha.1` and `@deepseek-ai/schemastery` to `3.20.0-alpha.1`; peer and dependency ranges admit the 0.2.3 line and earlier 0.2.x hosts.
- Raised `engines.node` to `^24.22.3 || >=26.13.1` to match DSH 0.2.3; CI and publish jobs pin Node.js 24.22.3.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.23.0`; test assertion updated.
- `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`; regenerated the lockfile and refreshed the workspace supply-chain exemption for `0.2.3-alpha.2`.

### Fixed

- `mapTinyFishResponse` returns zero sources for a null payload or null `results` entry instead of throwing; the malformed-response test covers both.

### Documentation

- Updated every current-version and DSH-baseline reference to `0.23.0` / `0.2.3-alpha.2`.
- Plugin Manager title in sentence case; both locale descriptions state the API-key requirement.
- Corrected Chinese word order and aligned `bundle layer`, credential-order and first-non-empty-value wording.
- Replaced the stale Settings → Web Search / `available: true` check with the 0.2.3 UI path and provider title; documented the three patch rows.
- Removed the Chinese changelog's extra separators; both sides now share one section structure.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass against DeepSeek Harness 0.2.3-alpha.2.
- `node scripts/check-docs-language.ts` passes with zero findings.
- No live profile boot or live TinyFish request was performed.

## [0.22.0] - 2026-11-20

**DeepSeek Harness 0.2.2-rc.5 alignment** — dependency and documentation release, with no API, configuration or behavior change.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency from `0.2.2-rc.3` to `0.2.2-rc.5`; regenerated the lockfile and refreshed the workspace supply-chain exemption.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.22.0` and updated its test assertion.
- `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`, so 0.21.0 remains admitted on the `0.2.x` line; this upgrade is optional.

### Documentation

- Updated every DSH baseline reference to `0.2.2-rc.5` (released 2026-11-18) and added the missing `[0.22.0]` changelog link.
- Fixed `allow-version` examples that omitted the required `--profile`, and corrected several Chinese wordings.
- Documented the `0.2.2-rc.5` search-provider change: the base composition no longer fixes `searchProvider`, and `dsh-web` selects per model route. The bundle patch still pins `searchProvider: tinyfish`, so search behavior is unchanged.
- Corrected the uninstall fallback description for hosts before and after `0.2.2-rc.5`, including presets that lose `web_search` with the host-level `tool-web` row; fixed the patch rationale and both release guides.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass against DeepSeek Harness 0.2.2-rc.5.
- No live profile boot or live TinyFish request was performed.

## [0.21.0] - 2026-11-13

**DeepSeek Harness 0.2.2-rc.3 alignment** — dependency-only release, with no API, configuration or behavior change. DSH 0.2.2-rc.3 has no plugin-facing breaking changes.

### Changed

- Updated every `@deepseek-ai/dsh-*` devDependency from `0.2.2-rc.2` to `0.2.2-rc.3`; regenerated the lockfile and refreshed the workspace supply-chain exemption.
- Bumped `USER_AGENT` to `dsh-tinyfish-search/0.21.0` and updated its test assertion.
- `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`, so 0.20.0 remains admitted on the `0.2.x` line; this upgrade is optional.

### Documentation

- Rewrote every guide in plain, concise language, updated all DSH version references to `0.2.2-rc.3`, and fixed the text and ordering defects in both languages.

### Verification

- `pnpm typecheck`, `pnpm build` and `pnpm test` (24 tests) pass against DeepSeek Harness 0.2.2-rc.3.
- No live profile boot or live TinyFish request was performed.

## [0.20.0] - 2026-11-12

### DeepSeek Harness 0.2.2-rc.2 Alignment — provider picker metadata

**Changed**

- **Harness alignment.** Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.2-rc.1` to `0.2.2-rc.2`, and the lockfile is regenerated against 0.2.2-rc.2. `@deepseek-ai/cordis` stays `~4.1.0` and `@deepseek-ai/schemastery` stays `~3.19.0`.
- **Double-line verification.** The build baseline is `0.2.2-rc.2` (released 2026-11-11 on the npm `next` tag) and the plugin is also verified on `0.2.2-rc.1` (npm `latest`). Both lines report typecheck clean, build clean and all **24** unit tests passing.
- **Provider picker metadata.** `TinyFishSearchProvider` now declares the optional `title` (`TinyFish Search`) and `description` members that `dsh-web` added in 0.2.2-rc.2, so the Web search provider menu shows a friendly name and a short note instead of only the raw `tinyfish` id.
- **Peer ranges unchanged.** The `@deepseek-ai/cordis` peer stays `^4.0.4 || ^4.0.6-alpha.1`; `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`, so this release is **not a mandatory upgrade**.
- **Supply-chain gate.** The workspace file exempts the 0.2.2-rc.2 package set from pnpm's minimum-release-age gate; the list stays a single, lockfile-derived block.
- **User-Agent attribution.** `USER_AGENT` is bumped to `dsh-tinyfish-search/0.20.0`.

**Documentation**

- The bilingual docs' verification baseline is now `0.2.2-rc.2` / plugin `0.20.0`, with `0.2.2-rc.1` recorded as the second line.
- The takeover note and the fallback note now name the base search default correctly: `deepseek-search-api` since 0.2.2-rc.2 (it was `deepseek-official` before), so `web_search` falls back to the DeepSeek Search API when the bundle layer is removed.

**Verification**

- `npx tsc -p tsconfig.json --noEmit` clean, `npm run build` clean, and all **24** unit tests pass against DeepSeek Harness 0.2.2-rc.2 and again against 0.2.2-rc.1.
- `node scripts/check-docs-language.ts` passing clean with zero findings across all document pairs.
- Not verified: a live boot into a real 0.2.2-rc.2 profile with the readiness gate exercised end to end, and a live TinyFish API request (the suite stubs `fetch`).

## [0.19.0] - 2026-11-05

### DeepSeek Harness 0.2.2-rc.1 Alignment — stale cosmokit override removed

**Changed**

- **Harness alignment.** Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.2-alpha.2` to `0.2.2-rc.1`, and the lockfile is regenerated against 0.2.2-rc.1. `@deepseek-ai/cordis` moves from `~4.0.6-alpha.1` to `~4.1.0` and the `@deepseek-ai/schemastery` dependency from `~3.18.6-alpha.1` to `~3.19.0`.
- **Double-line verification.** The build baseline is `0.2.2-rc.1` (released 2026-11-04 on the npm `next` tag) and the plugin is also verified on `0.2.1-rc.5` (npm `latest`, the desktop runtime). Both lines report typecheck clean, build clean and all **24** unit tests passing.
- **Peer ranges unchanged.** The `@deepseek-ai/cordis` peer stays `^4.0.4 || ^4.0.6-alpha.1`: `^4.0.4` already covers `4.1.0`, so the declaration does not exclude the new line and needs no widening. `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`, so this release is **not a mandatory upgrade**.
- **Supply-chain gate.** The workspace file exempts the 0.2.2-rc.1 package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases. The list stays a single, lockfile-derived block.
- **User-Agent attribution.** Updated the `USER_AGENT` constant to `dsh-tinyfish-search/0.19.0`.
- **Source change.** Only the `USER_AGENT` version string and its assertion in `test/apply.test.ts`. `src/`, `scripts/`, `locale/`, `.github/`, `cordis.patch.yml` and `tsconfig*.json` are otherwise untouched.

**Fixed**

- **A stale `@deepseek-ai/cosmokit` override contradicted cordis's declaration.** `pnpm-workspace.yaml` had carried `overrides: '@deepseek-ai/cosmokit': 1.8.7-alpha.1` since the first release on 2026-08-30. Cordis `4.1.0` declares `@deepseek-ai/cosmokit: ~1.9.0`, so that override forced the dependency tree onto a revision the declaration excludes — the declaration and the resolved tree disagreed. 0.19.0 deletes the override, and the lockfile now resolves cosmokit `1.9.0` as cordis declares. cosmokit `1.8.7-alpha.1` and `1.9.0` are byte-identical apart from their `package.json`, which is why no runtime failure ever surfaced; the inconsistency was latent, not benign, and it is corrected here.

**Documentation**

- The bilingual docs' verification baseline is now `0.2.2-rc.1` / plugin `0.19.0`, with `0.2.1-rc.5` recorded as the second line.
- The Node floor is stated where it now bites: `0.2.2-rc.1` raises the harness's own minimum Node.js to **24.9**, so on that host the effective requirement is Node 24.9+ even though this plugin's `engines.node` stays `^22.19.0 || >=24.0.0`. The plugin range is not changed.
- `WebSearchProvider.ready()` and its activation contract are unchanged between `0.2.2-alpha.2` and `0.2.2-rc.1`, so the readiness gate continues to apply and no documentation described otherwise.

**Verification**

- `npx tsc -p tsconfig.json --noEmit` clean, `npm run build` clean, and all **24** unit tests pass against DeepSeek Harness 0.2.2-rc.1 and again against 0.2.1-rc.5.
- `node scripts/check-docs-language.ts` passing clean with zero findings across all document pairs.
- Not verified: a live boot into a real 0.2.2-rc.1 profile with the readiness gate exercised end to end, and a live TinyFish API request (the suite stubs `fetch`).

## [0.18.1] - 2026-10-30

### Documentation correction — the "latest release" claim no longer held

**Fixed**

- **The Requirements entry named a stale release.** It described `0.2.2-alpha.2` as the harness's "latest release", which stopped being true when `0.2.1-rc.5` shipped on 2026-10-30. The two are not successive releases on one line: `0.2.2-alpha.2` belongs to the `alpha` line and `0.2.1-rc.5` is a maintenance release cut from the older `0.2.1` line. The entry now states which line carries `WebSearchProvider.ready()` — `0.2.2-alpha.2` — and that the `0.2.1-rc.*` line predates it, so a profile on that line runs this plugin without the readiness gate. Both languages were corrected together.

**Unchanged**

- **No code, dependency or lockfile change.** `package.json` dependencies, `src/`, `test/` and every behavioural contract are identical to 0.18.0; only the two README Requirements entries differ.

**Verification**

- `node scripts/check-docs-language.ts` clean with zero findings across all pairs.
- `npx tsc -p tsconfig.json --noEmit` clean; `npm run build` clean; all **24** unit tests pass.

## [0.18.0] - 2026-10-28

### DeepSeek Harness 0.2.2-alpha.2 Alignment — providers can now report readiness

**Added**

- **`WebSearchProvider.ready()`.** DeepSeek Harness 0.2.2-alpha.2 added an optional `ready(llmProvider): Promise<boolean>` member to both web provider contracts; it is the activation condition `dsh-tool-web` reads before it declares or dispatches `web_search`. The `tinyfish` provider now implements it: configuration is inspected locally and no network request is made. A literal `apiKey`, or a `resolveApiKey` thunk that yields a non-empty value, means ready; anything else — including a credential store that cannot be read — means not ready. TinyFish authenticates every model route with the same key, so the route id never changes the answer, and the argument is accepted for contract conformance only. The user-visible effect: when no usable credential exists, the model step no longer sees a `web_search` tool at all, instead of the tool appearing and every call failing with `WEB_PROVIDER_CREDENTIAL_MISSING`.
- **Two unit tests** cover readiness: one asserts the literal-key, resolver, empty-resolver and throwing-resolver cases while a stubbed `fetch` fails the test if it is ever called; the other asserts the mounted plugin's registered provider answers `ready()` from configuration alone, with and without a credential seam.

**Changed**

- **Harness alignment.** Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.1-rc.2` to `0.2.2-alpha.2`, and the lockfile is regenerated against 0.2.2-alpha.2. `@deepseek-ai/cordis` moves to `~4.0.6-alpha.1` and the `@deepseek-ai/schemastery` dependency to `~3.18.6-alpha.1`.
- **Peer range widened.** The `@deepseek-ai/cordis` peer becomes `^4.0.4 || ^4.0.6-alpha.1`, so a host still carrying cordis 4.0.4 or 4.0.5 admits the plugin alongside one on `4.0.6-alpha.1`. `engines.dsh` stays `>=0.1.7-alpha.2 <0.3.0`, so this release is **not a mandatory upgrade**.
- **Supply-chain gate.** The workspace file exempts the 0.2.2-alpha.2 package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases. The list stays a single, lockfile-derived block.
- **User-Agent attribution.** Updated the `USER_AGENT` constant to `dsh-tinyfish-search/0.18.0`.
- **Source change.** Only `ready()` and the `USER_AGENT` version string. `available()`, `search()`, response mapping, error mapping, and every configuration field are untouched.

**Deliberately not done**

- **No `summary` or `content` pass-through.** The seam gained an optional `WebSearchSource.summary` and already carried an optional `WebSearchResult.content`, but both are optional precisely because not every provider returns them, and the upstream contract says an adapter must not invent them. The TinyFish Search API returns `position`, `site_name`, `title`, `url`, `snippet`, `date` and, for other `domain_type` values, a few type-specific extras — no long-form summary and no generated answer — and `src/types.ts` carries no such field. No mapping is added, so the adapter never returns fields the upstream does not provide.

**Documentation**

- The bilingual docs' verification baseline is now `0.2.2-alpha.2` / plugin `0.18.0`.
- README, CONFIG, INSTALL, UPDATE, USAGE, UNINSTALL, CHANGELOG and `docs/RELEASE.md` updated in both languages, each side describing the same readiness behavior and the same upgrade steps.

**Verification**

- `npx tsc -p tsconfig.json --noEmit` clean, `npm run build` clean, and all **24** unit tests pass against DeepSeek Harness 0.2.2-alpha.2.
- `node scripts/check-docs-language.ts` passing clean with zero findings across all document pairs.
- Not verified: a live boot into a real 0.2.2-alpha.2 profile with the readiness gate exercised end to end, and a live TinyFish API request (the suite stubs `fetch`).

## [0.17.1] - 2026-10-18

### Documentation rendering fix — no runtime, configuration or tool-surface change

**Fixed**

- **The changelog rendered its version headings as literal brackets.** `CHANGELOG.md` and `CHANGELOG.zh.md` carried a link-reference block that stopped at `[0.14.0]`, so the `[0.17.0]`, `[0.16.0]` and `[0.15.0]` headings had no definition to resolve against. GitHub rendered them as the raw text `[0.17.0]` instead of a link, which read as scrambled text. The three missing definitions are added, and every heading in both files now resolves.
- **The language switcher could not be followed from npm.** The npm registry picks `readmeFilename: README.zh.md` for this package — it sorts the `README*` candidates and takes the last — so npm shows the Chinese document. Its link back to the English README is a relative path that npm cannot resolve on `www.npmjs.com`, so it went nowhere. Every language switcher in both languages now uses an absolute `https://github.com/.../blob/main/...` URL, which resolves on GitHub, on npm, and in any other renderer.
- **The bilingual-documents gate accepts both forms.** `scripts/check-docs-language.ts` required the switcher to be a bare relative filename. It now accepts a relative name or an absolute repository URL, still asserting that the target names the twin, so the gate keeps its guarantee without forcing the form that breaks on npm.

**Verification**

- `pnpm run typecheck` clean, and all **22** unit tests pass.
- `node scripts/check-docs-language.ts` passing clean across all document pairs.
- Every relative link in the repository resolves (106 checked, 0 broken); every language switcher was fetched and returns HTTP 200.

## [0.17.0] - 2026-10-18

### DeepSeek Harness 0.2.1-rc.2 Alignment — verified, not a forced upgrade

**Changed**

- **Harness alignment.** Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.1-alpha.4` to `0.2.1-rc.2`, and the lockfile is regenerated against 0.2.1-rc.2. `@deepseek-ai/cordis` moves to `^4.0.5` and `@deepseek-ai/schemastery` to `^3.18.5`.
- **Supply-chain gate.** The workspace file exempts the 0.2.1-rc.2 package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases. The list stays a single, lockfile-derived block.
- **User-Agent attribution.** Updated the `USER_AGENT` constant to `dsh-tinyfish-search/0.17.0`.
- **Ranges are unchanged.** `engines.dsh` and the `@deepseek-ai/dsh-*` peers stay `>=0.1.7-alpha.2 <0.3.0`, so this release is **not a mandatory upgrade**: `dsh-tinyfish-search@0.16.0` is still admitted on DeepSeek Harness 0.2.1-rc.2.
- **Source change.** Beyond the `USER_AGENT` version string, none. The `ctx.web` search-provider contract (`registerSearchProvider`, `WebSearchProvider`, `WebSearchRequest`, `WebSearchResult`, `WebError`) is declaration-identical between 0.2.1-alpha.4 and 0.2.1-rc.2, so no provider logic changed and no configuration field moved.

**Documentation**

- The bilingual docs' verification baseline is now `0.2.1-rc.2` / plugin `0.17.0`.
- Rewrote the "Harness compatibility gate" section: since DSH `0.2.1-alpha.4`, a package's own `engines.dsh` range decides admission alone and the peers are ignored for that check (earlier releases read the peers only). Both rules match with prerelease semantics, and a refusal record reports `requirements`.
- Added the 0.17.0 upgrade paragraph the Chinese README was missing, so both languages list the same upgrade history.

**Verification**

- `pnpm run typecheck` clean, `pnpm run build` clean, and all **22** unit tests pass against DeepSeek Harness 0.2.1-rc.2.
- `node scripts/check-docs-language.ts` passing clean with zero findings across all document pairs.
- Not verified: a live boot into a real 0.2.1-rc.2 profile, and a live TinyFish API request (the suite stubs `fetch`).

## [0.16.0] - 2026-10-16

### DeepSeek Harness 0.2.1-alpha.4 Alignment — verified, not a forced upgrade

**Changed**

- **Harness alignment.** Every `@deepseek-ai/dsh-*` devDependency moves from `0.2.1-alpha.2` to `0.2.1-alpha.4`, and the lockfile is regenerated against 0.2.1-alpha.4. `@deepseek-ai/cordis` stays `^4.0.4` and `@deepseek-ai/schemastery` stays `^3.18.4`.
- **Supply-chain gate.** The workspace file exempts the 0.2.1-alpha.4 package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases. The previous exemption list also carried a duplicate `minimumReleaseAgeExclude` key whose stale `0.2.0-rc.2` entries made pnpm reject the regenerated lockfile; the list is now a single, lockfile-derived block.
- **User-Agent attribution.** Updated the `USER_AGENT` constant to `dsh-tinyfish-search/0.16.0`.
- **Peer ranges are unchanged.** They stay `>=0.1.7-alpha.2 <0.3.0`, so this release is **not a mandatory upgrade**: `dsh-tinyfish-search@0.15.0` is still admitted on DeepSeek Harness 0.2.1-alpha.4.
- **Source change.** Beyond the `USER_AGENT` version string, none. The `ctx.web` search-provider contract (`registerSearchProvider`, `WebSearchProvider`, `WebSearchRequest`, `WebSearchResult`, `WebError`) is source-identical between 0.2.1-alpha.2 and 0.2.1-alpha.4, so no provider logic changed and no configuration field moved.

**Verification**

- `pnpm run typecheck` clean, `pnpm run build` clean, and all **22** unit tests pass against DeepSeek Harness 0.2.1-alpha.4.
- `node scripts/check-docs-language.ts` passing clean with zero findings across all document pairs.
- Not verified: a live boot into a real 0.2.1-alpha.4 profile, and a live TinyFish API request (the suite stubs `fetch`).

## [0.15.0] - 2026-10-11

### DeepSeek Harness 0.2.1-alpha.2 Alignment & Display Metadata Manifest Support

**Added**

- **Display metadata and icon.** Bundled native `icon.svg` vector artwork and bilingual display manifest resources (`locale/en.json`, `locale/zh.json`) conforming to DSH 0.2.1-alpha.2 display conventions for Plugin Manager. `package.json` exports `./locale/*.json`, `./icon` and declares top-level `"icon": "./icon.svg"`.
- **Self-contained prepare script.** Changed `"prepare"` in `package.json` to `"tsc -p tsconfig.build.json"` so git installs compile `lib/` cleanly without requiring a global `pnpm` binary on the host.

**Changed**

- **Harness alignment.** Upgraded all development dependencies to DeepSeek Harness 0.2.1-alpha.2 and verified the entire test suite against it.
- **Peer ranges compatibility.** Maintained peer dependencies range `>=0.1.7-alpha.2 <0.3.0`. The plugin is fully admitted on runtime versions 0.1.7, 0.2.0, and 0.2.1-alpha.2 without requiring manual exemptions.
- **Cleaned legacy export.** Removed deprecated `./package.json` self-export from the exports map in `package.json`.
- **User-Agent attribution.** Updated the `USER_AGENT` constant to `dsh-tinyfish-search/0.15.0`.
- **CLI syntax documentation.** Updated all guides to place `--profile <name>` before forwarded subcommands such as `add`, `remove`, and `update`.

**Verification**

- `pnpm run typecheck` clean, `pnpm run build` clean, and all 22 unit tests pass against DeepSeek Harness 0.2.1-alpha.2.
- `node scripts/check-docs-language.ts` passing clean with zero findings across all document pairs.

## [0.14.0] - 2026-09-29

### DeepSeek Harness 0.2.0-rc.2 Alignment — verified, not a forced upgrade

No runtime, configuration or tool-surface change: the plugin behaves exactly as 0.13.0.

**Changed**

- **Harness alignment.** Development dependencies move to DeepSeek Harness 0.2.0-rc.2, and this release is verified against it.
- **Peer ranges stay `>=0.1.7-alpha.2 <0.3.0`.** Because `0.13.0` already declared that widened range, **`0.13.0` is admitted on `0.2.0-rc.2` too**: 0.14.0 re-verifies the plugin against the new runtime rather than rescuing an incompatible one. The release still refused on `0.2.0-rc.2` is the narrow-range `0.12.0`, whose `^0.1.7-alpha.2` peers exclude `0.2.x`. `engines.dsh` carries the same range and `engines.node` is unchanged.
- **Seam audit.** The web search-provider seam, the credential resolver, the volatile `Config` schema the Host reads as `entry.fiber.runtime.Config`, and `launchEnvironmentOf` are source-identical between `0.2.0-rc.1` and `0.2.0-rc.2`. The `0.2.0-rc.2` delta is additive — Cordis Inspect diagnostics, `TypertGateway.hasLiveClient()`, and timed user questions — and touches no interface this plugin uses.
- **Source change.** Exactly one line of plugin source moved: the `USER_AGENT` version constant.
- **Supply-chain gate.** `pnpm-workspace.yaml` now exempts the exact `0.2.0-rc.2` package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases.
- **Documentation.** The install, update, configuration, usage and uninstall guides carry the 0.14.0 banners and commands in both languages.
- **Bilingual proofread.** Five Chinese-only defects were corrected so the pair matches again: two README upgrade notes (0.8.1 and 0.6.1) that had drifted from their English counterparts, the sample configuration in `CONFIG.zh.md` whose `location`/`language` values and extra `apiKey` line diverged from the English example, and two `UPDATE.zh.md` items — the 0.10.0 section title had lost its `/ 0.8.x` range, and the verification step had lost the `web_search` wording. All eight document pairs were re-checked for section order, numbering, list order and table alignment; no ordering defect remained.

**Verification**

- `pnpm run typecheck` clean, `pnpm run build` clean, and all 22 unit tests pass against DeepSeek Harness 0.2.0-rc.2.
- The harness's own published `evaluatePluginCompatibility` from `@deepseek-ai/dsh-app-boot@0.2.0-rc.2` reports runtime `0.2.0-rc.2`, admits `0.14.0` on `0.2.0-rc.2`, `0.2.0-rc.1`, `0.2.0`, `0.1.7-rc.2` and `0.1.7-alpha.2`, and refuses `0.12.0` on `0.2.0-rc.2`; a `0.1.6-alpha.2` host is refused as the guides state.
- `0.13.0` with its unchanged peers is admitted on `0.2.0-rc.2`, confirming this release is not a forced upgrade.

## [0.13.0] - 2026-09-28

### DeepSeek Harness 0.2.0-rc.1 Alignment — admitted by the peer-compatibility gate

No runtime, configuration or tool-surface change: the plugin behaves exactly as 0.12.0.

**Changed**

- **Harness alignment.** Development dependencies move to DeepSeek Harness 0.2.0-rc.1, and this release is verified against it.
- **Peer ranges widen to >=0.1.7-alpha.2 <0.3.0.** DeepSeek Harness 0.2.0-rc.1 refuses a plugin row whose `@deepseek-ai/dsh*` peer ranges do not match the running runtime, and prereleases participate in range matching. The previous `^0.1.7-alpha.2` range excludes `0.2.x`, so **0.12.0 is refused on 0.2.0-rc.1**; the widened range admits the `0.2.x` line, including `0.2.0-rc.1`, and keeps the whole `0.1.7` line from `0.1.7-alpha.2` through `0.1.7-rc.2` admitted. `engines.dsh` carries the same range and `engines.node` is unchanged.
- **Seam audit.** The web search-provider seam, the credential resolver, the volatile `Config` schema the Host reads as `entry.fiber.runtime.Config`, and `launchEnvironmentOf` are source-identical between `0.1.7-rc.2` and `0.2.0-rc.1`.
- **Source change.** Exactly one line of plugin source moved: the `USER_AGENT` version constant.
- **Supply-chain gate.** `pnpm-workspace.yaml` now exempts the exact `0.2.0-rc.1` package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases.
- **Documentation.** The install, update, configuration, usage and uninstall guides carry the 0.13.0 banners and commands in both languages, and their compatibility-gate sections state that `0.2.0-rc.1` refuses `0.12.0`.

**Verification**

- `pnpm run typecheck` clean, `pnpm run build` clean, and all 22 unit tests pass against DeepSeek Harness 0.2.0-rc.1.
- A frozen-lockfile install passes pnpm's supply-chain gate.
- The harness's own published `evaluatePluginCompatibility` from `@deepseek-ai/dsh-app-boot@0.2.0-rc.1` reports runtime `0.2.0-rc.1`, admits `0.13.0` on `0.2.0-rc.1`, `0.2.0`, `0.1.7-rc.2` and `0.1.7-alpha.2`, and refuses `0.12.0` on `0.2.0-rc.1`; a `0.1.6-alpha.2` host is refused as the guides state.
- The packed 0.13.0 tarball carries the built `lib/`, `cordis.patch.yml` and `LICENSE`.

## [0.12.0] - 2026-09-24

### DeepSeek Harness 0.1.7-rc.2 Alignment

No runtime, configuration or tool-surface change: the plugin behaves exactly as 0.11.1.

**Changed**

- **Harness alignment.** Development dependencies move to DeepSeek Harness 0.1.7-rc.2, and this release is verified against it.
- **Peer ranges are unchanged.** They stay ^0.1.7-alpha.2, the release line that introduced volatile config, so the plugin still installs on every 0.1.7 prerelease from alpha.2 through rc.2. The harness engine range and the Node engine range are unchanged.
- **Seam audit.** Every interface this plugin uses is identical in the rc.1 and rc.2 sources: the web search-provider seam, the credential resolver, the volatile configuration schema the Host reads, and the launch-environment lookup.
- **Source change.** Exactly one line of plugin source moved: the `USER_AGENT` version constant.
- **Supply-chain gate.** The workspace file now exempts the rc.2 packages from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases.
- **Documentation.** The install, update, configuration, usage and uninstall guides carry the 0.12.0 banners and commands in both languages.

**Fixed**

- **Line endings.** The repository had no `.gitattributes`, so a Windows checkout wrote some files back as CRLF and left others as LF. Every text file is now pinned to LF, matching the sibling dsh-kingdee repository.
- **Older changelog entries.** The Chinese list repeated category labels across eight releases, one release body had shrunk to a single line, and a security entry had lost its CVE identifiers. The English side named the wrong user-agent value in one release. All are corrected.

**Verification**

- Type check and build are clean, and all 22 unit tests pass against DeepSeek Harness 0.1.7-rc.2.
- A frozen-lockfile install passes pnpm's supply-chain gate.
- The declared peers pass the host's own compatibility check on rc.2, rc.1 and alpha.2: admitted, no exemption required. A 0.1.6 host is refused, as the install and update guides state.

## [0.11.1] - 2026-09-23

### Documentation and repository-tooling release — no runtime, configuration or tool-surface change

**Changed**

- **The repository now holds TypeScript sources only.** The bilingual-documents gate moved from `scripts/check-docs-language.mjs` to `scripts/check-docs-language.ts`. Node ≥22.19 strips the types, so the gate still runs with no dependencies installed and still gates CI before the install step. `scripts/**/*.ts` joined the `tsconfig.json` include list, so `pnpm run typecheck` covers the gate as well.
- `USER_AGENT` bumped to `dsh-tinyfish-search/0.11.1`.

**Fixed**

- **Upgrade notes ran out of order.** The README carried the 0.8.1 note twice — one copy sitting above 0.11.0 — and had no 0.8.0 note; the Chinese README had the 0.8.1 note between 0.10.0 and 0.9.0. Both sides now run strictly newest-first, with the same releases covered.
- **Changelog link references were incomplete.** English had no definition for 0.1.9 / 0.1.8 / 0.1.7; the Chinese side had no link-reference block at all, so every `[x.y.z]` heading rendered as a literal bracket. Both sides now define every release in descending order.
- **Duplicated rules and mismatched heading levels.** Five duplicated `---` rules were removed from the Chinese changelog, and both sides now use one release-subtitle heading per release.

**Verification**

- `pnpm run typecheck` clean (now including `scripts/`), `pnpm run build` clean, and **22** unit tests passing against DeepSeek Harness `0.1.7-rc.1`.
- `node scripts/check-docs-language.ts` green; the docs audit that found these defects reports no remaining findings.

## [0.11.0] - 2026-09-23

### DeepSeek Harness 0.1.7-rc.1 Alignment — schema-driven volatile configuration

**Changed**

- **Harness alignment.** `devDependencies` are pinned to DeepSeek Harness `0.1.7-rc.1` (the latest release) and the plugin is verified against it. The `@deepseek-ai/dsh-*` peer ranges are `^0.1.7-alpha.2` — the release line that introduced volatile config — so the plugin stays installable on both `0.1.7-alpha.2` and `0.1.7-rc.1`; the two are source-identical for every package this plugin consumes. `engines.dsh` is `^0.1.7-alpha.2`, `engines.node` stays `^22.19.0 || >=24.0.0`, `@deepseek-ai/cordis` moves to `4.0.4`, and `@deepseek-ai/schemastery` moves to `3.18.4`.
- **Configuration migrated to the 0.1.7 volatile schema.** Every field is declared `.volatile()`, so `apply` receives one live reference per field instead of a frozen value. The plugin no longer registers anything on `ctx.settings`: the Host discovers the exported `Config` schema as `entry.fiber.runtime.Config` and renders this entry's form itself, keyed by the profile row id. Removed `ctx.inject(['settings'])`, the `installSection` call, and the exported `TINYFISH_SETTINGS_NAMESPACE`; dropped the `@deepseek-ai/dsh-settings` dependency.
- **One snapshot per search.** The provider is registered with a thunk that reads `.get()` for all five fields at the start of each search, so one search can never mix a `baseURL` read from before a committed edit with an `apiKeyEnv` read from after it. Provider registration itself is never replaced.
- **`pnpm-workspace.yaml`** now exempts the exact `0.1.7-rc.1` package set from pnpm's minimum-release-age gate, which otherwise rejects DSH's continuously published prereleases.
- `USER_AGENT` bumped to `dsh-tinyfish-search/0.11.0`.

**Added**

- **Harness compatibility gate documented.** DeepSeek Harness 0.1.7-rc.1 verifies a plugin's `@deepseek-ai/dsh*` peers against the running runtime and refuses an incompatible row at load. This release declares peers it satisfies, so no exemption is needed; the README and the install and update guides document the refusal and its `dsh plugin allow-version` remedy.
- A test asserting the schema yields one live volatile reference per field and carries every default the schema-driven form renders.
- `scripts/check-docs-language.mjs` enforces documents, source strings and pairs locally and in CI, which runs it before installing dependencies.

**Changed (documentation)**

- **Documentation normalized.** Every document is single-language — `X.md` English, `X.zh.md` Chinese — with complete pairs and switcher lines; the bilingual changelog was split so both sides cover every release.

**Verification**

- `pnpm run typecheck` clean, `pnpm run build` clean, and **22** unit tests passing against `@deepseek-ai/dsh-web` / `dsh-credentials` / `dsh-launch-environment` / `dsh-llm` `0.1.7-rc.1`.
- `node scripts/check-docs-language.mjs` green; `pnpm install --frozen-lockfile` passes the supply-chain gate.

## [0.10.0] - 2026-09-18

### DeepSeek Harness 0.1.6-alpha.2 Alignment

- **Harness compatibility**: `@deepseek-ai/dsh-*` peer ranges updated to `^0.1.6-alpha.2`. `devDependencies` bumped to `0.1.6-alpha.2`, `engines.dsh` updated to `^0.1.6-alpha.2`, and `engines.node` remains `^22.19.0 || >=24.0.0`.
- **Seam audit**: Verified that all consumed seams (`ctx.web` search provider registration, `ctx.settings.installSection`, `ctx.credentials.resolve`, and `launchEnvironmentOf`) remain fully compatible with DSH `0.1.6-alpha.2`. SSRF defense policies (http/https only, rejection of localhost/loopback/private/reserved subnets) continue to protect all external requests.
- **Attribution**: `USER_AGENT` bumped to `dsh-tinyfish-search/0.10.0`.
- **Quality & Verification**: 21 unit tests passing, TypeScript compilation and typecheck completely clean. Refreshed all bilingual documentation for `0.1.6-alpha.2`.

## [0.9.0] - 2026-09-16

### DeepSeek Harness 0.1.6-alpha.1 Alignment & Lean Distribution

- **Harness compatibility**: `@deepseek-ai/dsh-*` peer ranges are now `^0.1.6-alpha.1` — the previous `^0.1.5-rc.2` range does not satisfy a `0.1.6` prerelease under SemVer prerelease rules, so a `0.1.6` host reported an unmet peer on install. `devDependencies` moved to the same set, `engines.dsh` is `^0.1.6-alpha.1`, and `engines.node` now follows the host range `^22.19.0 || >=24.0.0`.
- **Seam audit**: every seam this plugin consumes — `ctx.web` (`registerSearchProvider`, `WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebSearchSource` / `WebError`), `ctx.settings.installSection`, `ctx.credentials.resolve`, and `launchEnvironmentOf` — is source-identical between `0.1.5-rc.2` and `0.1.6-alpha.1`, so no provider source changed and the SSRF defenses (http/https only, localhost/loopback/private/reserved rejection) carry over unchanged.
- **Lean distribution package**: the published tarball now ships only `lib/`, `cordis.patch.yml`, and `LICENSE` — 15 files and 14.8 kB packed, down from 27 files and 35.9 kB. The bilingual guides stay in the repository and are no longer installed into your profile's `node_modules`. `package.json` and `LICENSE` are always packed by npm, and npm's packing rules also force the two `README` files.
- `USER_AGENT` bumped to `dsh-tinyfish-search/0.9.0`; typecheck clean and all 21 tests pass against `0.1.6-alpha.1`.

## [0.8.3] - 2026-09-13

### Release Asset Packaging

- Streamlined release assets to ship exclusively the production tarball without redundant raw documentation files.

## [0.8.2] - 2026-09-13

### Security & Ecosystem Synchronization

- **SSRF Defenses & Host Boundary Protection**:
  - Implemented strict protocol and host assertions in `src/provider.ts`: only `http:` and `https:` are permitted, and requests targeting `localhost`, loopback addresses (`127.0.0.0/8`, `::1`), RFC1918 private IP subnets (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`), and reserved address spaces are strictly rejected.
- **DeepSeek Harness 0.1.5-rc.2 Verification & Document Refresh**:
  - Pruned legacy workspace multi-version rules in `pnpm-workspace.yaml`.
  - Bumped `USER_AGENT` attribution header to `dsh-tinyfish-search/0.8.2`.
  - Refreshed all bilingual documentation (`INSTALL.md`, `INSTALL.zh.md`, `UPDATE.md`, `UPDATE.zh.md`, `USAGE.md`, `USAGE.zh.md`, `CONFIG.md`, `CONFIG.zh.md`, `UNINSTALL.md`, `UNINSTALL.zh.md`, `README.md`, `README.zh.md`), confirming verification against DeepSeek Harness `0.1.5-rc.2`.
  - All 21 test cases passing.

## [0.8.1] - 2026-09-11

### Security

- **Resolved all Dependabot security alerts for `js-yaml`**:
  - Upgraded `js-yaml` devDependency from `4.1.1` to `4.3.2`.
  - Fixes CVE-2026-84375 (GHSA-2883-xcg3-v3hh), GHSA-5p4m-2wfm-xmqj (CVE-2026-59870), CVE-2026-59869 (GHSA-52cp-r559-cp3m), and CVE-2026-53550 (GHSA-h67p-54hq-rp68).
  - All 8 open Dependabot vulnerability alerts are now fully resolved and closed on GitHub.
  - Bumped `USER_AGENT` attribution header to `dsh-tinyfish-search/0.8.1`.
  - Recompiled and verified all 20 test cases pass.

## [0.8.0] - 2026-09-11

**Changed**

**Pure TypeScript Architecture Refactoring (Zero JavaScript)**:
  - Fully refactored into a pure TypeScript codebase following official DeepSeek Harness plugin development guidelines.
  - Completely removed all legacy `.mjs` / `.js` files from repository tracking and test runners.
  - Converted the entire test suite into pure TypeScript (`test/apply.test.ts`, `test/patch.test.ts`, `test/provider.test.ts`), executed natively using Node `--experimental-strip-types`.
  - Configured modern `allowImportingTsExtensions` and `rewriteRelativeImportExtensions` with dual `tsconfig.json` (strip-types runtime) and `tsconfig.build.json` (distribution compilation).
  - Cleanly modularized responsibilities: `src/types.ts`, `src/config.ts`, `src/options.ts`, `src/provider.ts`, and `src/index.ts`.
  - Bumped `USER_AGENT` to `dsh-tinyfish-search/0.8.0`.
  - Verified 100% test pass rate across all 20 tests.

## [0.7.0] - 2026-09-11

**Changed**

**Modular TypeScript Architecture Refactoring**:
  - Refactored monolithic codebase into dedicated modules following the official DeepSeek Harness plugin development guide (`docs/cookbook/adding-a-package.md` and `docs/user/develop/basic/index.md`).
  - Separated public types into `src/types.ts`.
  - Extracted Schemastery validation into `src/config.ts`.
  - Extracted multi-tiered credential and environment resolution into `src/options.ts`.
  - Extracted provider implementation, HTTP wire formatting, and result mapping into `src/provider.ts`.
  - Exported unified plugin entry from `src/index.ts` with backward-compatible API.
  - Bumped `USER_AGENT` to `dsh-tinyfish-search/0.7.0`.
  - Recompiled and verified all 20 test suite cases pass.

## [0.6.1] - 2026-09-11

**Compatibility**

- **DeepSeek Harness 0.1.5-rc.2 compliance & manifest modernization**:
  - Declared `manifestVersion: 1` under `package.json.dsh` conforming to `@deepseek-ai/dsh-package-manifest`.
  - Declared explicit host engine compatibility in `package.json.engines`: `"dsh": "^0.1.5-rc.2"`.
  - Bumped peer and dev dependencies (`@deepseek-ai/dsh-web`, `@deepseek-ai/dsh-credentials`, `@deepseek-ai/dsh-launch-environment`, `@deepseek-ai/dsh-settings`, `@deepseek-ai/dsh-llm`) to `0.1.5-rc.2`.
  - Bumped `USER_AGENT` attribution header to `dsh-tinyfish-search/0.6.1`.
  - Verified full test suite against DeepSeek Harness `0.1.5-rc.2`.

## [0.5.0] - 2026-09-10

**Compatibility**

- Verified against deepseek-harness `0.1.5-rc.1` (latest release): no seam changes since `0.1.5-alpha.1` — the web seam (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebSearchSource` / `WebError`), the credentials seam (`credentialRef`), the launch-environment seam (`launchEnvironmentOf`), and the settings section install (`ctx.settings.installSection`) are all source-identical between the two tags, as is the vendored `@deepseek-ai/cordis` `4.0.2`. The rc.1 headline change (scope-aware `tool-web` system-prompt guidance) does not touch any seam this plugin consumes. `devDependencies` bumped to `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-llm` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` / `@deepseek-ai/dsh-settings` at `0.1.5-rc.1`; peer ranges now `^0.1.5-rc.1`; engines now `node >=22` (matching the harness range); `USER_AGENT` bumped to `dsh-tinyfish-search/0.5.0`. The full test suite (20 tests) passes against the new package set.

**Added**

- **Standalone `INSTALL.md` / `INSTALL.zh.md` and `USAGE.md` / `USAGE.zh.md`**, completing the standard documentation suite: install methods, verification, search flow, providers, credential resolution order, worked examples (wire outputs captured from the shipped build), and the error table.
- **Standalone `README.zh.md`**: the README is now an EN/ZH pair (`README.md` / `README.zh.md`) like every other guide.

## [0.4.0] - 2026-09-09

**Changed**
- **DeepSeek Harness 0.1.5-alpha.1 compatibility verified**: updated internal user agent to `dsh-tinyfish-search/0.4.0` and verified against the latest `dsh-web@0.1.5-alpha.1` capability seam.
- **Documentation standard suite added**: added dedicated standalone `CONFIG.md`, `CONFIG.zh.md`, `UPDATE.md`, `UPDATE.zh.md`, `UNINSTALL.md`, and `UNINSTALL.zh.md`.
- **Package manifest updated**: included newly created documentation files into package `files` manifest for npm and tarball distribution.

## [0.3.0] - 2026-09-05

**Changed**

- **Scope note documented for the `tool-web` re-enable row.** The bundle patch deliberately re-enables the HOST-level `tool-web` row (which `@deepseek-ai/dsh-web-app` ships disabled), so `web_search` / `web_fetch` are visible to *every* agent preset on a profile that composes this bundle — including presets that would not otherwise carry web tools (e.g. `minimal`). A preset mounting its own `tool-web` row still shadows the global registration for its agents. The README and the patch header now document this scope and how to scope the tools to one preset instead (override/remove the `tool-web` row in the profile's `cordis.patch.yml` and add `tool-web` to that preset's agent composition). The row behavior itself is unchanged from 0.2.1.
- **New optional config fields `location` and `language`**, forwarded to the TinyFish Search API as `location` / `language` query parameters (geo targeting / search language). Blank or unset values send nothing, so the default wire format is identical to 0.2.1. Both render on the settings card and support settings hot-reload like every other field.
- **Required peer dependencies made honest.** `@deepseek-ai/dsh-credentials` and `@deepseek-ai/dsh-launch-environment` are imported unconditionally at module load, so they are no longer declared `optional` in `peerDependenciesMeta` (an optional peer that fails to resolve crashes the import anyway — the declaration lied). Their peer ranges are now `>=0.1.2-alpha.4`; `@deepseek-ai/dsh-web` relaxes to `>=0.1.2-alpha.2`. Every `dsh` profile already carries all three.

**Fixed**

- **`mapTinyFishResponse` no longer throws on a malformed TinyFish response.** A result item without a string `url`, a non-array `results`, or non-string `title` / `snippet` / `publishedAt` fields are skipped/dropped instead of surfacing as a masked `TypeError` wrapped into an unrelated `WEB_PROVIDER_ERROR` ("unprocessable response body"). One malformed response now degrades to zero sources.

**Added**

- **Integration tests for `apply()`** on the real `@deepseek-ai/cordis` runtime (`test/apply.test.mjs`): provider registration, optional settings-service presence, `installSection` wiring with a committed edit reaching the next search, the credential resolution chain (credentials → launch environment → process env), and the stable `WEB_PROVIDER_CREDENTIAL_MISSING` surface. The patch test now parses `cordis.patch.yml` with js-yaml and asserts the composed rows against the real dsh-base rows under the loader's per-key/wholesale-replace semantics, instead of regex-scraping YAML text.
- **Dead code removed**: the `declare const process` shim (every ambient read already went through `globalThis.process`). `USER_AGENT` bumped to `dsh-tinyfish-search/0.3.0`.

## [0.2.1] - 2026-09-04

**Compatibility**

- Verified against deepseek-harness `0.1.3-alpha.1` (latest release): no seam changes since `0.1.2-rc.1` — the web seam (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebSearchSource` / `WebError`), the credentials seam, the launch-environment seam, and the settings section install (`ctx.settings.installSection`) are all source-identical between the two tags, as are the vendored `@deepseek-ai/cordis` `4.0.2` and the loader / bundle patch mechanism. 0.1.3's headline changes (environment-proxy support, Session persistence rework, file attachments) do not touch any seam this plugin consumes. The published `@deepseek-ai/dsh-*` type packages remain at `0.1.2-rc.1` (the newest release on npm); because the seam sources are unchanged, type-checking against them is equivalent to checking against `0.1.3-alpha.1` sources. `USER_AGENT` bumped to `dsh-tinyfish-search/0.2.1`. The full test suite passes.

## [0.2.0] - 2026-09-03

### Fixed
- **Fix: the `tool-web` re-enable row now clears `disabled` explicitly (`disabled: false`).** The loader's id-patch merge is **per-key**: a config-only row restates `config` but leaves the `disabled: true` shipped by the `@deepseek-ai/dsh-web-app` bundle in place, so 0.1.9's re-enable row still left `web_search` unregistered. Verified with `dsh --profile web --dump-config`: the composed `tool-web` row now carries `disabled: false` and the model-facing `web_search` / `web_fetch` tools mount.

## [0.1.9] - 2026-09-03

### Fixed

- **Fix: the bundle patch now re-enables `tool-web` — without it `web_search` was never registered.** The `@deepseek-ai/dsh-web-app` bundle ships the `tool-web` row **disabled**; dsh-base enables it only in headless/server profiles. The searxng-web bundle re-enables the row in its own patch, but the dsh-tinyfish-search patch did not, so on a clean install into a web profile the model saw no `web_search` tool at all and the TinyFish provider sat idle (devices that appeared to work had a manual `tool-web` override in their profile patch from earlier debugging). The patch now restates the row with `search: true`, `fetch: true`, and the base timeouts, mirroring searxng-web.
- **Settings hot-reload per the docs** — `apply` now registers the config through `ctx.settings.installSection` (namespace `dsh-tinyfish-search`), exactly like `web-search-deepseek`: the Plugins settings card renders the section, and a saved edit (e.g. a new `apiKeyEnv` or `baseURL`) reaches the next search without a restart. Removed the dead no-op settings probe and its misleading comment.

## [0.1.8] - 2026-09-03

**Compatibility**

- Verified against deepseek-harness `0.1.2-rc.1` (latest `master`): no seam changes since `0.1.2-alpha.5` (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`, credentials seam, launch-environment seam); the vendored `@deepseek-ai/cordis` `4.0.2` and the loader/bundle patch mechanism are unchanged. Bumped `devDependencies` to `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-llm` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` at `0.1.2-rc.1` and `USER_AGENT` to `dsh-tinyfish-search/0.1.8`. The full test suite passes against the new package set.

## [0.1.7] - 2026-09-02

**Compatibility**

- Verified against deepseek-harness `0.1.2-alpha.5` (latest `master`): no seam changes since `0.1.2-alpha.4` (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`, credentials seam, launch-environment seam). Bumped `devDependencies` to `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-llm` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` at `0.1.2-alpha.5` and `USER_AGENT` to `dsh-tinyfish-search/0.1.7`. The full test suite passes against the new package set.

## [0.1.6] - 2026-09-02

### Fixed

- **Fix `Search service unavailable` (`WEB_PROVIDER_UNAVAILABLE` / `WEB_PROVIDER_CONFIGURED_UNAVAILABLE`) after harness `0.1.2-alpha.4`.** The provider now resolves the TinyFish API key through the harness credential seam (`ctx.credentials.resolve` + `launchEnvironmentOf(ctx)`) instead of only `process.env`, matching `dsh-web-search-deepseek`. `available()` now mirrors that provider: a resolver being present makes the provider usable, so a missing key surfaces as `WEB_PROVIDER_CREDENTIAL_MISSING` ("set `TINYFISH_API_KEY` / `dsh credentials set` / `apiKey`") instead of the generic unavailable. `Config.apiKeyEnv` is now `role: 'credential-ref'`. Update `dsh-tinyfish-search` to `0.1.6` and ensure the key is set via `TINYFISH_API_KEY` env or `dsh credentials set TINYFISH_API_KEY <key>`. Verified on harness `0.1.2-alpha.4` with live TinyFish Search (mocked fetch in tests, live fetch manually verified).

## [0.1.5] - 2026-09-02

**Compatibility**

- Verified against deepseek-harness `0.1.2-alpha.4` (latest `master`): `ctx.web` seam unchanged since `0.1.2-alpha.3` (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`). Bumped `devDependencies` to `@deepseek-ai/dsh-web 0.1.2-alpha.4` / `@deepseek-ai/dsh-llm 0.1.2-alpha.4`, `USER_AGENT` to `dsh-tinyfish-search/0.1.5`.

**Docs**

- Added explicit **Usage** and **Uninstall** sections (EN+ZH), completing six-section bilingual coverage: Release / Changelog / Install / Uninstall / Usage / Config. Requirements now notes verified harness `0.1.2-alpha.4`.

## [0.1.4] - 2026-09-01

**Changed**

- Adapted to DeepSeek Harness **0.1.2-alpha.3** (master): `devDependencies` now pin `@deepseek-ai/dsh-web` and `@deepseek-ai/dsh-llm` at `0.1.2-alpha.3` and `@deepseek-ai/schemastery` moves to `3.18.2` (the schemastery revision the alpha.3 checkout builds against); `@deepseek-ai/cordis` stays at `4.0.2`. Between `0.1.2-alpha.2` and `0.1.2-alpha.3` the `ctx.web` provider contract (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`) and the seam registry are unchanged, so no provider code changes were required; the full test suite passes against the new package set. The request `user-agent` attribution header now reports `dsh-tinyfish-search/0.1.4`.

## [0.1.3] - 2026-08-31

**Changed**

- Adapted to DeepSeek Harness **0.1.2-alpha.2**: `devDependencies` now pin `@deepseek-ai/dsh-web` and `@deepseek-ai/dsh-llm` at `0.1.2-alpha.2` and `@deepseek-ai/cordis` at `4.0.2`, and the `@deepseek-ai/dsh-web` peer range now starts at `0.1.2-alpha.2`. The `ctx.web` provider contract (`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`) is unchanged in this harness release, so no provider code changes were required; the full test suite passes against the new package set. The request `user-agent` attribution header now reports `dsh-tinyfish-search/0.1.3`.

## [0.1.2] - 2026-08-30

**Fixed**

- The bundle's `cordis.patch.yml` now ships the documented `config` scaffolding on the `dsh-tinyfish-search` row (`apiKey` / `apiKeyEnv` / `baseURL`, all commented out — defaults apply until a later layer overrides the row), matching the README "Configure" example; the patch test guards it.

**Changed**

- The request `user-agent` attribution header now reports the package version (`dsh-tinyfish-search/0.1.2`).

## [0.1.1] - 2026-08-30

**Fixed**

- **The bundle now actually takes over `web_search`**: the `dsh-base` bundle pins `searchProvider: deepseek-official` on the `web` row, so merely registering the `tinyfish` provider left the built-in tool on the DeepSeek backend (failing against a non-DeepSeek key with "DeepSeek API error (HTTP 404)"). Per the harness layer rules, the bundle patch now overrides the `web` row by id (`searchProvider: tinyfish`, `fetchProvider: http` restated) — installing the plugin switches the built-in `web_search` to TinyFish automatically. Later layers (profile / home `cordis.patch.yml` / `--patch`) can still override the row.
- Added a regression test asserting the bundle patch carries the `web` row override.

## [0.1.0] - 2026-08-27

**Added**

Initial release

- Register a TinyFish-backed web search provider (`tinyfish`) on the DeepSeek Harness web capability seam (`ctx.web`), so the built-in `web_search` tool queries the TinyFish Search API (`GET https://api.search.tinyfish.ai`) instead of the DeepSeek Anthropic-compatible endpoint.
- No LLM turn consumed per search — a plain REST GET with the `X-API-Key` header; TinyFish Search is free at any wallet balance.
- Normalizes `results[]` (title / snippet / url / date) into the seam's portable `WebSearchSource` shape, dedupes by URL, and honors `maxResults` early.
- Config through the bundle patch layer: `apiKey` (secret), `apiKeyEnv` (default `TINYFISH_API_KEY`), `baseURL` (default TinyFish canonical endpoint).
- Stable error mapping on the seam's vocabulary: `WEB_PROVIDER_CREDENTIAL_MISSING`, `WEB_PROVIDER_ERROR`, `WEB_ABORTED`.
- Ships as an installable bundle (`dsh.bundle` + `cordis.patch.yml`): `dsh plugin --profile web add dsh-tinyfish-search`.
- Unit tests (node:test, mocked fetch) covering mapping, dedupe, caps, errors, and cancellation.

**Known limitations**

- Only the seam's `query`/`maxResults` surface is exposed; TinyFish extras (`location`, `language`, `domain_type`, `recency_minutes`, etc.) are not forwarded yet.
- Config is read once at plugin load; live-setting edits hot-reload the plugin (Cordis HMR) rather than being polled.

[0.28.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.28.1
[0.27.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.27.0
[0.26.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.26.0
[0.25.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.25.0
[0.24.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.24.0
[0.23.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.23.0
[0.22.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.22.0
[0.21.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.21.0
[0.20.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.20.0
[0.19.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.19.0
[0.18.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.18.1
[0.18.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.18.0
[0.17.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.17.1
[0.17.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.17.0
[0.16.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.16.0
[0.15.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.15.0
[0.14.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.14.0
[0.13.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.13.0
[0.12.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.12.0
[0.11.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.11.1
[0.11.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.11.0
[0.10.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.10.0
[0.9.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.9.0
[0.8.3]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.8.3
[0.8.2]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.8.2
[0.8.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.8.1
[0.8.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.8.0
[0.7.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.7.0
[0.6.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.6.1
[0.5.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.5.0
[0.4.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.4.0
[0.3.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.3.0
[0.2.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.2.1
[0.2.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.2.0
[0.1.9]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.9
[0.1.8]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.8
[0.1.7]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.7
[0.1.6]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.6
[0.1.5]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.5
[0.1.4]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.4
[0.1.3]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.3
[0.1.2]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.2
[0.1.1]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.1
[0.1.0]: https://github.com/maxwell-feng/dsh-tinyfish-search/releases/tag/v0.1.0
