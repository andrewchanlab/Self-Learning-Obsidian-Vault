---
title: "2026-11-26 - HSM - Learning Point 96"
tags:
  - learning
  - hsm
created: 2026-11-26
---

# The HSM as a Signing Oracle for Stateless Tokens: JWT, PASETO, and the Cost of Trust

## English

A stateless token — a JSON Web Token (JWT) or a PASETO — is a self-contained blob (JWT: signed; PASETO: signed in *public* mode or encrypted+authenticated in *local* mode) that a server hands to a client and later accepts back without checking a database. The whole security model rests on one thing: only the issuer can produce a valid signature. That makes the signing key the crown jewel, and it makes the HSM the natural place to keep it. But putting the HSM in the token-issuance path changes the economics of your system in ways that are easy to miss.

Consider a typical JWT flow. A user logs in, the authentication service builds a claims set (subject, expiry, scopes), and signs it with an asymmetric key — commonly RS256 (RSA with SHA-256) or ES256 (ECDSA with P-256 and SHA-256). The client stores the token and presents it on every request. Verification happens at every service, using the public key, which is cheap and needs no HSM. Signing happens once per login. So far, the HSM is barely touched. The problem appears when you add refresh tokens, sliding sessions, or per-request token minting for service-to-service calls: suddenly the HSM is signing thousands of times per second, and its throughput becomes your login throughput.

The fix is to separate the two operations. Verification is a public-key operation and belongs in software, cached in memory, refreshed on key rotation. Signing is a private-key operation and belongs in the HSM, but you can reduce its frequency by issuing longer-lived tokens with shorter-lived derived credentials, or by batching. Some teams use an HMAC-signed token (HS256) instead, which is faster but symmetric — every verifier must hold the same secret, which means the HSM cannot be the sole holder. That trade-off is worth naming explicitly: asymmetric tokens let you keep the signing key in one vault and distribute only public keys; symmetric tokens are faster but spread the secret.

There is a second, subtler cost: key rotation. If your tokens live for an hour and your signing key rotates monthly, you need overlapping validity — old tokens must still verify after the new key is live. That means publishing a key set (a JWKS endpoint) that contains both old and new public keys, and keeping the old private key in the HSM until the last token signed with it has expired. The HSM's key lifecycle and the token's lifetime are now coupled, and getting the overlap wrong either breaks live sessions or leaves a retired key usable longer than intended.

A useful analogy: signing tokens is like stamping passports at a border. The stamp (the signature) is checked by every guard (verifier) using a public reference book (the public key), but only the immigration office (the HSM) holds the physical stamp. If the office can only stamp one passport per second, the queue at the border is set by the office, not by the guards. Design the system so the office stamps rarely and the guards check constantly.

## 中文

無狀態令牌——JSON Web Token（JWT）或 PASETO——是一個自成一體的資料塊（JWT：簽署；PASETO：public 模式簽署，local 模式則加密並認證），伺服器交給客戶端，之後再收回時無需查資料庫。整個安全模型繫於一件事：只有簽發者能產生有效簽名。這令簽署金鑰成為皇冠上的寶石，也令 HSM 成為儲存它的自然之所。但把 HSM 放進令牌簽發路徑，會以容易忽略的方式改變系統的經濟學。

設想一個典型的 JWT 流程。使用者登入，認證服務建立一組宣告（主體、到期時間、範圍），並用非對稱金鑰簽署——常見的是 RS256（RSA 配 SHA-256）或 ES256（ECDSA 配 P-256 與 SHA-256）。客戶端儲存令牌，並在每次請求時出示。驗證在每個服務發生，使用公鑰，成本低廉且無需 HSM。簽署每次登入只發生一次。到目前為止，HSM 幾乎未被觸及。問題出現在你加入重新整理令牌、滑動會話，或為服務對服務呼叫而逐請求鑄造令牌之時：忽然之間，HSM 每秒簽署數千次，它的吞吐量就成為你的登入吞吐量。

解法是把兩種操作分開。驗證是公鑰操作，屬於軟體，可快取於記憶體，並在金鑰輪換時重新整理。簽署是私鑰操作，屬於 HSM，但你可以透過簽發較長命的令牌配以較短命的派生憑證，或者透過批次處理，來降低其頻率。有些團隊改用 HMAC 簽署的令牌（HS256），速度更快但屬對稱——每個驗證者都必須持有同一秘密，這意味著 HSM 不能是唯一持有者。這個取捨值得明確說出：非對稱令牌讓你把簽署金鑰留在一個保險庫，只分發公鑰；對稱令牌更快，但把秘密散開。

還有第二個更微妙的代價：金鑰輪換。如果你的令牌存活一小時，而簽署金鑰每月輪換，你需要重疊的有效期——舊令牌在新金鑰上線後仍須能驗證。這意味著要發布一個金鑰集（JWKS 端點），同時包含新舊公鑰，並把舊私鑰留在 HSM 中，直到最後一個用它簽署的令牌過期為止。HSM 的金鑰生命週期與令牌的壽命現在耦合在一起，重疊期算錯，要麼弄斷活躍會話，要麼讓一個已退役的金鑰可用得比預期更久。

一個有用的類比：簽署令牌就像在邊境蓋護照章。印章（簽名）由每個守衛（驗證者）用一本公開參考書（公鑰）核對，但只有入境事務處（HSM）持有實體印章。如果辦事處每秒只能蓋一本護照，邊境的隊伍就由辦事處決定，而不是由守衛決定。設計系統時，要讓辦事處很少蓋章，而守衛不斷核對。

## Key Takeaway

Putting the HSM in the token-signing path makes its throughput your login throughput, so separate cheap public-key verification from expensive private-key signing and design for key-rotation overlap.

## Related Concepts
- JWT signing
- Key rotation overlap

## Diagram
```mermaid
flowchart TD
    A[User Login] --> B[Auth Service Builds Claims]
    B --> C[HSM Signs Token]
    C --> D[Client Stores Token]
    D --> E[Client Sends Token]
    E --> F[Service Verifies With Public Key]
    F --> G[Access Granted]
    B --> H[Refresh or Batch to Limit Signing]
    H --> C
```
