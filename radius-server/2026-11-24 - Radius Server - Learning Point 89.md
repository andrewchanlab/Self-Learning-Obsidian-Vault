---
title: "2026-11-24 - Radius Server - Learning Point 89"
tags:
  - learning
  - radius-server
created: 2026-11-24
---

# The EAP Conversation Is Not Over When the Tunnel Opens

## English

People often picture 802.1X authentication as a single moment: the supplicant proves who it is, the RADIUS server says Access-Accept, and the port opens. In reality, the EAP exchange is a multi-round-trip conversation that the RADIUS server is actively driving, and the Access-Accept is only the final envelope in that conversation. Each RADIUS Access-Challenge carries an EAP-Message attribute containing the next EAP packet from the server, and the supplicant's reply comes back as an EAP-Response inside the next Access-Request. The RADIUS server is not a passive database lookup; it is a stateful EAP participant that must remember which method is in progress, what keys have been derived, and what the next step should be.

This matters because the interesting work happens inside the tunnel, not at the outer edge. In PEAP or EAP-TTLS, the outer identity is often a placeholder like anonymous@example.org, and the real user identity only appears after the TLS tunnel is established. The RADIUS server must therefore defer its directory lookup until the inner identity arrives. In EAP-TLS, the server is validating a client certificate chain, checking revocation, and binding the certificate to a session key. In all cases the server is performing cryptographic operations per login, not just reading a file of usernames.

The state that the RADIUS server maintains between Access-Challenge and the next Access-Request is a subtle operational detail. Because RADIUS itself is a stateless request-response protocol over UDP, the server has to keep its own session cache keyed on something like the EAP session identifier, the NAS address, and the NAS-Port. If a challenge is lost and retransmitted, the server must recognise the duplicate and not advance the state machine twice. If a NAS reboots mid-conversation, the cache entry becomes orphaned and eventually expires. This is why EAP is described as a conversation layered on top of a stateless protocol: the statelessness is real, and the statefulness is a carefully maintained illusion.

A practical consequence is that timeouts and retransmissions interact badly with EAP. A single 802.1X login may involve five or six round trips, each with its own timeout budget. If any one of them stalls, the supplicant may give up and retry from scratch, which means the server has to clean up the abandoned state. This is why tuning timers on the NAS and on the RADIUS server together matters; a NAS that retransmits aggressively while the server is waiting on a slow directory lookup will produce duplicate sessions and confusing logs.

Finally, the Access-Accept itself is not just a yes. It carries the EAP-Success message, the MS-MPPE-Recv-Key and MS-MPPE-Send-Key attributes (encrypted with the shared secret) so the NAS can derive the wireless session keys, and often authorization attributes like Tunnel-Private-Group-Id for VLAN assignment. The decision and the cryptographic material travel together in the same reply. If any of those attributes are missing or malformed, the NAS may accept the user but fail to bring up the link, which is the classic silent failure where RADIUS says yes and the user still cannot get online.

## 中文

很多人會把 802.1X 認證想像成一個瞬間：supplicant 證明自己是誰、RADIUS 伺服器回一個 Access-Accept、連接埠就打開。實際上，EAP 交換是一場來回多次的對話，而 RADIUS 伺服器是這場對話的主動推動者；Access-Accept 只是整場對話裡最後的那個信封。每一個 RADIUS Access-Challenge 都帶著一個 EAP-Message 屬性，裡面裝著伺服器下一步要送的 EAP 封包；supplicant 的回應則以 EAP-Response 的形式，塞進下一個 Access-Request 裡回來。RADIUS 伺服器不是被動的資料庫查詢，它是一個有狀態的 EAP 參與者，必須記住現在進行到哪個方法、已經推導出哪些金鑰、下一步應該做甚麼。

這件事之所以重要，是因為真正有趣的工作發生在隧道裡面，而不是外層。在 PEAP 或 EAP-TTLS 裡，外層身分往往只是個佔位符，例如 anonymous@example.org，真正的使用者身分要等 TLS 隧道建立之後才會出現。因此 RADIUS 伺服器必須把目錄查詢延後，等到內層身分到達才做。在 EAP-TLS 裡，伺服器要驗證用戶端憑證鏈、檢查撤銷狀態，並把憑證綁定到工作階段金鑰上。無論哪種情況，伺服器每次登入都在做密碼學運算，而不是單純讀一份使用者名稱清單。

RADIUS 伺服器在 Access-Challenge 與下一個 Access-Request 之間維持的狀態，是個微妙的營運細節。因為 RADIUS 本身是跑在 UDP 上的無狀態請求—回應協定，伺服器必須自己維護一份工作階段快取，用 EAP 工作階段識別碼、NAS 位址、NAS-Port 之類的東西當鍵值。如果某個 challenge 遺失並被重傳，伺服器必須認出這是重複封包，而不能把狀態機推進兩次。如果 NAS 在對話中途重開機，快取項目就變成孤兒，最後只能過期清理。這就是為甚麼 EAP 被形容成疊在無狀態協定上的一場對話：無狀態是真的，有狀態是苦心維持的假象。

實務上的後果是，逾時與重傳會跟 EAP 產生不良互動。一次 802.1X 登入可能涉及五、六個來回，每個都有自己的逾時預算。只要其中一個卡住，supplicant 可能就放棄並從頭重試，於是伺服器必須清理被遺棄的狀態。這就是為甚麼 NAS 與 RADIUS 伺服器的計時器要一起調校；如果 NAS 在伺服器還等著緩慢的目錄查詢時就激進地重傳，就會產生重複的工作階段與令人困惑的日誌。

最後，Access-Accept 本身不只是「是」。它帶著 EAP-Success 訊息、用共享密鑰加密的 MS-MPPE-Recv-Key 與 MS-MPPE-Send-Key 屬性（讓 NAS 能推導出無線工作階段金鑰），還常常夾帶 Tunnel-Private-Group-Id 之類的授權屬性來做 VLAN 指派。決策與密碼學材料是一起搭同一個回覆走的。只要這些屬性有缺失或格式錯誤，NAS 可能接受了使用者，卻無法把連線建立起來——這就是經典的無聲失敗：RADIUS 說可以，使用者還是上不了網。

## Key Takeaway

The Access-Accept is the last envelope of a stateful multi-round EAP conversation, and the cryptographic material it carries matters as much as the yes it contains.

## Related Concepts
- EAP state machine on the RADIUS server
- MS-MPPE key attributes

## Diagram
```mermaid
flowchart TD
    A[Supplicant starts EAP] --> B[Access Request outer identity]
    B --> C[RADIUS server sends Access Challenge]
    C --> D[Supplicant replies EAP Response]
    D --> E[TLS tunnel established]
    E --> F[Inner identity arrives]
    F --> G[Server validates directory and keys]
    G --> H[Access Accept and port opens]
```
