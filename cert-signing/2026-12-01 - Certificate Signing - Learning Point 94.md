---
title: "2026-12-01 - Certificate Signing - Learning Point 94"
tags:
  - learning
  - cert-signing
created: 2026-12-01
---

# Signing Is a Local Act: Why the CA's Math Runs on Bytes You Can Reproduce

## English

There is a persistent intuition that certificate signing is somehow magical or remote — that the CA does something in a secure bunker that ordinary machines cannot replicate. In reality, the cryptographic operation is entirely local and deterministic: given the same input bytes, the same hash function, and the same private key, any machine will produce the same signature. The CA's advantage is not computational power; it is the custody of a private key that the rest of the world does not possess. Understanding this demystifies both how signing works and why it is fragile in specific ways.

The signing pipeline has three stages. First, the CA constructs the tbsCertificate — the 'to be signed' portion of the X.509 structure, containing the version, serial number, issuer name, validity, subject name, public key, and extensions. Second, it hashes those exact bytes with a hash function named in the signature algorithm (for example, SHA-256). Third, it applies the private-key operation — RSA signing (PKCS#1 v1.5 or PSS) or ECDSA — to the hash, producing a signature value. The signature is then wrapped in a BIT STRING and placed in the outer certificate alongside a copy of the signature algorithm identifier.

Because every step except the private-key operation is public and reproducible, anyone with the certificate can verify the result. They re-extract the tbsCertificate bytes exactly as they appear in the DER encoding, re-hash them, and check the signature against the issuer's public key. This is why byte-exactness matters so much: if even one byte of the tbsCertificate is altered — a re-encoding that changes a length prefix, a whitespace change in a PEM wrapper that survives into DER — the hash changes and the signature fails. The signature is not a property of 'the certificate' in some abstract sense; it is a property of a precise byte sequence.

You can watch this locally. With OpenSSL you can extract the tbsCertificate from a DER-encoded certificate, hash it, and compare against the signature after decrypting it with the issuer's public key. The commands are fiddly but the principle is simple: the CA's signing key is the only secret in the whole process, and everything else is arithmetic anyone can redo. This is why offline verification works — no network call to the CA is needed, only the issuer's public certificate.

The security consequence is sharp: the entire trust model rests on the CA keeping one private key secret. If that key leaks, an attacker can produce signatures indistinguishable from the CA's own, over any tbsCertificate they like. The math does not care who runs it. That is why HSMs and offline signing ceremonies exist — not because signing is hard, but because the key that makes it meaningful is the single point that must never escape.

## 中文

有一種根深蒂固的直覺，認為憑證簽署帶著某種魔法或遠端性質——彷彿 CA 在某個安全堡壘裡做了普通機器無法複製的事。實際上，這個密碼學運算完全是本地且確定性的：給定相同的輸入位元組、相同的雜湊函式、相同的私鑰，任何機器都會產生相同的簽章。CA 的優勢不在運算能力，而在於它保管著一把全世界都沒有的私鑰。理解這一點，既能揭開簽署的神祕面紗，也能說明它為何在某些特定方面很脆弱。

簽署流程分三個階段。第一，CA 建構 tbsCertificate——X.509 結構中「待簽署」（to be signed）的部分，包含版本、序號、簽發者名稱、有效期間、主體名稱、公鑰與擴充欄位。第二，它用簽章演算法指定的雜湊函式（例如 SHA-256）對這些確切的位元組做雜湊。第三，它對雜湊值施加私鑰運算——RSA 簽署（PKCS#1 v1.5 或 PSS）或 ECDSA——產生簽章值。簽章隨後被包進 BIT STRING，與簽章演算法識別碼的一份副本一起放進外層憑證。

由於除了私鑰運算之外的每一步都是公開且可重現的，任何拿到憑證的人都能驗證結果。他們會依照 DER 編碼中出現的原樣，重新取出 tbsCertificate 位元組，重新雜湊，並用簽發者的公鑰核對簽章。這就是位元組精確性如此重要的原因：只要 tbsCertificate 有任何一個位元組被更動——例如重新編碼改變了長度前綴，或 PEM 外殼的空白變動一路影響到 DER——雜湊就變了，簽章就失效。簽章不是某種抽象意義上「這張憑證」的屬性；它是某個精確位元組序列的屬性。

你可以在本地觀察這件事。用 OpenSSL 可以從 DER 編碼的憑證中取出 tbsCertificate、對它雜湊，再用簽發者公鑰解開簽章後互相比對。指令有點繁瑣，但原理很簡單：整個流程中唯一的祕密就是 CA 的簽署金鑰，其餘全是任何人都能重做的算術。這正是離線驗證可行的原因——不需要向 CA 發出任何網路請求，只需要簽發者的公開憑證。

安全上的後果非常尖銳：整個信任模型建立在 CA 守住一把私鑰之上。若那把金鑰外洩，攻擊者就能對任何它想要的 tbsCertificate 產生與 CA 本身無法區分的簽章。數學不在乎是誰在跑它。這就是 HSM 與離線簽署儀式存在的原因——不是因為簽署很難，而是因為讓簽署有意義的那把金鑰，是絕對不能外流的那個單點。

## Key Takeaway

Signing is deterministic local arithmetic over exact bytes, so anyone can re-run the verification — which means the CA's only real secret is the private key itself.

## Related Concepts
- TBS Certificate
- Offline Verification

## Diagram
```mermaid
flowchart TD
    A[CA builds tbsCertificate bytes] --> B[CA hashes exact bytes]
    B --> C[CA applies private key operation]
    C --> D[Signature placed in certificate]
    D --> E[Verifier extracts tbsCertificate bytes]
    E --> F[Verifier rehashes bytes]
    F --> G[Verifier checks signature with public key]
    G --> H[Match confirms integrity]
    D --> G
```
