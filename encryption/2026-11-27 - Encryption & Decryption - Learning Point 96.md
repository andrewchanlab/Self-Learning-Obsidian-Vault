---
title: "2026-11-27 - Encryption & Decryption - Learning Point 96"
tags:
  - learning
  - encryption
created: 2026-11-27
---

# The Ciphertext Format Is a Contract Between Two Programs

## English

A ciphertext is almost never just the raw output of a cipher. In real systems it is a structured blob: a version byte, an algorithm identifier, the nonce or IV, the actual encrypted bytes, and an authentication tag. That structure exists because the encryptor and the decryptor are separate programs, often written by different people, deployed at different times, and running on different machines. The format is the contract they both agree to honour. If the encryptor writes a header the decryptor does not understand, decryption fails even though the math is perfect.

Think of it like a parcel. The cipher is the locked box, but the box still needs a shipping label: who it is for, which courier, which handling instructions. Without the label, the box arrives but nobody knows what to do with it. The nonce tells the decryptor how to initialise the cipher. The algorithm ID tells it which cipher to use at all. The version byte tells it which layout of the header to expect, so that a future encryptor can change the format without breaking older decryptors.

This is why you should never hand-roll a ciphertext layout and then assume it will be readable forever. A good format is explicit and self-describing: every field is length-prefixed or fixed-size, every byte has a documented meaning, and unknown versions are rejected loudly rather than guessed at. Silent guessing is how you get a decryptor that misinterprets a v2 blob as a v1 blob and produces garbage that happens to pass a length check.

The practical consequence is that the format needs its own tests. You want golden test vectors: known plaintext, known key, known nonce, and the exact expected ciphertext bytes. If a refactor changes the byte layout by accident, the golden vector fails immediately. Without such vectors, a subtle change in field ordering can go unnoticed for months until a decryptor in another language or another version of the codebase tries to read it.

Finally, remember that the format is also a security boundary. The decryptor must treat every field as attacker-controlled input: check lengths before allocating buffers, reject truncated tags, and never trust a version byte to imply a length. The ciphertext is not a friendly message from your own program; it is bytes that arrived from somewhere you do not control.

## 中文

密文幾乎唔會淨係得密碼演算法嘅原始輸出。喺真實系統入面，佢係一個有結構嘅 blob：一個版本位元組、一個演算法標識、nonce 或者 IV、真正加密咗嘅位元組，同埋一個認證標籤（authentication tag）。呢個結構之所以存在，係因為加密器同解密器係兩個唔同嘅程式，好多時由唔同人寫、喺唔同時間部署、喺唔同機器上面行。個格式就係佢哋雙方同意遵守嘅合約。如果加密器寫咗一個解密器唔明嘅標頭，就算數學上完美無瑕，解密都會失敗。

可以想像成一個包裹。密碼演算法係個鎖咗嘅箱，但個箱仲需要一張寄件標籤：寄俾邊個、用邊間速遞、有咩處理指示。冇咗張標籤，個箱送到嚟但冇人知點處理。Nonce 話俾解密器知點樣初始化個密碼。演算法 ID 話俾佢知究竟用邊個密碼。版本位元組就話俾佢知應該預期邊種標頭佈局，咁將來嘅加密器就可以改格式而唔會整爛舊嘅解密器。

所以，你千祈唔好自己亂咁砌一個密文佈局，然後假設佢永遠都讀得返。一個好嘅格式應該係明確而且自我描述嘅：每個欄位都有長度前綴或者固定大細，每個位元組都有文件講明意思，未知嘅版本要大聲拒絕而唔係靠估。靜靜雞靠估，就係點樣會出現一個解密器將 v2 blob 當成 v1 blob 嚟解，出咗一堆垃圾但咁啱過到長度檢查。

實際後果就係，個格式需要自己嘅測試。你要有 golden test vectors：已知嘅明文、已知嘅密鑰、已知嘅 nonce，同埋預期嘅確切密文字節。如果一次重構唔小心改咗位元組佈局，golden vector 會即刻 fail。冇呢啲 vector 嘅話，欄位次序嘅微細改動可以幾個月都冇人發現，直到另一個語言或者另一個版本嘅解密器試圖讀取先爆煲。

最後要記住，個格式同時係一條安全邊界。解密器必須將每個欄位都當成攻擊者控制嘅輸入：配置緩衝區之前檢查長度、拒絕被截斷嘅標籤、永遠唔好因為版本位元組就推斷長度。密文唔係你個程式自己發出嘅友善訊息；佢係由你控制唔到嘅地方嚟到嘅位元組。

## Key Takeaway

A ciphertext is a structured contract between encryptor and decryptor, so its byte layout must be explicit, versioned, and tested with golden vectors.

## Related Concepts
- Ciphertext format and versioning
- Parsing untrusted input safely

## Diagram
```mermaid
flowchart TD
    A[Plaintext and Key] --> B[Encryptor Program]
    B --> C[Version Byte]
    B --> D[Algorithm ID]
    B --> E[Nonce or IV]
    B --> F[Encrypted Bytes]
    B --> G[Auth Tag]
    C --> H[Ciphertext Blob]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Decryptor Program]
```
