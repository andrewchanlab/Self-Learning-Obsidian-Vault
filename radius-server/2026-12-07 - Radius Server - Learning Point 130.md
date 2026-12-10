---
title: "2026-12-07 - Radius Server - Learning Point 130"
tags:
  - learning
  - radius-server
created: 2026-12-07
---

# What the Server Tells the NAS After the Answer: Reply Attributes as a Second Language

## English

Most discussions of RADIUS focus on the binary decision — Access-Accept or Access-Reject — but the reply attributes carried in an Access-Accept are where the real operational power lives. A successful authentication is just the beginning; the attributes in the reply tell the NAS how to treat the session. Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id together instruct the switch to place the port in a specific VLAN. Filter-Id names an access control list the switch should apply. Session-Timeout sets a hard limit on the session's lifetime in seconds. Idle-Timeout disconnects the session after a period of inactivity. These attributes are the vocabulary through which the RADIUS server shapes the network, and misunderstanding them is a common source of "it authenticated but nothing worked" tickets.

The encoding matters as much as the semantics. Tunnel-Type is an integer from an IANA registry: VLAN is 13, and Tunnel-Medium-Type for IEEE-802 is 6. If a switch receives Tunnel-Type=13 but Tunnel-Medium-Type is missing or wrong, it may ignore the VLAN assignment entirely. Similarly, Tunnel-Private-Group-Id is a string, but some switches expect a numeric VLAN ID and will reject a non-numeric value. The RADIUS dictionary declares each attribute's type — integer, string, octet string, IPv4 address — and the server must encode the value according to that type. A mismatch between the dictionary's declared type and the switch's expectation is one of the most common interoperability failures, and it produces no error message: the switch simply ignores the attribute.

Beyond VLANs, reply attributes control a surprising range of behavior. The Class attribute is opaque data the server can use to correlate the session with later accounting records — the NAS echoes it back in Accounting-Request packets. The Acct-Interim-Interval attribute tells the NAS how often to send interim accounting updates, which is essential for billing and for detecting sessions that ended without a proper Accounting-Stop. The Framed-IP-Address attribute assigns a specific IP address to the session, used in some VPN and PPP deployments. The Reply-Message attribute carries text the NAS may display to the user, though many NASes ignore it. Each attribute is a small contract between the server and the NAS, and the contract is only as good as the NAS's implementation.

The operational trap is that reply attributes are advisory, not mandatory. The RADIUS specification does not require the NAS to honor any particular attribute, and real-world NASes vary widely in which attributes they support and how strictly they interpret them. A switch from one vendor may apply a VLAN assignment only if the port is in a specific mode; a wireless controller may ignore Session-Timeout for certain EAP methods. This is why testing reply attributes in a lab with the exact NAS model and firmware version is essential — the same attribute set that works on one switch model may be silently dropped on another. The server's job is to send the attributes; the NAS's job is to interpret them, and the gap between those two jobs is where most authorization surprises live.

A useful discipline is to treat the reply attribute set as a versioned interface. Document which attributes each NAS model honors, test them explicitly with radclient and a real switch, and log the reply attributes the server sends alongside the NAS's observed behavior. When a user reports that they authenticated but landed in the wrong VLAN, the first question should be: what did the server send, and what did the NAS do with it? The answer usually lies in the gap between the two — a missing attribute, a type mismatch, or a NAS that quietly ignores an attribute it does not recognize. Understanding that gap is what turns RADIUS from a black box into a controllable system.

## 中文

大多數關於 RADIUS 的討論都集中在二元決策——Access-Accept 或 Access-Reject——但 Access-Accept 中攜帶的應答屬性才是真正運維力量所在。成功的認證只是開始；應答中的屬性告訴 NAS 如何處理會話。Tunnel-Type、Tunnel-Medium-Type 和 Tunnel-Private-Group-Id 一起指示交換機將端口放入特定 VLAN。Filter-Id 命名交換機應應用的訪問控制列表。Session-Timeout 設置會話生命週期的硬限制（以秒為單位）。Idle-Timeout 在閒置一段時間後斷開會話。這些屬性是 RADIUS 伺服器塑造網絡的詞彙，誤解它們是「認證通過但什麼都不工作」工單的常見來源。

編碼與語義同樣重要。Tunnel-Type 是來自 IANA 註冊表的整數：VLAN 是 13，IEEE-802 的 Tunnel-Medium-Type 是 6。如果交換機收到 Tunnel-Type=13 但 Tunnel-Medium-Type 缺失或錯誤，它可能完全忽略 VLAN 分配。同樣，Tunnel-Private-Group-Id 是字符串，但一些交換機期望數字 VLAN ID，會拒絕非數字值。RADIUS 字典聲明每個屬性的類型——整數、字符串、八位字符串、IPv4 地址——伺服器必須根據該類型編碼值。字典聲明的類型與交換機期望之間的錯配是最常見的互操作性故障之一，而且它不產生錯誤消息：交換機只是忽略該屬性。

除了 VLAN，應答屬性控制著令人驚訝的行為範圍。Class 屬性是伺服器可用於將會話與後續計費記錄關聯的不透明數據——NAS 在 Accounting-Request 數據包中回顯它。Acct-Interim-Interval 屬性告訴 NAS 多久發送一次臨時計費更新，這對於計費和檢測未通過正確 Accounting-Stop 結束的會話至關重要。Framed-IP-Address 屬性為會話分配特定 IP 地址，用於某些 VPN 和 PPP 部署。Reply-Message 屬性攜帶 NAS 可能向用戶顯示的文本，儘管許多 NAS 忽略它。每個屬性都是伺服器與 NAS 之間的小契約，而契約的好壞取決於 NAS 的實現。

運維陷阱在於應答屬性是建議性的，不是強制性的。RADIUS 規範不要求 NAS 遵守任何特定屬性，而現實世界的 NAS 在支持哪些屬性以及如何嚴格解釋它們方面差異很大。一個廠商的交換機可能僅在端口處於特定模式時應用 VLAN 分配；無線控制器可能對某些 EAP 方法忽略 Session-Timeout。這就是為什麼在實驗室中用確切的 NAS 型號和固件版本測試應答屬性至關重要——在一種交換機型號上有效的相同屬性集可能在另一種上被靜默丟棄。伺服器的工作是發送屬性；NAS 的工作是解釋它們，而這兩項工作之間的差距正是大多數授權意外所在。

一個有用的紀律是將應答屬性集視為版本化接口。記錄每個 NAS 型號遵守哪些屬性，用 radclient 和真實交換機顯式測試它們，並將伺服器發送的應答屬性與 NAS 觀察到的行為一起記錄。當用戶報告他們認證了但落在錯誤的 VLAN 時，第一個問題應該是：伺服器發送了什麼，NAS 用它做了什麼？答案通常位於兩者之間的差距中——缺失的屬性、類型錯配，或一個靜默忽略它不認識的屬性的 NAS。理解這個差距是將 RADIUS 從黑盒轉變為可控系統的關鍵。

## Key Takeaway

Reply attributes like Tunnel-Type and Session-Timeout are advisory contracts the NAS may silently ignore, so interoperability depends on testing the exact NAS model and documenting which attributes it honors.

## Related Concepts
- Tunnel-Type and VLAN assignment attributes
- NAS attribute interpretation variance

## Diagram
```mermaid
flowchart TD
    A[Access Accept] --> B[Tunnel Type]
    A --> C[Tunnel Medium Type]
    A --> D[Tunnel Private Group Id]
    A --> E[Filter Id]
    A --> F[Session Timeout]
    A --> G[Idle Timeout]
    A --> H[Class]
    B --> I[VLAN Assignment]
    C --> I
    D --> I
    E --> J[ACL Applied]
    F --> K[Session Limit]
    G --> L[Idle Disconnect]
    H --> M[Accounting Correlation]
```
