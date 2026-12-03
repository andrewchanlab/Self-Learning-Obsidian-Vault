---
title: "2026-11-28 - Meilisearch - Learning Point 106"
tags:
  - learning
  - meilisearch
created: 2026-11-28
---

# When the Index Lies: Reconciling Search With Your Source of Truth

## English

Every search system eventually drifts from the database it was built from. A user updates their profile, the write succeeds in Postgres, and the search index still shows the old name for a few seconds, or a few hours if something broke. The interesting engineering question is not how to eliminate drift, because you cannot eliminate it entirely in an asynchronous system, but how to detect it, bound it, and recover from it. Treating the search index as a derived cache with a known staleness budget is the mental model that makes this tractable.

The first tool is a monotonic version or timestamp on every document. If each record carries an updated_at or a revision number from the source database, then a reindexing job can compare the index's copy against the source and repair only what differs. Without such a field, reconciliation becomes a full comparison of every document, which is expensive but still sometimes necessary. The version field also lets you make writes idempotent: re-sending the same document is harmless, and out-of-order deliveries can be resolved by keeping the higher version.

The second tool is the task queue as an audit log. Every write to Meilisearch becomes a task with a UID, a status, and an error field if it failed. A background reconciler can scan for tasks that ended in failure and retry them, and can alert when the queue backs up beyond a threshold. This is far more reliable than assuming that a successful HTTP 202 from the write call means the document is searchable, because 202 means accepted, not applied. The distinction between accepted and applied is the single most common source of 'the index is wrong' incidents.

The third tool is a periodic consistency check that samples documents. You do not need to compare everything; you can sample a few hundred documents per hour, fetch them from both the source and the index, and compare a hash of the searchable fields. A rising mismatch rate is an early warning that your write path has a hole, long before users notice. Sampling is cheap, and its statistical power is enough to catch systematic failures even if it misses rare individual ones.

Finally, decide what happens on a mismatch. For a product catalogue, you might prefer to serve slightly stale data rather than no data, so the index wins until reconciliation catches up. For a permissions-sensitive field, you might prefer the opposite: fail closed and hide the result until you are sure. That decision is a product risk decision, not a technical one, and it should be written down. The index is not a liar; it is a mirror with a delay, and good systems know how long the delay is and what they do when it grows.

## 中文

每個搜尋系統最終都會同佢所建基嘅資料庫出現偏差。用戶更新個人資料，寫入 Postgres 成功，但搜尋索引仍然顯示舊名幾秒，如果壞咗嘢就幾個鐘。有趣嘅工程問題唔係點樣消除偏差——喺異步系統入面你根本冇可能完全消除——而係點樣偵測佢、界定佢嘅上限，同埋由佢度復原。將搜尋索引視為一個有已知「過時預算」嘅衍生快取，就係令件事可處理嘅心智模型。

第一個工具係每份文件上面一個單調遞增嘅版本號或者時間戳。如果每條記錄都帶住嚟自來源資料庫嘅 updated_at 或者修訂號，咁一個重建索引嘅工作就可以將索引入面嘅副本同來源比對，只修復有差異嘅部分。冇呢個欄位，對帳就變成要比較每一份文件，好貴，但有時仍然必要。版本欄位亦可以令寫入變成冪等（idempotent）：重送同一份文件無害，而亂序送達可以靠保留較高版本嚟解決。

第二個工具係將任務佇列當作審計日誌。每一次寫入 Meilisearch 都會變成一個有 UID、有狀態、失敗時有 error 欄位嘅任務。一個背景對帳程式可以掃描以失敗告終嘅任務並重試，亦可以喺佇列積壓超過某個門檻時發出警報。呢個遠比假設寫入呼叫回傳 HTTP 202 就代表文件可搜尋可靠得多，因為 202 代表已接受，唔代表已應用。「已接受」同「已應用」之間嘅分別，就係「索引錯咗」事故最常見嘅單一來源。

第三個工具係定期做抽樣一致性檢查。你唔需要比較所有嘢；你可以每小時抽幾百份文件，由來源同索引兩邊攞出嚟，比較可搜尋欄位嘅雜湊值。不匹配率上升就係一個早期警號，話你知寫入路徑有窿，遠早過用戶察覺。抽樣成本低，而佢嘅統計功效足以捉到系統性故障，即使佢漏咗罕見嘅個別問題。

最後，要決定唔匹配嗰陣點做。對於產品目錄，你可能寧願提供稍為過時嘅資料，都好過乜都冇，所以喺對帳追上之前，由索引話事。對於權限敏感嘅欄位，你可能想相反：寧願 fail closed，喺確定之前隱藏個結果。呢個決定係產品風險決定，唔係技術決定，應該寫低。索引唔係講大話；佢係一面有延遲嘅鏡，而好嘅系統知道延遲有幾長，同埋延遲變大嗰陣點做。

## Key Takeaway

Treat the search index as a derived cache with a measured staleness budget, and build detection and reconciliation around the gap between accepted and applied writes.

## Related Concepts
- Task queue as an audit log
- Idempotent document upserts

## Diagram
```mermaid
flowchart TD
    A[Source Write] --> B[Version Field]
    B --> C[Index Write Task]
    C --> D[Task Audit Log]
    D --> E{Task Failed}
    E -->|yes| F[Retry Reconciler]
    E -->|no| G[Sample Check]
    G --> H[Repair Drift]
    F --> H
```
