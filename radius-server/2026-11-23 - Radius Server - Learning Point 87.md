---
title: "2026-11-23 - Radius Server - Learning Point 87"
tags:
  - learning
  - radius-server
created: 2026-11-23
---

# The Certificate Dance: What the Supplicant and Server Prove to Each Other

## English

In EAP methods that live inside TLS — PEAP, EAP-TTLS, and EAP-TLS — nearly everything the user experiences depends on a certificate exchange that happens before any password is mentioned. Understanding that exchange explains why Wi-Fi 'just works' on one network and mysteriously fails on another that looks identical. The dance has three moves: the server proves who it is, the client optionally proves who it is, and both derive session keys from the finished handshake.

The first move is server authentication. The RADIUS server presents an X.509 certificate; the supplicant validates the chain to a trusted root, checks the name against what it expected, and checks the validity dates. This is where most silent failures originate. If the certificate's Subject Alternative Name does not cover the SSID's configured realm (for example, a supplicant configured to expect 'wifi.example.org' but the certificate only lists 'radius01.internal'), a strict supplicant refuses. If the certificate expired, the same. If the supplicant's trust store lacks the issuing CA, the same. Many clients hide this behind a generic 'authentication failed', which is why a debug log from the supplicant side is often more useful than the RADIUS log.

The second move is client authentication, and its form depends on the method. With EAP-TLS, the client presents its own certificate, so both sides prove identity with certificates and no password is ever sent. With PEAP or EAP-TTLS, the client is anonymous at the outer layer and sends credentials inside the TLS tunnel — typically a username and password, or a token code. This is why the outer identity ('anonymous@example.org') is visible to passive observers but the inner identity is not. The inner credential is protected by the tunnel, but the tunnel itself is only as trustworthy as the server certificate validation in move one.

The third move is key derivation. Once the TLS handshake completes, both sides derive keying material from it. That material becomes the basis for the pairwise master key and, ultimately, the per-session encryption keys used on the wireless link. This is the part people forget: the RADIUS exchange does not just say 'yes'; it also seeds the encryption of everything that follows. If the supplicant skipped certificate validation, an attacker could complete the handshake with their own certificate, derive keys with the client, and then relay or inspect traffic — which is why 'just click accept' is a security failure, not a convenience.

Operationally, this means certificate lifecycle is a first-class concern. The server certificate must be renewed before expiry, with the new certificate deployed to all RADIUS nodes and the old one kept valid during rollout. The client trust store must contain the issuing CA, and if you use an internal CA, that CA must be pushed to every managed device. Client certificates, if used, need their own renewal and revocation story. The whole system is a chain of trust assertions, and a single broken link — expired cert, wrong name, missing CA — turns into a fleet-wide login outage that looks like a password problem but is not.

## 中文

喺 PEAP、EAP-TTLS 同 EAP-TLS 呢啲活喺 TLS 裡面嘅 EAP 方法入面，使用者體驗到嘅幾乎所有嘢，都取決於一個喺提及任何密碼之前就已經發生嘅憑證交換。明白呢個交換，就解釋得到點解同一個 Wi-Fi 喺一個網路『一駁就通』，喺另一個睇落一樣嘅網路就神秘咁失敗。呢隻舞有三步：伺服器證明自己係邊個、客戶端（可選地）證明自己係邊個，然後雙方由完成咗嘅握手推匯出會話金鑰。

第一步係伺服器認證。RADIUS 伺服器出示一張 X.509 憑證；supplicant 驗證條鏈去唔去到一個受信任嘅根、檢查個名係咪符合佢預期、再檢查有效日期。大部分無聲失敗就係喺呢度發生。如果憑證嘅 Subject Alternative Name 冇覆蓋 SSID 所設定嘅領域（例如 supplicant 設定咗預期『wifi.example.org』，但憑證只列咗『radius01.internal』），嚴格嘅 supplicant 就會拒絕。憑證過期，一樣。supplicant 嘅信任儲存庫冇簽發嘅 CA，都一樣。好多客戶端會將呢啲隱藏喺一句籠統嘅『認證失敗』後面，所以 supplicant 側嘅 debug log 往往比 RADIUS log 更有用。

第二步係客戶端認證，形式取決於方法。用 EAP-TLS，客戶端出示自己嘅憑證，所以雙方都用憑證證明身分，永遠唔會傳密碼。用 PEAP 或 EAP-TTLS，客戶端喺外層係匿名嘅，憑證喺 TLS 隧道裡面傳——通常係使用者名稱加密碼，或者一個權杖碼。呢個就係點解外層身分（『anonymous@example.org』）會被被動觀察者睇到，但內層身分唔會。內層憑證受隧道保護，但隧道本身嘅可信度，只係等於第一步嘅伺服器憑證驗證。

第三步係金鑰推導。TLS 握手一完成，雙方就由佢推匯出金鑰材料。嗰啲材料就成為成對主金鑰（pairwise master key）嘅基礎，最終變成無線鏈路上用嘅逐會話加密金鑰。呢個就係人哋成日忘記嘅部分：RADIUS 交換唔止係講一句『得』；佢仲為之後所有嘢嘅加密播種。如果 supplicant 跳過咗憑證驗證，攻擊者就可以用自己嘅憑證完成握手、同客戶端推導金鑰，然後中繼或者窺探流量——所以『撳接受就算』係保安失效，唔係方便。

操作上，呢個代表憑證生命週期係頭等大事。伺服器憑證要喺過期前續期，新憑證要部署到所有 RADIUS 節點，舊憑證喺 rollout 期間要保持有效。客戶端信任儲存庫要包含簽發嘅 CA，如果你用內部 CA，嗰個 CA 要推送到每一部受管理裝置。如果用客戶端憑證，佢哋自己都要有續期同撤銷嘅方案。成個系統就係一連串信任斷言，任何一環斷咗——憑證過期、名唔啱、冇 CA——就會變成全體登入中斷，睇落似密碼問題，但其實唔係。

## Key Takeaway

In TLS-based EAP, the server certificate is validated before any credential is sent, and the same handshake seeds the session encryption, so certificate lifecycle is a security-critical operational concern.

## Related Concepts
- X.509 certificate validation in supplicants
- EAP-TLS versus PEAP and EAP-TTLS

## Diagram
```mermaid
flowchart TD
    A[Supplicant connects] --> B[Server sends certificate]
    B --> C[Validate chain and name and dates]
    C -->|fail| D[Authentication fails silently]
    C -->|pass| E[Client authentication inside tunnel]
    E --> F[Client sends certificate or credentials]
    F --> G[Derive session keys]
    G --> H[Access granted]
```
