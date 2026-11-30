---
title: "2026-11-25 - Encryption & Decryption - Learning Point 89"
tags:
  - learning
  - encryption
created: 2026-11-25
---

# Decryption Is an Attack Surface: Error Messages, Timing, and the Hazards of Being Helpful

## English

It is natural to think of decryption as the safe, boring half of cryptography: the attacker attacks the ciphertext, and the receiver just runs the inverse function. In practice the receiver's decryption path is one of the most exploited surfaces in real systems. The reason is that decryption is where the system learns whether the ciphertext was valid, and any observable difference between "valid" and "invalid" — a different error message, a different response time, a different HTTP status code, a different log line — can be turned into a channel that leaks information about the plaintext or the key.

The classic case is the padding oracle. In CBC mode, the plaintext must be padded to a multiple of the block size, and the receiver typically checks the padding after decrypting. If the receiver returns one error for "bad padding" and another for "bad MAC" (or for "decryption failed" vs "message malformed"), an attacker can submit modified ciphertexts and observe which error comes back, gradually reconstructing the plaintext one byte at a time. The attack does not require breaking the cipher. It only requires the system to be honest about why decryption failed. The fix is to make all failure modes indistinguishable: same error, same timing, same response shape.

Timing is a subtler version of the same problem. If a comparison of the authentication tag exits early on the first mismatched byte, the time taken to reject a tag depends on how many leading bytes were correct. An attacker who can measure that timing precisely enough can learn the correct tag byte by byte. This is why tag comparisons in cryptographic libraries use constant-time comparison routines that always examine every byte, regardless of where the first mismatch occurs. The same principle applies to comparing passwords, session tokens, or any secret where an attacker can submit guesses and measure the response.

Beyond error and timing, there are structural leaks. The length of the ciphertext is visible even if the content is not, and length can reveal a great deal about the plaintext (a short response versus a long one, a known-format message versus free text). Compressed-then-encrypted data is especially dangerous because compression ratio depends on content, which is the basis of attacks that recover secrets from encrypted compressed traffic. The shape of the response, the number of packets, the order of fields, and whether the connection closes early all carry information. Encryption hides the bytes, not the envelope.

The practical guidance for anyone building a decryption path is to treat it like a security boundary, not a convenience function. Validate the tag before doing anything else. Return a single generic failure for all reasons. Use constant-time comparisons for secrets. Do not log detailed failure reasons to a place an attacker can observe. Do not let the response time or size of a failure depend on how far the attacker got. And be suspicious of any code path that says "if decryption fails, fall back to X," because fallbacks are where attackers find the loose thread. The math of the cipher may be sound, but the system that calls it is what actually gets attacked.

## 中文

大家很自然會覺得解密是密碼學裡安全又無聊的那一半：攻擊者去攻擊密文，接收方只是跑個反函式而已。但在實務上，接收方的解密路徑正是真實系統中最常被利用的攻擊面之一。原因是：解密是系統得知密文是否有效的地方，而任何「有效」與「無效」之間可觀察的差異——不同的錯誤訊息、不同的回應時間、不同的 HTTP 狀態碼、不同的日誌行——都可能被變成一個通道，洩漏明文或金鑰的資訊。

最經典的案例是填充預言（padding oracle）。在 CBC 模式中，明文必須填充到區塊大小的整數倍，接收方通常在解密後檢查填充。如果接收方對「填充錯誤」回一種錯，對「MAC 錯誤」回另一種錯（或對「解密失敗」與「訊息格式錯誤」分別回應），攻擊者就能送出改過的密文、觀察哪一種錯誤回來，逐步一個位元組一個位元組地重建明文。這個攻擊不需要破密碼，只需要系統老實說出解密為什麼失敗。修法是讓所有失敗模式無法區分：同樣的錯誤、同樣的時間、同樣的回應形狀。

時間（timing）是同一個問題更細緻的版本。如果驗證標籤的比較在第一個不符的位元組就提早結束，那麼拒絕一個標籤所花的時間就取決於前面有多少位元組是對的。攻擊者只要能精確量測那個時間，就能一個位元組一個位元組地學到正確的標籤。這就是為什麼密碼學函式庫裡的標籤比較會用常數時間比較（constant-time comparison）常式，不論第一個不符出現在哪裡都掃過每一個位元組。同樣的原則適用於比對密碼、工作階段權杖（session token），或任何攻擊者可以送猜測並量測回應的秘密。

除了錯誤訊息與時間，還有結構性的洩漏。密文的長度即使內容看不見也看得到，而長度可以透露很多關於明文的資訊（簡短回應對上冗長回應、已知格式的訊息對上自由文字）。先壓縮再加密的資料尤其危險，因為壓縮率取決於內容，這正是從加密的壓縮流量中還原秘密的那些攻擊的基礎。回應的形狀、封包的數量、欄位的順序、連線是否提早關閉，全都帶著資訊。加密藏住的是位元組，不是信封。

給任何在建置解密路徑的人的實務建議是：把它當成安全邊界，而不是方便函式。先驗證標籤，再做其他任何事。所有失敗原因都回同一個籠統的錯誤。秘密的比對用常數時間。不要把詳細的失敗原因記到攻擊者看得到的地方。不要讓失敗的回應時間或大小取決於攻擊者進行到哪裡。並且對任何寫著「如果解密失敗，就退回到 X」的程式路徑保持懷疑，因為退路正是攻擊者找到鬆脫線頭的地方。密碼的數學也許很紮實，但真正被攻擊的是呼叫它的那個系統。

## Key Takeaway

The decryption path is where systems leak: indistinguishable error handling, constant-time comparisons, and resistance to length and timing side channels matter as much as the cipher itself.

## Related Concepts
- Padding Oracle Attacks: When Error Messages Leak the Plaintext
- Side-Channel Attacks: When the Math Is Fine but the Timing Is Not

## Diagram
```mermaid
flowchart TD
    A[Attacker sends modified ciphertext] --> B[Receiver decrypts]
    B --> C{Decryption check}
    C -->|valid| D[Success response]
    C -->|invalid| E[Error response]
    E --> F[Attacker observes difference]
    F --> G[Leaks plaintext or key info]
    D --> F
    G --> A
```
