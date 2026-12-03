---
title: "2026-12-03 - Encryption & Decryption - Learning Point 112"
tags:
  - learning
  - encryption
created: 2026-12-03
---

# Streaming Decryption: Why You Cannot Always Wait for the Whole File

## English

When you decrypt a small message, you can afford to load the entire ciphertext into memory, verify the tag, and then hand back the plaintext. When you decrypt a 50 GB video stream, a database backup, or a live network connection, that approach falls apart: you cannot buffer the whole thing, and you cannot wait minutes before showing the first byte. Streaming decryption solves this, and the way it works reveals a subtle tension between safety and usability.

The core problem is that authenticated encryption is all-or-nothing at the message level. With AES-GCM, the tag covers the entire ciphertext, so you only know the data is intact after processing every byte. If you decrypt and display data as it arrives, you are releasing unauthenticated plaintext — exactly what the tag was supposed to prevent. An attacker who can inject bytes into the stream could feed you garbage that you show to the user before the final tag check fails.

The standard solution is chunked encryption: split the plaintext into fixed-size chunks (say 64 KB), encrypt each chunk as its own AEAD message with its own nonce and tag, and make the chunk position part of what is authenticated so chunks cannot be reordered or dropped undetected. In practice the chunk counter is usually carried in the nonce rather than in the associated data — age's STREAM construction puts an 11-byte big-endian chunk counter plus a final-chunk flag in the nonce, and Tink's STREAM AEAD likewise derives its per-chunk nonce from a counter. On decryption you can verify and release one chunk at a time. This is how formats like age, Tink's streaming AEAD, and many disk-encryption layers work. The cost is a little extra overhead per chunk and the need to handle the final partial chunk carefully.

A second concern is seeking. If a user wants to jump to minute 40 of a video, you should not have to decrypt the first 39 minutes. Chunked formats allow this because each chunk is independently addressable: compute which chunk contains the offset, decrypt just that chunk, and skip the rest. This is why chunk size matters — small chunks give fine-grained seeking but more overhead, large chunks the reverse. Disk encryption formats often use sector-sized chunks precisely so random reads stay cheap.

Finally, streaming decryption forces you to decide what to do with data you have already released when a later chunk fails. You cannot un-show a video frame. The practical answer is to authenticate the header and the first chunk strictly before releasing anything, treat later failures as a fatal error that tears down the connection, and log the event. Streaming crypto is a good example of a general principle: when the safe answer and the fast answer conflict, the design has to make the trade-off explicit rather than letting it happen by accident.

## 中文

當你解密一條細訊息，你可以將整個密文載入記憶體、驗證標籤，然後先交還明文。但當你解密一條 50 GB 嘅影片串流、一個資料庫備份，或者一條即時網絡連線，呢個做法就崩潰：你冇辦法緩衝成個檔案，亦冇辦法等幾分鐘先顯示第一個位元組。串流解密就係為咗解決呢個問題，而佢嘅運作方式揭示咗安全同可用性之間一個微妙嘅張力。

核心問題係：認證加密喺訊息層面係全有或全無。用 AES-GCM 嘅話，標籤覆蓋整個密文，所以你要處理完每一個位元組，先知道資料有冇被改動。如果你邊收邊解密邊顯示，你其實喺度釋放未經認證嘅明文——正正就係標籤本來要阻止嘅情況。一個可以將位元組注入串流嘅攻擊者，可以喂你一堆垃圾，而你喺最後標籤驗證失敗之前就已經展示畀用戶睇。

標準解法係分塊加密（chunked encryption）：將明文切成固定大小嘅塊（例如 64 KB），每一塊當成一條獨立嘅 AEAD 訊息，各自有 nonce 同標籤，並且令塊嘅位置成為受保護內容一部分，令塊唔可以被重排或者悄悄刪除。實務上塊計數器通常係放喺 nonce 度而唔係關聯資料（associated data）入面——age 嘅 STREAM 構造將 11 位元組 big-endian 塊計數器同一個 final-chunk 旗標放喺 nonce，Tink 嘅 STREAM AEAD 亦係由計數器導出每塊嘅 nonce。解密時你可以逐塊驗證、逐塊釋放。age、Tink 嘅串流 AEAD，以及好多磁碟加密層都係咁做。代價係每塊多一點開銷，同埋要小心處理最後一塊唔完整嘅資料。

第二個關注點係隨機存取（seeking）。如果用戶想跳到影片第 40 分鐘，你唔應該要解密頭 39 分鐘。分塊格式令呢件事可行，因為每一塊都可以獨立定位：計出偏移量落喺邊一塊、只解密嗰一塊、跳過其餘。呢個就係塊大小咁重要嘅原因——塊細可以提供精細跳轉但開銷多，塊大就相反。磁碟加密格式通常用磁區大小做塊，正正就係為咗令隨機讀取保持便宜。

最後，串流解密迫使你要決定：當之後某一塊驗證失敗，你已經釋放咗嘅資料點算？你冇辦法「唔顯示」一格影片畫面。實務上嘅答案係：喺釋放任何資料之前，嚴格認證標頭同第一塊；之後嘅失敗就當成致命錯誤，直接中斷連線並記錄事件。串流加密係一個好例子，說明一個通用原則：當安全答案同快速答案衝突時，設計必須將呢個取捨明確化，而唔係等佢意外發生。

## Key Takeaway

Large-scale decryption requires chunked, individually authenticated pieces so you never release unverified plaintext and can still seek efficiently.

## Related Concepts
- Encrypting Files and Streams
- Authenticated Encryption (AEAD)

## Diagram
```mermaid
flowchart TD
    A[Plaintext Stream] --> B[Split Into Fixed Size Chunks]
    B --> C[Encrypt Each Chunk With Own Nonce And Tag]
    C --> D[Add Chunk Index To Associated Data]
    D --> E[Send Chunks In Order]
    E --> F[Receive One Chunk]
    F --> G[Verify Tag And Release Chunk]
    G --> H[Seek By Decrypting Only Target Chunk]
```
