---
title: "2026-11-22 - Elasticsearch - Learning Point 84"
tags:
  - learning
  - elasticsearch
created: 2026-11-22
---

# Indexing a Stream of Events: Idempotency, Updates, and the Upsert Pattern

## English

When you feed Elasticsearch from a message queue, a log shipper, or an application that retries on failure, you quickly discover a fact that surprises many newcomers: Elasticsearch has no built-in deduplication. If your pipeline delivers the same event twice, you get two documents — unless you have designed for it. The tool that saves you is the document ID. Every document lives at `_index/_id`, and indexing to an ID that already exists replaces the document (internally a delete-plus-insert, because segments are immutable). That means the simplest idempotency strategy is to derive `_id` deterministically from your event — a user ID, an order number, a hash of the payload — rather than letting Elasticsearch auto-generate one.

But there is a subtlety: a full replace is not always what you want. Suppose a user updates their shipping address. If you re-index the whole user document, you need the full current state at hand — which means reading it first, or trusting that your upstream system has it. If instead you only receive a partial update (just the changed fields), you need a different tool: the `_update` API. It supports a `doc` parameter that merges fields into the existing document, and a `script` parameter for more complex transformations. Under the hood it still does a full reindex of the document, but it fetches the current `_source`, applies the change in memory, and writes the result — so you avoid the read-modify-write race on the client side.

The most powerful pattern is the upsert: `_update` with both `doc` and `doc_as_upsert: true`, or a `scripted_upsert`. This means 'if the document exists, apply this partial change; if it does not, create it with this content.' It is the workhorse of event-driven indexing because it lets you write a single code path that handles both first-seen and subsequent events. A common example is a counter: an event arrives saying 'user X performed action Y', and you want to increment a `count` field. A scripted upsert with `ctx._source.count = (ctx._source.count ?: 0) + 1` handles both the first event and every subsequent one without a race.

Concurrency is the other half of the story. Two writers updating the same document can silently overwrite each other. Elasticsearch exposes optimistic concurrency control through the `if_seq_no` and `if_primary_term` parameters, which are the only version-related query parameters the update API accepts. If you supply them and the document has changed since you read it, the write fails with a version conflict and you decide what to do — retry, merge, or discard. This is essentially compare-and-swap for documents. Ignoring it means your 'last write wins' strategy is actually 'whichever request hits the primary shard last wins', which is rarely what you want.

Putting it together: the robust pattern is (1) derive `_id` deterministically, (2) use upsert with scripts for partial updates and counters, (3) pass `if_seq_no`/`if_primary_term` when you have read-then-write semantics, and (4) handle version conflicts explicitly in your client code rather than retrying blindly. This is more work than a naive bulk load, but it turns a stream of events into a coherent state machine instead of a pile of duplicates.

## 中文

當你從訊息佇列、日誌搬運器，或會重試失敗的應用程式把資料餵進 Elasticsearch 時，很快會發現一件讓不少新手意外的事實：Elasticsearch 沒有內建去重。若你的管線把同一個事件送兩次，你就會得到兩份檔案——除非你事先設計過。救你的工具是檔案 ID。每份檔案都住在 `_index/_id`，而寫入一個已存在的 ID 會取代該檔案（內部是刪除加插入，因為 segment 是不可變的）。這意味著最簡單的冪等策略，是從你的事件決定性地推匯出 `_id`——例如使用者 ID、訂單編號、內容的雜湊——而不是讓 Elasticsearch 自動產生。

但有個微妙之處：整份取代不見得是你想要的。假設使用者更新了收件地址。若你重新索引整份使用者檔案，你手上就得有完整的當前狀態——也就是說你得先讀一次，或信任上游系統有。若你只收到部分更新（只有改動的欄位），你需要另一個工具：`_update` API。它支援 `doc` 引數把欄位合併進現有檔案，也支援 `script` 引數做更複雜的轉換。底層它仍會重新索引整份檔案，但它會先取出目前的 `_source`、在記憶體中套用變更、再寫回結果——於是你在客戶端避開了讀-改-寫的競態。

最強大的模式是 upsert：`_update` 同時帶 `doc` 與 `doc_as_upsert: true`，或使用 `scripted_upsert`。意思是「若檔案存在就套用這個部分變更；若不存在就用這份內容建立它」。它是事件驅動索引的主力，因為它讓你用同一條程式路徑同時處理首次出現與後續事件。常見例子是計數器：一個事件送來說「使用者 X 執行了動作 Y」，你想把 `count` 欄位加一。用 `ctx._source.count = (ctx._source.count ?: 0) + 1` 的 scripted upsert，就能在沒有競態的情況下同時處理第一個事件與之後每一個。

併發是故事的另外一半。兩個寫入者更新同一份檔案，可能無聲地互相覆蓋。Elasticsearch 透過 `if_seq_no` 與 `if_primary_term` 引數提供樂觀併發控制，而這兩個是 update API 唯一接受嘅版本相關查詢參數。若你帶上它們，而檔案自你讀取後已改變，寫入就會以版本衝突失敗，由你決定怎麼辦——重試、合併，或丟棄。這本質上是檔案的 compare-and-swap。忽略它，你的「後寫入勝」策略其實是「哪個請求最後打到主分片就贏」，這幾乎不是你想要的。

綜合起來：穩健的模式是（1）決定性地推導 `_id`，（2）對部分更新與計數器使用帶 script 的 upsert，（3）在讀後寫的情境帶 `if_seq_no`／`if_primary_term`，（4）在客戶端明確處理版本衝突，而不是盲目重試。這比天真地 bulk 載入更費工，但它把一串事件變成一致的狀態機，而不是一堆重複。

## Key Takeaway

Idempotent event ingestion hinges on deterministic _id, upsert-with-script for partial changes, and explicit optimistic concurrency — otherwise retries silently become duplicates.

## Related Concepts
- Document Updates Are Really Deletes and Inserts: The Immutability Rule
- Document Versioning and Optimistic Concurrency: When Two Writers Collide

## Diagram
```mermaid
flowchart TD
    A[Incoming Event] --> B[Derive Document ID]
    B --> C{Document Exists}
    C -->|No| D[Create Document]
    C -->|Yes| E{Full or Partial}
    E -->|Full| F[Replace Document]
    E -->|Partial| G[Update API Merge]
    G --> H[Upsert Pattern]
    D --> H
    F --> H
```
