---
title: "2026-12-15 - Encryption & Decryption - Learning Point 149"
tags:
  - learning
  - encryption
created: 2026-12-15
---

# Encrypting a Database Column: The Search Problem and Its Honest Trade-offs

## English

Encrypting a whole file is easy because the file is one object. Encrypting a database column is hard because databases exist to be queried. The moment you encrypt the `email` or `national_id` column, `WHERE email = ?` stops working: the stored value is a fresh random ciphertext each time, so no two rows with the same email produce the same bytes, and the index becomes useless. This is the fundamental tension of field-level encryption, and every practical solution is a deliberate trade of security for query capability.

The most common workaround is deterministic encryption, but it must be done properly: derive a per-column key and use a purpose-built deterministic AEAD such as AES-SIV, or derive a synthetic IV as an HMAC over the plaintext. Encrypting twice under the same key with a reused fixed nonce is not an option — for GCM, NIST SP 800-38D requires IV uniqueness per key, and reuse leaks the XOR of plaintexts and enables forgery. Either way the goal is that identical plaintexts always yield identical ciphertexts. Equality lookups work again, and you can even index the column. But you have just reintroduced the leak that randomized encryption was designed to remove. An observer who can read the database — or a backup, or a log — learns which rows share the same value, how many distinct values exist, and the frequency distribution. For a column of email addresses this is devastating: frequency analysis plus a handful of known values can re-identify most of the table. Deterministic encryption is a legitimate tool, but it must be chosen knowingly, and it should never be the default.

A more refined approach is a blind index: store the ciphertext normally (randomized, secure), and alongside it store a keyed hash of the plaintext, computed with a secret key held outside the database. The index supports equality search, and because the hash is keyed, someone who steals only the database cannot mount an offline dictionary attack on common values. The cost is that the index is still deterministic and still leaks equality patterns, and the key must be protected as carefully as the encryption key itself. Range queries and `LIKE` searches are harder still; order-preserving encryption exists and is used, but it leaks ordering, and the leakage grows with the number of queries — a well-known result shows that an attacker observing enough range queries can approximate the plaintext distribution closely.

Beyond search, there is the question of where encryption happens. Application-side encryption keeps plaintext out of the database server entirely, which protects against a compromised database or a curious administrator, but it means the application must handle keys and the database can no longer do the querying. Database-side encryption (transparent data encryption) protects the files on disk but not the running server, which necessarily sees plaintext to execute queries. These are different threat models, and choosing between them is a threat-modelling decision, not a technical one. Many real systems end up with a hybrid: sensitive fields encrypted in the application, searchable fields given blind indexes, and non-sensitive fields left in the clear.

Finally, be honest about what field-level encryption does not solve. Joins across encrypted columns, aggregate functions, sorting, and foreign-key constraints all become awkward or impossible. Schema migrations become harder because you cannot easily re-encrypt a column in place without downtime and careful key handling. And the metadata — row counts, timestamps, access patterns, index sizes — remains visible and often revealing. The mature position is to encrypt the fields whose exposure would be catastrophic, accept that searching them will be limited, and design the application around those limits rather than pretending the database can be both fully encrypted and fully queryable.

## 中文

加密整個檔案很容易，因為檔案是一個物件。加密資料庫的某一欄卻很難，因為資料庫存在的目的就是被查詢。一旦你把 `email` 或身分證號欄位加密，`WHERE email = ?` 就失效了：每次儲存的值都是全新的隨機密文，所以兩列相同的 email 不會產生相同的位元組，索引也形同虛設。這就是欄位級加密的根本矛盾，而每一種實務解法，都是刻意用安全性換取查詢能力。

最常見的變通是確定性加密，但必須做對：為每一欄推導專屬金鑰，然後使用專為此設計的確定性 AEAD（例如 AES-SIV），或者以明文的 HMAC 推導出一個合成 IV。用同一把金鑰、固定 nonce 重複加密並不可行——對 GCM 而言，NIST SP 800-38D 要求每把金鑰的 IV 唯一，重用會洩漏明文的 XOR 並容許偽造。無論用哪種方式，目標都是讓相同的明文永遠產生相同的密文。等值查詢恢復了，甚至可以為該欄建立索引。但你剛剛把隨機化加密原本要消除的洩漏又請了回來。能讀到資料庫——或備份、或日誌——的旁觀者，會得知哪些列共用同一個值、有多少個不同的值、以及頻率分佈。對 email 欄位而言這極為致命：頻率分析加上少數已知值，就能重新識別表中大部分資料。確定性加密是正當的工具，但必須在知情的情況下選用，而且絕不該是預設值。

更精緻的做法是盲索引（blind index）：密文照常以隨機化方式安全儲存，旁邊再存一份以資料庫外部持有的秘密金鑰計算出的明文鍵控雜湊。索引支援等值搜尋，而因為雜湊經過鍵控，只偷到資料庫的人無法對常見值發動離線字典攻擊。代價是索引仍然是確定性的，仍然洩漏等值模式，而且那把金鑰必須和加密金鑰一樣小心保護。範圍查詢與 `LIKE` 搜尋更難；保序加密確實存在也被使用，但它洩漏順序資訊，而且洩漏量隨查詢次數增長——已有著名結果顯示，攻擊者觀察足夠多的範圍查詢後，可以相當精確地逼近明文分佈。

除了搜尋之外，還有「加密在哪裡發生」的問題。應用端加密讓明文完全不進入資料庫伺服器，能防範資料庫被入侵或管理員好奇偷看，但代價是應用程式必須自行管理金鑰，而資料庫再也無法代為查詢。資料庫端加密（透明資料加密）保護磁碟上的檔案，卻保護不了正在執行的伺服器——它為了執行查詢必然看得到明文。這是兩種不同的威脅模型，選擇哪一種屬於威脅建模的決定，而非技術上的決定。許多真實系統最後採取混合策略：敏感欄位在應用程式端加密，需要搜尋的欄位配置盲索引，不敏感的欄位則保持明文。

最後，要誠實面對欄位級加密解決不了的事。跨加密欄位的連線、彙總函式、排序與外來鍵約束，全都變得彆扭或不可能。結構描述遷移也更困難，因為無法輕易原地重新加密一欄而不停機、不謹慎處理金鑰。而中介資料——列數、時間戳、存取模式、索引大小——依然可見，且往往極具揭露性。成熟的立場是：加密那些一旦外洩就會造成災難的欄位，接受它們的搜尋能力將受限，並圍繞這些限制設計應用程式，而不是假裝資料庫可以同時完全加密又完全可查。

## Key Takeaway

Field-level encryption forces an explicit trade between confidentiality and queryability, so choose deterministic indexes, blind indexes, and application-side encryption deliberately for specific columns under a stated threat model rather than expecting a database to be both fully encrypted and fully searchable.

## Related Concepts
- Deterministic versus randomized encryption
- Threat modelling before encrypting data

## Diagram
```mermaid
flowchart TD
    A[Encrypt Database Column] --> B[Randomized Ciphertext]
    B --> C[Equality Query Fails]
    B --> D[Index Useless]
    A --> E[Deterministic Encryption]
    E --> F[Equality Query Works]
    E --> G[Leaks Equality Patterns]
    A --> H[Blind Index Keyed Hash]
```
