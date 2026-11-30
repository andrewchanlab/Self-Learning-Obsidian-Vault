---
title: "2026-12-01 - Radius Server - Learning Point 100"
tags:
  - learning
  - radius-server
created: 2026-12-01
---

# The Cost of a Decision: Capacity Planning the AAA Tier

## English

Every login on a RADIUS-managed network costs a small amount of server work: parse a packet, verify the Message-Authenticator, run policy, query an identity store, encode a reply, sign it. Individually that is microseconds to milliseconds. Multiplied by every device re-authenticating on a schedule, every roaming event, every EAP rekey, and every accounting update, it becomes the load profile of the whole estate — and it is a load profile that arrives in bursts rather than as a steady hum.

The bursty shape matters more than the average. Consider a campus with 20,000 devices and a session timeout of eight hours. If sessions were spread evenly, that is roughly 0.7 authentications per second — trivial. But sessions are not spread evenly: they cluster around the start of the working day, around the moment a large meeting lets out, and, most dangerously, around a network event. If a switch reloads and 500 access points re-authenticate at once, or if a certificate expires and every supplicant retries in a tight loop, the server sees a spike many times the average. Capacity planning on the average guarantees an outage on the peak.

The dominant cost is usually not the RADIUS server itself but the identity store behind it. A single LDAP bind or Active Directory lookup can take an order of magnitude longer than the packet handling around it, and directory servers have their own connection limits. This is why caching and connection pooling matter so much: a cached credential check or a warm connection pool turns a 20-millisecond directory round trip into a sub-millisecond memory lookup. The corollary is that cache invalidation becomes a capacity concern too — a mass password reset that invalidates the cache converts a comfortable steady state into a thundering herd.

EAP adds its own multiplier. A full EAP-TLS exchange is not one request and one reply; it is a multi-round-trip conversation, and each round trip is a separate RADIUS Access-Request/Access-Challenge pair. So the 'cost per login' for a certificate-based supplicant may be five or ten times the cost of a simple PAP check. EAP fragmentation, where a large certificate pushes the conversation into more, smaller packets, multiplies it again. When you size the tier, count round trips, not logins.

Practical planning therefore looks like this: measure the real round-trip count per authentication type, estimate peak concurrency and peak re-authentication rate from the worst plausible event (not the average day), add headroom for retransmissions (a client that times out and retries doubles its own load), and test the whole path — server, directory, and network — with a synthetic load tool rather than extrapolating from a single radtest. The number you want is not 'requests per second we can handle' but 'the largest simultaneous re-authentication storm we survive without dropping below an acceptable response time'.

## 中文

在由 RADIUS 管理的網路裡，每一次登入都要花掉伺服器一點點工作：解析封包、驗證 Message-Authenticator、執行政策、查詢身分來源、編碼回覆、簽署回覆。單獨來看，那是微秒到毫秒的事。但乘上每一臺裝置的定期重新認證、每一次漫遊事件、每一次 EAP 重新協商金鑰、每一次 accounting 更新，它就變成整個環境的負載曲線——而且這條曲線是以突發形式出現，不是穩定低鳴。

突發的形狀比平均值更重要。設想一個有兩萬臺裝置、session timeout 設八小時的校園。如果 session 平均分佈，大約是每秒 0.7 次認證——微不足道。但 session 不會平均分佈：它們集中在上班開始時、大型會議散場的那一刻，以及最危險的——網路事件發生的瞬間。如果一臺交換器重開，五百臺 AP 同時重新認證；或者憑證過期，每個 supplicant 都在緊密迴圈裡重試，伺服器看到的尖峰可能是平均值的許多倍。用平均值做容量規劃，等於保證在尖峰時出事。

主要成本通常不在 RADIUS 伺服器本身，而在它背後的身分來源。一次 LDAP bind 或 Active Directory 查詢，可能比周圍的封包處理慢上一個數量級，而目錄伺服器本身也有連線數上限。這就是快取與連線池如此重要的原因：一次快取的憑證檢查、或一個已暖機的連線池，能把 20 毫秒的目錄往返變成不到一毫秒的記憶體查詢。反過來說，快取失效也成了容量問題——一次大量密碼重設若讓快取全數失效，就會把原本舒適的穩態變成驚群效應（thundering herd）。

EAP 還會再加上一層乘數。一次完整的 EAP-TLS 交換不是一個請求配一個回覆，而是一段多回合的對話，而每一個回合都是一組獨立的 RADIUS Access-Request/Access-Challenge。所以對使用憑證的 supplicant 而言，「每次登入的成本」可能是簡單 PAP 檢查的五倍到十倍。EAP fragmentation——當大型憑證把對話拆成更多、更小的封包時——又會再乘上去。做容量規劃時，要數的是回合數，不是登入數。

因此實務上的規劃長這樣：量測每種認證型態真實的往返次數、從最壞的合理事件（而不是平均的一天）估算尖峰並行數與尖峰重新認證率、為重傳保留餘裕（一個逾時重試的使用者端會讓自己的負載加倍），並且用合成負載工具測試整條路徑——伺服器、目錄、網路——而不是從單一次 radtest 外推。你要的數字不是「我們每秒能處理多少請求」，而是「我們能撐過多大的同時重新認證風暴，而不讓回應時間掉到不可接受的水準」。

## Key Takeaway

Size the AAA tier against the worst plausible re-authentication storm and count EAP round trips rather than logins, because the directory lookup and the burst shape — not the average request rate — determine whether the tier survives.

## Related Concepts
- EAP round trips
- Connection pooling and caching

## Diagram
```mermaid
flowchart TD
    A[Login Request Arrives] --> B[Parse Packet Verify Authenticator]
    B --> C[Run Policy]
    C --> D[Query Identity Store]
    D --> E[Cache Or Pool Hit]
    E --> F[Encode And Sign Reply]
    F --> G[Session Timeout Triggers Reauth]
    G --> H[Burst Spike Overloads AAA]
    H --> D
```
