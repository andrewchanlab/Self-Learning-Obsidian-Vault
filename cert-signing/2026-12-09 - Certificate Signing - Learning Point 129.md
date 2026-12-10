---
title: "2026-12-09 - Certificate Signing - Learning Point 129"
tags:
  - learning
  - cert-signing
created: 2026-12-09
---

# Why the CA Signs a Hash and Why the Hash Algorithm Is a Negotiated Weak Point

## English

When a CA signs a certificate, it does not compute a signature over the whole multi-kilobyte DER blob. It first hashes the TBS (to-be-signed) portion — the certificate body with the signature field blanked out — and then signs that fixed-length digest. This is why a signature is a fixed size no matter how fat the certificate grows: an RSA-2048 signature is always 256 bytes, an ECDSA P-256 signature is a pair of 32-byte integers (DER-encoded, so around 70-72 bytes), regardless of whether the TBS was 900 bytes or 9,000. Signing the raw bytes directly would be slow and, for RSA, mathematically awkward because the message must be smaller than the modulus.

The hash is not just a performance trick; it is the actual security boundary. A signature scheme is only as strong as its weakest link, and that link is whichever is easier to break: the public-key algorithm or the hash. SHA-1 collisions demonstrated this brutally — the SHAttered attack produced two different PDF files with the same SHA-1 digest, which means a signature over one would verify against the other. That is why browsers and the CA/Browser Forum moved to forbid SHA-1 in publicly trusted certificates years ago, and why SHA-256 is now the floor. The signature algorithm field in a certificate literally names both parts, something like sha256WithRSAEncryption, and a verifier must reject anything it does not recognise or consider too weak.

Here is the subtle bit that trips people up: the hash algorithm identifier appears twice in a certificate — once inside the TBS (as part of the signature field of the inner structure) and once in the outer signatureAlgorithm field. These two must match, and a verifier should reject the certificate if they disagree. The reason for the redundancy is historical and structural: the outer field tells you how to check the signature before you have parsed the inner content, while the inner field is part of what was actually signed, so it cannot be tampered with. This is why you sometimes see the odd-looking error 'signature algorithm mismatch' on malformed or hand-crafted certificates.

A practical consequence: if you ever find yourself generating a certificate with a tool that defaults to SHA-1 (very old OpenSSL configs, some embedded toolchains), the certificate may verify perfectly on your test machine and fail in every modern browser. The failure is not a chain problem — it is that the verifier refuses to trust the hash. You can inspect this with `openssl x509 -in cert.pem -text -noout` and reading the 'Signature Algorithm' line near the top and again near the bottom; they should agree and should name SHA-256 or stronger.

## 中文

當 CA 簽署一張憑證時，它並不是對整個幾 KB 的 DER 二進位資料直接計算簽名。它會先對 TBS（to-be-signed，待簽部分，也就是把簽名欄位挖空後的憑證本體）做雜湊，然後對這個固定長度的摘要簽名。這解釋了為什麼憑證再肥，簽名大小都是固定的：RSA-2048 的簽名永遠是 256 bytes，ECDSA P-256 的簽名是兩個 32-byte 整數（DER 編碼後大約 70 至 72 bytes），無論 TBS 是 900 bytes 還是 9,000 bytes 都一樣。如果直接對原始位元組簽名，不但慢，對 RSA 而言在數學上也很麻煩，因為訊息必須小於模數。

雜湊不只是效能技巧，它本身就是真正的安全邊界。一個簽名方案的強度取決於最弱的一環，而這一環就是「公鑰演算法」與「雜湊函數」之中較易被攻破的那個。SHA-1 碰撞就是血淋淋的例子：SHAttered 攻擊造出兩個不同的 PDF 檔案卻有相同的 SHA-1 摘要，意思是對其中一個的簽名可以拿去驗證另一個。這就是為什麼瀏覽器和 CA/Browser Forum 多年前就禁止公開信任憑證使用 SHA-1，而 SHA-256 現在已是最低門檻。憑證裡的簽名演算法欄位會同時寫明兩部分，例如 sha256WithRSAEncryption，驗證者必須拒絕任何它不認識或認為太弱的組合。

有個容易令人困惑的細節：雜湊演算法的識別碼在憑證中會出現兩次 —— 一次在 TBS 內部（屬於內層結構的簽名欄位），一次在外層的 signatureAlgorithm 欄位。兩者必須一致，若不一致，驗證者應該拒絕該憑證。這種冗餘有其歷史與結構上的原因：外層欄位讓你在解析內層內容之前就知道該用什麼方式驗簽，而內層欄位則是被簽名保護的一部分，所以不能被篡改。這就是為什麼你偶爾會在畸形或手工拼湊的憑證上看到「signature algorithm mismatch」這種古怪錯誤。

實務上的後果是：如果你用某個預設仍是 SHA-1 的工具（很舊的 OpenSSL 設定、某些嵌入式工具鏈）產生憑證，它可能在你的測試機上驗證完美，卻在每個現代瀏覽器上失敗。失敗原因不是鏈的問題，而是驗證者拒絕信任那個雜湊。你可以用 `openssl x509 -in cert.pem -text -noout` 檢查，看頂部和底部各一次的「Signature Algorithm」行，兩者應該一致，而且應該寫著 SHA-256 或更強。

## Key Takeaway

The CA signs a fixed-length hash of the TBS, so the hash algorithm — not just the key length — is a security boundary you must check.

## Related Concepts
- Hash function collision resistance
- Signature algorithm OID

## Diagram
```mermaid
flowchart TD
    A[Certificate TBS bytes] --> B[Hash function]
    B --> C[Fixed length digest]
    C --> D[CA private key signs digest]
    D --> E[Signature fixed size]
    E --> F[Certificate with signature]
    F --> G[Verifier hashes TBS]
    G --> H[Compare digest and reject weak hash]
```
