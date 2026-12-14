---
title: "2026-12-13 - Radius Server - Learning Point 146"
tags:
  - learning
  - radius-server
created: 2026-12-13
---

# The EAP-Message Fragmentation Budget: Why 253 Bytes Is the Real Limit

## English

Every RADIUS attribute is capped by the protocol's Length field: one octet, so a single attribute's value can never exceed 253 bytes (one byte for type, one for length, 255 total). EAP-Message is just another attribute, which means a TLS handshake carrying a large certificate chain cannot fit in one packet. The supplicant's stack chops the EAP payload into chunks that each fit, and the NAS re-wraps each chunk in its own EAP-Message attribute. Multiple EAP-Message attributes may appear in a single Access-Request: RFC 2869 requires that when they do, they appear in order and as consecutive attributes, and says their values should be concatenated to rebuild the original EAP packet. This is why attribute ordering matters: a switch that reorders attributes while forwarding breaks the MUST-level ordering rule and corrupts the handshake.

The practical consequence is that a 4 KB certificate chain turns into roughly sixteen EAP fragments, each of which has to travel in its own Access-Request/Access-Challenge exchange, before the TLS tunnel even opens. On a LAN that is invisible; over a WAN link with 40 ms RTT it adds hundreds of milliseconds to every single login, and on a lossy link a single dropped fragment forces the whole EAP conversation to restart because RADIUS has no partial retransmission. This is the concrete reason RadSec exists: TCP handles segmentation and retransmission for you, so the EAP payload can be large and the transport does the hard work.

There is also a hard ceiling imposed by the IP layer. A RADIUS packet rides inside a UDP datagram inside an IP packet. If the total exceeds the path MTU, IP fragments it, and many firewalls and load balancers drop fragmented UDP by policy. A common operational symptom is a login that works from the office but fails from a branch office whose tunnel MTU is smaller. The fix is rarely to raise MTU; it is to shrink the certificate chain by removing unnecessary intermediate certificates, or to move to RadSec.

Watch for the interaction with EAP method choice. PEAP and TTLS both build a TLS tunnel, so both pay this cost. EAP-TLS pays it too, plus a client certificate. Methods that avoid TLS entirely, such as EAP-MD5, are cheap but offer almost no security. The fragmentation budget is therefore not a trivia detail: it is one of the forces that shapes which EAP method a deployment can afford.

When debugging, look at the EAP-Message attributes in a packet capture and count them per packet. If you see exactly one per packet and a slow, steady drip of Access-Challenge messages, you are watching fragmentation in action, and the latency you are measuring is protocol overhead, not server slowness.

## 中文

每個 RADIUS 屬性都受協定 Length 欄位限制：長度只有一個位元組，所以單一屬性的值永遠不超過 253 位元組（型別一位元組、長度一位元組，合計 255）。EAP-Message 也只是其中一種屬性，這意味著攜帶大型憑證鏈的 TLS 握手根本無法塞進一個封包。supplicant 的協定堆疊會把 EAP 負載切成每塊都放得下的片段，NAS 再把每塊包進自己的 EAP-Message 屬性。同一個 Access-Request 內可以出現多個 EAP-Message 屬性：RFC 2869 要求出現時必須按順序、而且必須是連續相鄰嘅屬性，並且講明應該將佢哋嘅值串接起來還原原本的 EAP 封包。這就是屬性順序重要的原因：若交換機轉發時重新排序屬性，就會違反 MUST 級別嘅順序規則，令握手損壞。

實際後果是：一條 4 KB 的憑證鏈會變成大約十六個 EAP 片段，每個片段都要各自經歷一次 Access-Request／Access-Challenge 來回，在 TLS 隧道打開之前就已經來回咗。在區域網內這察覺不到；在 RTT 40 毫秒的廣域鏈路上，每次登入都會多出數百毫秒；而在有丟包的鏈路上，只要丟失一個片段，整個 EAP 對話就要從頭開始，因為 RADIUS 沒有部分重傳機制。這正是 RadSec 存在的具體理由：TCP 替你處理分段與重傳，所以 EAP 負載可以很大，讓傳輸層做苦工。

還有一個由 IP 層施加的硬上限。RADIUS 封包搭載在 UDP 資料報裡，再放進 IP 封包。若總長超過路徑 MTU，IP 就會分片，而很多防火牆與負載平衡器按政策直接丟棄分片的 UDP。常見的故障徵狀是：在辦公室登入正常，從隧道 MTU 較小的分公司卻失敗。解法通常不是調高 MTU，而是精簡憑證鏈、移除多餘的中間憑證，或者改用 RadSec。

要注意它與 EAP 方法選擇的互動。PEAP 與 TTLS 都要建立 TLS 隧道，所以兩者都要付這個代價。EAP-TLS 也要付，而且額外多一張用戶端憑證。完全避開 TLS 的方法（例如 EAP-MD5）成本低，但幾乎沒有安全性。因此分片預算不是冷知識：它是塑造一個部署能負擔哪種 EAP 方法的其中一股力量。

除錯時，在封包擷取中查看每個封包內的 EAP-Message 屬性並數一數。如果你看到每個封包剛好只有一個，而 Access-Challenge 訊息緩慢而穩定地一滴一滴出現，你看到的就是分片在運作，而你量到的延遲是協定開銷，不是伺服器慢。

## Key Takeaway

The 253-byte attribute limit forces EAP to fragment, and that fragmentation budget quietly determines login latency, MTU fragility, and which EAP methods a network can realistically deploy.

## Related Concepts
- EAP-Message attribute encoding
- Path MTU and UDP fragmentation

## Diagram
```mermaid
flowchart TD
    A[EAP Payload Large Certificate Chain] --> B[Split Into Chunks Max 253 Bytes]
    B --> C[Each Chunk Wrapped In EAP Message Attribute]
    C --> D[Multiple Attributes In One Access Request]
    D --> E[Receiver Concatenates In Order]
    E --> F[Reassembled Blob To EAP State Machine]
    F --> G[Many Round Trips Over WAN]
    G --> H[RadSec TCP Handles Segmentation And Retransmission]
```
