---
title: "2026-11-22 - Encryption & Decryption - Learning Point 78"
tags:
  - learning
  - encryption
created: 2026-11-22
---

# How Ciphertext Fails: The Difference Between Breaking the Math and Breaking the System

## English

People imagine that attacking encryption means sitting down with the algorithm and finding a clever mathematical shortcut. In practice, almost every real-world cryptographic break happens somewhere else entirely: in the way the system around the math was built. The cipher itself — AES, ChaCha20, whatever it is — is usually the strongest part of the whole design, and the attacker knows this. So instead of fighting the fortress wall, they walk around it. They look at how keys are stored, how errors are reported, how randomness is generated, how memory is reused, and how much time a particular operation takes.

Consider a classic example: padding oracle attacks. A block cipher in CBC mode (Cipher Block Chaining) requires the plaintext to be padded to a multiple of the block size before encryption. If the server tells the attacker, through an error message or even a slightly different response time, whether the padding was valid after decryption, the attacker can use that tiny signal to decrypt the whole message one byte at a time — without ever knowing the key. The math is untouched; the leak is in the error handling.

Another common pattern is nonce reuse. In a stream cipher or in a mode like GCM, the nonce (a number used once) must never repeat under the same key. If it does, the keystream repeats, and XORing two ciphertexts together cancels the keystream out entirely, leaving the XOR of the two plaintexts — which is often enough to recover both. A single reused nonce can undo the security of an otherwise perfect cipher. The algorithm did its job; the caller did not.

There are also attacks that come from the side. Timing attacks measure how long a comparison or a decryption takes and infer secret bytes from the tiny variations. Power analysis watches the electricity consumed by a chip. Cache-timing attacks observe which memory lines are touched. None of these solve any hard math problem; they exploit the fact that real hardware takes real time and real power to do real work. This is why modern code that handles secrets is written in constant time, meaning it takes the same time regardless of the input.

The lesson is uncomfortable but important: when you read that some system was 'broken', the cipher was almost never the weak link. The weak link was a missing authentication tag, a helpful error message, a reused random value, a fallback to an older protocol, or a developer who trusted user input. Cryptography is a small, sharp tool, and the surrounding system is where it usually gets dropped.

## 中文

一般人想像攻擊加密，就是坐下來研究演演算法，找出聰明的數學捷徑。但在現實世界裡，幾乎每一次真正的加密破解，都發生在完全不同的地方：數學周邊的系統是怎麼被蓋出來的。密碼本身——AES、ChaCha20，不管是哪一種——通常都是整個設計裡最強的一環，而攻擊者很清楚這一點。所以他們不會去撞城牆，而是繞過去。他們看金鑰怎麼儲存、錯誤怎麼回報、隨機數怎麼產生、記憶體怎麼重用，以及某個操作花了多少時間。

舉個經典例子：padding oracle 攻擊。CBC 模式（Cipher Block Chaining，密文區塊鏈結）的分塊密碼，在加密前必須把明文填充到區塊大小的整數倍。如果伺服器在解密後，透過錯誤訊息、甚至只是回應時間的細微差異，告訴攻擊者填充是否合法，攻擊者就能用這個微小訊號，一個位元組一個位元組地把整段訊息解出來——完全不需要知道金鑰。數學沒被動到，洩漏發生在錯誤處理。

另一個常見模式是 nonce 重用。在串流密碼或 GCM 這類模式裡，nonce（只用一次的數字）在同一把金鑰下絕不能重複。一旦重複，金鑰流就會重複，把兩段密文 XOR 在一起，金鑰流整個抵消，只剩下兩段明文的 XOR——這通常已經足夠把兩邊都還原。一個重複的 nonce，就能讓一個原本完美的密碼失去安全性。演演算法盡了本分，是呼叫它的人沒做好。

還有一種攻擊來自側面。計時攻擊測量某次比較或解密花了多久，從細微差異推斷出秘密位元組。功率分析觀察晶片消耗的電力。快取計時攻擊觀察哪些記憶體區塊被碰過。這些攻擊都沒有解開任何困難的數學問題；它們利用的是真實硬體要花真實時間、真實電力，才能做真實工作的這個事實。這就是為什麼現代處理秘密的程式碼會寫成常數時間（constant time），意思是無論輸入是什麼，執行時間都一樣。

這個教訓令人不舒服，但很重要：當你讀到某個系統被「破解」時，密碼幾乎永遠不是弱點。弱點是一個缺少的認證標籤、一句好心提供的錯誤訊息、一個被重複使用的隨機值、一次回退到舊協定，或者一個信任使用者輸入的開發者。密碼學是一把小而鋒利的工具，而它通常是在周圍的系統裡被掉到地上的。

## Key Takeaway

Real cryptographic breaks almost never solve the math — they exploit the system around it, such as error leaks, reused nonces, and timing side channels.

## Related Concepts
- Padding Oracle Attacks
- Nonce Reuse

## Diagram
```mermaid
flowchart TD
    A[Attacker targets system] --> B[Inspect key storage]
    A --> C[Inspect error handling]
    A --> D[Inspect randomness]
    A --> E[Inspect timing and memory]
    B --> F[Cipher math untouched]
    C --> F
    D --> F
    E --> F
    F --> G[Secret data leaked]
```
