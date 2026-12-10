---
title: "2026-12-07 - Encryption & Decryption - Learning Point 123"
tags:
  - learning
  - encryption
created: 2026-12-07
---

# The Key Envelope Problem: Why Encrypting the Key Is Not a Free Lunch

## English

Envelope encryption is a pattern where you encrypt your data with a fast symmetric key (the data encryption key, or DEK), then encrypt that DEK with a longer-lived key (the key encryption key, or KEK). The appeal is operational: you can rotate the KEK without re-encrypting terabytes of data, because only the small wrapped DEKs need to be re-encrypted. But notice what has happened to the security argument. The DEK is now stored alongside the ciphertext, protected only by the KEK. If the KEK leaks, every wrapped DEK it protects becomes readable, and the attacker can decrypt every data object in one sweep. The envelope does not add cryptographic strength; it concentrates risk into a single point and trades that concentration for operational flexibility.

A concrete example: a cloud storage service keeps one KEK per customer in a hardware security module (HSM). Each uploaded file gets a fresh DEK, which is wrapped by the customer's KEK and stored in the file's header. Rotating the KEK means calling the HSM to unwrap and re-wrap each DEK — a cheap batch operation — without touching the file bodies. But if the HSM's master key is compromised, the attacker can unwrap every DEK for every customer in minutes. The protection is only as strong as the HSM's boundary, not as strong as the individual DEKs.

The pattern also creates a subtle question: where does the wrapped DEK live? If it sits in the same row as the ciphertext, a database dump hands the attacker both halves. If it lives in a separate key service, every decryption becomes a network call and the key service becomes a hot path that must be highly available — and a denial-of-service target. Neither placement is wrong, but each shifts the threat model. The right question is not 'is my DEK wrapped?' but 'what does an attacker need to reach in order to unwrap it, and how many independent barriers stand between them and my plaintext?'

Finally, envelope encryption quietly assumes the KEK outlives the DEK. That is usually true for rotation, but it fails for deletion: destroying a DEK destroys the data, but destroying a KEK may destroy nothing if the wrapped DEKs are also backed up elsewhere. Crypto-shredding — deleting the key to render data unreadable — only works if you can actually prove the key is gone from every backup, cache, and log. The envelope makes this harder, not easier, because the same DEK may appear in multiple wrapped copies across replicas and disaster-recovery sites.

So treat envelope encryption as an operational tool, not a security upgrade. It is excellent for rotation, for isolating per-tenant keys, and for keeping bulk data away from the most sensitive key material. It does not reduce the number of secrets you must protect — it rearranges them into a hierarchy where the top of the tree is now the single most valuable target in the system.

## 中文

信封加密（envelope encryption）係一種模式：你用一把快速嘅對稱金鑰（資料加密金鑰，data encryption key，簡稱 DEK）去加密你嘅資料，然後再用一把生命週期更長嘅金鑰（金鑰加密金鑰，key encryption key，簡稱 KEK）去加密嗰把 DEK。吸引人之處在於運維上嘅靈活性：你可以輪換 KEK 而唔需要重新加密幾 TB 嘅資料，因為只需要重新加密嗰啲細細嘅已包裝 DEK。但係要留意，安全論證已經悄悄改變咗。DEK 而家同密文一齊儲存，只係靠 KEK 保護。如果 KEK 洩漏，佢保護嘅每一個已包裝 DEK 都會變得可讀，攻擊者可以一次過解密所有資料物件。信封唔會增加密碼學強度；佢反而將風險集中到單一點，用呢種集中換取運維上嘅靈活性。

舉個具體例子：一間雲端儲存服務喺硬體安全模組（hardware security module，HSM）入面為每個客戶保留一把 KEK。每個上載嘅檔案都會獲發一把全新嘅 DEK，由客戶嘅 KEK 包裝之後儲存喺檔案標頭。輪換 KEK 只需要叫 HSM 解包同重新包裝每個 DEK——一個便宜嘅批次操作——完全唔使掂檔案本體。但係如果 HSM 嘅主金鑰被攻陷，攻擊者可以喺幾分鐘內解包每個客戶嘅每一個 DEK。保護強度只等於 HSM 邊界嘅強度，而唔係個別 DEK 嘅強度。

呢個模式仲帶出一個微妙嘅問題：已包裝嘅 DEK 究竟住喺邊？如果佢同密文放喺同一行，一次資料庫洩漏就會將兩半都交到攻擊者手上。如果佢住喺獨立嘅金鑰服務，每次解密就變成一次網路呼叫，而金鑰服務就變成熱路徑，必須高度可用——同時亦係阻斷服務攻擊嘅目標。兩種放置方式都唔算錯，但每種都會轉移威脅模型。正確嘅問題唔係「我嘅 DEK 有冇被包裝？」，而係「攻擊者要接觸到啲咩先可以解包佢，而我嘅明文同佢之間有幾多道獨立屏障？」

最後，信封加密默默假設 KEK 嘅壽命長過 DEK。對輪換嚟講通常係真嘅，但對刪除嚟講就唔成立：銷毀 DEK 會銷毀資料，但銷毀 KEK 可能咩都銷毀唔到，如果已包裝嘅 DEK 喺其他地方都有備份。密碼學銷毀（crypto-shredding）——即係刪除金鑰令資料無法讀取——只有喺你能夠真正證明金鑰已經從每個備份、快取同日誌消失嘅情況下先至有效。信封令呢件事更難，而唔係更容易，因為同一把 DEK 可能會以多個已包裝副本出現喺不同複本同災難復原站點。

所以，請將信封加密視為運維工具，而唔係安全升級。佢非常適合輪換、隔離每個租戶嘅金鑰，以及令大量資料遠離最敏感嘅金鑰材料。佢唔會減少你必須保護嘅秘密數量——佢只係將呢啲秘密重新排列成一個階層，而家樹頂係整個系統入面最有價值嘅目標。

## Key Takeaway

Envelope encryption buys operational flexibility for rotation and per-tenant isolation, but it concentrates risk into the KEK and does not reduce the number of secrets you must protect.

## Related Concepts
- Key Wrapping
- Key Rotation

## Diagram
```mermaid
flowchart TD
    A[Data] --> B[DEK encrypts data]
    B --> C[Ciphertext]
    D[KEK] --> E[KEK wraps DEK]
    E --> F[Wrapped DEK stored]
    C --> G[Stored object]
    F --> G
    D --> H[HSM boundary]
    H --> F
```
