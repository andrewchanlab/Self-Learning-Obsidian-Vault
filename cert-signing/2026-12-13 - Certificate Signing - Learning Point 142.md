---
title: "2026-12-13 - Certificate Signing - Learning Point 142"
tags:
  - learning
  - cert-signing
created: 2026-12-13
---

# The Two Signatures in Every Signed Certificate: Inner and Outer Algorithm Fields

## English

Open a certificate with `openssl x509 -in cert.pem -text -noout` and look carefully: you will see the signature algorithm mentioned twice. Once near the top, outside the TBS certificate, as part of the outer Certificate structure. Once inside the TBS certificate itself, in a field called `signature`. This redundancy is not an accident or a bug — it is a deliberate design choice from X.509, and understanding it explains a whole class of verification failures.

The outer structure of an X.509 certificate is roughly: `Certificate ::= SEQUENCE { tbsCertificate, signatureAlgorithm, signatureValue }`. The `tbsCertificate` (To-Be-Signed) contains the version, serial number, issuer, validity, subject, public key, extensions, and — crucially — its own `signature` field that names the algorithm the issuer intends to use. The outer `signatureAlgorithm` names the algorithm that was actually used to produce `signatureValue`. Verification works like this: the verifier reads the outer `signatureAlgorithm`, checks that it matches the inner `signature` field, then uses the outer algorithm to verify `signatureValue` over the DER-encoded `tbsCertificate` bytes.

Why duplicate the field? The inner copy is part of the bytes being signed, so it is cryptographically protected — an attacker cannot change it without breaking the signature. The outer copy is what the verifier needs in order to know which algorithm to use before it has verified anything. Since the verifier cannot trust the outer copy until the signature checks out, the inner copy provides a redundant, protected record of what the issuer intended. If the two disagree, the certificate is malformed and must be rejected — this is the rule in RFC 5280.

This matters in practice. A classic attack vector called an algorithm-substitution attack exploits confusion about which algorithm field to trust. If a verifier reads the outer field and uses it to verify, but the inner field says something else, an attacker might be able to downgrade from a strong algorithm to a weak one. Modern libraries therefore enforce the match: if the outer and inner algorithm identifiers differ, verification fails, full stop. You will occasionally see this as a 'signature algorithm mismatch' or 'inner and outer signature algorithm mismatch' error in certificate logs — the certificate is structurally invalid, not merely untrusted.

A related subtlety: the algorithm identifier itself is a SEQUENCE containing an OID and optional parameters. For RSA signatures the parameters field is conventionally NULL, while for ECDSA it must be absent. Getting this wrong — adding a NULL where none belongs, or omitting one where it is expected — produces a certificate that some parsers accept and others reject. This is why tools that re-encode certificates (converting between PEM, DER, or reissuing via a different library) can occasionally produce 'byte-identical' certificates that behave differently. The signature is over the exact DER bytes of the TBS, so even a technically valid re-encoding of an inner field will break verification if the bytes change.

## 中文

用 `openssl x509 -in cert.pem -text -noout` 打開一張憑證並仔細看：你會發現簽章演算法被提到兩次。一次在頂部、TBS 憑證之外，屬於外層 Certificate 結構的一部分。另一次在 TBS 憑證內部，欄位名叫 `signature`。這個重複不是意外也不是錯誤——它是 X.509 刻意的設計選擇，理解它就能解釋一整類驗證失敗。

X.509 憑證的外層結構大致是：`Certificate ::= SEQUENCE { tbsCertificate, signatureAlgorithm, signatureValue }`。`tbsCertificate`（To-Be-Signed，待簽署）包含版本、序號、簽發者、有效期、主體、公鑰、擴展，以及——關鍵地——它自己的 `signature` 欄位，用來指明簽發者打算使用哪種演算法。外層的 `signatureAlgorithm` 則指明實際用來產生 `signatureValue` 的演算法。驗證流程是這樣：驗證者讀取外層 `signatureAlgorithm`，檢查它與內層 `signature` 欄位一致，然後用外層演算法對 DER 編碼的 `tbsCertificate` 位元組驗證 `signatureValue`。

為何要重複這個欄位？內層副本是被簽署位元組的一部分，因此受密碼學保護——攻擊者若不破壞簽章就無法更改它。外層副本則是驗證者在驗證任何東西之前，用來得知該用哪種演算法的依據。由於驗證者在簽章通過之前不能信任外層副本，內層副本就提供了受保護的冗餘記錄，說明簽發者的意圖。若兩者不一致，憑證即屬畸形，必須拒絕——這是 RFC 5280 的規定。

這在實務上很重要。一種稱為演算法替換攻擊（algorithm-substitution attack）的經典手法，就是利用「該信任哪個演算法欄位」的混淆。若驗證者讀取外層欄位並用它來驗證，但內層欄位寫的是別的東西，攻擊者就可能把強演算法降級為弱演算法。因此現代函式庫會強制兩者相符：若外層與內層演算法識別碼不同，驗證即刻失敗，沒有例外。你偶爾會在憑證日誌中看到「signature algorithm mismatch」或「inner and outer signature algorithm mismatch」錯誤——這代表憑證結構上已無效，不只是不受信任。

另一個相關的微妙之處：演算法識別碼本身就是一個 SEQUENCE，內含一個 OID 和可選參數。RSA 簽章的參數欄位慣例上是 NULL，而 ECDSA 則必須完全省略。搞錯這一點——在不該有 NULL 的地方加上 NULL，或在該有的地方省略——會產生一張某些解析器接受、某些拒絕的憑證。這就是為何重新編碼憑證的工具（在 PEM、DER 之間轉換，或用不同函式庫重發）偶爾會產生「位元組完全相同」卻行為不同的憑證。簽章是對 TBS 的精確 DER 位元組計算的，因此即使某個內層欄位在技術上被合法重新編碼，只要位元組改變，驗證就會失敗。

## Key Takeaway

The signature algorithm appears twice in every certificate, and the inner copy is the cryptographically protected one — a mismatch between them means the certificate is malformed, not just untrusted.

## Related Concepts
- TBS Certificate
- Algorithm Identifier and OID Parameters

## Diagram
```mermaid
flowchart TD
    A[Certificate] --> B[tbsCertificate]
    A --> C[signatureAlgorithm outer]
    A --> D[signatureValue]
    B --> E[signature inner]
    E --> F{Match}
    C --> F{Match}
    F -->|yes| G[Verify signatureValue over tbsCertificate]
    F -->|no| H[Reject malformed certificate]
```
