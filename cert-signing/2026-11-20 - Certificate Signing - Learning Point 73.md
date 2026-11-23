---
title: "2026-11-20 - Certificate Signing - Learning Point 73"
tags:
  - learning
  - cert-signing
created: 2026-11-20
---

# Revocation Is the Crack in the Signature: Why a Perfect Signature Can Still Be Untrustworthy

## English

Here is an uncomfortable truth that surprises many students: a certificate signature, once made, cannot be un-made. The CA's signature over the TBS is a mathematical fact, like a fingerprint on glass. If the CA later decides the certificate should no longer be trusted — the private key was stolen, the domain changed hands, the certificate was mis-issued — the CA cannot reach into every browser and erase the signature. The signature keeps verifying forever, as long as the certificate is within its validity window and the chain builds.

So how does the ecosystem handle this? It adds a second, weaker layer called revocation. The CA publishes either a Certificate Revocation List (CRL, a signed list of serial numbers that are no longer trusted) or an OCSP responder (an online service that answers 'is this serial still good?'). Clients are supposed to check one of these before trusting the certificate. The word 'supposed' is doing a lot of work here, because in practice many clients skip the check, cache stale answers, or fail open when the responder is unreachable — a behaviour known as soft-fail.

The structural problem is that revocation is a 'pull' mechanism bolted onto a 'push' mechanism. The signature is self-contained: it travels with the certificate and can be verified offline, forever. Revocation requires an extra round-trip (or a periodically refreshed list), which means it can be stale, unavailable, or simply ignored. An attacker who steals a private key and the certificate together can present a perfectly valid signature; the only thing standing between them and your browser is whether the browser bothers to ask 'is this still valid?' — and whether the answer arrives in time.

This is why OCSP stapling exists: the server itself fetches a fresh, signed 'still good' response from the CA and staples it to the TLS handshake, so the client does not need to call out to a third party. It is also why 'OCSP Must-Staple' was proposed as a certificate extension, forcing clients to reject certificates without a stapled response. The idea is to convert revocation from an optional check into a hard requirement, closing the soft-fail gap.

For a learner, the lesson is that 'signed' and 'trustworthy right now' are different properties. The signature proves the CA once vouched for the binding of name to key. Revocation is a best-effort attempt to retract that vouching, and it is only as good as the client's willingness to check. If you are building systems, treat revocation as a hygiene requirement, not a guarantee, and prefer short-lived certificates where possible so that 'wait for expiry' becomes a practical substitute for revocation.

## 中文

這裡有一個令不少學生意外的不舒服事實：憑證簽名一旦產生，就無法「取消」。CA 對 TBS 的簽名是一個數學事實，像玻璃上的指紋。如果 CA 之後決定這張憑證不應再被信任——私鑰被盜、網域易手、憑證被誤發——CA 無法伸手進每一部瀏覽器把簽名擦掉。只要憑證仍在有效期內、鏈仍能建立，簽名就會永遠驗證通過。

那整個生態如何處理？它加上一層較弱、稱為「吊銷」的機制。CA 會發佈憑證吊銷清單（CRL，一份已簽名、列出不再受信任序號的清單），或提供 OCSP 回應器（一個線上服務，回答「這個序號還有效嗎？」）。客戶端理應在信任憑證前檢查其中之一。「理應」這兩個字任重道遠，因為實務上許多客戶端會跳過檢查、快取過時答案，或在回應器無法連線時選擇「失敗即放行」——這種行為稱為 soft-fail（軟性失敗）。

結構性問題在於：吊銷是把一個「拉取」機制硬接到一個「推送」機制上。簽名是自足的：它隨憑證一起傳播，可以離線驗證，永遠有效。吊銷則需要額外一次往返（或一份定期更新的清單），意味著它可能過時、可能不可用，或乾脆被忽略。一個同時偷到私鑰與憑證的攻擊者，可以端出一個完全有效的簽名；擋在他與你的瀏覽器之間的，只剩瀏覽器是否願意問一句「這還有效嗎？」——以及答案是否及時送達。

這就是 OCSP stapling 存在的原因：伺服器自己向 CA 取得一份新鮮、已簽名的「仍然有效」回應，釘在 TLS 握手中一起送出，客戶端就不必再呼叫第三方。這也是「OCSP Must-Staple」被提出作為憑證擴展的原因——強制客戶端拒絕沒有附上釘選回應的憑證。其理念是把吊銷從「可選檢查」變成「硬性要求」，堵住 soft-fail 的缺口。

對學習者而言，教訓是：「已簽名」與「此刻可信」是兩種不同性質。簽名證明 CA 曾經為「名稱對密鑰」的綁定背書；吊銷則是撤回這份背書的盡力而為之舉，其效力取決於客戶端是否願意檢查。如果你在建立系統，請把吊銷視為衛生要求而非保證，並盡量採用短有效期憑證，讓「等它過期」成為吊銷的實用替代方案。

## Key Takeaway

A signature cannot be un-signed, so revocation is a best-effort extra layer that only works if clients actually check it.

## Related Concepts
- OCSP stapling
- Short-lived certificates

## Diagram
```mermaid
flowchart TD
    A[CA signs TBS] --> B[Signature verifies forever]
    B --> C[But trust may need revoking]
    C --> D[CRL published list]
    C --> E[OCSP online check]
    D --> F[Client checks revocation]
    E --> F
    F --> G[Client may skip or soft fail]
    G --> H[Stolen key still trusted]
```
