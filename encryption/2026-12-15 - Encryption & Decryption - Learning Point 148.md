---
title: "2026-12-15 - Encryption & Decryption - Learning Point 148"
tags:
  - learning
  - encryption
created: 2026-12-15
---

# The Keyring Is the Real Database: Trusting Keys You Did Not Generate

## English

Cryptographic discussions obsess over the cipher, but in practice the hardest engineering problem is answering a mundane question: which key should I use, and how do I know it is the right one? A keyring — the store of keys a system can access, indexed by identifier — is effectively a database of secrets, and like any database it has schema, access control, versioning, and failure modes. When a decryptor receives a record stamped with key identifier `k7f3`, it must look that identifier up, fetch the material, and confirm it has not been revoked. If the lookup silently returns the wrong key, or an attacker can substitute their own entry, the cryptography is irrelevant because the wrong secret was used correctly.

Key identifiers deserve more respect than they usually get. They are not random decoration; they are the join key between ciphertext and key material, and they must be globally unique enough that no two keys ever collide in a keyring's lifetime. A common design is to derive the identifier from a hash of the public part of the key or from the key's fingerprint, so that the identifier is verifiable rather than merely asserted. This matters because a decryptor that blindly trusts the identifier is vulnerable to substitution: an attacker who can rewrite the header to point at a key they control, and who can also cause the decryptor to fetch that key, has performed a key substitution attack without breaking any cipher.

Keyrings also need lifecycle semantics. Keys are created, activated, rotated, deprecated, and eventually destroyed, and the keyring must express these states rather than just holding a flat map. A decryptor should be able to distinguish a key that is retired-but-still-valid-for-old-data from one that is compromised and must be refused outright. This is where cryptographic erasure becomes practical: destroying the key entry for a set of records makes those records permanently unreadable, which is often the cheapest way to satisfy a deletion requirement. The keyring, not the ciphertext, is where that decision actually lives.

Access control around the keyring is its own discipline. In a well-designed system, the component that decrypts does not necessarily have blanket permission to read every key; it asks a key service for a specific operation, and the service enforces policy, logs the request, and returns only the result. This pattern keeps raw key material out of application memory where it could be dumped, and it centralises rotation, revocation, and auditing in one place. The trade-off is latency and a new dependency: if the key service is down, decryption stops, and if it is compromised, everything behind it falls. That is a deliberate concentration of risk that must be acknowledged rather than hidden.

Finally, keys must be handled as untrusted input in their own right. They arrive from files, environment variables, hardware modules, and network services; they can be truncated, mis-encoded, wrapped in the wrong format, or accompanied by a mismatched algorithm identifier. A robust system validates key length and type against the algorithm it is about to use, rejects mismatches loudly, and never silently pads or truncates. The mental shift is simple but powerful: the cipher is a well-understood mathematical object, while the keyring is a messy, human-operated database — and that is where your system will actually fail.

## 中文

密碼學的討論總是圍繞著密碼演演算法，但實務上最難的工程問題往往很平凡：我該用哪一把鑰匙，又怎麼知道它是對的？鑰匙圈——系統可存取、以識別碼索引的金鑰儲存庫——本質上就是一個存放秘密的資料庫，而凡資料庫皆有結構定義、存取控制、版本管理與失效模式。當解密程式收到一條標記著鑰匙識別碼 `k7f3` 的紀錄，它必須查表、取出材料，並確認這把鑰匙沒有被撤銷。如果查表悄悄回傳了錯的鑰匙，或者攻擊者能替換成自己的一筆，那麼密碼學完全不重要——因為錯的秘密被正確地使用了。

鑰匙識別碼值得比平常更多的尊重。它們不是隨機的裝飾，而是密文與金鑰材料之間的連線鍵，必須在鑰匙圈的整個生命週期內足夠唯一，永不碰撞。常見的設計是由公鑰部分的雜湊或金鑰指紋推匯出識別碼，讓識別碼本身可被驗證，而不只是被宣稱。這一點很重要，因為盲目信任識別碼的解密程式會暴露在替換攻擊之下：攻擊者若能改寫標頭指向自己控制的鑰匙，又能讓解密程式去取用那把鑰匙，就在完全沒有破解任何密碼的情況下完成了金鑰替換攻擊。

鑰匙圈還需要生命週期語意。金鑰會被建立、啟用、輪換、棄用，最終銷毀，而鑰匙圈必須能表達這些狀態，而不是隻放一張平面的對照表。解密程式應該能區分「已退役但對舊資料仍有效」的鑰匙，與「已洩漏、必須直接拒絕」的鑰匙。這正是密碼學抹除（cryptographic erasure）可以落地的地方：銷毀某一批紀錄所對應的鑰匙專案，就讓那些紀錄永久無法解讀，這往往是滿足刪除要求最便宜的做法。真正做出這個決定的地方是鑰匙圈，而不是密文。

鑰匙圈的存取控制是一門獨立的學問。在設計良好的系統裡，負責解密的元件未必有權讀取每一把鑰匙；它向金鑰服務請求某個特定操作，由服務執行政策、記錄請求，只回傳結果。這種模式讓原始金鑰材料不進入應用程式的記憶體（否則可能被傾印），並把輪換、撤銷與稽核集中在一處。代價是延遲與新的依賴：金鑰服務掛掉，解密就停擺；金鑰服務被攻破，後面的東西全部失守。這是刻意把風險集中，必須坦然承認，而不是藏起來。

最後，金鑰本身也必須當成不受信任的輸入來處理。它們來自檔案、環境變數、硬體模組與網路服務，可能被截斷、編碼錯誤、包成錯誤的格式，或附帶著不相符的演演算法識別碼。穩健的系統會在動手前先驗證金鑰長度與型別是否符合即將使用的演演算法，不符就大聲拒絕，絕不默默補齊或截短。心態的轉換很簡單卻很有力：密碼演演算法是數學上已被充分理解的物件，而鑰匙圈是混亂、由人操作的資料庫——你的系統真正會出錯的地方，就在那裡。

## Key Takeaway

The keyring — not the cipher — is the component that decides which secret gets used and whether it is still trustworthy, so key identifiers, lifecycle states, access control, and key validation deserve first-class engineering attention.

## Related Concepts
- Key identifiers and keyrings
- Key management lifecycle and revocation

## Diagram
```mermaid
flowchart TD
A[Ciphertext Record with Key ID] --> B[Lookup Key ID in Keyring]
B --> C[Fetch Key Material]
C --> D[Check Key State and Revocation]
D --> E[Key Valid and Trusted]
D --> F[Key Revoked or Compromised]
E --> G[Decrypt with Verified Key]
F --> H[Refuse Decryption]
```
