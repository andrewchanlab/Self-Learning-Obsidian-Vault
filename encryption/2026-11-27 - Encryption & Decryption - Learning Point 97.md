---
title: "2026-11-27 - Encryption & Decryption - Learning Point 97"
tags:
  - learning
  - encryption
created: 2026-11-27
---

# Key Identifiers and Keyrings: How a Decryptor Knows Which Key to Use

## English

A decryptor is handed a blob of ciphertext and a keyring holding many keys. How does it know which one to try? The naive answer, try them all, is a real pattern called trial decryption, and it is used in a few protocols, but it is slow and it leaks information: the time taken to fail tells an observer roughly how many keys were tried. Most systems avoid this by storing a key identifier (key ID) alongside the ciphertext, or by deriving the key from a master secret plus a context string.

A key ID is a short, non-secret label. It is not the key itself and revealing it does not weaken the key. Its job is purely routing: it says 'use key number 7 from the keyring'. The keyring is a lookup table mapping IDs to actual key material, often stored in a hardware security module (HSM) or a key management service. When a key is rotated, the old key stays in the keyring under its old ID so that old ciphertexts remain decryptable, while new ciphertexts get the new ID.

There is a subtlety here. If the key ID is stored in the clear and it is not covered by the authentication tag, an attacker can swap it. The decryptor then tries the wrong key, decryption fails, and depending on how errors are handled you may get an oracle. The fix is to bind the key ID into the authenticated data (AAD) of an AEAD cipher such as AES-GCM, so that any tampering with the ID causes tag verification to fail cleanly.

An alternative to key IDs is key derivation with context. Instead of storing an ID, the system derives a per-message key from a master key using a KDF (key derivation function) with a context string such as the tenant ID, the file ID, or the purpose of the data. The decryptor recomputes the same derivation from the same context. If the context is wrong, the derived key is wrong, and the authentication tag fails. This avoids storing an ID at all, at the cost of needing the context to be reconstructable at decryption time.

Whichever approach you choose, the keyring itself is a critical asset. It must be access-controlled, its lookups must be fast and side-channel resistant, and its lifecycle must be managed: keys are added, marked deprecated, and eventually destroyed. A ciphertext is only as useful as the keyring entry it points to, and a missing keyring entry turns a perfectly good ciphertext into permanent noise.

## 中文

解密器收到一嚿密文，同埋一個裝住好多條金鑰嘅 keyring。佢點知應該試邊條？最天真嘅答案——全部試曬——係一個真實存在嘅模式，叫做 trial decryption，有幾個協定真係咁做，但佢好慢，而且會洩漏資訊：失敗所花嘅時間會話俾觀察者知大約試咗幾多條金鑰。大部分系統會避免呢種做法，改為喺密文旁邊儲存一個金鑰標識（key ID），或者由一個主秘密加一段 context 字串推匯出金鑰。

Key ID 係一個短嘅、非秘密嘅標籤。佢唔係金鑰本身，公開佢唔會削弱金鑰。佢嘅工作純粹係路由：即係話「用 keyring 入面第 7 號金鑰」。Keyring 係一張查詢表，將 ID 對映到真正嘅金鑰材料，通常存放喺硬體安全模組（HSM）或者金鑰管理服務入面。當金鑰輪換嗰陣，舊金鑰會以舊 ID 留喺 keyring，咁舊密文就仍然解得到，而新密文就會獲發新 ID。

呢度有個微妙位。如果 key ID 以明文儲存，而且佢冇被認證標籤覆蓋，攻擊者就可以調換佢。解密器於是試錯金鑰，解密失敗，而視乎錯誤點處理，你可能會得到一個 oracle。解決方法係將 key ID 綁入 AEAD 密碼（例如 AES-GCM）嘅認證附加資料（AAD）入面，咁任何對 ID 嘅篡改都會令標籤驗證乾淨咁失敗。

Key ID 嘅另一個替代方案係帶 context 嘅金鑰推導。唔儲存 ID，而係用 KDF（金鑰推導函式）加一段 context 字串（例如租戶 ID、檔案 ID，或者資料嘅用途），由主金鑰推匯出每條訊息專屬嘅金鑰。解密器由同一個 context 重新計出同一個推導。如果 context 錯，推匯出嚟嘅金鑰就錯，認證標籤就會 fail。咁就完全唔使儲 ID，代價係解密嗰陣要能夠重建返個 context。

無論你揀邊種做法，keyring 本身都係關鍵資產。佢必須有存取控制，查詢要快而且抗側通道，佢嘅生命週期亦要管理：金鑰會被加入、標記為棄用，最後被銷毀。一嚿密文有幾有用，取決於佢指向嘅 keyring 條目；而一個唔見咗嘅 keyring 條目，會令一嚿本來完美嘅密文變成永恆嘅噪音。

## Key Takeaway

Decryptors need a safe way to pick the right key, usually a key ID bound into authenticated data or a context-derived key, backed by a well-managed keyring.

## Related Concepts
- Key identifiers and keyrings
- Authenticated data (AAD) binding

## Diagram
```mermaid
flowchart TD
    A[Ciphertext and keyring] --> B{Key ID present}
    B -->|yes| C[Lookup key by ID]
    B -->|no| D[Trial decryption]
    C --> E[Bind ID into AAD]
    E --> F[Verify tag]
    D --> F
    F -->|fail| G[Reject cleanly]
    F -->|pass| H[Plaintext]
```
