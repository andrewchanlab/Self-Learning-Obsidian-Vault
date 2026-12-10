---
title: "2026-12-07 - Radius Server - Learning Point 129"
tags:
  - learning
  - radius-server
created: 2026-12-07
---

# Why the RADIUS Server Must Be Able to Say No Fast: Backpressure and Admission Control

## English

A RADIUS server under load does not fail by returning wrong answers — it fails by not returning answers at all. When the request queue fills, the server either drops packets silently (UDP has no built-in signal) or, worse, keeps accepting requests and processing them slowly enough that the NAS times out and retransmits. Retransmissions multiply load: each timed-out request generates a duplicate, which the server must detect and discard, consuming CPU for no useful work. This is the classic congestion collapse pattern, and it is why capacity planning the AAA tier is not just about average throughput but about worst-case burst handling.

The first line of defense is rate limiting at the edge. FreeRADIUS supports per-client rate limits via the client configuration (the `limit` blocks with `max_connections`, `lifetime`, and `idle_timeout` — these exist in FreeRADIUS 3.x already, and 4.x extends them), and it supports the `limit` section in unlang for per-user or per-realm throttling. But rate limiting alone is blunt: it treats all requests equally. A better approach is admission control — deciding which requests to serve first when the system is saturated. In practice this means prioritizing authentication requests over accounting requests, since losing an accounting record is less harmful than locking out a user. Some deployments achieve this by running separate listeners or separate server instances for auth and accounting, so that a burst of accounting updates cannot starve the auth path.

Backpressure is the second line of defense. When the server cannot keep up, it should tell the NAS to slow down, but RADIUS has no native flow-control mechanism. The closest thing is the Access-Challenge with a short delay, or simply responding slowly enough that the NAS's retransmission timer backs off. Neither is clean. The realistic approach is to size the server so that the 99th percentile response time stays well under the NAS timeout (typically 3–5 seconds, but often configured lower), and to monitor the gap between the request rate and the completion rate. If requests arrive faster than they complete, the queue grows without bound until packets are dropped.

A concrete example: a campus with 20,000 students, each with a laptop and a phone, all arriving at 8 a.m. If each device authenticates once, that is 40,000 authentication requests in a 10-minute window, or roughly 67 requests per second on average — but the arrival pattern is bursty, with peaks perhaps five times the average. A server that handles 200 requests per second on average may still collapse under a 350-per-second burst if its queue depth is shallow. The fix is not necessarily a bigger server; it is a combination of faster per-request processing (caching directory lookups, avoiding synchronous database calls in the hot path), a deeper queue with a bounded maximum wait, and a load balancer that distributes requests across multiple server instances.

The deeper lesson is that RADIUS is a request-response protocol over UDP, which means the server has no way to signal "I'm busy, try later" other than not responding. This makes it fundamentally different from HTTP, where a 503 with a Retry-After header is a first-class response. In RADIUS, the absence of a response is indistinguishable from packet loss, so the NAS will retransmit, making the problem worse. The operational discipline is therefore to keep the server's response time predictable under load, to shed load before the queue overflows, and to accept that under extreme conditions, dropping accounting requests is preferable to dropping authentication requests. Designing for graceful degradation, not just peak throughput, is what separates a resilient AAA tier from a fragile one.

## 中文

一個處於負載下的 RADIUS 伺服器不是透過返回錯誤答案來失敗的——它是透過根本不返回答案來失敗的。當請求佇列填滿時，伺服器要麼靜默丟棄資料包（UDP 沒有內建訊號），要麼更糟，繼續接受請求並以足夠慢的速度處理，以至於 NAS 超時並重傳。重傳會放大負載：每個超時的請求都會產生一個重複，伺服器必須檢測並丟棄它，消耗 CPU 而沒有任何有用的工作。這是經典的擁塞崩潰模式，也是為什麼 AAA 層的容量規劃不僅關乎平均吞吐量，還關乎最壞情況下的突發處理。

第一道防線是邊緣的速率限制。FreeRADIUS 透過客戶端配置支援每客戶端速率限制（`limit` 區塊包含 `max_connections`、`lifetime` 與 `idle_timeout`——這些在 FreeRADIUS 3.x 已經存在，4.x 再加以擴充），並在 unlang 中支援 `limit` 部分用於每使用者或每 realm 節流。但僅靠速率限制是粗糙的：它平等對待所有請求。更好的方法是准入控制——在系統飽和時決定先服務哪些請求。在實踐中，這意味著優先處理認證請求而非計費請求，因為丟失一條計費記錄比鎖定一個使用者的危害更小。一些部署透過為認證和計費執行單獨的監聽器或單獨的伺服器例項來實現這一點，這樣計費更新的突發就不會餓死認證路徑。

背壓是第二道防線。當伺服器跟不上時，它應該告訴 NAS 減速，但 RADIUS 沒有原生的流控機制。最接近的是帶短延遲的 Access-Challenge，或者乾脆響應得足夠慢，以至於 NAS 的重傳定時器退避。兩者都不乾淨。現實的方法是調整伺服器大小，使第 99 百分位響應時間遠低於 NAS 超時（通常為 3–5 秒，但往往配置得更低），並監控請求速率與完成速率之間的差距。如果請求到達的速度快於完成的速度，佇列會無界增長，直到資料包被丟棄。

一個具體例子：一個有 20,000 名學生的校園，每人有一臺膝上型電腦和一部手機，都在早上 8 點到達。如果每個裝置認證一次，那就是在 10 分鐘視窗內有 40,000 個認證請求，平均約每秒 67 個請求——但到達模式是突發的，峰值可能是平均值的五倍。一個平均處理每秒 200 個請求的伺服器，如果其佇列深度較淺，仍可能在每秒 350 個的突發下崩潰。修復不一定需要更大的伺服器；它是更快的每請求處理（快取目錄查詢，避免熱路徑中的同步資料庫呼叫）、具有有界最大等待時間的更深佇列，以及將請求分佈到多個伺服器例項的負載均衡器的組合。

更深層的教訓是 RADIUS 是基於 UDP 的請求-響應協議，這意味著伺服器除了不響應之外，沒有辦法發出「我很忙，稍後再試」的訊號。這使它與 HTTP 根本不同，在 HTTP 中帶有 Retry-After 頭的 503 是一等響應。在 RADIUS 中，沒有響應與資料包丟失無法區分，所以 NAS 會重傳，使問題更糟。因此，運維紀律是保持伺服器在負載下的響應時間可預測，在佇列溢位之前解除安裝負載，並接受在極端條件下，丟棄計費請求比丟棄認證請求更可取。為優雅降級而非僅為峰值吞吐量設計，是區分彈性 AAA 層與脆弱 AAA 層的關鍵。

## Key Takeaway

Because RADIUS over UDP has no way to say 'try later,' a saturated server degrades into retransmission storms — so admission control and predictable response time matter more than raw throughput.

## Related Concepts
- Congestion collapse
- Admission control in AAA

## Diagram
```mermaid
flowchart TD
    A[Requests Arrive] --> B[Edge Rate Limit]
    B --> C[Admission Control]
    C --> D[Auth Priority]
    C --> E[Accounting Lower Priority]
    D --> F[Server Processing]
    E --> F
    F --> G[Queue Full or Slow]
    G --> H[Timeouts and Retransmits]
```
