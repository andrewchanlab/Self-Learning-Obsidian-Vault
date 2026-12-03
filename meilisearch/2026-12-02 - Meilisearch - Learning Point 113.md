---
title: "2026-12-02 - Meilisearch - Learning Point 113"
tags:
  - learning
  - meilisearch
created: 2026-12-02
---

# The WebSocket Alternative: Why Meilisearch Has No Subscription Channel

## English

Most people assume an instant search engine must push results over a WebSocket. Meilisearch deliberately does not. Its search endpoint is plain HTTP: the client sends a GET or POST with the query, the server answers once with a JSON payload, and the connection is done. There is no server-initiated stream of partial results, no socket to keep alive, and no subscription model to reason about. This is a design commitment, not an oversight. A search request in Meilisearch is typically answered in single-digit milliseconds on modest hardware, so the round trip cost of a fresh HTTP request is often smaller than the overhead of maintaining a persistent socket and reconciling out-of-order pushes.

The practical consequence is that 'instant' is produced on the client side. When you type, your front end fires a request — usually debounced by a hundred milliseconds or so — and renders whatever comes back. If a newer keystroke arrives before the previous response, the client throws the stale response away. This is why libraries like Instant Meilisearch exist: they wrap the raw HTTP calls in the plumbing that makes a stream of independent requests feel like a live feed. The engine itself stays stateless between requests, which is a huge operational win — you can put a load balancer in front of several instances without sticky sessions, and a dropped connection costs nothing because there was never any session state.

Compare this to a system that streams results. A streaming design has to solve ordering (which partial result is newest?), cancellation (how do I stop work for a query the user abandoned?), and backpressure (what if the client cannot consume results as fast as they arrive?). Meilisearch sidesteps all three by making every query a self-contained transaction. If the user types 'meil', then 'meili', then 'meilis', the server does three independent pieces of work. The second may finish after the third on a loaded machine; the client's job is simply to show the last one it asked for.

There is a real trade-off here. For very slow queries — heavy federated multi-search across many indexes, or semantic search with a large embedder — a single long request can feel worse than a progressive stream. Meilisearch's answer is to keep queries fast rather than to make slow queries feel interactive. If you find yourself wanting streaming, that is usually a signal that your query is doing too much in one shot.

For a developer, the mental model is simple: the network layer is boring on purpose. Treat search like any other REST call. Cache aggressively on the client, cancel in-flight requests when the input changes, and never assume the response order matches the request order. The engine gives you speed; the illusion of liveness is your job to build.

## 中文

很多人以為即時搜尋引擎一定要用 WebSocket 推送結果。Meilisearch 刻意唔係咁做。佢嘅搜尋端點係普通 HTTP：客戶端用 GET 或 POST 送查詢，伺服器回一次 JSON，連線就完。冇伺服器主動推送嘅部分結果，冇要保活嘅 socket，亦都冇訂閱模型要你諗。呢個係設計上嘅取態，唔係疏忽。喺一般硬件上，Meilisearch 一個搜尋請求通常幾毫秒就返嚟，所以重新開一個 HTTP 請求嘅來回成本，往往細過維持一條長連線、再處理亂序推送嘅開銷。

實際後果係：「即時」係喺客戶端造出嚟嘅。你打字嗰陣，前端會發請求——通常會做一百毫秒左右嘅防抖（debounce）——然後渲染返嚟嘅結果。如果喺上一個回應返嚟之前有新嘅按鍵，客戶端就會丟棄過時嘅回應。呢個就係 Instant Meilisearch 之類函式庫存在嘅原因：佢哋將原始 HTTP 呼叫包裝成令一連串獨立請求感覺似實時推送嘅管道。引擎本身喺請求之間係無狀態嘅，呢點喺運維上係極大優勢——你可以喺幾個實例前面放負載均衡器而唔需要 sticky session，連線斷咗都冇損失，因為根本冇會話狀態。

同有串流嘅系統比較一下。串流設計要解決排序（邊個部分結果最新？）、取消（用戶放棄咗嘅查詢點樣停止運算？）、同背壓（客戶端消化唔切結果點算？）。Meilisearch 將每個查詢變成自成一體嘅交易，三個問題一次過避開。用戶打「meil」、再打「meili」、再打「meilis」，伺服器做三份獨立工作。喺負載高嘅機器上，第二個可能喺第三個之後先完成；客戶端嘅責任就係只顯示最後問過嗰個。

呢度有真實嘅取捨。對於好慢嘅查詢——例如跨多個索引嘅聯邦多搜尋，或者用大型 embedder 嘅語意搜尋——一個長請求可能真係比漸進式串流更難受。Meilisearch 嘅答案係：與其令慢查詢感覺互動，不如令查詢本身快。如果你發現自己想要串流，通常代表你嘅查詢一次過做太多嘢。

對開發者嚟講，心智模型好簡單：網絡層係刻意做到沉悶。將搜尋當成普通 REST 呼叫。客戶端積極快取，輸入一變就取消在途請求，永遠唔好假設回應次序等於請求次序。引擎負責快；「似實時」嘅錯覺係你嘅工作。

## Key Takeaway

Meilisearch has no push channel by design; instant search is an illusion assembled on the client from fast, independent, stateless HTTP requests.

## Related Concepts
- Client-Side Caching and Debouncing
- The HTTP Contract: Status Codes, Error Payloads, and Idempotency

## Diagram
```mermaid
flowchart TD
    A[User types keystroke] --> B[Client debounces input]
    B --> C[Client sends HTTP GET or POST]
    C --> D[Meilisearch stateless instance]
    D --> E[Single JSON response]
    E --> F[Client renders results]
    F --> G{Newer keystroke arrived}
    G -->|yes| H[Discard stale response]
    G -->|no| F
    H --> B
```
