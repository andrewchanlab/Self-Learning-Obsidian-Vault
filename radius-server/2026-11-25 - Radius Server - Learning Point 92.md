---
title: "2026-11-25 - Radius Server - Learning Point 92"
tags:
  - learning
  - radius-server
created: 2026-11-25
---

# The State Machine Behind Every Login: How RADIUS Servers Remember Conversations Without Sessions

## English

RADIUS is famously described as stateless, and in a narrow sense that is true: each Access-Request is a self-contained UDP datagram that the server can answer without knowing anything about previous packets. But real deployments are never actually stateless, because the protocol's most interesting authentication methods are multi-round conversations. EAP over RADIUS is the clearest example. The supplicant and the authentication server exchange a dozen or more EAP messages, and every one of them is tunnelled inside a RADIUS Access-Request or Access-Challenge. The server must remember which TLS handshake it is in the middle of, what identity was presented on round one, and what the next expected EAP payload is. That memory lives somewhere, and where it lives shapes how the deployment behaves under load.

FreeRADIUS 3.x models this with an in-process EAP session tree. When a request arrives, the server looks up state by the value of the EAP State attribute (together with the EAP identifier) in an in-memory tree owned by the rlm_eap module, and, if it finds one, resumes the EAP conversation from where it left off. It is not keyed by a hash of the NAS IP, port and calling station ID — the EAP State value is the lookup key, and the server generates and modifies it per round trip. If the entry has expired — the shipped default in raddb/mods-available/eap is `timer_expire = 60` seconds — the server treats the new packet as a fresh request and the supplicant sees the handshake restart. From the user's perspective this looks like a Wi-Fi connection that stalls and then reconnects, and the logs show a burst of Access-Challenges with no matching Access-Accept.

When you run more than one RADIUS server behind a load balancer, this state becomes a distributed systems problem. If the first EAP round lands on server A and the second on server B, server B has no idea what conversation it is continuing. The classic fixes are sticky sessions (the load balancer hashes on the calling station ID so all rounds of one login hit the same backend), sharing state where the protocol allows it, or simply accepting that a small percentage of logins will retry. Each has a cost: sticky sessions break when a server dies, shared state adds latency and a new failure domain, and retries add visible user pain. One important caveat: FreeRADIUS 3.x cannot simply replicate its EAP session state through a general-purpose cache like Redis. The rlm_eap session tree lives in the server's own memory, and modules such as rlm_redis are ordinary key/value caches — they do not carry rlm_eap's EAP session state machine between servers.

The state machine also interacts with retransmission. RADIUS runs over UDP, so a lost Access-Challenge will be retransmitted by the NAS with the same Identifier. If the server has already advanced its internal EAP state, it must recognise the retransmission and replay the previous response rather than treating it as a new message. FreeRADIUS detects duplicate packets at the protocol layer instead: it remembers the packet Identifier together with the Request-Authenticator and discards a repeat as a duplicate, replaying the previous reply where appropriate. The State attribute — an opaque blob the server hands to the NAS in each challenge and expects back in the next request — serves a different purpose: it identifies the EAP session and is deliberately modified on every round trip, so a new round looks different from the previous one rather than identical. This is a small piece of protocol design that quietly prevents EAP handshakes from corrupting themselves whenever the network drops a packet.

The practical lesson is that 'stateless' describes the wire format, not the server. When you design a RADIUS deployment, ask explicitly where the EAP state lives, how long it survives, and what happens when it is lost. A single-server lab hides all of this. A production tier with three servers behind a load balancer is where the state machine becomes visible — usually at 3 a.m., when one backend dies and every Wi-Fi client in the building has to re-authenticate at once.

## 中文

RADIUS 常被形容為「無狀態」（stateless），嚴格來說這是對的：每個 Access-Request 都是獨立的 UDP 封包，伺服器不需要知道之前的封包內容就能回答。但真實部署從來都不是真正無狀態，因為協定中最有趣的認證方法都是多回合對話。EAP over RADIUS 就是最明顯的例子。Supplicant 與認證伺服器之間會交換十幾個甚至更多的 EAP 訊息，而每一個都被封裝在 RADIUS 的 Access-Request 或 Access-Challenge 裡。伺服器必須記住自己正處於哪個 TLS handshake 中間、第一回合出示了甚麼身份、下一個預期的 EAP payload 是甚麼。這些記憶一定存在某處，而它存在哪裡，就決定了整個部署在高負載下的行為。

FreeRADIUS 3.x 用行程內的 EAP session tree 來模擬這件事。當請求到達時，伺服器會用 EAP State 屬性的值（連同 EAP identifier）喺 rlm_eap 模組擁有嘅記憶體樹入面查詢狀態；若搵到，就從上次中斷嘅地方繼續 EAP 對話。佢唔係用 NAS IP、port 同 calling station ID 嘅雜湊做 key——真正嘅查詢 key 係 EAP State 嘅值，由伺服器生成並逐回合修改。若項目已過期——raddb/mods-available/eap 出廠預設係 `timer_expire = 60` 秒——伺服器就會把新封包當成全新請求，supplicant 便會看到 handshake 重新開始。從使用者角度看，這就像是 Wi-Fi 連線卡住然後重新連上，而日誌裡則是一連串 Access-Challenge，卻沒有對應的 Access-Accept。

當你在負載平衡器後面跑多於一臺 RADIUS 伺服器時，這個狀態就變成分散式系統問題。若第一回合 EAP 落到伺服器 A，第二回合落到伺服器 B，伺服器 B 根本不知道自己在接續哪個對話。經典嘅解法有三種：sticky session（負載平衡器用 calling station ID 做雜湊，令同一次登入嘅所有回合都落到同一臺後端）、喺協定容許嘅範圍內共享狀態、或者乾脆接受少數登入會重試。每種都有代價：sticky session 喺伺服器掛掉時就失效；共享狀態增加延遲同新增故障域；重試就令使用者直接感受到痛苦。但有一個重要嘅注意點：FreeRADIUS 3.x 唔可以單靠 Redis 之類嘅通用快取複製 EAP session 狀態。rlm_eap 嘅 session tree 住喺伺服器自己嘅記憶體，而 rlm_redis 呢類模組只係普通嘅 key/value 快取——佢哋唔會將 rlm_eap 嘅 EAP session 狀態機喺伺服器之間傳遞。

這個狀態機也與重傳互相影響。RADIUS 跑在 UDP 上，所以遺失的 Access-Challenge 會被 NAS 用同一個 Identifier 重傳。若伺服器內部的 EAP 狀態已經前進，它必須認出這是重傳，並重播上一個回應，而不是當成新訊息處理。FreeRADIUS 其實喺協定層偵測重複封包：佢記住 packet Identifier 同 Request-Authenticator，遇到重複就當作重複封包丟棄，並喺適合時重播上一個回覆。State 屬性——一個伺服器喺每次 challenge 交畀 NAS、並期待對方喺下次請求帶返嘅不透明 blob——serve 另一個用途：佢標識 EAP session，而且刻意喺每個回合都被修改，所以新回合睇落同上一回合唔一樣，而唔係一樣。這個小小的協定設計，默默防止了每當網路掉包時 EAP handshake 自我損壞。

實務上的教訓是：「無狀態」描述的是線路格式，不是伺服器。設計 RADIUS 部署時，要明確問清楚 EAP 狀態存在哪裡、能存活多久、遺失時會怎樣。單機實驗室會把這一切藏起來。一個有三臺伺服器喺負載平衡器後面嘅正式環境，就係令狀態機現形嘅地方——通常係凌晨三點，當其中一臺後端死咗，整棟大樓嘅 Wi-Fi 使用者同時重新認證嘅時候。

## Key Takeaway

RADIUS is stateless on the wire but stateful in practice, and where that EAP session state lives determines how your deployment behaves under load, failure, and load balancing.

## Related Concepts
- EAP session tree (in-process, keyed by EAP State)
- Sticky sessions behind a RADIUS load balancer

## Diagram
```mermaid
flowchart TD
    A[Access Request Arrives] --> B[Lookup EAP State Value In Session Tree]
    B --> C{State Found}
    C -->|Yes| D[Resume EAP Conversation]
    C -->|No| E[Start Fresh Handshake]
    D --> F[Send Access Challenge]
    E --> F
    F --> G[Supplicant Replies]
    G --> A
    B --> H[timer_expire 60s Default Then Fresh Handshake]
```
