---
title: "2026-11-21 - Radius Server - Learning Point 82"
tags:
  - learning
  - radius-server
created: 2026-11-21
---

# RADIUS and the Certificate Authority: Why PKI Is the Real Backbone of EAP

## English

Most discussions of RADIUS authentication focus on the user credential, but in any deployment using EAP methods like PEAP, EAP-TTLS, or EAP-TLS, the security of the whole exchange rests on public key infrastructure (PKI). The server presents a certificate, the supplicant validates it against a trusted root, and only then does it hand over an inner identity or password. If that certificate is wrong, expired, or signed by a CA the client does not trust, the supplicant will (or should) refuse to proceed, and the user sees a connection failure that looks like a password problem but is actually a trust problem.

The certificate chain has three parts that must all line up. First, the server certificate itself: its subject or subjectAltName must match the name the supplicant is configured to expect, or the supplicant must be configured to skip that check (which is common and dangerous). Second, the intermediate and root certificates: the client must have the root in its trust store. Third, the private key: it must be present, unencrypted or unlocked at startup, and matched to the certificate. A mismatch between certificate and key is a classic cause of a server that starts fine but fails every handshake.

Certificate lifecycle is where most outages originate. Certificates expire silently; nothing in the RADIUS logs screams about it until clients start failing. The fix is operational: monitor expiry dates, automate renewal, and stage the new certificate on the server before the old one expires so that both are valid during the overlap. Some clients cache the server certificate and will reject a new one until the cache is cleared, which means a renewal can look like an attack. Planning for that cache is part of the change, not an afterthought.

Client-side certificates matter just as much in EAP-TLS, where the supplicant must present its own certificate. That means every device needs a credential issued by a CA the server trusts, which is why device provisioning and certificate enrolment become part of the NAC rollout. Revocation adds another layer: the server should check revocation status, either via CRL or OCSP, or the whole point of certificate-based authentication is undermined by a stolen laptop that still holds a valid cert.

Finally, the trust model is asymmetric. The server must trust the client's CA to validate client certificates, and the client must trust the server's CA to validate the server. In a multi-tenant or guest scenario, those trust anchors may differ per realm. Getting this right is what separates a RADIUS deployment that merely works from one that actually authenticates the parties it claims to. The certificate is not a detail of EAP; it is the foundation the rest of the conversation stands on.

## 中文

多數關於 RADIUS 認證的討論都聚焦在使用者憑證，但在任何使用 PEAP、EAP-TTLS 或 EAP-TLS 這類 EAP 方法的部署裡，整個交換的安全性其實建立在公開金鑰基礎建設（PKI）上。伺服器出示憑證，supplicant 用受信任的根憑證驗證它，之後才會交出內層身分或密碼。如果那張憑證錯了、過期了，或由使用者端不信任的 CA 簽發，supplicant 會（也應該）拒絕繼續，使用者看到的連線失敗看起來像密碼問題，實際上是信任問題。

憑證鏈有三個部分必須全部對齊。第一，伺服器憑證本身：它的 subject 或 subjectAltName 必須符合 supplicant 設定中預期的名稱，否則 supplicant 必須被設定成跳過該檢查（這很常見也很危險）。第二，中繼與根憑證：使用者端的信任儲存區必須有根憑證。第三，私鑰：它必須存在、在啟動時未加密或已解鎖，且與憑證配對。憑證與金鑰不匹配，是伺服器能正常啟動但每次握手都失敗的經典原因。

憑證生命週期是多數中斷的源頭。憑證會默默過期；RADIUS 日誌不會大叫，直到使用者端開始失敗。解法是營運面的：監控到期日、自動化續期，並在舊憑證到期前把新憑證部署到伺服器，讓兩者在重疊期都有效。有些使用者端會快取伺服器憑證，在新憑證出現時拒絕它，直到快取被清除，這意味著一次續期可能看起來像攻擊。為那個快取做規劃是變更的一部分，不是事後補救。

在 EAP-TLS 裡，使用者端憑證同樣重要，supplicant 必須出示自己的憑證。這表示每臺裝置都需要一張由伺服器信任的 CA 簽發的憑證，這也是為什麼裝置佈建與憑證註冊會成為 NAC 上線的一部分。撤銷又加了一層：伺服器應透過 CRL 或 OCSP 檢查撤銷狀態，否則一臺被偷的筆電只要還握著有效憑證，憑證式認證的意義就被掏空了。

最後，信任模型是不對稱的。伺服器必須信任使用者端的 CA 才能驗證使用者端憑證，使用者端也必須信任伺服器的 CA 才能驗證伺服器。在多租戶或訪客情境裡，這些信任錨可能依 realm 而不同。把這件事做對，正是「只是能用的 RADIUS 部署」和「真的驗證了它聲稱的那幾方」之間的差別。憑證不是 EAP 的細節，它是整段對話所立足的地基。

## Key Takeaway

In EAP-based RADIUS, the certificate chain is the real authentication anchor; expiry, name mismatch, and trust-store gaps cause the outages that look like credential failures.

## Related Concepts
- EAP-TLS
- Certificate Revocation

## Diagram
```mermaid
flowchart TD
    A[Supplicant Starts EAP] --> B[Server Presents Certificate]
    B --> C[Client Validates Chain]
    C --> D{Trust Store Match}
    D -->|No| E[Connection Failure Trust]
    D -->|Yes| F[Server Proves Private Key]
    F --> G[Client Sends Inner Identity]
    G --> H[Access Granted]
```
