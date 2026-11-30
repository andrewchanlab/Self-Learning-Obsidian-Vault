---
title: "2026-11-26 - Certificate Signing - Learning Point 92"
tags:
  - learning
  - cert-signing
created: 2026-11-26
---

# The Signature Outlives the Signing: What Happens After the CA Lets Go

## English

Once the CA signs a certificate, the signature becomes a fixed artefact. The CA no longer controls it. It will be copied into servers, bundled into container images, cached by proxies, logged in CT, and re-parsed by clients for years. This has a consequence that surprises many people: the meaning of a signature can change over time even though the signature itself never changes. A signature that was perfectly acceptable when made can become unacceptable later, and vice versa, because acceptance depends on the verifier's current policy, not on the bytes.

Consider signature algorithms. A certificate signed with SHA-1 was fine in 2010 and is rejected by most modern clients today, not because the signature was tampered with but because SHA-1 collisions became practical and clients updated their policy. The same certificate, byte-for-byte identical, went from 'trusted' to 'rejected' without anyone touching it. The reverse also happens: a certificate signed with a then-exotic algorithm may become acceptable as clients catch up. The signature is frozen; the verdict is not.

Revocation is the same story from a different angle. The CA can publish a CRL or OCSP response saying 'this certificate is revoked', but the signature on the certificate itself is unchanged and still verifies. Whether a given client honours the revocation depends on whether it checks, how recently it checked, and whether it can reach the OCSP responder. A certificate whose signature verifies perfectly can be, in the verifier's eyes, untrustworthy — and there is nothing in the signature to warn you. This is why OCSP Must-Staple exists: it lets the certificate itself declare 'do not trust me unless the server also staples an OCSP response (freshness is still governed by the verifier's own cache policy)', moving the freshness requirement into the signed data.

Expiry works the same way. NotAfter is baked into the TBS and therefore into the signature, but the decision 'this is expired' is made by the verifier comparing NotAfter to its own clock. If the verifier's clock is wrong, or the certificate was issued with a validity window that no longer matches current policy (for example, the CA/B Forum Baseline Requirements now cap the validity of newly issued publicly trusted TLS server certificates at 200 days (for certificates issued between 2026-03-15 and 2027-03-15), falling to 100 days on 2027-03-15 and 47 days on 2029-03-15, while root programs such as Chrome's and Apple's still accept certificates up to 398 days, so certificates issued before each cut-off remain valid until their own expiry), the certificate can be rejected even though the signature is intact. The signature records what the CA asserted at signing time; the verifier decides whether that assertion is still acceptable now.

The practical implication is that certificate lifecycle management is not just about renewing before expiry. It is about anticipating how the meaning of a signature will change. If you pin a certificate, you are pinning both the signature and the policy regime under which you accepted it, and you must plan for the day when that regime shifts. If you run a private CA, your own trust decisions age the same way. The signature is a snapshot; trust is a moving target, and the gap between the two is where most certificate incidents actually live.

## 中文

CA 一簽咗憑證，簽名就變成一件固定嘅產物。CA 之後控制唔到佢。佢會被複製到伺服器、打包入容器映像、被代理快取、被記錄到 CT、被客戶端重新解析好多年。呢個帶嚟一個令好多人意外嘅後果：簽名嘅意義可以隨時間改變，即使簽名本身永遠唔變。一個簽署嗰陣完全可接受嘅簽名，之後可以變得不可接受，反之亦然，因為接受與否取決於驗證者當下嘅政策，唔係嗰啲位元組。

以簽名演算法為例。一張用 SHA-1 簽署嘅憑證喺 2010 年冇問題，今日大部分現代客戶端都拒絕，唔係因為簽名被篡改，而係因為 SHA-1 碰撞變得可行，客戶端更新咗政策。同一張憑證，逐個位元組一模一樣，喺冇人掂過嘅情況下由「信任」變成「拒絕」。反過來都會發生：一張用當時冷門演算法簽署嘅憑證，隨住客戶端追上來，可能會變得可接受。簽名係凍結嘅；裁決就唔係。

撤銷係同一個故事嘅另一個角度。CA 可以發佈 CRL 或 OCSP 回應話「呢張憑證已被撤銷」，但憑證本身嘅簽名冇變，依然驗證通過。某個客戶端會唔會理會撤銷，取決於佢有冇檢查、幾耐之前檢查、同埋佢能唔能夠連到 OCSP 回應者。一張簽名完美驗證通過嘅憑證，喺驗證者眼中可以係不可信——而簽名入面完全冇嘢警告你。呢個就係 OCSP Must-Staple 存在嘅原因：佢讓憑證本身聲明「除非伺服器同時出示新鮮嘅撤銷狀態，否則唔好信我」，將新鮮度要求搬入被簽署嘅資料入面。

到期都係咁運作。NotAfter 被寫入 TBS，因此亦被寫入簽名，但「呢張憑證已過期」呢個決定係由驗證者將 NotAfter 同自己嘅時鐘比較而作出。如果驗證者嘅時鐘錯咗，或者憑證簽發時嘅有效期窗口已經唔符合現行政策（例如CA/B Forum 的基準要求而家將新簽發嘅公開信任 TLS 伺服器憑證有效期上限設為 200 日（適用於 2026-03-15 至 2027-03-15 期間簽發者），2027-03-15 起降為 100 日，2029-03-15 起降為 47 日；而 Chrome、Apple 等根計畫仍然接受最長 398 日嘅憑證，所以每個cut-off 之前簽發嘅憑證仍然有效至其自身到期），憑證就可以被拒絕，即使簽名完好無損。簽名記錄咗 CA 喺簽署嗰刻嘅主張；驗證者就決定呢個主張而家仲可唔可以接受。

實際嘅含意係：憑證生命週期管理唔止係喺到期前續期。而係要預期簽名嘅意義會點樣改變。如果你做憑證釘選（pinning），你釘住嘅唔止係簽名，仲有你接受佢嗰陣嘅政策體制，你必須為體制轉變嗰日做好準備。如果你營運私人 CA，你自己嘅信任決定都一樣會老化。簽名係一張快照；信任係一個移動嘅目標，而兩者之間嘅差距，正正就係大部分憑證事故真正發生嘅地方。

## Key Takeaway

A signature is frozen at signing time, but its acceptability is re-evaluated by each verifier under current policy, so the same bytes can shift from trusted to rejected without ever changing.

## Related Concepts
- Revocation
- Signature algorithm deprecation

## Diagram
```mermaid
flowchart TD
    A[CA Signs Certificate] --> B[Signature Frozen]
    B --> C[Copied Cached Logged]
    C --> D[Client Parses Years Later]
    D --> E[Verifier Current Policy]
    E --> F[Trusted or Rejected]
    B --> G[Revocation Published]
    G --> E
    F --> H[Verdict Changes Over Time]
```
