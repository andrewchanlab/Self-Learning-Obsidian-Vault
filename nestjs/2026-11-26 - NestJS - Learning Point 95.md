---
title: "2026-11-26 - NestJS - Learning Point 95"
tags:
  - learning
  - nestjs
created: 2026-11-26
---

# NestJS on the Edge: GraphQL Subscriptions, SSE and Long-Lived Connections

## English

Most NestJS material focuses on request/response HTTP, where a handler runs, returns a value, and the connection closes. Long-lived transports break that assumption. Three common shapes matter: Server-Sent Events (SSE), where the server keeps an HTTP response open and pushes text frames; WebSocket gateways, where a single socket multiplexes many messages; and GraphQL subscriptions, which are typically built on top of WebSockets. In NestJS, SSE is a controller method marked with the `@Sse()` decorator that returns an Observable (a stream of values from RxJS); the framework subscribes to it and writes each emission as an event frame. Without the decorator the method is just an ordinary HTTP handler and its Observable would be serialised as a plain response, not streamed. WebSocket gateways use `@WebSocketGateway()` with `@SubscribeMessage()` handlers, and the adapter (socket.io by default, or the `ws` adapter) decides the wire protocol. GraphQL subscriptions use `@Subscription()` in a resolver and a PubSub engine to fan out events.

The key mental shift is that these transports do not have a natural 'one request, one response' lifecycle, so several framework features behave differently. Guards and interceptors still run, but they run per message or per subscription event, not per HTTP request. Since NestJS v12, gateways can use request-scoped providers: Nest creates one instance of the request-scoped dependency per *connected socket*, tied to the connection's lifetime and destroyed on disconnect — not one per message. The cost is therefore one instantiation per connection, so singleton providers with explicit per-connection state are still usually the better default. Exception filters still apply, but the 'response' they write to is a socket frame or an SSE event, not an HTTP body, so error shapes must be designed deliberately.

Backpressure is the second big difference. With HTTP, the client either waits or times out. With SSE and WebSockets, a slow client can accumulate messages in server memory until the process runs out. A practical pattern is to attach a bounded buffer per connection, drop or coalesce events when the buffer is full, and close the connection if the client falls too far behind. For subscriptions, the PubSub layer should also be bounded; an unbounded in-memory PubSub under load is a memory leak with extra steps.

Reconnection is the third. SSE clients reconnect automatically but lose any events emitted during the gap unless you send an `id:` field and support replay with the `Last-Event-ID` header. Reconnection behaviour depends on the client and the adapter: the socket.io client reconnects automatically by default, with exponential backoff (`reconnection: true`, `reconnectionAttempts: Infinity`, `reconnectionDelay` growing from 1000ms to a 5000ms cap with jitter), while the raw `ws` client has no automatic reconnection and you must implement the backoff yourself. Either way the server must decide whether to replay missed messages or start fresh. GraphQL subscriptions inherit the same problem. A common solution is a short replay window (for example, the last N seconds of events per topic) backed by Redis Streams or a similar log, so reconnecting clients can catch up without holding unbounded history.

Finally, think about deployment. Long-lived connections pin a socket to a specific process, so a load balancer must support sticky sessions or the transport must be stateless (for example, SSE backed by a shared PubSub). Horizontal scaling requires that events reach whichever instance holds the client's connection, which is why external PubSub (Redis, NATS, Kafka) is standard. If your NestJS app is behind a serverless platform with short execution limits, SSE and WebSockets may not be viable at all, and polling or a dedicated realtime service is the honest answer.

## 中文

大部分 NestJS 教材都聚焦於請求／回應式的 HTTP：處理器執行、回傳值、連線關閉。長連線傳輸打破了這個假設。三種常見形態值得留意：伺服器推送事件（Server-Sent Events，SSE），伺服器保持一個 HTTP 回應開啟並推送文字訊框；WebSocket 閘道，單一 socket 多工處理多條訊息；以及 GraphQL 訂閱，通常建構在 WebSocket 之上。在 NestJS 裡，SSE 係一個用 `@Sse()` 裝飾器標記嘅控制器方法，回傳 Observable（RxJS 的值串流），框架訂閱它，每次發射就寫成一個事件訊框。冇咗個裝飾器，佢就只係一個普通 HTTP 處理器，佢個 Observable 會被序列化成一般回應，而唔係串流。WebSocket 閘道用 `@WebSocketGateway()` 配合 `@SubscribeMessage()` 處理器，而介面卡（預設 socket.io，或 `ws` 介面卡）決定線路協定。GraphQL 訂閱則在解析器用 `@Subscription()` 加 PubSub 引擎來廣播事件。

關鍵的心態轉變是：這些傳輸沒有天然的「一請求一回應」生命週期，所以幾個框架特性行為會不同。守衛與攔截器仍會執行，但是按每條訊息或每個訂閱事件執行，而非按每個 HTTP 請求。由 NestJS v12 開始，gateway 可以用請求作用域供應器：Nest 會為每個**已連線嘅 socket** 建立一份請求作用域依賴例項，生命週期同連線相同，斷線時銷毀——唔係每條訊息一個。所以成本係「每條連線一次」，因此預設仍然應該用單例供應器，並把每連線狀態明確存放喺一個請求作用域供應器入面。例外過濾器仍適用，但它寫入的「回應」是 socket 訊框或 SSE 事件，不是 HTTP 主體，所以錯誤形狀必須刻意設計。

背壓是第二個大差異。HTTP 下客戶端要麼等待、要麼逾時。SSE 與 WebSocket 下，慢速客戶端會讓訊息在伺服器記憶體累積，直到行程耗盡記憶體。實務模式是為每條連線附加有界緩衝區，緩衝滿時丟棄或合併事件，客戶端落後太多就關閉連線。訂閱方面，PubSub 層也該有界；高負載下無界的記憶體 PubSub 就是一個換了包裝的記憶體洩漏。

重連是第三點。SSE 客戶端會自動重連，但若你不送 `id:` 欄位並以 `Last-Event-ID` 標頭支援重播，斷線期間發出的事件就會遺失。重連行為視乎客戶端同介面卡而定：socket.io 客戶端預設會自動重連，仲有指數退避（`reconnection: true`、`reconnectionAttempts: Infinity`、`reconnectionDelay` 由 1000ms 逐步增長到 5000ms 上限並帶隨機抖動）；而原生 `ws` 客戶端就冇自動重連，要你自己實作退避。無論邊種情況，伺服器都要決定是重播漏掉的訊息還是重新開始。GraphQL 訂閱繼承同樣問題。常見解法是短暫重播視窗（例如每個主題最近 N 秒的事件），以 Redis Streams 或類似日誌支撐，讓重連客戶端能追上而不必保留無界歷史。

最後考慮部署。長連線把 socket 釘在某個行程上，所以負載平衡器必須支援黏性工作階段，否則傳輸本身要無狀態（例如 SSE 由共享 PubSub 支撐）。水平擴充套件要求事件能到達持有客戶端連線的那個例項，這就是外部 PubSub（Redis、NATS、Kafka）成為標準做法的原因。若你的 NestJS 應用跑在有短執行時限的無伺服器平臺上，SSE 與 WebSocket 可能根本不可行，輪詢或專用的即時服務才是誠實的答案。

## Key Takeaway

Long-lived transports like SSE, WebSockets and GraphQL subscriptions reuse NestJS guards and filters but change the cost model, so you must design for backpressure, reconnection and stateless horizontal scaling.

## Related Concepts
- Backpressure in streaming APIs
- Redis PubSub for horizontal scaling

## Diagram
```mermaid
flowchart TD
    A[Client Connects] --> B{Transport Type}
    B --> C[SSE Observable]
    B --> D[WebSocket Gateway]
    B --> E[GraphQL Subscription]
    C --> F[Controller Subscribes]
    D --> G[Adapter Chooses Protocol]
    E --> H[PubSub Fans Out]
    F --> I[Bounded Buffer Per Connection]
    G --> I
    H --> I
```
