---
title: "2026-12-10 - Encryption & Decryption - Learning Point 136"
tags:
  - learning
  - encryption
created: 2026-12-10
---

# Cryptographic Hash-Based Message Authentication: Why HMAC Exists and What It Protects

## English

You already know that a hash function is a one-way fingerprint. But a bare hash like SHA-256(secret || message) is a surprisingly dangerous way to authenticate a message, because of a property called length extension. If an attacker knows SHA-256(secret || message) and the length of the secret, they can compute SHA-256(secret || message || padding || attacker-extension) without knowing the secret, because SHA-256's internal state after processing the first block is exactly what the digest exposes. This lets them forge a valid-looking authentication tag for a longer message. The fix is HMAC (Hash-based Message Authentication Code), defined in RFC 2104, which wraps the hash in a specific double-hash construction that defeats length extension.

HMAC works like this: HMAC(K, m) = H((K' XOR opad) || H((K' XOR ipad) || m)), where K' is the key padded or hashed to the hash function's block size, and ipad and opad are fixed constants (0x36 repeated and 0x5C repeated). The inner hash compresses the message with the key; the outer hash then compresses that result with the key again. The two constants ensure the inner and outer hashes operate in different 'domains', so the internal state exposed by the inner hash cannot be leveraged to extend the outer one. HMAC is proven secure as long as the underlying hash is a decent PRF (pseudorandom function).

Why does this matter in practice? Every time you see an API request signed with a shared secret, a webhook delivered with an X-Hub-Signature header, or a JWT signed with HS256, you are almost certainly looking at HMAC. It is the standard way two parties who share a symmetric key can prove to each other that a message was not tampered with in transit. Unlike a digital signature, HMAC requires both parties to hold the same secret, so it proves authenticity to the recipient but cannot be shown to a third party as proof of who sent what. That is why HMAC is used for integrity between trusted peers, and digital signatures are used when non-repudiation to a third party matters.

The most common HMAC mistake is verifying the tag with a non-constant-time comparison. If your code does `if received_tag == expected_tag`, the comparison short-circuits on the first differing byte, and an attacker can measure the timing to guess the tag one byte at a time. The fix is to use a constant-time comparison function (for example, `hmac.compare_digest` in Python, or `crypto.timingSafeEqual` in Node.js) that always examines every byte. Another common mistake is comparing the tag as a hex string rather than as raw bytes, which reintroduces variable-time behavior.

HMAC is not the same thing as a keyed hash used for password storage. For passwords, you want a deliberately slow function (Argon2id, scrypt, PBKDF2) because the attacker has the hash and wants to brute-force it offline. HMAC is fast on purpose because it must run on every message in a high-throughput protocol. Choosing the wrong tool for the job is one of the most common ways real systems end up insecure.

## 中文

你已經知道雜湊函式是一種單向指紋。但像 SHA-256(secret || message) 這種直接雜湊，其實是驗證訊息的一種出奇危險的方式，原因是一種稱為「長度延伸」（length extension）的特性。如果攻擊者知道 SHA-256(secret || message) 以及 secret 的長度，他們不必知道 secret，就能算出 SHA-256(secret || message || padding || 攻擊者附加的內容)，因為 SHA-256 在處理完第一塊之後的內部狀態，正是摘要所暴露的東西。這讓他們能為更長的訊息偽造出看起來有效的驗證標籤。解法是 HMAC（Hash-based Message Authentication Code，以雜湊為基礎的訊息驗證碼），定義於 RFC 2104，它把雜湊包在一種特定的雙重雜湊構造裡，從而擊敗長度延伸。

HMAC 的運作方式如下：HMAC(K, m) = H((K' XOR opad) || H((K' XOR ipad) || m))，其中 K' 是把金鑰填充或雜湊到雜湊函式的區塊大小，ipad 和 opad 是固定常數（0x36 重複、0x5C 重複）。內層雜湊用金鑰壓縮訊息；外層雜湊再用金鑰壓縮那個結果。這兩個常數確保內層與外層雜湊在不同的「領域」運作，所以內層雜湊所暴露的內部狀態無法被用來延伸外層。只要底層雜湊是個像樣的 PRF（偽隨機函式），HMAC 就被證明是安全的。

這在實務上為何重要？每次你看到用共享金鑰簽署的 API 請求、帶著 X-Hub-Signature 標頭送達的 webhook，或是用 HS256 簽署的 JWT，你幾乎肯定看到的就是 HMAC。這是兩個共享對稱金鑰的夥伴，彼此證明訊息在傳輸途中未被竄改的標準做法。與數位簽章不同，HMAC 要求雙方持有相同的秘密，所以它能向收件者證明真實性，卻無法拿給第三方看，作為「誰送了什麼」的證據。這就是為什麼 HMAC 用於受信任對等體之間的完整性，而當需要向第三方證明不可否認性時，就用數位簽章。

最常見的 HMAC 錯誤，是用非常數時間的比較來驗證標籤。如果你的程式碼寫 `if received_tag == expected_tag`，比較會在第一個不同的位元組就短路，攻擊者就能藉由量測時間，一個位元組一個位元組地猜出標籤。解法是使用常數時間的比較函式（例如 Python 的 `hmac.compare_digest`，或 Node.js 的 `crypto.timingSafeEqual`），它永遠檢查每一個位元組。另一個常見錯誤是把標籤當成十六進位字串比較，而不是當成原始位元組，這又會引入變動時間的行為。

HMAC 和用於密碼儲存的加金鑰雜湊不是同一回事。對於密碼，你要的是一個刻意緩慢的函式（Argon2id、scrypt、PBKDF2），因為攻擊者持有雜湊值，想要離線暴力破解。HMAC 刻意保持快速，因為它必須在一個高吞吐量的協定裡，對每一則訊息執行。選錯工具，是現實系統最終變得不安全的常見原因之一。

## Key Takeaway

HMAC exists because naive keyed hashing is vulnerable to length extension; it is the standard way to authenticate messages between parties who share a symmetric key, and it must always be verified in constant time.

## Related Concepts
- Length extension attacks
- Constant-time comparison

## Diagram
```mermaid
flowchart TD
    A[Secret Key K] --> B[Pad or hash to block size K prime]
    B --> C[XOR with ipad]
    C --> D[Inner hash with message m]
    D --> E[Inner digest]
    B --> F[XOR with opad]
    E --> G[Outer hash with opad block]
    F --> G
    G --> H[HMAC tag]
```
