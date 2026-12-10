---
title: "2026-12-11 - Encryption & Decryption - Learning Point 132"
tags:
  - learning
  - encryption
created: 2026-12-11
---

# The Ideal Cipher and the One-Time Pad: The Yardstick Every Real Cipher Is Measured Against

## English

Before you can judge whether a cipher is good, you need a definition of perfect. In cryptography that definition is the one-time pad (OTP). The idea is almost embarrassingly simple: take a random key that is at least as long as the message, never reused, and XOR it with the plaintext bit by bit. Because the key is uniformly random, every possible plaintext of that length is equally likely to have produced a given ciphertext — an attacker holding the ciphertext learns literally nothing, not even whether the message is in English. This property is called perfect secrecy, and Claude Shannon proved in 1949 that it is achievable only when the key is as long as the message and used exactly once. That is why an OTP is unconditionally secure: no amount of computing power, no future algorithm, no quantum machine can break it, because the information simply is not there.

The catch is brutal in practice. To encrypt a 1 GB file you need a 1 GB key, and that key must be delivered to the recipient through a channel at least as secure as the message itself. Reuse the key even once and the whole thing collapses: if two ciphertexts C1 = P1 XOR K and C2 = P2 XOR K share the same K, then C1 XOR C2 = P1 XOR P2, which strips the key away entirely and leaves a simple relationship between the two plaintexts that a human or a statistical tool can often untangle. This is exactly the failure mode behind real-world disasters where a stream cipher keystream is reused — the famous reused nonce problem. The OTP is a beautiful theoretical object that is almost useless as a practical system.

So why does it matter? Because it gives us a yardstick. Modern ciphers are not trying to be unconditionally secure; they are trying to be computationally secure — meaning an attack exists in principle but would require more work than any realistic adversary can afford. We define an ideal cipher as a random permutation: a function that maps every possible plaintext block to a random-looking ciphertext block, with no structure an attacker can exploit. A good real cipher like AES is designed to be indistinguishable from such a random permutation to anyone who does not know the key. When cryptographers say AES-128 is 'secure,' they mean the best known attack needs roughly 2^128 operations, which is far beyond any conceivable machine.

This framing matters because it changes how you think about security claims. 'Unbreakable' is not a property you can test; it is a claim about the absence of shortcuts, measured against an ideal. When a new attack is announced, it is usually not a full break but a reduction in the exponent — say, from 2^128 to 2^126 — which sounds alarming but is still utterly infeasible. The OTP and the ideal cipher are the reference points that let cryptographers make those judgments precisely instead of hand-waving.

For a working engineer, the practical takeaway is this: you will never build an OTP, and you should not try. What you should take from it is the mindset — security is measured relative to an ideal, keys must be random and never reused, and 'I cannot break it' is not the same as 'it is secure.' The one-time pad is the north star, not the destination.

## 中文

要判斷一個密碼系統好不好，你首先需要一個「完美」的定義。在密碼學裡，這個定義就是一次性密碼本（one-time pad，簡稱 OTP）。它的想法簡單得幾乎令人尷尬：取一段至少跟訊息一樣長、且永不重複使用的隨機金鑰，然後逐位元與明文做 XOR。因為金鑰是均勻隨機的，任何一段相同長度的明文，產生某個特定密文的機率都一樣——攻擊者拿到密文之後，學不到任何東西，甚至連訊息是不是英文都無法判斷。這個性質叫做完美保密性（perfect secrecy），而 Claude Shannon 在 1949 年證明：只有當金鑰跟訊息一樣長、且只用一次時，才可能達成。這就是為何 OTP 是無條件安全（unconditionally secure）的：再多的算力、再厲害的演算法、再強的量子電腦都破不了，因為資訊根本不在那裡。

但實務上的代價極為殘酷。要加密 1 GB 的檔案，你就需要 1 GB 的金鑰，而且這把金鑰必須透過一條至少跟訊息本身一樣安全的通道送到收件人手上。更糟的是，只要重複使用金鑰一次，整個系統就崩潰：若兩個密文 C1 = P1 XOR K 與 C2 = P2 XOR K 共用同一把 K，那麼 C1 XOR C2 = P1 XOR P2，金鑰被完全消掉，只剩下兩段明文之間的簡單關係，人手或統計工具往往就能拆解出來。這正是現實世界裡串流加密（stream cipher）金鑰流被重用的經典災難——也就是惡名昭彰的 nonce 重用問題。OTP 是一個美麗的理論物件，卻幾乎無法當成實用系統。

那它為什麼重要？因為它給了我們一把量尺。現代密碼系統追求的並不是無條件安全，而是計算安全（computational security）——意思是理論上存在攻擊，但所需的計算量遠超任何現實攻擊者能負擔。我們把理想密碼（ideal cipher）定義為一個隨機置換（random permutation）：把每一個可能的明文區塊映射到一個看起來隨機的密文區塊，沒有任何結構可供攻擊者利用。像 AES 這樣好的真實密碼，其設計目標就是讓不知道金鑰的人無法把它跟隨機置換區分開來。當密碼學家說 AES-128「安全」時，他們的意思是：目前已知最好的攻擊大約需要 2^128 次運算，遠超任何想像得到的機器。

這個框架之所以重要，是因為它改變了你思考安全宣稱的方式。「無法破解」不是一種可以測試的性質，而是一個關於「沒有捷徑」的宣稱，並且是相對於某個理想來衡量的。當有新攻擊被發表時，通常不是完全破解，而是指數的縮減——比如從 2^128 降到 2^126——聽起來很嚇人，但依然完全不可行。OTP 與理想密碼就是這些參照點，讓密碼學家能精確地下判斷，而不是空口說白話。

對實務工程師來說，重點是：你永遠不會去打造 OTP，也不應該嘗試。你該帶走的是那種心態——安全是相對於理想來衡量的、金鑰必須隨機且絕不重用、而「我破不了」不等於「它安全」。一次性密碼本是北極星，不是目的地。

## Key Takeaway

The one-time pad defines perfect secrecy and proves that real ciphers can only ever be judged as 'computationally secure' relative to an ideal, not absolutely secure.

## Related Concepts
- Perfect secrecy
- Computational security

## Diagram
```mermaid
flowchart TD
    A[Random Key] --> B[Plaintext]
    B --> C[XOR Operation]
    A --> C
    C --> D[Ciphertext]
    D --> E[Attacker]
    E --> F[Learns Nothing]
    A --> G[Key Reuse]
    G --> H[Key Stripped Leak]
```
