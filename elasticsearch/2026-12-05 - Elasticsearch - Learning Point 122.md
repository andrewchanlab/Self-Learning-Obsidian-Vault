---
title: "2026-12-05 - Elasticsearch - Learning Point 122"
tags:
  - learning
  - elasticsearch
created: 2026-12-05
---

# Indexing from a Database: The Sync Problem Nobody Warns You About

## English

Almost every real Elasticsearch deployment starts the same way: you already have a relational database, and you want to search it. The naive plan is to run a SELECT and bulk-index the rows. That works once. The hard part is the second day, the second month, the moment a row is updated, deleted, or inserted while your job is not looking. Elasticsearch does not read your database. It holds a copy, and that copy drifts. This drift is called the sync problem, and it is the single most common reason search results seem 'wrong' in production.

There are three broad patterns, and they trade off differently. The first is dual writes: the application writes to the database and to Elasticsearch in the same request handler. It is simple but fragile. If the Elasticsearch call times out after the database commit succeeds, you have silently lost the update forever. If you write to Elasticsearch first and the database fails, you have indexed a document that does not exist. There is no transaction spanning the two systems, so dual writes are always best-effort, and you must treat them that way.

The second pattern is a change-data-capture (CDC) pipeline. A tool tails the database's write-ahead log or binlog — Postgres logical replication, MySQL binlog, or a managed connector — and turns every committed change into an event that is pushed into Elasticsearch. This is far more robust because the database itself is the source of truth and the log is ordered and durable. You can replay it. The cost is operational: another moving part, another thing to monitor, and the need to handle the ordering of events for the same document.

The third pattern is scheduled reindexing: a job runs every N minutes, queries rows updated since the last watermark, and bulk-indexes them. It is the easiest to build, but it has a lag equal to the interval, and it depends on the table having a reliable updated_at column. Deletes are the classic trap, because a deleted row simply stops appearing in the query, so the search index never learns it is gone. The usual fix is soft deletes: mark the row deleted, let the sync job see it, and have the job issue a delete to Elasticsearch.

Whichever pattern you choose, the discipline that saves you is idempotency. Every write to Elasticsearch should be safe to apply twice, because retries, replays and overlapping jobs will apply things twice. Using the database's primary key as the Elasticsearch _id makes this natural: indexing the same document again just overwrites it. Pair that with a version field or a monotonic updated_at, and you can drop out-of-order events instead of letting an old version overwrite a new one. Finally, build a reconciliation job. Count rows in the source, count documents in the index, and alert when the numbers diverge. Drift is not a bug you fix once; it is a property you monitor.

## 中文

幾乎每個真實的 Elasticsearch 部署都係咁開始：你已經有一個關聯式資料庫，而你想喺上面做搜尋。最天真嘅計劃就係跑一個 SELECT，然後 bulk index 啲 row。第一次做係得嘅。難嘅係第二日、第二個月，係某一行喺你個 job 唔為意嘅時候被更新、刪除或者插入嘅嗰一刻。Elasticsearch 唔會讀你個資料庫。佢揸住嘅係一份副本，而呢份副本會漂移。呢種漂移叫做同步問題（sync problem），亦係生產環境入面搜尋結果睇落「錯咗」最常見嘅原因。

大致上有三種模式，各有唔同取捨。第一種係雙寫（dual write）：應用程式喺同一個 request handler 入面，同時寫入資料庫同 Elasticsearch。聽落簡單，但好脆弱。如果資料庫 commit 成功之後 Elasticsearch 嗰個 call timeout，你就無聲無息咁永遠失去咗嗰個更新。如果你先寫 Elasticsearch 而資料庫失敗，你就 index 咗一份根本唔存在嘅 document。兩個系統之間冇 transaction 橫跨，所以雙寫永遠都係 best-effort，你必須當佢係咁嚟處理。

第二種模式係變更資料擷取（change-data-capture，CDC）管道。有個工具會 tail 資料庫嘅 write-ahead log 或者 binlog——Postgres 嘅 logical replication、MySQL 嘅 binlog，或者託管嘅 connector——將每一個已 commit 嘅變更變成一個事件，推入 Elasticsearch。呢個做法穩健得多，因為資料庫本身就係真相來源（source of truth），而個 log 係有次序同持久嘅。你可以重播佢。代價係營運上嘅：多一個活動部件、多一樣要監控嘅嘢，仲要處理同一個 document 嘅事件次序問題。

第三種模式係排程重建索引（scheduled reindexing）：有個 job 每 N 分鐘跑一次，查詢自上次水位（watermark）以來被更新嘅 row，然後 bulk index 佢哋。呢個最容易起，但佢有個等於間隔時間嘅延遲，而且依賴張表有一個可靠嘅 updated_at 欄位。刪除係經典陷阱，因為被刪咗嘅 row 只會喺查詢入面唔再出現，所以搜尋索引永遠唔會知道佢冇咗。通常嘅解法係軟刪除（soft delete）：將 row 標記為已刪除，等同步 job 見到佢，再由個 job 向 Elasticsearch 發出 delete。

無論你揀邊種模式，救到你嘅紀律就係冪等性（idempotency）。每一次寫入 Elasticsearch 都應該可以安全咁應用兩次，因為重試、重播同重疊嘅 job 都會將嘢應用兩次。用資料庫嘅主鍵做 Elasticsearch 嘅 _id 就令呢件事好自然：再 index 同一份 document 只係覆寫佢。再配一個 version 欄位或者單調遞增嘅 updated_at，你就可以丟棄次序錯亂嘅事件，而唔係俾舊版本覆寫新版本。最後，起一個對帳（reconciliation）job。數下來源有幾多 row、index 有幾多 document，當數字有分歧就 alert。漂移唔係你修一次就完嘅 bug；佢係你要持續監控嘅一個性質。

## Key Takeaway

Elasticsearch holds a copy of your data, not the truth — so the real engineering problem is keeping that copy honest through idempotent writes, ordered change streams, and a reconciliation job that notices when it drifts.

## Related Concepts
- Change Data Capture
- Idempotent Indexing

## Diagram
```mermaid
flowchart TD
    DB[Relational Database] --> NAIVE[Naive SELECT and Bulk Index]
    NAIVE --> COPY[Elasticsearch Copy]
    COPY --> DRIFT[Copy Drifts from Database]
    DRIFT --> DUAL[Dual Writes]
    DRIFT --> CDC[Change Data Capture]
    DRIFT --> REINDEX[Scheduled Reindexing]
    DUAL --> LOSS[Silent Lost Updates]
    CDC --> REPLAY[Ordered Durable Log]
```
