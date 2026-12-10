---
title: "2026-12-09 - Encryption & Decryption - Learning Point 130"
tags:
  - learning
  - encryption
created: 2026-12-09
---

# The Ciphertext Envelope as a Negotiation: How Decryptors Agree on Parameters

## English

A ciphertext does not travel alone. To decrypt it, the receiver needs to know which algorithm, which mode, which key, which nonce or IV, and which associated data were used. In a single program these can be hard-coded, but in any system with more than one version of code in the wild — a mobile app talking to a server, two services deployed at different times, a backup restored years later — those parameters must travel with the ciphertext or be derivable from it. The structure that carries them is often called a ciphertext envelope, and designing it is a negotiation problem: the encryptor is telling the future decryptor what it needs in order to succeed.

A typical envelope has a magic number or format identifier, a version byte, an algorithm identifier (e.g. 'AES-256-GCM' or a short numeric code), a key identifier pointing into a keyring, the nonce or IV, the ciphertext itself, and the authentication tag. The ordering matters for parsing safety: put fixed-length fields first, so a parser can read them without ambiguity, and put variable-length fields last, with explicit length prefixes. Never trust a length field to be consistent with the actual payload — validate it against the remaining buffer size before allocating anything. This is where many real-world bugs live: a malicious envelope that claims a 4-gigabyte ciphertext in a 200-byte buffer can cause a denial of service or, worse, an out-of-bounds read.

Version bytes are the mechanism that lets you migrate. If the first byte is 0x01, the parser knows the layout that follows; if a future 0x02 changes the tag position, adds a key-derivation hint, or switches to a post-quantum algorithm, the old parser can reject it cleanly ('unsupported version') rather than misinterpreting it as version 1 and producing garbage. Without a version byte, every format change is a breaking change, and the only migration path is a flag day — which in practice means old ciphertexts become unreadable or, worse, get parsed under the wrong assumptions. Treat the version byte as the cheapest insurance policy in the entire format.

The key identifier deserves special care. It should be an opaque reference — a UUID, a short hash of the key material, or an entry in a keyring — never the key itself, and never something an attacker can use to enumerate keys. A common mistake is to let the attacker choose the key ID and have the server happily decrypt with any key it knows; that turns the keyring into a decryption oracle across every key. The decryptor should look up the key ID in a table scoped to the tenant or session, not globally, and should fail uniformly if the ID is unknown.

The associated data (AAD) in an AEAD scheme is where the envelope binds itself. If you pass the header bytes — version, algorithm ID, key ID, nonce — as AAD, then any tampering with the header causes the tag check to fail, because the tag commits to the header as well as the ciphertext. This is how you prevent an attacker from swapping the key ID or downgrading the version byte: the tag over the header makes those fields immutable in transit. Designing the envelope and choosing the AAD are the same decision, made once, and hard to change later. Get it right the first time by making the header canonical and complete.

## 中文

密文唔會自己一個走。要解密，接收方要知道用邊個演算法、邊個模式、邊條密鑰、邊個 nonce 或 IV、同埋邊啲關聯資料。喺單一程式入面呢啲可以寫死，但喺任何有多過一個版本程式碼喺外面走嘅系統——手機 app 同伺服器通訊、兩個唔同時間部署嘅服務、幾年後還原嘅備份——呢啲參數必須跟住密文一齊走，或者可以由密文推導出嚟。承載佢哋嘅結構通常叫密文信封，設計佢係一個談判問題：加密方喺度話畀未來嘅解密方知，佢需要啲乜嘢先至會成功。

典型信封有 magic number 或格式識別碼、版本位元組、演算法識別碼（例如「AES-256-GCM」或者短數字碼）、指向 keyring 嘅密鑰識別碼、nonce 或 IV、密文本身、同認證 tag。次序對解析安全好重要：固定長度欄位放前面，等解析器可以無歧義咁讀；可變長度欄位放後面，帶明確長度前綴。永遠唔好信長度欄位同實際 payload 一致——分配任何記憶體之前，先同剩餘緩衝區大小對照驗證。好多真實世界嘅 bug 就喺呢度：一個惡意信封喺 200 bytes 緩衝區入面聲稱有 4 GB 密文，可以造成阻斷服務，或者更差，越界讀取。

版本位元組係讓你遷移嘅機制。如果第一個 byte 係 0x01，解析器就知道後面嘅佈局；如果未來嘅 0x02 改咗 tag 位置、加咗密鑰推導提示、或者轉用後量子演算法，舊解析器可以乾淨咁拒絕（「不支援嘅版本」），而唔係誤當佢係版本 1 而產生垃圾。冇版本位元組，每次格式改動都係破壞性改動，唯一遷移路徑就係一次過切換——實際上也即係舊密文變得讀唔到，或者更差，喺錯誤假設下被解析。將版本位元組當成整個格式入面最便宜嘅保險。

密鑰識別碼要特別小心。佢應該係不透明引用——UUID、密鑰材料嘅短雜湊、或者 keyring 入面嘅條目——永遠唔係密鑰本身，亦永遠唔係攻擊者可以用嚟列舉密鑰嘅嘢。常見錯誤係讓攻擊者揀密鑰 ID，而伺服器好開心咁用佢識嘅任何密鑰解密；咁樣就將 keyring 變成跨越所有密鑰嘅解密預言機。解密方應該喺綁定租戶或 session 嘅表度查密鑰 ID，而唔係全局查，而且 ID 唔識就要統一失敗。

AEAD 方案入面嘅關聯資料（AAD）就係信封綁定自己嘅地方。如果你將標頭位元組——版本、演算法 ID、密鑰 ID、nonce——當 AAD 傳入，咁任何對標頭嘅篡改都會令 tag 檢查失敗，因為 tag 同時承諾咗標頭同密文。呢個就係防止攻擊者掉換密鑰 ID 或者降級版本位元組嘅方法：對標頭嘅 tag 令呢啲欄位喺傳輸中不可變。設計信封同揀 AAD 係同一個決定，做一次，之後好難改。第一次就要做對：令標頭規範化同完整。

## Key Takeaway

A ciphertext envelope is a contract between encryptor and decryptor; version bytes, key IDs, and AAD binding are what make it safe to evolve without breaking old data.

## Related Concepts
- Key Identifiers and Keyrings
- Why Ciphertext Must Be Self-Describing

## Diagram
```mermaid
flowchart TD
    A[Encryptor builds envelope] --> B[Magic and version byte]
    B --> C[Algorithm and key id]
    C --> D[Nonce or IV]
    D --> E[Ciphertext and tag]
    E --> F[Decryptor parses fields]
    F --> G[Validate lengths and version]
    G --> H[Decrypt with keyring]
    G --> I[Reject unsupported version]
```
