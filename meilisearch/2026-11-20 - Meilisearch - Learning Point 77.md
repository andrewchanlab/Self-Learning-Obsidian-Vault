---
title: "2026-11-20 - Meilisearch - Learning Point 77"
tags:
  - learning
  - meilisearch
created: 2026-11-20
---

# The Engine Behind the Speed: Rust, LMDB, and Why Meilisearch Feels Instant

## English

Meilisearch is written in Rust, a systems programming language whose defining promise is memory safety without a garbage collector. That matters for a search engine because a garbage collector periodically pauses the program to reclaim memory, and those pauses are exactly what you feel as a stutter in a search-as-you-type interface. Rust's ownership model enforces memory correctness at compile time instead, so the running process has no collection pauses to hide. The language choice is not just marketing: it also gives the engine predictable performance characteristics and lets it expose safe concurrency, which is why a single Meilisearch instance can serve many concurrent queries without a thread pool blowing up under load.

The storage layer is LMDB, a memory-mapped key-value store. Memory mapping means the operating system maps the database file directly into the process's address space, so reading a record is essentially reading memory; the OS page cache does the heavy lifting and the engine does not copy data into its own buffers. LMDB is also a B+tree store with single-writer, multi-reader semantics: many readers proceed concurrently against a consistent snapshot, while exactly one writer commits at a time. This is a large part of why reads stay fast while writes queue up, and it explains the asynchronous task model where a write returns a task ID rather than a finished result.

On top of that storage sits the inverted index: a dictionary mapping each token to the list of documents containing it, plus positional information. When you type a query, the engine intersects and unions those posting lists rather than scanning documents. Prefix search is cheap because Meilisearch keeps its vocabulary in finite state transducers (FSTs) — one for all indexed words and another for the most frequent prefixes — so matching every term that starts with the characters typed so far is a traversal of an automaton rather than a document scan. That is the mechanical reason results appear before you finish a word.

The overall shape is therefore: Rust for predictable, pause-free execution; LMDB for durable, memory-mapped storage with snapshot reads; and an inverted index for sub-linear candidate lookup. None of these pieces is exotic on its own, but the combination is what produces the characteristic feel of instant results. Understanding the stack also tells you where the limits are: writes serialise through one writer, disk I/O and page cache pressure affect cold-start latency, and RAM is effectively a cache for the memory-mapped files rather than a separate in-memory database.

A useful mental model is a library where the catalogue is printed on a single enormous sheet of paper pinned to the wall. Looking something up is fast because the catalogue is sorted and you can jump straight to the right shelf; adding a book means reprinting a section of the sheet, which is why the librarian takes your request, writes a slip, and does it in order rather than instantly. That asymmetry between fast reads and queued writes is not a bug to be worked around; it is the design that makes the read path fast in the first place.

## 中文

Meilisearch 以 Rust 撰寫，而 Rust 這門系統程式語言的招牌承諾，就是「沒有垃圾回收機制，卻仍然記憶體安全」。這對搜尋引擎為何重要？因為垃圾回收器會週期性地暫停程式去回收記憶體，而那些暫停正是你在「邊打邊搜」介面裡感受到的卡頓。Rust 改用所有權模型，在編譯期就強制記憶體正確性，所以執行中的行程根本沒有回收暫停需要隱藏。這個語言選擇不只是宣傳口號：它同時帶來可預測的效能特性，並讓引擎能安全地暴露並行能力，因此單一 Meilisearch 例項可以同時服務大量查詢，而不會在負載下把執行緒池撐爆。

儲存層是 LMDB，一個記憶體對映（memory-mapped）的鍵值資料庫。記憶體對映的意思是：作業系統把資料庫檔案直接對映到行程的位址空間，所以讀取一筆記錄基本上就是讀取記憶體；作業系統的頁快取（page cache）承擔了主要工作，引擎不需要把資料複製到自己的緩衝區。LMDB 同時是一棵 B+ 樹儲存引擎，採「單寫多讀」語義：多個讀者可以並行地對一份一致的快照進行讀取，而同一時間只有一個寫入者提交。這在很大程度上解釋了為何讀取一直很快、而寫入會排隊，也解釋了那個非同步任務模型：寫入請求回傳的是任務 ID，而不是已完成的結果。

在這層儲存之上，就是倒排索引（inverted index）：一個把每個詞元（token）對映到「包含它的檔案清單」的字典，外加位置資訊。當你輸入查詢，引擎是在那些倒排清單（posting list）之間做交集與聯集，而不是逐份掃描檔案。字首搜尋之所以便宜，是因為底層結構是有序的，所以要找出「以目前已輸入字元開頭」的所有詞，只是一次範圍查詢，而非全表掃描。這就是「你還沒打完字，結果就已經出現」的機械層面原因。

整體形狀因此是：Rust 帶來可預測、無暫停的執行；LMDB 帶來持久、記憶體對映、可快照讀取的儲存；倒排索引帶來次線性的候選查詢。單獨看，這三塊都不算新奇，但組合起來就產生了那種標誌性的「即時」手感。理解這個堆疊也會告訴你極限在哪：寫入會經由單一寫入者序列化、磁碟 I/O 與頁快取壓力會影響冷啟動延遲，而 RAM 實際上只是那些記憶體對映檔案的快取，而不是另一個獨立的記憶體內資料庫。

一個好用的心智模型是：一座圖書館，目錄印在一張釘在牆上的巨大紙張上。查東西很快，因為目錄是有序的，你可以直接跳到正確的書架；但要新增一本書，就得重印紙張的某一段，所以館員會先收下你的紙條，按順序處理，而不是立刻完成。這種「讀快、寫排隊」的不對稱不是要繞過的缺陷，而正是讓讀取路徑變快的設計本身。

## Key Takeaway

Meilisearch feels instant because Rust removes garbage-collection pauses, LMDB memory-maps a B+tree for snapshot reads, and an inverted index turns queries into sorted range lookups rather than document scans.

## Related Concepts
- Inverted index
- LMDB memory mapping

## Diagram
```mermaid
flowchart TD
    A[Rust Engine] --> B[No GC Pauses]
    A --> C[Safe Concurrency]
    B --> D[Instant Typing]
    C --> D
    A --> E[LMDB Storage]
    E --> F[Memory Mapped Reads]
    E --> G[Single Writer Multi Reader]
    F --> H[Inverted Index]
    G --> H
    H --> D
```
