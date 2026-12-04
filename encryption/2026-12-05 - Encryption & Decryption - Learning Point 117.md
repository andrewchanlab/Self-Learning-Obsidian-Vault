---
title: "2026-12-05 - Encryption & Decryption - Learning Point 117"
tags:
  - learning
  - encryption
created: 2026-12-05
---

# Why Ciphertext Size Is a Giveaway: Length Leaks and What To Do About It

## English

Encryption hides content, not size. If you encrypt a 4 KB salary record and a 400 KB contract, the two ciphertexts differ by roughly the same ratio as the plaintexts, because almost every real cipher is length-preserving up to a small constant overhead. A block cipher mode like AES-CBC pads the plaintext up to a multiple of the block size (16 bytes for AES), so a 100-byte message becomes about 112 bytes of ciphertext. An AEAD scheme adds its authentication tag on top. The point is that the overhead is a fixed or block-quantised amount, not a random amount, so an observer who can measure ciphertext length learns a great deal about plaintext length without breaking any mathematics.

This matters because length is often enough to identify a record. Encrypted database fields that store a boolean flag, a country code, or an enum value produce ciphertexts whose lengths cluster into a handful of buckets; an attacker who knows the schema can map each bucket back to a semantic value. In network traffic, an eavesdropper watching an encrypted session can often distinguish a login page from a video stream from a file download purely from packet sizes and timing, even when the payload is TLS-protected. This family of techniques is called traffic analysis, and it has a long history in signals intelligence.

Defences fall into two broad camps. The first is padding: pad plaintexts to a fixed size before encryption, so all ciphertexts in a class look identical. Padding has costs — it wastes bandwidth and storage, and it must be applied consistently or the padding itself becomes a signal. The second is length hiding at the transport level: fixed-size cells in anonymity networks, cover traffic, or batching requests so that individual sizes disappear into an aggregate. Neither is free, and both add latency.

A subtler issue is that the same plaintext encrypted twice with a randomised scheme produces ciphertexts of the same length. So an attacker who can count ciphertexts can count records even without reading them: how many users in the database, how many messages sent, how many rows in a table. This is a real privacy leak in systems that otherwise claim end-to-end encryption. Metadata like record counts and message frequency is often more revealing than the contents themselves.

For an engineer, the practical lesson is to treat length as part of your threat model. Ask: who can observe ciphertext sizes, and what could they infer from them? If the answer includes "whether a particular user exists" or "how much a customer paid", you need either padding, batching, or a design change that does not expose per-record ciphertexts at all. Encryption is a tool for confidentiality of content; length hiding is a separate problem that needs its own solution.

## 中文

加密隱藏的是內容，不是大小。如果你加密一筆 4 KB 的薪資記錄和一份 400 KB 的合約，兩個密文的長度比例大致與明文相同，因為幾乎所有真實的加密法在長度上都是守恆的，只會多出一個很小的固定開銷。像 AES-CBC 這類區塊加密模式會把明文填充到區塊大小的整數倍（AES 的區塊是 16 位元組），所以 100 位元組的訊息會變成約 112 位元組的密文。AEAD 方案則會在之上再加上認證標籤。重點是這個額外開銷是固定的、或以區塊為單位量化，而不是隨機的，因此任何能測量密文長度的觀察者，不必破解任何數學，就能對明文長度知道很多。

這件事之所以重要，是因為長度往往足以辨識一筆記錄。加密資料庫欄位若儲存的是布林旗標、國別代碼或列舉值，產生的密文長度會聚成少數幾個桶；知道資料表結構的攻擊者，可以把每個桶對應回一個語意值。在網路流量中，竊聽者單憑封包大小與時間，往往就能分辨加密連線是登入頁、影片串流還是檔案下載，即使負載受到 TLS 保護。這類技術統稱流量分析（traffic analysis），在信號情報領域有很長的歷史。

防禦大致分兩派。第一是填充：在加密前把明文補到固定長度，讓同一類的所有密文看起來一模一樣。填充有代價——浪費頻寬與儲存空間，而且必須一致地套用，否則填充本身就成了訊號。第二是在傳輸層做長度隱藏：匿名網路中的固定大小細胞（cell）、掩護流量（cover traffic），或把請求批次化，讓個別大小消失在集合中。兩者都不免費，都會增加延遲。

更微妙的問題是：同一段明文用隨機化方案加密兩次，會產生長度相同的密文。所以能數密文數量的攻擊者，即使讀不到內容，也能數出記錄數：資料庫裡有多少使用者、送出了多少訊息、資料表有多少列。在號稱端對端加密的系統裡，這是真實的隱私洩漏。像記錄筆數與訊息頻率這類元資料，往往比內容本身更具揭露性。

對工程師而言，實務教訓是把長度當成威脅模型的一部分。問自己：誰能觀察密文大小？他們能從中推斷什麼？如果答案包含「某個使用者是否存在」或「某位客戶付了多少錢」，你就需要填充、批次化，或改設計讓每筆記錄的密文根本不外露。加密是保護內容機密的工具；長度隱藏是另一個問題，需要另一套解法。

## Key Takeaway

Encryption hides contents but not sizes, so ciphertext length is metadata that must be handled by padding, batching, or redesign.

## Related Concepts
- Traffic analysis
- Padding schemes

## Diagram
```mermaid
flowchart TD
    A[Plaintext Size] --> B[Cipher Encrypts]
    B --> C[Length Preserving Ciphertext]
    C --> D[Fixed Overhead]
    D --> E[Observable Ciphertext Length]
    E --> F[Traffic Analysis]
    F --> G[Padding Defence]
    F --> H[Length Hiding Defence]
```
