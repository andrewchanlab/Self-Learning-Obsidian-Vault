---
title: "2026-11-30 - Encryption & Decryption - Learning Point 105"
tags:
  - learning
  - encryption
created: 2026-11-30
---

# Why Decryption Needs the Key, Not a Reverse Button

## English

People often imagine encryption as a kind of reversible scrambling, like flipping a word backwards: if you know the rule, you just flip it back. Real ciphers do not work that way. A block cipher like AES is a fixed, publicly documented mathematical function that maps a 128-bit input block to a 128-bit output block for a given key. That function is designed to look like a random permutation — every output is equally likely, and there is no visible structure to 'undo'. The only practical way to recover the plaintext is to run the same function in the opposite direction with the same key, using the inverse construction that the algorithm designer built in (for AES, the inverse S-box, inverse ShiftRows, inverse MixColumns, and inverse AddRoundKey). Without the key, the ciphertext is just a number; there is no shortcut, no algebraic trick, no 'decrypt' flag that reverses the scrambling. This is the whole point of Kerckhoffs's principle applied to the decryption side: the algorithm is public, so the secrecy must live entirely in the key.

This is why the phrase 'decrypt without the key' is essentially a contradiction. When you hear about a 'decryption tool' for ransomware, it usually means someone found a bug in the malware's key handling — the key was stored in memory, or a weak random generator produced it, or the same key was reused across victims — not that the cipher was broken. The math held; the implementation leaked. Understanding this distinction is the difference between trusting cryptography and trusting the software around it.

It also explains why encryption is not compression or encoding. Base64 and gzip are invertible without any secret because they preserve information in a structured, predictable way. Encryption deliberately destroys structure so thoroughly that, statistically, the ciphertext is indistinguishable from random bytes. If you could invert it by inspection, it would not be encryption.

So when you write code that decrypts, you are not writing an 'unscrambler'. You are calling a function that expects a key of exactly the right length, a nonce or IV of exactly the right format, and ciphertext of exactly the right structure. Get any of those wrong and you do not get 'slightly wrong plaintext' — you get garbage, an authentication failure, or an exception. That brittleness is not a bug; it is evidence that the cipher is doing its job.

## 中文

很多人會把加密想像成一種可逆的攪亂，好像把一句話倒過來寫：只要你知道規則，反過來寫一次就還原了。真實的密碼演算法並不是這樣運作。像 AES 這種分組密碼，是一個公開、有檔案記載的數學函式，對某條金鑰而言，它把一個 128 位元的輸入區塊對映成一個 128 位元的輸出區塊。這個函式被設計成看起來像一個隨機排列——每個輸出都同樣可能，沒有任何肉眼可見的結構可以「還原」。唯一實際可行的還原方法，就是用同一條金鑰、以演演算法設計者內建的反向構造（對 AES 而言就是反向 S-box、反向 ShiftRows、反向 MixColumns 和反向 AddRoundKey）去跑同一個函式的反方向。沒有金鑰，密文就只是一個數字；沒有捷徑、沒有代數技巧、沒有某個「解密」開關可以逆轉攪亂。這正是 Kerckhoffs 原則套用在解密端的重點：演演算法是公開的，所以保密性必須完全落在金鑰身上。

這就是為什麼「沒有金鑰也能解密」這句話本質上是自相矛盾。當你聽到某款勒索軟體的「解密工具」時，通常代表有人在惡意程式的金鑰處理上找到漏洞——金鑰留在記憶體裡、弱的隨機數產生器造出了金鑰、或者同一條金鑰被重複用在所有受害者身上——而不是密碼被破解了。數學沒有倒，是實作漏了。明白這個分別，就是明白「信任密碼學」與「信任密碼學周邊的軟體」是兩回事。

這也解釋了為什麼加密不是壓縮，也不是編碼。Base64 和 gzip 不需要任何秘密就能還原，因為它們以有結構、可預測的方式保留資訊。加密則刻意徹底破壞結構，以至於在統計上，密文與隨機位元組無法區分。如果你能靠肉眼還原它，那它就不是加密。

所以當你寫解密的程式碼時，你不是在寫一個「反攪拌器」。你是在呼叫一個函式，它期望金鑰長度完全正確、nonce 或 IV 格式完全正確、密文結構完全正確。任何一項錯了，你得到的不是「稍微錯的明文」——而是垃圾、認證失敗，或者一個例外。這種脆弱性不是 bug，而是密碼正在履行職責的證據。

## Key Takeaway

Decryption is not a universal reverse operation; it is the same cipher run backwards with the exact right key, nonce, and format, which is why losing any one of them means losing the plaintext entirely.

## Related Concepts
- Kerckhoffs's Principle
- Block Cipher Inverses

## Diagram
```mermaid
flowchart TD
    A[Plaintext Block] --> B[Public AES Function]
    K[Secret Key] --> B
    B --> C[Ciphertext Block]
    C --> D[No Shortcut Without Key]
    D --> E[Inverse Function With Same Key]
    K --> E
    E --> F[Recovered Plaintext]
    G[Leaked Key Or Weak Random] --> E
```
