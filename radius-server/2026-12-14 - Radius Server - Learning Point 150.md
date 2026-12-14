---
title: "2026-12-14 - Radius Server - Learning Point 150"
tags:
  - learning
  - radius-server
created: 2026-12-14
---

# The Attribute That Was Never in the RFC: How Vendor-Specific Attributes Let RADIUS Grow Without Breaking

## English

RADIUS was standardised in the late 1990s with a fixed attribute space of one byte for the type, which caps it at 255 distinct attributes. Vendors immediately needed more: proprietary VLAN tagging, bandwidth profiles, ACL names, URL redirects for captive portals, and dozens of other knobs. The escape hatch is the Vendor-Specific Attribute, type 26. Its value is a four-byte Vendor-Id (an IANA Private Enterprise Number, such as 9 for Cisco or 311 for Microsoft) followed by one or more vendor-defined sub-attributes, each with its own one-byte type and one-byte length. The outer attribute is standard; everything inside is the vendor's private language.

This design is why RADIUS has survived for three decades. The core protocol never had to change to support a new switch feature: a vendor registers a Private Enterprise Number, documents its sub-attributes, ships a dictionary file, and the server can encode and decode them. FreeRADIUS, for example, ships a large dictionary directory where each vendor's file declares the Vendor-Id and the sub-attribute names and types. When a policy says `Cisco-AVPair = "shell:priv-lvl=15"`, the server is really emitting a type-26 attribute with Vendor-Id 9 and a string sub-attribute.

The cost is interoperability. A VSAs meaning is defined only by the vendor's documentation, and different vendors sometimes reuse the same sub-attribute number for different things. Two switches from different manufacturers given the same VSA will interpret it differently, or ignore it. Worse, some NASes silently drop VSAs they do not recognise, so a policy that works on one model fails without any error on another. This is why conformance testing matters: you must verify that the specific firmware on the specific model actually honours the VSA you are sending.

There is also an encoding hazard. The sub-attribute length is one byte, so a single VSA payload cannot exceed roughly 250 bytes, and long values must be split across multiple VSAs or truncated. Some vendors define their own concatenation rules; others do not. A long Filter-Id or a certificate blob may silently truncate. Always check the vendor's documented maximum and test with realistic value lengths, not just short lab strings.

Finally, VSAs are a governance problem as much as a technical one. A dictionary entry is a contract: if you upgrade the server and the vendor's dictionary changes a sub-attribute's type from string to integer, existing policies may break or, worse, silently coerce. Keep vendor dictionaries under version control, pin them alongside the server version, and treat a dictionary change like a schema migration.

## 中文

RADIUS 在 1990 年代末標準化時，屬性空間固定為型別一個位元組，因此上限只有 255 種屬性。廠商立刻需要更多：專屬 VLAN 標記、頻寬設定檔、ACL 名稱、 captive portal 的 URL 重導，以及數十種其他開關。逃生口就是 Vendor-Specific Attribute（廠商特定屬性），型別 26。它的值是一個四位元組的 Vendor-Id（IANA 私有企業編號，例如 Cisco 是 9、Microsoft 是 311），後面接著一個或多個廠商自訂的子屬性，每個子屬性各有自己的單位元組型別與長度。外層屬性是標準的；裡面的一切則是廠商的私有語言。

這個設計正是 RADIUS 能存活三十年的原因。核心協定從不需要為了支援新交換器功能而改變：廠商註冊私有企業編號、記載其子屬性、附上字典檔，伺服器就能編碼與解碼。例如 FreeRADIUS 就附帶一個龐大的字典目錄，每個廠商的檔案宣告 Vendor-Id 以及子屬性的名稱與型別。當政策寫 `Cisco-AVPair = "shell:priv-lvl=15"` 時，伺服器實際上送出的是型別 26、Vendor-Id 9、內含字串子屬性的屬性。

代價是互通性。VSA 的意義只由廠商檔案定義，不同廠商有時會把同一個子屬性編號用在不同用途。兩臺不同廠牌的交換器收到同一個 VSA，會各自解讀或直接忽略。更糟的是，有些 NAS 會無聲丟棄不認識的 VSA，於是某型號可用的政策在另一型號上失效卻毫無錯誤。這就是為何必須做符合性測試：你得驗證特定型號的特定韌體真的會遵守你送出的 VSA。

還有編碼風險。子屬性長度是一個位元組，單一 VSA 承載內容最多約 250 位元組，過長的值必須拆成多個 VSA 或被截斷。有些廠商自訂串接規則，有些沒有。冗長的 Filter-Id 或憑證資料可能無聲截斷。永遠要查閱廠商記載的上限，並用真實長度的值測試，而不是隻測實驗室裡的短字串。

最後，VSA 既是技術問題也是治理問題。字典條目是一份契約：若升級伺服器後廠商字典把某子屬性從字串改成整數，既有政策可能失效，甚至更糟地無聲轉型。把廠商字典納入版本控制，與伺服器版本一起鎖定，並把字典變更當成結構描述遷移來對待。

## Key Takeaway

Vendor-Specific Attributes are RADIUS's extension mechanism, and their power comes with a matching obligation to version-pin vendor dictionaries and conformance-test each device model.

## Related Concepts
- IANA Private Enterprise Numbers
- FreeRADIUS dictionary files

## Diagram
```mermaid
flowchart TD
    A[Policy Needs Vendor Feature] --> B[Emit Type 26 Attribute]
    B --> C[Four Byte Vendor Id]
    C --> D[Vendor Sub Attributes]
    D --> E[Server Dictionary Encodes]
    E --> F[NAS Receives VSA]
    F --> G[Vendor Firmware Decodes]
    G --> H[Feature Applied or Dropped]
```
