---
title: "2026-12-05 - Certificate Signing - Learning Point 118"
tags:
  - learning
  - cert-signing
created: 2026-12-05
---

# Why a Certificate Is Signed Over a Hash, Not the Whole File

## English

When a CA signs a certificate, it does not sign the entire DER or PEM blob you eventually download. It signs a hash of the TBS Certificate — a specific byte range defined by the X.509 structure that includes everything except the signature algorithm field that sits outside the TBS and the signature value itself. The CA computes something like SHA-256 over those TBS bytes, then applies a signature algorithm (RSA-PKCS#1 v1.5, RSA-PSS, or ECDSA) to produce the signature value, which is then wrapped in a BIT STRING and placed in the outer structure. The result is a certificate whose signature covers a well-defined payload, not the file as a whole.

This has a subtle but important consequence: re-encoding the certificate can break the signature even though the logical content is unchanged. If you take a valid DER certificate, decode it, and re-encode it with a different ASN.1 encoder that reorders SET OF elements or changes a DEFAULT value's presence, the TBS bytes change, and the signature no longer verifies. PEM is just Base64 with header lines, so PEM round-trips are safe as long as the underlying DER bytes are preserved. But DER itself is not canonical in the way people assume — ASN.1 has rules about DER canonicalisation, and a sloppy re-encoder can produce bytes that look equivalent to a human but differ to a verifier.

The hash-then-sign construction is what makes signatures practical. Signing a few hundred bytes of hash is far cheaper than signing a multi-kilobyte structure, and it lets the same signing key handle certificates, CRLs, OCSP responses, and other structures using the same primitive. It also means the signature algorithm field appears twice — once inside the TBS as 'signature' and once outside as 'signatureAlgorithm' — and verifiers are supposed to check that both match. That redundancy exists precisely because the outer field is not covered by the signature; if an attacker could change the outer algorithm OID without detection, they might trick a verifier into using a weaker algorithm. The inner copy is the one the CA actually committed to.

A practical implication: if you ever need to prove a certificate was not tampered with, you cannot just diff the PEM files. You need to extract the TBS bytes and check the signature over those exact bytes. Tools like openssl asn1parse and openssl x509 -text show you the structure, but the authoritative test is a signature verification against the issuer's public key. This is also why 'the certificate looks the same' is not a proof of anything — two files that display identically in a viewer can have different TBS bytes and therefore different signatures.

The takeaway for anyone working with certificates is that the signature is over a byte range, not over a semantic document. Treat certificates as opaque byte sequences when you handle them: copy them, do not re-encode them, and verify signatures over the exact bytes you received. When something 'mysteriously' fails to verify after a conversion, the first suspect is that the TBS bytes changed, not that the CA made a mistake.

## 中文

當 CA 簽發憑證時，它簽的並不是你最終下載的那整個 DER 或 PEM 區塊。它簽的是 TBS Certificate 的雜湊值——那是 X.509 結構定義的一段特定位元組範圍，包含除了外層 signatureAlgorithm 欄位與簽名值本身以外的所有內容。CA 對這些 TBS 位元組計算例如 SHA-256 的雜湊，再套用簽名演算法（RSA-PKCS#1 v1.5、RSA-PSS 或 ECDSA）產生簽名值，然後包成 BIT STRING 放進外層結構。結果就是：一張憑證的簽名，覆蓋的是一段定義明確的內容，而不是整個檔案。

這有一個微妙但重要的後果：重新編碼憑證可能會破壞簽名，即使邏輯內容完全沒變。如果你拿一張有效的 DER 憑證，解碼後用另一個 ASN.1 編碼器重新編碼，而該編碼器重排了 SET OF 元素或改變了某個 DEFAULT 值的出現與否，TBS 位元組就變了，簽名也就驗不過。PEM 只是加了標頭行的 Base64，所以只要底層 DER 位元組被保留，PEM 來回轉換是安全的。但 DER 本身並不像大家以為的那樣「正規化」——ASN.1 對 DER 的正規化有規則，而一個粗心的重編碼器可能產出對人類來說等價、對驗證器來說卻不同的位元組。

「先雜湊再簽名」的構造，正是簽名之所以實用的原因。簽幾百位元組的雜湊，遠比簽一個數千位元組的結構便宜，而且讓同一把簽名金鑰可以用同一個原語處理憑證、CRL、OCSP 回應等各種結構。這也意味著簽名演算法欄位會出現兩次——一次在 TBS 內叫 signature，一次在外層叫 signatureAlgorithm——而驗證器應該檢查兩者是否一致。這個冗餘之所以存在，正是因為外層欄位不被簽名覆蓋；如果攻擊者能在不被察覺的情況下改掉外層的演算法 OID，就可能誘使驗證器使用較弱的演算法。內層那一份，才是 CA 真正承諾過的。

實務上的意涵是：如果你需要證明一張憑證沒有被動過手腳，你不能只 diff PEM 檔案。你必須取出 TBS 位元組，並對那些確切的位元組驗證簽名。像 openssl asn1parse 與 openssl x509 -text 這類工具會顯示結構，但權威的測試是用簽發者的公鑰做簽名驗證。這也是為什麼「憑證看起來一樣」不能證明任何事——兩個在檢視器裡顯示完全相同的檔案，可以有不同 的 TBS 位元組，因而有不同的簽名。

對任何處理憑證的人來說，結論是：簽名是蓋在一段位元組範圍上，而不是蓋在一份語意文件上。處理憑證時把它們當成不透明的位元組序列：複製它們，不要重新編碼它們，並對你收到的那確切位元組驗證簽名。當轉換之後「莫名其妙」驗不過時，第一個嫌疑犯是 TBS 位元組變了，而不是 CA 出錯。

## Key Takeaway

A certificate signature covers a hash of the TBS byte range, so re-encoding or reordering fields can silently invalidate a signature that looked fine to a human.

## Related Concepts
- ASN.1 DER canonicalisation
- TBS Certificate byte range

## Diagram
```mermaid
flowchart TD
    A[TBS Certificate bytes] --> B[Hash SHA 256]
    B --> C[Digest]
    C --> D[Sign with CA private key]
    D --> E[Signature value]
    E --> F[BIT STRING in outer structure]
    A --> G[Outer certificate DER]
    F --> G
    G --> H[Re encoding changes TBS bytes]
    H --> I[Signature fails to verify]
```
