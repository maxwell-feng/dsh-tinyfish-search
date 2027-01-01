# 更新日志

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/CHANGELOG.md) | 中文

本项目的所有重要版本演进记录均归档于此。格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/)，并严格遵循 [语义化版本规范](https://semver.org/lang/zh-CN/)。

## [0.28.1] - 2027-01-01

适配 DeepSeek Harness 0.4.1-alpha.2。仅更新依赖与文档，API、配置和搜索行为不变。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖升至 `0.4.1-alpha.2`。
- `@deepseek-ai/cordis` 升至 `4.3.1-alpha.3`，`@deepseek-ai/schemastery` 升至 `3.21.1-alpha.3`。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.28.1`，测试断言同步更新。
- `engines.dsh` 与 DSH peer 依赖范围放宽为 `>=0.1.7-alpha.2 <0.5.0`。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

### 文档

- 当前版本与 DSH 基线引用更新为 `0.28.1` / `0.4.1-alpha.2`。
- 精简中英文指南，修正文字与语序问题。

### 验证

- 在 DSH 0.4.1-alpha.2 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）均通过。
- `node scripts/check-docs-language.ts` 通过。

## [0.27.0] - 2026-12-19

适配 DeepSeek Harness 0.3.0-rc.4。仅更新依赖与文档，API、配置和搜索行为不变。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖升至 `0.3.0-rc.4`。
- `@deepseek-ai/cordis` 升至 `4.2.1`，`@deepseek-ai/schemastery` 升至 `3.20.1`。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.27.0`，测试断言同步更新。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

### 文档

- 当前版本与 DSH 基线引用更新为 `0.27.0` / `0.3.0-rc.4`。
- 精简中英文指南，修正文字与语序问题。

### 验证

- 在 DSH 0.3.0-rc.4 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）均通过。
- `node scripts/check-docs-language.ts` 通过。

## [0.26.0] - 2026-12-15

适配 DeepSeek Harness 0.3.0-rc.2。仅更新依赖与文档，API、配置和搜索行为不变。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖升至 `0.3.0-rc.2`。
- `@deepseek-ai/cordis` 升至 `4.2.0`，`@deepseek-ai/schemastery` 升至 `3.20.0`。
- `engines.dsh` 与 DSH peer 依赖范围放宽为 `>=0.1.7-alpha.2 <0.4.0`。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.26.0`，测试断言同步更新。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

### 文档

- 当前版本与 DSH 基线引用更新为 `0.26.0` / `0.3.0-rc.2`。
- 精简中英文指南，修正日期回退说明。

### 验证

- 在 DSH 0.3.0-rc.2 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）均通过。
- `node scripts/check-docs-language.ts` 通过。

## [0.25.0] - 2026-12-07

**对齐 DeepSeek Harness 0.2.3-alpha.4**：依赖与文档更新，API、配置与搜索行为不变。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.3-alpha.3` 升至 `0.2.3-alpha.4`。
- `@deepseek-ai/cordis` 升至 `4.2.0-alpha.3`，`@deepseek-ai/schemastery` 升至 `3.20.0-alpha.3`。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.25.0`，测试断言同步更新。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，`engines.node` 保持 `^24.22.3 || >=26.13.1`。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

### 文档

- 当前版本与 DSH 基线引用统一更新为 `0.25.0` / `0.2.3-alpha.4`。
- 中英文指南改用平实、简洁的写法。
- 修正卸载指南中的提供方回退列表顺序。

### 验证

- 在 DeepSeek Harness 0.2.3-alpha.4 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）均通过。
- `node scripts/check-docs-language.ts` 无问题。
- 未启动真实 profile，也未发起真实 TinyFish 请求。

## [0.24.0] - 2026-12-01

**对齐 DeepSeek Harness 0.2.3-alpha.3** —— 依赖与文档更新。API、配置与搜索行为不变。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.3-alpha.2` 升至 `0.2.3-alpha.3`。
- `@deepseek-ai/cordis` 升至 `4.2.0-alpha.2`，`@deepseek-ai/schemastery` 升至 `3.20.0-alpha.2`。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.24.0`；测试断言同步更新。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，`engines.node` 保持 `^24.22.3 || >=26.13.1`。
- 重新生成锁文件，并按新包集合刷新工作区供应链豁免。

### 文档

- 中英文指南全部改为简洁、平实的写法。
- 当前版本与 DSH 基线引用统一更新为 `0.24.0` / `0.2.3-alpha.3`（2026-11-28 发布）。
- 修正编号列表缩进、列表符号、表格对齐与中文语序。

### 验证

- 在 DeepSeek Harness 0.2.3-alpha.3 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）均通过。
- `node scripts/check-docs-language.ts` 无问题。
- 未启动真实 profile，也未发起真实 TinyFish 请求。

## [0.23.0] - 2026-11-24

**对齐 DeepSeek Harness 0.2.3-alpha.2** —— 依赖、Node.js 门槛与文档更新。API 与配置不变，畸形响应处理更稳健。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.2-rc.5` 移至 `0.2.3-alpha.2`。
- `@deepseek-ai/cordis` 升至 `4.2.0-alpha.1`，`@deepseek-ai/schemastery` 升至 `3.20.0-alpha.1`；peer 与依赖区间覆盖 0.2.3 线及更早 0.2.x 宿主。
- `engines.node` 提高为 `^24.22.3 || >=26.13.1`，与 DSH 0.2.3 一致；CI 与发布任务将 Node.js 固定为 24.22.3。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.23.0`；测试断言同步更新。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`；重新生成锁文件，并按 `0.2.3-alpha.2` 包集合刷新工作区供应链豁免。

### 修复

- `mapTinyFishResponse` 对 null 响应或 `results` 中的 null 条目返回零来源，而不是抛出异常；畸形响应测试覆盖两种情形。

### 文档

- 全部当前版本与 DSH 基线引用更新为 `0.23.0` / `0.2.3-alpha.2`。
- 插件管理器标题改为句首大写；两语言说明均写明 API key 要求。
- 修正中文语序，并统一 `bundle layer`、凭据顺序与“以第一个非空值为准”的表述。
- 将过时的“设置 → 网页搜索 / `available: true`”验证改为 0.2.3 UI 路径与提供方名称；写明补丁三行结构。
- 移除中文更新日志的额外分隔线，两侧章节结构一致。

### 验证

- 在 DeepSeek Harness 0.2.3-alpha.2 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）全部通过。
- `node scripts/check-docs-language.ts` 零发现通过。
- 未做真实 profile 启动，也未发起真实 TinyFish 请求。

## [0.22.0] - 2026-11-20

**对齐 DeepSeek Harness 0.2.2-rc.5** —— 依赖与文档更新，不改 API、配置或行为。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.2-rc.3` 移至 `0.2.2-rc.5`；重新生成锁文件并刷新工作区供应链豁免。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.22.0`，同步更新测试断言。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，0.21.0 在 `0.2.x` 上仍被准入，本次升级可选。

### 文档

- 全部 DSH 基线引用更新为 `0.2.2-rc.5`（2026-11-18 发布），并补上缺失的 `[0.22.0]` 更新日志链接。
- 修正未带必需 `--profile` 的 `allow-version` 示例，并校正多处中文表述。
- 补充说明 `0.2.2-rc.5` 的搜索提供方变更：基础组合不再固定 `searchProvider`，改由 `dsh-web` 按模型路由选择。bundle 补丁仍固定 `searchProvider: tinyfish`，因此搜索行为不变。
- 更正卸载后的回退说明（区分 `0.2.2-rc.5` 前后），并说明依赖宿主级 `tool-web` 行的预设会失去 `web_search`；同时修正补丁说明与两篇发布说明。

### 验证

- 在 DeepSeek Harness 0.2.2-rc.5 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）全部通过。
- 未做真实 profile 启动，也未发起真实 TinyFish 请求。

## [0.21.0] - 2026-11-13

**对齐 DeepSeek Harness 0.2.2-rc.3** —— 仅更新依赖，不改 API、配置或行为。DSH 0.2.2-rc.3 没有影响插件的破坏性变更。

### 变更

- 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.2-rc.2` 移至 `0.2.2-rc.3`；重新生成锁文件并刷新工作区供应链豁免。
- `USER_AGENT` 更新为 `dsh-tinyfish-search/0.21.0`，同步更新测试断言。
- `engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，0.20.0 在 `0.2.x` 上仍被准入，本次升级可选。

### 文档

- 全部指南改为简洁、平实的写法，DSH 版本引用统一更新为 `0.2.2-rc.3`，并修复中英文档中的文字和排序缺陷。

### 验证

- 在 DeepSeek Harness 0.2.2-rc.3 上，`pnpm typecheck`、`pnpm build` 与 `pnpm test`（24 项测试）全部通过。
- 未做真实 profile 启动，也未发起真实 TinyFish 请求。

## [0.20.0] - 2026-11-12

### 对齐 DeepSeek Harness 0.2.2-rc.2 —— 提供方选择器元数据

**变更**

- **harness 对齐。** 全部 `@deepseek-ai/dsh-*` 开发依赖由 `0.2.2-rc.1` 移至 `0.2.2-rc.2`，锁文件按 0.2.2-rc.2 重新生成。`@deepseek-ai/cordis` 保持 `~4.1.0`，`@deepseek-ai/schemastery` 保持 `~3.19.0`。
- **双线验证。** 构建基线为 `0.2.2-rc.2`（2026-11-11 发布于 npm 的 `next` 标签），并另在 `0.2.2-rc.1`（npm `latest` 标签）上验证通过。两条线均报告类型检查干净、构建干净、全部 **24** 个单元测试通过。
- **提供方选择器元数据。** `TinyFishSearchProvider` 现声明 `dsh-web` 在 0.2.2-rc.2 新增的可选 `title`（`TinyFish Search`）与 `description` 成员，Web 搜索提供方菜单因此可显示友好名称与简短说明，而不再只是裸的 `tinyfish` id。
- **peer 区间不变。** `@deepseek-ai/cordis` peer 保持 `^4.0.4 || ^4.0.6-alpha.1`；`engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，因此本版**不是强制升级**。
- **供应链闸门。** 工作区文件将 0.2.2-rc.2 包集合排除在 pnpm 的最低发布年龄闸门之外；清单仍是单一、由锁文件派生的块。
- **User-Agent 标识。** `USER_AGENT` 更新为 `dsh-tinyfish-search/0.20.0`。

**文档**

- 中英双语文档的验证基线现为 `0.2.2-rc.2` / 插件 `0.20.0`，并记录 `0.2.2-rc.1` 为第二验证线。
- 接管说明与回退说明均正确写出基础搜索默认值：`deepseek-search-api`（0.2.2-rc.2 起；更早为 `deepseek-official`），因此移除 bundle 层后 `web_search` 会回退到 DeepSeek Search API。

**验证**

- `npx tsc -p tsconfig.json --noEmit` 干净，`npm run build` 干净，全部 **24** 个单元测试在 DeepSeek Harness 0.2.2-rc.2 上通过，并在 0.2.2-rc.1 上再次通过。
- `node scripts/check-docs-language.ts` 在全部文档对上零发现通过。
- 未验证：真实 0.2.2-rc.2 profile 的启动并端到端触发就绪闸门，以及真实的 TinyFish API 请求（测试套件对 `fetch` 打了桩）。

## [0.19.0] - 2026-11-05

### 适配 DeepSeek Harness 0.2.2-rc.1：删除陈旧的 cosmokit override

**变更**

- **宿主对齐。** `@deepseek-ai/dsh-*` 的全部开发依赖由 `0.2.2-alpha.2` 升至 `0.2.2-rc.1`，锁文件按 0.2.2-rc.1 重新生成；`@deepseek-ai/cordis` 由 `~4.0.6-alpha.1` 升至 `~4.1.0`，`@deepseek-ai/schemastery` 依赖由 `~3.18.6-alpha.1` 升至 `~3.19.0`。
- **双线验证。** 构建基线为 `0.2.2-rc.1`（2026-11-04 发布于 npm 的 `next` 标签），并另在 `0.2.1-rc.5`（npm `latest` 标签、桌面版运行时）上验证通过。两条线均报告 typecheck 零错误、build 干净、**24** 项单元测试全部通过。
- **peer 区间不变。** `@deepseek-ai/cordis` peer 保持 `^4.0.4 || ^4.0.6-alpha.1`：`^4.0.4` 本就覆盖 `4.1.0`，该声明并未排除新线，因此无需放宽。`engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，因此本版**不是**强制升级。
- **供应链闸门。** 工作区文件现对 0.2.2-rc.1 的各包豁免 pnpm 的最小发布年龄闸门——否则 DSH 持续发布的预发行版会被拦下。该名单保持单一且由锁文件推导的区块。
- **更新请求头标识。** 将 `USER_AGENT` 常量更新为 `dsh-tinyfish-search/0.19.0`。
- **源码改动。** 仅有 `USER_AGENT` 版本字符串，以及 `test/apply.test.ts` 中对应的断言。`src/`、`scripts/`、`locale/`、`.github/`、`cordis.patch.yml` 与 `tsconfig*.json` 其余部分均未改动。

**修复**

- **一条陈旧的 `@deepseek-ai/cosmokit` override 与 cordis 的声明相冲突。** `pnpm-workspace.yaml` 自 2026-08-30 首版起就带着 `overrides: '@deepseek-ai/cosmokit': 1.8.7-alpha.1`。cordis `4.1.0` 声明要求 `@deepseek-ai/cosmokit: ~1.9.0`，因此这条 override 把依赖树强行钉在声明所排除的版本上——依赖声明与实际解析不一致。0.19.0 删除了该 override，锁文件现按 cordis 的声明解析 cosmokit `1.9.0`。cosmokit `1.8.7-alpha.1` 与 `1.9.0` 除各自的 `package.json` 外字节完全相同，这正是历史上从未引发运行时故障的原因；该不一致是潜在缺陷，不能视为无害差异，本次升级予以修正。

**文档**

- 全部双语文档的验证基线更新为 `0.2.2-rc.1` / 插件 `0.19.0`，并记录 `0.2.1-rc.5` 作为第二条验证线。
- 在真正会产生影响之处写明 Node 门槛：`0.2.2-rc.1` 把 harness 自身的最低 Node.js 提升到 **24.9**，因此在该宿主上实际要求 Node 24.9+，尽管本插件的 `engines.node` 仍为 `^22.19.0 || >=24.0.0`。插件声明的区间未作改动。
- `WebSearchProvider.ready()` 及其激活契约在 `0.2.2-alpha.2` 与 `0.2.2-rc.1` 之间未变，就绪闸门继续有效，文档中不存在与之相反的描述。

**验证**

- `npx tsc -p tsconfig.json --noEmit` 零错误、`npm run build` 构建干净，**24** 项单元测试在 DeepSeek Harness 0.2.2-rc.1 上全部通过，并在 0.2.1-rc.5 上复测通过。
- `node scripts/check-docs-language.ts` 在全部文档对上通过，零发现。
- 未验证项：在真实 `0.2.2-rc.1` profile 中的实际启动并端到端触发就绪闸门；以及真实的 TinyFish API 请求（测试套件对 `fetch` 做了桩替换）。

## [0.18.1] - 2026-10-30

### 文档更正 —— 「最新发行版」这一表述已不成立

**修复**

- **Requirements 一栏写明了过时的发行版。** 该处把 `0.2.2-alpha.2` 描述为 harness 的「最新发行版」，而 `0.2.1-rc.5` 于 2026-10-30 发布后这句话即告失效。二者并非同一条线上的相邻版本：`0.2.2-alpha.2` 属于 `alpha` 线，`0.2.1-rc.5` 则是从更早的 `0.2.1` 线切出的维护版。该栏现已改为指明哪条线携带 `WebSearchProvider.ready()`——即 `0.2.2-alpha.2`，并说明 `0.2.1-rc.*` 线早于该契约，因此停留在该线上的 profile 运行本插件时不启用就绪闸门。中英两侧同时更正。

**未改动**

- **代码、依赖与锁文件均无改动。** `package.json` 依赖、`src/`、`test/` 与全部行为契约与 0.18.0 完全一致；仅两处 README 的 Requirements 条目不同。

**验证**

- `node scripts/check-docs-language.ts` 通过，全部双语对零发现。
- `npx tsc -p tsconfig.json --noEmit` 零错误；`npm run build` 构建干净；**24** 项单元测试全部通过。

## [0.18.0] - 2026-10-28

### 适配 DeepSeek Harness 0.2.2-alpha.2：提供方如今可以上报就绪状态

**新增**

- **`WebSearchProvider.ready()`。** DeepSeek Harness 0.2.2-alpha.2 为两套 web 提供方契约各新增了一个可选的 `ready(llmProvider): Promise<boolean>`；`dsh-tool-web` 把它当作激活条件，在声明或派发 `web_search` 之前读取它。`tinyfish` 提供方现已实现该成员：只在本地检查配置，绝不发起网络请求。存在 `apiKey` 字面量，或 `resolveApiKey` 能解出非空值，即为就绪；其余情况（包括凭据存储读取失败）均为未就绪。TinyFish 对所有模型路由使用同一密钥，因此路由标识从不会改变答案，该参数仅为满足契约而接收。用户可见的行为变化：没有可用凭据时，模型侧不再出现 `web_search` 工具，而不是先出现该工具、再让每次调用都以 `WEB_PROVIDER_CREDENTIAL_MISSING` 失败。
- **两项单元测试**覆盖就绪判定：其一断言字面密钥、解析函数、空解析与解析抛错四种情形，且桩替换的 `fetch` 一旦被调用就会让测试失败；其二断言挂载后的插件所注册的提供方仅凭配置即可回答 `ready()`，分别覆盖有、无凭据缝两种情况。

**变更**

- **宿主对齐。** `@deepseek-ai/dsh-*` 的全部开发依赖由 `0.2.1-rc.2` 升至 `0.2.2-alpha.2`，锁文件按 `0.2.2-alpha.2` 重新生成；`@deepseek-ai/cordis` 升至 `~4.0.6-alpha.1`，`@deepseek-ai/schemastery` 依赖升至 `~3.18.6-alpha.1`。
- **peer 区间放宽。** `@deepseek-ai/cordis` peer 改为 `^4.0.4 || ^4.0.6-alpha.1`，因此仍带着 cordis 4.0.4 或 4.0.5 的宿主与带 `4.0.6-alpha.1` 的宿主一样可以准入本插件。`engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，因此本版**不是**强制升级。
- **供应链闸门。** 工作区文件现对 `0.2.2-alpha.2` 的各包豁免 pnpm 的最小发布年龄闸门——否则 DSH 持续发布的预发行版会被拦下。该名单保持单一且由锁文件推导的区块。
- **更新请求头标识。** 将 `USER_AGENT` 常量更新为 `dsh-tinyfish-search/0.18.0`。
- **源码改动。** 仅有 `ready()` 与 `USER_AGENT` 版本字符串。`available()`、`search()`、响应映射、错误映射与全部配置字段均未改动。

**明确不做**

- **不新增 `summary` 与 `content` 透传。** 缝上新出现了一个可选的 `WebSearchSource.summary`，而 `WebSearchResult.content` 本就存在，但两者之所以可选，正是因为并非每个提供方都会返回它们，上游契约更写明适配器不得凭空发明。TinyFish Search API 返回 `position`、`site_name`、`title`、`url`、`snippet`、`date`，其他 `domain_type` 下还有少量类型专属字段，但没有长摘要，也没有生成式答案；`src/types.ts` 中同样没有对应字段。因此本版不做任何映射，也不让缝说谎。

**文档**

- 全部双语文档的验证基线更新为 `0.2.2-alpha.2` / 插件 `0.18.0`。
- README、CONFIG、INSTALL、UPDATE、USAGE、UNINSTALL、CHANGELOG 与 `docs/RELEASE.md` 均按两种语言同步更新，两侧描述同一套就绪行为与同一套升级步骤。

**验证**

- `npx tsc -p tsconfig.json --noEmit` 零错误、`npm run build` 构建干净，**24** 项单元测试在 DeepSeek Harness 0.2.2-alpha.2 上全部通过。
- `node scripts/check-docs-language.ts` 在全部文档对上通过，零发现。
- 未验证项：在真实 `0.2.2-alpha.2` profile 中的实际启动并端到端触发就绪闸门；以及真实的 TinyFish API 请求（测试套件对 `fetch` 做了桩替换）。

## [0.17.1] - 2026-10-18

### 文档渲染修复 —— 不改运行时逻辑、不改配置项、不改工具接口

**修复**

- **更新日志的版本标题被渲染成了字面方括号。** `CHANGELOG.md` 与 `CHANGELOG.zh.md` 的链接引用块只写到 `[0.14.0]`，导致 `[0.17.0]`、`[0.16.0]`、`[0.15.0]` 三个标题没有可解析的定义，GitHub 把它们渲染为原始文本 `[0.17.0]` 而不是链接，读起来就是文字错乱。现补齐这三条定义，两个文件中的每个标题都能正确解析。
- **语言切换链接在 npm 上无法跳转。** npm registry 为本包判定 `readmeFilename: README.zh.md`——它把 `README*` 候选文件排序后取最后一个——因此 npm 页面展示的是中文文档。其中的 `[英文](../README.md)` 是相对路径，npm 在 `www.npmjs.com` 上无法解析，点击无效。现两种语言的切换链接一律改用绝对地址 `https://github.com/.../blob/main/...`，在 GitHub、npm 及其他任何渲染器中均可跳转。
- **双语文档闸门同时接受两种写法。** `scripts/check-docs-language.ts` 原先要求切换链接必须是不带路径的相对文件名。现在相对文件名与绝对仓库 URL 都接受，但仍校验目标必须指向对应文件，因此闸门的保证不变，也不再强制使用那种在 npm 上失效的写法。

**验证**

- `pnpm run typecheck` 零错误，**22** 项单元测试全部通过。
- `node scripts/check-docs-language.ts` 在全部文档对上通过，零发现。
- 仓库内每个相对链接均可解析（检查 106 个，失效 0 个）；每个语言切换链接均实测返回 HTTP 200。

## [0.17.0] - 2026-10-18

### 适配 DeepSeek Harness 0.2.1-rc.2：完成验证，且非强制升级

**变更**

- **宿主对齐**：`@deepseek-ai/dsh-*` 的全部开发依赖由 `0.2.1-alpha.4` 升至 `0.2.1-rc.2`，锁文件按 `0.2.1-rc.2` 重新生成；`@deepseek-ai/cordis` 升至 `^4.0.5`、`@deepseek-ai/schemastery` 升至 `^3.18.5`。
- **供应链闸门**：工作区文件现对 `0.2.1-rc.2` 的各包豁免 pnpm 的最小发布年龄闸门 —— 否则 DSH 持续发布的预发行版会被拦下。该名单保持单一且由锁文件推导的区块。
- **更新请求头标识**：将 `USER_AGENT` 标识更新为 `dsh-tinyfish-search/0.17.0`。
- **区间不变**：`engines.dsh` 与 `@deepseek-ai/dsh-*` peer 仍为 `>=0.1.7-alpha.2 <0.3.0`，因此本版**不是**强制升级：`dsh-tinyfish-search@0.16.0` 在 DeepSeek Harness 0.2.1-rc.2 上同样被准入。
- **源码改动**：除 `USER_AGENT` 版本字符串外无改动。`ctx.web` 搜索提供方契约（`registerSearchProvider`、`WebSearchProvider`、`WebSearchRequest`、`WebSearchResult`、`WebError`）在 0.2.1-alpha.4 与 0.2.1-rc.2 之间声明完全一致，因此提供方逻辑未变、配置字段也未迁移。

**文档**

- 全部双语文档的验证基线更新为 `0.2.1-rc.2` / 插件 `0.17.0`。
- 重写「宿主兼容性闸门」一节：自 DSH `0.2.1-alpha.4` 起，包自有的 `engines.dsh` 区间单独决定准入，peer 在该项校验中被忽略（此前版本只读 peer）；两种规则都按 `includePrerelease` 语义匹配，拒绝记录的字段为 `requirements`。
- 补齐中文版 README 缺失的 0.17.0 升级段落，使中英升级历史逐条对应。

**验证**

- `pnpm run typecheck` 零错误、`pnpm run build` 构建干净，**22** 项单元测试在 DeepSeek Harness 0.2.1-rc.2 上全部通过。
- `node scripts/check-docs-language.ts` 检查全部通过，零发现。
- 未验证项：在真实 `0.2.1-rc.2` profile 中的实际启动；以及真实的 TinyFish API 请求（测试套件对 `fetch` 做了桩替换）。

## [0.16.0] - 2026-10-16

### 适配 DeepSeek Harness 0.2.1-alpha.4：完成验证，且非强制升级

**变更**

- **宿主对齐**：`@deepseek-ai/dsh-*` 的全部开发依赖由 `0.2.1-alpha.2` 升至 `0.2.1-alpha.4`，锁文件按 `0.2.1-alpha.4` 重新生成；`@deepseek-ai/cordis` 保持 `^4.0.4`、`@deepseek-ai/schemastery` 保持 `^3.18.4`。
- **供应链闸门**：工作区文件现对 `0.2.1-alpha.4` 的各包豁免 pnpm 的最小发布年龄闸门 —— 否则 DSH 持续发布的预发行版会被拦下。此前的豁免名单还含有一个重复的 `minimumReleaseAgeExclude` 键，其过期的 `0.2.0-rc.2` 条目会让 pnpm 拒绝重新生成的锁文件；该名单现为单一且由锁文件推导的区块。
- **更新请求头标识**：将 `USER_AGENT` 标识更新为 `dsh-tinyfish-search/0.16.0`。
- **peer 区间不变**：仍为 `>=0.1.7-alpha.2 <0.3.0`，因此本版**不是**强制升级：`dsh-tinyfish-search@0.15.0` 在 DeepSeek Harness 0.2.1-alpha.4 上同样被准入。
- **源码改动**：除 `USER_AGENT` 版本字符串外无改动。`ctx.web` 搜索提供方契约（`registerSearchProvider`、`WebSearchProvider`、`WebSearchRequest`、`WebSearchResult`、`WebError`）在 0.2.1-alpha.2 与 0.2.1-alpha.4 之间源码完全一致，因此提供方逻辑未变、配置字段也未迁移。

**验证**

- `pnpm run typecheck` 零错误、`pnpm run build` 构建干净，**22** 项单元测试在 DeepSeek Harness 0.2.1-alpha.4 上全部通过。
- `node scripts/check-docs-language.ts` 检查全部通过，零发现。
- 未验证项：在真实 `0.2.1-alpha.4` profile 中的实际启动；以及真实的 TinyFish API 请求（测试套件对 `fetch` 做了桩替换）。

## [0.15.0] - 2026-10-11

### 适配 DeepSeek Harness 0.2.1-alpha.2 与插件展示元数据规范

**新增**

- **展示元数据与专属图标**：内置原生 `icon.svg` 矢量图标与中英双语展示清单（`locale/en.json`、`locale/zh.json`），完全符合 DeepSeek Harness 0.2.1-alpha.2 插件管理器规范。在 `package.json` 中声明顶层 `icon` 字段（指向 `./icon.svg`），并规范导出 `./locale/*.json` 与 `./icon` 资源。
- **自包含构建脚本**：将 `package.json` 中的 `prepare` 脚本优化为 `tsc -p tsconfig.build.json`，确保从 Git 仓库安装时无需宿主预装全局 `pnpm` 即可自包含编译 `lib/` 产物。

**变更**

- **开发依赖对齐**：将 `@deepseek-ai/*` 开发依赖升级至 DeepSeek Harness 0.2.1-alpha.2，并已完成全量验证。
- **兼容性区间保持稳定**：peer 依赖区间继续保持 `>=0.1.7-alpha.2 <0.3.0`，全面支持 `0.1.7`、`0.2.0` 以及 `0.2.1-alpha.2` 等版本。
- **清理废弃导出项**：从 `package.json` 的 `exports` 声明中移除已被规范废弃的 `./package.json` 自导出项。
- **更新请求头标识**：将 `USER_AGENT` 标识更新为 `dsh-tinyfish-search/0.15.0`。
- **规范化命令行选项**：更新各文档中的 CLI 命令，统一将 `--profile <name>` 参数置于 `add`、`remove`、`update` 等子命令之前。

**验证**

- `pnpm run typecheck` 零错误、`pnpm run build` 构建干净，22 项单元测试在 DeepSeek Harness 0.2.1-alpha.2 上全部通过。
- `node scripts/check-docs-language.ts` 检查全部通过，零语言混淆或链接跳转错误。

## [0.14.0] - 2026-09-29

### 适配 DeepSeek Harness 0.2.0-rc.2：完成验证，且非强制升级

不改运行时逻辑、不改配置、不改工具接口：行为与 0.13.0 完全一致。

**变更**

- **宿主对齐**：开发依赖升级到 DeepSeek Harness 0.2.0-rc.2，并已针对该版本完成验证。
- **peer 区间保持 `>=0.1.7-alpha.2 <0.3.0`**：由于 `0.13.0` 已声明这一放宽后的区间，**`0.13.0` 在 `0.2.0-rc.2` 上同样被准入**——0.14.0 是针对新运行时**重新验证**的版本，而非为解救不兼容版本而发。在 `0.2.0-rc.2` 上仍被拒绝的是窄区间的 `0.12.0`，其 `^0.1.7-alpha.2` peer 不含 `0.2.x`。`engines.dsh` 使用同一区间，`engines.node` 未改动。
- **逐缝核对**：web 搜索提供方接缝、凭据解析、由 Host 以 `entry.fiber.runtime.Config` 读取的易变 `Config` schema，以及 `launchEnvironmentOf`，在 `0.2.0-rc.1` 与 `0.2.0-rc.2` 之间源码完全一致。`0.2.0-rc.2` 的增量均为新增——Cordis Inspect 诊断、`TypertGateway.hasLiveClient()`，以及定时提问——未触及本插件使用的任何接口。
- **源码改动**：插件源码只有一处变动，即 `USER_AGENT` 版本常量。
- **供应链闸门**：`pnpm-workspace.yaml` 改为对 `0.2.0-rc.2` 的确切包集合显式豁免 pnpm 的最小发布年龄闸门，否则 DSH 持续发布的预发行版会被拦下。
- **文档**：安装、更新、配置、使用、卸载五份指南的中英双语版本均已更新为 0.14.0 的版本横幅与命令。
- **双语校对**：修正 5 处仅存在于中文版的缺陷，使中英重新对应——两处 README 升级说明（0.8.1 与 0.6.1）与英文版出现漂移；`CONFIG.zh.md` 的示例配置中 `location`/`language` 取值与多出的 `apiKey` 行与英文示例不一致；以及 `UPDATE.zh.md` 的两处：0.10.0 小节标题丢失了 `/ 0.8.x` 区间，升级后验证步骤丢失了 `web_search` 相关表述。全部 8 组文档对已重新核对小节顺序、编号、列表顺序与表格对齐，未再发现排序缺陷。

**验证**

- `pnpm run typecheck` 零错误、`pnpm run build` 干净，22 项单元测试在 DeepSeek Harness 0.2.0-rc.2 上全部通过。
- 以宿主自己发布的 `evaluatePluginCompatibility`（`@deepseek-ai/dsh-app-boot@0.2.0-rc.2`）实测：运行时版本为 `0.2.0-rc.2`，`0.14.0` 在 `0.2.0-rc.2`、`0.2.0-rc.1`、`0.2.0`、`0.1.7-rc.2`、`0.1.7-alpha.2` 上均准入，而 `0.12.0` 在 `0.2.0-rc.2` 上被拒绝；`0.1.6-alpha.2` 宿主同样被拒绝，与各指南所述一致。
- `0.13.0` 以其未改动的 peer 区间在 `0.2.0-rc.2` 上被准入，印证本版并非强制升级。

## [0.13.0] - 2026-09-28

### 适配 DeepSeek Harness 0.2.0-rc.1：通过 peer 兼容性闸门

不改运行时逻辑、不改配置、不改工具接口：行为与 0.12.0 完全一致。

**变更**

- **宿主对齐**：开发依赖升级到 DeepSeek Harness 0.2.0-rc.1，并已针对该版本完成验证。
- **peer 区间放宽为 >=0.1.7-alpha.2 <0.3.0**：DeepSeek Harness 0.2.0-rc.1 会拒绝 `@deepseek-ai/dsh*` peer 区间与运行时版本不匹配的插件行，且预发行版参与区间匹配。原先的 `^0.1.7-alpha.2` 区间不含 `0.2.x`，因此 **0.12.0 在 0.2.0-rc.1 上会被拒绝**；放宽后的区间接纳 `0.2.x` 线（含 `0.2.0-rc.1`），并保持 `0.1.7-alpha.2` 至 `0.1.7-rc.2` 的整条 `0.1.7` 预发行线继续准入。`engines.dsh` 使用同一区间，`engines.node` 未改动。
- **逐缝核对**：web 搜索提供方接缝、凭据解析、由 Host 以 `entry.fiber.runtime.Config` 读取的易变 `Config` schema，以及 `launchEnvironmentOf`，在 `0.1.7-rc.2` 与 `0.2.0-rc.1` 之间源码完全一致。
- **源码改动**：插件源码只有一处变动，即 `USER_AGENT` 版本常量。
- **供应链闸门**：`pnpm-workspace.yaml` 改为对 `0.2.0-rc.1` 的确切包集合显式豁免 pnpm 的最小发布年龄闸门，否则 DSH 持续发布的预发行版会被拦下。
- **文档**：安装、更新、配置、使用、卸载五份指南的中英双语版本均已更新为 0.13.0 的版本横幅与命令，其中的兼容性闸门章节也写明了 `0.2.0-rc.1` 会拒绝 `0.12.0`。

**验证**

- `pnpm run typecheck` 零错误、`pnpm run build` 干净，22 项单元测试在 DeepSeek Harness 0.2.0-rc.1 上全部通过。
- 冻结锁文件安装通过 pnpm 的供应链策略校验。
- 以宿主自己发布的 `evaluatePluginCompatibility`（`@deepseek-ai/dsh-app-boot@0.2.0-rc.1`）实测：运行时版本为 `0.2.0-rc.1`，`0.13.0` 在 `0.2.0-rc.1`、`0.2.0`、`0.1.7-rc.2`、`0.1.7-alpha.2` 上均准入，而 `0.12.0` 在 `0.2.0-rc.1` 上被拒绝；`0.1.6-alpha.2` 宿主同样被拒绝，与各指南所述一致。
- 实际打包的 0.13.0 压缩包含构建产物 `lib/`、`cordis.patch.yml` 与 `LICENSE`。

## [0.12.0] - 2026-09-24

### 适配 DeepSeek Harness 0.1.7-rc.2

不改运行时逻辑、不改配置、不改工具接口：行为与 0.11.1 完全一致。

**变更**

- **宿主对齐**：开发依赖升级到 DeepSeek Harness 0.1.7-rc.2，并已针对该版本完成验证。
- **peer 区间不变**：仍为 ^0.1.7-alpha.2，即引入易变配置的那条发布线，因此插件在 0.1.7-alpha.2 至 0.1.7-rc.2 的每一个预发行版上仍可安装。宿主引擎区间与 Node 引擎区间均未改动。
- **接缝核对**：本插件使用的全部接口在 rc.1 与 rc.2 源码中完全一致——web 搜索提供方接缝、凭据解析、Host 读取的易变配置 schema，以及启动环境查询。
- **源码改动**：插件源码只有一处变动，即 `USER_AGENT` 版本常量。
- **供应链闸门**：工作区文件现对 rc.2 的各包豁免 pnpm 的最小发布年龄闸门，否则 DSH 持续发布的预发行版会被拦下。
- **文档**：安装、更新、配置、使用、卸载五份指南的中英双语版本均已更新为 0.12.0 的版本横幅与命令。

**修复**

- **行尾**：仓库原先没有 `.gitattributes`，Windows 检出会把部分文档写回 CRLF，另一部分仍是 LF。现全部固定为 LF，与姊妹仓库 dsh-kingdee 一致。
- **旧版更新日志**：中文侧有八个版本重复了分类标签，一个版本正文只剩一行，一条安全条目丢失了 CVE 编号；英文侧有一个版本写错了 user-agent 取值。均已修正。

**验证**

- 类型检查与构建均干净，22 项单元测试在 DeepSeek Harness 0.1.7-rc.2 上全部通过。
- 冻结锁文件安装通过 pnpm 的供应链策略校验。
- 声明的 peer 依赖经宿主自带的兼容性校验在 rc.2、rc.1、alpha.2 上均准入，无需豁免；0.1.6 宿主会被拒绝，与安装、更新文档一致。

## [0.11.1] - 2026-09-23

### 文档与仓库工程化修补版本

不改运行时逻辑、不改配置项、不改工具接口。

**变更**

- **仓库现只保留 TypeScript 源码**：双语文档闸门由 `scripts/check-docs-language.mjs` 迁至 `scripts/check-docs-language.ts`。Node ≥22.19 会剥离类型，因此该闸门依旧无需安装任何依赖即可运行，CI 中也仍在安装依赖之前执行。`tsconfig.json` 的 include 新增 `scripts/**/*.ts`，`pnpm run typecheck` 会一并检查该闸门。
- 请求头 `USER_AGENT` 升级为 `dsh-tinyfish-search/0.11.1`。

**修复**

- **升级说明顺序错乱**：英文 README 把 0.8.1 的说明写了两遍（其中一遍位于 0.11.0 之前），且缺 0.8.0 的说明；中文 README 的 0.8.1 说明夹在 0.10.0 与 0.9.0 之间。两侧现均为严格由新到旧，且覆盖同一批版本。
- **更新日志链接定义不完整**：英文缺 `0.1.9` / `0.1.8` / `0.1.7` 的定义；中文侧则完全没有链接定义块，导致每个 `[x.y.z]` 标题都渲染成字面方括号。两侧现均按降序为每个版本给出定义。
- **重复分隔线与标题层级不一致**：移除中文更新日志中 5 处重复的 `---`；两侧现统一为每条发布一个副标题。

**验证**

- `pnpm run typecheck` 零错误（现覆盖 `scripts/`）、`pnpm run build` 干净、**22** 项单元测试在 DeepSeek Harness `0.1.7-rc.1` 上全部通过。
- `node scripts/check-docs-language.ts` 通过；发现上述缺陷的文档审计已无剩余发现。

## [0.11.0] - 2026-09-23

### 适配 DeepSeek Harness 0.1.7-rc.1：schema 驱动的易变配置

**变更**

- **宿主对齐**：开发依赖锁定至 DeepSeek Harness `0.1.7-rc.1`（最新发行版），并已针对该版本完成验证。`@deepseek-ai/dsh-*` peer 区间为 `^0.1.7-alpha.2`——即引入易变配置的那条发布线——因此插件在 `0.1.7-alpha.2` 与 `0.1.7-rc.1` 上均可安装；对本插件消费的全部包而言，这两个版本的源码完全一致。`engines.dsh` 更新为 `^0.1.7-alpha.2`，`engines.node` 保持 `^22.19.0 || >=24.0.0`，`@deepseek-ai/cordis` 升至 `4.0.4`，`@deepseek-ai/schemastery` 升至 `3.18.4`。
- **配置迁移至 0.1.7 的易变 schema**：每个字段都声明为 `.volatile()`，`apply` 收到的因此是逐字段的活引用而非冻结值。插件不再向 `ctx.settings` 注册任何内容：Host 以 `entry.fiber.runtime.Config` 读取本插件导出的 `Config` schema，并以 profile 行 id 为键自行渲染该条目的配置表单。移除了 `ctx.inject(['settings'])`、`installSection` 调用与导出常量 `TINYFISH_SETTINGS_NAMESPACE`，并去掉了 `@deepseek-ai/dsh-settings` 依赖。
- **每次搜索一次快照**：提供方注册时传入一个 thunk，在每次搜索开始时对全部五个字段调用一次 `.get()`，因此单次搜索绝不会出现「保存前读到 `baseURL`、保存后读到 `apiKeyEnv`」的混读；提供方注册本身永不重建。
- **`pnpm-workspace.yaml`**：为 `0.1.7-rc.1` 的确切包集合显式豁免 pnpm 的最小发布年龄闸门——否则 DSH 持续发布的预发行版会被该闸门拦下。
- 请求头 `USER_AGENT` 升级为 `dsh-tinyfish-search/0.11.0`。

**新增**

- **补充宿主兼容性闸门说明**：DeepSeek Harness 0.1.7-rc.1 会在加载前用运行时版本校验插件的 `@deepseek-ai/dsh*` peer 依赖，不兼容的行会被直接拒绝。本发行版声明的 peer 均实际满足，无需豁免；README 与安装、更新文档均写明了该拒绝行为及 `dsh plugin allow-version` 豁免方式。
- 新增测试：断言 schema 为每个字段产出活引用，且携带 schema 驱动表单渲染所需的全部默认值。
- `scripts/check-docs-language.mjs` 在本地与 CI 中检查文档、源码文案与配对（CI 在安装依赖前运行）。

**文档变更**

- **双语文档规范化**：所有文档一文件一语言（`X.md` 英文、`X.zh.md` 中文），成对齐全、切换行统一；原本混排的双语更新日志已拆分，两份现覆盖全部版本。

**验证**

- `pnpm run typecheck` 零错误，`pnpm run build` 干净通过，**22** 项单元测试在 `@deepseek-ai/dsh-web` / `dsh-credentials` / `dsh-launch-environment` / `dsh-llm` `0.1.7-rc.1` 上全量通过。
- `node scripts/check-docs-language.mjs` 通过；`pnpm install --frozen-lockfile` 通过供应链策略校验。

## [0.10.0] - 2026-09-18

### 适配 DeepSeek Harness 0.1.6-alpha.2

- **宿主兼容性**：`@deepseek-ai/dsh-*` peer 依赖区间升级至 `^0.1.6-alpha.2`，开发依赖锁定至 `0.1.6-alpha.2`，`engines.dsh` 更新为 `^0.1.6-alpha.2`，`engines.node` 保持 `^22.19.0 || >=24.0.0`；
- **缝接口复核**：复核确认 `ctx.web`（`registerSearchProvider`、`WebSearchProvider`、`WebError`）、`ctx.settings.installSection`、`ctx.credentials.resolve` 与 `launchEnvironmentOf` 在 `0.1.6-alpha.2` 下完全兼容，严谨保留 SSRF 安全基线（仅允许 http/https，拦截 localhost/环回/私网/保留网段）；
- **标识头更新**：请求头 `USER_AGENT` 升级为 `dsh-tinyfish-search/0.10.0`；
- **严格测试与文档**：21 项单元测试全量通过，TypeScript 类型检查零错误。全面刷新全套双语文档，写明适配 DeepSeek Harness `0.1.6-alpha.2`。

## [0.9.0] - 2026-09-16

### 适配 DeepSeek Harness 0.1.6-alpha.1 与精简发行包

- **宿主兼容性**：`@deepseek-ai/dsh-*` peer 区间改为 `^0.1.6-alpha.1`（旧区间 `^0.1.5-rc.2` 按 SemVer 预发布规则不满足 `0.1.6` 的预发布版本，在 `0.1.6` 宿主上安装会报未满足 peer）；`devDependencies` 同步升级，`engines.dsh` = `^0.1.6-alpha.1`，`engines.node` = `^22.19.0 || >=24.0.0`；
- **缝接口复核**：`ctx.web`、`ctx.settings.installSection`、`ctx.credentials.resolve`、`launchEnvironmentOf` 在两个 harness 版本之间源码完全一致，提供方源码零改动，SSRF 防御原样保留；
- **精简发行包**：发布 tarball 仅含 `lib/`、`cordis.patch.yml` 与 `LICENSE`（15 个文件 / 14.8 kB，此前 27 个文件 / 35.9 kB），双语文档不再随包安装进 `node_modules`；
- `USER_AGENT` 升级为 `dsh-tinyfish-search/0.9.0`；21 项测试与类型检查全部通过。

## [0.8.3] - 2026-09-13

### 发行包资产优化

- 优化 Release 资产附件结构，仅保留生产安装包（`dsh-tinyfish-search-0.8.3.tgz`），不再挂载多余的原始 markdown 文档。

## [0.8.2] - 2026-09-13

### 安全加固与生态同步

- **SSRF 深度防御与主机边界校验**：
  - 在 `src/provider.ts` 中实现严格的协议与主机安全校验：仅允许 `http:` 与 `https:` 协议，自动拦截指向 `localhost`、环回地址（`127.0.0.0/8`, `::1`）、RFC1918 私网网段（`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`）及保留网段的请求，防范 SSRF 风险。
- **DeepSeek Harness 0.1.5-rc.2 验证与文档全面同步**：
  - 精简 `pnpm-workspace.yaml` 中的旧版本白名单声明；
  - 请求标识头 `USER_AGENT` 升级为 `dsh-tinyfish-search/0.8.2`；
  - 全面更新双语文档体系（`INSTALL.md`, `INSTALL.zh.md`, `UPDATE.md`, `UPDATE.zh.md`, `USAGE.md`, `USAGE.zh.md`, `CONFIG.md`, `CONFIG.zh.md`, `UNINSTALL.md`, `UNINSTALL.zh.md`, `README.md`, `README.zh.md`），明确标注经 DeepSeek Harness `0.1.5-rc.2` 全面验证；
  - 自动化测试用例扩充至 21 项，全量验证通过。

## [0.8.1] - 2026-09-11

### 安全修复

- **全面修复 Dependabot 报告的 `js-yaml` 安全告警**：
  - 将 `js-yaml` 开发依赖由 `4.1.1` 升级至 `4.3.2`。
  - 修复 CVE-2026-84375（GHSA-2883-xcg3-v3hh）、GHSA-5p4m-2wfm-xmqj（CVE-2026-59870）、CVE-2026-59869（GHSA-52cp-r559-cp3m）与 CVE-2026-53550（GHSA-h67p-54hq-rp68）。
  - GitHub 上 8 项 Dependabot 漏洞告警已全部解决并关闭。
  - 请求标识头 `USER_AGENT` 升级为 `dsh-tinyfish-search/0.8.1`。
  - 重新编译并验证全部 20 项测试通过。

## [0.8.0] - 2026-09-11

**变更**

**纯 TypeScript 架构重构（零 JavaScript）**：
  - 按照 DeepSeek Harness 官方插件开发规范，全量重构为纯 TypeScript 代码库。
  - 从仓库跟踪与测试运行器中彻底移除所有遗留 `.mjs` / `.js` 文件。
  - 将整套测试迁移为纯 TypeScript（`test/apply.test.ts`、`test/patch.test.ts`、`test/provider.test.ts`），由 Node `--experimental-strip-types` 原生执行。
  - 配置现代化的 `allowImportingTsExtensions` 与 `rewriteRelativeImportExtensions`，并采用 `tsconfig.json`（剥离类型运行时）与 `tsconfig.build.json`（发布编译）双配置。
  - 职责清晰拆分：`src/types.ts`、`src/config.ts`、`src/options.ts`、`src/provider.ts` 与 `src/index.ts`。
  - 请求标识头 `USER_AGENT` 升级为 `dsh-tinyfish-search/0.8.0`。
  - 验证全部 20 项测试 100% 通过。

## [0.7.0] - 2026-09-11

**变更**

**模块化 TypeScript 架构重构**：
  - 严格按照官方 DeepSeek Harness 插件开发规范将单体代码重构为高内聚、模块化 TypeScript 架构。
  - 将公共类型独立拆分至 `src/types.ts`。
  - 将 Schemastery 校验逻辑与常量独立拆分至 `src/config.ts`。
  - 将凭据服务与启动环境多层解析链独立拆分至 `src/options.ts`。
  - 将 `TinyFishSearchProvider` 核心检索、HTTP 规范映射与结果规整独立拆分至 `src/provider.ts`。
  - 在 `src/index.ts` 中暴露标准 Cordis 插件入口，并完全保持向下兼容的导出接口。
  - 更新请求标识头 `USER_AGENT` 为 `dsh-tinyfish-search/0.7.0`。
  - 重新编译并验证全套 20 项自动化测试全部通过。

## [0.6.1] - 2026-09-11

**兼容性**

- **适配 DeepSeek Harness 0.1.5-rc.2 与清单规范现代化**：
  - 在 `package.json.dsh` 中显式声明 `manifestVersion: 1`，遵循最新的 `@deepseek-ai/dsh-package-manifest` 插件规范。
  - 在 `package.json.engines` 中声明兼容宿主范围 `"dsh": "^0.1.5-rc.2"`。
  - 将 peer 和 dev 依赖（`@deepseek-ai/dsh-web`、`@deepseek-ai/dsh-credentials`、`@deepseek-ai/dsh-launch-environment`、`@deepseek-ai/dsh-settings`、`@deepseek-ai/dsh-llm`）升级至 `0.1.5-rc.2`。
  - 更新 `USER_AGENT` 请求头为 `dsh-tinyfish-search/0.6.1`。
  - 针对 DeepSeek Harness `0.1.5-rc.2` 完成全部测试验证。

## [0.5.0] - 2026-09-10

**兼容性**

- 已针对 deepseek-harness `0.1.5-rc.1`（最新发行版）验证：自 `0.1.5-alpha.1` 以来缝接口无任何变更 —— web 缝（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebSearchSource` / `WebError`）、凭据缝（`credentialRef`）、启动环境缝（`launchEnvironmentOf`）以及设置节安装（`ctx.settings.installSection`）在两个 tag 之间源码完全一致，内置 `@deepseek-ai/cordis` `4.0.2` 亦未变化。rc.1 的主要变更（`tool-web` 系统提示词的作用域感知）不涉及本插件消费的任何缝。`devDependencies` 升级至 `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-llm` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` / `@deepseek-ai/dsh-settings` `0.1.5-rc.1`；peer 区间现为 `^0.1.5-rc.1`；engines 现为 `node >=22`（与 harness 区间一致）；`USER_AGENT` 升至 `dsh-tinyfish-search/0.5.0`。全部测试（20 项）在新区间依赖下通过。

**新增**
- **独立的 `INSTALL.md` / `INSTALL.zh.md` 与 `USAGE.md` / `USAGE.zh.md`**，补齐标准文档体系：安装方式、验证、搜索流转、提供方、凭据解析顺序、完整示例（线路输出取自发布构建实测）与错误表。
- **独立的 `README.zh.md`**：README 现为与其他指南一致的中英成对文档（`README.md` / `README.zh.md`）。

## [0.4.0] - 2026-09-09

**变更**

- **适配最新版 DeepSeek Harness 0.1.5-alpha.1**：更新内部客户端标识 `USER_AGENT` 至 `dsh-tinyfish-search/0.4.0`，全面通过最新版 `dsh-web@0.1.5-alpha.1` 契约验证。
- **补齐标准四文档体系**：新增独立的配置说明（`CONFIG.zh.md` / `CONFIG.md`）、更新升级说明（`UPDATE.zh.md` / `UPDATE.md`）和卸载说明（`UNINSTALL.zh.md` / `UNINSTALL.md`）。
- **打包清单更新**：在 `package.json` 的 `files` 字段中正式纳入全部新说明文档，支持 npm 及离线 tarball 发布分发。

## [0.3.0] - 2026-09-05

**变更**

- **为 `tool-web` 重新启用行补充作用范围说明。** bundle 补丁有意重新启用宿主层 `tool-web` 行（`@deepseek-ai/dsh-web-app` 自带该行禁用），因此 `web_search` / `web_fetch` 对组合了本 bundle 的 profile 上的**每一个** agent 预设可见——包括原本不带 web 工具的预设（如 `minimal`）。自带 `tool-web` 行的预设仍会以自己的注册为它的 agent 遮蔽这个全局注册。README 与补丁头注释现说明该作用范围，以及改为单预设限定的方法（在 profile 的 `cordis.patch.yml` 中覆盖/移除 `tool-web` 行，并把 `tool-web` 加入该预设的 agent 组合）。行的行为本身与 0.2.1 一致。
- **新增可选配置字段 `location` 与 `language`**，作为 `location` / `language` 查询参数转发给 TinyFish Search API（地区定位 / 搜索语言）。留空或未设置时不发送，默认请求线格式与 0.2.1 完全一致。两者均渲染在设置卡片上，并与其他字段一样支持设置热更新。
- **必需 peer 依赖声明回归诚实。** `@deepseek-ai/dsh-credentials` 与 `@deepseek-ai/dsh-launch-environment` 在模块加载时即被无条件导入，因此不再声明为 `optional`（可选 peer 解析失败同样会让 import 崩溃，原声明名不副实）。两者 peer 区间现为 `>=0.1.2-alpha.4`；`@deepseek-ai/dsh-web` 放宽为 `>=0.1.2-alpha.2`。所有 `dsh` profile 均已内置这三个包。

**修复**
- **`mapTinyFishResponse` 不再因 TinyFish 畸形响应抛异常。** 缺字符串 `url` 的结果项、非数组 `results`、非字符串的 `title` / `snippet` / `publishedAt` 字段均被跳过/丢弃，不再以被掩盖的 `TypeError` 形式包进无关的 `WEB_PROVIDER_ERROR`（"unprocessable response body"）。一条畸形响应现在退化为零来源。

**新增**
- **`apply()` 集成测试**，运行在真实 `@deepseek-ai/cordis` 运行时上（`test/apply.test.mjs`）：提供方注册、settings 服务可选性、`installSection` 接线及已提交修改对下一次搜索的生效、凭据解析链（credentials → 启动环境 → process env）、稳定的 `WEB_PROVIDER_CREDENTIAL_MISSING` 错误面。补丁测试现用 js-yaml 真实解析 `cordis.patch.yml`，并按 loader 的按键覆盖 / config 整体替换语义对真实 dsh-base 行做组合断言，取代原先对 YAML 原文的正则匹配。
- **移除死代码**：`declare const process` 垫片（所有环境读取本就经由 `globalThis.process`）。`USER_AGENT` 升至 `dsh-tinyfish-search/0.3.0`。

## [0.2.1] - 2026-09-04

**兼容性**

- 已针对 deepseek-harness `0.1.3-alpha.1`（最新发行版）验证：自 `0.1.2-rc.1` 以来缝接口无任何变更 —— web 缝（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebSearchSource` / `WebError`）、凭据缝、启动环境缝以及设置节安装（`ctx.settings.installSection`）在两个 tag 之间源码完全一致，内置 `@deepseek-ai/cordis` `4.0.2` 与 loader / bundle 补丁机制亦未变化。0.1.3 的主要变更（环境代理支持、Session 持久化重构、文件附件）均不涉及本插件消费的任何缝。npm 上已发布的 `@deepseek-ai/dsh-*` 类型包仍为 `0.1.2-rc.1`（npm 上的最新版本）；由于缝源码未变，针对它们做类型检查与针对 `0.1.3-alpha.1` 源码等价。`USER_AGENT` 升至 `dsh-tinyfish-search/0.2.1`。全部测试通过。

## [0.2.0] - 2026-09-03

### 修复
- **修复：`tool-web` 重新启用行现在显式清除 `disabled`（`disabled: false`）。** loader 的按 id 补丁合并是**按键生效**的：仅带 `config` 的行会重述配置但保留 `@deepseek-ai/dsh-web-app` bundle 自带的 `disabled: true`，因此 0.1.9 的重新启用行依然让 `web_search` 处于未注册状态。已用 `dsh --profile web --dump-config` 验证：组合后的 `tool-web` 行现为 `disabled: false`，模型可见的 `web_search` / `web_fetch` 工具正常挂载。

## [0.1.9] - 2026-09-03

### 修复

- **修复：bundle 补丁现重新启用 `tool-web` —— 缺失时 `web_search` 根本不会注册。** `@deepseek-ai/dsh-web-app` bundle 自带 `tool-web` **禁用**行（dsh-base 仅在 headless/server 组合中启用它）。searxng-web 的补丁自己重新启用了该行，而 dsh-tinyfish-search 的补丁没有 —— 干净安装到 web profile 后模型看不到 `web_search` 工具，TinyFish 提供方完全闲置（此前"能用"的设备是因为排障时在 profile 补丁里手工加了 `tool-web` 覆盖行）。现按 searxng-web 的方式补上该行（`search: true`、`fetch: true` 及基础超时值）。

- **按文档接入设置热更新** —— `apply` 现通过 `ctx.settings.installSection` 注册配置（命名空间 `dsh-tinyfish-search`），与 `web-search-deepseek` 完全一致：Plugins 设置卡片可渲染该节，保存的修改（如新的 `apiKeyEnv` 或 `baseURL`）无需重启即对下一次搜索生效。同时删除了无操作死代码及其误导性注释。

## [0.1.8] - 2026-09-03

**兼容性**

- 已针对 deepseek-harness `0.1.2-rc.1`（最新 `master`）验证：自 `0.1.2-alpha.5` 以来 web 缝接口（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`）、凭据缝与启动环境缝均无变更；内置 `@deepseek-ai/cordis` `4.0.2` 与 loader / bundle 补丁机制亦未变化。`devDependencies` 升级至 `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-llm` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` `0.1.2-rc.1`，`USER_AGENT` 至 `dsh-tinyfish-search/0.1.8`。全部测试在新区间依赖下通过。

## [0.1.7] - 2026-09-02

**兼容性**

- 已针对 deepseek-harness `0.1.2-alpha.5`（最新 `master`）验证：自 `0.1.2-alpha.4` 以来 web 缝接口（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`）、凭据缝与启动环境缝均无变更；`devDependencies` 升级至 `@deepseek-ai/dsh-web` / `@deepseek-ai/dsh-llm` / `@deepseek-ai/dsh-credentials` / `@deepseek-ai/dsh-launch-environment` `0.1.2-alpha.5`，`USER_AGENT` 至 `dsh-tinyfish-search/0.1.7`。全部测试在新区间依赖下通过。

## [0.1.6] - 2026-09-02

### 修复
- **修复 Harness `0.1.2-alpha.4` 后 `Search service unavailable`（`WEB_PROVIDER_UNAVAILABLE` / `WEB_PROVIDER_CONFIGURED_UNAVAILABLE`）。** 提供方现通过 Harness 凭据缝（`ctx.credentials.resolve` + `launchEnvironmentOf(ctx)`）解析 TinyFish API Key，而非仅 `process.env`，与 `dsh-web-search-deepseek` 保持一致。`available()` 现与该实现一致：只要存在解析器即视为可用，缺失密钥时在 `search()` 阶段以 `WEB_PROVIDER_CREDENTIAL_MISSING` 明确定位（“请设置 `TINYFISH_API_KEY` / `dsh credentials set` / `apiKey`”），而非通用的 `unavailable`。`Config.apiKeyEnv` 现为 `role: 'credential-ref'`。请升级至 `0.1.6` 并通过 `TINYFISH_API_KEY` 环境变量或 `dsh credentials set` 配置密钥。已在 Harness `0.1.2-alpha.4` 上通过真实 TinyFish Search 验证（测试中 mock fetch，手工真实请求验证）。

## [0.1.5] - 2026-09-02

**兼容性**
- 已针对 deepseek-harness `0.1.2-alpha.4`（最新 `master`）验证：自 `0.1.2-alpha.3` 以来 `ctx.web` 缝接口（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`）无变更；`devDependencies` 升级至 `@deepseek-ai/dsh-web 0.1.2-alpha.4` / `@deepseek-ai/dsh-llm 0.1.2-alpha.4`，`USER_AGENT` 至 `dsh-tinyfish-search/0.1.5`。

**文档**
- 新增显式**使用**与**卸载**章节（中英双语），补齐六项覆盖：发行版 / 更新说明 / 安装 / 卸载 / 使用 / 配置；环境要求现标明已验证的 `0.1.2-alpha.4`。

## [0.1.4] - 2026-09-01

**变更**
- 适配 DeepSeek Harness **0.1.2-alpha.3**（master）：`devDependencies` 锁定 `@deepseek-ai/dsh-web`、`@deepseek-ai/dsh-llm` 至 `0.1.2-alpha.3`，`@deepseek-ai/schemastery` 升至 `3.18.2`（alpha.3 检出所依赖的 schemastery 版本）；`@deepseek-ai/cordis` 保持 `4.0.2`。从 `0.1.2-alpha.2` 到 `0.1.2-alpha.3`，`ctx.web` 提供方契约（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`）与缝注册表没有变化，因此无需改动提供方代码；全部测试在新区间依赖下通过。请求的 `user-agent` 归属头现在上报 `dsh-tinyfish-search/0.1.4`。

## [0.1.3] - 2026-08-31

**变更**
- 适配 DeepSeek Harness **0.1.2-alpha.2**：`devDependencies` 锁定 `@deepseek-ai/dsh-web`、`@deepseek-ai/dsh-llm` 至 `0.1.2-alpha.2`、`@deepseek-ai/cordis` 至 `4.0.2`；`@deepseek-ai/dsh-web` 的 peer 依赖区间下限升至 `0.1.2-alpha.2`。该版 harness 的 `ctx.web` 提供方契约（`WebSearchProvider` / `WebSearchRequest` / `WebSearchResult` / `WebError`）没有变化，因此无需改动提供方代码；全部测试在新区间依赖下通过。请求的 `user-agent` 归属头现在上报 `dsh-tinyfish-search/0.1.3`。

## [0.1.2] - 2026-08-30

**修复**
- bundle 的 `cordis.patch.yml` 现在随包附带 README「配置」一节所示的 `config` 脚手架（`apiKey` / `apiKeyEnv` / `baseURL`，全部为注释示例——在更后层覆盖该行之前均使用默认值），并由 patch 回归测试守护。

**变更**
- 请求的 `user-agent` 归属头现在上报包版本（`dsh-tinyfish-search/0.1.2`）。

## [0.1.1] - 2026-08-30

**修复**
- **修复了插件不生效的问题**：`dsh-base` 把 `web` 行的 `searchProvider` 钉死为 `deepseek-official`，因此仅仅注册 `tinyfish` provider 时，内置 `web_search` 仍走 DeepSeek 后端（用非 DeepSeek 密钥调用即报 “DeepSeek API error (HTTP 404)”）。按 harness 的层规则，bundle patch 现在按 id 覆盖 `web` 行（`searchProvider: tinyfish`，并完整重述 `fetchProvider: http`）——安装插件即自动将内置 `web_search` 切换到 TinyFish。更后层（profile / home `cordis.patch.yml` / `--patch`）仍可按 id 覆盖。
- 新增回归测试，断言 bundle patch 携带了 `web` 行覆盖。

## [0.1.0] - 2026-08-27

**功能**
首发版本。
- 在 DeepSeek Harness 的 web 能力缝（`ctx.web`）上注册 TinyFish 网页搜索提供方（`tinyfish`），使内置 `web_search` 工具改用 TinyFish Search API，不再走 DeepSeek 的 Anthropic 兼容端点。
- 每次搜索不消耗模型调用——普通 REST GET 请求，携带 `X-API-Key` 头；TinyFish Search 任意余额下免费。
- 将 `results[]`（标题 / 摘要 / 链接 / 日期）归一化为缝接口的 `WebSearchSource` 结构，按 URL 去重，并提前遵守 `maxResults` 上限。
- 支持通过 bundle patch 层配置：`apiKey`（secret 角色）、`apiKeyEnv`（默认 `TINYFISH_API_KEY`）、`baseURL`（默认 TinyFish 官方端点）。
- 采用缝接口的错误词表：`WEB_PROVIDER_CREDENTIAL_MISSING`、`WEB_PROVIDER_ERROR`、`WEB_ABORTED`。
- 以可安装 bundle 形式发布（`dsh.bundle` + `cordis.patch.yml`）：`dsh plugin --profile web add dsh-tinyfish-search`。
- 单元测试（node:test，mock fetch），覆盖映射、去重、上限、错误与取消。

**已知限制**
- 目前只透出缝接口的 `query` / `maxResults`；TinyFish 的扩展参数（`location`、`language`、`domain_type`、`recency_minutes` 等）暂未透传。
- 配置在插件加载时读取一次；运行中改动通过 Cordis HMR 热重载插件生效，而非轮询。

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
