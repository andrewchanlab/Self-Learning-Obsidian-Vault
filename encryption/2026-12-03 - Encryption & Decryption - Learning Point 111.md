---
title: "2026-12-03 - Encryption & Decryption - Learning Point 111"
tags:
  - learning
  - encryption
created: 2026-12-03
---

# Why Ciphertext Grows: Overhead, Tags, and the Cost of Safety

## English

A common mental model is that encryption is a lossless transformation: you put in 1 MB, you get out 1 MB. In practice, almost every real encryption scheme makes the output slightly larger, and understanding exactly why teaches you a lot about how modern cryptography is built. The extra bytes are not waste — each one exists to prevent a specific class of attack.

The first source of overhead is the nonce or initialization vector. Block cipher modes like CBC or CTR need a unique value per message so that encrypting the same plaintext twice produces different ciphertexts. That value does not need to be secret, so it is simply prepended to the output. For AES-GCM the recommended nonce is 12 bytes; for CBC the IV is one full block, 16 bytes. If you choose a random IV, you pay that cost every time you encrypt, no matter how short the message.

The second source is the authentication tag. Authenticated encryption modes like AES-GCM or ChaCha20-Poly1305 append a tag — typically 16 bytes — that lets the decryptor detect any modification to the ciphertext. Without it, an attacker could flip bits in transit and the decryptor would happily produce corrupted plaintext. The tag is not optional in a safe design; it is the entire reason the ciphertext can be trusted.

The third source is padding. Block ciphers operate on fixed-size blocks (16 bytes for AES), so modes like CBC require the plaintext to be padded up to a block boundary. Encrypting a 1-byte message under AES-CBC actually produces 16 bytes of ciphertext plus the IV. Newer modes like CTR and GCM turn the block cipher into a stream and avoid padding, which is one reason they are preferred for variable-length data.

Finally, real systems add their own envelope: an algorithm identifier, a key ID, a version byte, maybe a length field. A 32-byte secret encrypted for storage might come out as 80 or 100 bytes on disk. This is normal and healthy. When you design a storage format, budget for the overhead up front — never assume ciphertext length equals plaintext length, and never let a length check reject a legitimately encrypted record because it is a few dozen bytes larger than expected.

## 中文

很多人有個直覺：加密係一種無損轉換，你輸入 1 MB，輸出就係 1 MB。但實際上，幾乎所有真實世界嘅加密方案都會令輸出稍微變大，而理解背後嘅原因，正正係了解現代密碼學點樣建構嘅好機會。多出嚟嘅位元組唔係浪費——每一個都係為咗阻止某一類特定攻擊而存在。

第一個開銷來源係 nonce 或者初始化向量（IV）。CBC 或 CTR 呢類分組密碼模式，需要每條訊息有一個獨一無二嘅值，令同一段明文加密兩次都會得出唔同嘅密文。呢個值唔需要保密，所以通常直接放喺輸出嘅最前面。AES-GCM 建議用 12 位元組 nonce；CBC 嘅 IV 就係一整個分組，即 16 位元組。如果你揀用隨機 IV，咁每次加密都要付呢個成本，無論訊息幾短都一樣。

第二個來源係認證標籤（authentication tag）。AES-GCM 或 ChaCha20-Poly1305 呢類認證加密模式，會喺尾部附加一個標籤——通常 16 位元組——令解密方可以偵測到密文有冇被改動。冇咗佢，攻擊者可以喺傳輸途中反轉幾個位元，而解密方會若無其事咁輸出被汙染嘅明文。喺安全設計入面，標籤唔係可選項；佢正正就係密文值得信任嘅全部理由。

第三個來源係填充（padding）。分組密碼以固定大小嘅分組運作（AES 係 16 位元組），所以 CBC 呢類模式要求明文先填充到分組邊界。用 AES-CBC 加密一條 1 位元組嘅訊息，實際會產生 16 位元組密文，再加埋 IV。CTR 同 GCM 呢類較新嘅模式，會將分組密碼變成串流密碼，避免填充，呢個亦係佢哋更適合處理長度可變資料嘅原因之一。

最後，真實系統會再加自己嘅外層：演算法識別碼、金鑰 ID、版本位元組，可能仲有長度欄位。一個 32 位元組嘅密鑰，加密儲存之後可能變成 80 或 100 位元組。呢個係正常而且健康嘅現象。當你設計儲存格式時，要預先預留開銷——千萬唔好假設密文長度等於明文長度，亦唔好因為一條合法嘅加密記錄比預期大幾十位元組就拒絕佢。

## Key Takeaway

Ciphertext is almost always larger than plaintext because nonces, authentication tags, padding, and format headers each exist to prevent a specific attack.

## Related Concepts
- Authenticated Encryption (AEAD)
- The Anatomy of a Ciphertext

## Diagram
```mermaid
flowchart TD
    A[Plaintext] --> B[Add Nonce or IV]
    B --> C[Add Padding if Block Mode]
    C --> D[Encrypt with Key]
    D --> E[Append Auth Tag]
    E --> F[Add Envelope Header]
    F --> G[Ciphertext Larger]
    G --> H[Detect Tampering and Reuse]
```
