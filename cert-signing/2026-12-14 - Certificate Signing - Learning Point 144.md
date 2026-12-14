---
title: "2026-12-14 - Certificate Signing - Learning Point 144"
tags:
  - learning
  - cert-signing
created: 2026-12-14
---

# Reading a Signed Certificate as a Set of Claims, Not a Fact Sheet

## English

A signed certificate is often imagined as a kind of passport: a document that states facts and is stamped by an authority. A more useful mental model is a list of claims, each of which is only as strong as the party who made it and the rules under which it was made. The CA's signature covers the whole TBS (to-be-signed) portion of the certificate — subject name, public key, validity window, extensions, serial number — but it does not turn every field into a verified truth. It says: this CA, at this moment, under this policy, asserted these bytes. Whether the CA actually checked that the requester controlled the domain, or that the organisation legally exists, or that the key usage flags make sense for the intended purpose, depends entirely on the CA's own procedures and the certificate profile it was issued under.

Consider the Subject Alternative Name extension. When you see DNS:www.example.com in a certificate, the signature guarantees that the CA wrote those bytes, not that the CA verified domain control in the way you might assume. A DV (domain-validated) certificate and an OV (organisation-validated) certificate can carry the same SAN, the same public key, and the same validity window; the difference lives in the CA's internal checks and in fields like the subject's O and the certificate policies extension, not in the cryptographic signature itself. The signature is identical in strength in both cases.

This is why reading a certificate well means asking two separate questions. First, is the signature valid — does the math check out against a trusted issuer? Second, what did the issuer actually promise when it signed? The second question cannot be answered from the certificate alone; it requires knowing the CA's certificate policy (often published as a CP/CPS document) and the profile the certificate was issued under. Some fields, like the basic constraints extension or key usage, are enforced by verifiers regardless of what the CA intended. Others, like the subject organisation name, are largely informational for most client software.

A practical consequence: when something breaks, resist the urge to read the certificate as an oracle. A valid signature with a mismatched SAN is a name problem, not a signature problem. A valid signature with an expired NotAfter is a clock problem, not a trust problem. A valid signature from a CA you do not trust is a trust-anchor problem. Separating 'what the certificate claims' from 'what the signature proves' from 'what the verifier enforces' keeps you from chasing the wrong field.

Finally, remember that the certificate is a snapshot of claims at signing time. If the CA later discovers the domain was hijacked, or the organisation was a shell company, the signature does not retroactively become invalid — it becomes untrustworthy, which is a different thing. That gap is exactly why revocation exists, and why reading a certificate is always a matter of interpreting claims in context, not just confirming a stamp.

## 中文

很多人把已簽署的憑證想像成護照：一份陳述事實、並由權威蓋章的文件。但更有用的心智模型，是把它看成一連串「聲明」（claims），每一條聲明的強度，取決於作出聲明的一方，以及它在甚麼規則下作出。CA 的簽章覆蓋整個 TBS（to-be-signed，待簽署部分）——主體名稱、公鑰、有效期、擴展、序號——但它不會把每一個欄位都變成「已核實的事實」。它只是說：這個 CA，在這一刻，根據這套政策，斷言了這些位元組。CA 究竟有沒有查過申請人控制該網域、機構是否合法存在、key usage 旗標是否配合用途，完全取決於 CA 自己的程序，以及簽發時所用的憑證設定檔（certificate profile）。

以 Subject Alternative Name 擴展為例。當你在憑證裡看到 DNS:www.example.com，簽章保證的是 CA 寫入了這些位元組，而不是 CA 用你以為的方式核實過網域控制權。一張 DV（網域驗證）憑證與一張 OV（機構驗證）憑證，可以攜帶同一個 SAN、同一條公鑰、同一個有效期；差別在於 CA 內部的審查，以及主體的 O 欄位、certificate policies 擴展等地方，而不在密碼學簽章本身。兩種情況下，簽章的強度是一樣的。

所以，讀憑證要問兩個分開的問題。第一，簽章是否有效——數學上是否對得上一個受信任的簽發者？第二，簽發者簽署時究竟承諾了甚麼？第二個問題無法單憑憑證回答；你需要知道 CA 的憑證政策（通常以 CP/CPS 文件公布），以及簽發時所依據的設定檔。有些欄位，例如 basic constraints 或 key usage，無論 CA 原意如何，驗證方都會強制執行；另一些欄位，例如主體機構名稱，對大多數客戶端軟件而言主要是資訊性的。

實際後果是：出事時，不要把它當成神諭來讀。簽章有效但 SAN 不符，是名稱問題，不是簽章問題。簽章有效但 NotAfter 已過，是時鐘問題，不是信任問題。簽章有效但來自你不信任的 CA，是信任錨（trust anchor）問題。把「憑證聲稱甚麼」、「簽章證明甚麼」、「驗證方強制執行甚麼」三層分開，你就不會追錯欄位。

最後要記住：憑證是簽署那一刻的聲明快照。若 CA 後來發現網域曾被劫持，或機構只是空殼公司，簽章不會追溯性地變成無效——它只是變成不可信，這是兩回事。這個落差正是撤銷機制存在的原因，也是為何讀憑證永遠是「在脈絡中解讀聲明」，而不是「確認一個印章」。

## Key Takeaway

A certificate signature proves who asserted the claims, not that every claim was verified — read the fields as claims with different strengths.

## Related Concepts
- Certificate Policies and CP/CPS Documents
- Subject Alternative Name Semantics

## Diagram
```mermaid
flowchart TD
    A[Certificate Bytes TBS] --> B[CA Signature]
    B --> C[Signature Validity Check]
    C --> D[Trusted Issuer]
    A --> E[Subject Alternative Name]
    A --> F[Subject O and Policies]
    E --> G[Domain Control Claim]
    F --> H[Validation Level Claim]
    G --> I[Issuer Procedures]
    H --> I
```
