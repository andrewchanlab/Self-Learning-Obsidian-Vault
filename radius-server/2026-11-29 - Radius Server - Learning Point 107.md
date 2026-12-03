---
title: "2026-11-29 - Radius Server - Learning Point 107"
tags:
  - learning
  - radius-server
created: 2026-11-29
---

# The Request Authenticator: How RADIUS Binds a Reply to a Question

## English

Every RADIUS packet carries a 16-byte field called the Request Authenticator, and it is tempting to treat it as filler. It is not. In an Access-Request, the client generates this value as a fresh random number — not a counter, not a timestamp, just 16 unpredictable bytes. That randomness is the whole point: it makes every request unique even when the same user logs in twice in the same second, and it gives the server something it could not have guessed. The server then uses those bytes as an ingredient when it computes the Response Authenticator, so the reply is cryptographically tied to the exact question that was asked.

The Response Authenticator is computed as an MD5 hash over a specific concatenation: the response Code, the Identifier, the Length, the Request Authenticator from the matching request, the response attributes, and finally the shared secret. This is why a reply cannot be replayed against a different request — the Request Authenticator inside the hash would no longer match. It is also why an attacker who can observe traffic but does not know the shared secret cannot forge an Access-Accept: they would have to produce a hash they cannot compute. The shared secret is never transmitted; it only ever enters the hash as an input.

There is a subtlety worth understanding: the Request Authenticator is also used to hide the User-Password attribute. The password is padded to a multiple of 16 bytes and XORed with a chain of MD5 hashes seeded by the shared secret and the Request Authenticator. That means the same password sent twice produces completely different ciphertext on the wire, because the random Request Authenticator differs each time. Without that per-request randomness, an eavesdropper could spot repeated passwords by pattern alone.

This design has a known weakness that explains why Message-Authenticator exists. MD5 is no longer considered collision-resistant, and the original scheme does not authenticate the request itself — only the response. A blind attacker who can guess or force certain conditions might try to inject a forged response. The Message-Authenticator attribute (an HMAC-MD5 over the whole packet using the shared secret) closes that gap by making the request itself verifiable. Modern deployments should require it, especially on any path where an attacker might be able to send packets.

The practical lesson for an operator: never reuse or predict Request Authenticators, never share a secret across unrelated NAS devices, and treat the authenticator fields as security-critical rather than bookkeeping. When you debug with a packet capture, the Request Authenticator is how you match a reply to its request — the Identifier alone is not enough because identifiers get reused. The authenticator is the thread that ties the conversation together.

## 中文

每個 RADIUS 封包都帶著一個 16 位元組的欄位，叫做 Request Authenticator（請求驗證碼），很容易被當成填充物。它不是。在 Access-Request 裡，客戶端把這個值產生為一個全新的隨機數——不是計數器，不是時間戳，就是 16 個不可預測的位元組。這份隨機性正是重點：即使同一個使用者在同一秒登入兩次，每個請求仍然獨一無二，也讓伺服器拿到一些它不可能猜到的東西。伺服器接著把這些位元組當成原料，去計算 Response Authenticator（回應驗證碼），於是回應在密碼學上被綁死在當初問的那個問題上。

Response Authenticator 是對一串特定內容做 MD5 雜湊算出來的：回應的 Code、Identifier、Length、對應請求裡的 Request Authenticator、回應的屬性，最後再加上共享密鑰。這就是為什麼回應不能拿去對另一個請求重放——雜湊裡的 Request Authenticator 已經對不上了。這也是為什麼一個能觀察流量但不知道共享密鑰的攻擊者無法偽造 Access-Accept：他得算出一個他算不出來的雜湊。共享密鑰從不傳輸，它只以雜湊輸入的身分出現。

有個值得理解的細節：Request Authenticator 也用來隱藏 User-Password 屬性。密碼先補齊到 16 的倍數，再與一串以共享密鑰和 Request Authenticator 為種子的 MD5 雜湊鏈做 XOR。意思是同一個密碼送兩次，在線路上會產生完全不同的密文，因為每次的隨機 Request Authenticator 都不一樣。少了這份逐次隨機性，竊聽者光靠模式就能認出重複的密碼。

這個設計有個已知弱點，也解釋了 Message-Authenticator 為何存在。MD5 已不再被視為抗碰撞，而原始機制並不認證請求本身——只認證回應。一個能盲打的攻擊者若猜到或湊出某些條件，可能試圖注入偽造的回應。Message-Authenticator 屬性（用共享密鑰對整個封包做 HMAC-MD5）補上了這個缺口，讓請求本身可被驗證。現代部署應該要求它，尤其是在攻擊者可能送得到封包的任何路徑上。

給維運者的實務教訓：絕不要重複使用或預測 Request Authenticator，絕不要讓不相關的 NAS 裝置共用密鑰，並把驗證碼欄位當成安全關鍵而非記帳欄位。當你用封包擷取除錯時，Request Authenticator 是你把回應對回請求的方法——光靠 Identifier 不夠，因為識別碼會被重複使用。驗證碼才是把整段對話串起來的那條線。

## Key Takeaway

The Request Authenticator's per-request randomness is what makes RADIUS replies unforgeable and passwords unlinkable on the wire.

## Related Concepts
- Message-Authenticator
- Shared Secret

## Diagram
```mermaid
flowchart TD
    A[Client generates random Request Authenticator] --> B[Client sends Access Request with unique bytes]
    B --> C[Server receives request and reads Authenticator]
    C --> D[Server computes Response Authenticator with MD5]
    D --> E[Hash covers Code Identifier Length Request Authenticator Attributes Secret]
    E --> F[Server sends Access Accept bound to request]
    F --> G[Client verifies reply matches its random bytes]
    C --> H[Server uses Authenticator to hide User Password]
    H --> E
```
