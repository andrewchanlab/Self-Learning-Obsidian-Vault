---
title: "2026-12-14 - Encryption & Decryption - Learning Point 144"
tags:
  - learning
  - encryption
created: 2026-12-14
---

# Probabilistic Encryption: Why a Cipher Must Be Allowed to Be Lucky

## English

A deterministic cipher maps every plaintext to exactly one ciphertext. That sounds tidy, but it is a gift to an attacker. If you encrypt the field 'country = Hong Kong' under a fixed key and always get the same bytes, then anyone who can see your database can tell which rows share a value without ever decrypting anything. Worse, an attacker who merely suspects one row's plaintext can encrypt that guess themselves and compare. The fix is probabilistic encryption: the cipher takes an explicit random input, so the same plaintext under the same key yields a different ciphertext every time.

In practice the randomness is a nonce or initialization vector supplied alongside the key. For AES-GCM or ChaCha20-Poly1305 the nonce is typically 96 bits, and it must be unique per key, not secret. The cipher uses it to derive a fresh keystream, so two encryptions of the same message diverge completely after the first block. The nonce is stored with the ciphertext because the decryptor needs it; it is not a secret, but it is essential to correctness. Reuse the same nonce with the same key and the keystream repeats, which leaks the XOR of the two plaintexts and, for GCM, can expose the authentication key outright.

The cost of probabilistic encryption is real. Identical plaintexts no longer compare equal, so you cannot do a naive equality lookup on an encrypted column, and you cannot deduplicate ciphertexts. Some systems respond with deterministic encryption for fields that must be searched, accepting a weaker but bounded leakage profile. Others use searchable encryption schemes or simply keep an index in a separate, more protected store. The engineering question is not 'which is more secure' but 'what pattern leakage can this specific field tolerate'.

A useful analogy is a wax seal on an envelope. A deterministic seal makes every letter to the same recipient look identical from the outside, so a mail sorter learns which letters are duplicates. A probabilistic seal looks different every time, so the sorter learns only that a letter was sent. The seal is not secret; the point is that it varies.

The rule of thumb: never encrypt the same plaintext twice under the same key with a deterministic scheme unless you have explicitly reasoned about the leakage. If you find yourself writing code that calls an AEAD encrypt function without generating a fresh random nonce, stop and check whether you have accidentally built a deterministic cipher.

## 中文

確定性加密（deterministic encryption）會把同一個明文永遠對映到同一段密文。聽起來很整齊，但這其實是送給攻擊者的大禮。假設你用固定金鑰加密「國家 = 香港」這個欄位，每次都得出一模一樣的位元組，那麼任何能看到你資料庫的人，不用解密就能看出哪些列共用同一個值。更糟的是，攻擊者只要懷疑某一列的明文，就可以自己加密那個猜測再比對。解法是機率式加密（probabilistic encryption）：密碼會接受一個明確的隨機輸入，所以同一明文在同一金鑰下，每次都會產生不同的密文。

實作上，這份隨機性就是 nonce 或初始化向量（initialization vector），與金鑰一併提供。對 AES-GCM 或 ChaCha20-Poly1305 而言，nonce 通常是 96 位元，而且必須在同一把金鑰下唯一，但不需要保密。密碼用它推匯出新鮮的 keystream，所以同一訊息加密兩次，從第一個區塊之後就完全分岔。nonce 會跟密文一起儲存，因為解密端需要它；它不是秘密，但對正確性至關重要。若在同一金鑰下重複使用同一個 nonce，keystream 就會重複，洩漏兩段明文的 XOR，而對 GCM 來說，更可能直接暴露驗證金鑰。

機率式加密的代價是真實的。相同的明文不再相等，所以你無法對加密欄位做天真的等值查詢，也無法對密文去重。有些系統因此對必須可搜尋的欄位改用確定性加密，接受較弱但有界的洩漏輪廓；有些則採用可搜尋加密方案，或乾脆把索引放在另一個保護更嚴密的儲存中。工程問題不是「哪個更安全」，而是「這個特定欄位能容忍什麼樣的樣式洩漏」。

一個好用的類比是信封上的火漆印。確定性的火漆印會讓寄給同一收件人的每封信從外面看起來都一樣，於是分信員就能得知哪些信是重複的。機率式的火漆印則每次都不同，分信員只曉得有一封信被寄出。火漆印本身不是秘密；重點是它會變化。

經驗法則：除非你已經明確推理過洩漏問題，否則永遠不要用確定性方案在同一金鑰下加密同一段明文兩次。如果你發現自己寫的程式呼叫 AEAD 加密函式卻沒有產生新的隨機 nonce，請停下來檢查，看看你是不是不小心造出了一個確定性密碼。

## Key Takeaway

Probabilistic encryption with a fresh nonce per message hides equality patterns that deterministic encryption would leak, at the cost of losing naive searchability.

## Related Concepts
- Nonce reuse
- Deterministic versus randomized encryption

## Diagram
```mermaid
flowchart TD
    A[Plaintext] --> B[Random Nonce]
    B --> C[Encryption with Key and Nonce]
    C --> D[Unique Ciphertext]
    D --> E[Store Nonce with Ciphertext]
    E --> F[Decryption with Key and Nonce]
    F --> G[Original Plaintext]
    D --> H[Pattern Leakage Reduced]
```
