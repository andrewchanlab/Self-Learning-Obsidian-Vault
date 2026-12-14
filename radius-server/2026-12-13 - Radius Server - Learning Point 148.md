---
title: "2026-12-13 - Radius Server - Learning Point 148"
tags:
  - learning
  - radius-server
created: 2026-12-13
---

# The Filter-Id Attribute: The Most Portable Way to Say Which Policy Applies

## English

When a RADIUS server returns an Access-Accept, it usually wants the NAS to do something specific: put this user in a particular VLAN, apply this ACL, give this device a bandwidth profile. Many of those instructions are vendor-specific attributes, which means the server must know exactly which switch model is asking. Filter-Id is the escape hatch. Defined in RFC 2865 as a simple string, it is conventionally used to name an access list or policy that already exists on the NAS, and the server simply says which one to apply.

The elegance is in the indirection. The server does not describe the policy; it names it. The switch owns the definition of what a filter called 「staff-restricted」 means, and the RADIUS reply just points at it. This keeps the reply small, keeps vendor quirks out of the server, and lets the network team change what a filter does without touching the RADIUS configuration at all. It also means the same reply can be understood by switches from different vendors, as long as each has a filter of that name configured.

The cost is a hidden coupling. The RADIUS policy and the switch configuration are now two halves of one decision, stored in two places, changed by two teams. If someone renames a filter on the switch, logins do not fail; they succeed with the wrong policy, or the switch silently ignores an unknown filter name. This is one of the classic silent failure modes: Access-Accept, user gets in, but on the wrong network segment.

Filter-Id is also frequently overloaded. Some NAS platforms accept multiple Filter-Id attributes and apply them in sequence; others apply only the first and ignore the rest; others concatenate them. RFC 2865 permits zero or more instances of the attribute, so a server that sends three is technically conformant, but the behaviour is not portable. If you need layered policy, verify against each specific NAS model rather than assuming.

When designing, treat Filter-Id as a contract with a version number. Document which filter names exist on which device class, keep the naming scheme stable, and monitor for Access-Accepts whose Filter-Id the NAS does not recognise. The protocol will not tell you the name was wrong; only your observability will.

## 中文

當 RADIUS 伺服器回傳 Access-Accept，它通常想 NAS 做某些具體的事：把這個使用者放進某個 VLAN、套用這條 ACL、給這部裝置這個頻寬設定檔。這些指示很多是廠商專屬屬性，意味著伺服器必須準確知道是哪一款交換機在發問。Filter-Id 就是逃生門。它在 RFC 2865 中定義為簡單字串，慣例上用來命名 NAS 上已存在的存取清單或政策，伺服器只是說要套用哪一個。

巧妙之處在於這層間接。伺服器不描述政策，只命名政策。交換機擁有「名為 staff-restricted 的過濾器是什麼意思」的定義權，RADIUS 回覆只是指向它。這讓回覆保持精簡、把廠商怪癖擋在伺服器之外，並讓網路團隊更改過濾器的實際內容時完全不用碰 RADIUS 設定。這也意味著同一個回覆可以被不同廠商的交換機理解，只要每部都設定了同名過濾器。

代價是隱藏的耦合。RADIUS 政策與交換機設定現在是同一個決定的兩半，存放在兩個地方，由兩個團隊修改。如果有人在交換機上重新命名過濾器，登入不會失敗；它們會以錯誤的政策成功，或者交換機默默忽略不認識的過濾器名稱。這是經典的靜默失敗模式之一：Access-Accept、使用者進來了，但落在錯誤的網段。

Filter-Id 也經常被超載使用。有些 NAS 平臺接受多個 Filter-Id 屬性並依序套用；有些只套用第一個、其餘忽略；有些則把它們串接。RFC 2865 容許該屬性出現零次或多次，所以送出三個的伺服器技術上合規，但行為不可移植。若你需要分層政策，請逐款 NAS 型號驗證，不要假設。

設計時，把 Filter-Id 當成帶版本號的合約。記錄哪些過濾器名稱存在於哪一類裝置、保持命名方案穩定，並監察那些 NAS 不認識其 Filter-Id 的 Access-Accept。協定不會告訴你名字錯了；只有你的可觀測性會。

## Key Takeaway

Filter-Id works by naming a policy the NAS already owns, which keeps replies portable but hides half the decision in switch configuration where silent mismatches live.

## Related Concepts
- VLAN assignment authorization
- Vendor-Specific Attributes

## Diagram
```mermaid
flowchart TD
    A[RADIUS Server] --> B[Access Accept]
    B --> C[Filter Id Attribute]
    C --> D[NAS Switch]
    D --> E[Lookup Local Filter]
    E --> F[Apply Policy]
    E --> G[Unknown Filter Ignored]
    F --> H[User Placed On Correct Segment]
    G --> H
```
