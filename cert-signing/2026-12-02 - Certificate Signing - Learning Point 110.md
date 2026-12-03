---
title: "2026-12-02 - Certificate Signing - Learning Point 110"
tags:
  - learning
  - cert-signing
created: 2026-12-02
---

# Signing Is Deterministic but Not Reproducible: Why the Same Input Yields Different Bytes

## English

It is tempting to think that if you hand a CA the same CSR twice, you will get the same certificate twice. You will not. The signature over the TBS bytes is deterministic only if the signature algorithm is deterministic — and most modern algorithms are not. RSA with PKCS#1 v1.5 padding is deterministic: same key, same TBS bytes, same signature every time. RSA-PSS and ECDSA are randomised: they mix in fresh randomness (a nonce, or a salt) on every signing operation, so two signatures over identical TBS bytes will differ byte-for-byte while both verifying correctly.

This matters because people sometimes try to prove that a certificate was issued at a particular time by comparing its signature to one they computed themselves. That only works for deterministic algorithms, and even then only if every byte of the TBS matches exactly. In practice, the serial number and validity dates will differ between two issuances, so the TBS bytes differ anyway. The signature is a proof of authorship, not a proof of identity of the input — two different inputs can legitimately produce the same author.

There is a security reason for randomisation. Deterministic ECDSA with a reused nonce leaks the private key: if the same nonce k is used to sign two different messages, anyone who sees both signatures can recover the key with simple algebra. This is not hypothetical — it has happened in real products. Randomised signing (or deterministic-nonce schemes like RFC 6979, which derive the nonce from the message and key) avoids the trap. RSA-PSS similarly uses a random salt to make signatures non-reproducible, which hardens certain attack classes.

For the person debugging a certificate, the lesson is practical: do not treat a signature as a fingerprint. If you need to identify a certificate uniquely, use the serial number, the SHA-256 fingerprint of the DER bytes, or the SPKI hash — not the signature. And if you are writing a test that compares signatures across runs, expect it to fail for ECDSA and RSA-PSS, and pass only for RSA with PKCS#1 v1.5 padding. The signature guarantees authenticity; it does not guarantee reproducibility.

## 中文

人們很容易以為：如果你把同一份 CSR 交給 CA 兩次，就會拿到兩張相同的憑證。事實不然。對 TBS 位元組的簽章只有在簽章演算法具決定性時才具決定性——而多數現代演算法並不具決定性。使用 PKCS#1 v1.5 填充的 RSA 是具決定性的：同一把金鑰、同樣的 TBS 位元組，每次都得到同樣的簽章。RSA-PSS 與 ECDSA 則是隨機化的：它們在每次簽署操作中混入新的隨機性（nonce 或 salt），所以對相同 TBS 位元組的兩個簽章會逐位元組不同，卻都驗證正確。

這很重要，因為人們有時會試圖用「把自己算出的簽章與憑證上的簽章比對」來證明憑證是在某個時間點簽發的。這只在演算法具決定性時才行得通，而且即便如此，還得 TBS 的每個位元組都完全一致。實務上，兩次簽發之間的序號與有效期限會不同，所以 TBS 位元組本來就不一樣。簽章是作者身分的證明，不是輸入身分的證明——兩個不同的輸入可以合法地出自同一位作者。

隨機化有其安全理由。具決定性的 ECDSA 若重複使用 nonce 就會洩漏私鑰：若同一個 nonce k 被用來簽署兩個不同的訊息，任何看到這兩個簽章的人都能用簡單的代數還原金鑰。這不是假設——真實產品中發生過。隨機化簽署（或像 RFC 6979 那樣從訊息與金鑰推導 nonce 的決定性 nonce 方案）可避開這個陷阱。RSA-PSS 同樣使用隨機 salt 讓簽章不可重現，藉此強化對某些攻擊類別的抵抗力。

對除錯憑證的人來說，教訓很實際：不要把簽章當成指紋。如果你需要唯一識別一張憑證，請用序號、DER 位元組的 SHA-256 指紋，或 SPKI 雜湊——而不是簽章。而如果你在寫測試、要比對跨次執行的簽章，請預期它在 ECDSA 與 RSA-PSS 下會失敗，只有在使用 PKCS#1 v1.5 填充的 RSA 下才會通過。簽章保證真實性；它不保證可重現性。

## Key Takeaway

ECDSA and RSA-PSS signatures are randomised, so identical TBS bytes yield different signatures — never treat a signature as a certificate fingerprint.

## Related Concepts
- ECDSA nonce reuse
- RSA-PSS

## Diagram
```mermaid
flowchart TD
    A[Same CSR twice] --> B[CA builds TBS bytes]
    B --> C{Signature algorithm}
    C -->|Deterministic| D[RSA PKCS1 v1.5]
    C -->|Randomised| E[RSA PSS or ECDSA]
    D --> F[Same signature bytes]
    E --> G[Fresh nonce or salt]
    G --> H[Different signature bytes]
    F --> I[Both verify correctly]
    H --> I
```
