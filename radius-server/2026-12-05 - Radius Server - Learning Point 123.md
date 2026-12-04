---
title: "2026-12-05 - Radius Server - Learning Point 123"
tags:
  - learning
  - radius-server
created: 2026-12-05
---

# The RADIUS Server as a Translator of Credentials: PAP, CHAP, MS-CHAPv2, and What Each One Actually Protects

## English

Every RADIUS deployment eventually has to answer a deceptively simple question: how does the password travel from the user to the server? The answer depends on which authentication method the NAS and the server agree on, and the differences between them are not cosmetic.

With PAP (Password Authentication Protocol), the user's password is sent in the clear inside the User-Password attribute — but not literally in the clear. RFC 2865 specifies that the password is padded to a multiple of 16 bytes and XORed with a stream derived from an MD5 hash of the shared secret and the Request Authenticator. This is called hiding, not encryption, and the distinction matters: anyone who knows the shared secret and can capture the request can recover the password. PAP is acceptable only when the hop between NAS and server is trusted, or when the whole conversation is wrapped in RadSec.

CHAP (Challenge Handshake Authentication Protocol) avoids sending the password at all. The server sends an Access-Challenge containing a random challenge; the NAS forwards it to the client; the client hashes the challenge with its password using MD5 and returns the digest. The server, which also knows the password, computes the same digest and compares. The password never crosses the wire, but the server must store it in a form it can hash — meaning plaintext or reversibly encrypted — which is often worse than the problem it solves.

MS-CHAPv2 is the Microsoft variant that became the default inside PEAP and EAP-TTLS. It is a mutual challenge-response: both sides prove knowledge of the password, and the exchange produces keys used to derive the encryption keys for the tunnel. Its cryptographic weaknesses are well documented — the DES-based key derivation and the way the challenge is constructed allow offline dictionary attacks against captured exchanges — which is why modern guidance pairs it with strong passwords or replaces it with EAP-TLS or certificate-bound methods.

The important operational point is that the choice of inner method is not made by the RADIUS server alone. The supplicant, the NAS, and the server all have to agree, and the server's configuration must match what the supplicant will actually offer. A common failure mode is a server configured to accept only MS-CHAPv2 while a client offers only EAP-TLS, producing an Access-Reject that looks like a credential problem but is really a negotiation mismatch. Reading the EAP conversation in the debug log, method by method, is the only reliable way to diagnose it.

## 中文

每個 RADIUS 部署最終都要回答一個看似簡單嘅問題：密碼係點樣由使用者傳到伺服器？答案取決於 NAS 同伺服器協商用邊種認證方法，而佢哋之間嘅差異絕對唔係裝飾性嘅。

用 PAP（Password Authentication Protocol）嘅話，使用者密碼會以明文放喺 User-Password 屬性裡面 —— 但唔係字面上嘅明文。RFC 2865 規定密碼要填充到 16 位元組嘅倍數，然後同一個由共享密鑰同 Request Authenticator 經 MD5 衍生出嚟嘅串流做 XOR。呢個叫「隱藏」，唔係加密，而箇中差別好重要：任何知道共享密鑰又截取到請求嘅人，都可以還原密碼。PAP 只喺 NAS 同伺服器之間嘅跳點可信，或者整段對話被 RadSec 包住嘅時候，才可以接受。

CHAP（Challenge Handshake Authentication Protocol）就完全唔傳密碼。伺服器送一個 Access-Challenge，內含隨機挑戰值；NAS 轉發俾客戶端；客戶端用自己嘅密碼同挑戰值做 MD5 雜湊，回傳摘要。伺服器一樣知道密碼，計出同一個摘要再比較。密碼從未經過網絡，但伺服器必須以一種佢可以再雜湊嘅形式儲存密碼 —— 即係明文或者可逆加密 —— 呢個往往比佢想解決嘅問題更差。

MS-CHAPv2 係微軟嘅變體，後來成為 PEAP 同 EAP-TTLS 裡面嘅預設。佢係互相挑戰回應：雙方都證明自己知道密碼，而呢次交換會產生用嚟衍生隧道加密金鑰嘅材料。佢嘅密碼學弱點已經有大量文獻記載 —— 基於 DES 嘅金鑰衍生，以及挑戰值嘅構造方式，令截取到嘅交換可以被離線字典攻擊 —— 所以現代指引會要求配搭強密碼，或者索性改用 EAP-TLS 或憑證綁定嘅方法。

運維上最重要嘅一點係：內層方法嘅選擇唔係由 RADIUS 伺服器單方面決定。Supplicant、NAS 同伺服器三方都要一致，而伺服器嘅設定必須配合 supplicant 實際會提出嘅方法。常見嘅失敗模式係：伺服器只接受 MS-CHAPv2，但客戶端只提供 EAP-TLS，結果出咗個 Access-Reject，睇落似係憑證問題，實際上係協商唔匹配。喺 debug log 裡面逐個方法去讀 EAP 對話，係唯一可靠嘅診斷方法。

## Key Takeaway

PAP hides the password with the shared secret, CHAP avoids sending it but forces the server to store it recoverably, and MS-CHAPv2 adds mutual proof at the cost of known weaknesses — so the inner method is a security decision, not a checkbox.

## Related Concepts
- User-Password attribute hiding
- EAP inner authentication methods

## Diagram
```mermaid
flowchart TD
    A[User Password] --> B[PAP Hiding]
    A --> C[CHAP Challenge Response]
    A --> D[MS CHAPv2 Mutual Exchange]
    B --> E[Shared Secret and Authenticator]
    E --> F[Password Recoverable]
    C --> G[Password Stored Reversible]
    D --> H[Tunnel Keys Derived]
```
