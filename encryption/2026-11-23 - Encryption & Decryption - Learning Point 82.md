---
title: "2026-11-23 - Encryption & Decryption - Learning Point 82"
tags:
  - learning
  - encryption
created: 2026-11-23
---

# Why Ciphertexts Need Version Numbers: Designing for the Day You Must Change Algorithms

## English

Most ciphertexts in the wild are just bytes: a nonce, some encrypted data, a tag. That works until the day you need to switch algorithms, at which point you discover you cannot tell which ciphertext was produced by which version of your code. A ciphertext produced by AES-256-GCM looks indistinguishable from one produced by ChaCha20-Poly1305 to a parser that does not know what to expect. If you upgrade your library and change the default, old data becomes unreadable and new data becomes unreadable to old clients. This is the practical face of cryptographic agility: the ability to swap algorithms without a flag day.

The standard remedy is to make the ciphertext self-describing. Prepend a small, authenticated header that names the algorithm, the key version, and any parameters the decryptor needs. A common pattern is a short magic string, a one-byte format version, a one-byte algorithm identifier, a key identifier, and then the nonce, ciphertext, and tag. Crucially, the header must be fed into the authentication as associated data, so an attacker cannot rewrite the algorithm field to trick the decryptor into using a weaker algorithm or a different key.

A useful analogy is a shipping container label. The container holds the goods, but the label tells the port which inspection rules apply, which customs regime it falls under, and which crane can lift it. Without the label, every port would need to guess, and a wrong guess is expensive. The label is not secret; it is metadata that makes the contents usable. A ciphertext header serves exactly this role.

Versioning also lets you run multiple algorithms side by side during a migration. New writes use the new algorithm and the new key version; old reads still work because the header tells the decryptor which path to take. You can then re-encrypt old data in the background at your own pace, and finally retire the old algorithm once no ciphertext references it. This is how real systems have migrated off deprecated ciphers without downtime, and it is the same discipline that lets you rotate keys without re-encrypting everything at once.

There are costs. The header adds a few bytes per record, which matters for tiny messages. It also creates a temptation to trust the header before authenticating it, which is a classic mistake: always parse the minimum needed to find the key, then authenticate the whole header as associated data before acting on any field. And version numbers must be monotonic and documented; an undocumented format byte is worse than none, because future maintainers will guess wrong. The discipline is small but pays off enormously the first time you need it.

## 中文

現實世界中的密文大多隻是一堆位元組：一個 nonce、一些加密資料、一個標籤。這在平時行得通，直到你需要更換演算法的那一天，你才發現無法分辨哪段密文是由哪個版本的程式碼產生。對於一個不知道該期待甚麼的解析器來說，AES-256-GCM 產生的密文與 ChaCha20-Poly1305 產生的密文看來毫無分別。如果你升級函式庫並更改預設演算法，舊資料會變得無法解讀，而新資料對舊客戶端亦無法解讀。這就是密碼敏捷性的實務面貌：能夠在無需「大遷徙日」的情況下更換演算法。

標準的補救方法是讓密文自我描述。在密文前面加上一個細小且有認證的標頭，列明演算法、金鑰版本，以及解密方所需的任何引數。常見的模式是：一段短的魔術字串、一個位元組的格式版本、一個位元組的演算法識別碼、一個金鑰識別碼，然後才是 nonce、密文和標籤。關鍵是，標頭必須作為關聯資料一併納入認證，否則攻擊者可以改寫演算法欄位，誘使解密方採用較弱的演算法或不同的金鑰。

一個好用的比喻是貨櫃標籤。貨櫃裝著貨物，但標籤告訴港口應適用哪套檢查規則、屬於哪個海關制度、哪部吊機能吊起它。沒有標籤，每個港口都要靠猜，而猜錯的代價高昂。標籤本身不是秘密；它是令內容可用的元資料。密文標頭正正扮演這個角色。

版本編號亦讓你在遷移期間並行執行多種演算法。新的寫入使用新演算法和新金鑰版本；舊的讀取仍然可行，因為標頭告訴解密方該走哪條路徑。你然後可以按自己的節奏在背景重新加密舊資料，最後在再沒有密文引用舊演算法時正式退役它。現實系統正是這樣在無停機的情況下棄用過時密碼，而這套紀律同樣讓你可以在不一次過重新加密所有資料的前提下輪換金鑰。

當然有代價。標頭令每筆記錄多出幾個位元組，對極短的訊息有影響。它亦帶來一種誘惑：在認證之前就信任標頭，這是典型錯誤——永遠只解析尋找金鑰所需的最少欄位，然後在對任何欄位採取行動之前，把整個標頭作為關聯資料認證。此外，版本編號必須單調遞增且有檔案記錄；一個沒有檔案的格式位元組比沒有更糟，因為將來的維護者一定會猜錯。這套紀律規模細小，但第一次用得著時，回報極大。

## Key Takeaway

Make every ciphertext describe itself with an authenticated header naming the algorithm and key version, so you can migrate algorithms and keys without a flag day.

## Related Concepts
- Cryptographic Agility
- Authenticated Encryption with Associated Data

## Diagram
```mermaid
flowchart TD
    A[Plaintext] --> B[Choose Algorithm and Key Version]
    B --> C[Build Header Magic Version Algorithm KeyID]
    C --> D[Generate Nonce]
    D --> E[Encrypt Plaintext]
    E --> F[Authenticate Header as Associated Data]
    F --> G[Assemble Ciphertext Header Nonce Data Tag]
    G --> H[Decryptor Reads Header and Routes]
```
