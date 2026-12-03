---
title: "2026-12-03 - Meilisearch - Learning Point 117"
tags:
  - learning
  - meilisearch
created: 2026-12-03
---

# Local Development Loop: Running Meilisearch Beside Your App

## English

The gap between 'search works on my machine' and 'search works in production' is usually not the engine but the shape of the environment around it. In development you typically run Meilisearch as a single binary or container on localhost, with a throwaway data directory, no API key, and a small seed dataset. In production it sits behind a reverse proxy, requires a master key and scoped API keys, persists to a real volume, and holds millions of documents. Every one of those differences can hide a bug that only appears on deploy.

The most instructive habit is to make the development instance structurally identical to production, just smaller. That means enabling the master key locally too — Meilisearch refuses to start in a secure mode without it, and an app that hardcodes 'no key needed' will break the moment authentication is switched on. It means pointing at a persistent data path rather than a temporary directory, so you notice when a restart wipes state you assumed was durable. And it means seeding the local index from the same dump or import script that production uses, so schema drift between environments surfaces during development instead of during a release.

A second useful pattern is a disposable, reproducible index per test run. Because indexes are cheap to create and can be deleted by UID, an integration test can create a uniquely named index, push a known fixture set, wait for the task to finish, run assertions, and delete the index. The subtlety is that writes are asynchronous: the HTTP call that adds documents returns a task identifier, not a completed write. Tests that assert on search results immediately after the add call will flake intermittently unless they poll the task endpoint until the task reports success. This single detail accounts for a large share of 'flaky search tests'.

Seed data deserves real thought. A ten-document fixture will not reveal that your searchable attributes list is missing a field, because with so few documents everything matches something. A few thousand synthetic documents with realistic field distributions — some empty fields, some very long fields, some duplicate values — will expose relevance problems, prefix-search cost, and the fact that a filter on an unconfigured attribute silently returns nothing. Generating this fixture once and checking it in gives every developer and every CI run the same starting point.

Finally, treat the local instance as a place to rehearse operational moves. Practice taking a dump, restoring it into a fresh instance, and swapping an index UID — these are the actions you will need during an incident, and they are far less frightening when you have done them a dozen times against your own laptop's copy of the data.

## 中文

「搜尋在我機器上正常」與「搜尋在生產環境正常」之間的落差，通常不在引擎本身，而在它周圍環境的形態。開發時你通常以單一二進位檔或容器在 localhost 跑 Meilisearch，用用完即棄的資料目錄、不設 API 金鑰、只有一小撮種子資料。生產時它躲在反向代理後面，需要 master key 與具範圍的 API 金鑰、持久化到真實磁碟區、承載數百萬份文件。以上每一項差異，都可能藏住一個只在部署時才出現的錯誤。

最有啟發性的習慣，是讓開發實例在結構上與生產一致，只是規模更小。這代表在本機也啟用 master key——Meilisearch 在安全模式下沒有金鑰會拒絕啟動，而一個寫死「不需要金鑰」的應用，會在認證一開啟的瞬間壞掉。這代表指向持久化的資料路徑而非臨時目錄，讓你察覺到「你以為持久的狀態，一重啟就消失」。這也代表用生產所用的同一份 dump 或匯入腳本去填充本機索引，令環境之間的 schema 漂移在開發時就浮現，而不是在發佈時才爆發。

第二個實用模式，是每次測試都用一個用完即棄、可重現的索引。因為索引建立成本低、又可以按 UID 刪除，整合測試可以建立一個唯一命名的索引、推入已知的測試資料、等待任務完成、執行斷言，然後刪除索引。微妙之處在於寫入是非同步的：加入文件的那個 HTTP 呼叫回傳的是任務識別碼，不是已完成的寫入。若測試在加入呼叫後立即斷言搜尋結果，就會間歇性地不穩定，除非它輪詢任務端點直到任務回報成功。單是這個細節，就佔了「不穩定的搜尋測試」的一大部分。

種子資料值得認真設計。十份文件的測試資料不會揭露你的可搜尋屬性清單漏了一個欄位，因為文件太少，任何東西都會匹配到某些結果。幾千份合成文件、具真實的欄位分佈——有些空欄位、有些極長欄位、有些重複值——才會暴露相關性問題、前綴搜尋成本，以及「在未設定的屬性上過濾會悄悄回傳空白」這件事。把這份測試資料生成一次並納入版本控制，就讓每位開發者與每次 CI 執行都有相同的起點。

最後，把本機實例當成演練維運動作的地方。練習建立 dump、還原到全新實例、交換索引 UID——這些正是事故時你會需要的動作，而當你已經在自己手提電腦的資料副本上做過十幾次，它們就不再那麼可怕。

## Key Takeaway

Make your local Meilisearch structurally identical to production (keys on, persistent path, realistic seed data) and remember that writes are async tasks, not completed operations.

## Related Concepts
- Asynchronous task polling
- Dumps and index swaps

## Diagram
```mermaid
flowchart TD
    A[Start Local Dev] --> B[Enable Master Key Locally]
    B --> C[Use Persistent Data Path]
    C --> D[Seed From Production Dump]
    D --> E[Create Unique Test Index]
    E --> F[Add Documents Returns Task ID]
    F --> G[Poll Task Until Success]
    G --> H[Assert Search Then Delete Index]
```
