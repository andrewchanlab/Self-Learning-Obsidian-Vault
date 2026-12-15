---
title: "2026-12-14 - Radius Server - Learning Point 151"
tags:
  - learning
  - radius-server
created: 2026-12-14
---

# The Reply That Fits in a Datagram: How RADIUS Packs Policy Into a Single UDP Packet

## English

A RADIUS Access-Accept is not a stream; it is one UDP datagram, and the protocol's Length field is two bytes, and RFC 2865 separately caps a packet at 4096 bytes. So the entire reply, including the 20-byte header, must fit within that limit, and in practice the usable payload is smaller once you account for the Message-Authenticator and any EAP-Message attributes. On a typical Ethernet path with a 1500-byte MTU, the maximum UDP payload is 1500 − 20 (IP header) − 8 (UDP header) = 1472 bytes, so a RADIUS datagram larger than about 1472 bytes will be fragmented at the IP layer, and fragmented UDP is exactly the kind of traffic that firewalls, NAT devices, and load balancers mishandle. The safe working budget is closer to 1400 bytes.

Why does this matter? Because authorization replies can be large. A single Access-Accept may carry a VLAN tag, a Filter-Id, a Session-Timeout, an Idle-Timeout, a Class attribute, a Tunnel-Private-Group-Id, a set of vendor-specific bandwidth profiles, and a URL redirect for a guest portal. Each attribute adds a two-byte header plus its value. A policy author who strings together a dozen VSAs can easily push the reply past the MTU, and the failure mode is brutal: the switch may drop the reply, the server may log a send error, or the packet may fragment and be silently discarded by an intermediate firewall. The user simply cannot get on, and nothing in the logs says why.

The same constraint applies to requests, most visibly with EAP. EAP-Message attributes carry the EAP conversation, and a single EAP packet larger than the remaining budget must be fragmented across multiple EAP-Message attributes, each contributing its own overhead. This is why EAP fragmentation is a real engineering topic: a certificate chain sent during the TLS handshake can be several kilobytes, and the supplicant, NAS, and server must all agree on how to split and reassemble it. If any party mishandles fragmentation, the handshake stalls in a way that looks like a timeout.

The practical discipline is to budget your replies. Know your path MTU, keep Access-Accept payloads well under 1400 bytes, and prefer the smallest representation that expresses the policy: a Filter-Id referencing a named ACL on the NAS is far cheaper than enumerating every permit statement as a VSA. Log the size of every reply and alert when it approaches the limit. Test with the largest realistic certificate chain and the longest realistic attribute values, not with a lab certificate.

Finally, remember that the Length field is authoritative: a receiver must trust it and ignore any trailing bytes. This is a security property, not just a parsing convenience, because it prevents an attacker from appending data that a sloppy parser might read. A correctly implemented RADIUS stack treats the datagram as exactly Length bytes and nothing more.

## 中文

RADIUS 的 Access-Accept 不是串流，而是一個 UDP 資料包，而協定的 Length 欄位只有兩個位元組，RFC 2865 另外亦明文把一個封包上限訂為 4096 位元組。所以整個回覆（含 20 位元組標頭）必須符合該上限，而實務上扣掉 Message-Authenticator 與任何 EAP-Message 屬性後，可用內容更小。在典型乙太網路路徑、MTU 為 1500 位元組的情況下，UDP 最大負載是 1500 − 20（IP 標頭）− 8（UDP 標頭）＝ 1472 位元組，所以超過約 1472 位元組的 RADIUS 資料包會在 IP 層被分段，而分段 UDP 正是防火牆、NAT 裝置與負載平衡器最容易處理錯誤的流量。安全的工作預算其實更接近 1400 位元組。

為什麼這很重要？因為授權回覆可能很大。單一 Access-Accept 可能同時攜帶 VLAN 標記、Filter-Id、Session-Timeout、Idle-Timeout、Class 屬性、Tunnel-Private-Group-Id、一組廠商特定的頻寬設定檔，以及訪客入口的 URL 重導。每個屬性都加兩個位元組標頭再加其值。政策作者若串接十幾個 VSA，很容易把回覆推過 MTU，而失敗模式非常殘酷：交換器可能丟棄回覆、伺服器可能記錄傳送錯誤，或封包被分段後遭中間防火牆無聲丟棄。使用者就是連不上，而日誌裡什麼也沒說。

同樣的限制也適用於請求，最明顯的是 EAP。EAP-Message 屬性承載 EAP 對話，而單一 EAP 封包若超過剩餘預算，就必須拆成多個 EAP-Message 屬性，每個都貢獻自己的額外開銷。這就是為何 EAP 分段是真正的工程課題：TLS 握手期間送出的憑證鏈可能有數千位元組，而 supplicant、NAS 與伺服器三方都必須對如何切割與重組達成一致。任一方處理分段出錯，握手就會停滯，看起來像逾時。

實務紀律就是為回覆編預算。了解你的路徑 MTU，讓 Access-Accept 內容遠低於 1400 位元組，並偏好用最小的表示法表達政策：用 Filter-Id 指向 NAS 上的具名 ACL，遠比把每條 permit 敘述列成 VSA 便宜。記錄每個回覆的大小，並在接近上限時告警。用最大可能的憑證鏈與最長可能的屬性值測試，而不是用實驗室憑證。

最後，記住 Length 欄位具權威性：接收方必須信任它並忽略任何尾隨位元組。這是安全性質，不只是解析便利，因為它防止攻擊者附加資料讓馬虎的解析器讀取。正確實作的 RADIUS 堆疊會把資料包視為恰好 Length 位元組，其餘一概不理。

## Key Takeaway

Every RADIUS reply is a single bounded datagram, so authorization policy must be budgeted to fit comfortably under the path MTU or it will fail silently.

## Related Concepts
- EAP-Message fragmentation
- Path MTU discovery for UDP

## Diagram
```mermaid
flowchart TD
    A[Policy Author Builds Reply] --> B[Attributes Add Overhead]
    B --> C[Total Packet Size Grows]
    C --> D{Within 1400 Byte Budget}
    D -->|Yes| E[Single UDP Datagram Sent]
    D -->|No| F[IP Fragmentation Occurs]
    F --> G[Firewall NAT Load Balancer Drops]
    G --> H[User Cannot Connect No Clear Log]
    E --> I[Access Accept Delivered]
```
