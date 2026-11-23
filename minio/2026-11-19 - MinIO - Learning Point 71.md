---
title: "2026-11-19 - MinIO - Learning Point 71"
tags:
  - learning
  - minio
created: 2026-11-19
---

# Object Storage as a Build Artifact and Backup Target: The Append-Only Workload

## English

A workload that suits MinIO remarkably well is the append-only one: CI build artifacts, database dumps, log archives, container image layers, and nightly backups. These share a shape — written once, read rarely, never edited in place, and mostly superseded by a newer version rather than modified. Object storage is designed exactly for this shape, because objects are immutable: a PUT either creates a new object or replaces the old one wholesale, and there is no notion of seeking to byte 4096 and overwriting. That immutability is a feature here, not a limitation, because it means a reader never sees a half-written file.

Compare this with a shared filesystem used as a backup target. A file being written is visible to readers immediately, so a crash mid-write leaves a truncated file that looks valid until someone tries to restore it. A backup tool writing to object storage can instead write to a temporary key and only then issue a copy or rename to the final key, so the final key either does not exist or is complete. Combined with versioning, this gives you a restore point that cannot be silently corrupted by an interrupted job.

For build artifacts, the natural key layout mirrors the build's identity: something like artifacts/<project>/<commit-sha>/<filename>. Because keys are just strings, this layout is free — there are no directories to create and no limits on how deep the hierarchy goes. Listing a prefix gives you everything for one commit, and lifecycle rules can expire old commits automatically after a retention period. The key design does the work that a database index would otherwise do, which is why thinking about key layout early pays off later.

A caveat worth internalizing: object stores are not great at small-file churn. Ten thousand tiny objects each with their own metadata overhead will cost more in metadata and request latency than one large archive. If your build produces many small files, tar them into a single object before uploading, or accept that listing and deleting them will be slower than you expect. Similarly, deleting a prefix with many objects is not a single atomic directory removal — but it is not a loop of individual object DELETEs either: S3's DeleteObjects API removes up to 1000 keys per batch request, and `mc rm --recursive --force` issues those batch deletes for the prefix.

Finally, the append-only pattern pairs naturally with immutability features: object lock can make a backup un-deletable for a retention window, which is precisely what you want against ransomware that reaches your credentials. The key insight is that backups want to be append-only and tamper-evident; object storage gives you both almost for free, provided you design keys and retention deliberately rather than treating the bucket as a network drive.

## 中文

有一種工作負載同 MinIO 配合得特別好，就係只追加（append-only）嘅工作負載：CI 建置產物、資料庫傾印、日誌歸檔、容器映像層，以及每晚備份。呢啲都有同一個形狀——寫入一次、甚少讀取、永不原地修改，而且多數係被更新版本取代，而唔係被改動。物件儲存正正就係為呢個形狀而設計，因為物件係不可變嘅：一次 PUT 要麼建立新物件，要麼整份取代舊物件，根本冇「跳到第 4096 個 byte 覆寫」呢回事。喺呢度，不可變係優點而唔係限制，因為咁樣讀者永遠唔會見到寫到一半嘅檔案。

同用共享檔案系統做備份目標比較一下。一個正在寫入嘅檔案，讀者即刻就見到，所以寫到一半宕機就會留低一個截斷咗嘅檔案，表面睇落正常，直到有人真係嘗試還原先發現。寫去物件儲存嘅備份工具，可以改為先寫去一個臨時 key，然後才發出複製或者改名去最終 key，咁最終 key 要麼唔存在，要麼就係完整嘅。配合版本控制，你就得到一個唔會被中斷嘅工作悄悄破壞嘅還原點。

對於建置產物，自然嘅 key 佈局會反映建置嘅身分：例如 artifacts/<project>/<commit-sha>/<filename>。因為 key 只係字串，呢個佈局係免費嘅——冇目錄要建立，層級幾深都冇限制。列出某個字首就得到某個 commit 嘅所有嘢，而生命週期規則可以喺保留期過後自動令舊 commit 過期。key 設計做咗本來要由資料庫索引去做嘅工作，所以早啲諗清楚 key 佈局，日後會有好報。

有個值得記住嘅注意點：物件儲存唔擅長處理大量細檔案嘅頻繁變動。一萬個細物件，每個都有自己嘅 metadata 開銷，無論喺 metadata 定請求延遲方面，都會比一個大壓縮檔貴。如果你嘅建置產生好多細檔案，上傳前先用 tar 打包成單一物件，或者接受列出同刪除佢哋會比你想像中慢。同樣道理，刪除一個包含好多物件嘅字首，唔係一次過原子地移除成個目錄 —— 但亦唔係一個逐個物件 DELETE 嘅迴圈：S3 嘅 DeleteObjects API 每次批次請求最多刪除 1000 個 key，而 `mc rm --recursive --force` 就係對該字首發出呢啲批次刪除。

最後，只追加模式同不可變功能天生一對：object lock 可以令一份備份喺保留期內無法刪除，呢樣正正就係你想用嚟對抗已經攞到你憑證嘅勒索軟體。關鍵洞見係：備份本身就應該係只追加而且可偵測篡改；物件儲存幾乎係免費畀曬你兩樣，前提係你要刻意設計 key 同保留策略，而唔係將個 bucket 當成網路磁碟機咁用。

## Key Takeaway

Append-only workloads like build artifacts and backups fit object storage because immutability plus versioning means a reader never sees a half-written file — but key layout and small-file batching must be designed deliberately.

## Related Concepts
- Object versioning
- Lifecycle rules

## Diagram
```mermaid
flowchart TD
    A[Build or Backup Job] --> B[Write Temporary Key]
    B --> C[Copy or Rename to Final Key]
    C --> D[Final Key Complete or Absent]
    D --> E[Versioning Keeps Restore Points]
    A --> F[Key Layout Project Commit File]
    F --> G[Prefix Listing Per Commit]
    G --> H[Lifecycle Rules Expire Old Commits]
```
