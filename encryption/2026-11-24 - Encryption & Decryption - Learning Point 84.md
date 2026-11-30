---
title: "2026-11-24 - Encryption & Decryption - Learning Point 84"
tags:
  - learning
  - encryption
created: 2026-11-24
---

# Why Ciphertext Length Leaks Information: Traffic Analysis and Length Hiding

## English

Even when a cipher is mathematically perfect, the ciphertext still has a measurable size, and size is metadata that encryption does not hide. If an attacker watches a network link and sees a burst of exactly 4,096 bytes leaving your machine every time you type a message of a certain length, they can infer something about what you sent without decrypting a single byte. This is why encrypted messaging systems worry about message-length leakage: a fixed-length ciphertext is itself a signal. Classic work on traffic analysis shows that simply knowing the length and timing of encrypted packets can reveal which web pages a user visits, because each page loads a distinctive pattern of resources of distinctive sizes. The cipher is doing its job; the shape of the data around it is not.

The standard defence is padding: append random or structured bytes to the plaintext before encryption so that the ciphertext length falls into a coarse bucket rather than an exact value. A simple scheme rounds every message up to the next multiple of, say, 256 bytes. A more careful scheme uses a distribution of padding sizes chosen so that an observer cannot statistically distinguish a short message from a long one — for example, always padding to one of a small set of fixed sizes, or sampling the target length from a known distribution and padding to that. The trade-off is bandwidth and storage: padding to a maximum size wastes space on every small message.

Length hiding is not the same as content hiding, and they are often handled at different layers. A block cipher mode like AES-CBC or AES-GCM produces ciphertext whose length is essentially the plaintext length plus a small fixed overhead (an IV and, for GCM, a 16-byte tag). Nothing in the cipher itself rounds up. So if you want length hiding, you must add it explicitly — either in the application protocol (padding the message before handing it to the cipher) or in the transport (fixed-size cells, as used in some anonymity networks).

A subtlety: padding must itself be authenticated, otherwise an attacker can strip it or manipulate it and observe how the receiver reacts, which is a padding-oracle-style leak. In practice you pad first, then encrypt and authenticate the padded plaintext, so any tampering with the padding is caught by the integrity check before the receiver ever tries to remove it. The receiver must also handle malformed padding without revealing whether the failure was a padding problem or an authentication problem.

For most everyday applications, length leakage is a minor concern compared to getting the cryptography itself right, and you should not over-engineer. But for messaging, anonymity systems, and anything where the set of possible messages is small (a yes/no vote, a specific file download), length is a real side channel. The lesson is that encryption protects the contents of a message, not the fact that a message of a certain size was sent at a certain time to a certain place.

## 中文

即使密碼學演算法在數學上完美無瑕，密文本身仍然有可量度的長度，而長度就是加密無法隱藏的元資料（metadata）。假設攻擊者監察一條網絡連線，每次你輸入某個長度的訊息，就看到剛好 4,096 位元組的資料離開你的機器，那麼即使他一個位元組都解不開，也能推斷你大概傳了什麼。這就是為何加密通訊系統會關注訊息長度洩漏：固定長度的密文本身就是一種訊號。經典的流量分析（traffic analysis）研究顯示，單憑觀察加密封包的長度與時間，就足以推斷使用者瀏覽了哪些網頁，因為每個頁面載入的資源大小與次序都有獨特模式。密碼演算法盡了本份，但資料周圍的「形狀」並沒有。

標準的防禦方法是填充（padding）：在加密之前，於明文尾部加上隨機或結構化的位元組，令密文長度落入粗略的分級區間，而不是精確數值。簡單的做法是把每條訊息向上取整到下一個 256 位元組的倍數。較嚴謹的做法則採用特定分佈的填充長度，令觀察者無法在統計上區分短訊息與長訊息——例如永遠填充到少數幾個固定大小之一，或從已知分佈抽取目標長度再填充至該長度。代價是頻寬與儲存：若一律填充到最大長度，每條小訊息都會浪費空間。

長度隱藏並不等同於內容隱藏，兩者往往在不同層處理。像 AES-CBC 或 AES-GCM 這類分組密碼模式，產生的密文長度基本上等於明文長度加上少量固定開銷（一個 IV，GCM 另加 16 位元組認證標籤）。密碼本身不會自動向上取整。因此若想要長度隱藏，就必須明確加上——要麼在應用協定中（交給密碼前先填充訊息），要麼在傳輸層（例如某些匿名網絡使用的固定大小細胞）。

有一個微妙之處：填充本身也必須被認證，否則攻擊者可以剝除或篡改填充，再觀察接收方的反應，這就變成填充預言機（padding oracle）式的洩漏。實務上的做法是先填充，再加密並認證填充後的明文，這樣任何對填充的篡改都會在接收方嘗試移除填充之前被完整性檢查攔下。接收方亦必須在處理格式錯誤的填充時，不透露失敗原因是填充問題還是認證問題。

對大多數日常應用而言，相對於把密碼學本身做對，長度洩漏屬於次要問題，不應過度設計。但對於即時通訊、匿名系統，以及任何「可能訊息集合很小」的場景（例如是／否投票、下載某個特定檔案），長度就是真實的側通道。教訓是：加密保護訊息的內容，但不保護「某個大小的訊息在某個時間被送到某個地方」這個事實。

## Key Takeaway

Encryption hides content but not length, so if message size itself reveals information, you must pad deliberately — and authenticate the padding.

## Related Concepts
- Traffic analysis
- Padding oracle attacks

## Diagram
```mermaid
flowchart TD
    A[Plaintext Message] --> B[Padding Scheme]
    B --> C[Bucketed Plaintext]
    C --> D[Block Cipher Encrypt]
    D --> E[Ciphertext Fixed Length Bucket]
    E --> F[Network Observer]
    F --> G[Length Leak Reduced]
    B --> H[Bandwidth Cost]
```
