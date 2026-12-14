---
title: "2026-12-12 - Flask - Learning Point 144"
tags:
  - learning
  - flask
created: 2026-12-12
---

# WebSockets and Flask: Why the WSGI Contract Fights You

## English

WSGI is a callable contract: the server calls your app with an environ dict and a start_response callable, and your app returns an iterable of bytes. The whole model assumes a request arrives, produces a response, and the connection is done. WebSockets break that assumption at the transport level — after the HTTP Upgrade handshake, the TCP connection becomes a bidirectional, long-lived frame stream that neither side closes until someone says so. There is no request/response pair to map onto WSGI, which is why you cannot simply write a Flask route that 'upgrades'.

A common workaround is long polling: the client sends a request, the server holds it open until data is available or a timeout fires, then responds and the client immediately re-requests. This works over ordinary WSGI and is genuinely fine for many use cases, but each held connection consumes a worker. With Gunicorn's sync worker, ten idle long-poll connections mean ten blocked workers and your app is effectively down for everyone else. You need a threaded or async worker, and even then you are paying for a full HTTP round trip per message.

Server-Sent Events (SSE) are a middle ground: a one-way stream from server to client over a normal HTTP response with `Content-Type: text/event-stream`, which Flask can produce with a generator. SSE is simple and reconnects automatically in browsers, but it is unidirectional and still occupies a connection per client. For true bidirectional traffic you need an ASGI server — Uvicorn, Hypercorn, Daphne — and a framework that speaks ASGI, such as FastAPI, Starlette, or Quart (a Flask-compatible API built on ASGI). Some deployments run Flask for ordinary HTTP and a separate ASGI service for the realtime channel, sharing a database or a message bus between them.

Another practical pattern is to keep Flask as the HTTP API and hand the socket layer to a dedicated realtime service (a Node process, a Go service, or a managed product). The Flask app authenticates the user, issues a short-lived token, and the client connects to the socket service with that token. This keeps each component doing what it is good at, at the cost of one more moving part. The key insight is that 'Flask cannot do WebSockets' is not a limitation of Flask's code — it is a limitation of the synchronous request/response contract it was built to speak.

## 中文

WSGI 係一個可呼叫嘅契約：伺服器用一個 environ dict 同一個 start_response callable 去呼叫你嘅 app，你嘅 app 回傳一個 bytes 嘅 iterable。成個模型都假設請求入嚟、產生回應、連線結束。WebSocket 喺傳輸層就打破咗呢個假設——喺 HTTP Upgrade 握手之後，條 TCP 連線就變成雙向、長壽嘅 frame 流，除非有人主動關，否則兩邊都唔會收線。根本冇一對 request/response 可以對應落 WSGI，所以就連寫一條「升級」嘅 Flask route 都做唔到。

一個常見嘅變通係 long polling：客戶端發請求，伺服器揸住唔放，直到有資料或者 timeout，然後回應，客戶端即刻再請求。呢招喺普通 WSGI 上面行得通，對好多場景其實都夠用，但每一條揸住嘅連線都食一個 worker。用 Gunicorn 嘅 sync worker，十條閒置嘅 long-poll 連線就等於十個被卡死嘅 worker，你個 app 對其他人嚟講基本上已經死咗。你要用 threaded 或者 async worker，即使咁樣，每條訊息都仲要付一次完整 HTTP 來回嘅代價。

Server-Sent Events（SSE）係中間路線：喺一個普通 HTTP 回應上面，用 `Content-Type: text/event-stream` 做單向串流，Flask 可以用 generator 產生。SSE 簡單，瀏覽器會自動重連，但佢係單向，而且每個客戶端都仲係佔一條連線。要真正雙向流量，你需要 ASGI 伺服器——Uvicorn、Hypercorn、Daphne——同埋一個講 ASGI 嘅框架，例如 FastAPI、Starlette，或者 Quart（一個建基於 ASGI、API 同 Flask 相容嘅框架）。有啲部署會用 Flask 處理普通 HTTP，另外開一個 ASGI 服務處理即時通道，兩者之間靠資料庫或者訊息匯流排溝通。

另一個實用模式係：Flask 繼續做 HTTP API，socket 層交俾一個專門嘅即時服務（Node process、Go 服務，或者託管產品）。Flask app 負責認證用戶、簽發一個短命 token，客戶端就拿住個 token 去連 socket 服務。咁樣每個組件都做佢擅長嘅事，代價係多一個活動部件。關鍵洞察係：「Flask 做唔到 WebSocket」唔係 Flask 程式碼嘅限制——而係佢本來要講嘅同步 request/response 契約嘅限制。

## Key Takeaway

WebSockets need a persistent bidirectional connection, which WSGI's request/response contract cannot express; use SSE, long polling, or move the realtime channel to an ASGI service.

## Related Concepts
- WSGI vs ASGI
- Server-Sent Events

## Diagram
```mermaid
flowchart TD
    A[Client sends HTTP request] --> B[WSGI server calls app]
    B --> C[App returns bytes response]
    C --> D[Connection closes]
    D --> E{Realtime needed}
    E -->|No| A
    E -->|Yes| F[Long polling or SSE]
    F --> G[Worker held per connection]
    G --> H[ASGI server for true WebSockets]
```
