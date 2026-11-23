---
title: "2026-11-23 - Certificate Signing - Learning Point 83"
tags:
  - learning
  - cert-signing
created: 2026-11-23
---

# What the Signature Actually Assumes About the Verifier: Trust Anchors, Policy, and the Human in the Loop

## English

A signature verification is a pure function: given a certificate, a public key, and a hash algorithm, it returns true or false. Everything else — whether the certificate should be believed — is a policy decision made by the verifier. This distinction is easy to miss because tools like openssl verify bundle both steps: they check the signature and they walk a chain to a trust anchor. But the trust anchor is not derived from the signature; it is chosen. Your operating system ships with a set of root certificates it has decided to trust, and that set is a policy artefact, not a mathematical one.

This has real consequences. A certificate signed by a root that your browser trusts but your server's Java keystore does not will verify on one machine and fail on another, with no cryptographic difference between the two. A certificate signed by a corporate internal CA will be perfectly valid to machines that have the corporate root installed and completely untrusted to everyone else. In both cases the signature is fine; the verifier's configured trust store is what differs.

The verifier also applies policy beyond the chain: name constraints, key usage and extended key usage, path length constraints, algorithm restrictions, and validity windows. A leaf certificate with an EKU of serverAuth only should not be accepted for client authentication, even if the chain is perfect. A certificate whose SAN does not include the hostname you connected to should be rejected regardless of who signed it. These checks are separate from the signature and are where most real-world failures actually occur.

Finally, the human layer. A padlock icon in a browser is a UI summary of a whole stack of checks, and it is deliberately simplified. It tells you the chain verified and the name matched; it does not tell you the site is honest, the organisation is who it claims, or the server is well configured. Understanding that the signature is one input to a policy decision — not the decision itself — is what separates 'the certificate is valid' from 'I should trust this connection'.

## 中文

簽章驗證是一個純函式：給定一張憑證、一個公鑰、一個雜湊演演算法，它回傳真或假。其他一切——這張憑證該不該被相信——是驗證者作出的政策決定。這個區別很容易被忽略，因為像 openssl verify 這類工具把兩步綁在一起：它檢查簽章，也沿著鏈走到一個信任錨（trust anchor）。但信任錨不是從簽章推匯出來的，它是被「選擇」的。你的作業系統附帶一組它決定信任的根憑證，而那組憑證是政策產物，不是數學產物。

這有真實後果。一張由你的瀏覽器信任、但你伺服器的 Java keystore 不信任的根所簽發的憑證，會在一臺機器上驗證透過、在另一臺上失敗，而兩者之間沒有任何密碼學差異。一張由企業內部 CA 簽發的憑證，對裝了企業根憑證的機器完全有效，對其他所有人則完全不受信任。兩種情況下簽章都沒問題；差別在於驗證者設定的信任儲存庫。

驗證者還會在鏈之外套用政策：名稱約束、金鑰用途與延伸金鑰用途、路徑長度限制、演演算法限制、有效期窗。一張 EKU 只有 serverAuth 的終端憑證，不應該被接受用於客戶端認證，即使鏈完美無缺。一張 SAN 不包含你所連線主機名稱的憑證，無論是誰簽的都應該被拒絕。這些檢查獨立於簽章之外，而現實世界裡大多數失敗其實發生在這裡。

最後是人的層面。瀏覽器裡的鎖頭圖示，是對一整疊檢查的 UI 摘要，而且是刻意簡化過的。它告訴你鏈驗證透過、名稱相符；它不告訴你這個網站誠實、這個組織名副其實、或這臺伺服器設定良好。理解「簽章只是政策決定的一個輸入，而不是決定本身」，正是區分「這張憑證有效」和「我該信任這個連線」的關鍵。

## Key Takeaway

Signature verification is a pure function, but trusting a certificate is a policy decision made by the verifier's trust store and validation rules — the two are not the same thing.

## Related Concepts
- Trust anchor selection
- Extended Key Usage enforcement

## Diagram
```mermaid
flowchart TD
    A[Certificate Presented] --> B[Signature Check]
    B --> C[Chain Walk]
    C --> D[Trust Anchor Chosen]
    D --> E[Verifier Policy Checks]
    E --> F[EKU and Name Checks]
    F --> G[Validity Window]
    G --> H[Accept or Reject]
```
