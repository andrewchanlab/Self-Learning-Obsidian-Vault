---
title: "2026-12-04 - Encryption & Decryption - Learning Point 114"
tags:
  - learning
  - encryption
created: 2026-12-04
---

# The Decryption Key Is Not the Encryption Key: Understanding Trapdoor Families

## English

In everyday symmetric encryption you use one key twice: the same bytes lock and unlock. But a huge part of cryptography works with key families where the encryption key and the decryption key are related but not interchangeable, and the relationship itself is the security property. The classic example is RSA. You pick two large primes, multiply them to get a modulus n, and then choose an exponent e and its modular inverse d such that e·d ≡ 1 modulo the totient of n. The public key (n, e) lets anyone raise a message to the power e modulo n. The private key d lets the holder undo that. Crucially, computing d from (n, e) requires knowing the prime factors of n, and factoring a large n is believed to be computationally hard. So the encryption key is genuinely public — you can post it on a billboard — while the decryption key stays secret. This is the 'trapdoor': a function that is easy to compute in one direction and easy to invert only if you hold a secret extra piece of information.

The asymmetry has practical consequences that beginners often miss. First, the two keys have different sizes and different security properties. In RSA the public exponent is often a small number like 65537 because it makes encryption fast, but the private exponent d is roughly the size of n, so decryption is much slower. Second, you cannot 'swap' the keys casually. It is mathematically true that in textbook RSA you can encrypt with d and decrypt with e — this is the basis of RSA signatures — but doing so safely requires careful padding schemes, because raw textbook RSA is malleable and deterministic. Third, the trapdoor must be destroyed after key generation. If the primes p and q leak, anyone can recompute d, and the key is dead. This is why key generation is often done inside a hardware security module that never exports the primes.

Elliptic-curve systems work on a different trapdoor: given a point P on a curve and a scalar k, computing kP is easy, but recovering k from kP is the elliptic-curve discrete logarithm problem, believed hard. Here the private key is just the scalar and the public key is the point. The structure is the same: one direction is cheap, the reverse needs a secret. Understanding this shapes how you design systems. You never store the private key next to the public key 'for convenience'. You never assume that because the public key is safe to publish, the private key is somehow derived from it. And you never treat encryption and decryption as symmetric operations that happen to use different files — they are two different computations on two different mathematical objects.

A useful mental model: think of a mailbox with a slot. Anyone can drop a letter in (encrypt with the public key), but only the owner with the key can open the door (decrypt with the private key). The slot is public by design. The mistake people make is building a mailbox whose slot can be reversed into a door — that is what happens when you misuse a primitive or skip padding. The lesson is that 'the key' is not one thing. In symmetric crypto, the key is a shared secret that both sides hold. In asymmetric crypto, the key pair is a matched set where only one half is secret, and the security rests entirely on the hardness of inverting the public operation without the trapdoor.

## 中文

在對稱加密裡，你通常用同一條鑰匙兩次：同一串位元組負責上鎖與解鎖。但密碼學有很大一部分用的是「鑰匙家族」：加密鑰匙與解密鑰匙彼此有關，卻不能互換，而這個關係本身就是安全性的來源。最經典的例子是 RSA。你挑兩個大質數，相乘得到模數 n，再選一個指數 e 和它的模反元素 d，使得 e·d ≡ 1（對 n 的歐拉函數取模）。公開鑰匙 (n, e) 讓任何人把訊息取 e 次方再對 n 取模；私鑰 d 讓持有人把這個動作還原。關鍵在於：要從 (n, e) 算出 d，必須知道 n 的質因數，而分解一個很大的 n 被相信是計算上困難的。所以加密鑰匙是真的公開——你可以把它貼在佈告欄上——而解密鑰匙保持祕密。這就是「暗門」（trapdoor）：一個單向容易、只有握有額外祕密資訊才容易反向的函數。

這種不對稱有幾個初學者常忽略的實際後果。第一，兩條鑰匙的大小與安全性質不同。RSA 的公眾指數常是小數字如 65537，因為它讓加密變快；但私鑰指數 d 大約和 n 一樣大，所以解密慢得多。第二，你不能隨便「對調」兩條鑰匙。在教科書式 RSA 裡，用 d 加密、用 e 解密在數學上確實可行——這正是 RSA 簽章的基礎——但要安全地這樣做，必須搭配謹慎的填充方案，因為原始的教科書式 RSA 是可延展且確定性的。第三，暗門在產生鑰匙後必須銷毀。如果質數 p 和 q 外洩，任何人都能重算 d，鑰匙就死了。這就是為什麼鑰匙產生常在硬體安全模組裡進行，質數從不離開那個模組。

橢圓曲線系統用的是另一種暗門：給定曲線上一點 P 和純量 k，算出 kP 很容易，但從 kP 反推 k 是橢圓曲線離散對數問題，被相信是困難的。這裡私鑰就是那個純量，公鑰就是那個點。結構完全一樣：一個方向便宜，反向需要祕密。理解這點會影響你設計系統的方式。你絕不會把私鑰存在公鑰旁邊「圖方便」；你絕不會假設公鑰既然可以公開，私鑰就某種程度是從它推導出來的；你也絕不會把加密與解密當成「剛好用不同檔案」的對稱操作——它們是作用在兩個不同數學物件上的兩種不同計算。

一個好用的心智模型：想像一個有投信口的信箱。任何人都能把信丟進去（用公鑰加密），但只有握有鑰匙的主人能開門（用私鑰解密）。投信口本來就是公開的。人們常犯的錯，是造一個「投信口可以反轉成門」的信箱——這正是誤用密碼原語或省略填充時會發生的事。教訓是：「鑰匙」不是單一東西。在對稱密碼學裡，鑰匙是雙方共有的共享祕密；在不對稱密碼學裡，鑰匙對是一組配對，只有其中一半是祕密的，而安全性完全建立在「沒有暗門就無法反轉公開操作」的困難度上。

## Key Takeaway

Asymmetric key pairs work because one direction of the math is cheap and the reverse requires a secret trapdoor, so the encryption key can be public while the decryption key must never leave its owner.

## Related Concepts
- Trapdoor one-way functions
- RSA key generation

## Diagram
```mermaid
flowchart TD
    A[Pick two large primes] --> B[Multiply to get modulus n]
    B --> C[Choose public exponent e]
    C --> D[Compute private exponent d]
    D --> E[Publish public key n e]
    D --> F[Keep private key d secret]
    E --> G[Anyone encrypts with e]
    F --> H[Holder decrypts with d]
    B --> I[Factoring n is hard]
    I --> H
```
