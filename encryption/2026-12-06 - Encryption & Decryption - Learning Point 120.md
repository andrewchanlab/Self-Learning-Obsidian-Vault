---
title: "2026-12-06 - Encryption & Decryption - Learning Point 120"
tags:
  - learning
  - encryption
created: 2026-12-06
---

# Why Decryption Cannot Detect a Wrong Key by Itself

## English

Imagine you find a locked safe and someone hands you a key. You turn it, the door opens, and inside is a pile of shredded paper. Did you have the right key? You cannot tell, because the lock opened either way. Most raw ciphers behave exactly like this: feed them the wrong key and they do not complain, they just produce a different-looking pile of bytes. A block cipher like AES is a permutation — a one-to-one shuffling of all possible 128-bit blocks — so every key maps every ciphertext block to some plaintext block. There is no 'invalid key' state; the math simply outputs something. If you decrypt a JPEG with the wrong AES key, you get 16-byte chunks of random-looking noise, and if you decrypt a text file you get mojibake, not an error message.

This is why real systems almost never trust the cipher alone. They wrap it in structure that makes a wrong key fail loudly. Authenticated encryption (AEAD) appends a tag — a short authentication checksum computed from the key, the nonce, and the ciphertext — and the decryptor recomputes it before releasing any plaintext. A wrong key produces a wrong tag, and the operation aborts. But notice the subtlety: the tag is the thing that detects the error, not the cipher. If you use a mode without authentication (plain AES-CBC with no MAC), you are back to guessing from the shape of the output.

Even with AEAD, the outer format usually adds its own guards. Encrypted file formats and protocols typically include a magic number (a fixed byte sequence like the letters 'SQLite format 3' at the start of a database file), a version byte, a key identifier, and sometimes a plaintext length field. After decryption, the parser checks the magic number first. If the first bytes are not what a valid file should start with, the system can report 'wrong key or corrupt data' with high confidence, even though the cipher itself offered no opinion. This is why a well-designed ciphertext blob is self-describing: the structure around the ciphertext does the bookkeeping the cipher cannot.

The practical lesson is that 'decryption succeeded' is a claim about the wrapper, not about the cipher. When you design a format, decide deliberately how a wrong key should manifest: silent garbage, a clean error, or something in between. Silent garbage is dangerous because downstream code may try to parse it, log fragments of it, or feed it into another system. A loud, early failure is safer, but it must not leak information — the error message should be identical whether the key was wrong, the tag failed, or the padding was malformed, or you have built an oracle for attackers to probe.

Finally, remember that key identity is usually tracked outside the ciphertext. Key identifiers in headers, keyrings that map IDs to keys, and versioned key slots let a decryptor pick the right key before it even tries. The cipher is the last step in a chain of decisions, and by the time you reach it, most of the guessing has already been eliminated by format, metadata, and authentication.

## 中文

想像你搵到一個夾萬，有人遞條鎖匙畀你。你扭一扭，門開咗，入面係一堆碎紙。你究竟有冇用啱鎖匙？你分唔到，因為無論用邊條鎖匙，個鎖都會開。大部分原始密碼演算法就係咁：你畀錯鎖匙佢，佢唔會出聲，只會吐出另一堆睇落一樣咁亂嘅位元組。好似 AES 呢類分組密碼本質上係一個置換（permutation）——將所有可能嘅 128 位元區塊一對一咁重新排列——所以每一條鎖匙都會將每個密文區塊對映到某個明文區塊。根本冇「鎖匙錯誤」呢個狀態，數學運算照樣輸出啲嘢。你用錯嘅 AES 鎖匙去解一張 JPEG，會得到每 16 位元組一截、睇落似隨機噪音嘅嘢；解一個文字檔就會得到亂碼，而唔係錯誤訊息。

所以真正嘅系統幾乎唔會單靠密碼演算法本身。佢哋會喺外面包一層結構，令錯鎖匙會大聲失敗。認證加密（AEAD）會附加一個標籤（tag）——一個由鎖匙、nonce 同密文一齊計出嚟嘅短認證校驗值——解密方會喺放出任何明文之前先重算一次。鎖匙錯，標籤就錯，操作即刻中止。但要留意當中的微妙之處：偵測錯誤嘅係個標籤，唔係密碼演算法。如果你用冇認證嘅模式（例如純 AES-CBC 而冇 MAC），你就又返到靠輸出形狀去猜嘅地步。

即使有 AEAD，外層格式通常都會加自己嘅防線。加密檔案格式同通訊協議通常會包含魔術數字（magic number，即係一串固定位元組，好似資料庫檔案開頭嘅 'SQLite format 3'）、版本位元組、鎖匙識別碼，有時仲有明文長度欄位。解密之後，解析器第一件事就係檢查魔術數字。如果開頭幾個位元組唔係一個有效檔案應有嘅樣，系統就可以好有信心咁報「鎖匙錯誤或者資料損毀」，即使密碼演算法本身乜都冇講。呢個就係點解設計良好嘅密文 blob 會自我描述：密文外面嘅結構負責做密碼演算法做唔到嘅簿記工作。

實際嘅教訓係：「解密成功」呢個講法係關於外層包裝，而唔係關於密碼演算法。當你設計一個格式，要刻意決定錯鎖匙應該以咩形式出現：靜靜雞嘅垃圾、乾淨嘅錯誤，定係兩者之間。靜靜雞嘅垃圾好危險，因為下游程式可能會嘗試解析佢、記錄佢嘅片段，或者餵佢入另一個系統。大聲而及早嘅失敗比較安全，但佢唔可以洩漏資訊——無論係鎖匙錯、標籤驗證失敗，定係填充格式錯誤，錯誤訊息都應該一模一樣，否則你就等於整咗個 oracle 俾攻擊者去試探。

最後，記住鎖匙身份通常係喺密文以外追蹤嘅。標頭入面嘅鎖匙識別碼、將 ID 對映到鎖匙嘅 keyring、以及有版本嘅鎖匙槽，都令解密方可以喺嘗試之前就揀啱鎖匙。密碼演算法只係一連串決定嘅最後一步；去到嗰一步，大部分猜測已經被格式、後設資料同認證消除咗。

## Key Takeaway

A cipher cannot tell you the key was wrong — authenticated tags, magic numbers, and format metadata are what make a bad key fail loudly instead of silently producing garbage.

## Related Concepts
- Authenticated Encryption (AEAD)
- Ciphertext Format Design

## Diagram
```mermaid
flowchart TD
    A[Wrong key supplied] --> B[Decrypt ciphertext]
    B --> C[Raw cipher outputs bytes]
    C --> D[No error raised]
    D --> E[Check AEAD tag]
    E --> F[Tag mismatch abort]
    C --> G[Check magic number]
    G --> H[Format mismatch abort]
```
