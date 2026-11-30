---
title: "2026-12-01 - Radius Server - Learning Point 99"
tags:
  - learning
  - radius-server
created: 2026-12-01
---

# Attribute Injection: When the Client Controls the Question

## English

In RADIUS, the NAS is the one that writes the Access-Request, and the server's policy engine reads whatever the NAS put in it. That is a trust relationship, and like any trust relationship it can be abused. If a NAS is compromised, misconfigured, or simply running firmware that lets a local user influence what gets sent, the attacker is not limited to guessing passwords — they can craft the entire question. This is attribute injection, and it is one of the least discussed risks in AAA design because the protocol itself offers no structural defence against it.

A simple example makes the danger concrete. Suppose a policy in the server says: if Calling-Station-Id matches a known printer MAC prefix, skip the password check and return an Access-Accept with a printer VLAN. That policy exists because printers cannot run a supplicant. Now imagine an attacker who can send an Access-Request with a forged Calling-Station-Id. They do not need credentials at all; they just need the server to believe they are a printer. The server did exactly what it was told — the flaw was in assuming the client would tell the truth about itself.

The same applies to User-Name. A policy that says 'if User-Name ends in @admins, grant full access' is only as strong as the guarantee that nobody can send a User-Name ending in @admins without proving it. Normally the EAP exchange provides that proof, because the identity is bound into the cryptographic conversation. But policies that fire before or outside the EAP exchange — realm-based routing, MAC-based fallback, tunnel attributes chosen from the outer identity — are all operating on unverified client-supplied data.

Defences exist but they are architectural rather than protocol-level. First, treat every attribute from the NAS as untrusted input: validate formats, reject values that do not match expected patterns for that NAS, and never let a single attribute be the sole basis for skipping authentication. Second, bind policy to the NAS identity, not just to the attributes it sends — the shared secret authenticates the packet's origin, so a policy that only makes sense for a specific switch should only be reachable from that switch's IP and secret. Third, order policy so that anything security-relevant happens after the identity has been cryptographically proven, not before.

A useful mental model is to think of the NAS as a witness in a courtroom. The witness's testimony is valuable, but you cross-examine it, you check it against other evidence, and you never let the witness be the sole judge. RADIUS gives you the shared secret to confirm which witness is speaking, but the content of the testimony is still the client's to control. Design policies accordingly: the server should decide, and it should decide using facts it can verify, not facts it was handed.

## 中文

在 RADIUS 裡，寫 Access-Request 的是 NAS，而伺服器的政策引擎會照單全收 NAS 放進去的內容。這是一層信任關係，而任何信任關係都可能被濫用。如果一臺 NAS 被入侵、設定錯誤，或只是跑著一套讓本地使用者能影響送出內容的韌體，攻擊者就不只是能猜密碼——他們可以偽造整個「問題」。這就是屬性注入（attribute injection），也是 AAA 設計中最少被討論的風險之一，因為協定本身對此沒有任何結構性防禦。

一個簡單例子就能說明危險。假設伺服器裡有一條政策：若 Calling-Station-Id 符合已知印表機的 MAC 字首，就跳過密碼檢查並回傳帶有印表機 VLAN 的 Access-Accept。這條政策存在是因為印表機跑不了 supplicant。現在設想一個能送出偽造 Calling-Station-Id 的 Access-Request 的攻擊者。他根本不需要憑證；他只需要讓伺服器相信他是一臺印表機。伺服器完全照著指示做了——缺陷在於假設使用者端會誠實描述自己。

同樣的道理適用於 User-Name。一條寫著「若 User-Name 以 @admins 結尾，就給予完整許可權」的政策，其強度只等於「沒有人能在未經證明的情況下送出以 @admins 結尾的 User-Name」這個保證。正常情況下，EAP 交換會提供這個證明，因為身分被綁進了密碼學對話之中。但在 EAP 交換之前或之外觸發的政策——基於 realm 的路由、以 MAC 為基礎的備援、從外層身分挑選的 tunnel 屬性——全都建立在未經驗證的、由使用者端提供的資料上。

防禦確實存在，但屬於架構層次而非協定層次。第一，把來自 NAS 的每一個屬性都當成不可信輸入：驗證格式、拒絕不符合該 NAS 預期樣式的值，並且絕不讓單一屬性成為跳過認證的唯一依據。第二，把政策繫結到 NAS 的身分，而不只是它送出的屬性——shared secret 認證了封包的來源，所以一條只對某臺特定交換器有意義的政策，就應該只能從那臺交換器的 IP 與金鑰抵達。第三，安排政策順序，讓所有與安全相關的判斷發生在身分已被密碼學證明之後，而不是之前。

一個好用的心智模型是把 NAS 想成法庭上的證人。證人的證詞有價值，但你會交叉詰問、會拿其他證據比對，而且絕不會讓證人自己當法官。RADIUS 給你 shared secret 來確認是哪個證人在說話，但證詞的內容仍然由使用者端控制。政策就該照這個原則設計：決定權在伺服器，而且必須用伺服器能驗證的事實來決定，而不是用別人遞給它的事實。

## Key Takeaway

Every attribute in an Access-Request is client-supplied and therefore untrusted; security-relevant policy must run only after the identity has been cryptographically proven, never on the strength of a single client-asserted attribute.

## Related Concepts
- MAC Authentication Bypass
- Policy evaluation order

## Diagram
```mermaid
flowchart TD
    A[Compromised or Misconfigured NAS] --> B[Attacker Crafts Access Request]
    B --> C[Injects Forged Attributes]
    C --> D[Calling Station ID Spoofed as Printer]
    C --> E[User Name Spoofed as Admin]
    D --> F[Policy Skips Password Check]
    E --> G[Policy Grants Full Access]
    F --> H[Unauthorized Network Access]
    G --> H
```
