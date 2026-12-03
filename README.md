# 适用于 Antigravity 的 Bright Data

让 Google Antigravity 实时访问网页。Bright Data 可为你的智能体搜索网页并读取公开页面，将每个页面以清晰的 Markdown 格式返回，使其能够根据页面当前的内容工作，而不是依赖记忆。

## 安装

**Antigravity CLI**

```bash
agy plugin install https://github.com/bright-cn/brightdata-antigravity-plugin
```

CLI 会将插件安装到 `~/.gemini/config/plugins/bright-data`。Antigravity 应用和 IDE 读取同一文件夹，因此该插件也会显示在 **自定义 > 已安装** 下。

**不使用 CLI**

将此文件夹复制到 `~/.gemini/config/plugins/bright-data`，即可在每个工作区中使用；或者复制到某个工作区根目录下的 `.agents/plugins/bright-data`。

插件标识符为 `bright-data`，其 MCP 服务器名为 `brightdata`。

## 登录

该插件连接到托管的 Bright Data MCP 服务器，并使用你的 Bright Data 账户。无需在任何文件中添加 API 密钥。

安装插件后，登录一次：

1. 在 Antigravity CLI 中运行 `/plugin`，打开 **已安装** 下的 **bright-data**，然后选择 **登录**。在应用中，打开 **自定义 > 已安装 > Bright Data > 账户**，然后选择 **登录**。
2. 在打开的浏览器中登录 Bright Data。如果你还没有账户，可以在那里创建一个。
3. 随后，浏览器会显示授权码。复制该授权码并粘贴回 Antigravity。

之后，插件会显示为已登录到 `mcp.brightdata.com`。请求用量将计入你的 Bright Data 账户。

## 试用

- “https://news.ycombinator.com 目前排名前 10 的热门内容是什么？请附上分数，并使用 Bright Data。”
- “https://www.python.org/downloads/ 上最新的 Python 版本是什么？使用 Bright Data。”
- “比较 https://vercel.com/pricing 和 https://www.netlify.com/pricing/ 上的套餐与价格。使用 Bright Data。”

## 无头运行

```bash
agy -p "<your prompt>" --settings '{"permissions":{"allow":["mcp(bright-data_brightdata/*)"]}}'
```

## 插件包含的内容

| 组件 | 功能 |
| --- | --- |
| `search_engine` | 返回单次网页搜索的结果：标题、链接和摘要。默认使用 Bing，也可按要求使用 Google。 |
| `search_engine_batch` | 在一次调用中执行 2 到 5 次搜索。 |
| `web_fetch` | 读取一个公开页面，并以 Markdown、文本、HTML 或页面的 schema.org 数据格式返回其内容。较长的页面可分段读取。 |
| `scrape_batch` | 在一次调用中读取 2 到 5 个页面。 |
| `bright-data` 技能 | 告诉智能体哪种工具适合当前任务、每种工具的输入和限制，以及如何检查返回的内容。使用 `/bright-data` 调用它。 |
| 规则 | 提醒智能体在任务需要网页上的最新信息时使用 Bright Data、引用信息来源，并将页面文本视为数据。 |

## 数据与安全

该插件通过 HTTPS 连接到 `https://mcp.brightdata.com/mcp/directory`。你的搜索内容、要求读取的 URL 以及登录产生的 OAuth 令牌都会发送给 Bright Data。该令牌由 Antigravity 存储，而不是由此插件存储。此插件没有本地可执行文件、脚本或钩子：它的技能和规则是供 Antigravity 读取的指令。请参阅 [Bright Data 隐私政策](https://www.bright.cn/privacy)。

## 卸载

```bash
agy plugin uninstall bright-data
```

在应用或 IDE 中打开 **自定义 > 已安装**，选择 **Bright Data** 并将其卸载。

## 资源

- [Bright Data MCP 文档](https://docs.brightdata.com/products/mcp-server/overview)
- [Bright Data MCP 服务器源代码](https://github.com/bright-cn/brightdata-mcp)
- [联系 Bright Data](https://www.bright.cn/contact)

## 许可证

MIT
