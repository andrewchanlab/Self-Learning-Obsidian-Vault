---
title: "2026-11-20 - Elasticsearch - Learning Point 78"
tags:
  - learning
  - elasticsearch
created: 2026-11-20
---

# Document Versioning and Optimistic Concurrency: When Two Writers Collide

## English

Elasticsearch assigns every document an internal version number that increments on each change. This is not just bookkeeping — it is the foundation of optimistic concurrency control, a technique for preventing one writer from silently overwriting another's work. When you update a document, you can supply an `if_seq_no` and `if_primary_term` pair — the only version-related query parameters the update API accepts — and the write only succeeds if the document is still at that sequence number and primary term. If another process changed it in the meantime, you get a version conflict error instead of a lost update.

Why does this matter? Picture two services both reading a user profile, each modifying a different field, and each writing back the whole document. Without version checks, the second write clobbers the first, and one service's change vanishes. This is the classic lost-update problem familiar from any database. Elasticsearch handles single-document partial updates with a merge internally, which mitigates the issue for `_update` calls on the same document, but the moment your logic reads, computes, and writes back, you need the version check to be safe.

A crucial caveat: version numbers are per-document and per-shard, and they reset when a document is deleted and recreated, or when the index is reindexed. They are not a global sequence and should not be treated as an event ordering or a change-data-capture mechanism. For that you want a dedicated sequence field you control, or an external versioning scheme where the version is supplied by your own system.

The `if_seq_no` and `if_primary_term` pair deserves explanation. The sequence number increments on every operation on the primary shard, and the primary term identifies which primary was in charge — it changes when a new primary is elected after a failover. Requiring both means a write that was retried against a stale primary after a network partition cannot accidentally succeed. This is a small but genuinely important detail for anyone building systems that must survive failures without corrupting data.

In practice, optimistic concurrency is a retry loop: read the document with its version, compute the new state, attempt the write with the version condition, and if it conflicts, re-read and try again. This is cheaper than locking for read-mostly workloads, and it fails loudly instead of silently. The lesson is that concurrency safety in a distributed store is not automatic — it is a contract you opt into by supplying the version you expect.

## 中文

Elasticsearch 會為每份文件指派一個內部版本號，每次變更就遞增。這不只是記錄，而是樂觀並行控制（optimistic concurrency control）的基礎——一種防止某個寫入者悄悄覆蓋另一個寫入者成果的技術。更新文件時，你可以提供 `if_seq_no` 與 `if_primary_term` 這一對參數——它們是 update API 唯一接受嘅版本相關查詢參數——只有當文件仍處於該序號與主分片任期時，寫入才會成功。如果期間有另一個程序改動過它，你會收到版本衝突錯誤，而不是一次無聲的更新遺失。

為何重要？想像兩個服務同時讀取同一份使用者設定檔，各自修改不同欄位，然後各自把整份文件寫回。沒有版本檢查的話，第二次寫入會覆蓋第一次，其中一個服務的變更就此消失。這是任何資料庫都熟悉的經典「更新遺失」問題。Elasticsearch 對單一文件的部分更新會在內部做合併，這對同一文件上的 `_update` 呼叫有緩解作用；但一旦你的邏輯是「讀取、計算、寫回」，你就需要版本檢查才安全。

一個關鍵注意事項：版本號是「每文件、每分片」的，當文件被刪除再重建，或索引被重建（reindex）時就會重置。它不是全域序列，不應被當成事件排序或變更資料擷取（change data capture）機制。要達到那個目的，你應該用自己控制的專用序列欄位，或採用外部版本方案，由你自己的系統提供版本號。

`if_seq_no` 與 `if_primary_term` 這一對值得解釋。序號（sequence number）在主分片上每次操作都會遞增；主任期（primary term）則標示哪個主分片在當家——當故障轉移後選出新主分片，它就會改變。要求兩者同時符合，意味著一次在網路分區後對「過期主分片」重試的寫入，不會意外成功。對任何要承受故障又不汙染資料的系統來說，這是一個小而真正重要的細節。

實務上，樂觀並行就是一個重試迴圈：連同版本讀取文件、計算新狀態、帶著版本條件嘗試寫入，若衝突就重新讀取再試。對讀多寫少的工作負載，這比鎖便宜，而且會大聲失敗而不是無聲失敗。教訓是：分散式儲存中的並行安全不是自動的——它是一份你透過提供預期版本來選擇加入的契約。

## Key Takeaway

Version conditions (`if_seq_no` with `if_primary_term`) let writers detect conflicting updates and retry, turning silent data loss into an explicit, recoverable conflict.

## Related Concepts
- Document updates are deletes and inserts
- Bulk API partial failures and retries

## Diagram
```mermaid
flowchart TD
    A[Read Document] --> B[Get Seq No and Primary Term]
    B --> C[Modify Document]
    C --> D[Write with if seq no and if primary term]
    D --> E{Version Matches}
    E -->|Yes| F[Write Succeeds]
    E -->|No| G[Version Conflict]
    G --> A
```
