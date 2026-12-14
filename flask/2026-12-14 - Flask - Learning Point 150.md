---
title: "2026-12-14 - Flask - Learning Point 150"
tags:
  - learning
  - flask
created: 2026-12-14
---

# Keep-Alive, Connection Reuse, and What Lives Between Requests

## English

In HTTP/1.0, every request opened a fresh TCP connection and closed it afterwards. That is expensive: a TCP handshake costs a round trip, and with TLS on top you pay several more. HTTP/1.1 introduced persistent connections by default — the same TCP socket carries many request/response pairs in sequence, one after another, as long as neither side closes it. The Connection: close header is how either party opts out. This is called keep-alive, and it is why your browser can load a page with forty assets without forty handshakes.

For a Flask developer, keep-alive has two consequences worth internalising. The first is performance: connection reuse is one of the biggest wins available, and it happens automatically if your deployment is sane. The second is subtler and more dangerous — the temptation to assume that state persists between requests on the same connection. It does not. Flask's request context is pushed at the start of each request and popped at the end; g is cleared; request is a fresh object. Even if the same TCP socket serves two consecutive requests from the same client, Flask treats them as completely unrelated. This is by design, because a connection can be reused by a different user behind a proxy, or a client can open a second connection at any moment.

The corollary is that anything you want to remember across requests must live somewhere durable: a session cookie (signed, client-side), a server-side session store, a database row, or a cache like Redis. Putting an object on a module-level global and expecting it to be per-user is a bug that will pass your tests and fail in production the moment two users hit the app simultaneously. Similarly, mutating a global list to accumulate per-request data is a race condition waiting to happen under any threaded server.

There is a related operational detail: idle timeouts. Servers and load balancers close idle keep-alive connections after a configured period (often 5 to 75 seconds depending on the stack). If your client holds a connection open longer than the server's timeout and then sends a request, it may get a connection reset — a classic source of intermittent 'connection reset by peer' errors that are not your application's fault. Well-behaved HTTP clients retry idempotent requests in this situation, which is another reason GET and PUT should be safe to repeat.

Finally, note that HTTP/2 changes the picture: a single connection multiplexes many concurrent streams, so requests interleave rather than queue. Flask does not speak HTTP/2 itself; your reverse proxy (Nginx, Caddy, a cloud load balancer) terminates HTTP/2 and speaks HTTP/1.1 to your WSGI server. That means the keep-alive behaviour you actually experience in production is between the proxy and Gunicorn, not between the browser and Flask — worth knowing when you tune worker counts and timeouts.

## 中文

在 HTTP/1.0 裡，每個請求都開一條全新的 TCP 連線，用完即關。這很貴：一次 TCP 握手就是一個往返，加上 TLS 還要再多幾個。HTTP/1.1 預設引入持久連線——同一條 TCP socket 依序承載多個請求／回應配對，只要雙方都不關它。Connection: close 標頭就是任一方選擇退出的方式。這叫 keep-alive，也是為什麼瀏覽器載入一個有四十個資源的頁面，不必做四十次握手。

對 Flask 開發者而言，keep-alive 有兩個值得內化的後果。第一是效能：連線重用是最大的效益之一，只要部署得當就會自動發生。第二個更微妙、更危險——就是忍不住假設狀態會在同一條連線上跨請求保留。它不會。Flask 的 request context 在每個請求開始時 push、結束時 pop；g 被清空；request 是全新的物件。即使同一條 TCP socket 連續服務同一個客戶端的兩個請求，Flask 也把它們當成完全無關。這是刻意設計，因為連線可能被代理後面的另一個使用者重用，客戶端也可能隨時再開一條連線。

推論就是：任何你想跨請求記住的東西，都必須住在耐久的地方——session cookie（簽章、客戶端）、伺服器端 session 儲存、資料庫的一列，或 Redis 之類的快取。把物件放在模組層級的全域變數上，還以為它是「每個使用者的」，這是個會通過測試、卻在兩個使用者同時打進來那一刻在生產環境爆掉的 bug。同樣地，用可變的全域 list 累積每個請求的資料，在任何多執行緒伺服器下都是等著發生的競態條件。

還有一個相關的營運細節：閒置逾時。伺服器與負載平衡器會在設定的時間後關閉閒置的 keep-alive 連線（視技術棧而定，常見是 5 到 75 秒）。若你的客戶端把連線開得比伺服器逾時更久，然後才送請求，可能收到連線重置——這是「connection reset by peer」間歇性錯誤的經典來源，而且不是你應用程式的錯。行為良好的 HTTP 客戶端在這種情況下會重試冪等請求，這也是 GET 與 PUT 應該可以安全重複的另一個理由。

最後注意，HTTP/2 改變了局面：單一連線多工承載許多並行串流，請求是交錯而非排隊。Flask 本身不講 HTTP/2；你的反向代理（Nginx、Caddy、雲端負載平衡器）終結 HTTP/2，再以 HTTP/1.1 對你的 WSGI 伺服器說話。也就是說，你在生產環境實際體驗到的 keep-alive 行為，是代理與 Gunicorn 之間的事，而非瀏覽器與 Flask 之間——當你要調校 worker 數量與逾時，這一點值得知道。

## Key Takeaway

Keep-alive reuses TCP connections for performance, but Flask gives you no state between requests on the same connection — anything that must persist belongs in a session, database, or cache.

## Related Concepts
- HTTP persistent connection
- Request context lifecycle

## Diagram
```mermaid
flowchart TD
    A[Client opens TCP connection] --> B[Request one arrives]
    B --> C[Flask pushes request context]
    C --> D[Response one sent]
    D --> E[Context popped and g cleared]
    E --> F[Connection stays open keep alive]
    F --> G[Request two arrives on same socket]
    G --> H[Fresh context unrelated to request one]
    H --> I[State must live in session db or cache]
```
