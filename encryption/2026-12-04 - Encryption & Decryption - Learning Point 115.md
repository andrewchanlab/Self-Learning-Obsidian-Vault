---
title: "2026-12-04 - Encryption & Decryption - Learning Point 115"
tags:
  - learning
  - encryption
created: 2026-12-04
---

# Why Ciphertext Must Be Self-Describing: Headers, Version Bytes, and Key IDs

## English

A ciphertext is rarely just the encrypted bytes. In any real system it is a small structured record: a header that says which algorithm was used, which version of the format, which key identifier to look up, and possibly a nonce or IV, followed by the actual encrypted payload and authentication tag. This structure is what lets a decryptor that has never seen this particular message figure out how to process it. Without it, decryption becomes a guessing game: try every key in the keyring, try every algorithm, hope one of them produces something that looks like plaintext. That is slow, fragile, and often a security hole, because 'try everything and see what works' is exactly the kind of oracle attackers love.

Consider a concrete example. A message format might start with a one-byte version number (say 0x02), a one-byte algorithm identifier (0x01 for AES-256-GCM, 0x02 for ChaCha20-Poly1305), a sixteen-byte key identifier, a twelve-byte nonce, and then the ciphertext with its tag. The decryptor reads the header, looks up the key by its identifier, checks that it supports that algorithm version, and only then attempts decryption. If the header says version 3 and the decryptor only knows versions 1 and 2, it can fail cleanly with 'unsupported format' instead of garbling data. This is the whole point of self-describing formats: they make future migrations possible without breaking old readers or forcing every reader to understand every algorithm ever invented.

The header itself must be authenticated. If an attacker can flip the algorithm byte from 'AES-GCM' to 'AES-CBC', or swap the key identifier to point at a weaker key, they may be able to steer the decryptor into an unsafe code path. The standard fix is to feed the entire header into the authenticated-encryption computation as associated data — the AEAD 'additional authenticated data' parameter — so any tampering with the header causes the tag check to fail. This is why the header and the tag are bound together: the tag protects not just the payload but the claim about how the payload should be interpreted. A format that leaves the header unauthenticated is a format that invites downgrade attacks.

Key identifiers deserve special attention. In a system with many keys — per-tenant keys, per-device keys, rotated keys kept for old data — the ciphertext needs to say which key it belongs to. But the identifier must not be the key itself, and it must not be trivially forgeable in a way that lets an attacker cause the decryptor to use the wrong key. Typically the identifier is a hash or a random label assigned at key creation, stored in a keyring or key management service. The decryptor's job is to look up the key, verify it is still valid for decryption (not revoked, not expired for new writes but still allowed for reads), and then proceed. Getting this wrong is how systems end up unable to read their own old backups.

Finally, think about interoperability. Two independent implementations — say a server in one language and a mobile client in another — must agree byte-for-byte on the format. That agreement is a contract: field order, field sizes, endianness, what counts as a valid version, how to handle unknown algorithms. If the contract is vague, the two implementations will drift, and one day a message encrypted by one will be unreadable by the other, or worse, will be parsed differently in a way that creates a security gap. This is why well-designed formats publish a specification and test vectors, and why 'just concatenate the nonce and the ciphertext' is a shortcut that works until it does not.

## 中文

密文很少只是加密後的位元組。在任何真實系統裡，它是一筆小小的結構化紀錄：一個標頭，說明用了哪種演算法、格式的第幾版、該查哪個鑰匙識別碼，可能還有 nonce 或 IV，接著才是真正的加密內容與驗證標籤。這個結構讓一個從未見過這則訊息的解密器能判斷該怎麼處理。沒有它，解密就變成猜謎：把金鑰環裡的每條鑰匙都試一遍，把每種演算法都試一遍，祈禱其中一個會產生看起來像明文的東西。這既慢又脆弱，而且往往是安全漏洞，因為「全部試一遍看哪個行得通」正是攻擊者最愛的預言機。

舉個具體例子。某個訊息格式可能開頭是一個位元組的版本號（例如 0x02）、一個位元組的演算法識別碼（0x01 代表 AES-256-GCM，0x02 代表 ChaCha20-Poly1305）、十六個位元組的鑰匙識別碼、十二個位元組的 nonce，然後才是密文與標籤。解密器讀標頭，用識別碼查出鑰匙，確認自己支援那個演算法版本，然後才嘗試解密。如果標頭寫版本 3 而解密器只認識版本 1 和 2，它可以乾淨地以「不支援的格式」失敗，而不是把資料攪成亂碼。這就是自描述格式的全部意義：它讓未來的遷移成為可能，既不弄壞舊讀取器，也不強迫每個讀取器都懂歷史上發明過的每一種演算法。

標頭本身必須被驗證。如果攻擊者能把演算法位元組從「AES-GCM」改成「AES-CBC」，或把鑰匙識別碼換成指向較弱的鑰匙，他們也許就能把解密器引導到不安全的程式路徑。標準做法是把整個標頭當作附加驗證資料（AEAD 的 additional authenticated data 參數）餵進驗證加密的計算裡，這樣任何對標頭的竄改都會讓標籤檢查失敗。這就是標頭與標籤被綁在一起的原因：標籤保護的不只是內容，還保護「這內容該如何解讀」的主張。一個讓標頭不受驗證的格式，就是一個歡迎降級攻擊的格式。

鑰匙識別碼值得特別注意。在有很多鑰匙的系統裡——每租戶一把、每裝置一把、輪替後仍保留給舊資料的鑰匙——密文必須說明它屬於哪條鑰匙。但識別碼不能是鑰匙本身，也不能輕易可偽造到讓攻擊者能讓解密器用錯鑰匙。通常識別碼是雜湊值或建立鑰匙時指派的隨機標籤，存在金鑰環或金鑰管理服務裡。解密器的任務是查出鑰匙、確認它仍可用於解密（未被撤銷、雖已不允許新寫入但仍允許讀取），然後才繼續。這裡做錯，系統就會讀不回自己的舊備份。

最後，想想互通性。兩個獨立的實作——例如一種語言寫的伺服器和另一種語言寫的手機客戶端——必須在位元組層級對格式達成一致。那個一致就是一份契約：欄位順序、欄位大小、位元組序、什麼算有效版本、未知演算法怎麼處理。契約若含糊，兩個實作就會漂移，總有一天一方加密的訊息另一方讀不了，更糟的是被解析成不同意思而產生安全缺口。這就是為什麼設計良好的格式會公布規格與測試向量，也是為什麼「把 nonce 和密文直接接起來」只是個撐到某天就爆的捷徑。

## Key Takeaway

Real ciphertext carries an authenticated header describing algorithm, version, and key identifier, because a decryptor must know how to interpret bytes without guessing and without giving attackers a way to downgrade the format.

## Related Concepts
- AEAD associated data
- Ciphertext format versioning

## Diagram
```mermaid
flowchart TD
    A[Ciphertext Record] --> B[Header]
    A --> C[Payload And Tag]
    B --> D[Version Byte]
    B --> E[Algorithm ID]
    B --> F[Key ID]
    B --> G[Nonce IV]
    D --> H[Decryptor Validates Header]
    E --> H
    F --> H
    G --> H
    H --> C
    C --> I[Decrypt And Verify]
```
