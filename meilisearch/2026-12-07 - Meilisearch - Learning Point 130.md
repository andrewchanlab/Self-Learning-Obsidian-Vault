---
title: "2026-12-07 - Meilisearch - Learning Point 130"
tags:
  - learning
  - meilisearch
created: 2026-12-07
---

# Search as a Product Surface: Latency Budgets and Perceived Speed

## English

Search feels instant not because any single operation is free, but because the total time from keystroke to rendered result stays under the threshold where humans notice a delay. That total is a budget, and every component spends from it: the browser's debounce timer, the network round trip, the engine's query time, and the client's rendering. Understanding the budget changes how you build. If your debounce is 300 milliseconds and your round trip is 80 milliseconds and the engine takes 5 milliseconds, the user perceives roughly 385 milliseconds of latency, which is near the edge of feeling instantaneous. Cutting the engine to 1 millisecond saves almost nothing; cutting the debounce to 150 milliseconds halves the perceived delay.

This is why the engine's own speed is necessary but not sufficient. Meilisearch is fast at query time because it does the expensive work at indexing time, but a fast engine behind a slow client is still slow to the user. The practical levers are mostly on the client: debounce keystrokes so you do not fire a request per character, cancel in-flight requests when a newer keystroke arrives so stale responses do not overwrite fresh ones, and render incrementally so the first paint is not blocked by formatting every hit. Each of these is a client-side discipline, not an engine feature.

Network topology matters too. A round trip from a browser to a server on another continent can easily cost 150 to 250 milliseconds, which dwarfs query time. If your users are global, consider placing the search endpoint close to them, or caching frequent queries at the edge. The engine's processingTimeMs tells you how little of the budget it consumes; the rest is yours to manage. Measuring end-to-end latency in the browser, not just server-side, is the only way to know where the budget is going.

There is also a perceived-speed dimension that has nothing to do with milliseconds. Showing a skeleton or keeping previous results visible while new ones load makes the interface feel responsive even when it is technically waiting. Replacing results only when they arrive, rather than clearing the list on every keystroke, avoids the flicker that reads as slowness. These are small choices, but they change how fast the product feels without changing a single number in processingTimeMs.

Finally, treat the latency budget as a design constraint you write down. Decide the maximum acceptable time from keystroke to result, measure it in realistic conditions (cold cache, slow network, large index), and allocate the budget across debounce, network, engine, and render. When a feature would blow the budget, such as a heavy facet computation on every keystroke, you now have a principled reason to defer it or make it opt-in. Speed is not a property of the engine alone; it is a property of the whole path the user's intent travels.

## 中文

搜尋之所以感覺即時，不是因為任何單一操作免費，而是因為從按鍵到畫面渲染的總時間，仍低於人類察覺延遲的門檻。這個總時間是一個預算，每個環節都在花它：瀏覽器的防抖計時器、網路往返、引擎查詢時間，以及客戶端渲染。理解這個預算會改變你建構產品的方式。若你的防抖是 300 毫秒、往返是 80 毫秒、引擎花 5 毫秒，使用者感受到的延遲約 385 毫秒，已接近「感覺即時」的邊緣。把引擎降到 1 毫秒幾乎省不了什麼；把防抖降到 150 毫秒則能把感知延遲減半。

這就是為何引擎本身的速度是必要但不充分的條件。Meilisearch 在查詢時很快，因為它把昂貴的工作放在索引時做；但快引擎配上慢客戶端，對使用者而言仍然是慢。實際的槓桿大多在客戶端：對按鍵做防抖，避免每打一個字就發一次請求；當更新的按鍵到來時取消進行中的請求，避免過期回應覆蓋新結果；逐步渲染，避免格式化每個 hit 阻塞首次繪製。這些都是客戶端的紀律，而不是引擎的功能。

網路拓撲同樣重要。從瀏覽器到另一洲的伺服器，往返輕易就要 150 至 250 毫秒，遠超查詢時間。若你的使用者遍佈全球，可以考慮把搜尋端點放在他們附近，或在邊緣快取常見查詢。引擎的 processingTimeMs 告訴你它只佔預算的一小部分；其餘都是你要管理的。在瀏覽器端量測端到端延遲，而不只是伺服器端，是唯一能知道預算花在哪裡的方法。

還有一個與毫秒無關的「感知速度」維度。顯示骨架畫面，或在新結果載入時保留舊結果，能讓介面即使技術上仍在等待，也感覺靈敏。只在結果抵達時替換，而不是每次按鍵就清空列表，可避免那種讀起來像「慢」的閃爍。這些是小選擇，卻能在 processingTimeMs 一個數字都不變的情況下，改變產品感覺有多快。

最後，把延遲預算當成你寫下來的設計約束。決定從按鍵到結果可接受的最長時間，在真實條件下量測（冷快取、慢網路、大索引），並把預算分配到防抖、網路、引擎與渲染。當某個功能會撐爆預算，例如每次按鍵都做沉重的分面計算，你現在就有原則性的理由延後它，或讓它變成可選。速度不是引擎單獨的屬性，而是使用者意圖所經過的整條路徑的屬性。

## Key Takeaway

Perceived search speed is a whole-path budget, and most of the levers that matter live in the client, not the engine.

## Related Concepts
- Client-Side Caching and Debouncing: Making Instant Search Feel Effortless
- Query-Time Cost Model: What Actually Makes a Search Request Expensive

## Diagram
```mermaid
flowchart TD
    A[Keystroke] --> B[Debounce Timer]
    B --> C[Network Round Trip]
    C --> D[Engine Query Time]
    D --> E[Client Rendering]
    E --> F[Perceived Latency]
    B --> G[Cancel Stale Requests]
    G --> C
    F --> H[Latency Budget]
    D --> H
```
