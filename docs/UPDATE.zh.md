# 更新指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/UPDATE.md) | 中文

当前版本：`0.25.0`。构建基线：DSH `0.2.3-alpha.4`（2026-12-05）；Node.js `^24.22.3 || >=26.13.1`。

## 升级前

- 检查宿主与 Node 版本。DSH 0.2.3 要求 Node.js 24.x 不低于 24.22.3，或 26.13.1 及以上。
- 如果为某行添加过覆盖，请备份 profile 的 `cordis.patch.yml`。

0.25.0 只更新依赖与文档。全部 `@deepseek-ai/dsh-*` 开发依赖从 `0.2.3-alpha.3` 升到 `0.2.3-alpha.4`；`@deepseek-ai/cordis` 升到 `4.2.0-alpha.3`，`@deepseek-ai/schemastery` 升到 `3.20.0-alpha.3`。`USER_AGENT` 更新为 `dsh-tinyfish-search/0.25.0`。`engines.dsh` 保持 `>=0.1.7-alpha.2 <0.3.0`，`engines.node` 保持 `^24.22.3 || >=26.13.1`。API、配置和搜索行为不变，因此使用 DSH 0.2.3-alpha.3 的宿主可以继续使用 0.24.0。

## 升级命令

从 npm：

```sh
dsh plugin --profile web add dsh-tinyfish-search@latest
dsh plugin --profile web add dsh-tinyfish-search@0.25.0   # 确切版本
```

从 git：

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

从 tarball：

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.25.0.tgz
```

`--profile <name>` 必须放在 `add`、`remove`、`update`、`allow-version` 之前。

## 升级后

重启 profile，并运行一次搜索，确认 `web_search` 仍返回 TinyFish 结果。无需修改配置。详情见 [CHANGELOG.zh.md](CHANGELOG.zh.md)。

## 回滚

重新安装上一版本：

```sh
dsh plugin --profile web add dsh-tinyfish-search@0.24.0
```

回滚不会改动配置；完成后重启 profile。

## 插件无法加载时

先检查 `dsh --profile web --dump-config | grep tinyfish`。`engines.dsh` 区间外的行会在加载时被拒绝，并显示具体缺少的要求；`allow-version` 可以为指定的版本组合豁免。见[环境要求](../README.zh.md#环境要求)。
