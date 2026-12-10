---
title: "2026-12-11 - Radius Server - Learning Point 142"
tags:
  - learning
  - radius-server
created: 2026-12-11
---

# The Dictionary Is a Contract: Why the Same Bytes Mean Different Things to Different Vendors

## English

A RADIUS attribute is just a Type-Length-Value triplet: one byte of type, one byte of length, and then the value. The protocol itself does not care what a type number means; it only cares that the length matches and the packet is well-formed. Meaning is assigned by convention, recorded in a dictionary file that maps type numbers to names and data types. The original RFC-defined attributes occupy types 1 through 39 or so, and everything above that is either a standard extension or a vendor-specific attribute (VSA) carried inside type 26. This design is why RADIUS has survived for decades: new features can be added without changing the wire format, just by defining new type numbers.

But the dictionary is not just documentation; it is a contract that every implementation must agree on. When a switch sends attribute type 26 with a vendor ID of, say, 9 and a sub-type of 1, it means one thing to a Cisco-aware dictionary and something else to a dictionary that does not know that vendor. If the server's dictionary does not match the NAS's expectations, the attribute is either ignored, misparsed, or treated as opaque bytes. Worse, if the server sends back an attribute the NAS does not understand, the NAS may drop the whole reply or ignore the attribute entirely, which means a policy decision that looked correct on the server has no effect on the network. This is the root of a huge class of "it works on the test switch but not the production switch" problems.

Data types add another layer of fragility. The dictionary declares whether an attribute is a string, an integer, an IPv4 address, or something else. An integer attribute is encoded as four bytes in network byte order, but a vendor might define a similar attribute as a string containing digits, or as an integer with a different width. If the server encodes a value as an integer and the NAS expects a string, the NAS may interpret the bytes as garbage, or worse, as a valid but wrong value. A classic example is VLAN assignment: some vendors use Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id as a triple, while others use a vendor-specific integer attribute. Sending the wrong one produces a login that succeeds but lands the user in the wrong VLAN, or in no VLAN at all.

The practical discipline that follows is to treat the dictionary as part of the configuration contract between the NAS and the server, and to test it explicitly. When onboarding a new switch model, capture what it actually sends with a packet capture or a server debug log, compare it to the vendor's documented attribute list, and verify that the server's dictionary has matching definitions. When you send reply attributes, verify on the NAS side that they took effect, not just on the server side that they were sent. And when a vendor publishes a dictionary file, treat it as code: version it, review changes, and test upgrades, because a dictionary change can silently alter how existing attributes are parsed.

A useful analogy is a shared language between two offices. The words are the type numbers, the grammar is the encoding rules, and the dictionary is the phrasebook. If one office updates its phrasebook and the other does not, they can still exchange sounds, but the meaning drifts. RADIUS's longevity comes from the fact that the phrasebook is extensible and backward compatible, but that same extensibility is why conformance testing and careful dictionary management matter so much. The protocol is simple; the ecosystem of meanings built on top of it is where the real complexity lives.

## 中文

一個 RADIUS attribute 就只是一個 Type-Length-Value 三元組：一個 byte 的 type、一個 byte 的 length，然後是 value。協定本身不在乎某個 type 編號代表什麼；它只在乎 length 對不對、封包格式正不正確。意義是由慣例指派的，記錄在一個 dictionary 檔案裡，把 type 編號對應到名稱和資料型別。原本由 RFC 定義的 attributes 佔用 type 1 到 39 左右，再往上不是標準擴充，就是塞在 type 26 裡的 vendor-specific attribute（VSA）。這個設計正是 RADIUS 能存活幾十年的原因：新功能可以加入而不改變 wire format，只要定義新的 type 編號就好。

但 dictionary 不只是文件；它是每個實作都必須同意的契約。當交換機送出 attribute type 26、vendor ID 假設是 9、sub-type 是 1，對一個認識該廠商的 dictionary 來說是一個意思，對一個不認識該廠商的 dictionary 來說又是另一個意思。如果伺服器的 dictionary 和 NAS 的期望不符，這個 attribute 不是被忽略、就是被誤解析、或被當成不透明的 bytes。更糟的是，如果伺服器回送一個 NAS 看不懂的 attribute，NAS 可能把整個回覆丟掉、或完全忽略那個 attribute，這意味著一個在伺服器上看起來正確的政策決定，在網路上毫無效果。這就是「測試機上交換機可以、生產交換機不行」這一大類問題的根源。

資料型別再加上一層脆弱性。dictionary 宣告某個 attribute 是字串、整數、IPv4 位址、還是別的。整數 attribute 以 network byte order 編碼成四個 bytes，但某個廠商可能把類似的 attribute 定義成包含數字的字串，或定義成不同寬度的整數。如果伺服器把值編碼成整數而 NAS 期望字串，NAS 可能把那些 bytes 解讀成垃圾，或更糟，解讀成合法但錯誤的值。經典例子是 VLAN 指派：有些廠商用 Tunnel-Type、Tunnel-Medium-Type、Tunnel-Private-Group-Id 這個三元組，有些則用廠商特定的整數 attribute。送錯一個，就會產生「登入成功但被丟到錯誤 VLAN、或根本沒 VLAN」的結果。

由此得出的實務紀律，是把 dictionary 當成 NAS 和伺服器之間設定契約的一部分，並且明確測試它。導入新交換機型號時，用封包擷取或伺服器 debug log 抓下它實際送出的東西，和廠商文件上的 attribute 清單比對，確認伺服器的 dictionary 有相符的定義。送出回覆 attributes 時，要在 NAS 那一側確認它們生效了，而不是只在伺服器那一側確認它們被送出了。而當廠商公布 dictionary 檔案時，要把它當程式碼看待：納入版本控制、審查變更、測試升級，因為 dictionary 的變動可能悄悄改變既有 attributes 的解析方式。

一個好用的類比是兩個辦公室之間的共同語言。詞彙是 type 編號，文法是的編碼規則，dictionary 就是常用語手冊。如果一個辦公室更新了手冊而另一個沒有，他們還是可以交換聲音，但意義會漂移。RADIUS 的長壽來自它的常用語手冊可擴充又向後相容，但同樣的可擴充性，正是為什麼一致性測試和謹慎的 dictionary 管理如此重要。協定本身很簡單；建立在它之上的意義生態系，才是真正複雜的地方。

## Key Takeaway

RADIUS attributes only mean something because both ends agree on a dictionary, so mismatched or unversioned dictionaries cause silent, hard-to-diagnose policy failures.

## Related Concepts
- Vendor-Specific Attribute
- Type-Length-Value encoding

## Diagram
```mermaid
flowchart TD
    A[RADIUS Attribute Type Length Value] --> B[Dictionary Maps Type To Name And Data Type]
    B --> C[Standard Attributes Types 1 to 39]
    B --> D[Vendor Specific Attribute Inside Type 26]
    D --> E[Vendor ID And Sub Type]
    E --> F[Matches NAS Dictionary]
    E --> G[Unknown Or Mismatched Dictionary]
    F --> H[Policy Applied Correctly]
    G --> I[Attribute Ignored Or Misparsed]
```
