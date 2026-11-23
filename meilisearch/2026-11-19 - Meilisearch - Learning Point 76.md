---
title: "2026-11-19 - Meilisearch - Learning Point 76"
tags:
  - learning
  - meilisearch
created: 2026-11-19
---

# Search Preview and the Query Playground: Experimenting Safely Before You Ship

## English

One of the most underrated habits in search engineering is the deliberate experiment: changing one thing, observing the effect, and writing down what happened. Meilisearch's web interface includes a search preview panel that makes this loop almost frictionless. You pick an index, type a query, and see results update as you type, with the ability to toggle filters, adjust the result limit, and inspect the raw response. The reason this matters is that relevance is empirical. You cannot reason your way to the right ranking rules and searchable attribute order from first principles alone; you have to look at what real queries return against real documents and judge whether the order feels right.

The value comes from controlled comparison. Suppose a search for a product name returns the wrong item first. You can remove one searchable attribute from the settings through the settings API, re-run the same query, and see whether the ordering changes. You can add a custom ranking rule and watch how it reshuffles results. You can test whether a filter is accidentally excluding the document you expected. Because each settings change is applied to a live index and takes effect without a full rebuild for many settings, the feedback is fast enough to support genuine experimentation rather than guesswork. The discipline is to change exactly one variable at a time; changing three settings and seeing improvement teaches you nothing about which one helped.

This is also where you discover the difference between settings that are cheap and settings that are expensive. Toggling a filterable attribute or adjusting ranking rules is generally quick, while changes that force a reindex can take much longer on a large dataset. The task queue lets you feel that difference directly: some settings changes take effect instantly, others leave you waiting on a task. That felt experience is far more memorable than a table in the documentation, and it informs how you plan changes in production, where you may need to schedule a reindex during a maintenance window.

A word of caution about experimenting on production data. Settings changes hit a live index: if you change them on the production index, you are changing the real index that real users query. The preview panel itself does not edit settings — it searches the live index — so it is safe to poke at, but the API calls you make behind it are not. The safe pattern is to experiment on a copy. Since Meilisearch supports index swaps, you can build a staging index, tune it freely, and then swap it with the live index once you are satisfied: POST /swap-indexes exchanges documents, primary key, settings and task history between two or more existing indexes, in pairs, atomically — and it cannot create an index name that does not already exist. That gives you the freedom to be reckless in development without risking the user experience. Alternatively, keep a separate development instance seeded with a representative sample of documents.

Finally, treat experiments as data. Keep a short log of the queries you tried, the settings you changed, and what you observed. Over time this becomes an informal relevance test suite, and the queries in it are exactly the ones you should re-run after any settings change or upgrade. The preview panel is not just a toy for demos; used deliberately, it is the cheapest relevance laboratory you will ever have.

## 中文

在搜尋工程中最被低估的習慣之一，是刻意的實驗：改變一件事、觀察效果，並寫下發生了什麼。Meilisearch 的網頁介面包含一個搜尋預覽面板，讓這個循環幾乎零摩擦。你挑選一個索引、輸入查詢，並看著結果隨著你打字而更新，還能切換過濾、調整結果上限，並檢視原始回應。這件事之所以重要，是因為相關性是經驗性的。你無法光憑第一原理推導出正確的排名規則和可供搜尋屬性的順序；你必須看著真實查詢對真實文件回傳什麼，並判斷那個順序感覺對不對。

價值來自受控的比較。假設搜尋某個產品名稱時，錯誤的項目排在第一。你可以透過設定 API 從設定中移除一個可供搜尋的屬性，重新執行同一個查詢，看看順序是否改變。你可以加入一個自訂排名規則，觀察它如何重新洗牌結果。你可以測試某個過濾是否意外排除了你預期的文件。因為每次設定變更都套用到一個活的索引，而且許多設定不需完整重建就能生效，回饋快到足以支撐真正的實驗，而不是憑空猜測。紀律是一次只改變一個變數；改了三個設定然後看到改善，對你了解哪一個有幫助毫無助益。

這也是你發現便宜設定與昂貴設定之間差異的地方。切換一個可供過濾的屬性，或調整排名規則，通常很快，而迫使重新索引的變更在大型資料集上可能久得多。任務佇列讓你直接感受到那種差異：有些設定變更立即生效，其他則讓你等待一個任務。那種親身感受比文件中的一張表格更令人印象深刻，它也影響你如何規劃正式環境中的變更，在那裡你可能需要在維護窗口期間安排重新索引。

關於在正式資料上實驗，有一句警告。設定變更會影響一個活的索引：如果你在正式索引上改動，你就是在變更真實使用者查詢的真實索引。預覽面板本身並不能編輯設定——它只是查詢活的索引——所以隨手戳它是安全的，但它背後的 API 呼叫並不安全。安全的模式是在副本上實驗。由於 Meilisearch 支援索引交換，你可以建立一個預備索引、自由地調校它，然後在滿意後與正式索引交換：POST /swap-indexes 會在兩個或更多既有索引之間成對、原子地交換文件、主鍵、設定與任務歷史——而且它無法建立尚不存在的索引名稱。這讓你在開發時能放手亂試，而不危及使用者體驗。或者，保留一個獨立的開發實例，並餵入具代表性的文件樣本。

最後，把實驗當成資料。保留一份簡短的日誌，記錄你試過的查詢、你改過的設定，以及你觀察到什麼。隨著時間推移，這會變成一套非正式的相關性測試套件，而其中的查詢正是你在任何設定變更或升級後應該重新執行的那些。這個預覽不只是用來示範的玩具；刻意使用它，它就是你所擁有過最便宜的相關性實驗室。

## Key Takeaway

The search preview turns relevance tuning into a controlled one-variable-at-a-time experiment, but the settings changes behind it hit the live index, so experiment on a staging index and swap it in when satisfied.

## Related Concepts
- Index swaps and blue-green reindexing
- Offline relevance evaluation

## Diagram
```mermaid
flowchart TD
    A[Pick Index] --> B[Type Query]
    B --> C[Preview Results Live]
    C --> D[Change One Setting via API]
    D --> E[Re-run Same Query]
    E --> F[Compare Ordering]
    F --> G[Note What Changed]
    G --> D
    F --> H[Ship Confident Config]
```
