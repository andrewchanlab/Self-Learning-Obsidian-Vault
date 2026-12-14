---
title: "2026-12-14 - Encryption & Decryption - Learning Point 145"
tags:
  - learning
  - encryption
created: 2026-12-14
---

# Key Wrapping and the Two-Tier Key Hierarchy

## English

Real systems rarely encrypt data directly with a long-lived master key. Instead they use a two-tier hierarchy: a small number of key-encryption keys (KEKs) protect a much larger number of data-encryption keys (DEKs), and the DEKs do the actual work. The DEK is generated fresh for each object or session, used briefly, then encrypted under the KEK. That encrypted DEK is called a wrapped key, and the operation is key wrapping.

The motivation is operational, not mathematical. If every file in a storage system were encrypted directly under one master key, rotating that key would mean re-encrypting every file, which for petabytes is infeasible. With wrapping, rotation means generating a new KEK, unwrapping each DEK with the old KEK, and rewrapping it under the new one. The data itself never moves. The same trick lets you destroy data cryptographically: delete the wrapped DEK and the ciphertext becomes unrecoverable, even if a backup still holds the bytes.

Key wrapping is more than 'encrypt the key with another key'. Because the object being protected is itself high-value and fixed-length, dedicated wrapping modes exist. AES Key Wrap (RFC 3394) is designed for this: it produces output longer than the input by one 64-bit block, which serves as an integrity check, so tampering with the wrapped key is detected on unwrap. AES Key Wrap with Padding (RFC 5649) handles keys whose length is not a multiple of 64 bits. Some systems instead use an AEAD such as AES-GCM, which gives confidentiality and integrity in one step but requires careful nonce management.

The hierarchy can be deeper. A common pattern is a root key in a hardware security module (HSM), which wraps an intermediate KEK, which wraps per-tenant KEKs, which wrap per-object DEKs. Each layer limits blast radius: compromising one tenant's KEK does not expose another tenant's data, and the root key never leaves the HSM in plaintext. The wrapped keys can be stored alongside the ciphertext, because without the parent key they are just opaque bytes.

A useful analogy is a building's key system. The master key in the security office's safe does not open every office door directly; it opens the cabinets that hold the floor keys, which in turn open the individual doors. Rotating the master key means changing what is in the safe, not re-keying every door in the building. That is exactly the leverage key wrapping buys you.

## 中文

真實系統很少用一把長期的主金鑰直接加密資料。它們通常採用兩層階層：少數幾把金鑰加密金鑰（key-encryption key, KEK）保護為數眾多的資料加密金鑰（data-encryption key, DEK），由 DEK 做實際的工作。DEK 會針對每個物件或每個工作階段重新產生，短暫使用後，再用 KEK 加密起來。那段被加密的 DEK 稱為包裝金鑰（wrapped key），這個操作就叫金鑰包裝（key wrapping）。

動機是營運面的，不是數學面的。如果儲存系統裡每個檔案都直接用同一把主金鑰加密，那麼輪替那把金鑰就等於要把每個檔案重新加密，對 PB 等級的資料量根本不可行。有了包裝，輪替只需要產生新的 KEK，用舊 KEK 把每個 DEK 解包裝，再用新 KEK 重新包裝。資料本身完全不用搬動。同樣的技巧也能讓你以密碼學方式銷毀資料：只要刪掉包裝後的 DEK，密文就變得無法復原，即使備份裡還留著那些位元組也一樣。

金鑰包裝不只是「用另一把金鑰加密金鑰」那麼簡單。因為被保護的物件本身價值極高且長度固定，所以有專門的包裝模式。AES Key Wrap（RFC 3394）就是為此設計：它的輸出比輸入多一個 64 位元區塊，那個區塊充當完整性檢查，所以包裝金鑰被篡改時，解包裝會偵測到。AES Key Wrap with Padding（RFC 5649）則處理長度不是 64 位元倍數的金鑰。有些系統改用 AES-GCM 這類 AEAD，一步同時提供機密性與完整性，但需要小心管理 nonce。

階層可以更深。常見的模式是：硬體安全模組（hardware security module, HSM）裡有一把根金鑰，包裝一層中間 KEK，中間 KEK 再包裝各租戶的 KEK，各租戶 KEK 再包裝各物件的 DEK。每一層都限制爆炸半徑：攻破某個租戶的 KEK 不會暴露另一個租戶的資料，而根金鑰永遠不會以明文離開 HSM。包裝後的金鑰可以和密文放在一起，因為少了上一層金鑰，它們就只是一堆不透明的位元組。

一個好用的類比是大樓的鑰匙系統。保全室保險箱裡的主鑰匙不會直接開每一間辦公室的門；它開的是放著樓層鑰匙的櫃子，樓層鑰匙再開個別的門。輪替主鑰匙只代表更換保險箱裡的東西，而不是把整棟大樓的門鎖全部換掉。這正是金鑰包裝帶來的槓桿。

## Key Takeaway

Key wrapping builds a hierarchy where cheap-to-rotate KEKs protect many DEKs, enabling fast key rotation and cryptographic erasure without re-encrypting bulk data.

## Related Concepts
- Envelope encryption
- Cryptographic erasure

## Diagram
```mermaid
flowchart TD
    ROOT[Root Key in HSM] --> KEK[Intermediate KEK]
    KEK --> TENANT[Per Tenant KEK]
    TENANT --> GEN[Generate Fresh DEK]
    GEN --> DATA[Encrypt Data with DEK]
    GEN --> WRAP[Wrap DEK under KEK]
    WRAP --> STORE[Store Wrapped DEK]
    WRAP --> ROTATE[Rotate KEK]
    WRAP --> DESTROY[Delete Wrapped DEK]
```
