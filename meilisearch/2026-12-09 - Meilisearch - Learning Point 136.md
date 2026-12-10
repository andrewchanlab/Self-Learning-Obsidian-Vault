---
title: "2026-12-09 - Meilisearch - Learning Point 136"
tags:
  - learning
  - meilisearch
created: 2026-12-09
---

# The Search Preview in the Dashboard and the Habit of Testing Queries Before You Ship

## English

Meilisearch ships with a built-in web interface served by the same binary, usually reachable at the root of the instance in a browser. It is not a full admin console in the sense of user management, but it does let you browse indexes, inspect documents, edit settings, and — most usefully — run searches interactively and see the raw JSON response. For anyone tuning relevance, this is the fastest feedback loop available: change a ranking rule or a synonym, run a query, look at the order of hits, repeat.

The key insight is that the dashboard exercises exactly the same HTTP API your application uses. There is no privileged internal path; the preview sends a search request with a query object and renders the response envelope. That means anything you observe there — the `estimatedTotalHits`, the `processingTimeMs`, the `_formatted` snippets, the ranking score details if you ask for them — is what your client will receive. A bug that appears in the dashboard will appear in production, and a query that looks wrong there is genuinely wrong rather than a rendering artefact.

The habit worth building is a small library of golden queries per index: the searches your users actually type, with the results you expect at the top. Run them in the dashboard after any settings change. Because settings changes can trigger a reindex, the results may not be visible immediately — the dashboard reflects the index as it currently is, so you may need to wait for the settings task to finish before the new behaviour appears. Confusing a pending task with a broken setting is a common source of wasted debugging time.

The dashboard is also the sanest place to explore unfamiliar query parameters. Rather than writing a script to test whether `attributesToRetrieve` interacts oddly with `attributesToHighlight`, paste a query object in and read the response. Because the request and response are visible side by side, it teaches the shape of the API faster than reading documentation alone. This is especially true for nested objects like `_formatted`, whose structure is easier to see than to describe.

Two cautions. First, the dashboard is a development and inspection tool, not a production surface; do not expose an instance with the master key to the open internet just because the UI is convenient. Second, do not let the dashboard become the only place your relevance is tested. Export your golden queries into an automated test that runs against a staging index, so a settings change that improves one query but breaks ten others gets caught by a machine rather than by a user.

## 中文

Meilisearch 內建一個由同一個執行檔提供的網頁介面，通常可在例項的根路徑用瀏覽器開啟。它不是那種包含使用者管理的完整後臺，但它讓你瀏覽索引、檢視檔案、編輯設定，而且最有用的是——互動式地執行搜尋並看到原始 JSON 回應。對任何正在調整相關性的人來說，這是最快的回饋迴路：改一條排名規則或一個同義詞、跑一次查詢、看命中結果的順序、再重複。

關鍵洞察是：這個儀錶板走的正是你的應用程式所用的同一套 HTTP API。沒有什麼特權內部通道；預覽介面送出一個帶查詢物件的搜尋請求，然後渲染回應信封。這意味著你在那裡觀察到的一切——`estimatedTotalHits`、`processingTimeMs`、`_formatted` 片段，以及你要求時才出現的排名分數細節——就是你的客戶端會收到的東西。在儀錶板出現的 bug 也會在生產環境出現，而在那裡看起來錯的查詢是真的錯，不是渲染假象。

值得養成的習慣，是為每個索引建立一小組黃金查詢：你的使用者真正會輸入的搜尋，以及你期望排在最前面的結果。任何設定變更之後都在儀錶板跑一次。由於設定變更可能觸發重建索引，結果未必即時可見——儀錶板反映的是索引當下的狀態，所以你可能要等設定任務完成，新行為才會出現。把待處理的任務誤當成壞掉的設定，是浪費除錯時間的常見來源。

儀錶板也是探索陌生查詢引數最合理的地方。與其寫指令碼去測試 `attributesToRetrieve` 會不會和 `attributesToHighlight` 奇怪地互動，不如把查詢物件貼進去然後讀回應。因為請求與回應並排可見，它教會你 API 的形狀比單讀檔案快得多。對 `_formatted` 這類巢狀物件尤其如此，它的結構用看的比用講的容易明白。

兩點告誡。第一，儀錶板是開發與檢視工具，不是生產介面；不要因為 UI 方便，就把帶著 master key 的例項暴露在公開網際網路上。第二，不要讓儀錶板成為你測試相關性的唯一地方。把黃金查詢匯出成自動化測試，對預備環境的索引執行，這樣一個改善了一條查詢卻弄壞十條查詢的設定變更，會由機器抓到，而不是由使用者抓到。

## Key Takeaway

The built-in dashboard speaks the same HTTP API as your app, making it the fastest place to iterate on relevance — as long as you eventually move those golden queries into automated tests.

## Related Concepts
- Golden query regression tests
- Search response envelope

## Diagram
```mermaid
flowchart TD
    A[Open Dashboard in Browser] --> B[Browse Index and Inspect Documents]
    B --> C[Edit Settings or Synonyms]
    C --> D[Run Golden Query in Search Preview]
    D --> E[Read Raw JSON Response]
    E --> F{Results Match Expected}
    F -->|No| C
    F -->|Yes| G[Wait for Settings Task to Finish]
    G --> H[Ship Query to Production]
```
