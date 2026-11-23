---
title: "2026-11-21 - Radius Server - Learning Point 80"
tags:
  - learning
  - radius-server
created: 2026-11-21
---

# The RADIUS Dictionary as a Contract: Type Coercion and the Encoding Traps

## English

Every RADIUS attribute is defined in a dictionary file that declares its name, its numeric type code, and its value type: string, integer, IP address, date, or a structured block like the tagged or concatenated forms. This dictionary is not decoration; it is the schema the server uses to serialise values onto the wire and to parse them back. When a policy says to set a VLAN, the server consults the dictionary to learn that Tunnel-Type is a 4-byte integer, that Tunnel-Medium-Type is also an integer, and that Tunnel-Private-Group-Id is a string, then packs them into the reply in exactly that shape. If you invent an attribute name that is not in the dictionary, the server will refuse to encode it or will drop it silently, depending on configuration.

The subtlety is that RADIUS has no self-describing typing on the wire. A raw Attribute-Value Pair is just a type byte, a length byte, and a blob of octets. The receiver only knows how to interpret the blob because both sides share the same dictionary. This is why vendor-specific attributes exist inside Vendor-Specific Attribute (VSA) containers: the type byte 26 says "vendor blob follows," then a four-byte vendor ID, then a one-byte vendor type, a one-byte length, and finally the value. Two vendors can both use type 1 with completely different meanings, and neither breaks the other, because the vendor ID disambiguates them. The dictionary is the Rosetta stone that makes this work.

Practical bugs come from type mismatch. A policy that writes an integer where a string is expected, or an IP address where a date is expected, may produce a reply the NAS cannot parse. Worse, some implementations will happily encode a string-typed attribute with a value that happens to look like an integer, and the NAS will interpret it differently than the server intended. Similarly, if you send a 64-bit counter as a 32-bit integer, the upper bits are lost. When you see a NAS reject a perfectly reasonable reply, the first thing to check is whether the dictionary in use matches the vendor's documentation for that attribute, and whether the attribute's type is what you assumed.

A second trap is the "tagged" attribute form. Some string attributes can be prefixed with a one-byte tag so that, for example, Tunnel-Private-Group-Id can carry a VLAN per tunnel. If you set the attribute without a tag, or with the wrong tag, the NAS may ignore it. The server's dictionary tells it whether tagging is allowed; the NAS's firmware decides what to do with it. When a VLAN assignment silently fails, the encoding is often the culprit, not the policy logic. Reading the dictionary entry before writing the policy saves hours.

Finally, dictionaries are versioned and extensible. Vendors ship dictionary files that add their own attributes; a server that lacks the file cannot encode them. This is why a working configuration can break after an upgrade: a new dictionary entry changes the default type or adds a validation rule. Treat the dictionary as part of the deployment contract, pin its version, and diff it when you upgrade, exactly as you would a schema migration in a database.

## 中文

每一個 RADIUS 屬性都定義在字典檔中，字典會宣告它的名稱、數字型別程式碼，以及值的型別：字串、整數、IP 位址、日期，或像 tagged、串接式等結構化區塊。字典不是裝飾品，它是伺服器把值序列化到線路上、再解析回來的結構描述。當政策說要設定 VLAN 時，伺服器會查字典得知 Tunnel-Type 是 4 位元組整數、Tunnel-Medium-Type 也是整數、Tunnel-Private-Group-Id 是字串，然後照這個形狀打包進回覆。如果你編造一個字典裡沒有的屬性名稱，伺服器會拒絕編碼，或依設定默默丟棄。

微妙之處在於：RADIUS 線上路上並沒有自我描述的型別。原始的 Attribute-Value Pair 只是一個型別位元組、一個長度位元組，加上一段八位元組資料。接收端之所以知道怎麼解讀，是因為兩邊共用同一份字典。這就是廠商特定屬性（VSA）存在於 Vendor-Specific Attribute（型別 26）容器裡的原因：26 代表「後面是廠商資料」，接著是四位元組廠商 ID、一個位元組的廠商型別、一個位元組的長度，最後才是值。兩個廠商可以都用型別 1 卻代表完全不同的東西，彼此不會衝突，因為廠商 ID 把它們區分開了。字典就是讓這件事成立的羅塞塔石碑。

實務上的 bug 多半來自型別不匹配。政策把整數寫進預期字串的位置，或把 IP 位址寫進預期日期的位置，可能產出 NAS 無法解析的回覆。更糟的是，有些實作會開心地用一個看起來像整數的字串去編碼字串型別屬性，而 NAS 的解讀和伺服器意圖不同。同樣地，把 64 位元計數器塞進 32 位元整數，高位會遺失。當你看到 NAS 拒絕一個看起來很合理的回覆，第一件事就是檢查所用字典是否與該屬性的廠商檔案一致，以及型別是否如你所假設。

第二個陷阱是「tagged」屬性形式。某些字串屬性可以加一個位元組的標籤字首，例如 Tunnel-Private-Group-Id 可以按通道各帶一個 VLAN。如果你設定屬性時沒加標籤，或標籤錯了，NAS 可能直接忽略。伺服器的字典會告訴它是否允許標籤；NAS 的韌體則決定怎麼處理。當 VLAN 指派默默失敗時，元兇往往是編碼，而不是政策邏輯。寫政策前先讀字典條目，可以省下好幾小時。

最後，字典是有版本、可擴充的。廠商會附上字典檔加入自家屬性；沒有該檔案的伺服器就無法編碼它們。這就是為什麼升級後原本能用的設定會壞掉：新的字典條目改變了預設型別或加了驗證規則。把字典當成部署契約的一部分，鎖定版本，升級時做差異比對，就像資料庫的 schema migration 一樣。

## Key Takeaway

The dictionary is the schema that both the server and the NAS must agree on; most mysterious encoding failures are really dictionary or type mismatches.

## Related Concepts
- Attribute-Value Pairs
- Vendor-Specific Attributes

## Diagram
```mermaid
flowchart TD
    A[Policy Request] --> B[Dictionary Lookup]
    B --> C[Type Code]
    B --> D[Value Type]
    C --> E[Encode AVP]
    D --> E
    E --> F[Wire Blob]
    F --> G[Receiver Dictionary]
    G --> H[Parse Value]
    B --> I[Unknown Name]
    I --> J[Refuse Or Drop]
```
