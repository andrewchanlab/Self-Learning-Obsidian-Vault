---
title: "2026-12-01 - Encryption & Decryption - Learning Point 95"
tags:
  - learning
  - encryption
created: 2026-12-01
---

# Cryptography Is Mostly About What You Do Not Send

## English

Beginners focus on the bytes that get scrambled. Practitioners focus on everything around them: what gets logged, what gets cached, what gets measured, and what gets left behind. Encryption protects the content of a message, but the shape of a conversation — who talked to whom, when, how often, how many bytes — is often far more revealing than the words. This is the metadata problem, and it is not solved by stronger ciphers.

Consider an encrypted chat. The messages are unreadable, but the server still sees that Alice connected at 09:00, sent 4 KB, received 12 KB, and disconnected at 09:47. If Alice is a journalist and the timing correlates with a known event, the metadata alone can confirm a source. Length is also a channel: encrypting 'yes' and 'no' produces different-sized ciphertexts, and repeated observation reveals the answer without ever breaking the cipher. Real systems pad messages to fixed sizes precisely to blunt this.

Logs are the same story from the other direction. A well-meaning developer logs the request body for debugging, and now the plaintext of every message sits in a log aggregator with weaker access controls than the database it came from. Encryption at rest protects the disk, but the log pipeline copied the data somewhere else first. The cipher did its job; the system around it undid the work.

Even randomness can leak. If your program generates a nonce by reading the clock, an attacker who knows roughly when a message was sent can narrow the search space enormously. If your key generation uses a predictable seed, the key may be strong in theory and weak in practice. The cipher never failed — the environment fed it bad inputs.

So the honest framing is this: encryption is one control among many, and it only protects what actually stays inside the cipher. Everything that touches the plaintext before encryption or after decryption is outside its reach. Good cryptographic design therefore starts with a data-flow diagram, not with an algorithm choice. Ask where the plaintext lives, who can read it, and what copies exist. The answers usually matter more than whether you picked AES-256 or ChaCha20.

## 中文

初學者會專注喺嗰啲被攪亂嘅位元組。實務工作者就專注喺佢哋周圍嘅一切：乜嘢會被記錄、乜嘢會被快取、乜嘢會被量度、乜嘢會被留低。加密保護訊息嘅內容，但一段對話嘅形狀——邊個同邊個講過嘢、幾時、幾密、幾多位元組——好多時比字面內容更加暴露。呢個就係後設資料問題，而更強嘅密碼都解決唔到。

想像一個加密聊天。訊息係讀唔到嘅，但伺服器仍然見到：Alice 喺 09:00 連線、送咗 4 KB、收咗 12 KB、09:47 斷線。如果 Alice 係記者，而時間又同某件已知事件吻合，單靠後設資料就足以確認訊息來源。長度亦都係一條通道：加密「係」同「唔係」會產生唔同大細嘅密文，重複觀察就可以喺唔破解密碼嘅情況下知道答案。真實系統會將訊息填充到固定大小，正正就係為咗鈍化呢個問題。

記錄（log）就係同一件事嘅另一面。一個好心嘅開發者為咗除錯而記錄請求內容，於是每條訊息嘅明文就坐咗喺一個存取控制比原本資料庫更弱嘅 log 聚合器入面。靜態加密保護咗磁碟，但 log 管道早就將資料複製到第二個地方。密碼做咗佢嘅工作；係佢周圍嘅系統抵銷咗呢份努力。

連隨機性都會洩漏。如果你嘅程式靠讀時鐘嚟產生 nonce，一個大約知道訊息幾時送出嘅攻擊者，就可以大幅收窄搜尋空間。如果你嘅金鑰產生用咗可預測嘅種子，條金鑰理論上強、實際上弱。密碼本身從未失敗——係環境餵咗壞輸入俾佢。

所以誠實嘅講法係：加密只係眾多控制之一，佢只保護真正留喺密碼入面嘅嘢。凡係喺加密之前或解密之後接觸到明文嘅嘢，都喺佢嘅觸及範圍之外。所以好嘅密碼學設計係由資料流圖開始，唔係由揀演演算法開始。問嚇明文住喺邊、邊個睇得到、有幾多份副本存在。答案好多時比起你揀咗 AES-256 定 ChaCha20 更加重要。

## Key Takeaway

Encryption protects content, not context — metadata, logs, message lengths, and timing leaks usually reveal more than the ciphertext ever will.

## Related Concepts
- End-to-End Encryption: Threat Models and Why Metadata Still Leaks
- Why Ciphertext Length Leaks Information

## Diagram
```mermaid
flowchart TD
    A[Message Content] --> B[Encryption]
    B --> C[Unreadable Ciphertext]
    C --> D[Metadata Remains Visible]
    D --> E[Timing And Size Leaks]
    D --> F[Logs And Caches Leak]
    D --> G[Weak Randomness Leaks]
    E --> H[Conversation Shape Revealed]
    F --> H
    G --> H
```
