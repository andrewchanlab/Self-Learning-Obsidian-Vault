---
title: "2026-12-09 - Radius Server - Learning Point 136"
tags:
  - learning
  - radius-server
created: 2026-12-09
---

# User-Password: The Hidden Encryption That Depends Entirely on the Shared Secret

## English

One of the most misunderstood parts of RADIUS is how the User-Password attribute is protected. It is not sent in clear text, but it is also not protected by TLS. Instead the protocol uses a construction that folds the password together with the shared secret and the Request Authenticator using MD5, producing a stream of ciphertext that the server reverses by knowing all three ingredients. Understanding this construction explains both why RADIUS passwords are considered weak by modern standards and why the shared secret is so critical.

The algorithm is a chained XOR. First the shared secret and the Request Authenticator are concatenated and hashed with MD5 to produce a 16-byte block. The first 16 bytes of the padded password are XORed with that block to yield the first ciphertext block. For the next block, the previous ciphertext block replaces the Request Authenticator, and the process repeats. The result is a ciphertext whose length is a multiple of 16 bytes, and the server reverses it by performing the same MD5 computations in the same order.

Because the Request Authenticator is a fresh 16-byte random value for every Access-Request, the same password produces different ciphertext each time. That defeats naive replay and makes the on-wire value useless without the shared secret. But the construction is essentially a stream cipher built from MD5, and MD5 is no longer considered collision-resistant. More importantly, anyone who knows the shared secret — every NAS, every proxy in the path, every backup of a configuration file — can decrypt the password. The shared secret is not just an integrity key; it is the confidentiality key for user credentials.

This is why the community has pushed so hard toward EAP methods that wrap the credential exchange in TLS (PEAP, EAP-TTLS) and toward RadSec for transport encryption. It is also why a compromised shared secret is catastrophic: an attacker who captures traffic and later learns the secret can recover every password that crossed the wire, because the ciphertext and the Request Authenticator are both in the capture. Rotating the secret does not retroactively protect old captures.

For a student, the lesson is that RADIUS confidentiality is a property of the shared secret, not of the protocol's design. The protocol was built for a trusted LAN where the NAS and server were owned by the same organisation. In a world of untrusted links, proxies, and cloud infrastructure, that assumption no longer holds, and the fix is to layer TLS underneath rather than to invent a new password attribute.

## 中文

RADIUS 最常被誤解的部分之一，就是 User-Password 屬性如何受到保護。它並非以明文傳送，但也不是靠 TLS 保護。協議改用一種構造，把密碼、共享金鑰與 Request Authenticator 透過 MD5 揉合在一起，產生一串密文，而伺服器只要知道這三樣材料就能還原。理解這個構造，就能同時解釋為何以現代標準而言 RADIUS 密碼被視為薄弱，以及為何共享金鑰如此關鍵。

演演算法是鏈式的 XOR。首先把共享金鑰與 Request Authenticator 串接起來，用 MD5 雜湊，產生一個 16 位元組的區塊。把填充後密碼的前 16 位元組與該區塊做 XOR，得出第一個密文區塊。處理下一區塊時，前一個密文區塊取代 Request Authenticator，過程重複。結果是一段長度為 16 位元組倍數的密文，而伺服器以相同順序執行同樣的 MD5 計算來還原。

由於每個 Access-Request 的 Request Authenticator 都是全新的 16 位元組隨機值，同一個密碼每次都會產生不同的密文。這擋住了天真的重放，也讓線上的值在沒有共享金鑰時毫無用處。但這個構造本質上是用 MD5 砌成的串流密碼，而 MD5 已不再被視為抗碰撞。更重要的是，任何知道共享金鑰的人——每一部 NAS、路徑上的每一個代理、每一份設定檔備份——都能解密該密碼。共享金鑰不只是完整性金鑰；它是使用者憑證的機密金鑰。

這就是為何社群如此積極推動把憑證交換包在 TLS 裡的 EAP 方法（PEAP、EAP-TTLS），以及用 RadSec 做傳輸加密。這也是為何共享金鑰一旦洩漏就是災難：攻擊者若先擷取流量、之後才得知金鑰，就能還原所有經過線上的密碼，因為密文與 Request Authenticator 都在擷取檔裡。輪換金鑰並不能回溯保護舊的擷取檔。

對學生而言，教訓是：RADIUS 的機密性取決於共享金鑰，而不是協議本身的設計。這套協議是為互信的區域網路而建，在那裡 NAS 與伺服器同屬一個組織。在充滿不受信任連結、代理與雲端基礎設施的世界裡，那個假設已不再成立，而解法是在底下疊一層 TLS，而不是發明一個新的密碼屬性。

## Key Takeaway

User-Password is only as confidential as the shared secret, because the MD5-based XOR construction is reversible by anyone who holds the secret and the captured Request Authenticator.

## Related Concepts
- Request Authenticator
- EAP-TTLS

## Diagram
```mermaid
flowchart TD
    A[Password padded] --> B[Shared secret plus Request Authenticator]
    B --> C[MD5 hash to 16 byte block]
    C --> D[XOR first block]
    D --> E[First ciphertext block]
    E --> F[Previous ciphertext becomes new Authenticator]
    F --> G[MD5 hash again]
    G --> H[XOR next block repeat]
```
