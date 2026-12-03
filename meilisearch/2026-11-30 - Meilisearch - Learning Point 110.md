---
title: "2026-11-30 - Meilisearch - Learning Point 110"
tags:
  - learning
  - meilisearch
created: 2026-11-30
---

# Index Versioning and the Compatibility Contract Between Data and Binary

## English

Every Meilisearch index on disk carries a version number, and the binary checks it at startup. This is not a cosmetic detail: the internal layout of the index — how documents are encoded, how the inverted index is packed, how LMDB keys are structured — changes between major versions, and an old index file cannot simply be read by a newer engine. When the version is incompatible, Meilisearch refuses to open the database rather than silently misreading it, which is the right failure mode but a painful one if you did not plan for it. The practical consequence is that upgrading Meilisearch is a data migration, not a package swap.

The supported path is the dump: you ask the running old instance to export a dump, which is a portable, version-independent serialisation of documents and settings (not of the internal index structures). You then start the new binary on an empty data directory and import the dump, which rebuilds the indexes from scratch. That rebuild is the expensive part — for a large corpus it can take minutes to hours — but it also means the new version gets to apply its current indexing logic, which is often the point. Snapshots are the opposite: they are byte-level copies of the data directory, fast to restore, but only valid for the same version that produced them.

A subtle trap is that the version check applies to the whole data directory, not per index. If you run several indexes in one instance, they all move together. This is why teams that want to test a new major version alongside production often run two separate instances and compare results, rather than trying to upgrade in place and roll back. Rolling back after an upgrade usually means restoring the pre-upgrade snapshot or re-importing the old dump, because the new binary may have already rewritten parts of the data directory in the new format.

The safe operational pattern looks like this: take a dump and a snapshot before upgrading, verify the dump imports cleanly into the new version in a staging environment, compare a handful of representative queries between old and new, then perform the cutover. Because Meilisearch's relevance behaviour can shift slightly between versions — tokenisation rules, default ranking behaviour, typo tolerance heuristics — a query-level diff is more informative than a simple 'does it start' check. Treat the version number as part of your schema, and treat upgrades as migrations with a rehearsal.

Finally, note the asymmetry between dumps and snapshots in cost. A dump is portable but slow to produce and slow to restore; a snapshot is fast in both directions but tied to the exact version and platform. Many production setups take snapshots on a schedule for disaster recovery, and take dumps before any planned version change or migration between hosting environments. Knowing which artefact answers which question — 'restore quickly after a crash' versus 'move to a new version or host' — is the whole skill.

## 中文

磁碟上每一個 Meilisearch 索引都帶有版本號，而執行檔在啟動時會檢查它。這不是裝飾性的細節：索引的內部佈局——檔案如何編碼、倒排索引如何打包、LMDB 的鍵如何組織——會在主版本之間改變，舊的索引檔不能簡單地由較新的引擎讀取。當版本不相容時，Meilisearch 會拒絕開啟資料庫，而不是悄悄誤讀；這是正確的失敗方式，但如果你沒有預先規劃，就會很痛苦。實際後果是：升級 Meilisearch 是一次資料遷移，而不是換個套件。

受支援的路徑是 dump：你要求正在執行的舊例項匯出 dump，那是一份可攜、與版本無關的檔案與設定序列化（不是內部索引結構的序列化）。然後你在空的資料目錄上啟動新的執行檔並匯入該 dump，它會從頭重建索引。重建是昂貴的部分——對大型語料庫而言可能要數分鐘到數小時——但它也意味著新版本能套用其當前的索引邏輯，而那往往正是重點。Snapshot 恰好相反：它是資料目錄的位元級副本，還原很快，但只對產生它的同一版本有效。

一個微妙的陷阱是：版本檢查適用於整個資料目錄，而不是逐個索引。若你在一個例項中跑多個索引，它們會一起搬遷。這就是為什麼想在生產環境旁測試新主版本的團隊，通常會跑兩個獨立例項並比較結果，而不是嘗試就地升級再回滾。升級後要回滾，通常意味著還原升級前的 snapshot 或重新匯入舊 dump，因為新執行檔可能已用新格式改寫了資料目錄的部分內容。

安全的營運模式大致如下：升級前先取 dump 和 snapshot，在預備環境驗證 dump 能乾淨地匯入新版本，在舊版與新版之間比較幾條具代表性的查詢，然後執行切換。由於 Meilisearch 的相關性行為可能在版本之間略有變動——分詞規則、預設排序行為、錯字容忍的啟發式——查詢層級的差異比單純「它能不能啟動」的檢查更有資訊量。把版本號視為 schema 的一部分，並把升級視為需要排練的遷移。

最後，注意 dump 與 snapshot 在成本上的不對稱。Dump 可攜但產生慢、還原也慢；snapshot 雙向都快，但繫結確切的版本與平臺。許多生產環境會定期取 snapshot 做災難復原，並在任何計畫性的版本變更或跨主機環境遷移之前取 dump。知道哪種產物回答哪個問題——「當機後快速還原」對比「搬到新版本或新主機」——就是整項技能所在。

## Key Takeaway

Treat the on-disk index version as part of your schema: snapshots restore fast but are version-locked, while dumps are portable but rebuild from scratch, so rehearse upgrades as migrations.

## Related Concepts
- Dump and snapshot as backup artefacts
- Blue-green reindexing with index swaps

## Diagram
```mermaid
flowchart TD
    A[Old Meilisearch binary] --> B[Export dump]
    B --> C[Portable dump file]
    C --> D[New binary on empty data dir]
    D --> E[Import dump]
    E --> F[Rebuild indexes]
    A --> G[Snapshot of data dir]
    G --> H[Restore only same version]
    F --> I[Version compatible data]
```
