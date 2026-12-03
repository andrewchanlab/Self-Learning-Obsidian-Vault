---
title: "2026-12-02 - Radius Server - Learning Point 115"
tags:
  - learning
  - radius-server
created: 2026-12-02
---

# The Unauthenticated Request: What RADIUS Leaks Before Anyone Proves Anything

## English

It is easy to think of RADIUS as a secure protocol because it has a shared secret and, in EAP deployments, TLS. But the very first packet in a conversation, the Access-Request, is largely unauthenticated. The shared secret protects the request authenticator and the password field, but it does not encrypt the User-Name, the NAS-Identifier, the NAS-Port-Id, or the calling station ID. Anyone who can observe the path between a NAS and its RADIUS server, or between RADIUS proxies, can read who is trying to log in and from which port.

This matters more than it first appears. In a campus or enterprise Wi-Fi deployment, the outer User-Name is often an anonymous identity like 'anonymous@example.edu' precisely because the real identity is hidden inside the TLS tunnel of PEAP or EAP-TTLS. But the outer realm still leaks. An attacker watching the wire learns that a device is authenticating to a particular realm, which can reveal organisational structure, roaming agreements, or the existence of a specific tenant. Even without the inner identity, the pattern of logins over time is a rich signal.

The Message-Authenticator attribute was added to address a specific weakness: without it, an attacker who does not know the shared secret could still forge certain responses or manipulate the request in ways that enable offline dictionary attacks against the password field. When Message-Authenticator is present, the request and reply are bound together with an HMAC over the packet, making tampering detectable. But Message-Authenticator is optional in the base protocol, and some deployments still do not require it, leaving the door open.

Proxies amplify the problem. A request may traverse several RADIUS proxies, each of which sees the attributes in cleartext and each of which must be trusted. The Proxy-State attribute records the path, but it does not protect the contents. A compromised or curious proxy sees every User-Name that passes through it. This is why RadSec, which wraps the entire RADIUS conversation in TLS, changes the trust model so fundamentally: it removes the assumption that intermediate hops are trustworthy.

The practical takeaway is to treat RADIUS as a protocol that reveals metadata by design. Minimise the number of hops, encrypt the transport with RadSec where possible, require Message-Authenticator on all requests, and avoid putting sensitive information in attributes that are not protected. Understanding what leaks before authentication succeeds is the first step toward designing a deployment that does not depend on the network being private.

## 中文

人們很容易以為 RADIUS 是安全協定，因為它有共享金鑰，而在 EAP 部署中還有 TLS。但對話中的第一個封包，也就是 Access-Request，很大程度上是未經認證的。共享金鑰保護請求認證碼（Request Authenticator）與密碼欄位，卻不加密 User-Name、NAS-Identifier、NAS-Port-Id 或呼叫端站臺 ID（Calling-Station-Id）。任何能觀察 NAS 與其 RADIUS 伺服器之間、或 RADIUS 代理之間路徑的人，都能讀到誰在嘗試登入、從哪個埠進來。

這比乍看之下更重要。在校園或企業 Wi-Fi 部署中，外層 User-Name 往往是像 'anonymous@example.edu' 的匿名身分，正因為真正身分藏在 PEAP 或 EAP-TTLS 的 TLS 隧道內。但外層 realm 仍然洩漏。監聽線路的攻擊者得知某裝置正認證到某個 realm，這可揭示組織結構、漫遊協議，或某個租戶的存在。即使拿不到內層身分，長期登入模式本身就是豐富訊號。

Message-Authenticator 屬性的加入，是為了補救一個特定弱點：沒有它，不知道共享金鑰的攻擊者仍可偽造某些回應，或以某些方式操弄請求，從而對密碼欄位進行離線字典攻擊。有 Message-Authenticator 時，請求和回覆以整包封包的 HMAC 綁在一起，篡改可被偵測。但 Message-Authenticator 在基礎協定中是選用的，有些部署仍未強制要求，門就開著。

代理會放大問題。一個請求可能穿過多個 RADIUS 代理，每個都明文看到屬性，每個都必須被信任。Proxy-State 屬性記錄路徑，卻不保護內容。一個被入侵或好奇的代理，會看到經過它的每一個 User-Name。這正是 RadSec 把整個 RADIUS 對話包進 TLS 之所以從根本上改變信任模型的原因：它移除了「中間跳點可信」這個假設。

實務結論是把 RADIUS 視為一個設計上就會洩漏中繼資料（metadata）的協定。盡量減少跳點、盡可能用 RadSec 加密傳輸、對所有請求強制要求 Message-Authenticator，並避免把敏感資訊放進不受保護的屬性。理解認證成功之前洩漏了什麼，是設計一個不依賴網路私密性的部署的第一步。

## Key Takeaway

RADIUS leaks identity metadata before authentication completes, so transport encryption, hop minimisation, and Message-Authenticator are not optional hardening but core design choices.

## Related Concepts
- Message-Authenticator attribute
- RadSec transport encryption

## Diagram
```mermaid
flowchart TD
    A[Client Device] --> B[Network Access Server]
    B --> C[Access Request]
    C --> D[Plaintext Attributes]
    C --> E[Protected Fields]
    D --> F[User Name Realm Port]
    E --> G[Authenticator Password]
    C --> H[Radius Proxies]
    H --> I[Radius Server]
    G --> I
    F --> I
```
