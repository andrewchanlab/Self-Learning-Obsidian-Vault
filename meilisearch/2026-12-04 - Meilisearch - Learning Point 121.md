---
title: "2026-12-04 - Meilisearch - Learning Point 121"
tags:
  - learning
  - meilisearch
created: 2026-12-04
---

# When Search Must Be Consistent: Read-Your-Writes, Task Waiting, and the UX of Eventual Visibility

## English

Meilisearch writes are asynchronous. When you POST a document, you get back a task identifier immediately, and the document becomes searchable only after the indexing engine has processed that task. Most of the time the gap is milliseconds and nobody notices. But there is a class of user flows where the gap is visible and wrong: a user creates a record in your app, is redirected to a list page, and their new record is missing from the search results. The user concludes the save failed. This is the read-your-writes problem, and it is the single most common source of "search is broken" bug reports in systems built on asynchronous indexes.

The naive fix is to sleep for a fixed interval after every write. This is bad for two reasons: it is either too short (and fails under load, exactly when it matters most) or too long (and adds latency to every write for a problem that usually does not exist). The correct fix is to use the task identifier. Every write returns a task uid, and Meilisearch exposes an endpoint to wait for a specific task to reach a terminal state (succeeded or failed). Waiting on the task is deterministic: you block exactly until the write is visible, no more, no less. In a request handler, the pattern is: submit the write, capture the task uid, and if the user is about to be shown a view that depends on search, wait for that task before responding.

Waiting on every write is still a trade-off. If your indexing pipeline is backed up — a bulk import is running, or a large settings change is queued — a single write can wait behind hundreds of others, and your request handler will hang. The pragmatic pattern is to wait with a timeout: wait up to a few hundred milliseconds, and if the task has not completed, respond anyway. The user sees their record because you also read it from your primary database, and the search index catches up moments later. This gives correct behaviour in the common case and graceful degradation in the overloaded case, instead of a hard dependency on index freshness.

There is a deeper design question underneath: which reads should be served by search at all? Search is a discovery surface, not a source of truth. A detail page for a record the user just created should be served by your primary database, keyed by id, with no dependency on the index. A list page filtered by the user's own recent activity is a grey area — it feels like search, but the user's expectation of immediate visibility is strong. The cleanest architecture is to keep a small, fast, authoritative path for "my own recent things" and let search handle the exploratory queries where a few hundred milliseconds of staleness is invisible and harmless.

Finally, consider what the user is told. If a write is queued and the UI shows the record optimistically, the record should be visibly marked as pending until the task succeeds, and the failure case must be handled — a task can fail permanently (a malformed document, a primary key conflict), and a UI that optimistically shows success will then lie indefinitely. Expose the task state in your own domain model, not just in the search client. The engine gives you the primitive (task status); the discipline of mapping that primitive onto user-visible state is what separates a search feature that feels solid from one that generates a steady trickle of confused support tickets.

## 中文

Meilisearch 嘅寫入係非同步嘅。當你 POST 一份文件，你會即刻收到一個任務識別碼，而文件要等到索引引擎處理完嗰個任務之後先會變得可搜尋。大部分時間個差距係幾毫秒，冇人會察覺。但有一類用戶流程，個差距係可見而且錯嘅：用戶喺你嘅 app 建立一筆記錄、被重定向去列表頁、然後佢嗰筆新記錄喺搜尋結果入面唔見咗。用戶就會結論話儲存失敗咗。呢個就係 read-your-writes 問題，亦係建基於非同步索引嘅系統入面「搜尋壞咗」bug report 最常見嘅單一來源。

天真嘅修法係每次寫入之後固定 sleep 一段時間。呢個做法差有兩個原因：一係太短（喺負載之下會失敗，而正正係最需要佢嘅時候），一係太長（為一個通常唔存在嘅問題，令每次寫入都加延遲）。正確嘅修法係用任務識別碼。每次寫入都會回傳一個 task uid，而 Meilisearch 提供一個 endpoint 去等待某個任務到達終止狀態（succeeded 或 failed）。等任務係確定性嘅：你會準確阻塞到寫入可見為止，唔會多亦唔會少。喺 request handler 入面，模式係：提交寫入、記低 task uid，如果用戶即將睇到一個依賴搜尋嘅畫面，就喺回應之前等嗰個任務。

不過每次寫入都等仍然係一個取捨。如果你嘅索引管道塞住咗 —— 例如有個批量匯入跑緊，或者有個大型設定改動排緊隊 —— 單一寫入可以排喺幾百個後面，而你嘅 request handler 就會卡住。務實嘅模式係帶超時咁等：最多等幾百毫秒，如果任務未完成就照樣回應。用戶會見到佢嗰筆記錄，因為你同時由主資料庫讀取；而搜尋索引會喺片刻之後追上。呢個喺常見情況下行為正確，喺超載情況下優雅降級，而唔係硬性依賴索引新鮮度。

底下有個更深嘅設計問題：邊啲讀取應該由搜尋服務？搜尋係一個探索介面，唔係真相來源。用戶啱啱建立嗰筆記錄嘅詳情頁，應該由你嘅主資料庫按 id 提供，唔應該依賴索引。按用戶自己最近活動過濾嘅列表頁係灰色地帶 —— 佢感覺好似搜尋，但用戶對即時可見性嘅期望好強。最乾淨嘅架構係為「我自己最近嘅嘢」保留一條細、快、權威嘅路徑，並讓搜尋處理探索性查詢 —— 喺嗰度，幾百毫秒嘅陳舊係隱形而且無害嘅。

最後，考慮你話畀用戶知啲乜。如果寫入排緊隊而 UI 樂觀咁顯示記錄，記錄就應該清楚標記為待處理，直到任務成功為止；而失敗情況必須處理 —— 任務可以永久失敗（格式錯誤嘅文件、主鍵衝突），一個樂觀顯示成功嘅 UI 就會無限咁講大話。喺你自己嘅領域模型入面暴露任務狀態，而唔係只喺搜尋 client 入面。引擎畀你個原語（任務狀態）；將呢個原語映射到用戶可見狀態嘅紀律，正正就係令一個搜尋功能感覺穩陣、定係令佢產生源源不絕困惑支援工單嘅分水嶺。

## Key Takeaway

Treat task uids as the contract for visibility: wait on them with a timeout where read-your-writes matters, and keep authoritative reads on your primary database.

## Related Concepts
- Asynchronous task queue semantics
- Read-your-writes consistency

## Diagram
```mermaid
flowchart TD
    A[User submits write] --> B[Meilisearch returns task uid]
    B --> C{Does view depend on search}
    C -->|No| D[Respond immediately]
    C -->|Yes| E[Wait on task uid with timeout]
    E --> F{Task finished in time}
    F -->|Yes| G[Respond with fresh results]
    F -->|No| H[Respond anyway with fallback]
```
