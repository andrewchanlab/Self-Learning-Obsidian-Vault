---
title: "2026-11-25 - Elasticsearch - Learning Point 92"
tags:
  - learning
  - elasticsearch
created: 2026-11-25
---

# The Date Field and Date Math: Time as a First-Class Type

## English

Dates look like strings when they arrive as JSON, but Elasticsearch stores every date internally as a single signed 64-bit integer counting milliseconds since the Unix epoch (1970-01-01T00:00:00Z). That conversion happens at index time using a `format` — the mapping tells the parser which patterns to accept. If you do not specify one, the default is `strict_date_optional_time||epoch_millis`, meaning "accept optional timestamps that conform to `strict_date_optional_time`, or a raw milliseconds-since-the-epoch number". You can also set a custom pattern like `yyyy-MM-dd HH:mm:ss||epoch_millis`, where the double pipe means "try each format in turn". Once stored as an integer, range queries and date histogram aggregations are just numeric comparisons and bucketing — cheap and exact. (If you need nanosecond resolution, the `date_nanos` field type stores the value as nanoseconds instead of milliseconds.)

The `format` field is a contract, not a suggestion. If a document arrives with a value no listed format can parse, the whole document is rejected with a `mapper_parsing_exception` unless you set `ignore_malformed: true` on the field, which silently drops the bad value and indexes the rest. That flag is a trade: you keep your pipeline flowing but lose the ability to tell, later, which documents had a broken date. A common production pattern is to route suspicious documents to a quarantine index rather than ignore them.

Date math is the second half of the story. Elasticsearch understands expressions like `now-1d/d` (now, minus one day, rounded down to the start of that day) and `2024-01-01||+1M/M` (January 1st 2024 plus one month, rounded to the first of the month). The `||` separates an anchor date from the arithmetic; `/` rounds to a calendar unit. These expressions appear in range queries, in index names for time-based indices (`<logs-{now/d}>`), and in index patterns. The rounding matters enormously: `now-1d` and `now-1d/d` differ by up to 24 hours, and picking the wrong one is a classic source of "my dashboard shows the wrong day" bugs.

Time zones are where people get hurt. A date field has an optional `time_zone` parameter that controls how values without an explicit offset are interpreted — for example `+08:00` for Hong Kong. If a log line says `2024-03-01 09:00:00` and you assume UTC but the source meant local time, every document is shifted by eight hours, and aggregations by day will split events into the wrong buckets. The fix is to be explicit at the source: emit ISO-8601 with an offset, or set `time_zone` in the mapping and document it.

Finally, consider which date fields you actually need. Storing both an event timestamp and an ingestion timestamp is usually worth it — one answers "when did this happen," the other answers "when did we learn about it," and lag analysis needs both. And because dates are integers under the hood, they sort and range-filter extremely well, which is why date-based indices plus a date range filter is such a reliable combination for log data.

## 中文

日期在 JSON 裡看起來像字串，但 Elasticsearch 內部會把每個日期存成一個帶號 64 位元整數，計的是自 Unix 紀元（1970-01-01T00:00:00Z）起的毫秒數。這個轉換在索引時發生，靠的是 mapping 裡的 `format`——它告訴解析器可以接受哪些格式。若你沒有指定，預設是 `strict_date_optional_time||epoch_millis`，意思是「接受符合 `strict_date_optional_time` 的可選時間戳，或原始的自紀元毫秒數」。你也可以自訂格式，例如 `yyyy-MM-dd HH:mm:ss||epoch_millis`，其中雙直線代表「依次嘗試每個格式」。一旦存成整數，範圍查詢和日期直方圖聚合就只是數值比較與分桶——便宜又精確。（若你需要奈秒精度，`date_nanos` 欄位型別會以奈秒而非毫秒儲存。）

`format` 是一份契約，不是建議。如果某份文件帶著任何列出的格式都解析不了的值進來，整份文件會被拒絕，拋出 `mapper_parsing_exception`——除非你在該欄位設 `ignore_malformed: true`，那會默默丟掉壞值、繼續索引其餘部分。這個旗標是一筆交易：管線得以繼續流動，但你事後就無法分辨哪些文件曾帶著壞日期。常見的生產做法是把可疑文件路由到隔離索引，而不是直接忽略。

日期數學是故事的另一半。Elasticsearch 看得懂像 `now-1d/d`（現在減一天，再向下取整到那一天的開始）和 `2024-01-01||+1M/M`（2024 年 1 月 1 日加一個月，再取整到該月第一天）這樣的表達式。`||` 分隔錨點日期與算術；`/` 代表按日曆單位取整。這些表達式會出現在範圍查詢、時間型索引的名稱（`<logs-{now/d}>`）以及索引模式裡。取整的影響極大：`now-1d` 和 `now-1d/d` 可以相差足足 24 小時，選錯就是「我的儀表板顯示錯日子」這類經典 bug 的來源。

時區是最容易出事的地方。日期欄位有個可選的 `time_zone` 參數，控制不帶偏移量的值該如何解讀——例如香港用 `+08:00`。如果一行日誌寫著 `2024-03-01 09:00:00`，你假設是 UTC 但來源其實是本地時間，每份文件都會偏移八小時，按日聚合就會把事件分到錯的桶裡。解法是在源頭講清楚：輸出帶偏移量的 ISO-8601，或者在 mapping 裡設 `time_zone` 並寫進文件。

最後，想想你真正需要哪些日期欄位。同時存事件時間戳和攝入時間戳通常值得——一個回答「事情何時發生」，另一個回答「我們何時得知」，而延遲分析兩者都要。而且因為日期底層是整數，排序和範圍過濾都極有效率，這就是為何「按日期分索引」加「日期範圍過濾」對日誌資料是如此可靠的組合。

## Key Takeaway

Dates are stored as epoch milliseconds, so the format string and time zone you declare in the mapping decide whether your data is exact or silently shifted.

## Related Concepts
- Mapping and Data Types
- Index Lifecycle Management

## Diagram
```mermaid
flowchart TD
    A[JSON date string] --> B[Mapping format list]
    B --> C{Parse succeeds}
    C -->|yes| D[Store as 64 bit epoch millis]
    C -->|no| E{ignore malformed}
    E -->|true| F[Drop value keep document]
    E -->|false| G[Reject document]
    D --> H[Range queries and date histograms]
    H --> I[Date math now minus 1d rounded]
```
