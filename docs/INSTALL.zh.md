# 安装指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/INSTALL.md) | 中文

## 环境要求

- 带 `ctx.web` 服务的 DSH，例如 `web` profile。构建基线：`0.2.3-alpha.4`（2026-12-05）。`engines.dsh`：`>=0.1.7-alpha.2 <0.3.0`。
- Node.js `^24.22.3 || >=26.13.1`。DSH 0.2.3 要求 Node.js 24.x 不低于 24.22.3，或 26.13.1 及以上。
- 一个 [TinyFish API key](https://agent.tinyfish.ai/api-keys)。搜索不依赖钱包余额，余额为零也可使用。
- 从 git 或源码目录安装时需要 pnpm `>=10`。两种方式都会通过 `prepare` 脚本构建 `lib/`。

DSH 在加载插件行之前检查 `engines.dsh`。区间外的宿主会被拒绝，并给出确切的版本要求；`dsh plugin --profile <name> allow-version` 可以为指定的版本组合豁免。见[环境要求](../README.zh.md#环境要求)。

## 从 npm 安装

```sh
dsh plugin --profile web add dsh-tinyfish-search
dsh plugin --profile web add dsh-tinyfish-search@0.25.0   # 锁定确切版本
```

`--profile <name>` 必须放在 `add`、`remove`、`update`、`allow-version` 之前。

## 从 git 安装

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

git 安装拉取的是源码，pnpm 会运行 `prepare`（`tsc -p tsconfig.build.json`）编译 `lib/`。该命令跟踪默认分支，因此也会装上尚未发布的改动。

## 从 tarball 或源码目录安装

先在源码目录运行 `npm pack`。它会构建 `lib/` 并生成下面的 `.tgz`。

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.25.0.tgz
dsh plugin --profile web add ./dsh-tinyfish-search        # 源码目录
```

## 设置 API key

第一次搜索前设置密钥。环境变量可以避免把密钥写进配置文件。

```sh
export TINYFISH_API_KEY="your_api_key_here"                      # 仅当前 shell
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.bashrc  # 永久生效（bash）
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.zshrc   # 永久生效（zsh）
source ~/.bashrc                                                 # 或重开终端
```

```powershell
setx TINYFISH_API_KEY "your_api_key_here"    # 永久生效，新终端可用
$env:TINYFISH_API_KEY = "your_api_key_here"  # 仅当前会话
```

字面量 `apiKey`、自定义 `apiKeyEnv` 和凭据服务的用法见[配置指南](CONFIG.zh.md)。

## 验证

确认插件层已加入配置：

```sh
dsh --profile web --dump-config | grep tinyfish   # 层已加载
```

打开 **插件 → 内置插件配置 → 网页搜索与获取 → 网页搜索提供方**，确认菜单中列出 **TinyFish Search**（id `tinyfish`）。提一个实时问题，例如“今天东京天气如何？”，模型应调用 `web_search` 并返回 TinyFish 的链接和摘要。

没有密钥时，`WebSearchProvider.ready()` 会报告没有可用凭据，工具层不会提供 `web_search`。绕过该检查的搜索会以 `WEB_PROVIDER_CREDENTIAL_MISSING` 失败，并指出所配置的变量名。错误表见[使用指南](USAGE.zh.md)。
