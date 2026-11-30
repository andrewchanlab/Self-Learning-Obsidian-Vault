---
title: "2026-11-24 - Radius Server - Learning Point 90"
tags:
  - learning
  - radius-server
created: 2026-11-24
---

# What the NAS Actually Sends Back: The Access-Accept Translation Problem

## English

A RADIUS Access-Accept is not a straight instruction to the network hardware. It is a bag of attributes that the NAS must translate into concrete configuration: a VLAN ID, an ACL, a QoS profile, a session timeout, a redirect URL. The translation layer is where most real-world RADIUS bugs live, because the RADIUS server can only speak in attribute names and values, while the NAS speaks in its own internal configuration model. A server that returns Tunnel-Type=VLAN, Tunnel-Medium-Type=IEEE-802, and Tunnel-Private-Group-Id=42 is asking the NAS to put the port into VLAN 42, but whether the NAS does that depends entirely on whether the NAS understands those attributes and whether VLAN 42 exists on that switch.

This is why vendor dictionaries exist. The IETF standardises a handful of tunnel attributes, but every major switch vendor also has its own private attributes for things like per-user ACLs, bandwidth profiles, or captive-portal redirects. A Cisco switch may expect a particular vendor-specific attribute (VSA) with a specific integer encoding for an ACL name, while an Aruba or Juniper switch expects a different one. The RADIUS server has to know which vendor it is talking to, usually by inspecting NAS-Identifier, NAS-Vendor, or the source IP, and then emit the right attributes for that vendor. This is one of the main reasons FreeRADIUS configurations grow large: the policy logic is not just 'who are you' but 'which kind of box are you and what does it want to hear'.

Even when the attributes are correct, the NAS may silently ignore them. Many switches accept an Access-Accept with no recognised authorization attributes and simply apply the default port configuration, which may be an open VLAN or a quarantine VLAN. The user is authenticated, the log says success, and yet the port ends up in the wrong place. Diagnosing this requires reading the NAS-side logs, not the RADIUS-side logs, because the RADIUS server has done its job correctly. A useful habit is to test with a deliberately minimal Access-Accept and then add attributes one at a time, watching the NAS behaviour at each step.

Another translation problem is type coercion. RADIUS attributes have declared types in the dictionary: integer, string, octet string, IP address. If the server sends a value with the wrong type, the NAS may parse it as zero, or reject the whole packet, or crash an older firmware. Vendor dictionaries are not always accurate, and a value that works on one firmware version may break on another. This is why conformance testing matters: send the reply, observe what the NAS does, and treat the NAS behaviour as the specification you actually have to satisfy.

Finally, the reply is where authorization and enforcement diverge. The RADIUS server can decide that a user should be in VLAN 42, but the NAS is the one that must actually move the port. If the NAS is misconfigured, out of VLANs, or has a stale port profile, the decision is made but not enforced. Understanding this gap is essential for anyone operating a NAC deployment: the RADIUS server is a policy decision point, the NAS is the policy enforcement point, and the Access-Accept is the message that has to survive translation between the two.

## 中文

RADIUS 的 Access-Accept 並不是直接下給網路硬體的指令。它是一袋屬性，NAS 必須把它翻譯成具體設定：一個 VLAN ID、一條 ACL、一個 QoS 設定檔、一個工作階段逾時、一個重新導向網址。大部分真實世界的 RADIUS 問題都出在這一層翻譯上，因為 RADIUS 伺服器只會講屬性名稱與值，而 NAS 講的是它自己內部的設定模型。伺服器回傳 Tunnel-Type=VLAN、Tunnel-Medium-Type=IEEE-802、Tunnel-Private-Group-Id=42，意思是要 NAS 把連線埠放進 VLAN 42，但 NAS 到底會不會這樣做，完全取決於它懂不懂這些屬性，以及那臺交換器上到底有沒有 VLAN 42。

這就是廠商字典存在的理由。IETF 只標準化了少數幾個 tunnel 屬性，但每一家主要交換器廠商另外都有自家的私有屬性，用來做每使用者 ACL、頻寬設定檔、強制入口網站重新導向之類的事。某家交換器可能期待某個特定廠商屬性（VSA）配上特定整數編碼來表示 ACL 名稱，另一家則期待完全不同的東西。RADIUS 伺服器必須知道自己在跟哪一家講話，通常靠檢視 NAS-Identifier、NAS-Vendor 或來源 IP 來判斷，然後送出該廠商要的屬性。這是 FreeRADIUS 設定檔會愈長愈大的主因之一：策略邏輯不只是「你是誰」，還包括「你是哪種盒子、你想聽甚麼」。

就算屬性都對，NAS 也可能默默忽略。很多交換器收到一個沒有任何可辨識授權屬性的 Access-Accept，就逕自套用預設的連線埠設定，而那可能是開放 VLAN 或隔離 VLAN。使用者透過認證了，日誌寫著成功，連線埠卻落在錯的地方。要診斷這種問題，得看 NAS 端的日誌而不是 RADIUS 端的日誌，因為 RADIUS 伺服器其實做對了。一個好習慣是先用刻意極簡的 Access-Accept 測試，然後一次加一個屬性，逐步觀察 NAS 的行為。

另一個翻譯問題是型別轉換。RADIUS 屬性在字典裡有宣告型別：整數、字串、八位元字串、IP 位址。如果伺服器送出的值型別不對，NAS 可能把它解析成零、可能整個封包丟掉、也可能讓較舊的韌體崩潰。廠商字典不一定準確，某個值在某個韌體版本能用，換個版本就壞掉。這就是為甚麼一致性測試很重要：送出回覆、觀察 NAS 做甚麼，並把 NAS 的實際行為當成你真正必須滿足的規格。

最後，回覆正是授權與執行分道揚鑣的地方。RADIUS 伺服器可以決定某個使用者應該在 VLAN 42，但真正要把連線埠搬過去的是 NAS。如果 NAS 設定錯了、VLAN 用完了、或連線埠設定檔過期了，決策是做了，卻沒有被執行。任何操作 NAC 部署的人都必須理解這個落差：RADIUS 伺服器是政策決策點，NAS 是政策執行點，而 Access-Accept 就是必須在兩者之間安然透過翻譯的那則訊息。

## Key Takeaway

An Access-Accept is a message that must be translated by the NAS, and most real-world RADIUS failures happen in that translation, not in the decision itself.

## Related Concepts
- Vendor-Specific Attributes (VSAs)
- Policy decision point vs policy enforcement point

## Diagram
```mermaid
flowchart TD
    A[RADIUS Server Access Accept] --> B[Attribute Bag]
    B --> C{Translation Layer}
    C --> D[VLAN ID]
    C --> E[ACL]
    C --> F[QoS Profile]
    C --> G[Session Timeout]
    D --> H[NAS Applies Config]
    C --> H
    H --> I{Silent Ignore Risk}
```
