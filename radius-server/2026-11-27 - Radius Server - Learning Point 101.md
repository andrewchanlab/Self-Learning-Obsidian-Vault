---
title: "2026-11-27 - Radius Server - Learning Point 101"
tags:
  - learning
  - radius-server
created: 2026-11-27
---

# RADIUS and the Rise of Passkeys: Why the Protocol Can't Hold a WebAuthn Assertion

## English

Passkeys, built on WebAuthn and FIDO2, are the modern answer to phishing: instead of a shared password, the authenticator holds a private key and signs a challenge that is bound to a specific origin. The verifier (the relying party) checks that signature against the registered public key. The critical detail is the word 'origin': WebAuthn assertions are cryptographically tied to an RP ID, which is a domain like `example.com`, and browsers refuse to let a credential be used outside that scope. That design is exactly what makes passkeys safe, and it is also exactly what makes them awkward for RADIUS, which has no concept of an origin. A NAS does not know what a browser is; it knows a MAC address and a physical port.

The first practical answer is bridging. Some deployments put a small EAP method in front of a FIDO2 authenticator, or they run a local web portal on the supplicant that performs a WebAuthn ceremony against an identity provider, then hands a short-lived token back to the supplicant, which presents it to the RADIUS server via EAP-TTLS or PEAP. The RADIUS server never sees the passkey signature; it sees a token it can validate against the IdP. This keeps RADIUS in its familiar role as an enforcement broker while the cryptography happens where the browser and authenticator can enforce origin binding.

A second pattern is certificate-bound credentials. Instead of a passkey, the device gets an X.509 certificate whose private key lives in a TPM or secure enclave, and EAP-TLS proves possession of that key. This is not WebAuthn, but it achieves a similar goal: no reusable secret leaves the device, and revocation is done through the CA. The trade-off is lifecycle: certificates expire, and a device that has been offline past its renewal window will simply fail to authenticate. That is why certificate-based EAP deployments need an enrolment and renewal path that works before the user is desperate.

A third consideration is that passkeys are meant for humans, and much of RADIUS traffic is not human at all. Printers, cameras, badge readers, and industrial controllers cannot run a browser or a platform authenticator. For those, the realistic options remain MAB, certificates, or a local supplicant, and passkeys do not replace them. A mixed estate therefore ends up with several authentication paths that all converge on the same RADIUS server, which must be able to tell them apart by NAS-Port-Type, EAP method, or a vendor-specific attribute.

Finally, beware the temptation to treat a passkey as just another password. If a deployment stores a passkey-derived secret on the server and replays it, the phishing resistance is lost, because a replayable secret is exactly what passkeys were designed to eliminate. The safe pattern is to keep the cryptographic ceremony at the endpoint and give RADIUS only a verifiable, short-lived assertion of the result. That preserves the separation between proof of identity and the network's decision about what to do with it.

## 中文

Passkey（通行金鑰）建基於 WebAuthn 與 FIDO2，是對付釣魚的現代答案：它不再使用共用密碼，而是由驗證器持有一把私鑰，對一個與特定 origin 繫結的挑戰值簽名，再由驗證方（relying party）用註冊時的公鑰核對簽名。關鍵在於「origin」這個詞：WebAuthn 的斷言在密碼學上繫結到 RP ID，也就是像 `example.com` 這樣的網域，瀏覽器不允許憑證在這個範圍以外使用。這個設計正是 passkey 安全的原因，也正正是它與 RADIUS 格格不入的原因——RADIUS 根本沒有 origin 的概念。NAS 不知道什麼是瀏覽器，它只知道 MAC 位址和一個實體埠。

第一種實務做法是橋接。有些部署在 FIDO2 驗證器前面放一個小型 EAP 方法，或者在 supplicant 上跑一個本機網頁入口，向身分提供者完成 WebAuthn 儀式，然後把一個短效權杖交回 supplicant，由它透過 EAP-TTLS 或 PEAP 呈交給 RADIUS 伺服器。RADIUS 伺服器從未見過 passkey 簽名，它只見到一個可以向 IdP 驗證的權杖。這樣 RADIUS 仍然扮演它熟悉的角色——執行代理，而密碼學操作則留在瀏覽器與驗證器能夠強制執行 origin 繫結的地方。

第二種模式是憑證繫結憑證（certificate-bound credentials）。裝置不再用 passkey，而是取得一張 X.509 憑證，私鑰存放在 TPM 或安全隔離區內，再由 EAP-TLS 證明持有該私鑰。這不是 WebAuthn，但達到類似目標：裝置不會送出任何可重複使用的秘密，撤銷則透過 CA 進行。代價是生命週期：憑證會過期，而一部離線太久、錯過續期視窗的裝置，就會直接認證失敗。這就是為什麼憑證式 EAP 部署必須有一條在使用者陷入困境之前就已完成的註冊與續期路徑。

第三點要考慮的是：passkey 是為人而設，但 RADIUS 流量有很大一部分根本不是人。印表機、攝影機、讀卡機、工業控制器都無法執行瀏覽器或平臺驗證器。對它們而言，現實的選項仍然是 MAB、憑證或本機 supplicant，passkey 並不能取代這些。因此混合環境最終會有多條認證路徑，全部匯聚到同一部 RADIUS 伺服器，而伺服器必須能透過 NAS-Port-Type、EAP 方法或廠商特定屬性把它們區分開來。

最後，要提防把 passkey 當成另一個密碼的誘惑。如果部署把 passkey 衍生的秘密存在伺服器上再重播，防釣魚能力就蕩然無存，因為可重播的秘密正是 passkey 要消滅的東西。安全的模式是：密碼學儀式留在端點，只把一個可驗證、短效的結果斷言交給 RADIUS。這樣才能保持「身分證明」與「網路如何處置它」之間的清楚分工。

## Key Takeaway

Passkeys protect users precisely because they are origin-bound, so RADIUS should receive a short-lived verifiable assertion rather than a replayable secret.

## Related Concepts
- WebAuthn origin binding
- EAP-TLS certificate credentials

## Diagram
```mermaid
flowchart TD
    A[Passkey Authenticator] --> B[Sign Challenge Bound To Origin]
    B --> C[IdP Verifies Assertion]
    C --> D[Issue Short Lived Token]
    D --> E[Supplicant Presents Token]
    E --> F[RADIUS Server Via EAP TTLS]
    F --> G[Enforcement Broker Grants Access]
    H[Device Certificate In TPM] --> F
```
