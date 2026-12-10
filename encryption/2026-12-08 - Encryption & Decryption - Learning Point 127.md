---
title: "2026-12-08 - Encryption & Decryption - Learning Point 127"
tags:
  - learning
  - encryption
created: 2026-12-08
---

# Compression Before Encryption: Why Order Matters and What It Leaks

## English

Many systems compress data before encrypting it, and the order — compress then encrypt — is not arbitrary. Compression works by finding redundancy: repeated substrings, common patterns, predictable sequences. Encryption works by destroying all patterns so the output looks like uniform noise. If you encrypt first and then compress, the compressor sees only high-entropy noise and cannot find anything to exploit, so the file may even grow slightly. If you compress first and then encrypt, the compressor can shrink the plaintext substantially, and the cipher then hides the compressed bytes. So the standard advice is: compress, then encrypt. This is why file formats like ZIP with AES encryption, and protocols like TLS with compression, historically applied compression on the plaintext side.

But compression before encryption has a subtle and dangerous consequence: the size of the ciphertext leaks information about the plaintext. Compression is content-dependent — a highly repetitive plaintext compresses to a small output, an incompressible one stays large. Since encryption preserves length (modulo padding and tags), the ciphertext length is a side channel that reveals something about the plaintext's structure, even though the bytes themselves are unreadable. An attacker who can observe ciphertext lengths can sometimes infer whether a message contains certain repeated content, or roughly how much unique information it carries.

The classic exploitation of this is the CRIME and BREACH attacks against TLS. In these attacks, the adversary can inject chosen plaintext into a compressed-then-encrypted stream — for example, by getting the victim's browser to send a request containing a guessed secret alongside attacker-controlled text. If the guess matches the secret, the compressor finds the repetition and the compressed length shrinks; if it does not match, the length stays larger. By observing the ciphertext length for many guesses, the attacker recovers the secret one byte at a time, without ever breaking the cipher. The encryption was fine; the leak came from the interaction between compression and encryption.

This is a specific instance of a broader principle: any transformation applied before encryption that depends on the plaintext's content can create a side channel through the ciphertext's observable properties. Length is the most obvious, but timing of compression, memory usage during compression, and even the pattern of block boundaries can leak. The general defense is to avoid compressing data that is mixed with attacker-controlled input, or to pad messages to a fixed size so length carries no information, or to separate secrets from attacker-influenced content so that compression cannot bridge them.

A related but distinct issue is that compression can also be a decompression bomb risk on the decrypting side: a small ciphertext can decrypt to a compressed blob that expands to gigabytes, exhausting memory. Streaming decompressors with size limits are the mitigation. The broader lesson is that encryption is not the only transformation in the pipeline; the steps before and after it — compression, encoding, canonicalization, padding — each interact with the cipher in ways that can either strengthen or undermine the overall guarantee. When you design an encrypted data format, think about the whole pipeline, not just the cipher call.

## 中文

許多系統會先壓縮資料再加密，而「先壓縮、後加密」這個順序並非任意。壓縮的原理是找出冗餘：重複的子字串、共同的樣式、可預測的序列。加密的原理則是摧毀所有樣式，讓輸出看起來像均勻的雜訊。如果你先加密再壓縮，壓縮器只會看到高熵的雜訊，找不到任何可利用的東西，檔案甚至可能略微變大。如果你先壓縮再加密，壓縮器能大幅縮小明文，密碼再把壓縮後的位元組藏起來。所以標準建議是：先壓縮，再加密。這就是為什麼帶 AES 加密的 ZIP 格式，以及歷史上支援壓縮的 TLS，都把壓縮放在明文那一側。

但「先壓縮後加密」有一個微妙而危險的後果：密文的長度會洩漏明文的資訊。壓縮取決於內容——高度重複的明文會壓成很小的輸出，不可壓縮的明文則維持很大。由於加密會保留長度（除了填充與標籤之外），密文長度就成了一條側通道，即使位元組本身無法解讀，它仍透露出明文結構的某些訊息。能觀察密文長度的攻擊者，有時能推斷訊息是否含有某些重複內容，或大約攜帶了多少獨特資訊。

最經典的利用方式是針對 TLS 的 CRIME 與 BREACH 攻擊。在這些攻擊中，對手能把自選的明文注入「先壓縮後加密」的串流——例如誘使受害者的瀏覽器送出一個請求，裡面同時含有猜測的秘密與攻擊者控制的文字。如果猜測命中秘密，壓縮器就會發現重複，壓縮後長度縮小；如果沒命中，長度就維持較大。藉由觀察大量猜測下的密文長度，攻擊者可以一個位元組一個位元組地還原秘密，完全不必破解密碼。加密本身沒問題；洩漏來自壓縮與加密之間的互動。

這是更廣泛原則的一個具體案例：任何在加密前施加、且取決於明文內容的轉換，都可能透過密文可觀察的性質製造側通道。長度是最明顯的，但壓縮的耗時、壓縮期間的記憶體用量，甚至區塊邊界的樣式都可能洩漏。一般的防禦方式是：避免壓縮與攻擊者可控輸入混在一起的資料，或把訊息填充到固定大小使長度不帶資訊，或把秘密與受攻擊者影響的內容隔開，讓壓縮無法在兩者之間搭橋。

另一個相關但不同的問題是：壓縮也可能在解密端形成解壓縮炸彈的風險——一份小密文可能解密成一個膨脹到數 GB 的壓縮塊，耗盡記憶體。防禦方式是使用帶有大小上限的串流解壓器。更廣泛的教訓是：加密不是管線中唯一的轉換；它前後的步驟——壓縮、編碼、正規化、填充——每一個都與密碼互動，可能強化也可能削弱整體的保證。當你設計加密資料格式時，要思考整條管線，而不只是那一次密碼呼叫。

## Key Takeaway

Compress before you encrypt, but remember that compression makes ciphertext length depend on plaintext content — a side channel that attacks like CRIME and BREACH exploit without ever breaking the cipher.

## Related Concepts
- Why Ciphertext Length Leaks Information
- Why Ciphertext Grows: Overhead, Tags, and the Cost of Safety

## Diagram
```mermaid
flowchart TD
    A[Plaintext] --> B[Compress]
    B --> C[Compressed Data]
    C --> D[Encrypt]
    D --> E[Ciphertext]
    E --> F[Length Leak]
    F --> G[Attacker Observes Size]
    G --> H[Guesses Secret Content]
```
