---
title: "2026-12-02 - Elasticsearch - Learning Point 115"
tags:
  - learning
  - elasticsearch
created: 2026-12-02
---

# Field Aliases and the `copy_to` Alias Pattern: Renaming Fields Without Reindexing

## English

Sooner or later, a field name you chose early turns out to be wrong. Maybe `body` should have been `content`, or `author` should have been `authors` because some documents have several. In a relational database you would rename the column and migrate. In Elasticsearch, a mapping change like that normally means a reindex — and reindexing a large index is expensive, sometimes hours of work. Field aliases exist to let you change the name that queries use without touching the underlying field, and understanding when they help and when they do not is a genuinely useful piece of practical knowledge.

A field alias is declared in the mapping as a new field with a `path` pointing at the real field. For example, you can define `"content": {"type": "alias", "path": "body"}` and from then on, queries against `content` are rewritten internally to `body`. The alias is not a copy — it costs no extra disk space, and it does not change what is indexed. It is purely a query-time indirection. This is useful for two things: renaming a field for external consumers while keeping the internal name stable, and abstracting over a field whose real name differs across indices in a search that spans several indices. If index A stores `body` and index B stores `content`, you can declare an alias in each that maps to a common name, and a single query against the common name works across both.

The limitations are important. A field alias cannot be used in every context — you cannot use it as a target of `copy_to`, you cannot aggregate on an alias in every version, and you cannot use it as a sort field in all cases. It is a query-side convenience, not a full replacement for the real field. It also does not help if you want to change the field's type, analyzer, or indexing options: those are baked into the underlying field and still require a reindex to change. The alias solves naming, not semantics. If your problem is that `body` was indexed as `keyword` when it should have been `text`, a field alias will not save you.

A related and often more powerful pattern is `copy_to`. Where a field alias is a rename, `copy_to` is a fan-in: it copies the values of one or more source fields into a single target field at index time, so that a query against the target searches all of them at once. This is how you build a `full_name` field from `first_name` and `last_name`, or a `search_all` field that concatenates title, tags, and description. The target field is a real indexed field and costs disk space proportional to the data copied into it, but it lets you write a single `match` query instead of a `multi_match` across many fields, which is often simpler and sometimes faster. Unlike aliases, `copy_to` does change what is indexed, so it must be declared before documents are indexed.

Putting them together: aliases handle renames and cross-index harmonisation at query time with no storage cost, while `copy_to` handles fan-in at index time with storage cost but simpler queries. Neither replaces the other, and neither replaces a reindex when the underlying type or analysis is wrong. The practical rule is to think of these as schema-evolution tools with different shapes: if the problem is "what do I call this field," reach for an alias; if the problem is "I want to search several fields together," reach for `copy_to`; if the problem is "I indexed this field wrong," accept the reindex and plan for it with index aliases and a zero-downtime swap.

## 中文

遲早有一天，你早期選的欄位名稱會被證明是錯的。也許 `body` 應該叫 `content`，或者 `author` 應該叫 `authors`，因為有些文件有好幾位作者。在關聯式資料庫裡，你會重新命名欄位並遷移。在 Elasticsearch 裡，這樣的 mapping 變更通常意味著 reindex——而對一個大索引 reindex 很貴，有時要花好幾個小時。欄位別名（field alias）的存在，就是讓你改變查詢使用的名稱，而不必碰底層欄位；理解它何時有幫助、何時沒用，是真正實用的知識。

欄位別名在 mapping 裡宣告成一個新欄位，用 `path` 指向真正的欄位。例如你可以定義 `"content": {"type": "alias", "path": "body"}`，從此針對 `content` 的查詢會在內部改寫成針對 `body`。別名不是複本——它不佔額外磁碟空間，也不改變被索引的內容。它純粹是查詢階段的間接指向。這對兩件事有用：為外部使用者重新命名欄位，同時讓內部名稱保持穩定；以及在跨多個索引的搜尋中，抽象化一個在每個索引裡真實名稱都不同的欄位。如果索引 A 存 `body`、索引 B 存 `content`，你可以在各自索引宣告一個別名，對應到共同名稱，於是針對共同名稱的單一查詢就能同時作用於兩者。

限制很重要。欄位別名不能用在所有情境——你不能把它當成 `copy_to` 的目標，也不是在所有版本都能對別名做聚合，某些情況下也不能把它當排序欄位。它是查詢端的便利工具，不是真實欄位的完整替代品。如果你要改的是欄位的型別、分析器或索引選項，它也幫不上忙：那些都烙在底層欄位裡，仍然需要 reindex 才能改。別名解決的是命名，不是語意。如果你的問題是 `body` 被索引成 `keyword` 而它本該是 `text`，欄位別名救不了你。

一個相關且往往更強大的模式是 `copy_to`。如果說欄位別名是重新命名，`copy_to` 就是匯聚：它在索引階段把一個或多個來源欄位的值複製到單一目標欄位，於是針對目標欄位的查詢會一次搜尋全部。這就是你從 `first_name` 和 `last_name` 建立 `full_name` 欄位、或從標題、標籤、描述串接出 `search_all` 欄位的方法。目標欄位是真正被索引的欄位，佔用的磁碟空間與複製進去的資料成正比，但它讓你寫單一 `match` 查詢，而不必對多個欄位做 `multi_match`，這往往更簡單、有時也更快。與別名不同，`copy_to` 確實改變被索引的內容，所以必須在文件被索引之前宣告。

綜合起來：別名在查詢階段處理重新命名與跨索引統一，沒有儲存成本；`copy_to` 在索引階段處理匯聚，有儲存成本但查詢更簡單。兩者不能互相取代，也都不能取代 reindex——當底層型別或分析是錯的時候。實務原則是把它們想成形狀不同的 schema 演化工具：如果問題是「這個欄位我該叫什麼」，用別名；如果問題是「我想一次搜尋好幾個欄位」，用 `copy_to`；如果問題是「我把這個欄位索引錯了」，那就接受 reindex，並用索引別名和零停機切換來規劃它。

## Key Takeaway

Field aliases rename at query time for free, `copy_to` fans in at index time for a storage cost, and neither can rescue a field that was indexed with the wrong type.

## Related Concepts
- Copy_to and Multi-Fields: Building Composite Search Fields Without Duplicating Data
- Index Aliases and Zero-Downtime Reindexing

## Diagram
```mermaid
flowchart TD
    A[Query uses alias content] --> B[Alias declared in mapping]
    B --> C[Alias path points to body]
    C --> D[Query rewritten internally]
    D --> E[Real field body searched]
    E --> F[No extra disk space]
    E --> G[No reindex needed]
    B --> H[Works across multiple indices]
```
