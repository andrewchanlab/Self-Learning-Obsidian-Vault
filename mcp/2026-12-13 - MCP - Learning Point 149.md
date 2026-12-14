---
title: "2026-12-13 - MCP - Learning Point 149"
tags:
  - learning
  - mcp
created: 2026-12-13
---

# The Tool Surface as a Rate-Limited Public Utility: Fairness When One Model Wants Everything

## English

A single model turn can fan out into many tool calls, and those calls all land on the same server process, often in the same few hundred milliseconds. From the server's perspective, the model is not one polite client; it is a burst. If your server was written as if requests arrive one at a time, the burst will expose every shared resource you forgot you had: a database connection pool, a rate-limited upstream API, a file lock, a global in-memory cache, a single HTTP client with a fixed connection limit.

The useful framing is to think of your tool surface as a public utility that must serve a bursty, sometimes unreasonable customer. Utilities do three things: they queue, they shed, and they signal. Queuing means bounding concurrency explicitly — a worker pool of size N, not an unbounded set of spawned tasks. Shedding means returning a clear "too many requests, retry after X" rather than letting the queue grow until everything times out. Signalling means the failure is legible: the model needs to know whether to retry, whether to wait, or whether to give up and try a different tool.

Here is where MCP's shape matters. Because a tool result is text the model reads, backpressure has to be expressed in that text, not just in a status code the model never sees. A tool that returns `{"error": "rate_limited"}` with no hint about timing teaches the model nothing and invites an immediate retry that makes things worse. A tool that returns `{"error": "rate_limited", "retry_after_seconds": 30, "suggestion": "use the cached search tool instead"}` gives the model an actual decision to make. The server's backpressure becomes a piece of reasoning the model can act on.

Fairness is the harder half. If one user's session is calling a slow tool in a loop, should another session's single quick call wait behind it? Usually not, but the server often has no idea which session a request belongs to unless the host has given it a session identifier. Without that, all you can do is first-come-first-served, which is exactly the policy that lets one noisy caller starve everyone else. If multi-tenancy matters to you, the session identity has to be threaded all the way down to the queue, not just held at the edge.

There is also a subtler fairness question inside a single conversation: if the model has ten tools available and one of them is slow, the model will often avoid it or call it speculatively and abandon it. That abandonment is a form of load you did not plan for, and it interacts badly with servers that do expensive work eagerly. The practical answer is to make slow tools cheap to start and expensive to finish — validate arguments fast, do the expensive part only after a clear commitment, and cancel cleanly when the client goes away.

## 中文

一個模型回合可以分裂成好多個工具呼叫，而呢啲呼叫幾乎同一時間（通常係幾百毫秒之內）全部落到同一個 server 程序。由 server 嘅角度睇，模型唔係一個有禮貌嘅 client，而係一陣爆發。如果你個 server 係當請求會逐個逐個嚟寫嘅，呢陣爆發就會暴露你所有忘記咗存在嘅共享資源：資料庫連線池、有速率限制嘅上游 API、檔案鎖、全域記憶體快取、得固定連線上限嘅 HTTP client。

有用嘅框架係：把你個工具表面當成一個公共事業，要服務一個時而爆發、時而無理嘅客戶。公共事業做三件事：排隊、解除安裝、發訊號。排隊即係明確限制並發——用大小為 N 嘅 worker pool，而唔係無上限咁開 task。解除安裝即係清楚回傳「太多請求，X 秒後重試」，而唔係任由條隊越排越長直到全部 timeout。發訊號即係令失敗可讀：模型要知道應該重試、應該等、定係應該放棄去試第二個工具。

呢度就係 MCP 形狀重要嘅地方。因為工具結果係模型會讀嘅文字，所以背壓必須用文字表達，而唔係擺喺模型永遠見唔到嘅 status code 度。一個工具回傳 `{"error": "rate_limited"}` 但完全冇時間提示，等於乜都冇教到模型，只會引佢即刻重試，令情況更差。如果回傳 `{"error": "rate_limited", "retry_after_seconds": 30, "suggestion": "use the cached search tool instead"}`，模型就有真正嘅決策可以做。Server 嘅背壓就變成模型可以據此推理嘅資訊。

公平性係更難嗰半。如果某個使用者嘅 session 喺度 loop 呼叫一個慢工具，另一個 session 嘅單一快速呼叫應唔應該排喺佢後面？通常唔應該，但 server 往往唔知邊個請求屬於邊個 session，除非 host 有俾 session 識別碼。冇嘅話，你只可以做到先到先得，而呢個政策正正就係容許一個嘈吵嘅呼叫者餓死其他人。如果多租戶對你重要，session 身份就要一路傳到落條隊，而唔係只停留喺邊緣。

仲有個更細微嘅公平問題，存在於單一對話之內：如果模型有十個工具可用，而其中一個好慢，模型通常會避開佢，或者試探性咁叫佢然後放棄。呢種放棄係你冇計劃過嘅負載，而且對啲好積極咁做貴重工作嘅 server 特別有害。實際嘅答案係：令慢工具「開始容易、完成昂貴」——快速驗證引數，等到有明確承諾先做貴嘅部分，client 一走就乾淨咁取消。

## Key Takeaway

Treat the model as a bursty public utility customer: bound concurrency, shed load with legible retry hints, and thread session identity into the queue.

## Related Concepts
- Rate limiting and backpressure
- Batching and fan-out

## Diagram
```mermaid
flowchart TD
    A[Model Turn Burst] --> B[Tool Server Process]
    B --> C[Shared Resources]
    B --> D[Bounded Worker Pool]
    D --> E[Queue]
    E --> F[Admit]
    E --> G[Shed]
    G --> H[Signal Retry After]
    F --> C
```
