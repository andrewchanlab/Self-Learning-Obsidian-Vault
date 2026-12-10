---
title: "2026-12-06 - Encryption & Decryption - Learning Point 122"
tags:
  - learning
  - encryption
created: 2026-12-06
---

# Why Decryption Must Be Deterministic and Reproducible

## English

Encryption is allowed to be creative. It can pick a fresh random nonce, pad to a block boundary, chunk a large file, or choose a different key from a keyring. Decryption has no such freedom: given the same ciphertext, the same key, and the same algorithm parameters, it must produce exactly the same plaintext, every time, on every machine, forever. This asymmetry — creative encryption, rigid decryption — is a design constraint that shapes almost everything about how ciphertext formats are built, and ignoring it produces bugs that only appear months later on a different server.

Start with the parameters. A ciphertext produced with AES-256-GCM cannot be decrypted with AES-128-GCM, with ChaCha20-Poly1305, or with a different nonce. Those parameters are not optional hints; they are part of the key material in the broad sense. If a system generates ciphertext without recording which algorithm, key version, and nonce were used, the decryptor is left guessing, and guessing means either trying every combination (slow and dangerous) or failing. This is why real ciphertext blobs carry a header: an algorithm identifier, a key ID, a nonce, and often a format version. The header is the decryptor's instruction manual, and it must be written at encryption time because it cannot be reconstructed later.

Reproducibility also depends on the environment. Consider a file encrypted on one machine and decrypted on another with a different byte order, a different character encoding assumption, or a different implementation of the same algorithm. A correct implementation of a standard algorithm like AES or ChaCha20 will produce identical output across platforms — that is what test vectors exist to prove. But the surrounding code is where divergence creeps in: how strings are converted to bytes (UTF-8 versus UTF-16), how numbers are serialized, whether line endings are normalized, whether a JSON serializer sorts keys. If any of that varies between encryptor and decryptor, the plaintext you recover is not the plaintext you started with, even though the cipher performed flawlessly.

There is also the question of partial data. A large file may be encrypted in chunks so it can be streamed or randomly accessed. Each chunk needs its own nonce and its own authentication tag, and the decryptor needs to know the chunk size, the order, and how the final partial chunk was handled. If two implementations disagree about whether the last chunk is padded or truncated, or whether chunk indices start at zero or one, decryption of the final block fails while the rest succeeds — a subtle bug that only shows up on files whose length is not a multiple of the chunk size. This is why chunked formats specify these details precisely and why test vectors for them include edge cases like empty input and non-aligned lengths.

Finally, reproducibility is a security property, not just a convenience. If decryption could vary — say, by accepting multiple interpretations of the same ciphertext — an attacker might craft a ciphertext that decrypts to one thing in one component and something else in another, a class of bug sometimes called a parser differential. The safest posture is that a given ciphertext has exactly one valid interpretation, and anything else is rejected. Deterministic decryption is boring, and boring is exactly what you want on the side of the system that releases secrets.

## 中文

加密可以有創意。佢可以揀一個全新嘅隨機 nonce、填充到區塊邊界、將大檔案分塊，或者由 keyring 揀一條唔同嘅鎖匙。解密就冇咁嘅自由：同一個密文、同一條鎖匙、同一組演算法引數，佢必須每次、喺每部機器、永遠都產生完全相同嘅明文。呢種不對稱——加密有創意、解密死板——係一個設計約束，幾乎塑造咗密文格式嘅一切；忽略佢就會產生一啲幾個月後喺另一部伺服器先出現嘅 bug。

由引數講起。用 AES-256-GCM 產生嘅密文，唔可以用 AES-128-GCM、ChaCha20-Poly1305，或者另一個 nonce 去解密。呢啲引數唔係可有可無嘅提示；喺廣義上佢哋係鎖匙材料嘅一部分。如果一個系統產生密文嗰陣冇記錄用咗邊個演算法、邊個鎖匙版本、邊個 nonce，解密方就只能靠猜，而猜就意味住要麼試勻所有組合（慢而且危險），要麼失敗。呢個就係點解真實嘅密文 blob 會帶一個標頭：演算法識別碼、鎖匙 ID、nonce，有時仲有格式版本。標頭係解密方嘅說明書，佢必須喺加密嗰陣寫低，因為之後冇辦法重建。

可重現性亦取決於環境。想像一個檔案喺一部機器加密，喺另一部機器解密，而兩部機嘅位元組序唔同、假設嘅字元編碼唔同，或者同一個演算法嘅實作唔同。一個正確實作嘅標準演算法（例如 AES 或 ChaCha20）喺唔同平臺會產生完全相同嘅輸出——測試向量（test vectors）就係用嚟證明呢一點。但周圍嘅程式碼先係分歧嘅溫床：字串點樣轉成位元組（UTF-8 對 UTF-16）、數字點樣序列化、行尾有冇正規化、JSON 序列化器有冇排序 key。如果呢啲嘢喺加密方同解密方之間有任何差異，你解出嚟嘅明文就唔係你當初嘅明文，即使密碼演算法本身完美無瑕。

仲有部分資料嘅問題。一個大檔案可能會分塊加密，以便串流或者隨機存取。每一塊都需要自己嘅 nonce 同自己嘅認證標籤，而解密方需要知道塊大小、次序，以及最後一塊不完整嘅資料點樣處理。如果兩個實作對於最後一塊係填充定截斷、或者塊索引由零定一開始有分歧，最後一塊嘅解密就會失敗，而其餘部分成功——呢個係一個微妙嘅 bug，只會喺檔案長度唔係塊大小整數倍嗰陣出現。呢個就係點解分塊格式會精確定義呢啲細節，以及點解佢哋嘅測試向量會包含空輸入同非對齊長度呢啲邊界情況。

最後，可重現性係一個安全屬性，唔止係方便。如果解密可以有多種變化——例如接受同一個密文嘅多種解讀——攻擊者就可能炮製一個密文，喺一個元件解密成一樣嘢，喺另一個元件解密成另一樣嘢，呢類 bug 有時叫做解析器差異（parser differential）。最安全嘅姿態係：一個畀定嘅密文只有一個有效解讀，其他一律拒絕。確定性嘅解密好悶，而喺會放出秘密嘅嗰一邊，悶正正就係你想要的。

## Key Takeaway

Encryption may make choices, but decryption must reproduce them exactly — so everything needed to reverse the process (algorithm, key ID, nonce, chunking rules) has to be recorded in the ciphertext itself.

## Related Concepts
- Ciphertext Format Design
- Interoperability and Test Vectors

## Diagram
```mermaid
flowchart TD
    A[Encryption Creative] --> B[Choose Algorithm]
    A --> C[Pick Random Nonce]
    A --> D[Select Key Version]
    B --> E[Ciphertext Header]
    C --> E
    D --> E
    E --> F[Decryption Rigid]
    F --> G[Same Plaintext Every Time]
    F --> H[Cross Platform Reproducible]
```
