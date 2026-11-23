---
title: "2026-11-22 - Elasticsearch - Learning Point 85"
tags:
  - learning
  - elasticsearch
created: 2026-11-22
---

# Building a Search UI on Top of Elasticsearch: Debouncing, Suggestions, and the Feedback Loop

## English

A search engine is only half the product; the other half is the interface that talks to it. The moment you wire an input box to a live query, you discover a set of problems that no amount of query tuning will solve: every keystroke fires a request, results flicker as responses arrive out of order, and the user sees a stale result set from three characters ago. The first line of defence is debouncing — wait a short interval (typically 150–300ms) after the last keystroke before sending the query. This collapses 'e','el','ela','elas' into a single request for 'elas'. The second is cancellation: if a new query fires before the previous one returns, abort the old request (via `AbortController` in browsers) so its late response cannot overwrite the newer one.

For the typeahead experience specifically, Elasticsearch offers three suggester types, and they are not interchangeable. The `term` suggester corrects spelling based on edit distance over the indexed terms — good for 'did you mean' on a submitted query, not for prefix completion. The `phrase` suggester is similar but works on whole phrases. The `completion` suggester is the one built for autocomplete: it uses a specialised data structure (a finite state transducer, FST) that is loaded into memory and supports very fast prefix lookups, including fuzzy matching and context filtering (e.g., only suggest products in the current category). The trade-off is that completion fields must be declared in the mapping with a specific type and are not analysed the same way as normal text — you populate them with an array of suggestion strings at index time.

Beyond raw suggestions, a good search UI does more than pass keystrokes through. It tracks what users actually click, and that click data feeds back into relevance. Elasticsearch exposes this through the search application and behavioural analytics tooling, but even without those, the simplest version is: log (query, clicked document ID) pairs, then use them to boost results that historically got clicked for similar queries. This is the difference between a search engine that returns 'technically matching' results and one that returns 'results people wanted'.

Query-time behaviour also needs UI cooperation. If you use `search_after` for pagination, you must carry the sort values and PIT (point-in-time) ID through the UI state — a page reload that loses them will silently reset the user to page one. If you use highlighting, you get back fragments with `<em>` tags by default, which you must sanitise before rendering to avoid XSS. If you use `track_total_hits: false`, you get a much faster query but lose the exact total count, so your 'about 1,200 results' label has to say 'about' honestly. Each of these is a small decision with a visible user-facing consequence.

Finally, the UI must handle the empty state gracefully. An empty result set is not a bug — it may mean the user typed a typo, or the filters excluded everything, or the index genuinely has no match. A good interface distinguishes these: offer a spelling suggestion if the term suggester found one, show which filters are active and how to remove them, and offer a fallback to a broader query. The engine gives you the raw materials; the interface is where search actually becomes useful or frustrating.

## 中文

搜尋引擎只是產品的一半；另一半是與它對話的介面。當你把輸入框接上即時查詢的那一刻，就會發現一組光靠查詢調校解決不了的問題：每個按鍵都觸發一次請求、回應亂序抵達導致結果閃爍、使用者看到的是三個字元之前的過期結果。第一道防線是去抖（debouncing）——在最後一次按鍵後等一小段時間（通常 150–300 毫秒）再送出查詢。這會把「e」「el」「ela」「elas」壓成對「elas」的單一請求。第二道是取消：若新查詢在上一個回應回來前就觸發，就中止舊請求（瀏覽器可用 `AbortController`），讓它的遲到回應無法覆蓋較新的結果。

專就 typeahead 體驗而言，Elasticsearch 提供三種 suggester，而且它們不能互換。`term` suggester 依索引詞項的編輯距離做拼字修正——適合送出查詢後的「你是不是想找」，不適合前綴補全。`phrase` suggester 類似，但作用於整個片語。`completion` suggester 才是為自動完成而生：它使用一種特殊資料結構（有限狀態轉換器，FST），載入記憶體並支援極快的前綴查詢，包含模糊比對與情境過濾（例如只建議目前分類下的產品）。代價是 completion 欄位必須在 mapping 中以特定型別宣告，且不會像一般文字那樣被分析——你在索引時用一組建議字串陣列填入它。

除了原始建議，好的搜尋 UI 做的事不只把按鍵透傳。它記錄使用者實際點了什麼，而這些點擊資料會回饋到相關性。Elasticsearch 透過 search application 與行為分析工具提供這條路，但即使沒有那些，最簡單的版本是：記錄（查詢、被點文件 ID）配對，再用它們提升歷史上對相似查詢曾被點擊的結果。這就是「技術上相符」的搜尋引擎與「回傳人們想要的結果」的搜尋引擎之間的差別。

查詢時行為也需要 UI 配合。若你用 `search_after` 做分頁，就必須把排序值與 PIT（point-in-time）ID 貫穿在 UI 狀態中——一次遺失它們的頁面重載，會無聲地把使用者重設回第一頁。若你用 highlighting，預設會拿回帶 `<em>` 標籤的片段，渲染前必須消毒以避免 XSS。若你用 `track_total_hits: false`，查詢快得多但失去精確總數，於是你的「約 1,200 筆結果」標籤就得誠實地說「約」。這些每一個都是小小決定，卻有看得見的使用者後果。

最後，UI 必須優雅處理空狀態。空結果集不是 bug——它可能代表使用者打錯字、篩選條件排除了全部，或索引真的沒有符合項。好的介面會區分這些：若 term suggester 找到建議就提供拼字建議、顯示哪些篩選條件生效以及如何移除、並提供退回較寬鬆查詢的選項。引擎給你原料；介面才是搜尋真正變得有用或令人挫折的地方。

## Key Takeaway

A search UI is a state machine on top of the engine: debounce input, cancel stale requests, choose the right suggester for the job, and treat the empty state as a first-class design case.

## Related Concepts
- Suggesters: Autocomplete, Spell Correction, and the Structures Behind Them
- Scroll, search_after, and PIT: Three Ways to Walk Through Results

## Diagram
```mermaid
flowchart TD
    A[User types keystroke] --> B[Debounce 150 to 300 ms]
    B --> C{New query before previous returns}
    C -->|yes| D[Abort old request]
    C -->|no| E[Send query to Elasticsearch]
    D --> E
    E --> F[Completion suggester FST prefix lookup]
    F --> G[Render results and suggestions]
    G --> H[Track clicks feed back to relevance]
```
