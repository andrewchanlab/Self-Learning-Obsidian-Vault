---
title: "2026-12-02 - Encryption & Decryption - Learning Point 109"
tags:
  - learning
  - encryption
created: 2026-12-02
---

# Modes of Operation Are Where the Cipher Meets the Real World

## English

A block cipher by itself only encrypts exactly one block — 16 bytes for AES. Real messages are longer, sometimes much longer, and sometimes arrive in pieces. A mode of operation is the recipe for chaining block cipher calls together to handle arbitrary-length data. The mode, not the cipher, determines most of the properties you actually care about: whether the same plaintext yields the same ciphertext, whether you can seek to byte 10,000 of a file, whether tampering is detectable, and how parallelism works.

The simplest mode, ECB (Electronic Codebook), encrypts each block independently. It is famously broken for real data because identical plaintext blocks produce identical ciphertext blocks — the classic demonstration is an image whose outline remains visible after ECB encryption. CBC (Cipher Block Chaining) XORs each plaintext block with the previous ciphertext block before encrypting, so identical blocks now produce different outputs, but it requires an initialization vector and cannot be parallelized for encryption (though decryption can be). CTR (Counter) mode turns the block cipher into a stream cipher by encrypting successive counter values and XORing the result with the plaintext; this enables random access and parallelism but is catastrophically broken if a counter value is ever reused with the same key.

Modern practice converges on authenticated modes: GCM (Galois/Counter Mode) and CCM combine CTR-style encryption with a MAC computed over the ciphertext, producing a tag that detects tampering. This is why AEAD (Authenticated Encryption with Associated Data) modes are the default recommendation — they close the integrity gap that CBC and CTR leave open. The cost is that you must supply a nonce, and nonce discipline becomes a correctness requirement, not a nicety.

Choosing a mode is a design decision with consequences years later. If you need to decrypt a 50 GB file starting at an arbitrary offset, a chained mode forces you to decrypt everything before that offset; CTR or GCM with per-chunk nonces lets you jump directly. If you need to stream data before knowing its length, you cannot use a mode that requires the length up front. If you need to detect tampering, you cannot use a bare encryption mode without adding a MAC.

The practical takeaway is that "AES" is not a complete answer. "AES-GCM with a 96-bit nonce, incremented per message, and a 128-bit tag" is a complete answer. The mode is where cryptographic theory becomes engineering.

## 中文

區塊加密法本身只加密恰好一個區塊——AES 是 16 位元組。真實訊息更長，有時長得多，有時還分段抵達。運作模式（mode of operation）就是把多次區塊加密法呼叫串接起來、以處理任意長度資料的配方。決定你真正在意的大部分性質的，是模式而非加密法本身：相同的明文是否產生相同的密文、你能否直接跳到檔案的第十萬個位元組、竄改是否可被偵測、平行化如何運作。

最簡單的模式 ECB（電子密碼本）獨立加密每個區塊。它對真實資料惡名昭彰地不安全，因為相同的明文區塊會產生相同的密文區塊——經典示範是一張影像在 ECB 加密後輪廓依然可見。CBC（密碼區塊鏈結）在加密前把每個明文區塊與前一個密文區塊做 XOR，於是相同區塊現在產生不同輸出，但它需要初始向量，且加密無法平行化（解密則可以）。CTR（計數器）模式把區塊加密法變成串流加密法：加密連續的計數器值，再與明文做 XOR；這帶來隨機存取與平行化，但若同一個計數器值在同一密鑰下被重用，就會災難性地失效。

現代實務收斂到認證模式：GCM（Galois/計數器模式）與 CCM 把 CTR 式加密與對密文計算的 MAC 結合，產生可偵測竄改的標籤。這正是 AEAD（帶關聯資料的認證加密）模式成為預設建議的原因——它們補上了 CBC 與 CTR 留下的完整性缺口。代價是你必須提供 nonce，而 nonce 紀律成為正確性的必要條件，而非可有可無的講究。

選擇模式是會在多年後產生後果的設計決定。若你要從任意位移開始解密一個 50 GB 的檔案，鏈結式模式逼你先解密該位移之前的所有內容；CTR 或使用逐區塊 nonce 的 GCM 則讓你直接跳過去。若你需要在還不知道長度時就串流資料，就不能用需要事先知道長度的模式。若你需要偵測竄改，就不能用裸的加密模式而不加 MAC。

實務上的結論是：「AES」不是完整的答案。「使用 96 位元 nonce、逐訊息遞增、128 位元標籤的 AES-GCM」才是完整的答案。模式正是密碼學理論變成工程的地方。

## Key Takeaway

The mode of operation, not the block cipher, determines the properties your system actually gets — treat the mode choice as a first-class design decision.

## Related Concepts
- Block Ciphers and Modes of Operation: How One Fixed-Size Function Becomes a Full Encryption Scheme
- Authenticated Encryption (AEAD): AES-GCM, ChaCha20-Poly1305, and Nonce Discipline

## Diagram
```mermaid
flowchart TD
    A[Plaintext Blocks] --> B[ECB Mode]
    B --> C[Same Blocks Same Ciphertext]
    A --> D[CBC Mode]
    D --> E[XOR With Previous Ciphertext]
    A --> F[CTR Mode]
    F --> G[Encrypt Counter XOR Plaintext]
    G --> H[AEAD GCM CCM Adds Tag]
```
