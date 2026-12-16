# Tier0

Connect Google Antigravity to [Tier0 Cloud](https://tier0.cn) to explore industrial data, inspect data sources, and work with your Unified Namespace (UNS).

## Install from a ZIP

[Download the plugin ZIP](https://github.com/FREEZONEX/Tier0-antigravity/releases/download/v0.1.0/tier0-antigravity-0.1.0.zip) and extract it into a folder named `tier0`. From its parent directory, run the following commands with [Antigravity CLI](https://antigravity.google/docs/build-plugins/).

```sh
agy plugin validate --strict ./tier0
agy plugin install ./tier0
agy plugin list
```

Look for **tier0** in the plugin list. To remove the local installation, run `agy plugin uninstall tier0`.

## Connect

1. Check that **Tier0** is enabled. If you already added the same endpoint manually, disable the duplicate entry.
2. In **MCP Servers**, select the Tier0 server and choose **Authenticate**. In the CLI, open `/plugin`, expand **tier0** under **Installed**, and choose **Sign in**. You can also select the server in `/mcp` and choose **Authenticate**.
3. Sign in with your [Tier0 Studio](https://studio.tier0.cn) account, check the workspace and permissions, then approve in your browser. Follow any prompts in Antigravity.
4. Ask “Use Tier0 whoami to show my current workspace.” Confirm the workspace before querying data.

## Try it

- Find the API for listing Tier0 data sources and explain its parameters.
- Show five UNS nodes in the current workspace. Use read-only operations.

## Access and privacy

The plugin connects directly to `https://mcp.tier0.cn/mcp` over Streamable HTTP using OAuth. It has no local executable, API key, or client secret. Tool requests are sent to Tier0 and results return to Antigravity. Only request data you are authorized to share.

Available tools depend on the server. Use `whoami` to check your identity, `docs` and `search` to find operations, and `execute` to call an operation. Some operations can modify data within your permissions. Review the workspace, operation, and arguments before approving a change.

If access is denied, verify your Tier0 account and workspace, then authenticate again. To disconnect, disable the plugin and revoke the authorization in Tier0 Studio.

For help, contact [Tier0 support](mailto:productsupport@freezonex.io). See the [Tier0 privacy policy](https://tier0.cn/tier0-policy).

## 中文快速接入

将[插件 ZIP](https://github.com/FREEZONEX/Tier0-antigravity/releases/download/v0.1.0/tier0-antigravity-0.1.0.zip) 解压至 `tier0` 目录，在上一级目录运行 `agy plugin install ./tier0`。启用插件后，在 MCP Servers（命令行输入 `/mcp`）中选中 Tier0 服务，点击 **Authenticate** 并在浏览器中完成授权，无需填写 API Key。先询问“用 Tier0 的 whoami 确认我的工作空间和权限”，再尝试“只读列出前五个 UNS 节点”。部分操作可修改数据，执行前请核对工作空间、操作和参数。
