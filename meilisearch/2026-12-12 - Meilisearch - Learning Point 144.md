---
title: "2026-12-12 - Meilisearch - Learning Point 144"
tags:
  - learning
  - meilisearch
created: 2026-12-12
---

# The Search Engine's Debugging Companion: Using Attributes to See What the Engine Saw

## English

When a query returns something strange, the instinct is to guess at relevance. A better habit is to ask the engine to show its work. The search request accepts parameters that change what comes back alongside the hits, and the most useful of these for debugging is the one that asks for the matched positions of query terms inside each hit's attributes. Instead of staring at a ranked list and wondering why a particular document appeared, you can look at which field matched, where in that field the match occurred, and how long the matched span was. That single view turns relevance debugging from folklore into observation.

A concrete example: a query for "wireless mouse" returns a document about a wired mouse at position one. You suspect the typo tolerance is over-eager. Asking for match positions shows the engine matched "wire" inside "wired" as a prefix, and matched "mouse" normally, but the document ranked above a true wireless mouse because of a custom ranking rule on sales count. Without the match positions you might spend an hour tuning typo tolerance; with them you see the real cause in seconds. The same technique reveals when a searchable attribute you thought was excluded is actually being searched, or when a synonym you added is quietly rewriting the query.

The response also carries a per-hit ranking score and, when requested, a breakdown of which ranking rules contributed to the order. The score itself is a single number that is useful for sorting hits in your own UI, but the breakdown is what teaches you the engine's behaviour. Reading the breakdown for a handful of queries is the fastest way to internalise how the default rules interact: how many-words matches outrank proximity, how attribute position acts as a tiebreaker, and where exactness fits in. Once you have seen the same pattern three or four times, you stop being surprised by results.

Another lever is the ability to restrict which attributes are returned in each hit. This is not only a bandwidth optimisation. When you are debugging, returning only the fields you care about makes the response readable and prevents a wall of nested JSON from hiding the one field you wanted to inspect. In production, the same parameter is a privacy tool: you can keep sensitive fields out of the index's searchable surface and out of the response, so a leaked API key cannot exfiltrate them through search.

Treat these parameters as instruments rather than features. Build a small internal page or script that runs a query with match positions and ranking details enabled, and use it whenever a result surprises you. The goal is to replace intuition about relevance with evidence, and the engine is unusually generous about handing you that evidence if you ask.

## 中文

當一個查詢回傳奇怪的結果，本能反應是去猜相關性。更好的習慣是請引擎展示它的推理過程。搜尋請求接受一些參數，用來改變命中結果旁邊會回傳什麼，而其中對除錯最有用的，是要求顯示查詢詞在每個命中結果屬性中的匹配位置。與其盯著一個排名清單、納悶為何某份文件會出現，你可以看到是哪個欄位匹配、匹配發生在該欄位的哪個位置、以及匹配的跨度有多長。這一個視圖就把相關性除錯從口耳相傳變成觀察。

一個具體例子：查詢「wireless mouse」把一份關於有線滑鼠的文件排在第一。你懷疑是錯字容忍太激進。要求匹配位置後，會顯示引擎把「wired」裡面的「wire」當作前綴匹配了，也正常匹配了「mouse」，但這份文件排在真正的無線滑鼠之上，是因為一條關於銷量的自訂排名規則。沒有匹配位置，你可能花一小時調校錯字容忍；有了它，你幾秒內就看到真正的原因。同樣的技術會揭示：你以為被排除的可搜尋屬性其實正在被搜尋，或者你加入的同義詞正在悄悄改寫查詢。

回應也帶有每個命中結果的排名分數，以及在要求時，哪些排名規則促成了這個順序的分解。分數本身是一個單一數字，方便你在自己的 UI 裡排序命中結果，但分解才是教你引擎行為的東西。讀幾個查詢的分解，是內化預設規則如何互動的最快方法：詞數匹配如何壓過鄰近度、屬性位置如何充當決勝條件、精確度在哪裡發揮作用。一旦你見過同一個模式三、四次，你就不再對結果感到意外。

另一個槓桿是限制每個命中結果回傳哪些屬性。這不只是頻寬優化。除錯時，只回傳你在意的欄位會讓回應可讀，並防止一大片嵌套 JSON 藏住你想檢視的那個欄位。在生產環境中，同一個參數是隱私工具：你可以把敏感欄位排除在索引的可搜尋面之外、也排除在回應之外，這樣即使 API 金鑰洩漏，也無法透過搜尋把它們外洩。

把這些參數當作儀器，而不是功能。建一個小型的內部頁面或腳本，開啟匹配位置與排名細節來跑查詢，每當結果令你意外時就用它。目標是用證據取代對相關性的直覺，而只要你開口問，引擎在交出這些證據方面異常慷慨。

## Key Takeaway

Requesting match positions and ranking details turns relevance debugging from guesswork into observation, showing exactly which field matched and which rule decided the order.

## Related Concepts
- The search response as a debugging instrument
- Ranking score details

## Diagram
```mermaid
flowchart TD
    A[Strange query result] --> B[Request match positions]
    B --> C[Engine returns hits with positions]
    C --> D[See which field matched]
    C --> E[See where match occurred]
    C --> F[See matched span length]
    D --> G[Diagnose real cause]
    E --> G
    F --> G
    G --> H[Fix ranking rule or typo tolerance]
```
