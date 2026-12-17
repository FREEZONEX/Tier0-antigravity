# Tier0

Connect Google Antigravity to [Tier0 Cloud (Global)](https://tier0.app) to explore industrial data, inspect data sources, and work with your Unified Namespace (UNS).

**Upgrading from 0.1.0?** Version 0.1.1 connects to the global site using the server name `tier0-global`. Sign in again with your global account. Your China workspace and authorization stay on the China site.

## Install from a ZIP

[Download the plugin ZIP](https://github.com/FREEZONEX/Tier0-antigravity/releases/download/v0.1.1/tier0-antigravity-0.1.1.zip) and extract it into a folder named `tier0`. From its parent directory, run the following commands with [Antigravity CLI](https://antigravity.google/docs/build-plugins/).

```sh
agy plugin validate --strict ./tier0
agy plugin install ./tier0
agy plugin list
```

Look for **tier0** in the plugin list. To remove the local installation, run `agy plugin uninstall tier0`.

## Connect

1. Check that **Tier0** is enabled. If you already added the same endpoint manually, disable the duplicate entry.
2. In the desktop app, open **Plugins → Installed → Tier0 → Accounts** and choose **Sign in** for `tier0-global`. In the CLI, open `/plugin`, expand **tier0** under **Installed**, and choose **Sign in**.
3. Sign in to [Tier0 Studio](https://studio.tier0.app), check the workspace and permissions, and approve in your browser. If prompted, paste the authorization code into Antigravity and select **Submit**.
4. Ask “Use Tier0 whoami to show my current workspace.” Confirm the workspace before querying data.

## Try it

- Find the API for listing Tier0 data sources and explain its parameters.
- Show five UNS nodes in the current workspace. Use read-only operations.

## Access and privacy

The plugin connects directly to `https://mcp.tier0.app/mcp` over Streamable HTTP using OAuth. It has no local executable, API key, or client secret. Tool requests are sent to Tier0 and results return to Antigravity. Only request data you are authorized to share.

Available tools depend on the server. Use `whoami` to check your identity, `docs` and `search` to find operations, and `execute` to call an operation. Some operations can modify data within your permissions. Review the workspace, operation, and arguments before approving a change.

If access is denied, verify your Tier0 account and workspace, then authenticate again. To disconnect, disable the plugin and revoke the authorization in Tier0 Studio.

For help, contact [Tier0 support](mailto:productsupport@freezonex.io). See the [Tier0 privacy policy](https://tier0.app/tier0-policy).

## 中文快速接入

0.1.1 默认连接 [Tier0 国际站](https://studio.tier0.app)。从 0.1.0 升级后需要用国际站账号重新授权。国内站的工作空间和授权仍保留在国内站。

将[插件 ZIP](https://github.com/FREEZONEX/Tier0-antigravity/releases/download/v0.1.1/tier0-antigravity-0.1.1.zip) 解压至 `tier0` 目录，在上一级目录运行 `agy plugin install ./tier0`。在桌面端打开 **Plugins → Installed → Tier0 → Accounts**，选择 `tier0-global` 的 **Sign in**。在浏览器确认工作空间和权限，按提示将授权码填回 Antigravity 并点击 **Submit**，无需填写 API Key。

先询问“用 Tier0 的 whoami 确认我的工作空间和权限”，再尝试“只读列出前五个 UNS 节点”。部分操作可修改数据，执行前请核对工作空间、操作和参数。
