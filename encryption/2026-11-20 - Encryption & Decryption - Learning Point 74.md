---
title: "2026-11-20 - Encryption & Decryption - Learning Point 74"
tags:
  - learning
  - encryption
created: 2026-11-20
---

# Constant-Time Thinking: Why 'Correct Output' Is Not Enough

## English

When you write a decrypt function, the obvious goal is that it returns the right plaintext. But a cryptographic implementation can be perfectly correct and still leak the key, because the time it takes to run, the memory it touches, and the branches it takes can all depend on secret data. This is the world of side channels: information that escapes not through the ciphertext but through the physical behaviour of the machine running the code.

A classic example is comparing a computed authentication tag to the received one. A naive loop that returns as soon as two bytes differ runs longer when the first byte matches than when it does not. An attacker who can measure timing thousands of times can recover the tag byte by byte — this is a timing attack, and it is why tag comparison must be done in constant time (comparing every byte, accumulating the difference, and checking only at the end). The same reasoning applies to comparing passwords, MACs, and any secret value.

Constant-time programming is broader than a single comparison. Table lookups indexed by secret data can leak through cache behaviour, because the memory addresses touched depend on the secret — this is a cache-timing attack, and it is why AES implementations sometimes use bitslicing or hardware instructions rather than S-box lookups. Branches on secret data (`if secret_byte > 128`) leak through branch prediction and timing. Even multiplication can be data-dependent on some CPUs. The defensive mindset is to write code whose control flow and memory access patterns depend only on public values, never on keys or plaintext.

You do not have to write constant-time code from scratch. Mature libraries provide primitives that are already constant-time, and higher-level languages and platforms increasingly offer constant-time comparison helpers. The practical advice is: use vetted library functions for key comparison, tag verification, and modular exponentiation; avoid reimplementing cryptographic primitives; and treat any `==` on a secret as a red flag in code review.

Finally, constant-time thinking is a reminder that cryptography lives inside a physical system. The math can be proven secure under an abstract model, but the implementation runs on a CPU with caches, branch predictors, and power supplies. Real attacks — timing, cache, power analysis, and fault injection — exploit exactly this gap. The lesson is that security is a property of the whole stack, not just the algorithm on paper.

## 中文

當你寫一個解密函式，明顯嘅目標係返回正確嘅明文。但一個密碼學實作可以完全正確，卻仍然洩露金鑰，因為佢執行所需嘅時間、接觸嘅記憶體，同埋走嘅分支，都可能取決於秘密資料。呢個就係側通道嘅世界：資訊唔係透過密文洩露，而係透過執行程式碼嘅機器嘅物理行為洩露。

一個經典例子係將計算出嚟嘅認證標籤同收到嘅標籤做比較。一個天真嘅迴圈，一見到兩個位元組唔同就即刻返回，當第一個位元組吻合嗰陣會行得耐過唔吻合嗰陣。一個可以測量數千次時間嘅攻擊者，就可以逐個位元組還原標籤——呢個就係時間攻擊，亦係點解標籤比較必須用恆定時間做（比較每一個位元組、累積差異，最後才檢查）。同樣嘅推理適用於比較密碼、MAC，同任何秘密值。

恆定時間程式設計比單一比較更廣泛。用秘密資料做索引嘅表格查詢可以透過快取行為洩露，因為接觸到嘅記憶體位址取決於秘密——呢個就係快取時間攻擊，亦係點解 AES 實作有時會用位元切片或者硬體指令，而唔用 S-box 查表。基於秘密資料嘅分支（`if secret_byte > 128`）會透過分支預測同時間洩露。甚至乘法喺某些 CPU 上都可以取決於資料。防禦心態係：寫出控制流同記憶體存取模式只取決於公開值、永遠唔取決於金鑰或明文嘅程式碼。

你唔需要由零開始寫恆定時間程式碼。成熟嘅函式庫提供本身已經係恆定時間嘅原語，而高階語言同平臺亦越嚟越多提供恆定時間比較輔助函式。實用建議係：金鑰比較、標籤驗證同模冪運算要用經過審查嘅函式庫函式；避免自己重新實作密碼學原語；並喺程式碼審查入面，將任何對秘密值用 `==` 視為紅旗。

最後，恆定時間思維提醒我哋，密碼學係活在一個物理系統入面。數學可以喺抽象模型下證明安全，但實作係跑喺有快取、分支預測器同電源嘅 CPU 上面。真實攻擊——時間、快取、功耗分析同故障注入——正正就係利用呢個落差。教訓係：安全係整個堆疊嘅屬性，唔單止係紙上嘅演演算法。

## Key Takeaway

A cryptosystem can be mathematically sound yet leak secrets through timing and cache behaviour, so constant-time implementation is part of the security contract.

## Related Concepts
- Side-channel attacks
- Timing attacks

## Diagram
```mermaid
flowchart TD
    A[Secret Data] --> B[Branch on Secret]
    A --> C[Memory Lookup by Secret]
    A --> D[Computation Time Varies]
    B --> E[Timing Leak]
    C --> F[Cache Leak]
    D --> E
    E --> G[Attacker Measures]
    F --> G
    G --> H[Secret Recovered]
```
