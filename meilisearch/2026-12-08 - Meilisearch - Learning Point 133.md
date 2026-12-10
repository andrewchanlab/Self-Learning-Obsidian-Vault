---
title: "2026-12-08 - Meilisearch - Learning Point 133"
tags:
  - learning
  - meilisearch
created: 2026-12-08
---

# What a Document Costs: Field Count, Nesting, and the Hidden Tax on Every Write

## English

It is tempting to think of a document as an inert blob: you put it in, and the engine does the same amount of work regardless of its shape. In reality, the cost of indexing a document scales with how many fields it has, how deeply those fields nest, and how much text each field contains. Understanding this helps you design records that are both cheap to write and fast to search, and it explains why two applications with the same number of documents can have very different indexing throughput.

Every field you mark as searchable becomes part of the inverted index. That means its text is tokenised, and each token is added to a data structure that maps the token to the documents containing it, along with positional information. A document with twenty searchable text fields produces roughly twenty times the tokenisation work of a document with one, and it inflates the index size accordingly. Fields that are not searchable still have to be stored and, if they are filterable or sortable, they get their own auxiliary structures. So a wide document is expensive even when most of its fields are not searched.

Nesting makes this worse in a subtle way. Meilisearch has no notion of subdocuments: when a field holds an array of objects, the engine flattens the structure to the document root using dot notation, so `"items": [{"name": "foo"}, {"name": "bar"}]` becomes the single field `"items.name": ["foo", "bar"]`. A product with fifty variants, each with a name, a SKU, and a description, can quietly turn into hundreds of indexable values under flattened keys. The engine has to walk the whole structure, decide what is a token, and store the results. Because flattening collapses each array element into the same key, the relationship between elements (which name belonged to which SKU) is lost at index time — and deeply nested structures also make it harder to reason about which field contributed to a match, which complicates relevance tuning later.

The practical pattern is to denormalise deliberately but keep the searchable surface narrow. Store the full record, but mark only the fields users actually type into as searchable. Keep large blobs — HTML bodies, long descriptions, base64 images — out of the index entirely, or store them in an external store and keep only a short snippet and an ID in Meilisearch. If you need to search long text, consider whether prefix matching on a title and a short summary is enough, rather than indexing the entire body.

There is a second-order effect on the write path. Because the engine must parse and process every field, a wide document also slows down task processing, which in turn lengthens the window during which the task queue is busy. In a bulk import, this compounds: a hundred thousand wide documents can take much longer than a hundred thousand narrow ones, and the latency impact on concurrent searches lasts correspondingly longer.

The takeaway is that document shape is a performance decision, not just a data-modelling one. Keep searchable fields few and meaningful, avoid needless nesting, and move bulky payloads out of the index. Your write throughput and your search latency both benefit.

## 中文

我們很容易把文件想像成一團惰性的資料：放進去就好，引擎無論其形狀如何都做同樣多的工作。實際上，索引一份文件的成本，會隨著它有多少欄位、欄位嵌套得多深、每個欄位有多少文字而增加。理解這點有助你設計既便宜寫入、又快速搜尋的記錄，也解釋了為何兩個文件數量相同的應用，索引吞吐量可以差天共地。

每一個你標記為可搜尋的欄位，都會成為倒排索引的一部分。這意味著它的文字會被分詞，每個詞元會被加入一個資料結構，把詞元映射到包含它的文件，並附帶位置資訊。一份有二十個可搜尋文字欄位的文件，分詞工作量約是一份只有一個欄位文件的二十倍，索引大小也相應膨脹。不可搜尋的欄位仍要儲存，若它們可過濾或可排序，還會有自己的輔助結構。所以一份寬文件即使大部分欄位不被搜尋，仍然昂貴。

嵌套會以微妙的方式令情況更差。Meilisearch 沒有「子文件」的概念：當某欄位存放物件陣列，引擎會用點記法把結構攤平到文件根層，所以 `"items": [{"name": "foo"}, {"name": "bar"}]` 會變成單一欄位 `"items.name": ["foo", "bar"]`。一件有五十個變體、每個變體有名稱、SKU 和描述的產品，可以悄悄變成數百個位於攤平鍵名之下的可索引值。引擎要走遍整個結構、判斷什麼是詞元、儲存結果。由於攤平會把每個陣列元素收進同一個鍵，元素之間的對應關係（哪個名稱屬於哪個 SKU）在索引階段就消失了；而深層嵌套也令你更難推斷哪個欄位導致命中，令日後的相關性調校更複雜。

實務上的模式是：刻意反正規化（denormalise），但保持可搜尋面狹窄。儲存完整記錄，但只把用戶真正會輸入的欄位標為可搜尋。把大型 blob——HTML 正文、長描述、base64 圖片——完全排除在索引之外，或存到外部儲存，只在 Meilisearch 保留簡短摘要和一個 ID。若你需要搜尋長文，先考慮對標題和短摘要做前綴匹配是否已足夠，而不是索引整段正文。

寫入路徑還有二階效應。因為引擎必須解析和處理每個欄位，寬文件也會拖慢任務處理，繼而延長任務佇列忙碌的時間。在批量匯入中這會疊加：十萬份寬文件可以比十萬份窄文件慢得多，對並行搜尋的延遲影響也相應持續更久。

要點是：文件形狀是效能決策，不只是資料建模決策。保持可搜尋欄位少而有意義、避免無謂嵌套、把龐大載荷移出索引。寫入吞吐量和搜尋延遲都會得益。

## Key Takeaway

Indexing cost scales with field count, nesting depth, and text volume, so keep the searchable surface narrow and move bulky payloads out of the index.

## Related Concepts
- Denormalisation for search
- Inverted index size

## Diagram
```mermaid
flowchart TD
    A[Document Shape] --> B[Field Count]
    A --> C[Nesting Depth]
    A --> D[Text Volume]
    B --> E[Searchable Fields Tokenized]
    C --> F[Array Elements Indexed]
    D --> E
    E --> G[Inverted Index Size]
    F --> G
    G --> H[Write Cost Rises]
```
