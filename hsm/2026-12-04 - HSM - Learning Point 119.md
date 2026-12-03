---
title: "2026-12-04 - HSM - Learning Point 119"
tags:
  - learning
  - hsm
created: 2026-12-04
---

# Post-Quantum Migration: The Vault That Must Outlive Its Algorithms

## English

An HSM is usually bought to last a decade or more, and keys generated inside it may be expected to protect data for twenty years. That lifespan creates a quiet problem: the algorithms the vault was certified for at purchase may be obsolete long before the hardware is retired. Post-quantum cryptography (PQC) sharpens this dramatically. Shor's algorithm, run on a sufficiently large quantum computer, breaks RSA and elliptic-curve cryptography outright, and Grover's algorithm halves the effective security of symmetric keys. Standards bodies have responded with new schemes — ML-KEM (formerly Kyber) for key encapsulation and ML-DSA (formerly Dilithium) for signatures, standardised by NIST in 2024 — but an HSM only implements what its firmware implements, and firmware can only be updated within the cryptographic boundary if the vendor supports it and the module can be re-certified.

The practical consequence is that algorithm agility becomes a procurement question, not just a coding question. When you evaluate an HSM, ask not only 'does it do RSA-2048 and ECDSA P-256?' but 'what is the vendor's documented path for adding new mechanisms, and does that path require a new FIPS validation?' A FIPS 140-3 certificate is tied to a specific firmware version and a specific list of approved algorithms. Adding ML-DSA may mean a new certificate, which may mean new hardware or a field-loadable firmware image that itself must be validated. During that gap, you cannot simply 'turn on' PQC on your existing vault.

There is also a hybrid-mode problem. Most guidance for the transition recommends hybrid schemes: run a classical algorithm and a post-quantum algorithm together, and require both to verify. That means the HSM must support both mechanisms on the same key material or in the same operation, and must do so without leaking timing information that distinguishes which half failed. Some HSMs expose hybrid constructions natively; others force you to compose them at the application layer, which moves trust back outside the boundary.

Finally, consider the 'harvest now, decrypt later' threat. An adversary recording your TLS traffic today may decrypt it once a quantum computer exists. If your HSM protects long-lived confidentiality keys, the migration clock started years ago — the data you encrypt now must remain secret against an attacker who will have PQC-breaking capability in the future. This is why some organisations are already rotating to hybrid key exchange for anything with a multi-decade secrecy requirement, even though the quantum threat is not yet practical.

The lesson is that an HSM is not a permanent answer to a cryptographic question; it is a device that freezes a particular set of answers at a particular moment. Designing for cryptographic agility means assuming the vault will need to learn new tricks, and choosing vendors and architectures that make that learning possible without starting over.

## 中文

HSM 通常一買就用十年以上，而它內部產生的金鑰，可能被期望保護資料二十年。這個壽命帶來一個隱憂：採購時透過認證的演演算法，可能在硬體退役之前就已經過時。後量子密碼學（PQC）把這個問題尖銳化。Shor 演演算法在足夠大的量子電腦上，能徹底破解 RSA 與橢圓曲線密碼學；Grover 演演算法則把對稱金鑰的有效安全強度減半。標準機構已相繼推出新方案——用於金鑰封裝的 ML-KEM（前稱 Kyber）與用於簽章的 ML-DSA（前稱 Dilithium），並於 2024 年由 NIST 標準化——但 HSM 只實作其韌體所實作的東西，而韌體能否在密碼邊界內更新，取決於廠商是否支援，以及模組能否重新認證。

實際後果是：演演算法敏捷性成為採購問題，而不只是寫程式的問題。評估 HSM 時，不要只問「它支不支援 RSA-2048 和 ECDSA P-256？」，而要問「廠商新增機制有什麼明文路徑？該路徑是否需要新的 FIPS 認證？」FIPS 140-3 證書繫結特定韌體版本與特定核准演演算法清單。加入 ML-DSA 可能意味著新證書，也可能意味著新硬體，或一個本身必須透過驗證、可現場載入的韌體映像。在這段空窗期，你無法在現有金庫上「直接開啟」PQC。

還有混合模式的問題。過渡期的大多數指引建議混合方案：同時跑古典演演算法與後量子演演算法，兩者都透過才算驗證成功。這意味著 HSM 必須在同一批金鑰材料或同一次操作中支援兩種機制，而且不能洩漏可區分哪一半失敗的時序資訊。有些 HSM 原生提供混合構造；有些則迫使你在應用層自行組合，這就把信任推回邊界之外。

最後要考慮「先收割、後解密」的威脅。今天錄下你 TLS 流量的對手，可能在量子電腦出現後才解密。如果你的 HSM 保護的是長期機密性金鑰，遷移的時鐘早在幾年前就開始走了——你現在加密的資料，必須對一個未來擁有破解 PQC 能力的對手仍然保密。這就是為什麼有些機構已經對任何需要數十年保密的東西，改用混合金鑰交換，即使量子威脅尚未成真。

教訓是：HSM 不是對密碼學問題的永久答案；它是一臺在某個時刻凍結了某一組答案的裝置。為密碼學敏捷性而設計，意味著假設金庫終將需要學會新把戲，並選擇能讓這種學習成真、而不必從頭來過的廠商與架構。

## Key Takeaway

An HSM freezes a set of algorithms at a point in time, so post-quantum readiness is a procurement and firmware-path question as much as a cryptographic one.

## Related Concepts
- Post-quantum cryptography
- Cryptographic agility

## Diagram
```mermaid
flowchart TD
    A[HSM Purchased] --> B[Firmware Certified]
    B --> C[Algorithms Fixed]
    C --> D[Quantum Threat Grows]
    D --> E[RSA and ECC Broken]
    E --> F[PQC Needed]
    F --> G[Firmware Update Required]
    G --> H[Recertification Gap]
```
