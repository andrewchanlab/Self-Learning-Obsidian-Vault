---
title: "2026-11-27 - Certificate Signing - Learning Point 98"
tags:
  - learning
  - cert-signing
created: 2026-11-27
---

# Signing at Scale: Why CAs Sign Millions of Certificates and What That Changes

## English

A single certificate signature is a cheap operation: hash a few hundred bytes, run one asymmetric signing operation, done. A public CA, however, signs on the order of millions of certificates per day across all its customers, and that volume reshapes the engineering around signing. The private signing key cannot sit on an ordinary server; it lives in a Hardware Security Module (HSM) that performs the signing operation internally and never exports the key. The CA's front-end machines build the TBS bytes, send them to the HSM, and receive back a signature — a design where the most sensitive asset never touches a general-purpose operating system. This is why 'the CA's key' is really 'the HSM's key', and why key ceremonies (documented, witnessed procedures for generating and activating that key) are audited events rather than routine deployments.

Volume also forces a shift from human review to policy engines. A DV certificate is issued automatically after the CA proves control of a domain via a challenge (a DNS TXT record, an HTTP file, or a TLS handshake), and the 'decision to sign' is code, not a person. The CA's real job becomes maintaining the correctness of that code and the audit trail around it. Certificate Transparency exists precisely because this automation removes the human check: every certificate must be submitted to public append-only logs, so that mis-issuance becomes visible to anyone watching, even if the CA itself never notices. The logs are the compensating control for the loss of per-certificate human attention.

Scale also changes how revocation works. Publishing a CRL for millions of certificates is impractical if it must be fetched constantly, so OCSP responders answer per-certificate queries, and OCSP stapling lets the server carry a fresh signed 'still valid' statement so the client need not call the CA at all. Each of these is a signature in its own right: the OCSP response is signed by the CA (or a delegated responder), and the client verifies it just as it verifies the certificate. The whole system is signatures layered on signatures, each one cheap individually and expensive only in aggregate.

Finally, scale is why certificate lifetimes keep shrinking. A shorter lifetime limits the damage of a compromised key and reduces reliance on revocation, but it multiplies the number of signing operations and renewals. The 90-day norm (and shorter lifetimes being trialled) is a direct consequence of this trade-off: the CA can afford to sign more often, and the ecosystem would rather re-sign than maintain a reliable revocation channel. Understanding this economics explains why 'just revoke it' is a weaker answer than it sounds, and why automation — ACME, renewal daemons, short-lived certificates — is not a convenience but a structural requirement of a system that signs at this volume.

## 中文

單一憑證簽章是便宜的操作：雜湊幾百個位元組，執行一次非對稱簽署操作，完成。然而，一家公共 CA 每天為所有客戶簽署數以百萬計的憑證，這個量級重塑了圍繞簽署的工程設計。私有簽署金鑰不能放在普通伺服器上；它住在硬體安全模組（HSM）裡，在內部執行簽署操作，永不匯出金鑰。CA 的前端機器建構 TBS 位元組，送到 HSM，取回簽章——這樣的設計讓最敏感的資產永不接觸通用作業系統。這就是為什麼「CA 的金鑰」實際上是「HSM 的金鑰」，也是為什麼金鑰儀式（有記錄、有見證的產生與啟用程序）是被審計的事件，而不是例行部署。

量級也迫使從人工審查到原則引擎的轉變。DV 憑證在 CA 透過挑戰（DNS TXT 記錄、HTTP 檔案或 TLS 握手）證明網域控制權後自動簽發，「簽署的決定」是程式碼，不是人。CA 真正的工作變成維護那段程式碼的正確性以及圍繞它的審計軌跡。憑證透明度正是因為這種自動化移除了人工檢查而存在：每張憑證都必須提交到公開的僅附加日誌，讓錯誤簽發對任何關注者都可見，即使 CA 自己從未察覺。日誌就是失去逐張人工注意的補償控制。

規模也改變了撤銷的運作方式。如果必須不斷取得，為數百萬張憑證發佈 CRL 並不實際，所以 OCSP 回應者按憑證回答查詢，而 OCSP 裝訂讓伺服器攜帶一份新鮮的已簽署「仍然有效」聲明，客戶端完全不必呼叫 CA。這些各自都是獨立的簽章：OCSP 回應由 CA（或受委派的回應者）簽署，客戶端驗證它就像驗證憑證一樣。整個系統是層層疊疊的簽章，每個單獨便宜，只有總和才昂貴。

最後，規模正是憑證有效期不斷縮短的原因。較短的有效期限制金鑰洩漏的損害並減少對撤銷的依賴，但會倍增簽署操作與續期的次數。90 天常規（以及正在試驗的更短有效期）是這個取捨的直接後果：CA 負擔得起更頻繁地簽署，而整個生態寧願重新簽署，也不願維護可靠的撤銷通道。理解這個經濟學，就能解釋為什麼「直接撤銷它」比聽起來更弱，以及為什麼自動化——ACME、續期常駐程式、短效憑證——不是便利，而是以這個量級簽署的系統的結構性需求。

## Key Takeaway

Signing one certificate is trivial, but signing millions forces keys into HSMs, decisions into code, revocation into stapled signatures, and lifetimes into automation.

## Related Concepts
- Hardware Security Module (HSM)
- OCSP stapling

## Diagram
```mermaid
flowchart TD
    A[Front end builds TBS bytes] --> B[HSM holds private key]
    B --> C[HSM signs internally]
    C --> D[Signature returned key never exported]
    D --> E[Policy engine auto decides to sign]
    E --> F[Domain control challenge proves ownership]
    F --> G[Certificate submitted to CT logs]
    G --> H[OCSP answers revocation at scale]
```
