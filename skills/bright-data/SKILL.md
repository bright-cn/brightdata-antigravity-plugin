---
name: bright-data
description: Search the web and read live public web pages with Bright Data, one or several at a time, with pages returned as clean markdown. Use when an answer needs current information from the web, such as the results of a search or the content of a specific page. Read before the first Bright Data call. It covers each tool's input and how to check what came back.
---

# Bright Data

这些工具返回来源本身：页面当前的内容或搜索引擎自身的结果。用户对工具和来源的指示始终优先。本技能仅说明每种工具返回什么内容以及适用场景。

## 使用哪种工具

| 任务需要 | 工具 | 输入 |
|---|---|---|
| 单次搜索的结果：标题、链接、摘要 | `search_engine` | `query`。可选：`engine`、`page`、`time_range` |
| 2 到 5 次搜索的结果列表 | `search_engine_batch` | `queries`：最多包含 5 个对象的列表，每个对象都包含 `query`，并支持与 `search_engine` 相同的可选输入 |
| 一个页面的文本 | `web_fetch` | `url`：以 `https://` 或 `http://` 开头的完整地址。可选：`format`；如需读取截断页面的下一部分，还可使用包含 `start` 的 `snapshot_id` |
| 2 到 5 个页面的文本 | `scrape_batch` | `urls`：最多包含 5 个完整地址的列表。可选：`format`，统一应用于所有页面 |

上表中可选输入接受的值：

- `engine`：`bing`（默认值）或 `google`。除非用户要求使用 Google，否则请省略。
- `page`：从 0（默认值）开始的数字。`page: 1` 表示下一页结果。每页的结果数量可能不同。
- `time_range`：两个搜索引擎均支持 `day`、`week`、`year` 或 `any`（默认值）。`hour` 和 `month` 仅适用于 `engine: google`。当用户要求近期结果时使用此选项。
- `format`：`markdown`（默认值）、`text`、`html`（页面的原始 HTML）或 `ld_json`（页面的 schema.org 数据，例如价格、评分或作者）。
- `snapshot_id` 和 `start`：从截断页面的 `next` 字段中复制这两个值。首次读取页面时请省略它们。

何时调用：

- 仅执行任务所需的搜索。
- 搜索结果包含标题、链接和简短摘要，而不是页面本身。当答案取决于页面所述内容时，请读取该页面。
- 当用户提供 URL 并询问其中的内容（例如价格、版本、日期、许可证或列表）时，请读取该页面并根据其文本回答。

## 限制

- 每批最多处理 5 次搜索或 5 个页面。将更长的列表拆分为多次调用。
- `web_fetch` 最多返回页面中的 40,000 个字符。`scrape_batch` 最多返回总计 40,000 个字符，由所有页面共享：短页面会完整返回，较长页面则会分配剩余的字符额度。

## 检查返回内容

检查批次中的每一项，而不只是调用本身：

- 如果 Bright Data 工具缺失，或者调用因登录错误而失败，则表示用户尚未登录。停止操作并告诉用户登录：在 CLI 中依次进入 `/plugin` > **bright-data** > **登录**，或在应用中进入 **自定义 > 已安装 > Bright Data > 账户**。不要在其他位置查找这些工具。
- 如果调用或批次中的某一项返回错误，请阅读错误内容并据此处理。如果仍然失败，请明确告诉用户哪个 URL 或搜索失败，并仅根据成功返回的内容回答。
- 如果页面被截断，并且返回的文本中没有答案，请使用相同的 `url` 和 `format`，再加上其 `next` 字段中的 `snapshot_id` 和 `start`，调用 `web_fetch`。

## 回答

- 根据返回的文本回答，并注明答案来源的 URL。
- 如果已读取页面，但其中不包含用户询问的内容，请如实说明，不要猜测。
- 按返回顺序列出搜索结果，并为每项结果提供标题和页面自身的地址。
