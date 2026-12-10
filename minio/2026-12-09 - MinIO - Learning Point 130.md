---
title: "2026-12-09 - MinIO - Learning Point 130"
tags:
  - learning
  - minio
created: 2026-12-09
---

# Precondition Headers and Optimistic Concurrency: The If-Match Trick Object Stores Almost Support

## English

Optimistic concurrency is a strategy where you read a value and its version token, compute a new value, and write it back only if the version token has not changed in the meantime. If someone else wrote first, your write is rejected and you retry. Databases implement this with row versions and a conditional UPDATE. Object stores implement it with HTTP conditional headers — specifically If-Match and If-None-Match, which compare against the object's ETag. The S3 API defines these headers, and MinIO supports them on PUT and DELETE, but with important caveats: the ETag for a multipart upload is not a simple MD5 hash, so you must use the ETag returned by the server rather than computing one yourself, and conditional writes require the object to already exist for If-Match to be meaningful. If-None-Match: * is the 'create only if absent' form, which is how you implement a lock or a leader-election file without a database.

Why does this matter? Consider a configuration file stored as an object that multiple services read and occasionally update. Without preconditions, two services can read version A, both modify it, and both write — the second write silently overwrites the first, losing an update. This is the classic lost-update problem. With If-Match set to the ETag of version A, the first writer succeeds and produces version B with a new ETag; the second writer's If-Match now fails with 412 Precondition Failed, and it must re-read, re-merge, and retry. The cost is retry logic and a possible livelock under heavy contention, but the benefit is correctness without a lock server. If-None-Match: * is even more useful: it lets you create a sentinel object only if it does not already exist, which is the primitive behind distributed locks, idempotency keys, and 'first writer wins' coordination.

The caveats are where people get burned. First, ETags are opaque: the S3 spec does not guarantee they are MD5 hashes, and for multipart uploads they are explicitly not. Never compute an ETag yourself; always echo back the value the server gave you. Second, conditional writes are not free — they still go through the full write path, including erasure coding and quorum, so they are not a substitute for a fast lock. Third, some clients and SDKs do not expose the conditional headers cleanly; you may need to use the lower-level API or a raw HTTP call. Fourth, the semantics under concurrent writes are 'at most one succeeds,' not 'exactly one succeeds' — you must handle the 412 and retry, and you must bound the retries to avoid livelock.

A concrete pattern: distributed leader election. Each candidate writes a small object at a well-known key with If-None-Match: *. Exactly one candidate succeeds and becomes leader; the others get 412 and become followers. The leader periodically refreshes the object with If-Match on its own ETag to prove liveness. If the leader dies, the object expires (via a lifecycle rule) or is deleted, and the next election round lets a follower claim it. This is not as robust as a real consensus system — there is no fencing token, so a paused leader can wake up and think it is still leader — but it is simple, requires no extra infrastructure, and is good enough for many batch jobs and cron-like tasks. The key is to make the leader's work idempotent so that a stale leader's actions are harmless.

The broader lesson is that object stores expose a small but surprisingly capable set of concurrency primitives through HTTP semantics. If-Match and If-None-Match give you compare-and-swap and create-if-absent, which are enough to build locks, idempotency keys, and optimistic updates. What they do not give you is multi-object atomicity, fencing tokens, or lease expiry — those you must build yourself or get from a real coordination service. Knowing the boundary is what separates a design that works from one that fails under load. Test the 412 path explicitly in your integration tests, because it is the path that only fires under contention and is therefore the one most likely to be broken in production.

## 中文

樂觀併發（optimistic concurrency）是一種策略：你讀取一個值和它的版本令牌，計算新值，只有在版本令牌未變時才寫回。如果別人先寫了，你的寫入被拒絕，你重試。資料庫用列版本和條件式 UPDATE 實現。對象儲存用 HTTP 條件標頭實現——特別是 If-Match 和 If-None-Match，它們與對象的 ETag 比較。S3 API 定義了這些標頭，MinIO 在 PUT 和 DELETE 上支援它們，但有重要注意事項：多部分上傳的 ETag 不是簡單的 MD5 雜湊，所以你必須使用伺服器返回的 ETag 而非自己計算；條件式寫入需要對象已存在，If-Match 才有意義。If-None-Match: * 是「僅在不存在時創建」的形式，這是你在沒有資料庫的情況下實現鎖或領導者選舉檔案的方式。

為何重要？考慮一個存為對象的配置檔，多個服務讀取並偶爾更新。沒有前置條件，兩個服務可以讀取版本 A、都修改、都寫入——第二次寫入靜默覆蓋第一次，丟失一次更新。這是經典的丟失更新問題。用 If-Match 設為版本 A 的 ETag，第一個寫入者成功並產生版本 B 和新 ETag；第二個寫入者的 If-Match 現在以 412 Precondition Failed 失敗，它必須重讀、重新合併、重試。代價是重試邏輯和在高競爭下可能的活鎖，但好處是無需鎖伺服器的正確性。If-None-Match: * 更有用：它讓你在哨兵對象不存在時創建它，這是分散式鎖、冪等鍵和「先寫者勝」協調的原語。

注意事項是人們被燒傷的地方。第一，ETag 是不透明的：S3 規範不保證它們是 MD5 雜湊，對於多部分上傳它們明確不是。永遠不要自己計算 ETag；總是回傳伺服器給你的值。第二，條件式寫入不是免費的——它們仍走完整寫入路徑，包括糾刪碼和法定人數，所以它們不是快速鎖的替代品。第三，一些客戶端和 SDK 不乾淨地暴露條件標頭；你可能需要使用較低層 API 或原始 HTTP 呼叫。第四，併發寫入下的語義是「至多一個成功」，不是「恰好一個成功」——你必須處理 412 並重試，且必須限制重試次數以避免活鎖。

具體模式：分散式領導者選舉。每個候選人在一個知名鍵上用 If-None-Match: * 寫入一個小對象。恰好一個候選人成功並成為領導者；其他人得到 412 並成為追隨者。領導者定期用自己 ETag 的 If-Match 刷新對象以證明存活。如果領導者死亡，對象過期（透過生命週期規則）或被刪除，下一輪選舉讓追隨者認領。這不如真正的共識系統穩健——沒有 fencing token，所以暫停的領導者可能醒來並以為自己仍是領導者——但它簡單、無需額外基礎設施，對許多批次作業和 cron 式任務足夠好。關鍵是讓領導者的工作冪等，這樣過期領導者的行為是無害的。

更廣泛的教訓是：對象儲存透過 HTTP 語義暴露一組小而 surprisingly 強大的併發原語。If-Match 和 If-None-Match 給你比較並交換（compare-and-swap）和不存在則創建，足以構建鎖、冪等鍵和樂觀更新。它們不給你的是多對象原子性、fencing token 或租約過期——那些你必須自己構建或從真正的協調服務獲得。知道邊界是設計能工作與在負載下失敗的分界。在整合測試中明確測試 412 路徑，因為它是只在競爭下觸發的路徑，因此最可能在生產中損壞。

## Key Takeaway

If-Match and If-None-Match give object stores compare-and-swap and create-if-absent, enough for locks and optimistic updates — but not for multi-object atomicity or fencing.

## Related Concepts
- The Access Key Is Not a Password: How SigV4 Signs Every Request
- The Life of a Failed PUT: Retries, Idempotency, and the Ambiguity of Network Errors

## Diagram
```mermaid
flowchart TD
    A[Read object and ETag] --> B[Compute new value]
    B --> C[Write with If Match ETag]
    C --> D{ETag still matches}
    D -->|Yes| E[Write succeeds new ETag]
    D -->|No| F[412 Precondition Failed]
    F --> G[Re-read and re-merge]
    G --> C
    E --> H[Done]
```
