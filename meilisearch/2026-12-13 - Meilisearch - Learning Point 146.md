---
title: "2026-12-13 - Meilisearch - Learning Point 146"
tags:
  - learning
  - meilisearch
created: 2026-12-13
---

# The Dev Loop for Search: Seed Data, Fixtures, and a Reproducible Index

## English

Most search bugs are not engine bugs; they are data bugs. A relevance problem you see in staging often cannot be reproduced because nobody knows which documents were in the index at the time. The fix is to treat the index like a test database: keep a small, versioned corpus of documents in your repository, load it into a throwaway index on every run, and make your queries against that. Because Meilisearch indexes are cheap to create and delete, you can spin up an index named something like movies_test, push a fixture file, wait for the task to finish, run your assertions, then delete the index. The whole cycle is seconds, not minutes, which means it can live in CI.

The key discipline is that the fixture must be the source of truth for the test, not a dump of production. Production dumps are huge, contain personal data, and change under your feet. A fixture of thirty to a few hundred hand-picked documents lets you assert exact expectations: 'querying "blade runner" returns document id 3 first', 'querying "bladerunner" (no space) still returns it because of typo tolerance', 'filtering by year > 2000 excludes the 1982 film'. Those assertions are only meaningful if the corpus is stable.

You also need to control settings, not just documents. Most relevance surprises come from a setting someone changed in the dashboard: a searchable attribute reordered, a stop word added, a synonym mapping that over-fires. So your test setup should push a settings object explicitly, then documents, then wait on the task queue before asserting. If you skip the wait, you will get flaky failures because writes are asynchronous and the search may run before indexing finishes. Waiting on the returned task UID is the difference between a reliable test and a coin flip.

A practical pattern is a 'golden queries' file: a list of query strings paired with expected top-N document ids, stored next to the fixture. When you change a setting, run the suite and see exactly which queries moved. This turns relevance tuning from vibes into a diff. You are not trying to prove the engine is correct; you are trying to notice when your configuration change altered behaviour you did not intend to alter.

Finally, keep the loop fast by running Meilisearch locally as a single binary or container with a data directory you can delete freely. Point your test suite at a separate index prefix so it never touches your development data. The habit worth building is: every relevance change gets a fixture, a query, and an assertion before it ships.

## 中文

大部分搜尋的 bug 其實不是引擎的 bug，而是資料的 bug。你在 staging 見到的相關性問題往往無法重現，因為沒有人知道當時索引裡究竟有哪些文件。解法是把索引當成測試資料庫來看待：在版本控制裡保存一小份文件語料，每次執行時載入到一個用完即棄的索引，然後對它發出查詢。由於 Meilisearch 的索引建立與刪除都很便宜，你可以開一個叫 movies_test 之類的索引、推入 fixture 檔案、等待任務完成、執行斷言，然後刪掉索引。整個循環是幾秒而不是幾分鐘，所以它可以放進 CI。

關鍵紀律是：fixture 必須是測試的真相來源，而不是 production 的 dump。Production dump 體積龐大、含個人資料，而且會在你腳下變動。一份三十到幾百份人手挑選文件的 fixture，讓你可以斷言精確的期望：查詢「blade runner」回傳 id 為 3 的文件排第一；查詢「bladerunner」（無空格）因為錯字容忍仍然找得到；用 year > 2000 過濾會排除 1982 年那部戲。這些斷言只有在語料穩定時才有意義。

你還要控制設定，而不只是文件。大多數相關性意外都來自有人在 dashboard 改了設定：searchable attributes 被重新排序、加了 stop word、某個 synonym 映射過度觸發。所以測試設定應該明確推入一個 settings 物件，再推文件，然後在斷言之前等待任務隊列。如果你跳過等待，就會得到不穩定的失敗，因為寫入是非同步的，搜尋可能在索引完成前就跑了。等待回傳的 task UID，就是可靠測試與擲毫幣的分別。

一個實用的模式是「golden queries」檔案：一份查詢字串配對期望 top-N 文件 id 的清單，與 fixture 放在一起。當你改一個設定，跑一次套件，就能確切看到哪些查詢移動了。這把相關性調校由憑感覺變成看 diff。你不是要證明引擎正確，而是要在你無意改變的行為被改變時注意到它。

最後，讓循環保持快速：在本機以單一二進位檔或容器執行 Meilisearch，資料目錄可以隨意刪除。把測試套件指向獨立的索引前綴，確保它永遠不會碰到你的開發資料。值得建立的習慣是：每個相關性改動在出貨前都要有 fixture、查詢與斷言。

## Key Takeaway

Treat the index like a test database: a small versioned fixture plus explicit settings plus a task wait turns relevance tuning into a reproducible, diffable engineering loop.

## Related Concepts
- Relevance testing as an engineering discipline
- Consistency guarantees and task waiting

## Diagram
```mermaid
flowchart TD
    A[Start Test Run] --> B[Create Throwaway Index]
    B --> C[Push Explicit Settings]
    C --> D[Push Versioned Fixture Documents]
    D --> E[Wait On Task UID]
    E --> F[Run Query Assertions]
    F --> G[Delete Index]
    G --> H[Report Result]
```
