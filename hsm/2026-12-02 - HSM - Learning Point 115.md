---
title: "2026-12-02 - HSM - Learning Point 115"
tags:
  - learning
  - hsm
created: 2026-12-02
---

# The HSM as a Source of Truth: Rebuilding State From the Vault After a Disaster

## English

Most discussion of HSM disaster recovery focuses on the obvious question: can we restore the keys? But there is a second, quieter question that matters just as much: after a disaster, how do we know which keys exist, which ones are current, and which ones are retired? In a software key store, that information usually lives in the same database as everything else, and if the database is lost, the inventory of keys is lost with it. In a well-run HSM deployment, the vault itself becomes the authoritative inventory, and the recovery procedure is partly a matter of reading the vault rather than restoring a backup of a database.

This is possible because HSMs are deliberately poor at forgetting. A key that was generated inside the device and never destroyed is still there, with its label, its identifier, and its attributes intact, even if the application that used it has been rebuilt from scratch. After a catastrophic failure, an operator can enumerate the vault, list every object, and compare that list against the expected inventory. Anything present in the vault but absent from the inventory is a candidate for investigation — an orphan key, a key from a decommissioned system, or a sign that something was created without going through the proper ceremony.

The reverse comparison is equally valuable. If the inventory says a key should exist and the vault says it does not, that is a strong signal that the disaster was not purely accidental — someone destroyed the key, or the vault was replaced, or the backup did not include it. The HSM's audit log, which records object creation, destruction, and use, becomes the forensic record that lets you reconstruct the timeline. This is why audit logs and key inventories should be exported regularly to a separate, append-only system: the HSM is the source of truth, but only while it is alive.

There is a practical discipline that follows from this. Every key in the vault should have a label and identifier that encode its purpose, its owning system, and its creation date, in a format that a human can read during an incident at 3 a.m. 'key-prod-tls-api-2026-03' is infinitely more useful than 'key_0042'. The HSM does not enforce naming conventions, so this discipline has to be imposed by the ceremony script that creates the keys. It costs almost nothing at creation time and saves enormous effort during recovery.

So the HSM is not just a vault for secrets; it is a durable, tamper-evident record of what secrets exist. Treating it that way changes how you design backups: you back up the keys, yes, but you also regularly export the object inventory and the audit log, and you rehearse the procedure of reading them. The vault is the one part of your infrastructure that is designed to survive, so it makes sense to let it carry more of the burden of knowing what you have.

## 中文

關於 HSM 災難復原的討論，大多集中在一個明顯的問題：我們能否還原金鑰？但還有第二個較少人談、卻同樣重要的問題：災難之後，我們怎麼知道哪些金鑰存在、哪些是現行的、哪些已退役？在軟體金鑰儲存中，這些資訊通常與其他所有東西一起存放在同一個資料庫裡，一旦資料庫遺失，金鑰清單也隨之消失。在管理良好的 HSM 部署中，金庫本身成為權威的清單，而復原程式有一部分就是讀取金庫，而不是還原某個資料庫的備份。

這之所以可行，是因為 HSM 刻意不善於遺忘。一把在裝置內產生、從未銷毀的金鑰，仍然存在，它的標籤、識別碼與屬性完好無損，即使使用它的應用程式已經從零重建。在災難性故障之後，操作員可以列舉金庫、列出每一個物件，並把該清單與預期的清單比對。凡是在金庫中存在、但不在清單上的，都是待調查的候選——孤兒金鑰、已退役系統留下的金鑰，或是有東西未經正式儀式就被建立的跡象。

反向比對同樣有價值。如果清單說某把金鑰應該存在，而金庫說它不存在，這是一個強烈訊號：這場災難並非純屬意外——有人銷毀了該金鑰，或金庫被更換了，或備份沒有包含它。HSM 的稽核日誌記錄了物件的建立、銷毀與使用，成為讓你重建時間線的法證記錄。這就是為何稽核日誌與金鑰清單應定期匯出到另一個只可追加（append-only）的系統：HSM 是真相的來源，但只在它活著的時候才是。

由此衍生出一套實務紀律。金庫裡的每一把金鑰，都應有一個標籤與識別碼，以人類可讀的格式編碼其用途、所屬系統與建立日期，讓人在凌晨三點處理事故時看得懂。「key-prod-tls-api-2026-03」比「key_0042」有用得多。HSM 不會強制命名慣例，所以這套紀律必須由建立金鑰的儀式指令碼施加。它在建立時幾乎不花成本，卻在復原時節省巨大心力。

所以 HSM 不只是秘密的金庫；它是「有哪些秘密存在」的一份持久、防篡改的記錄。這樣看待它，會改變你設計備份的方式：你備份金鑰，沒錯，但你也要定期匯出物件清單與稽核日誌，並演練讀取它們的程式。金庫是你的基礎設施中唯一被設計成要存活下來的一部分，所以讓它多承擔一點「知道自己擁有什麼」的責任，是合理的。

## Key Takeaway

A well-run HSM doubles as the authoritative inventory of which keys exist, so recovery means reading the vault and its audit log, not just restoring a database.

## Related Concepts
- Audit log export
- Key naming conventions

## Diagram
```mermaid
flowchart TD
    A[Disaster Occurs] --> B[Rebuild Application]
    B --> C[Enumerate Vault Objects]
    C --> D[Compare With Expected Inventory]
    D --> E[Vault Has Extra Keys]
    D --> F[Inventory Missing Keys]
    E --> G[Investigate Orphans]
    F --> H[Check Audit Log]
```
