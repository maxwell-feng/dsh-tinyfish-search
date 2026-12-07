# 卸载指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/UNINSTALL.md) | 中文

当前插件版本：`0.25.0`。构建基线：DSH `0.2.3-alpha.4`（2026-12-05）；Node.js `^24.22.3 || >=26.13.1`。

## 移除插件包

```sh
dsh plugin --profile web remove dsh-tinyfish-search
```

这会从 profile 移除该包，并从 `dsh.profile.bundles` 删除对应的插件层。`--profile <name>` 必须放在 `remove` 前。

## 清理自定义配置（可选）

如果你在 `$DSH_HOME/profiles/<profile>/cordis.patch.yml` 或 `$DSH_HOME/cordis.patch.yml` 中添加过 `dsh-tinyfish-search` 行，请删除它：

```yaml
- id: dsh-tinyfish-search
  config:
    ...
```

## 清理环境变量（可选）

不再使用 TinyFish 时，从环境变量中移除密钥：

```sh
unset TINYFISH_API_KEY
```

```powershell
Remove-Item Env:\TINYFISH_API_KEY
```

## 验证

重启 profile：

```sh
dsh web
```

- **插件**页面中不再出现 `dsh-tinyfish-search`。
- `dsh --profile web --dump-config | grep tinyfish` 没有输出。
- 自带 `tool-web` 行的预设仍保留 `web_search`，并使用宿主自身的搜索提供方选择：
  - DSH 0.2.2-rc.2 之前：`deepseek-official`。
  - DSH 0.2.2-rc.2 至 0.2.2-rc.4：`deepseek-search-api`。
  - DSH 0.2.2-rc.5 及之后：DeepSeek 路由使用 `deepseek-official`（旧版 Messages 搜索），其他路由使用 `deepseek-search-api`。
  若没有安装其他提供方，则没有可用的搜索提供方。
- 依赖本插件包宿主级 `tool-web` 行的预设（例如 `minimal`）会失去 `web_search`，直到恢复 `tool-web`。
