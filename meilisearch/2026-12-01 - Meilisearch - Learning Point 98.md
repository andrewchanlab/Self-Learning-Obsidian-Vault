---
title: "2026-12-01 - Meilisearch - Learning Point 98"
tags:
  - learning
  - meilisearch
created: 2026-12-01
---

# Meilisearch's Two-Process Shape: The HTTP Server and the Indexing Engine

## English

It helps to picture a Meilisearch instance as two cooperating halves that share one store. The first half is the HTTP server: it accepts requests, authenticates API keys, parses payloads, and answers searches. The second half is the indexing engine: it takes queued write tasks, tokenises documents, updates the inverted index, and commits changes to disk. Searches are served against whatever committed state currently exists, which is why a search never has to wait for a write to finish. The two halves communicate through the task queue, not through direct calls, and that indirection is the whole reason the system can stay responsive while heavy indexing runs.

This split explains a lot of behaviour that otherwise looks mysterious. When you POST a batch of documents, the HTTP half does almost no work: it validates the payload, assigns a task UID, writes a task record, and returns immediately with a 202-style accepted response. The actual parsing, tokenisation, and index merging happen later, on the engine side, at its own pace. If you fire off a search one millisecond after the write returns, it will not see the new documents, because the search half is still reading the previous committed snapshot. This is not a bug; it is the contract that makes writes non-blocking.

The two halves also have different failure profiles. The HTTP half is mostly stateless and cheap to restart; the indexing half holds the write path and is the part that must be protected from corruption, which is why it uses a transactional embedded store underneath. A crash during indexing should leave you with either the old committed state or the new one, never a half-written index. This is also why snapshots and dumps exist as separate mechanisms: they capture different views of the same underlying store.

A practical consequence is that you can tune them independently. You might give the process more memory so the indexing half can hold more of the index mapped without paging, or you might throttle write throughput so the engine side does not starve searches of CPU. You might also run read-heavy replicas that never receive writes at all, purely for search traffic, while a single writer handles ingestion. None of this requires changing your application code, because the application only ever talks to the HTTP half.

Finally, this mental model clarifies the meaning of the task queue. The queue is not a convenience wrapper around synchronous writes; it is the boundary between the two halves. Every write you send becomes a durable record the engine will eventually consume, and every task status you poll is the engine reporting on its own progress. Once you see the system as a fast read path plus a queued write path sharing one store, most of its behaviour becomes predictable rather than surprising.

## 中文

可以想像一個 Meilisearch 例項是由兩個互相合作的部分組成，它們共用同一個儲存層。第一部分是 HTTP 伺服器：它接收請求、驗證 API 金鑰、解析 payload、回應搜尋。第二部分是索引引擎：它從佇列取出寫入任務、把檔案切詞、更新倒排索引，並把變更提交到磁碟。搜尋是針對「目前已提交的狀態」來服務的，所以搜尋永遠不必等寫入完成。兩半之間是透過任務佇列溝通，而不是直接呼叫，這個間接層正是系統能在繁重索引時仍保持靈敏的原因。

這個切分解釋了很多原本看似神秘的現象。當你 POST 一批檔案，HTTP 那一半幾乎不做任何事：它驗證 payload、指派任務 UID、寫下一筆任務紀錄，然後立刻回傳接受回應。真正的解析、切詞、索引合併是稍後在引擎那一半、依它自己的節奏進行。如果你在寫入回傳後一毫秒就送出搜尋，它看不到新檔案，因為搜尋那一半仍在讀取上一個已提交的快照。這不是 bug，而是讓寫入不阻塞的契約。

兩半的失敗特性也不同。HTTP 那一半大致無狀態、重啟成本低；索引那一半掌握寫入路徑，是最需要防止損壞的部分，所以它底下使用具交易性的嵌入式儲存。索引過程中崩潰，應該讓你得到舊的已提交狀態或新的狀態，而不是寫到一半的索引。這也是快照與 dump 為何是兩套不同機制的原因：它們捕捉同一個底層儲存的不同視角。

實務上的後果是你可分別調校兩半。你可以給行程更多記憶體，讓索引那一半能對映更多索引而不置換；也可以限制寫入吞吐量，避免引擎那一半把 CPU 從搜尋手上搶走。你也可以跑只讀的複本、完全不接收寫入，專門處理搜尋流量，而由單一寫入者處理資料匯入。這些都不需要改動應用程式碼，因為應用程式永遠只跟 HTTP 那一半講話。

最後，這個心智模型釐清了任務佇列的意義。佇列不是同步寫入外面的便利包裝；它是兩半之間的分界。你送出的每一筆寫入都會成為引擎最終會消費的持久紀錄，而你輪詢的每一個任務狀態，都是引擎在回報自己的進度。一旦你把系統看成「快速的讀取路徑」加上「排隊的寫入路徑」共用一個儲存層，它大部分的行為就會變得可預測，而不是令人意外。

## Key Takeaway

Meilisearch is best understood as a fast stateless-ish HTTP read path plus a queued transactional write path sharing one store, and the task queue is the boundary between them.

## Related Concepts
- The Task Queue as the Source of Truth for Writes
- How Meilisearch Stores Data on Disk: LMDB, Memory Mapping, and Persistence

## Diagram
```mermaid
flowchart TD
    Client[Client]
    HTTP[HTTP Server]
    Queue[Task Queue]
    Engine[Indexing Engine]
    Store[Committed Store]
    Snapshot[Snapshots and Dumps]
    Client --> HTTP
    HTTP --> Queue
    HTTP --> Store
    Queue --> Engine
    Engine --> Store
    Store --> Snapshot
    Store --> HTTP
```
