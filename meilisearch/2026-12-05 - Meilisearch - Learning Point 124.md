---
title: "2026-12-05 - Meilisearch - Learning Point 124"
tags:
  - learning
  - meilisearch
created: 2026-12-05
---

# The Document as a Store, Not Just a Search Record

## English

It is tempting to think of a Meilisearch document as 'the thing being searched' and nothing more — a bag of words fed into an index. But the document is also a storage unit: whatever you put in it comes back out in the search response, unless you explicitly trim it with the attributesToRetrieve parameter. This dual role has real consequences for both relevance and payload size, and it is the source of a common performance mistake.

On the retrieval side, every field you store is a field the engine must read from disk and serialise into JSON for each hit. A document with fifty fields, including a long description and a nested object of metadata, means every search response carries that weight multiplied by the number of hits. If your UI only shows a title, a snippet, and a URL, storing the full HTML body in the document is pure waste — you pay for it in disk, in memory-mapped page reads, and in network bandwidth on every query. The fix is either to store a trimmed version (a pre-computed snippet or summary) or to use attributesToRetrieve to fetch only what you need.

On the relevance side, the document shape determines what the engine can match on. A field listed in searchableAttributes contributes tokens to the index; a field not listed is stored but not searchable. This means you can keep rich display data (images, long prose, timestamps) in the document without it ever affecting ranking, as long as it is excluded from searchableAttributes. Conversely, if you accidentally include a field like an internal ID or a timestamp string in searchableAttributes, users searching for '2024' may get surprising matches from data they never meant to search.

A useful design pattern is the 'two-layer document': a small, searchable core (title, tags, short summary, the fields you actually filter and sort on) plus a reference to the canonical record in your primary database. When a hit is displayed, the client uses the reference to fetch the full record from the source of truth if needed. This keeps the index lean, keeps search responses small, and keeps the search engine doing what it is good at — matching and ranking — rather than acting as a general-purpose document store. It also makes reindexing faster, because there is less data to write. The trade-off is an extra round trip when displaying full details, which is usually acceptable and often cacheable.

## 中文

人們很容易把 Meilisearch 文件想成「被搜尋的東西」而已——一袋餵進索引的詞。但文件同時也是一個儲存單位：你放進去的任何東西都會在搜尋回應中回傳，除非你用 attributesToRetrieve 參數明確裁剪。這種雙重角色對相關性與酬載大小都有實際後果，也是常見效能錯誤的來源。

在檢索方面，你儲存的每個欄位，都是引擎在每次命中時必須從磁碟讀取並序列化成 JSON 的欄位。一份有五十個欄位的文件，包括一段長描述和一個巢狀的元資料物件，意味著每個搜尋回應都要背負這份重量乘以命中數量。如果你的介面只顯示標題、一段摘要和一個網址，把完整的 HTML 內文存進文件就是純粹的浪費——你在磁碟、記憶體映射頁讀取，以及每次查詢的網路頻寬上都要為它付費。解法是把儲存版本精簡（預先算好的摘要或概述），或用 attributesToRetrieve 只取你需要的東西。

在相關性方面，文件的形狀決定引擎能在什麼上面比對。列在 searchableAttributes 中的欄位會貢獻詞元到索引；未列出的欄位會被儲存但不可搜尋。這意味著你可以在文件中保留豐富的顯示資料（圖片、長文、時間戳），只要把它們排除在 searchableAttributes 之外，它們就永遠不會影響排名。反過來說，如果你不小心把內部 ID 或時間戳字串這類欄位放進 searchableAttributes，使用者搜尋「2024」時，可能會從他們根本無意搜尋的資料中得到令人意外的命中。

一個有用的設計模式是「兩層文件」：一個小的、可搜尋的核心（標題、標籤、短摘要、你實際用來過濾和排序的欄位），加上一個指向主要資料庫中正規記錄的參照。當命中被顯示時，用戶端若需要就用這個參照去真實來源取得完整記錄。這讓索引保持精簡、搜尋回應保持小巧，並讓搜尋引擎專注於它擅長的事——比對與排名——而不是扮演通用文件儲存。它也讓重新索引更快，因為要寫入的資料更少。代價是在顯示完整細節時多一次往返，這通常可以接受，而且往往可快取。

## Key Takeaway

A Meilisearch document is both a search record and a storage unit, so store only what you need to retrieve and keep display-only fields out of searchableAttributes.

## Related Concepts
- Shaping Documents for Search: Denormalisation as a Design Choice
- Document Size and Field Explosion

## Diagram
```mermaid
flowchart TD
    A[Document Store] --> B[Searchable Core]
    A --> C[Display Payload]
    B --> D[searchableAttributes]
    D --> E[Index Tokens]
    E --> F[Relevance Ranking]
    C --> G[attributesToRetrieve]
    G --> H[Trimmed Response]
```
