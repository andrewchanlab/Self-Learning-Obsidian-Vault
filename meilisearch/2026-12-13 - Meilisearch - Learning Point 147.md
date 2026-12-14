---
title: "2026-12-13 - Meilisearch - Learning Point 147"
tags:
  - learning
  - meilisearch
created: 2026-12-13
---

# The Cost of a Document: What Actually Gets Indexed and What Gets Ignored

## English

It is tempting to think of a document as a row you store and later read back. In Meilisearch it is closer to a bundle of raw material that the indexing engine must chew through at write time. Every field you send is stored in the document store, but only fields listed in searchableAttributes are tokenised into the inverted index. That distinction matters enormously: a field with a 20 KB HTML blurb that is not searchable still costs disk and still travels over the network on every write, but it does not cost index terms. A field that is searchable costs both.

The inverted index maps each token to the list of document ids containing it, with positional information. So a searchable field with 500 distinct words produces roughly 500 postings entries for that one document. Multiply by a million documents and you can see why 'just make everything searchable' is a trap. Tokenisation also depends on language: a field full of code identifiers, URLs, or base64 strings may produce a huge number of near-unique tokens, each of which is a term nobody will ever search for. Those terms bloat the index and slow down prefix matching, because the engine has more candidate terms to walk.

Nesting has its own tax. A deeply nested JSON object is flattened into dotted paths for filtering and searchable attributes, so a document with a list of fifty nested review objects can quietly become hundreds of attributes. Attribute count is not free: settings that enumerate attributes (searchable, filterable, sortable, displayed) become longer, and the engine has to track more per-document structure. A good rule is to denormalise deliberately: keep the fields you search and filter on at the top level, and either drop or stringify the parts you only display.

There is also a distinction between what is stored and what is returned. The displayedAttributes setting controls which fields come back in search results, but the document store still holds everything you sent. If you need a field only for display on a detail page, consider whether it belongs in the search index at all, or whether you should fetch it from your primary database by id after search. That is a classic split: the search index holds the searchable and rankable skeleton, the primary database holds the full record.

Practically, measure rather than guess. Index a representative sample, look at the index statistics (document count, field distribution, average document size), and compare a fat document shape against a lean one. If your average document is hundreds of kilobytes, every batch import becomes a bandwidth and disk problem, and every settings change that triggers a reindex takes longer. Shaping documents is not premature optimisation; it is the single biggest lever on how pleasant the engine is to operate.

## 中文

人很容易把文件想成一列你存起來、之後讀回的資料。在 Meilisearch 裡，它更像是一堆原料，索引引擎必須在寫入時咀嚼消化。你送的每個欄位都會存進 document store，但只有列在 searchableAttributes 的欄位會被切詞進入倒排索引。這個區別極其重要：一個 20 KB 的 HTML 簡介欄位若不可搜尋，仍然佔磁碟、仍然在每次寫入時經網絡傳輸，但不產生索引詞項；若可搜尋，則兩者都要付。

倒排索引把每個詞項映射到包含它的文件 id 清單，並附帶位置資訊。所以一個有 500 個不同詞的可搜尋欄位，就為該文件產生大約 500 條 posting 記錄。乘以一百萬份文件，你就明白為何「把所有東西都設成可搜尋」是個陷阱。切詞也取決於語言：一個塞滿程式碼識別碼、URL 或 base64 字串的欄位，可能產生大量幾乎唯一的詞項，每個都是永遠沒有人會搜尋的字。這些詞項會令索引膨脹，並拖慢前綴匹配，因為引擎要走訪更多候選詞。

嵌套有它自己的稅。深層嵌套的 JSON 物件會被攤平成點號路徑，用於過濾與可搜尋欄位，所以一份含五十個嵌套 review 物件的文件，可以悄悄變成幾百個屬性。屬性數量不是免費的：枚舉屬性的設定（searchable、filterable、sortable、displayed）會變長，引擎要追蹤更多每文件的結構。好的原則是刻意反正規化：把要搜尋和過濾的欄位放在頂層，只作顯示的部分要麼丟掉、要麼串成字串。

還有「儲存」與「回傳」之別。displayedAttributes 設定控制搜尋結果回傳哪些欄位，但 document store 仍然持有你送的一切。如果某欄位只在詳情頁顯示，就要問它是否該留在搜尋索引裡，還是應該在搜尋後用 id 從主資料庫取回。這是經典的分工：搜尋索引持有可搜尋、可排序的骨架，主資料庫持有完整記錄。

實務上要量度而非猜測。索引一份有代表性的樣本，看索引統計（文件數、欄位分佈、平均文件大小），比較肥與瘦的文件形狀。如果你的平均文件是幾百 KB，每次批次匯入都變成頻寬與磁碟問題，每次觸發重建索引的設定改動都更久。塑造文件不是過早優化，而是決定引擎好不好操作的最大槓桿。

## Key Takeaway

Every field you send costs storage and bandwidth, but only searchable fields cost index terms, so shape documents deliberately and measure index statistics instead of guessing.

## Related Concepts
- Document size and field explosion
- Index statistics as a capacity signal

## Diagram
```mermaid
flowchart TD
    A[Document sent] --> B[Document store]
    A --> C[searchableAttributes check]
    C --> D[Tokenisation]
    D --> E[Inverted index postings]
    C --> F[Non searchable fields]
    F --> B
    B --> G[Disk and network cost]
    E --> H[Index size and term bloat]
```
