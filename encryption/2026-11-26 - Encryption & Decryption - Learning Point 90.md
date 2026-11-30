---
title: "2026-11-26 - Encryption & Decryption - Learning Point 90"
tags:
  - learning
  - encryption
created: 2026-11-26
---

# The Key Is Not the Algorithm: What a Cryptosystem Actually Depends On

## English

When people say a file is encrypted with AES, they describe only half the system. A cipher is a mathematical function, but a working cryptosystem is a pipeline of decisions: which mode of operation, which key, which nonce or IV, which authentication tag, which encoding for storage. Two systems can both honestly claim AES-256 and be wildly different in strength, because the cipher is the part that is least likely to fail. The failures live in the surrounding choices: a reused nonce, a missing tag check, a key derived from a four-digit PIN. This is why Kerckhoffs's principle says the security must rest in the key, not the design; but it also implies the key alone is not enough if the surrounding protocol is sloppy.

A useful analogy is a padlock. The lock mechanism is the cipher, and it may be excellent. But if the key is left under the doormat, if the door frame is made of cardboard, or if the same key opens every door in the building, the lock's quality is irrelevant. In cryptography, the door frame is the mode of operation and the authentication tag. A block cipher like AES encrypts a fixed-size block, and the mode decides how those blocks chain together. Some modes are hideously insecure in the wrong hands; others are safe only when used with a unique nonce. The cipher is a component; the mode is the architecture.

The key itself is the single secret. Everything else, including the algorithm name, the mode, the IV, and the tag, can be public and the system should still be secure. If an attacker learns the algorithm but not the key, they should be stuck. This is the exact opposite of security by obscurity, where hiding the design is supposed to protect you. Obscurity collapses the moment someone publishes your code, leaks a binary, or reverse-engineers a device. A well-designed cryptosystem assumes the attacker has read the specification and is now attacking the key.

So when you evaluate an encryption system, ask four questions in order: where does the key come from, how is it stored, how is it used, and how is it destroyed? The algorithm is almost the least interesting part. Modern ciphers like AES (2001) and ChaCha20 (2008) have survived decades of cryptanalysis and found no practical break. Systems around them fall regularly because a key was logged, a nonce was reused, or a decryption routine returned a helpful error message that leaked the plaintext one byte at a time. The math is rarely the weak link; the wiring around it usually is.

## 中文

當人們說某個檔案用 AES 加密時，他們只描述了系統的一半。密碼演算法是一個數學函式，但一個真正能運作的密碼系統是一連串決策的流程：用哪種運作模式、哪把金鑰、哪個 nonce 或 IV、哪個驗證標籤、用哪種編碼儲存。兩個系統都可以誠實地宣稱自己用了 AES-256，但強度可以差天共地，因為密碼本身往往是最不可能出錯的部分。真正出事的地方在周邊的選擇：重複使用的 nonce、漏掉的標籤檢查、由四位數字 PIN 推導出的金鑰。這就是為什麼 Kerckhoffs 原則說安全性必須建立在金鑰上，而不是設計上；但這也意味著如果周邊協定馬虎，單靠金鑰並不足夠。

一個好用的比喻是掛鎖。鎖的機械結構就是密碼，它可能非常優秀。但如果鑰匙放在門墊下面、門框是紙板做的、或者同一把鑰匙能開整棟樓所有的門，鎖的品質就毫無意義。在密碼學裡，門框就是運作模式和驗證標籤。像 AES 這種區塊密碼只加密固定大小的區塊，而模式決定這些區塊如何串連。有些模式用錯了極度不安全；有些模式只有在 nonce 唯一時才安全。密碼是零件，模式是架構。

金鑰本身就是那唯一的秘密。其他所有東西，包括演算法名稱、模式、IV、標籤，都可以公開，而系統仍然應該安全。如果攻擊者知道了演算法但不知道金鑰，他們應該卡住。這跟「靠隱藏來保安」剛好相反——後者假設隱藏設計就能保護你。一旦有人公開你的程式碼、洩漏了執行檔、或逆向工程了一臺裝置，隱藏就瞬間瓦解。設計良好的密碼系統會假設攻擊者已經讀過規格書，現在正在攻擊金鑰。

所以當你評估一個加密系統時，請依序問四個問題：金鑰從哪裡來、如何儲存、如何使用、如何銷毀？演算法幾乎是最不有趣的部分。像 AES 和 ChaCha20 這類現代密碼已經歷幾十年的攻擊仍屹立不搖。圍繞它們的系統卻經常倒下，因為金鑰被寫進日誌、nonce 被重複使用，或者解密程式回傳了「有用的」錯誤訊息，一次洩漏一個位元組的明文。數學很少是弱點，接線才是。

## Key Takeaway

A cipher is only one component; real security depends on how the key is generated, used, and destroyed around it.

## Related Concepts
- Kerckhoffs's Principle
- Cryptographic Failure Modes

## Diagram
```mermaid
flowchart TD
    A[Cipher Algorithm] --> B[Mode of Operation]
    B --> C[Key]
    B --> D[Nonce or IV]
    B --> E[Authentication Tag]
    C --> F[Derived from Weak PIN]
    D --> G[Reused Nonce]
    E --> H[Missing Tag Check]
    F --> I[Cryptosystem Failure]
    G --> I
    H --> I
```
