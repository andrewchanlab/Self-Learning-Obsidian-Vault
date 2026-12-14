---
title: "2026-12-12 - Encryption & Decryption - Learning Point 139"
tags:
  - learning
  - encryption
created: 2026-12-12
---

# Encrypting Very Small Messages: Why Short Plaintexts Need Special Care

## English

Most encryption tutorials use long examples — a paragraph of text, a file, a database row. But a huge fraction of real encryption protects extremely short values: a 16-byte session key, a 4-byte integer user ID, a boolean flag, a credit card number, a phone number, or a single enum value like 'active' or 'suspended'. These tiny plaintexts break several intuitions that hold for large ones, and naively encrypting them creates subtle problems that are easy to miss.

First, consider brute-force recovery. If the plaintext space is small enough — say, a boolean or a 32-bit integer — an attacker who has the key can just try every value, but more importantly, an attacker who does not have the key can still try to guess which plaintext was encrypted if they can somehow verify a guess. With randomised encryption, the same plaintext produces different ciphertexts each time, so a guess is not directly testable. But if the ciphertext is stored alongside other information (a user ID, a timestamp, a record ID) that constrains what the plaintext could be, the effective anonymity set shrinks. Encrypting 'is_admin: false' versus 'is_admin: true' produces ciphertexts of the same length, but if an attacker can observe that a particular user's flag changed at a particular moment, they learn something without breaking the cipher.

Second, ciphertext length is a leak. An encrypted boolean is always the same length regardless of value, which is good, but an encrypted integer encoded as a variable-length string leaks its magnitude through its length. If you encrypt the string '5' you get a shorter ciphertext than encrypting '5000000', even with padding, unless you pad to a fixed length first. The fix is to encode the plaintext into a fixed-size representation before encryption — for example, always encode integers as 8-byte big-endian values — so that the ciphertext length carries no information about the value.

Third, small plaintexts interact badly with certain modes. In a stream cipher or counter mode, the keystream is XORed with the plaintext. If you encrypt a very short message and reuse the keystream (a nonce mistake), the attacker can recover the plaintext by XORing two ciphertexts together and exploiting known structure — for example, if one plaintext is known (a fixed 'yes' or a session key with known format), the other falls out immediately. Counter-mode ciphers need a unique nonce per message regardless of message length, and short messages do not reduce that requirement at all. Some systems try to save nonce space by using a counter that only increments for 'real' messages, which is a classic footgun.

Fourth, deterministic encryption of small domains is a known hazard. If you encrypt a boolean or a small enum deterministically (same plaintext always produces the same ciphertext) so that you can query it with an equality search, you have effectively built a codebook. An attacker who sees the ciphertext for 'true' once can recognise it everywhere. This is sometimes acceptable — for example, in a column that stores a coarse-grained status where the leak of 'this row has status X' is already part of the threat model — but it must be a deliberate decision, not an accident. The safer pattern is to store small values inside a larger encrypted record (encrypt the whole row) so that the small value inherits the protection of the surrounding context.

Finally, consider key wrapping and envelope encryption. Session keys and data keys are themselves short, high-entropy secrets, and they are typically encrypted with a key-encryption key using a dedicated construction (AES Key Wrap, or an AEAD mode with a fixed nonce policy). These are not the same as general-purpose encryption: they assume the plaintext is uniformly random and fixed-length, and they are designed to detect tampering. Using a general-purpose mode to wrap a key works, but requires the same nonce discipline as any other AEAD use, and getting it wrong (nonce reuse across many key wraps) is exactly the mistake that breaks systems in practice. The takeaway is that 'short plaintext' is not a simplification — it is a distinct case with its own rules.

## 中文

大部分加密教學都用長例子 — 一段文字、一個檔案、一行資料庫記錄。但係實際應用入面，好大比例嘅加密都係保護極短嘅值：一條 16-byte session key、一個 4-byte integer user ID、一個 boolean flag、一個信用卡號碼、一個電話號碼，或者一個單一 enum 值例如「active」或者「suspended」。呢啲超短明文會打破幾個對大型明文成立嘅直覺，而天真咁加密佢哋會產生一啲好易被忽略嘅微妙問題。

第一，考慮 brute-force recovery。如果明文空間夠細 — 例如一個 boolean 或者一個 32-bit integer — 有鎖匙嘅攻擊者固然可以逐個值試，但更重要嘅係，冇鎖匙嘅攻擊者如果可以用某種方式驗證佢嘅猜測，佢仍然可以嘗試估邊個明文被加密咗。用 randomised encryption 嘅話，同一個明文每次都會產生唔同密文，所以猜測唔可以就咁直接測試。但係如果密文同其他資訊（user ID、timestamp、record ID）一齊儲存，而嗰啲資訊限制咗明文可能係乜嘢，有效嘅 anonymity set 就會縮細。加密「is_admin: false」同「is_admin: true」會產生相同長度嘅密文，但係如果攻擊者觀察到某個使用者嘅 flag 喺某個時刻改變咗，佢就算唔破解密碼都學到啲嘢。

第二，密文長度係一種洩漏。加密咗嘅 boolean 無論值係乜都係同一長度，呢點好；但係如果用 variable-length string 編碼嘅加密整數，就會透過長度洩漏佢嘅大小。如果你加密字串「5」，得到嘅密文會短過加密「5000000」，即使有 padding 都一樣，除非你先 pad 到固定長度。解決方法係喺加密之前將明文編碼成固定大小嘅表示 — 例如永遠將整數編碼成 8-byte big-endian 值 — 咁密文長度就唔會攜帶任何關於值嘅資訊。

第三，短明文同某啲 mode 互動得好差。喺 stream cipher 或者 counter mode 入面，keystream 會同明文 XOR。如果你加密一條好短嘅訊息並且重用 keystream（一個 nonce 錯誤），攻擊者可以將兩條密文 XOR 埋一齊，再利已知結構去還原明文 — 例如如果其中一個明文係已知嘅（一個固定嘅「yes」或者一個已知格式嘅 session key），另一個就會即刻現形。Counter-mode 密碼需要每條訊息有唯一 nonce，無論訊息幾短都一樣，短訊息完全冇減低呢個要求。有啲系統想節省 nonce 空間，用一個只會為「真正」訊息遞增嘅 counter，呢個係經典嘅 footgun。

第四，細域嘅 deterministic encryption 係一個已知危險。如果你用 deterministic 方式加密一個 boolean 或者一個細 enum（同一個明文永遠產生同一個密文），以便用 equality search 查詢，你實際上係起咗一個 codebook。攻擊者見到「true」嘅密文一次，之後就可以喺任何地方認出佢。呢個有時可以接受 — 例如喺一個儲存粗略狀態嘅 column，而「呢行有狀態 X」呢個洩漏本身已經係 threat model 嘅一部分 — 但係呢個必須係一個刻意嘅決定，唔可以係意外。更安全嘅模式係將細值放入一個更大嘅加密記錄入面（加密成行），咁細值就繼承咗周圍 context 嘅保護。

最後，考慮 key wrapping 同 envelope encryption。Session key 同 data key 本身就係短、高熵嘅秘密，佢哋通常用一個 key-encryption key 以專用構造加密（AES Key Wrap，或者一個有固定 nonce 政策嘅 AEAD mode）。呢啲唔同於通用加密：佢哋假設明文係均勻隨機同固定長度，並且設計成可以偵測篡改。用通用 mode 去 wrap key 係可行嘅，但係需要同任何其他 AEAD 用途一樣嘅 nonce 紀律，而搞錯咗（喺多次 key wrap 之間重用 nonce）就正正係實際系統壞掉嘅嗰種錯誤。結論係：「短明文」唔係一個簡化情況 — 佢係一個有自己規則嘅獨立情況。

## Key Takeaway

Short plaintexts are a distinct cryptographic case: they leak through length, invite codebook attacks under deterministic encryption, and demand the same nonce discipline as long messages.

## Related Concepts
- Deterministic versus Randomized Encryption
- Key Wrapping and Envelope Encryption

## Diagram
```mermaid
flowchart TD
    A[Short Plaintext] --> B[Small Domain]
    A --> C[Variable Encoding]
    B --> D[Guess Verification Risk]
    B --> E[Anonymity Set Shrinks]
    C --> F[Length Leak]
    D --> G[Inference Attack]
    E --> G
    F --> G
    G --> H[Fix Fixed Size Encoding]
```
