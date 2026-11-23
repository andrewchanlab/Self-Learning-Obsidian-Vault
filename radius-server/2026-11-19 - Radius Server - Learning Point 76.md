---
title: "2026-11-19 - Radius Server - Learning Point 76"
tags:
  - learning
  - radius-server
created: 2026-11-19
---

# The Hidden Cost of Every Login: Latency Budgets and the AAA Critical Path

## English

A RADIUS authentication looks instantaneous to a user, but behind an Access-Accept there is a chain of work that has a latency budget. On a wired 802.1X port, the switch typically holds the port in an unauthorized state until the exchange completes, so every millisecond of AAA latency is a millisecond the user cannot use the network. On Wi-Fi the stakes are higher: the supplicant's EAP conversation may involve several round trips (identity request, method negotiation, TLS handshake, inner authentication), and each round trip is a separate RADIUS exchange with its own timeout and retransmission behaviour. A slow backend does not just delay one packet; it multiplies across the handshake.

Where does the time go? A typical FreeRADIUS request passes through several stages: parsing and validating the packet, running the virtual server's policy (unlang), possibly an EAP module that terminates TLS, then a lookup against an identity backend — LDAP, Active Directory, or a SQL database. Each of those can be fast or slow depending on connection pooling, caching, and network distance. An LDAP bind that takes 200 ms because the directory is across a WAN link will be paid on every single login, and during a morning rush that becomes a queue. This is why connection pooling and result caching are not optimisations but capacity planning.

The NAS side has its own budget. Most NAS devices have a configurable timeout and retransmission count for RADIUS requests — commonly a few seconds with two or three retries. If the server does not answer within that window, the NAS may mark it dead and fail over to a secondary, which means a slow server can cause a failover storm. Retransmissions do not consume new Identifiers: RFC 2865 requires that for a retransmission to the same server with unchanged attributes, the NAS MUST reuse the same Request Authenticator, ID and source port. A slow server increases the number of outstanding requests and the duplicated backend work, but the 256 Identifier values are not exhausted by retrying.

There is also a security dimension to latency. Timeouts that are too generous widen the window in which an attacker can flood a NAS with authentication attempts, and they make denial-of-service easier because each stalled request holds resources. Timeouts that are too tight cause spurious failures on a busy network. The right value is empirical: measure the 95th and 99th percentile of your backend lookup time, add the EAP round-trip count, and set the NAS timeout comfortably above that — not ten times above it.

A practical discipline: treat the AAA path as a critical path and instrument it like one. Log per-request timing at each stage (packet parse, policy, backend lookup, total), watch for the slow tail rather than the average, and alert when the 99th percentile crosses a threshold. The average login may be 40 ms while the slow tail is 3 seconds, and it is the tail that users notice and that fills your retransmission queues.

## 中文

一次 RADIUS 認證對使用者來說看似瞬間完成，但在 Access-Accept 背後，是一條有延遲預算的工作鏈。在有線 802.1X 埠上，交換器通常會把埠保持在未授權狀態直到交換完成，所以 AAA 延遲的每一毫秒，都是使用者無法使用網路的毫秒。在 Wi-Fi 上賭注更高：使用者端的 EAP 對話可能涉及好幾次往返（身分請求、方法協商、TLS 握手、內層認證），而每一次往返都是一次獨立的 RADIUS 交換，各有自己的逾時與重傳行為。後端慢，不只延遲一個封包；它會在整個握手中被乘上好幾倍。

時間花在哪裡？一個典型的 FreeRADIUS 請求會經過幾個階段：解析並驗證封包、執行虛擬伺服器的政策（unlang）、可能有一個終結 TLS 的 EAP 模組，然後是對身分後端的查詢——LDAP、Active Directory 或 SQL 資料庫。這些階段的快慢取決於連線池、快取與網路距離。一個因為目錄在 WAN 另一端而花 200 毫秒的 LDAP bind，會在每一次登入時被支付，而在早晨尖峰時就變成一個佇列。這就是為何連線池與結果快取不是「最佳化」，而是容量規劃。

NAS 這一側有自己的預算。多數 NAS 裝置對 RADIUS 請求有可設定的逾時與重傳次數——常見是數秒、重試兩到三次。如果伺服器沒有在這個視窗內回應，NAS 可能把它標記為失效並切換到次要伺服器，這意味著一臺慢的伺服器可以引發切換風暴。重傳不會消耗新的 Identifier：RFC 2865 規定，向同一台伺服器重傳且屬性未變時，NAS 必須沿用相同的 Request Authenticator、ID 與來源埠。慢速的伺服器會增加在途請求數量與重複的後端工作，但 256 個 Identifier 並不會因為重試而耗盡。

延遲還有一個安全面向。逾時設得太寬鬆，會擴大攻擊者對 NAS 灌入認證嘗試的視窗，也讓阻斷服務更容易，因為每個卡住的請求都佔著資源。逾時設得太緊，則會在繁忙網路上造成假性失敗。正確的值是經驗性的：量測後端查詢時間的第 95 與第 99 百分位，加上 EAP 往返次數，把 NAS 逾時設在略高於那個值——而不是高十倍。

一個實務紀律：把 AAA 路徑當成關鍵路徑，並像對待關鍵路徑一樣給它加裝儀表。在每個階段記錄每個請求的耗時（封包解析、政策、後端查詢、總計），盯住慢的尾巴而不是平均值，並在第 99 百分位超過門檻時告警。平均登入可能是 40 毫秒，而慢尾巴是 3 秒；使用者感受到的、以及塞滿你重傳佇列的，正是那條尾巴。

## Key Takeaway

Every RADIUS login pays the full cost of the backend lookup and each EAP round trip, so latency must be budgeted and monitored at the tail — not the average — or slow lookups become retransmissions and failovers. Note that retransmissions reuse the same Identifier, so the cost of latency is duplicated backend work and failover churn, not Identifier exhaustion.

## Related Concepts
- Caching and connection pooling to the identity store
- Retransmission, timeouts, and duplicate detection

## Diagram
```mermaid
flowchart TD
    A[Supplicant starts EAP] --> B[NAS holds port unauthorized]
    B --> C[RADIUS parses packet]
    C --> D[Policy unlang runs]
    D --> E[EAP module terminates TLS]
    E --> F[Identity backend lookup LDAP AD SQL]
    F --> G[Access Accept returned]
    G --> H[NAS authorizes port]
    F --> I[Slow lookup adds latency]
    I --> J[NAS timeout retransmits]
    J --> K[Failover storm]
    H --> L[User gets network]
```
