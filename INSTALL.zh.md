# 安装指南

[英文](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/INSTALL.md) | 中文

## 环境要求

- 带 `ctx.web` 服务的 DeepSeek Harness `dsh`（例如 `web` profile）。构建基线：`0.2.3-alpha.3`（2026-11-28）。`engines.dsh`：`>=0.1.7-alpha.2 <0.3.0`。
- Node.js `^24.22.3 || >=26.13.1`；DSH 0.2.3 在 24.x 系列要求 24.22.3+，或 26.13.1+。
- 一个 [TinyFish API key](https://agent.tinyfish.ai/api-keys)。搜索在任意钱包余额下免费。
- 从 git 或源码目录安装需要 pnpm `>=10`；这两种方式都会通过 `prepare` 构建 `lib/`。

DSH 在加载插件行前校验 `engines.dsh`；区间外的宿主会被拒绝，并显示确切要求。`dsh plugin --profile <name> allow-version` 可以为该组合豁免；见[兼容性说明](README.zh.md#环境要求)。

## 从 npm 安装

```sh
dsh plugin --profile web add dsh-tinyfish-search
dsh plugin --profile web add dsh-tinyfish-search@0.24.0   # 锁定确切版本
```

`--profile <name>` 必须放在 `add`、`remove`、`update`、`allow-version` 之前。

## 从 git 安装

```sh
dsh plugin --profile web add github:maxwell-feng/dsh-tinyfish-search
```

Git 安装会拉取源码，pnpm 运行 `prepare`（`tsc -p tsconfig.build.json`）编译 `lib/`。该命令跟踪默认分支，因此也会取到未发布的改动。

## 从 tarball 或源码目录安装

先在源码目录运行 `npm pack`，它会构建 `lib/` 并生成下面的 `.tgz`。

```sh
dsh plugin --profile web add ./dsh-tinyfish-search-0.24.0.tgz
dsh plugin --profile web add ./dsh-tinyfish-search        # 源码目录
```

## 设置 API key

第一次搜索前先设置密钥；环境变量可以避免把密钥写进配置文件。

```sh
export TINYFISH_API_KEY="your_api_key_here"                      # 仅当前 shell
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.bashrc  # 永久生效（bash）
echo 'export TINYFISH_API_KEY="your_api_key_here"' >> ~/.zshrc   # 永久生效（zsh）
source ~/.bashrc                                                 # 或重开终端
```

```powershell
setx TINYFISH_API_KEY "your_api_key_here"    # 永久生效——新开的终端
$env:TINYFISH_API_KEY = "your_api_key_here"  # 仅当前会话
```

字面量 `apiKey`、自定义 `apiKeyEnv` 和凭据服务见[配置说明](CONFIG.zh.md)。

## 验证

确认插件层已加入配置：

```sh
dsh --profile web --dump-config | grep tinyfish   # 层已加载
```

打开 **插件 → 内置插件配置 → 网页搜索与获取 → 网页搜索提供方**，确认菜单列出 **TinyFish Search**（id `tinyfish`）。提一个实时问题（例如“今天东京天气如何？”），模型应调用 `web_search` 并返回 TinyFish 的链接与摘要。

没有密钥时，`WebSearchProvider.ready()` 会报告没有可用凭据，工具层不会提供 `web_search`；绕过这一检查的搜索会以 `WEB_PROVIDER_CREDENTIAL_MISSING` 失败，并指出所配置的变量名。错误表见[使用说明](USAGE.zh.md)。
