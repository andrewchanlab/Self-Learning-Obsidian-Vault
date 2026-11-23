---
title: "2026-11-21 - Encryption & Decryption - Learning Point 76"
tags:
  - learning
  - encryption
created: 2026-11-21
---

# The Cost of a Guess: Measuring Security in Attacker Effort, Not Bits

## English

When someone says 'AES-128 gives you 128 bits of security', they are not saying the key is 128 characters long or that the cipher does 128 operations. They are making a claim about work: the best known attack requires roughly 2^128 operations. That number is a unit of attacker effort, and understanding what it means in real terms is the single most useful skill for judging whether a cryptographic system is actually safe.

Compare 2^128 to physical quantities. A modern CPU core might do on the order of a billion (2^30) simple operations per second. A large attacker with a million cores (2^20) therefore does about 2^50 operations per second. To reach 2^128 you need 2^78 seconds, which is vastly more than the age of the universe (roughly 2^58 seconds). Even a hypothetical attacker with a trillion cores and a thousandfold speed advantage barely dents the exponent. This is why 128-bit symmetric keys are considered plenty: the gap between 'feasible' and '2^128' is not a factor of two, it is a factor of 2^70.

The reason this matters is that security levels are not the same as key lengths across algorithm families. A 256-bit elliptic curve key and a 3072-bit RSA key both target roughly 128 bits of security — but the numbers 256 and 3072 tell you nothing on their own. Always ask 'what is the security level?' rather than 'how many bits is the key?' — the key length is an implementation detail, the security level is the promise.

There is also a qualitative dimension: not all 2^128 operations are equal. A brute-force search over a symmetric key is trivially parallelisable, so the attacker's cost scales linearly with hardware. A discrete-logarithm attack on a well-chosen elliptic curve is not, which is part of why ECC is attractive. Conversely, if an attack has a memory requirement of 2^64 bytes, that is not 2^64 operations — it is a wall no attacker can climb, because no machine on Earth has that much memory. Attack cost is a multi-dimensional quantity: time, memory, hardware, and money.

Finally, remember that security levels decay. Grover's algorithm, running on a sufficiently large quantum computer, would roughly halve the effective security level of a symmetric cipher — 128 bits becomes about 64 bits of quantum security, which is why some organisations are already moving to 256-bit symmetric keys for long-lived secrets. You do not need to panic, but you do need to understand that '128 bits' is not a fixed fact about the universe; it is a statement about the best attack anyone currently knows.

## 中文

當有人說「AES-128 提供 128 位元的安全性」，他們不是說金鑰有 128 個字元長，也不是說這個密碼會做 128 次運算。他們是在對「工作量」作出宣告：目前已知最好的攻擊，大約需要 2^128 次運算。這個數字是攻擊者努力程度的單位，而理解它在現實中代表什麼，就是判斷一個密碼系統是否真正安全的最有用技能。

把 2^128 拿去跟物理量比較。一個現代 CPU 核心每秒可能做到十億次（2^30）簡單運算。一個擁有百萬核心（2^20）的大型攻擊者，因此每秒大約做 2^50 次運算。要達到 2^128，你需要 2^78 秒，這遠遠超過宇宙的年齡（大約 2^58 秒）。即使是一個假想中擁有一兆個核心、再快一千倍的攻擊者，也只是在指數上稍微動一動。這就是為何 128 位元的對稱金鑰被認為已經足夠：在「可行」與「2^128」之間的差距，不是兩倍，而是 2^70 倍。

這件事之所以重要，是因為不同演演算法家族之間，安全級別並不等同於金鑰長度。一條 256 位元的橢圓曲線金鑰和一條 3072 位元的 RSA 金鑰，都同樣針對大約 128 位元的安全性 —— 但 256 和 3072 這兩個數字本身什麼都告訴不了你。永遠要問「安全級別是多少？」，而不是「金鑰有幾多位元？」—— 金鑰長度是實作細節，安全級別才是承諾。

還有一個質性層面：並非所有 2^128 次運算都是等價的。對稱金鑰的暴力搜尋可以輕易並行化，所以攻擊者的成本會隨硬體線性增長。而在精心挑選的橢圓曲線上做離散對數攻擊則不然，這正是 ECC 吸引人的部分原因。反過來說，如果某個攻擊需要 2^64 位元組的記憶體，那可不是 2^64 次運算 —— 那是一堵沒有人爬得過的牆，因為地球上沒有任何機器有那麼多記憶體。攻擊成本是一個多維的量：時間、記憶體、硬體、以及金錢。

最後，請記住安全級別是會衰減的。Grover 演演算法若跑在足夠大的量子電腦上，會大約把對稱密碼的有效安全級別減半 —— 128 位元會變成約 64 位元的量子安全性，這就是為何有些機構已經開始為長期儲存的秘密改用 256 位元對稱金鑰。你不需要恐慌，但你需要明白：「128 位元」並不是關於宇宙的固定事實，而是關於目前已知最佳攻擊的陳述。

## Key Takeaway

Security levels measure attacker effort in operations, not key length in bits — always ask what the security level is, and remember it can decay.

## Related Concepts
- Computational Security
- Grover's Algorithm

## Diagram
```mermaid
flowchart TD
    A[Attacker Effort] --> B[Operations Per Second]
    A --> C[Seconds Needed]
    B --> D[CPU Speed]
    B --> E[Core Count]
    C --> F[Compare To Universe Age]
    F --> G[Security Level]
    G --> H[Ask What Security Level]
```
