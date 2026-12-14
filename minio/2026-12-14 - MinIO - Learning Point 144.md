---
title: "2026-12-14 - MinIO - Learning Point 144"
tags:
  - learning
  - minio
created: 2026-12-14
---

# The Object Store as a Pipeline Stage: Watermarks, Idempotency, and Exactly-Once Illusions

## English

When you chain services through a bucket — a producer writes an object, a consumer polls or is notified, processes it, and writes a result — you have built a pipeline whose only shared state is the object namespace. Unlike a message broker, MinIO gives you no offset, no consumer group, and no acknowledgement protocol. What you get instead is a durable, listable, overwritable key-value store with strong read-after-write semantics for new objects. That is enough to build a pipeline, but only if you supply the missing pieces yourself.

The first missing piece is a watermark: a durable record of how far the consumer has progressed. The naive approach is to list the bucket and process anything newer than the last file you remember — but listing returns keys in lexicographic order, not chronological order, so a key like `2024/01/02/batch.json` sorts by date only if you designed the prefix that way. A more robust pattern is an explicit marker object, for example a small JSON file at a well-known key that the consumer overwrites after each successful batch. Because object writes are atomic at the object level, the marker either reflects the old state or the new state, never a torn mixture.

The second missing piece is idempotency. MinIO delivers bucket notifications at least once, and a polling consumer can crash between processing an object and writing its marker, so any given object may be processed twice. Your processing step must therefore be safe to repeat: writing the output to a deterministic key (derived from the input key) rather than a timestamped one, or checking whether the output already exists before doing expensive work. This is the same discipline a database migration needs, transplanted into object land.

The third missing piece is the acknowledgement boundary. In a broker, acknowledging a message removes it. In MinIO, nothing is removed unless you delete it, so the question becomes who owns cleanup. A common design is to move processed inputs into a `done/` prefix with a server-side copy followed by a delete, or to let a lifecycle rule expire the input prefix after N days. Both work; the point is that the pipeline must have an explicit answer, because the storage layer will never forget on your behalf unless you tell it to.

Finally, be honest about the guarantee you actually have. You do not get exactly-once processing; you get at-least-once delivery plus idempotent processing, which composes into an effectively-once outcome only as long as your idempotency holds. The moment a processing step has a side effect that cannot be repeated — sending an email, charging a card — the illusion breaks and you need a deduplication ledger somewhere. The bucket is a wonderful place to keep that ledger, but it will not enforce it for you.

## 中文

當你把多個服務透過一個 bucket 串起來——生產者寫入物件、消費者輪詢或被通知、處理後再寫出結果——你其實建造了一條管線，而它唯一的共享狀態就是物件命名空間。與訊息代理不同，MinIO 不提供 offset、不提供 consumer group，也不提供確認協定。你得到的是一個持久、可列舉、可覆寫的鍵值儲存，並且對新物件有強烈的讀後寫一致性。這足以建構管線，但前提是缺失的部分由你自己補上。

第一個缺失的部分是水位標記（watermark）：消費者進度的持久記錄。天真的做法是列出 bucket，處理比上次記得的檔案更新的東西——但列舉回傳的是按字典序排列的鍵，不是按時間順序，所以像 `2024/01/02/batch.json` 這樣的鍵只有在你的前綴設計成那樣時才會按日期排序。更穩健的模式是一個明確的標記物件，例如在一個眾所周知的鍵上放一個小 JSON 檔，消費者在每批成功後覆寫它。由於物件寫入在物件層面是原子的，標記要麼反映舊狀態、要麼反映新狀態，絕不會出現撕裂的混合狀態。

第二個缺失的部分是冪等性。MinIO 的 bucket 通知是至少一次送達，而輪詢式消費者可能在處理完物件、尚未寫入標記之間崩潰，因此同一個物件可能被處理兩次。你的處理步驟因此必須可安全重複：把輸出寫到由輸入鍵推導出的確定性鍵（而非帶時間戳的鍵），或在做昂貴工作前先檢查輸出是否已存在。這與資料庫遷移所需的紀律相同，只是移植到物件世界。

第三個缺失的部分是確認邊界。在訊息代理中，確認訊息就等於移除訊息。在 MinIO 中，除非你刪除，否則什麼都不會被移除，所以問題變成誰負責清理。常見設計是把處理過的輸入以伺服器端複製搬到 `done/` 前綴再刪除，或讓生命週期規則在 N 天後使輸入前綴過期。兩者都可行；重點是管線必須有明確答案，因為除非你告訴它，儲存層永遠不會替你忘記。

最後，要誠實面對你實際擁有的保證。你得到的不是恰好一次處理，而是至少一次送達加上冪等處理，只有在冪等性成立時，這兩者才合成為實質上的一次性結果。一旦某個處理步驟有無法重複的副作用——寄信、刷卡——這個幻象就破裂，你需要在某處放一本去重帳本。Bucket 是存放這本帳本的好地方，但它不會替你強制執行。

## Key Takeaway

A bucket gives you durable, listable state but no offsets, acknowledgements, or exactly-once delivery — watermarks, idempotent writes, and an explicit cleanup owner are your job.

## Related Concepts
- Idempotency keys
- At-least-once delivery

## Diagram
```mermaid
flowchart TD
    A[Producer writes object] --> B[Object lands in bucket]
    B --> C[Consumer notified or polls]
    C --> D[Check marker watermark]
    D --> E[Process object idempotently]
    E --> F[Write output to deterministic key]
    F --> G[Overwrite marker atomically]
    G --> C
```
