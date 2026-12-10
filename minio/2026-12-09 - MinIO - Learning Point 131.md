---
title: "2026-12-09 - MinIO - Learning Point 131"
tags:
  - learning
  - minio
created: 2026-12-09
---

# The Bucket as a Schema: Versioning Your Object Layout Without Migrating Bytes

## English

In a relational database, the schema is the contract between writers and readers: it defines what columns exist, what types they have, and what constraints apply. In an object store there is no schema — a key is just a string and a value is just bytes. That freedom is exactly why object layouts drift. One service writes keys as 'user/123/avatar.png', another writes 'avatars/123.png', a third writes 'avatars/123/avatar-v2.png'. Six months later, no one can enumerate the layout, and every reader has to guess. The fix is to treat the key layout as a schema: a documented, versioned contract that every writer follows and every reader can rely on. The bucket name carries the schema version, or the key prefix does — 'v1/users/{id}/avatar.png' versus 'v2/users/{id}/profile/avatar.png'. Versioning the layout lets you evolve it without migrating bytes: old objects stay where they are, new objects go to the new prefix, and readers support both during a transition window.

Why not just migrate? Because migration in object stores means copying every object, which is expensive in time, bandwidth, and money, and it is risky because a partial migration leaves you with two layouts and no clear boundary. The alternative is a dual-read strategy: readers look for the new layout first, fall back to the old layout if absent, and log a cache miss. Writers always write the new layout. Over time, a background job (or a lifecycle rule) moves or deletes old objects once the read fallback has been silent for long enough. This is exactly how database schema migrations work in practice — add the new column, dual-write, backfill, switch reads, drop the old column — and it works for object layouts too. The difference is that object stores have no DDL, so the 'schema' is enforced by convention and code review, not by the server.

A concrete example: an analytics pipeline that stores Parquet files partitioned by date and tenant. The original layout was 'events/{tenant}/{date}/part-*.parquet'. A new requirement adds a 'source' dimension, so the new layout is 'events/v2/{tenant}/{source}/{date}/part-*.parquet'. Readers check v2 first, then fall back to v1 and assume source='unknown'. Writers always write v2. A nightly job scans for v1 partitions older than 30 days and rewrites them into v2 with source inferred from metadata. After 90 days, v1 is empty and can be deleted. No downtime, no big-bang migration, and the schema change is visible in the key layout itself.

The hard part is enforcement. Because the server does not validate keys, a single buggy writer can pollute the namespace with objects that do not match any documented layout. Mitigations: (1) put the layout in a shared library that constructs keys, so no service hand-builds a string; (2) add a lifecycle rule that flags or quarantines objects whose keys do not match the expected prefix; (3) run a periodic audit that lists a sample of keys and checks them against the schema; (4) use object tags or metadata to record the schema version alongside the key, so even if the key is wrong, the metadata tells you what the writer intended. The combination is not as strong as a database constraint, but it catches the common cases and makes drift visible.

The deeper lesson is that object stores push schema enforcement from the server into the client and the process. That is more work, but it is also more flexible: you can have multiple schemas in one bucket, you can evolve them independently, and you can roll back a schema change by reverting the writer code without touching stored bytes. The cost is discipline — a documented layout, a shared key-construction library, an audit, and a dual-read window. Teams that skip this end up with a bucket that is technically valid but operationally unreadable, where every new service has to reverse-engineer the layout from a sample of keys. Treat the bucket as a schema and you get most of the benefits of a database schema without giving up the flexibility that made you choose object storage in the first place.

## 中文

在關聯式資料庫中，schema 是寫入者與讀取者之間的契約：它定義存在哪些列、什麼類型、什麼約束。在對象儲存中沒有 schema——鍵只是一個字串，值只是位元組。這種自由正是對象佈局漂移的原因。一個服務把鍵寫成 'user/123/avatar.png'，另一個寫成 'avatars/123.png'，第三個寫成 'avatars/123/avatar-v2.png'。六個月後，沒人能枚舉佈局，每個讀取者都得猜。解法是把鍵佈局視為 schema：一個有文件、有版本的契約，每個寫入者遵守，每個讀取者可以依賴。桶名攜帶 schema 版本，或鍵前綴攜帶——'v1/users/{id}/avatar.png' 對比 'v2/users/{id}/profile/avatar.png'。佈局版本化讓你無需遷移位元組就能演進：舊對象留在原地，新對象去新前綴，讀取者在過渡窗口同時支援兩者。

為何不直接遷移？因為對象儲存中的遷移意味著複製每個對象，在時間、頻寬和金錢上都很昂貴，而且有風險，因為部分遷移讓你同時有兩種佈局且沒有清晰邊界。替代方案是雙讀策略：讀取者先找新佈局，不存在則回退到舊佈局，並記錄快取未命中。寫入者總是寫新佈局。隨著時間推移，背景任務（或生命週期規則）在讀取回退沉默足夠久後移動或刪除舊對象。這正是資料庫 schema 遷移在實踐中的做法——加新列、雙寫、回填、切換讀取、刪除舊列——它對對象佈局也適用。區別是對象儲存沒有 DDL，所以「schema」由慣例和程式碼審查強制，而非伺服器。

具體例子：一個分析管道，儲存按日期和租戶分區的 Parquet 檔案。原始佈局是 'events/{tenant}/{date}/part-*.parquet'。新需求增加 'source' 維度，所以新佈局是 'events/v2/{tenant}/{source}/{date}/part-*.parquet'。讀取者先檢查 v2，然後回退到 v1 並假設 source='unknown'。寫入者總是寫 v2。每晚任務掃描超過 30 天的 v1 分區並用從元數據推斷的 source 重寫到 v2。90 天後，v1 為空可以刪除。無停機、無大爆炸遷移，schema 變更在鍵佈局本身可見。

困難的部分是強制執行。因為伺服器不驗證鍵，一個有 bug 的寫入者可以用不符合任何文件佈局的對象汙染命名空間。緩解措施：(1) 把佈局放在共享函式庫中構造鍵，沒有服務手動構建字串；(2) 加生命週期規則標記或隔離鍵不匹配預期前綴的對象；(3) 定期審計列出鍵樣本並對照 schema 檢查；(4) 用對象標籤或元數據記錄 schema 版本，這樣即使鍵錯了，元數據也告訴你寫入者意圖。組合不如資料庫約束強，但它捕捉常見情況並讓漂移可見。

更深的教訓是：對象儲存把 schema 強制從伺服器推到客戶端和流程。這更費工，但也更靈活：你可以在一個桶中有多個 schema、獨立演進它們、透過回退寫入者程式碼而不碰儲存位元組來回滾 schema 變更。代價是紀律——文件化的佈局、共享的鍵構造函式庫、審計、雙讀窗口。跳過這些的團隊最終得到一個技術上有效但運維上不可讀的桶，每個新服務都得從鍵樣本逆向工程佈局。把桶當作 schema，你就能獲得資料庫 schema 的大部分好處，而不放棄讓你最初選擇對象儲存的靈活性。

## Key Takeaway

Treat the key layout as a versioned schema enforced by a shared library and dual reads, so you can evolve it without migrating bytes.

## Related Concepts
- The Object Key Is Just a String: Why Prefixes Are Not Directories
- The Object Store as an Integration Seam: Schema, Contracts, and the Cost of a Shared Bucket

## Diagram
```mermaid
flowchart TD
    A[Writer produces object] --> B[Write to new v2 prefix]
    B --> C[Reader requests object]
    C --> D{Exists in v2}
    D -->|yes| E[Return v2 object]
    D -->|no| F[Fall back to v1 prefix]
    F --> G[Log fallback miss]
    G --> H[Background job migrates old objects]
    E --> H
```
