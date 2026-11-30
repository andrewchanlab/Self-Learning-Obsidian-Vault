---
title: "2026-11-25 - Encryption & Decryption - Learning Point 88"
tags:
  - learning
  - encryption
created: 2026-11-25
---

# Why Ciphertext Alone Cannot Prove It Was Not Tampered With: The Integrity Gap

## English

A common intuition is that if a message is encrypted, an attacker cannot meaningfully change it, because they do not know the key and therefore cannot produce valid ciphertext. This intuition is wrong for most historical ciphers and for any modern cipher used carelessly. Encryption is designed to hide content, not to detect modification. Many encryption modes are malleable: an attacker who flips a bit in the ciphertext can cause a predictable, sometimes useful, change in the decrypted plaintext, without ever learning the key. The receiver decrypts successfully, sees plausible-looking plaintext, and has no way to know the message was altered.

The clearest historical example is the one-time pad or any stream cipher used without authentication. A stream cipher produces a keystream and XORs it with the plaintext. If an attacker knows or can guess part of the plaintext (for instance, a standard header like "GET / HTTP/1.1"), they can XOR that guess into the ciphertext and flip the corresponding bits of the decrypted message. The attacker never sees the keystream; they only need to know what the plaintext was at that location. This is why the same keystream must never be reused, and why unauthenticated stream ciphers are considered unsafe for anything that matters.

Block cipher modes have analogous problems. In cipher block chaining (CBC) mode without a message authentication code, flipping a bit in one ciphertext block corrupts that block's plaintext but flips the corresponding bit in the next block's plaintext in a controlled way. This property has been exploited in real attacks against protocols that used CBC without integrity protection. Some modes, like counter (CTR) mode, are even more directly malleable because each block is independent. The pattern is consistent: encryption alone is not a seal, it is a curtain.

The modern answer is authenticated encryption with associated data, usually abbreviated AEAD. Schemes like AES-GCM and ChaCha20-Poly1305 produce, alongside the ciphertext, an authentication tag computed over both the ciphertext and any associated data (such as headers or metadata that should not be encrypted but should be protected). On decryption, the receiver recomputes the tag and compares. If the tag does not match, the ciphertext is rejected outright. Crucially, the tag is computed with a key, so an attacker cannot forge a valid tag for modified ciphertext without the key. This is why modern guidance is blunt: never use an unauthenticated cipher mode for new systems.

There is a subtlety worth internalizing. AEAD protects integrity of the ciphertext, but only if the receiver actually checks the tag and refuses to act on data when it fails. Systems that decrypt optimistically, use the plaintext, and then check the tag later — or that log the tag mismatch but continue — reintroduce the vulnerability. The tag check must gate every use of the plaintext. When you read about padding oracle attacks and chosen-ciphertext attacks, you are reading about what happens when a system decrypts first and validates later, or leaks information about why validation failed. Integrity is not a property of the ciphertext alone; it is a property of the whole pipeline that handles it.

## 中文

很多人有一種直覺：訊息既然加密了，攻擊者就不可能有意義地改動它，因為他們不知道密鑰，也就做不出有效的密文。這個直覺對大部分歷史上的密碼，以及任何被粗心使用的現代密碼，都是錯的。加密的設計目的是隱藏內容，不是偵測竄改。許多加密模式是可延展的（malleable）：攻擊者只要翻轉密文中的某一個位元，就能讓解密後的明文產生可預測、有時甚至對自己有利的改變，而完全不必知道密鑰。接收方照樣解密成功，看到看似合理的明文，根本無從得知訊息被動過。

最清楚的歷史例子是一次性密碼本（one-time pad），或任何沒有搭配驗證的串流加密（stream cipher）。串流加密會產生一段金鑰流（keystream），再與明文做 XOR。如果攻擊者知道或猜到明文的一部分（例如標準的標頭「GET / HTTP/1.1」），就可以把這個猜測 XOR 進密文，藉此翻轉解密訊息中對應的位元。攻擊者從沒看到金鑰流，他們只需要知道那個位置的明文是什麼。這就是為什麼同一段金鑰流絕不能重複使用，也是為什麼沒有驗證的串流加密被視為不能用在任何重要的事情上。

區塊加密模式也有類似的問題。在沒有訊息驗證碼（MAC）的密碼區塊鏈結模式（CBC）下，翻轉某個密文區塊中的一個位元，會弄壞該區塊的明文，但會以可控的方式翻轉下一個區塊明文中的對應位元。這個性質在真實世界的攻擊中被用來對付沒有完整性保護的協定。有些模式如計數器模式（CTR）更直接可延展，因為每個區塊彼此獨立。模式很一致：加密本身不是封條，只是一道簾子。

現代的答案是帶關聯資料的驗證加密（authenticated encryption with associated data，簡稱 AEAD）。像 AES-GCM 與 ChaCha20-Poly1305 這類方案，除了密文之外，還會產生一個驗證標籤（authentication tag），它是對密文以及任何關聯資料（例如不該加密但該保護的標頭或中介資料）一起計算出來的。解密時，接收方重新計算標籤並比對。標籤不符就整段拒絕。關鍵在於標籤是用密鑰算的，所以攻擊者沒有密鑰就無法為竄改過的密文偽造出有效標籤。這就是為什麼現代指引講得很白：新系統絕不要用沒有驗證的加密模式。

有一個值得內化的細節。AEAD 保護的是密文的完整性，但前提是接收方真的檢查標籤，並在失敗時拒絕處理資料。有些系統先樂觀解密、使用明文、之後才檢查標籤，或者標籤不符只記個日誌卻繼續跑，這等於把漏洞重新裝回去。標籤檢查必須擋在每一次使用明文之前。當你讀到填充預言攻擊（padding oracle attack）與選擇密文攻擊（chosen-ciphertext attack），讀到的就是系統「先解密、後驗證」或「洩漏驗證失敗原因」會發生什麼事。完整性不是密文本身的性質，而是處理它的整條管線的性質。

## Key Takeaway

Encryption hides content but does not detect modification; only an authenticated mode whose tag is checked before any use of the plaintext can stop bit-flipping and padding-oracle style attacks.

## Related Concepts
- Authenticated Encryption (AEAD): AES-GCM, ChaCha20-Poly1305, and Nonce Discipline
- Malleability and Why Bit-Flipping Attacks Work on Naive Encryption

## Diagram
```mermaid
flowchart TD
    A[Attacker sees ciphertext] --> B[Guess known plaintext]
    B --> C[Flip matching ciphertext bits]
    C --> D[Receiver decrypts]
    D --> E[Plaintext silently altered]
    E --> F[No integrity check]
    F --> G[No tamper detected]
    G --> H[Integrity gap remains]
```
