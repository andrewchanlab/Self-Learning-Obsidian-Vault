---
title: "2026-12-10 - Encryption & Decryption - Learning Point 137"
tags:
  - learning
  - encryption
created: 2026-12-10
---

# Quantum Key Distribution: Using Physics Instead of Math to Share Secrets

## English

Every encryption scheme you have studied so far derives its security from a mathematical assumption: factoring is hard, discrete logarithms are hard, AES resists cryptanalysis. Quantum key distribution (QKD) takes a completely different approach. Instead of relying on the difficulty of a computation, it relies on the laws of quantum mechanics to make eavesdropping physically detectable. The most famous protocol is BB84, published by Bennett and Brassard in 1984. QKD does not encrypt the message itself; it distributes a symmetric key that you then use with a conventional cipher like AES or the one-time pad. In that sense, QKD is a solution to the key distribution problem, not to encryption.

BB84 works by encoding each bit of the key into the polarization of a single photon, using one of two bases: rectilinear (vertical/horizontal) or diagonal (45°/135°). The sender (traditionally called Alice) chooses a random bit and a random basis for each photon. The receiver (Bob) measures each photon in a randomly chosen basis. If Bob happens to pick the same basis Alice used, he recovers the correct bit; if not, his result is random. Alice and Bob then publicly compare which bases they used (not the bits themselves), keep only the positions where the bases matched, and end up with a shared string called the sifted key.

The security comes from the no-cloning theorem, a fundamental result in quantum mechanics stating that it is impossible to make an exact copy of an unknown quantum state. An eavesdropper (Eve) who intercepts a photon cannot copy it and pass it on undamaged. She must measure it, and measuring in the wrong basis disturbs the photon's state. Alice and Bob can detect this by sacrificing a random subset of their sifted key, publicly comparing those bits, and estimating the error rate. If the error rate is above a threshold (roughly 11% for BB84), they abort and try again. If it is below, they run error correction and privacy amplification to distill a shorter but provably secret key.

So why is QKD not everywhere? First, it requires specialized hardware: single-photon sources, sensitive detectors, and a dedicated optical channel (usually fiber, sometimes free-space). Second, distance is limited by loss in the fiber and by detector noise; without quantum repeaters (still an active research area), practical ranges are on the order of hundreds of kilometers. Third, and most importantly, QKD only protects the key distribution step. It authenticates Alice and Bob using a pre-shared secret, so it does not eliminate the need for classical cryptography, and it does nothing about endpoint compromise: if the attacker controls Alice's or Bob's device, the key is exposed regardless of quantum physics.

QKD is often confused with post-quantum cryptography (PQC), but they are opposites in approach. PQC is classical software running on classical computers, designed to resist attacks by quantum computers (for example, lattice-based schemes like ML-KEM, standardized by NIST). QKD is quantum hardware designed to detect eavesdropping in real time. A quantum computer breaks PQC's classical algorithms only in the sense that it might break the underlying math; a quantum computer does not break QKD, because QKD's security is physical, not computational. Both are legitimate responses to the quantum threat, and they address different parts of the problem.

## 中文

你目前為止學過的每一種加密方案，其安全性都來自某個數學假設：分解質因數很難、離散對數很難、AES 能抵抗密碼分析。量子金鑰分發（quantum key distribution，簡稱 QKD）採取了完全不同的路徑。它不依賴某個計算的困難度，而是依賴量子力學定律，讓竊聽在物理上可被偵測。最著名的協定是 BB84，由 Bennett 與 Brassard 於 1984 年發表。QKD 並不加密訊息本身；它分發一把對稱金鑰，你之後再用 AES 或一次性密碼本這類傳統密碼來使用。從這個意義上說，QKD 是金鑰分發問題的解法，而不是加密的解法。

BB84 的運作方式，是把金鑰的每個位元編碼到單一光子的偏振上，使用兩種基底之一：直角基底（垂直／水平）或對角基底（45°／135°）。傳送方（傳統上稱為 Alice）為每個光子隨機選擇一個位元和一個基底。接收方（Bob）用隨機選擇的基底量測每個光子。如果 Bob 剛好選到和 Alice 相同的基底，他就得到正確的位元；若否，他的結果就是隨機的。Alice 與 Bob 接著公開比較他們用了哪些基底（而不是位元本身），只保留基底相符的位置，最後得到一段共享字串，稱為篩選後金鑰（sifted key）。

安全性來自不可複製定理（no-cloning theorem），這是量子力學的一個基本結果，指出不可能對一個未知的量子態做出精確複本。攔截光子的竊聽者（Eve）無法複製它再原封不動送出去。她必須量測它，而在錯誤的基底上量測會擾動光子的狀態。Alice 與 Bob 可以犧牲篩選後金鑰的一個隨機子集，公開比較那些位元，估計錯誤率，來偵測這件事。如果錯誤率高於某個門檻（BB84 大約是 11%），他們就中止並重試。如果低於門檻，他們就執行錯誤更正與隱私放大，萃取出更短但可證明為秘密的金鑰。

那為什麼 QKD 沒有普及？第一，它需要專門硬體：單光子源、靈敏的偵測器，以及專用的光學通道（通常是光纖，有時是自由空間）。第二，距離受光纖損耗與偵測器雜訊限制；在沒有量子中繼器（仍是活躍的研究領域）的情況下，實際距離大約在數百公里量級。第三，也是最重要的，QKD 只保護金鑰分發這一步。它使用預先共享的秘密來驗證 Alice 與 Bob，所以並沒有消除對古典密碼學的需求，而且它對端點被入侵毫無幫助：如果攻擊者控制了 Alice 或 Bob 的裝置，無論量子物理如何，金鑰都會曝光。

QKD 常被和後量子密碼學（post-quantum cryptography，簡稱 PQC）搞混，但兩者的取徑正好相反。PQC 是在古典電腦上執行的古典軟體，設計用來抵抗量子電腦的攻擊（例如 NIST 標準化的 ML-KEM 這類基於格的方案）。QKD 則是量子硬體，設計用來即時偵測竊聽。量子電腦只在一種意義上能破解 PQC 的古典演演算法，也就是它可能破解底層的數學；量子電腦不會破解 QKD，因為 QKD 的安全性來自物理，而非計算。兩者都是對量子威脅的合理回應，而且處理的是問題的不同部分。

## Key Takeaway

QKD replaces mathematical hardness with quantum physics to make eavesdropping detectable, but it only solves key distribution, requires specialized hardware, and does nothing about compromised endpoints.

## Related Concepts
- No-cloning theorem
- Post-quantum cryptography

## Diagram
```mermaid
flowchart TD
    A[Alice picks random bit and basis] --> B[Encode bit in photon polarization]
    B --> C[Send photon to Bob]
    C --> D[Bob measures in random basis]
    D --> E[Compare bases publicly]
    E --> F[Keep matching positions as sifted key]
    F --> G[Test sample bits for errors]
    G --> H[Eavesdropping detected by disturbance]
```
