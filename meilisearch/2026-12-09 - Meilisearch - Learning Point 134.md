---
title: "2026-12-09 - Meilisearch - Learning Point 134"
tags:
  - learning
  - meilisearch
created: 2026-12-09
---

# The JSON Lines Import Format and Why Batch Size Is a Real Decision

## English

Meilisearch accepts documents in two shapes over HTTP: a JSON array of objects, or a newline-delimited stream commonly called JSON Lines (NDJSON), where each line is one complete JSON object. The array form is convenient for small payloads, but it forces the server to buffer and parse the entire body before it can begin validating anything. JSON Lines lets the receiving side process the stream incrementally, which matters when you are loading hundreds of thousands of records. Meilisearch's document addition endpoint accepts both, and the official clients typically choose one for you, so it is worth knowing which one your client sends.

Batch size is a genuine engineering trade-off rather than a knob you set once and forget. Small batches — say a few hundred documents — keep each task short, so the queue stays responsive and a failure only costs you a small retry. Large batches amortise the fixed overhead of task setup and LMDB write transactions, so total throughput goes up. But a single malformed document in a batch of fifty thousand can reject the whole task, and you will be re-sending the same payload after you find the offending record. A practical middle path is to validate documents client-side before sending: check that every record has a non-null primary key, that the key is a string or integer, and that no field contains a type you did not intend.

There is a subtler cost to very large payloads: the HTTP request itself has to travel and be held in memory on both ends. If you are sending a one-gigabyte body from a small container, you may hit memory limits on the client before the server ever complains. Streaming JSON Lines from disk avoids holding the whole payload in the client's heap, and it also makes progress visible — you can log every N documents as they are written.

Finally, remember that each addition is a task, and tasks are queued. Sending one giant task means you cannot cancel partway through without losing everything; sending many medium tasks lets you cancel the tail of a bad import while keeping the head. Watching the task queue while importing is the fastest way to discover that your batches are too big: if a single task sits in `processing` for minutes while the queue behind it grows, your batch is probably larger than it needs to be.

A reasonable default for most projects is a few thousand documents per request, JSON Lines if your client supports it, and client-side primary-key validation before anything leaves your process. Measure rather than guess: import the same dataset at two or three batch sizes and compare total wall-clock time, not just per-request latency.

## 中文

Meilisearch 透過 HTTP 接收文件時有兩種格式：一種是 JSON 物件陣列，另一種是以換行分隔的串流，通常稱為 JSON Lines（NDJSON），每一行就是一個完整的 JSON 物件。陣列格式對小型載荷很方便，但它逼使伺服器先緩衝並解析整個請求主體，之後才能開始驗證任何東西。JSON Lines 則讓接收方可以逐段處理串流，當你要載入數十萬筆記錄時，這一點非常重要。Meilisearch 的文件新增端點兩種格式都接受，而官方客戶端通常會替你選定其中一種，所以值得搞清楚你的客戶端到底送的是哪一種。

批次大小是一個真正的工程取捨，不是設定一次就可以忘記的旋鈕。小批次——比如幾百份文件——讓每個任務保持短小，任務佇列保持靈敏，而且失敗時只需重試一小段。大批次則攤薄了任務建立與 LMDB 寫入交易的固定開銷，所以整體吞吐量會上升。但五萬份文件的一批裡面只要有一份格式錯誤，整個任務就可能被拒絕，而你找到問題記錄之後還得把同樣的載荷再送一次。實務上的折衷做法是在客戶端先驗證：檢查每筆記錄都有非空的主鍵、主鍵是字串或整數、而且沒有欄位含有你並不想要的型別。

超大載荷還有一個更隱微的成本：HTTP 請求本身要傳輸，並且在兩端都要佔用記憶體。如果你從一個小容器送出 1 GB 的請求主體，可能客戶端先撞上記憶體上限，伺服器都還未開始抱怨。從磁碟串流 JSON Lines 可以避免把整個載荷放進客戶端的堆積記憶體，也讓進度變得可見——你可以每寫入 N 份文件就記錄一次。

最後要記住，每次新增都是一個任務，而任務是排隊的。送一個巨無霸任務意味著你無法中途取消而不失去全部；送多個中等任務則讓你可以取消一次糟糕匯入的尾巴，同時保留前面已完成的部分。匯入期間觀察任務佇列，是發現批次過大的最快方法：如果單一任務在 `processing` 狀態停留數分鐘，而後面排隊的任務不斷增加，你的批次大概就比需要的更大。

對多數專案而言，合理的預設是每個請求幾千份文件、客戶端支援時用 JSON Lines、並且在資料離開你的行程之前先做客戶端主鍵驗證。要量度而不要猜：用兩三種批次大小匯入同一份資料集，比較總實際耗時，而不是只看單次請求延遲。

## Key Takeaway

Batch size is a throughput-versus-recoverability trade-off, and JSON Lines plus client-side primary-key validation is usually the safest default.

## Related Concepts
- JSON Lines streaming
- Task queue behaviour

## Diagram
```mermaid
flowchart TD
    A[Documents ready] --> B{Payload shape}
    B --> C[JSON array buffered whole]
    B --> D[JSON Lines streamed line by line]
    C --> E[Large batch high throughput]
    D --> F[Incremental parse low client memory]
    E --> G[Malformed record rejects whole task]
    F --> H[Validate client side before send]
    G --> H
    H --> I[Retry only small batch]
```
