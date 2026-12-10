---
title: "2026-12-11 - Encryption & Decryption - Learning Point 133"
tags:
  - learning
  - encryption
created: 2026-12-11
---

# Cryptographic Erasure: Destroying Data by Destroying the Key

## English

Here is a question that surprises people: how do you delete a file that has been copied to a dozen backups, replicated across regions, and written to SSDs that quietly remap blocks? The naive answer — overwrite the bytes with zeros — is unreliable on modern storage. Flash memory wears out, so its controller performs wear leveling: it silently moves data to fresh physical cells and leaves the old ones untouched, meaning your 'overwrite' may never reach the original physical location. Magnetic disks with bad sectors, copy-on-write filesystems like ZFS and Btrfs, snapshots, and cloud object stores with versioning all make physical destruction of a specific record somewhere between difficult and impossible.

Cryptographic erasure (also called crypto-shredding) sidesteps the whole problem by changing what 'the data' means. Instead of trying to destroy the ciphertext, you encrypt the data under a key and then destroy the key. Once the key is gone — genuinely gone, not just removed from a config file — the ciphertext is indistinguishable from random noise, and every copy of it, wherever it lives, becomes worthless at the same instant. You do not need to find every replica; you only need to find and destroy one small secret. This is the digital equivalent of burning the only key to a vault instead of trying to melt down every copy of the contents.

This technique is used in real systems for exactly the cases where physical deletion is hopeless. Full-disk encryption schemes like those built into phones use it: the device is encrypted under a long-lived key, and 'factory reset' simply discards the key material, making the data unrecoverable in seconds rather than hours. Cloud providers offer per-object or per-tenant keys so that deleting a customer's data reduces to deleting their key. Compliance regimes that require 'right to erasure' increasingly accept crypto-shredding as a valid answer, because it is verifiable and instantaneous across backups.

The hard part is making sure the key is really destroyed. A key can linger in RAM, in swap files, in a hypervisor's memory snapshot, in a backup of the key management system itself, in a hardware security module's internal storage, or in the logs of the service that loaded it. If you keep a copy of the key 'just in case,' you have not erased anything. This is why serious implementations combine crypto-shredding with deliberate key destruction procedures: zeroing memory in a way the compiler cannot optimize away, revoking keys in the KMS, invalidating backups of the key, and auditing that no shadow copy exists.

There is also a subtle limitation. Crypto-shredding protects confidentiality of the ciphertext, but it does not destroy metadata — the fact that a record existed, its size, timestamps, or who accessed it may still be visible. And if the same key encrypted many records, destroying it destroys all of them at once, which is either exactly what you want or a catastrophic accident depending on the design. The lesson is that 'delete' in a distributed system is really 'make unrecoverable,' and the cheapest reliable way to do that is almost always to destroy the smallest possible secret.

## 中文

有個問題會讓人嚇一跳：你要怎麼刪掉一個已經被複製到十幾個備份、跨區域複寫、還寫進會偷偷重對映區塊的 SSD 的檔案？天真的答案——把位元組覆寫成零——在現代儲存裝置上並不可靠。快閃記憶體會耗損，所以它的控制器會做損耗均衡（wear leveling）：悄悄把資料搬到新的實體儲存格，舊的則原封不動，意味著你的「覆寫」可能永遠到不了原本的實體位置。有壞軌的磁碟、像 ZFS 與 Btrfs 這種寫時複製（copy-on-write）檔案系統、快照，以及有版本控制的雲端物件儲存，都讓「實體銷毀某一筆記錄」變得介於困難與不可能之間。

密碼學抹除（cryptographic erasure，也叫 crypto-shredding）乾脆改變「資料」的定義，繞過整個問題。與其試圖銷毀密文，你把資料用一把金鑰加密，然後銷毀那把金鑰。一旦金鑰真的消失——是真的消失，不只是從設定檔裡移除——密文就跟隨機雜訊無法區分，而它的每一份副本，無論在哪裡，都會在同一瞬間變得毫無價值。你不需要找到每一份複本，只需要找到並銷毀一個小小的秘密。這就像是燒掉保險庫唯一的那把鑰匙，而不是試圖把裡面每一份內容都熔掉。

這項技術被用在實務上正好是「實體刪除無望」的那些情境。手機內建的全碟加密就是這樣運作：裝置用一把長期金鑰加密，「恢復原廠設定」只是丟棄金鑰材料，讓資料在幾秒內而非幾小時內變得無法復原。雲端供應商提供以物件或租戶為單位的金鑰，讓「刪除某客戶的資料」簡化成「刪除他們的金鑰」。要求「被遺忘權」的法規也越來越接受密碼學抹除作為有效答案，因為它可驗證、且能瞬間涵蓋所有備份。

困難之處在於確保金鑰真的被銷毀。金鑰可能殘留在 RAM、置換檔（swap）、虛擬機器管理員的記憶體快照、金鑰管理系統本身的備份、硬體安全模組的內部儲存，或載入它的服務的日誌裡。如果你「以防萬一」留了一份金鑰，那你什麼也沒抹除。這就是為何認真的實作會把密碼學抹除跟刻意的金鑰銷毀程式結合：以編譯器無法最佳化掉的方式把記憶體清零、在 KMS 中撤銷金鑰、讓金鑰的備份失效，並稽核確認沒有影子副本存在。

還有一個微妙的限制。密碼學抹除保護的是密文的機密性，但它不銷毀中介資料（metadata）——某筆記錄曾經存在、它的大小、時間戳、誰存取過，這些可能仍然可見。而且如果同一把金鑰加密了許多記錄，銷毀它會一次銷毀全部，這要嘛正是你要的，要嘛就是災難性的意外，取決於設計。教訓是：在分散式系統裡，「刪除」其實是「使其無法復原」，而做到這件事最便宜可靠的方法，幾乎總是把最小的那個秘密銷毀掉。

## Key Takeaway

Destroying the key is often the only reliable way to delete data in a world of backups, wear-leveling storage, and snapshots — but only if the key is genuinely, verifiably gone.

## Related Concepts
- Key destruction
- Wear leveling

## Diagram
```mermaid
flowchart TD
    A[Plaintext Data] --> B[Encrypt With Key]
    B --> C[Ciphertext Copies]
    B --> D[Key Stored]
    D --> E[Destroy Key]
    E --> F[Key Gone]
    C --> G[All Copies Useless]
    F --> G
    G --> H[Data Erased]
```
