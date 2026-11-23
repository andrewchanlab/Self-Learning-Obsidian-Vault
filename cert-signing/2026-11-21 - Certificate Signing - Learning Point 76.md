---
title: "2026-11-21 - Certificate Signing - Learning Point 76"
tags:
  - learning
  - cert-signing
created: 2026-11-21
---

# Signing Algorithms as a Moving Target: Why a Certificate's Signature Can Become a Liability

## English

The signature algorithm field inside a certificate is not a permanent label; it is a snapshot of what was considered safe when the certificate was issued. A certificate signed with SHA-1 was perfectly respectable in 2010 and is now rejected outright by modern browsers, regardless of whether the certificate is still within its validity window. This is because collision resistance of hash functions degrades over time as compute power grows and cryptanalysis advances. SHA-1 collisions were demonstrated in practice, so the CA/Browser Forum and browser vendors phased out SHA-1 signatures for publicly trusted certificates. The certificate itself did not change; the world's judgement about its signature did. This is a crucial point: a signature's acceptability is a social and temporal property, not a mathematical constant.

This creates an operational trap. If you have an internal CA that signs with an older algorithm, and you upgrade your clients to a newer TLS library, the clients may start rejecting certificates that were fine yesterday. The failure looks like a trust problem but is actually a signature-algorithm policy problem. Similarly, if your CA uses RSA-1024 keys, modern clients may refuse to build a chain through it even if the leaf certificate uses RSA-2048. The chain is only as strong as its weakest signature. This is why key rotation for CAs is not optional hygiene but a hard requirement: the CA's own key and algorithm must be upgraded on a schedule that anticipates client policy changes, not one that reacts to them.

There is also the question of what the algorithm OID actually selects. A signature algorithm identifier like sha256WithRSAEncryption tells the verifier two things: hash the TBS with SHA-256, then apply RSA PKCS#1 v1.5 padding and the RSA private-key operation. If a client does not implement that exact combination, verification fails. Newer schemes like RSASSA-PSS and ECDSA have different OIDs and different parameter requirements (PSS needs salt length and mask generation function parameters; ECDSA needs a curve). A certificate signed with an algorithm the client does not support is, from that client's perspective, unsigned. This is why algorithm agility — the ability to issue with different algorithms without changing your infrastructure — is a design goal for any serious CA.

Finally, consider the post-quantum horizon. RSA and ECDSA signatures are believed to be vulnerable to a sufficiently large quantum computer running Shor's algorithm. The industry is already standardising post-quantum signature schemes, and the migration will be long because it touches trust stores, HSMs, and client libraries simultaneously. The practical lesson for now is simpler: treat the signature algorithm as a configuration item with a lifecycle, log what algorithm each certificate uses, and have a plan to re-issue before clients stop accepting the old one. A signature that verifies today is not a signature that will verify in five years.

## 中文

憑證內的簽章演算法欄位不是一個永久標籤，而是簽發當時被認為安全之演算法的快照。一張用 SHA-1 簽署的憑證在 2010 年是體面的，如今卻被現代瀏覽器直接拒絕，無論該憑證是否仍在有效期內。這是因為雜湊函數的抗碰撞性會隨運算能力增長與密碼分析進步而隨時間衰減。SHA-1 碰撞已在實踐中被展示，因此 CA/Browser Forum 與瀏覽器廠商分階段淘汰了公開信任憑證的 SHA-1 簽章。憑證本身沒有改變；改變的是世界對其簽章的判斷。這是一個關鍵點：簽章的可接受性是一種社會性與時間性的屬性，而不是數學常數。

這造成一個運維陷阱。如果你有一個內部 CA 用較舊的演算法簽署，而你將客戶端升級到較新的 TLS 函式庫，客戶端可能開始拒絕昨天還好好的憑證。故障看起來像信任問題，實際上是簽章演算法政策問題。同樣地，如果你的 CA 使用 RSA-1024 金鑰，現代客戶端可能拒絕透過它建構憑證鏈，即使葉憑證使用 RSA-2048。一條鏈的強度只等於其最弱的一環簽章。這就是為何 CA 的金鑰輪換不是可選的衛生習慣，而是硬性要求：CA 自身的金鑰與演算法必須按照能預見客戶端政策變化的時間表升級，而不是被動反應。

還有一個問題是演算法 OID 實際選擇了什麼。像 sha256WithRSAEncryption 這樣的簽章演算法識別碼告訴驗證者兩件事：用 SHA-256 雜湊 TBS，然後套用 RSA PKCS#1 v1.5 填充與 RSA 私鑰運算。如果客戶端沒有實作那個確切的組合，驗證就會失敗。較新的方案如 RSASSA-PSS 與 ECDSA 有不同的 OID 與不同的參數要求（PSS 需要鹽長度與遮罩生成函數參數；ECDSA 需要曲線）。用客戶端不支援的演算法簽署的憑證，從該客戶端的角度看，等於未簽署。這就是為何演算法敏捷性——在不改變基礎設施的情況下用不同演算法簽發的能力——是任何嚴肅 CA 的設計目標。

最後，考慮後量子時代的地平線。一般相信 RSA 與 ECDSA 簽章在足夠大的量子電腦執行 Shor 演算法時會受到威脅。業界已在標準化後量子簽章方案，而遷移將會漫長，因為它同時牽涉信任儲存、HSM 與客戶端函式庫。目前實用的教訓更簡單：把簽章演算法當作有生命週期的配置項目，記錄每張憑證使用什麼演算法，並在客戶端停止接受舊演算法之前有重新簽發的計劃。今天驗證通過的簽章，不是五年後仍會驗證通過的簽章。

## Key Takeaway

A signature algorithm is a dated policy choice, not a permanent property — certificates must be re-issued when clients stop trusting the math, even if nothing about the certificate itself changed.

## Related Concepts
- Algorithm agility and CA key rotation
- Post-quantum signature migration

## Diagram
```mermaid
flowchart TD
    A[Certificate Issued] --> B[Signature Algorithm Chosen]
    B --> C[Hash Plus Key Scheme]
    C --> D[Trusted At Issue Time]
    D --> E[Compute Power Grows]
    E --> F[Collisions Become Feasible]
    F --> G[Policy Rejects Algorithm]
    G --> H[Certificate Now Untrusted]
```
