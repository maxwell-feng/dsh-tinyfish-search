# Uninstall Guide

English | [Chinese](https://github.com/maxwell-feng/dsh-tinyfish-search/blob/main/docs/UNINSTALL.zh.md)

Current plugin version: `0.25.0`. Build baseline: DSH `0.2.3-alpha.4` (2026-12-05); Node.js `^24.22.3 || >=26.13.1`.

## Remove the plugin bundle

```sh
dsh plugin --profile web remove dsh-tinyfish-search
```

This removes the package and its bundle layer from `dsh.profile.bundles`. `--profile <name>` goes before `remove`.

## Clean up custom configuration (optional)

If you added a `dsh-tinyfish-search` row in `$DSH_HOME/profiles/<profile>/cordis.patch.yml` or `$DSH_HOME/cordis.patch.yml`, delete it:

```yaml
- id: dsh-tinyfish-search
  config:
    ...
```

## Clean up the environment variable (optional)

To stop using TinyFish, remove the key from your environment:

```sh
unset TINYFISH_API_KEY
```

```powershell
Remove-Item Env:\TINYFISH_API_KEY
```

## Verify

Restart the profile:

```sh
dsh web
```

- `dsh-tinyfish-search` no longer appears on the **Plugins** page.
- `dsh --profile web --dump-config | grep tinyfish` prints nothing.
- A preset with its own `tool-web` row keeps `web_search` and falls back to the host's own search provider selection:
  - DSH before 0.2.2-rc.2: `deepseek-official`.
  - DSH 0.2.2-rc.2 through 0.2.2-rc.4: `deepseek-search-api`.
  - DSH 0.2.2-rc.5 and later: `deepseek-official` (legacy Messages search) on DeepSeek routes and `deepseek-search-api` elsewhere.
  If no other provider is installed, no search provider is available.
- A preset that relies on this bundle's host-level `tool-web` row, such as `minimal`, loses `web_search` until `tool-web` is restored.
