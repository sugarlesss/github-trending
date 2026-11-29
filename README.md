# GitHub Trending 快照

这个仓库保存 [GitHub Trending](https://github.com/trending) 公开页面的每日快照，用来记录当时页面上出现的仓库。目前只采集全部语言。

每天会各保存一份：

- `daily`：最近 24 小时
- `weekly`：最近 7 天
- `monthly`：最近 30 天

这三个都是滚动窗口，不是自然周或自然月。因此每一天都会同时抓取 daily、weekly 和 monthly，而不是只在周一或月初抓取。

## 目录

```text
YYYY/
  daily/YYYY-MM-DD.md
  weekly/YYYY-MM-DD.md
  monthly/YYYY-MM-DD.md
```

例如：

```text
2026/daily/2026-11-29.md
2026/weekly/2026-11-29.md
2026/monthly/2026-11-29.md
```

文件名使用 `YYYY-MM-DD.md`。日期按 Asia/Shanghai（UTC+8）的日历日计算。同一天只抓取一次时，文件名里不写具体时刻。抓取时间写在文件开头 YAML front matter 的 `captured_at` 字段中，格式为带 `+08:00` 的 ISO-8601 时间。

## 语言范围

目前只采集全部语言：请求不带 `language` 参数，快照里的 `language` 为 `all`。之后如果按编程语言分别采集，可以再增加语言子目录，现有的全部语言快照保持不变。

## 如何阅读一份快照

每个快照文件以 YAML front matter 开头，至少包含这些字段：

- `captured_at`：本次抓取的时间（Asia/Shanghai）
- `since`：`daily`、`weekly` 或 `monthly`
- `language`：目前为 `all`
- `source`：本次抓取的页面 URL

front matter 之后是一张表。每一行是该页面上的一个仓库，顺序与页面一致：

| 列 | 含义 |
| --- | --- |
| Rank | 页面上的名次，从 1 开始 |
| Repository | `owner/name`，链接到该 GitHub 仓库 |
| Description | 页面上的简介；页面没有则留空 |
| Language | 主要编程语言；页面没有则留空 |
| Stars | 页面上显示的 star 总数；页面没有则留空 |
| Stars today / Stars this week / Stars this month | 对应滚动窗口内新增的 star；页面没有则留空 |

表里的名称和数字都来自当次页面。赞助页（`/sponsors/...`）以及其他非仓库链接不会被记成仓库。
