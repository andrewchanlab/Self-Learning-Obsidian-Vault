---
title: "2026-12-15 - HSM - Learning Point 152"
tags:
  - learning
  - hsm
created: 2026-12-15
---

# Precomputation, Blinding, and the Arithmetic Behind a Vault's Speed

## English

An HSM is often described as slow, but the slowness is not uniform: it depends heavily on which arithmetic the operation forces the device to perform. RSA signing with a 2048-bit key requires a modular exponentiation with a private exponent, which is thousands of modular multiplications; ECDSA over P-256 requires a scalar multiplication over a 256-bit prime field, typically an order of magnitude or two cheaper. For RSA, verifying is cheap because the public exponent is small (65537 is the classic choice). That asymmetry is specific to RSA though — in ECDSA, signing performs one scalar multiplication while verification performs two, so verification is actually the more expensive operation. Either way the vault's workload is dominated by private-key operations and is therefore hard to accelerate by simply adding cores.

Inside the boundary, real implementations lean on a bag of tricks that a naive software library rarely bothers with. Fixed-base precomputation for elliptic curves stores tables of precomputed multiples of the base point so that a scalar multiplication becomes mostly table lookups plus a handful of additions. For RSA, the Chinese Remainder Theorem lets the device work modulo p and modulo q separately and recombine, roughly quadrupling throughput at the cost of needing the CRT parameters stored alongside the key. Windowed exponentiation and Montgomery multiplication reduce the per-step cost of modular arithmetic, and hardware multipliers or dedicated big-integer pipelines do the rest.

All of this creates a side-channel problem that the vault must actively manage. Variable-time algorithms leak the secret exponent through timing, cache behaviour, or power draw, so production HSMs use constant-time implementations, often combined with blinding: multiply the input by a random value, exponentiate, then remove the blinding factor. Blinding turns a deterministic function into a randomised one, which defeats differential power analysis and fault attacks that rely on repeatable intermediate values. The cost is real — blinding adds a few percent overhead and consumes entropy — but it is the price of making the device's timing independent of the key.

This explains a practical puzzle: two HSMs with identical clock speeds can differ by five to ten times in signing throughput, and a mechanism that is fast on one vendor's device may be slow on another's. Vendors also expose precomputed key handles, where the first use of a key triggers setup work and subsequent uses are cheaper, which is why benchmarks that measure a single operation mislead. When you size a vault, measure the actual mechanism and key type you will use, at steady state, with the concurrency your application will generate.

The takeaway for architecture is that HSM performance is a property of the algorithm-key-mechanism triple, not of the box. Designing around this means preferring cheaper primitives where the security argument allows (ECDSA or EdDSA over RSA where protocol compatibility permits), amortising expensive operations across many messages (signing a hash of a batch rather than each item), and treating the vault's asymmetric throughput as a scarce, non-elastic resource that shapes your whole system design.

## 中文

HSM 常被形容為「慢」，但這種慢並不平均：它高度取決於該操作迫使裝置執行哪種算術運算。以 2048 位元 RSA 私鑰簽章，需要一次以私密指數進行的模冪運算，涉及數千次模乘；而 P-256 上的 ECDSA 則是在 256 位元質數體上做純量乘法，成本通常低一到兩個數量級。就 RSA 而言驗證很便宜，因為公開指數很小（65537 是經典選擇）。但這種不對稱是 RSA 專有的——在 ECDSA 裡，簽章做一次純量乘法，驗證卻要做兩次，所以驗證其實是更昂貴的一邊。無論如何，金庫的工作負載都由私鑰運算主導，因此單靠增加核心數很難加速。

在邊界之內，真實的實作會倚賴一堆樸素的軟體函式庫很少費心去做的技巧。橢圓曲線的固定基底預先計算，會儲存基底點倍數的預計算表，讓純量乘法大部分變成查表加上少量加法。對 RSA 而言，中國餘數定理讓裝置分別對 p 與 q 取模運算再合併，吞吐量約可提升四倍，代價是必須把 CRT 引數與金鑰一併儲存。視窗化指數運算與 Montgomery 乘法降低每步模運算的成本，硬體乘法器或專用大整數管線則負責其餘部分。

這些技巧同時製造了金庫必須主動處理的旁通道問題。變動時間的演演算法會透過時間、快取行為或功耗洩漏秘密指數，因此量產 HSM 使用常數時間實作，並常搭配盲化：把輸入乘上一個隨機值，做指數運算，再移除盲化因子。盲化把確定性函式變成隨機化函式，可抵禦差分功率分析，以及依賴可重複中間值的故障攻擊。代價確實存在——盲化增加數個百分點的開銷並消耗熵——但這是讓裝置的時間行為與金鑰無關所必須付出的價錢。

這解釋了一個實際的困惑：時鐘速度相同的兩臺 HSM，簽章吞吐量可以相差五到十倍，而在某家廠商裝置上很快的機制，在另一家上可能很慢。廠商也會提供預先計算的金鑰控制代碼：某把金鑰首次使用時觸發設定工作，之後的使用就比較便宜；這就是為何只量測單次操作的基準測試會誤導人。要為金庫定容量，就該量測你實際會用的機制與金鑰型別、在穩態下、以應用程式會產生的並行度來測。

對架構設計而言，重點是：HSM 的效能是「演演算法—金鑰—機制」三者的屬性，而不是機箱的屬性。圍繞這一點設計，意味著在安全論證允許時偏好較便宜的原始運算（在協定相容性許可下，用 ECDSA 或 EdDSA 取代 RSA）、把昂貴運算攤提到多個訊息上（對一批資料的雜湊簽章，而非逐項簽章），並把金庫的非對稱吞吐量視為一種稀缺、無法彈性擴充的資源，它會形塑你整個系統的設計。

## Key Takeaway

HSM throughput is determined by the algorithm-key-mechanism triple and the constant-time hardening around it, so capacity planning must benchmark the exact private-key operation you will run rather than the device's headline numbers.

## Related Concepts
- Constant-time cryptography and blinding
- Asymmetric vs symmetric throughput in HSMs

## Diagram
```mermaid
flowchart TD
    A[Private Key Operation] --> B[Expensive Secret Arithmetic]
    B --> C[Precomputation Tables]
    B --> D[CRT and Montgomery]
    B --> E[Side Channel Risk]
    E --> F[Constant Time Code]
    E --> G[Blinding Randomization]
    C --> H[Faster Vault Throughput]
    D --> H
    F --> H
    G --> H
```
