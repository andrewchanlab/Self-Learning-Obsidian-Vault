---
title: "2026-12-02 - Radius Server - Learning Point 114"
tags:
  - learning
  - radius-server
created: 2026-12-02
---

# Attribute Order and Encoding: Why the Same Reply Can Break Two Switches

## English

RADIUS attributes look simple: a type byte, a length byte, and a value. But the protocol never promised that attributes arrive in any particular order, and many network devices quietly depend on order anyway. A reply that puts Tunnel-Type before Tunnel-Medium-Type before Tunnel-Private-Group-Id may work on one vendor's switch and fail on another that parses tunnel attributes positionally. This is the fragility of positional parsing, and it is one of the most underappreciated sources of 'it works in the lab' bugs.

Encoding has similar traps. The RADIUS dictionary defines each attribute's type: string, integer, IPv4 address, and so on. But the wire format for an integer is a 4-byte big-endian number, and some vendors historically sent integers as strings, or expected signed where the standard says unsigned. A VLAN ID is a small integer, yet some equipment expects it in Tunnel-Private-Group-Id as a decimal string, others as a tagged value, and a few accept only the first VLAN tag and ignore additional ones. The reply is technically conformant but practically misinterpreted.

Length handling is another classic. Attribute values can be up to 253 bytes in a single attribute, but long values such as certificates or EAP-Message fragments must be split across multiple attributes of the same type and reassembled by the receiver. If the sender fragments at a different boundary than the receiver expects, or if the receiver does not concatenate fragments in order, authentication silently fails. EAP-Message fragmentation is especially sensitive because TLS handshake messages must be reassembled exactly.

Vendor-specific attributes (VSAs) add a second layer of ambiguity. A VSA carries a vendor ID and a vendor-defined sub-format, and the same numeric attribute can mean different things to different vendors. Some vendors also embed their own length fields inside the VSA value, so a mismatch between the outer and inner length produces a parse error that may be logged as a generic 'malformed packet' with no hint about which attribute caused it.

The engineering response is to treat the dictionary and the reply construction as a contract. Build replies with attributes in a stable, documented order, use the exact encoding the target device expects, and test against real hardware or a conformance harness rather than assuming standards compliance equals interoperability. When a reply works on one switch and not another, the difference is almost always in these invisible details, not in the decision itself.

## 中文

RADIUS 屬性看似簡單：一個 type 位元組、一個 length 位元組、一個 value。但協定從未承諾屬性以任何特定次序抵達，而許多網路裝置卻默默依賴次序。一個回覆把 Tunnel-Type 放在 Tunnel-Medium-Type 之前、再放 Tunnel-Private-Group-Id，可能在某廠商交換機上正常，在另一臺上卻失敗，因為後者以位置方式解析隧道屬性。這就是位置解析（positional parsing）的脆弱性，也是「實驗室裡行得通」這類臭蟲最被低估的來源之一。

編碼也有類似陷阱。RADIUS 字典定義每個屬性的型別：字串、整數、IPv4 位址等等。但整數的線路格式是 4 位元組大端序（big-endian），而部分廠商歷史上把整數當字串送，或期望有號數而標準說無號數。VLAN ID 是小整數，但有些裝置期望它以十進位字串放在 Tunnel-Private-Group-Id，有些期望帶標籤的值，少數只接受第一個 VLAN 標籤而忽略其餘。回覆技術上合規，實務上卻被誤解。

長度處理是另一個經典問題。單一屬性值最多 253 位元組，但憑證或 EAP-Message 分段這類長值，必須拆成多個同型別屬性，由接收方重組。若送方分段邊界與收方期望不同，或收方沒有依序串接分段，認證就會無聲失敗。EAP-Message 分段尤其敏感，因為 TLS 握手訊息必須被精確重組。

廠商特定屬性（VSA）再加一層歧義。VSA 帶有廠商 ID 與廠商自訂子格式，同一個數字屬性對不同廠商可有不同含義。有些廠商還在 VSA 值內嵌入自己的長度欄位，外層與內層長度不一致時就產生解析錯誤，而日誌可能只記成籠統的「malformed packet」，毫無線索指出是哪個屬性肇禍。

工程上的回應，是把字典與回覆建構視為一份契約。以穩定、有檔案記載的次序建構回覆，用目標裝置期望的精確編碼，並對真實硬體或符合性測試框架（conformance harness）測試，而不是假設「符合標準」等於「可互通」。當回覆在某臺交換機行得通、另一臺不行，差異幾乎總在這些看不見的細節，而不在決策本身。

## Key Takeaway

Standards compliance does not guarantee interoperability; attribute order, encoding, and fragmentation are where identical-looking replies succeed or fail on different hardware.

## Related Concepts
- RADIUS dictionary type coercion
- Vendor-specific attributes (VSAs)

## Diagram
```mermaid
flowchart TD
    A[Radius Reply Built] --> B[Attributes Encoded]
    B --> C[Attribute Order]
    B --> D[Value Encoding]
    B --> E[Length Handling]
    B --> F[Vendor Specific Attributes]
    C --> G[Switch Parses Positionally]
    D --> G
    E --> G
    F --> G
    G --> H[Works Or Fails Per Vendor]
```
