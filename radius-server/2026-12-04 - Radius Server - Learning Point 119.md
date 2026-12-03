---
title: "2026-12-04 - Radius Server - Learning Point 119"
tags:
  - learning
  - radius-server
created: 2026-12-04
---

# The NAS as a Policy Enforcement Point: What RADIUS Can and Cannot Make It Do

## English

RADIUS is often described as the thing that 'lets you on the network', but strictly speaking the RADIUS server never touches a switch port. It only returns a packet of attributes; the Network Access Server (NAS) — a switch, wireless controller, VPN concentrator, or firewall — is the component that actually opens the port, assigns a VLAN, or drops the frame. This split is called the Policy Enforcement Point (PEP) versus Policy Decision Point (PDP) model, and understanding it explains most of the mysterious behaviour you will encounter in the field.

The practical consequence is that the NAS is a limited interpreter. It understands a finite set of attributes — Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id for VLAN assignment, Filter-Id for ACLs, Session-Timeout for forced reauthentication — and it silently ignores everything else in the reply. If a policy author returns a vendor-specific attribute that the switch's firmware does not recognise, the Access-Accept still arrives and the user still gets on, but with default settings. The server believes it has authorised a restricted VLAN; the switch has done nothing of the sort. This is the classic 'authorised but unenforced' gap.

A second subtlety is that the NAS controls the timing of the conversation. It decides when to send the Access-Request, how long to wait, whether to retry against a secondary server, and whether to apply the result at all. Some NAS platforms will accept an Access-Accept but fall back to a local policy if the reply lacks an expected attribute; others will reject a session if the reply contains attributes they consider malformed. The RADIUS server has no way to know which of these behaviours it is talking to unless the operator has documented the NAS model's quirks.

This is why conformance testing matters so much. A reply that works on one vendor's switch may be silently misapplied on another, and the only reliable way to know is to build a test matrix: send the exact attribute set the production server would send, and observe what the switch actually does to a real port. Attribute order, string versus integer encoding, and the presence of optional attributes like Egress-VLAN-Name or Tunnel-Assignment-Id can all change the outcome.

The mental model to carry away is that RADIUS is an advisory protocol. The server issues instructions, the NAS interprets them, and the gap between the two is where most real-world authorization bugs live. When a user reports 'I got the wrong VLAN', the first question is not what the RADIUS server decided, but what the NAS did with what it received.

## 中文

RADIUS 經常被形容為「讓你上網」的機制，但嚴格來說，RADIUS 伺服器從來不會觸碰交換機的埠。它只是回傳一個包含屬性的封包；真正開啟埠、分配 VLAN、丟棄訊框的，是網路存取伺服器（NAS）——可能是交換機、無線控制器、VPN 集中器或防火牆。這種分工叫做「政策執行點（PEP）對政策決策點（PDP）」模型，理解它有助於解釋你在實務上遇到的大多數神秘行為。

實務上的後果是：NAS 是一個能力有限的直譯器。它只認識有限的一組屬性——用於 VLAN 指派的 Tunnel-Type、Tunnel-Medium-Type、Tunnel-Private-Group-Id，用於 ACL 的 Filter-Id，用於強制重新認證的 Session-Timeout——對於回覆中其他的一切，它會默默忽略。如果政策作者回傳一個該交換機韌體不認識的廠商特定屬性，Access-Accept 依然會送達，使用者依然能上網，但用的是預設設定。伺服器以為自己授權了受限的 VLAN，交換機卻完全沒有這樣做。這就是典型的「已授權但未執行」落差。

第二個微妙之處是：NAS 掌控對話的時機。它決定何時送出 Access-Request、等多久、是否改向次要伺服器重試，以及到底要不要套用結果。有些 NAS 平臺會接受 Access-Accept，但若回覆缺少某個預期屬性，就退回本機政策；有些則會因為回覆含有它們認為格式錯誤的屬性而拒絕整個工作階段。除非操作者已記錄該 NAS 型號的怪癖，否則 RADIUS 伺服器根本無法知道自己正在跟哪一種行為對話。

這就是為何一致性測試如此重要。在某家廠牌交換機上可行的回覆，在另一家可能被默默錯誤套用，唯一可靠的方法就是建立測試矩陣：送出與正式伺服器完全相同的屬性集，觀察交換機對真實埠究竟做了什麼。屬性順序、字串或整數編碼、以及像 Egress-VLAN-Name 或 Tunnel-Assignment-Id 這類選用屬性是否存在，都可能改變結果。

要帶走的思維模型是：RADIUS 是一種建議性協定。伺服器發出指示，NAS 加以解釋，而兩者之間的落差，正是現實世界裡大多數授權錯誤的藏身之處。當使用者回報「我被分到錯的 VLAN」，第一個問題不是 RADIUS 伺服器決定了什麼，而是 NAS 拿到之後做了什麼。

## Key Takeaway

RADIUS only advises; the NAS enforces, and every authorization bug worth chasing lives in the gap between the two.

## Related Concepts
- Policy Enforcement Point
- Tunnel-Private-Group-Id

## Diagram
```mermaid
flowchart TD
    A[Supplicant] --> B[NAS Switch]
    B --> C[RADIUS Server]
    C --> D[Access Accept Attributes]
    D --> E[NAS Interprets Attributes]
    E --> F[Known Attributes Enforced]
    E --> G[Unknown Attributes Ignored]
    F --> H[Port VLAN ACL Applied]
    G --> H
```
