---
title: "2026-11-22 - Radius Server - Learning Point 83"
tags:
  - learning
  - radius-server
created: 2026-11-22
---

# The Ordering of Attributes and the Fragility of Positional Parsing

## English

RADIUS attributes are commonly described as a dictionary of type-length-value (TLV) fields: each attribute begins with a one-byte Type, then a one-byte Length covering the whole attribute including those two bytes, then the Value. Because every attribute carries its own length, the receiver can walk the list without knowing in advance what is coming. In principle this makes attribute order irrelevant — a server could put Filter-Id before or after Tunnel-Type and the meaning would be identical. In practice, a surprising amount of deployed equipment quietly assumes an order, and that assumption is where interoperability bugs are born. A NAS that looks for the first VLAN-related attribute it encounters, rather than the one the policy intended, can put a user on the wrong segment simply because the server emitted the attributes in a different sequence than the vendor's test lab did.

The deeper issue is that RADIUS has no schema for attribute relationships. Nothing in the protocol says that Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id must appear together, in that order, or that a given Tunnel-Type only makes sense with a given Medium-Type. That contract lives entirely in RFC 2868 and in vendor documentation, and it is enforced (or not) by whoever writes the parsing code. When a server sends Tunnel-Type without a matching Tunnel-Private-Group-Id, some switches ignore the whole group, some default to a guest VLAN, and some log an error and fall back to whatever the port was already doing. The protocol delivered a syntactically valid packet; the semantics were incomplete, and the outcome is whatever the NAS vendor decided.

A related trap is the multi-valued attribute. RADIUS permits the same Type to appear more than once in a packet, and the order of those repetitions is significant in some use cases — EAP-Message, for instance, is concatenated in the order received to reassemble a long EAP conversation. A proxy or policy engine that reorders attributes while rewriting a packet can therefore silently corrupt an EAP exchange, even though it never touched the bytes inside any individual attribute. This is why careful implementations preserve the relative order of repeated attributes of the same Type even when they are free to reorder distinct Types.

For operators, the practical lesson is to treat attribute ordering as part of the contract you test, not an implementation detail you can ignore. When you upgrade a RADIUS server or change a policy that constructs replies, capture the raw reply with a packet tool and compare the attribute sequence against what the previous version produced. If a vendor's NAS is documented to require a particular order, encode that requirement in your own test suite so a future policy edit cannot quietly break it. The protocol gives you freedom; the ecosystem may not.

Finally, remember that the dictionary defines types and lengths but not ordering rules, and that any middlebox — a proxy, a load balancer that inspects payloads, a reply-rewriting policy — is a place where order can change. Treat the reply as a structured document whose layout matters to the consumer, and you will catch a class of bugs that otherwise only surface as mysterious VLAN misassignments in production.

## 中文

RADIUS 屬性通常被描述為一個 type-length-value（TLV，型別—長度—值）字典：每個屬性以一個位元組的 Type 開始，接著是一個位元組的 Length（涵蓋整個屬性，包括這兩個位元組），然後是 Value。因為每個屬性都自帶長度，接收方可以逐個走訪整個清單，而不需要事先知道後面會出現什麼。理論上這令屬性次序無關緊要——伺服器把 Filter-Id 放在 Tunnel-Type 之前或之後，意義應該完全相同。但實際上，相當多已部署的裝置悄悄假設了某種次序，而這個假設正是互通性錯誤的溫床。一部 NAS 若只尋找它遇到的第一個與 VLAN 相關的屬性，而不是政策真正意圖的那一個，就可能僅因為伺服器發出的屬性次序與廠商測試實驗室不同，而把使用者放到錯誤的網段。

更深層的問題是，RADIUS 對屬性之間的關係沒有任何 schema（結構描述）。協議裡沒有任何東西規定 Tunnel-Type、Tunnel-Medium-Type 與 Tunnel-Private-Group-Id 必須一起出現、必須依此次序，或某個 Tunnel-Type 只配某個 Medium-Type 才合理。這個契約完全存在於 RFC 2868 與廠商檔案之中，並由寫解析程式碼的人去執行（或不去執行）。當伺服器送出 Tunnel-Type 卻沒有對應的 Tunnel-Private-Group-Id 時，有些交換器會忽略整組屬性，有些會預設到訪客 VLAN，有些則記錄錯誤並退回埠口原本的狀態。協議送出了一個語法上有效的封包；語意卻不完整，結果就取決於 NAS 廠商的決定。

另一個相關陷阱是多值屬性。RADIUS 允許同一個 Type 在同一個封包中出現多於一次，而這些重複專案的次序在某些用途中是有意義的——例如 EAP-Message 會依收到的次序串接，以重組一段冗長的 EAP 對話。因此，一個在改寫封包時重新排列屬性的代理或政策引擎，即使從未改動任何單一屬性內的位元組，也可能悄悄破壞一次 EAP 交換。這就是為何謹慎的實作在可以自由重排不同 Type 的同時，仍會保留同一 Type 重複屬性之間的相對次序。

對營運者而言，實際的教訓是把屬性次序視為你必須測試的契約一部分，而不是可以忽略的實作細節。當你升級 RADIUS 伺服器，或更改某個建構回覆的政策時，用封包工具擷取原始回覆，並把屬性序列與舊版本產生的結果作比較。如果某廠商的 NAS 檔案明言要求特定次序，就把這個要求寫進你自己的測試套件，令將來的政策修改不能悄悄破壞它。協議給你自由；生態系統未必。

最後，請記住字典定義的是型別與長度，而不是次序規則；而任何中間盒——代理、會檢查酬載的負載平衡器、改寫回覆的政策——都是次序可能改變的地方。把回覆視為一份佈局對消費者有意義的結構化檔案，你就能捕捉到一整類原本只會在生產環境中以神秘的 VLAN 錯配形式浮現的錯誤。

## Key Takeaway

RADIUS attributes are self-describing but not self-ordering, so treat attribute sequence as part of the interoperability contract you must test, especially around repeated attributes like EAP-Message.

## Related Concepts
- Attribute-Value Pairs
- The RADIUS Dictionary as a Contract

## Diagram
```mermaid
flowchart TD
    A[Server builds attribute list] --> B[Each attribute has Type Length Value]
    B --> C[Receiver walks list by length]
    C --> D[Order should be irrelevant]
    D --> E[Some NAS assumes fixed order]
    E --> F[First VLAN attribute wins]
    F --> G[Wrong segment assigned]
    C --> H[No schema for relationships]
    H --> G
```
