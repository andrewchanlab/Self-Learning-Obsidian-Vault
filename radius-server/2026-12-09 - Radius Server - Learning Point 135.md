---
title: "2026-12-09 - Radius Server - Learning Point 135"
tags:
  - learning
  - radius-server
created: 2026-12-09
---

# The Vendor-Specific Attribute: How RADIUS Grew Features Without Changing the Protocol

## English

RADIUS was standardised in the 1990s with a fixed set of attributes: User-Name, User-Password, NAS-IP-Address, Reply-Message, and a handful more. Every vendor, however, wanted to send things the original designers never imagined — a Wi-Fi controller's role name, a switch's QoS profile, a firewall's rule set, a VPN concentrator's tunnel parameters. Rather than fork the protocol, the designers reserved attribute type 26, Vendor-Specific, and declared that its payload would be a small container: a four-byte Vendor-Id (an IANA Private Enterprise Number) followed by one or more vendor-defined sub-attributes.

This is the escape hatch that let RADIUS survive three decades. The outer structure stays identical — every packet is still Code, Identifier, Length, Authenticator, then a list of type-length-value attributes. But inside a VSA, a vendor can pack anything: a string, an integer, an IP address, even a nested structure. Each vendor publishes its own dictionary file describing its sub-attribute numbers and types, and RADIUS servers load those dictionaries so that a named attribute like Cisco-AVPair or Aruba-User-Role can be referenced in policy rather than a raw hex blob.

The cost of this flexibility is interoperability friction. Two implementations can both claim to support a VSA while disagreeing on whether a value is encoded as a string or a 32-bit integer, whether it is padded to a four-byte boundary, or whether a length prefix counts itself. A value that one switch accepts happily may be silently discarded by another. This is why conformance testing and careful dictionary maintenance matter far more than they appear to.

A second trap is the 253-byte practical limit on a single attribute (the length field is one octet, so 255 is the ceiling, minus type and length bytes). Some vendors stuff long configuration strings into a VSA and then split them across multiple VSAs, which means the receiving side must reassemble in order — and attribute order within a packet is not guaranteed by the protocol. Standards work has tried to address this with extended attribute spaces, but legacy behaviour lingers.

For the undergraduate learning the protocol, the VSA is the perfect illustration of a design principle: keep the core small and stable, and give extension a well-defined shape. The same instinct appears in HTTP headers, in TLS extensions, and in DNS resource records. RADIUS did not need a version 2 because it had a hole in the attribute space that anyone could fill.

## 中文

RADIUS 在 1990 年代標準化時，只有一組固定的屬性：User-Name、User-Password、NAS-IP-Address、Reply-Message，還有少數幾個。然而每個廠商都想送出原始設計者從未想像過的東西——Wi-Fi 控制器的角色名稱、交換機的 QoS 設定檔、防火牆的規則集、VPN 集中器的隧道參數。設計者沒有分叉協議，而是保留了屬性型別 26，即 Vendor-Specific，並宣告它的負載是一個小容器：一個四位元組的 Vendor-Id（IANA 的私人企業編號），後面跟著一個或多個廠商自訂的子屬性。

這道逃生門讓 RADIUS 存活了三十年。外層結構始終不變——每個封包仍然是 Code、Identifier、Length、Authenticator，然後是一串型別-長度-值的屬性。但在 VSA 之內，廠商可以塞進任何東西：字串、整數、IP 位址，甚至嵌套結構。每個廠商發佈自己的字典檔，描述其子屬性編號與型別；RADIUS 伺服器載入這些字典，好讓像 Cisco-AVPair 或 Aruba-User-Role 這類具名屬性可以在政策中被引用，而不是一堆原始十六進位資料。

這份彈性的代價是互通性上的摩擦。兩套實作可以都聲稱支援某個 VSA，卻對某個值該編碼成字串還是 32 位元整數、是否要填充到四位元組邊界、長度前綴是否包含自己等問題各執一詞。一部交換機欣然接受的值，另一部可能默默丟棄。這就是為何符合性測試與仔細維護字典，遠比表面看來重要。

第二個陷阱是單一屬性約 253 位元組的實務上限（長度欄位只有一個八位元，故上限為 255，再減去型別與長度位元組）。有些廠商把冗長的設定字串塞進一個 VSA，然後拆成多個 VSA，這意味著接收方必須依序重組——而封包內屬性的順序在協議中並不受保證。標準化工作曾試圖以延伸屬性空間來解決，但舊有行為仍然揮之不去。

對學習這套協議的大學生而言，VSA 是設計原則的完美示範：把核心保持精簡而穩定，並給延伸一個定義清楚的形狀。同樣的直覺出現在 HTTP 標頭、TLS 擴充與 DNS 資源記錄之中。RADIUS 不需要第二版，因為它在屬性空間裡留了一個誰都能填的洞。

## Key Takeaway

The Vendor-Specific Attribute (type 26) is why RADIUS never needed a version 2: it gave every vendor a legal place to extend the protocol without touching the core.

## Related Concepts
- IANA Private Enterprise Number
- RADIUS dictionary files

## Diagram
```mermaid
flowchart TD
    A[RADIUS Packet] --> B[Fixed Attributes]
    A --> C[Attribute Type 26 VSA]
    C --> D[Vendor Id Four Bytes]
    C --> E[Vendor Sub Attributes]
    E --> F[Vendor Dictionary File]
    F --> G[Named Attribute In Policy]
    E --> H[Interop Risk Mismatch]
```
