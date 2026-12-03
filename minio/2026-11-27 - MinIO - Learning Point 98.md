---
title: "2026-11-27 - MinIO - Learning Point 98"
tags:
  - learning
  - minio
created: 2026-11-27
---

# Testing Object Workloads Without an Object Store: The Fake S3 Problem

## English

Most teams that adopt MinIO end up running it in CI, because their application code talks to S3 and they need a target. The usual pattern is a container started by the test harness, a bucket created in a setup step, and a teardown that removes the bucket and objects. It works, but it introduces a subtle class of bugs: tests that pass against MinIO and fail against AWS, or vice versa. Understanding where the two diverge is the difference between a test suite that catches problems and one that gives false confidence.

The first divergence is the API surface. MinIO implements a large but not identical subset of the S3 API. Some AWS features — certain storage classes, some newer encryption options, some account-level APIs — are either unsupported or behave differently. A test that exercises, say, a specific storage class name may pass against MinIO because MinIO accepts the header and stores the object, while AWS may reject it or apply a different lifecycle. The fix is not to avoid MinIO; it is to know which corners your tests depend on and to add a smaller set of integration tests against real S3 for those specific behaviours.

The second divergence is consistency. AWS S3 has strong read-after-write consistency for new objects and overwrites, and eventual consistency for some listing operations in older regions. MinIO's guarantees differ in the details, especially around listing during concurrent writes and around replication lag. A test that writes an object and immediately lists it may pass on one and fail on the other. The right pattern is to write tests that tolerate the weaker guarantee, so they pass on both: poll for the object with a timeout rather than asserting it is there on the first try.

The third divergence is performance and failure shape. MinIO on a single node with local disk is fast and rarely fails; AWS S3 is remote and occasionally returns 503 SlowDown, throttles requests, or has transient network errors. Code that has never seen a retryable error will not have retry logic, and that missing logic will only show up in production. Some teams deliberately inject failures in tests — killing the MinIO container mid-upload, or using a proxy that drops connections — to exercise the retry paths that AWS will eventually trigger. This is one of the few cases where testing against a local store is arguably better than testing against the real thing, because you can cause failures on demand.

The practical recipe is layered. Unit tests use an in-memory fake or a mock S3 client for logic that does not need real bytes. Integration tests use a MinIO container for anything that exercises the storage layer: multipart uploads, presigned URLs, lifecycle transitions, replication. A small smoke suite runs against real AWS S3 before release to catch the divergences. Each layer tests what it can actually test, and together they cover the workload without pretending any one of them is the whole truth.

## 中文

大多數採用 MinIO 的團隊，最後都會在 CI 裡跑它，因為應用程式碼要跟 S3 對話，需要一個目標。常見模式是：由測試框架啟動一個容器、在 setup 步驟建立桶、在 teardown 清掉桶與對象。這行得通，但會引入一類微妙的錯誤：在 MinIO 上通過、在 AWS 上失敗的測試，或反過來。理解兩者分歧在哪裡，就是「能抓到問題的測試套件」與「給你虛假信心的測試套件」之間的差別。

第一個分歧是 API 表面。MinIO 實作了 S3 API 很大但不完全相同的一個子集。某些 AWS 功能——某些儲存類別、某些較新的加密選項、某些帳戶層級 API——要麼不支援，要麼行為不同。一個測試若用到某個特定儲存類別名稱，在 MinIO 上可能通過，因為 MinIO 接受該標頭並存下對象，而 AWS 可能拒絕它或套用不同的生命週期。解法不是避開 MinIO，而是要知道你的測試依賴哪些角落，並針對那些特定行為，加一組較小的整合測試去對真實 S3 跑。

第二個分歧是一致性。AWS S3 對新對象與覆寫提供強烈的讀後寫一致性，對某些較舊區域的部分列舉操作則是最終一致。MinIO 的保證在細節上不同，尤其是在並行寫入期間的列舉，以及複製延遲方面。一個「寫入對象後立即列舉」的測試，可能在一邊通過、另一邊失敗。正確的模式是寫出能容忍較弱保證的測試，讓它在兩邊都通過：用帶逾時的輪詢去等對象出現，而不是第一次就斷言它在那裡。

第三個分歧是效能與失敗形態。單節點本機磁碟上的 MinIO 很快，而且很少失敗；AWS S3 是遠端的，偶爾會回 503 SlowDown、限流請求，或有短暫網路錯誤。從未見過可重試錯誤的程式碼，不會有重試邏輯，而這個缺失只會在生產環境出現。有些團隊刻意在測試中注入失敗——在上傳中途殺掉 MinIO 容器，或用會斷線的代理——去操練那些 AWS 終究會觸發的重試路徑。這是少數幾個「對本機儲存測試其實比對真東西測試更好」的情況，因為你可以按需製造失敗。

實務上的配方是分層的。單元測試用記憶體內假物件或 mock 的 S3 客戶端，測不需要真位元組的邏輯。整合測試用 MinIO 容器，測任何會操到儲存層的東西：分段上傳、預簽名 URL、生命週期轉換、複製。一組小型的冒煙測試在發佈前對真實 AWS S3 跑，用來抓分歧。每一層測它真正能測的東西，合起來覆蓋整個工作負載，而不假裝任何一層就是全部真相。

## Key Takeaway

MinIO in CI is a good default, but you must know where it diverges from AWS S3 in API surface, consistency, and failure shape, and layer tests accordingly.

## Related Concepts
- S3 compatibility
- Integration testing

## Diagram
```mermaid
flowchart TD
    A[App code talks to S3] --> B[Test harness starts MinIO container]
    B --> C[Setup creates bucket]
    C --> D[Tests run against MinIO]
    D --> E{Divergence}
    E --> F[API surface differs]
    E --> G[Consistency differs]
    E --> H[Failure shape differs]
    F --> I[Add real S3 integration tests]
    G --> I
    H --> I
```
