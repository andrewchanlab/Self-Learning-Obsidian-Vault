---
title: "2026-11-26 - Encryption & Decryption - Learning Point 91"
tags:
  - learning
  - encryption
created: 2026-11-26
---

# The Cost of a Guess: Why Attackers Measure Success in Effort, Not in Breaking the Math

## English

Cryptography rarely gets broken by solving an equation. It gets broken by making the attacker's job cheaper than it should be. Every attack has a cost: time, electricity, money, or the risk of detection. A 128-bit key has 2^128 possible values, which is astronomically larger than the number of atoms in a human body. Brute force is not a realistic strategy. So attackers look for shortcuts that reduce the number of guesses. If a system uses a password instead of a random key, the attacker guesses passwords, not keys. If a system reuses a nonce, the attacker can sometimes recover the keystream and skip the guessing entirely. The measure of security is not 'can it be broken' but 'how much does breaking it cost'.

This is why key length alone is misleading. A 256-bit key generated from a 20-bit passphrase has at most 2^20 distinct values an attacker needs to try, regardless of the key's nominal length. A passphrase stretched through a key derivation function raises the cost per guess, but the underlying entropy is what limits the search space. A random 128-bit key from a good source is stronger than a 256-bit key derived from a weak human-chosen secret. This is why password-based systems rely on slow KDFs: they do not add entropy, they multiply the cost of each guess so that even a modest search space becomes expensive.

Attackers also exploit structure. If the plaintext is known to be a JSON document, or a file with a known header, the attacker can test candidate keys against the known structure. If the cipher is malleable, they can flip bits and observe how the decryption behaves. If the system leaks timing information, they can measure microseconds and learn about the key without guessing it. Each of these is a shortcut that reduces the effective cost of an attack far below the ~2^128 work factor of exhaustive search. The cost is what matters, and the cost is a property of the whole system, not just the key length.

A useful mental model is a bank vault. The vault door may be rated for hours of drilling, but if the wall next to it is drywall, the rating is meaningless. Attackers pick the cheapest path. They do not attack the lock; they attack the wall, the guard, the delivery entrance, or the person with the combination. In cryptography, the wall is the implementation, the guard is the operational practice, and the combination holder is the user. A system is only as strong as its weakest shortcut, and attackers are extremely good at finding it.

So when someone claims a system is secure, ask: secure against whom, with what resources, for how long? A system protecting a message for a week against a casual attacker has different requirements than one protecting a medical record for fifty years against a nation-state. The cost of a guess is the currency of security, and the defender's job is to make every shortcut expensive enough that the attacker gives up or gets caught.

## 中文

密碼學很少因為有人解出方程式而被破解。它通常是因為攻擊者的成本被壓得比應有的低而被破解。每個攻擊都有代價：時間、電力、金錢，或被偵測的風險。128 位元的金鑰有 2^128 個可能值，這個數字比人體內的原子數量還要天文級地大。暴力破解並不現實。所以攻擊者會尋找能減少猜測次數的捷徑。如果系統用的是密碼而不是隨機金鑰，攻擊者猜的是密碼，不是金鑰。如果系統重複使用 nonce，攻擊者有時可以還原金鑰流，完全跳過猜測。安全性的衡量標準不是「能不能破」，而是「破解要花多少成本」。

這就是為什麼單看金鑰長度會誤導人。一把由 20 位元通行密碼產生的 256 位元金鑰，攻擊者最多只需要嘗試 2^20 個不同的值，不管金鑰名目長度有多長。把通行密碼經過金鑰推導函式拉伸會提高每次猜測的成本，但真正限制搜尋空間的是底層的熵。一把來自良好來源的隨機 128 位元金鑰，比一把由人類自選弱秘密推導出的 256 位元金鑰更強。這就是為什麼以密碼為基礎的系統依賴慢速 KDF：它們不增加熵，而是把每次猜測的成本乘大，讓即使不大的搜尋空間也變得昂貴。

攻擊者也會利用結構。如果已知明文是一份 JSON 檔案，或是一個有已知檔頭的檔案，攻擊者就能用已知結構來測試候選金鑰。如果密碼是可延展的，他們可以翻轉位元並觀察解密行為如何改變。如果系統洩漏時間資訊，他們可以量測微秒級的差異，在不猜金鑰的情況下得知金鑰的資訊。每一個這樣的捷徑，都會把攻擊的實際成本壓到遠低於窮舉搜尋約 2^128 次試探的工作量。成本才是關鍵，而成本是整個系統的性質，不只是金鑰長度。

一個好用的心智模型是銀行金庫。金庫門可能標榜能抵抗數小時的鑽孔，但如果旁邊的牆是石膏板，這個標榜就毫無意義。攻擊者會挑最便宜的路徑。他們不攻擊鎖，他們攻擊牆、警衛、送貨入口，或知道密碼的那個人。在密碼學裡，牆是實作、警衛是營運實務、知道密碼的人是使用者。一個系統的強度等於它最弱的捷徑，而攻擊者非常擅長找出那條捷徑。

所以當有人宣稱某個系統安全時，要問：對誰安全、用什麼資源、維持多久？一個保護訊息一週、抵禦隨機攻擊者的系統，跟一個保護醫療紀錄五十年、抵禦國家級對手的系統，需求完全不同。猜測的成本是安全性的貨幣，而防守者的工作，就是讓每一條捷徑都貴到讓攻擊者放棄或被逮到。

## Key Takeaway

Security is measured in attacker effort, not in whether the math can theoretically be broken.

## Related Concepts
- Computational Security
- Entropy and Key Strength

## Diagram
```mermaid
flowchart TD
    A[Attack Goal] --> B[Cost of Guess]
    B --> C[Time Money Risk]
    C --> D[Brute Force Too Expensive]
    D --> E[Attackers Seek Shortcuts]
    E --> F[Guess Passwords Not Keys]
    E --> G[Reuse Nonce Leak Keystream]
    E --> H[Exploit Known Structure Timing]
    F --> I[Effective Search Space]
    G --> I
    H --> I
    I --> J[Security Is Cost Not Impossibility]
```
