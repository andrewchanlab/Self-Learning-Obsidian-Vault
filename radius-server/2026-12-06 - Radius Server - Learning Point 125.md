---
title: "2026-12-06 - Radius Server - Learning Point 125"
tags:
  - learning
  - radius-server
created: 2026-12-06
---

# RADIUS as a Load-Shedding Instrument: Rate Limiting, Backpressure, and the Art of Saying No Quickly

## English

Every RADIUS server has a finite budget: CPU cycles for crypto, file descriptors for sockets, connection slots to the identity backend, and memory for the per-request state kept while an EAP conversation is in flight. When a campus Wi-Fi controller reboots and thousands of supplicants re-authenticate in the same thirty seconds, that budget is what gets tested. A server that tries to serve every request at full fidelity will queue, time out, and then be flooded again by NAS retransmissions, because a RADIUS client that gets no answer simply asks again with the same Identifier. The result is a self-amplifying storm where the retries consume the capacity needed to answer the originals.

The first line of defence is admission control at the edge of the server, not in the policy language. FreeRADIUS exposes per-client and per-home-server rate limiting in its client configuration (the `limit` blocks with `max_connections`, `lifetime`, and `idle_timeout` in 3.x — note that a per-socket `max_requests` option does not exist there), and many deployments front the server with a packet filter that drops excess Access-Requests from a single NAS rather than letting them all reach the worker pool. Dropping is not rude here; it is honest. A dropped request causes one retransmission, whereas an answered-but-slow request causes the NAS to retransmit anyway while also holding a thread open on the server.

The second line is backpressure toward the identity store. LDAP and SQL backends have their own concurrency limits, and a RADIUS tier that opens a new bind for every authentication will collapse the directory long before it collapses itself. Connection pooling, caching of successful bind results for a short window, and a queue with a bounded depth in front of the backend all convert an unbounded spike into a bounded delay. The key design question is what happens when that queue is full: failing fast with an Access-Reject is usually wrong, because it teaches clients that valid credentials are invalid; failing with silence and letting the NAS decide its own failover policy is usually better.

A subtlety is that not all requests cost the same. A PAP authentication against a local file is microseconds; a full EAP-TLS handshake with certificate chain validation and OCSP checking is milliseconds to tens of milliseconds and several round trips. If you rate-limit by request count alone, a flood of cheap PAP probes can starve the expensive EAP handshakes that real users need. Mature deployments therefore classify requests by EAP type or by NAS and apply separate budgets, so that a misbehaving device doing MAC Authentication Bypass in a loop cannot consume the capacity reserved for interactive logins.

Finally, load shedding must be observable. Counters for requests received, requests dropped, requests queued, and requests answered late are the only way to know whether the limit you chose is protecting the service or merely hiding a capacity problem. A useful discipline is to graph the ratio of retransmissions to first attempts per NAS: a rising ratio means the server is answering too slowly, and no amount of rate limiting will fix a genuine shortage of capacity.

## 中文

每一部 RADIUS 伺服器都有固定預算：加密運算的 CPU 週期、socket 的檔案描述符、連線身份後端的連線槽，以及 EAP 對話進行期間儲存每個請求狀態所用的記憶體。當校園 Wi-Fi 控制器重啟、數千個 supplicant 在同一分鐘內重新認證，被考驗的就是這份預算。若伺服器試圖以完整精度服務每一個請求，就會排隊、逾時，然後再被 NAS 的重傳淹沒一次——因為收不到回應的 RADIUS 客戶端只會用同一個 Identifier 再問一次。結果是一場自我放大的風暴：重傳消耗了原本用來回答原始請求的容量。

第一道防線是在伺服器邊緣做准入控制，而不是在政策語言裡做。FreeRADIUS 在客戶端設定中提供 per-client 與 per-home-server 的速率限制（3.x 的 `limit` 區塊，內含 `max_connections`、`lifetime`、`idle_timeout`——那裡並不存在 per-socket 的 `max_requests` 選項），而許多部署會在伺服器前面加一層封包過濾，直接丟棄單一 NAS 超量的 Access-Request，而不是讓它們全部進入工作執行緒池。在這裡丟棄並不無禮，反而誠實：被丟棄的請求只引發一次重傳，而「有回答但很慢」的請求會讓 NAS 一邊重傳、一邊在伺服器上佔住一條執行緒。

第二道防線是向身份儲存施加背壓。LDAP 與 SQL 後端各有併發上限，若 RADIUS 層每次認證都開一個新的 bind，它會先拖垮目錄服務，而不是先拖垮自己。連線池化、把成功的 bind 結果短暫快取，以及在後端前面放一個有界深度的佇列，都能把無界尖峰轉換成有界延遲。關鍵設計問題是佇列滿了怎麼辦：快速回 Access-Reject 通常是錯的，因為那等於告訴客戶端「你的憑證無效」；保持沉默、讓 NAS 依自己的容錯政策決定，通常更好。

一個微妙之處是：不是所有請求成本相同。對本機檔案做 PAP 認證是微秒級；完整的 EAP-TLS 握手加上憑證鏈驗證與 OCSP 查詢是毫秒到數十毫秒級，而且涉及多個往返。若只按請求數量限流，大量便宜的 PAP 探測就能餓死真實使用者所需的昂貴 EAP 握手。成熟部署因此按 EAP 型別或按 NAS 分類請求、給予各自獨立的預算，讓一部陷入迴圈、不斷做 MAC Authentication Bypass 的裝置無法吃掉保留給互動式登入的容量。

最後，解除安裝必須可觀測。已接收、已丟棄、已排隊、延遲回答這幾個計數器，是唯一能判斷你選的限流值究竟在保護服務、還是只是在掩蓋容量問題的方法。一個有用的紀律是：按每個 NAS 畫出「重傳次數對首次嘗試次數」的比率；比率上升代表伺服器回答得太慢，而再多的限流也修不好真正的容量不足。

## Key Takeaway

Rate limiting in RADIUS is capacity protection, not punishment: shed load early, push backpressure to the identity store, and watch the retransmission ratio to know whether your limits are helping.

## Related Concepts
- Retransmission and duplicate detection
- Connection pooling to the identity backend

## Diagram
```mermaid
flowchart TD
    A[NAS Reboot Flood] --> B[Edge Rate Limit]
    B --> C[Drop Excess Requests]
    B --> D[Worker Pool]
    D --> E[Bounded Backend Queue]
    E --> F[Connection Pool]
    F --> G[Identity Store]
    C --> H[Client Retransmit]
```
