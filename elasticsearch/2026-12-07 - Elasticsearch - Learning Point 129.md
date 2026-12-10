---
title: "2026-12-07 - Elasticsearch - Learning Point 129"
tags:
  - learning
  - elasticsearch
created: 2026-12-07
---

# Partial Failures and `allow_partial_search_results`: What a Response Really Tells You

## English

A search response can arrive with HTTP 200 and still be incomplete. Elasticsearch returns results from whatever shards answered in time and silently omits the ones that failed or timed out, unless you look for the evidence. The `_shards` object in every response carries `total`, `successful`, `skipped`, and `failed` counts, plus a `failures` array with the reason for each failure. If `successful` is less than `total` and `failed` is greater than zero, the hits you see are a partial view — the ranking is computed over fewer documents than you think.

By default, `allow_partial_search_results` is `true`, which means the coordinating node will return a partial result set rather than fail the whole request. This is convenient for dashboards but dangerous for anything that must be exact, like a reconciliation job or a count used for billing. Setting `allow_partial_search_results=false` (either as a request parameter or a cluster-level default) turns partial results into a hard failure, which forces you to notice when shards are unavailable.

A related signal is `timed_out` at the top of the response. This flag is `true` when the query phase exceeded the `timeout` you set (or the default), and the coordinator stopped waiting for slow shards. Note the subtlety: the shards that did respond may have returned complete results for their own slice, but the overall result is still partial because some shards never contributed. The `took` field tells you how long the coordinator waited, which is not the same as how long the slowest shard actually needed.

Shard failures fall into recognisable patterns. A `CircuitBreakingException` means a shard refused to allocate memory for the query. A `SearchContextMissingException` usually means the scroll or point-in-time expired mid-iteration. A `NodeDisconnectedException` means a node dropped out during the request. Each of these tells you something different about the cluster's state, and treating them all as "the search failed" hides the real problem. Logging the `failures` array verbatim is often the fastest way to diagnose a flaky query.

In practice, the discipline is to treat every search response as a report with a confidence level. Check `_shards.failed` before trusting an aggregation total. Check `timed_out` before trusting a hit count. And decide per use case whether partial results are acceptable: for a user-facing search box, yes; for a nightly report that feeds a decision, absolutely not. The API gives you the information — the mistake is assuming a 200 means everything worked.

## 中文

一個搜尋回應可以係 HTTP 200，但內容其實唔完整。Elasticsearch 會回傳所有及時回應嘅分片嘅結果，而靜靜雞漏掉失敗或者逾時嘅分片——除非你主動去搵證據。每個回應入面嘅 `_shards` 物件都帶有 `total`、`successful`、`skipped`、`failed` 幾個數目，仲有一個 `failures` 陣列，列出每個失敗嘅原因。如果 `successful` 少過 `total`，而 `failed` 大過零，你見到嘅命中就只係局部畫面——排名係喺比你想象中少嘅文件上面計出嚟嘅。

預設情況下 `allow_partial_search_results` 係 `true`，即係協調節點會回傳局部結果，而唔係令整個請求失敗。對儀表板嚟講好方便，但對任何要求精確嘅工作——例如對帳任務、或者用嚟計費嘅計數——就好危險。將 `allow_partial_search_results` 設做 `false`（可以係請求參數，亦可以係叢集層面嘅預設），就會令局部結果變成硬性失敗，逼你正視有分片唔可用嘅情況。

另一個相關訊號係回應頂部嘅 `timed_out`。當查詢階段超過你設定嘅 `timeout`（或者預設值），協調節點就唔再等慢嘅分片，呢個旗標就會係 `true`。要留意箇中微妙之處：有回應嘅分片可能已經為佢自己嗰份回傳完整結果，但整體結果仍然係局部嘅，因為有啲分片完全冇貢獻。`took` 欄位話你知協調節點等咗幾耐，但呢個唔等於最慢嗰個分片實際需要幾耐。

分片失敗有幾種可辨認嘅模式。`CircuitBreakingException` 代表某個分片拒絕為查詢配置記憶體。`SearchContextMissingException` 通常代表 scroll 或者 point-in-time 喺迭代途中過期。`NodeDisconnectedException` 代表有節點喺請求期間掉咗線。每一種都反映叢集狀態嘅唔同面向，將佢哋一律當成「搜尋失敗」就會遮蓋真正嘅問題。將 `failures` 陣列原封不動咁記錄落嚟，通常係診斷間歇性查詢問題最快嘅方法。

實務上嘅紀律，係將每個搜尋回應當成一份有置信度嘅報告。信任何聚合總數之前，先檢查 `_shards.failed`。信任何命中數之前，先檢查 `timed_out`。然後按使用場景決定局部結果可唔可以接受：對用戶介面嘅搜尋框，可以；對餵養決策嘅夜間報表，絕對唔可以。API 已經俾咗你所需嘅資訊——錯誤係在於假設 200 就代表一切正常。

## Key Takeaway

A 200 response from Elasticsearch can still be partial, so always inspect `_shards.failed` and `timed_out` before trusting hits or aggregation totals.

## Related Concepts
- Reading failures honestly: partial results and shard-level errors
- The `_shards` object in search responses

## Diagram
```mermaid
flowchart TD
    A[Search Request] --> B[Coordinating Node]
    B --> C[Query Shards]
    C --> D{All Shards OK}
    D -->|yes| E[Full Results]
    D -->|no| F{allow_partial_search_results}
    F -->|true| G[Partial Results HTTP 200]
    F -->|false| H[Hard Failure]
```
