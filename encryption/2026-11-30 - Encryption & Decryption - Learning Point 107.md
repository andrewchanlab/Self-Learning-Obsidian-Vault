---
title: "2026-11-30 - Encryption & Decryption - Learning Point 107"
tags:
  - learning
  - encryption
created: 2026-11-30
---

# What Encryption Hides and What It Cannot: The Shape of the Ciphertext

## English

Encryption promises confidentiality of the plaintext, but it does not promise to hide the fact that a message exists, how long it is, when it was sent, or who sent it. This is one of the most misunderstood limits of cryptography, and it matters because real attacks exploit the metadata that encryption leaves in the open. Consider a 128-byte ciphertext: anyone who sees it knows the plaintext was at most 128 bytes (for a stream cipher) or a multiple of the block size (for a block cipher), and they know the exact transmission time. If a hospital's database encrypts every patient record individually, the size of each ciphertext may reveal how much data was stored about each patient — a small record might mean a minor visit, a large one might mean a complex case.

Even the length of a single ciphertext can leak. Traffic analysis has a long history: during wartime, analysts counted messages rather than reading them, because the pattern of who-signals-whom was itself intelligence. Modern versions include attacks on encrypted VoIP, where the length and timing of packets can reveal the syllables of a conversation, and attacks on encrypted search that infer queries from response sizes. The defence is padding: adding dummy bytes so that all ciphertexts fall into a small number of size buckets, or using fixed-size cells (as in some anonymous communication systems) so that every message looks identical on the wire.

Encryption also cannot hide the algorithm. If an attacker knows you are using AES-GCM, they know the block size, the tag length, and the general structure of the message. This is not a weakness — it is Kerckhoffs's principle — but it means the ciphertext format itself is information. A well-designed format includes a version byte, an algorithm identifier, a key identifier, and the nonce, so the decryptor knows what to do. An attacker who sees those fields learns which algorithms you use and which keys are active, and can plan accordingly.

Finally, encryption cannot hide the fact that two ciphertexts are related. If you encrypt the same plaintext twice with a deterministic scheme, the two ciphertexts are identical, revealing that the plaintexts match. If you encrypt with a randomised scheme, they differ, but the attacker may still be able to correlate them by size or timing. The general lesson is that encryption is a tool for protecting content, not for protecting the fact of communication. Systems that need to hide the existence of a message must use additional techniques — cover traffic, mixing, and padding — and even then, metadata often survives.

## 中文

加密承諾的是明文的機密性，但它不承諾隱藏訊息的存在、長度、發送時間，或者發送者是誰。這是密碼學最常被誤解的限制之一，而它之所以重要，是因為真實的攻擊往往利用加密留在外面的元數據。試想一段 128 位元組的密文：任何看到它的人都知道明文最多 128 位元組（串流密碼的情況），或者是區塊大小的整數倍（分組密碼的情況），而且知道確切的傳送時間。如果一間醫院的資料庫逐筆加密每個病人的紀錄，每段密文的大小就可能洩露每位病人存了多少資料——小紀錄可能是小病，大紀錄可能是複雜病例。

即使只有一段密文的長度，也可以洩露資訊。流量分析由來已久：戰時的分析員會數訊息的數量而不是讀內容，因為「誰向誰發訊號」這個模式本身就是情報。現代版本包括對加密 VoIP 的攻擊——封包的長度和時序可以揭示對話的音節——以及對加密搜尋的攻擊，從回應大小推斷查詢。防禦方法是填充：加入虛擬位元組，讓所有密文落入少數幾個大小分級；或者使用固定大小的細胞（某些匿名通訊系統就是這樣），令每則訊息在網路上看起來一模一樣。

加密也無法隱藏演算法。如果攻擊者知道你用 AES-GCM，他們就知道區塊大小、標籤長度，以及訊息的大致結構。這不是弱點——這是 Kerckhoffs 原則——但它意味著密文格式本身就是資訊。設計良好的格式會包含版本位元組、演算法識別碼、金鑰識別碼和 nonce，讓解密方能知道該怎麼做。攻擊者看到這些欄位，就知道你用什麼演算法、哪些金鑰在使用中，可以據此部署攻擊。

最後，加密無法隱藏兩段密文之間的關係。如果你用確定性方案把同一段明文加密兩次，兩段密文會一模一樣，洩露了兩段明文相同。如果你用隨機化方案，兩段密文不同，但攻擊者仍可能靠大小或時序把它們關聯起來。整體教訓是：加密是保護內容的工具，不是保護「通訊這件事實」的工具。需要隱藏訊息存在的系統，必須額外使用掩護流量、混合、填充等技術——即使如此，元數據往往仍然殘存。

## Key Takeaway

Encryption protects the content of a message but not its existence, length, timing, or format, so systems that need to hide metadata must add padding, cover traffic, and other techniques on top of the cipher itself.

## Related Concepts
- Traffic Analysis
- Padding and Length Hiding

## Diagram
```mermaid
flowchart TD
    A[Plaintext Message] --> B[Encryption Using Known Algorithm]
    B --> C[Ciphertext on Wire]
    C --> D[Metadata Visible]
    D --> E[Length and Size Leak]
    D --> F[Timing and Sender Leak]
    D --> G[Algorithm and Format Known]
    E --> H[Defence Padding and Fixed Size Cells]
    F --> H
    G --> H
```
