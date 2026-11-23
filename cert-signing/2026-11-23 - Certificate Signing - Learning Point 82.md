---
title: "2026-11-23 - Certificate Signing - Learning Point 82"
tags:
  - learning
  - cert-signing
created: 2026-11-23
---

# The Signature Does Not Prove the Certificate Was Issued When You Think It Was

## English

A certificate carries a NotBefore and NotAfter, and a signature over those fields. It is tempting to conclude that the signature proves the certificate was created inside that window. It does not. The signature proves only that whoever holds the CA's private key produced this exact TBS — it says nothing about when. A CA could sign a certificate today with a NotBefore of two years ago, or a NotAfter of ten years from now, and the signature would verify perfectly. The validity window is a claim the CA makes, not a timestamp enforced by cryptography.

This matters because the trust you place in a certificate is partly trust in the CA's operational discipline: that it will not backdate, that it will not issue certificates with absurd lifetimes, and that its clock is accurate. The CA/Browser Forum Baseline Requirements constrain maximum lifetimes precisely because the signature itself cannot. Browsers and operating systems may also reject certificates whose validity window exceeds the current maximum, even if the signature is valid — a policy check layered on top of a cryptographic one.

The same gap appears with revocation. A revoked certificate still carries a perfectly valid signature; revocation is external state that the client must fetch or be told about. That is why OCSP, CRLs, and short lifetimes all exist: they patch the fact that a signature has no notion of 'current'. A signature is a statement about authorship, not about freshness.

Time-stamping services (RFC 3161) exist to fill part of this gap for code signing and long-term archival: a TSA signs a hash of the data plus a timestamp, giving you evidence that the data existed at a certain moment. But that is a separate signature from a separate authority, not something the certificate's own signature provides. When you see a certificate, ask not just 'who signed this?' but 'what independent evidence do I have about when, and is it still valid right now?'

## 中文

一張憑證帶有 NotBefore 和 NotAfter，以及對這些欄位的簽章。很容易推論說，簽章證明了憑證是在這個時間窗內產生的。並不是。簽章只證明：持有 CA 私鑰的人產生了這個確切的 TBS——它對「何時」隻字不提。CA 今天可以簽一張 NotBefore 設在兩年前的憑證，或 NotAfter 設在十年後的憑證，而簽章依然完美通過驗證。有效期限是 CA 作出的「聲明」，不是密碼學強制執行的時間戳。

這件事重要，是因為你對憑證的信任，有一部分是對 CA 作業紀律的信任：相信它不會回填日期、不會發出荒謬長的有效期、它的時鐘是準的。CA/Browser Forum 的 Baseline Requirements 之所以限制最長有效期，正是因為簽章本身做不到這件事。瀏覽器和作業系統也可能拒絕有效期超出當前上限的憑證，即使簽章有效——這是疊加在密碼學檢查之上的政策檢查。

同樣的落差也出現在吊銷（revocation）上。一張已吊銷的憑證仍然帶著完全有效的簽章；吊銷是外部狀態，客戶端必須自己去抓取或被通知。這就是為什麼 OCSP、CRL 和短有效期同時存在：它們在彌補「簽章沒有『現在』這個概念」這件事。簽章是關於「作者是誰」的陳述，不是關於「新鮮度」的陳述。

時間戳服務（RFC 3161）的存在，正是為了在程式碼簽章和長期歸檔上填補部分落差：TSA 對資料的雜湊加上時間戳簽章，給你「這份資料在某個時刻已存在」的證據。但那是另一個權威的另一個簽章，不是憑證自身簽章所提供的。當你看到一張憑證，不要只問「這是誰簽的？」，也要問「我對『何時』有什麼獨立證據，而它現在還有效嗎？」

## Key Takeaway

A certificate's signature proves who signed the TBS, not when — validity windows and revocation are external claims that cryptography cannot enforce on its own.

## Related Concepts
- RFC 3161 timestamping
- NotBefore and NotAfter semantics

## Diagram
```mermaid
flowchart TD
    A[CA private key] --> B[Signs TBS fields]
    B --> C[Certificate signature verifies]
    C --> D[Proves authorship only]
    D --> E[No proof of signing time]
    E --> F[Validity window is CA claim]
    F --> G[Trust CA operational discipline]
    G --> H[Revocation and short lifetimes patch gap]
```
