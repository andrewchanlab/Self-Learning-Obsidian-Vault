---
title: "2026-12-03 - Encryption & Decryption - Learning Point 113"
tags:
  - learning
  - encryption
created: 2026-12-03
---

# The Key Ceremony: How a Secret Is Born Without Ever Being Seen

## English

Most discussions of cryptography focus on algorithms, but the moment a key is created is often the most fragile part of the whole system. If a key is generated on someone's laptop, copied to a USB stick, emailed to a colleague, and pasted into a config file, the math is irrelevant — the key has already leaked. A key ceremony is the structured, audited procedure by which a high-value key is generated, split, and distributed without ever existing in one readable place. Understanding it shows you what "key management" really means beyond a checkbox.

The first principle is that the key should be generated inside the device that will use it, ideally a hardware security module (HSM) — a tamper-resistant appliance designed so that the private key never leaves in plaintext. The HSM has a hardware random number generator, and the key exists only in its protected memory. What leaves the HSM is either a wrapped (encrypted) copy or, better, nothing at all: the HSM simply performs the cryptographic operations on request. This is called non-exportability and it is the single most valuable property a key can have.

The second principle is separation of duties. No single person should be able to activate, use, or export a root key alone. The classic technique is Shamir's Secret Sharing, invented by Adi Shamir in 1979: split a secret into N shares such that any K of them reconstruct it, but any K−1 reveal nothing. A typical ceremony might split the master key into five shares held by five different officers in five different locations, with a threshold of three. Two colluding insiders cannot recover the key; three acting together can, and the ceremony records that they did.

The third principle is auditability. A well-run ceremony has a script, witnesses, tamper-evident bags, serial-number checks, and a written record of every step. The goal is not paranoia for its own sake — it is to make it possible, months later, to answer the question "could this key have been copied?" If the answer is "no, because it was generated inside the HSM, three of five officers were present, and the logs are intact," then the key's integrity is a documented fact rather than a hope.

For most developers, a full ceremony is overkill. But the underlying ideas scale down usefully. Generate keys in the environment that will use them, not on a developer laptop. Never let a production key pass through email, chat, or a ticket. Use a secrets manager that supports audit logs and access control. And when you do need to move a key, wrap it — encrypt it with a key-encryption key that lives somewhere else. The ceremony is just the extreme end of a spectrum that every system sits on somewhere.

## 中文

大部分關於密碼學嘅討論都集中喺演演算法，但金鑰誕生嘅一刻，往往先係整個系統最脆弱嘅部分。如果一條金鑰喺某人嘅手提電腦上產生、複製落 USB、用電郵寄畀同事、再貼入設定檔，咁數學已經唔重要——條金鑰早就洩漏咗。金鑰儀式（key ceremony）就係一套有結構、可審計嘅程式，用嚟產生、分割同分發高價值金鑰，而條金鑰從未以可讀形式存在於任何一個地方。理解佢，你就會明白「金鑰管理」真正意味住啲乜，而唔止係一個勾選項。

第一原則係：金鑰應該喺將會使用佢嘅裝置內部產生，最好係硬體安全模組（HSM）——一種防篡改嘅裝置，設計到私鑰永遠唔會以明文離開。HSM 內建硬體隨機數產生器，金鑰只存在於佢受保護嘅記憶體入面。離開 HSM 嘅，要麼係被包裝（加密）咗嘅副本，要麼更好嘅情況係乜都唔離開：HSM 只係應要求執行密碼運算。呢個叫做不可匯出性（non-exportability），係一條金鑰可以擁有嘅最有價值屬性。

第二原則係職責分離。冇任何單一個人應該可以獨自啟動、使用或者匯出根金鑰。經典技術係 Shamir 秘密分享（Shamir's Secret Sharing），由 Adi Shamir 於 1979 年提出：將一個秘密拆成 N 份，任何 K 份可以重組佢，但任何 K−1 份乜都揭示唔到。一個典型儀式可能會將主金鑰拆成五份，由五位唔同主管喺五個唔同地點持有，門檻設為三。兩個串通嘅內部人重組唔到條金鑰；三個人一齊就可以，而儀式會記錄低佢哋做過。

第三原則係可審計性。一個運作良好嘅儀式有指令碼、有見證人、有防篡改封條袋、有序列號核對，同埋每一步嘅書面記錄。目標唔係為咗偏執而偏執——而係令幾個月之後，你仍然可以答到一條問題：「呢條金鑰有冇可能被複製過？」如果答案係「冇，因為佢喺 HSM 內部產生、五位主管中有三位在場、日誌完整」，咁條金鑰嘅完整性就係一個有檔案記錄嘅事實，而唔係一個希望。

對大部分開發者嚟講，完整嘅儀式係殺雞用牛刀。但背後嘅概念可以好好咁縮細應用。喺將會使用金鑰嘅環境產生金鑰，而唔係喺開發者手提電腦。永遠唔好畀生產金鑰經過電郵、聊天或者工單。使用支援審計日誌同存取控制嘅金鑰管理服務。而當你真係要移動金鑰時，將佢包裝——用一條存放喺其他地方嘅金鑰加密金鑰嚟加密佢。儀式只係一個光譜嘅極端，而每個系統都喺呢個光譜上面某個位置。

## Key Takeaway

A key is safest when it is generated inside the device that uses it, split so no single person holds it whole, and logged so its integrity can be proven later.

## Related Concepts
- Key Management Lifecycle
- Key Custody in Practice: Hardware Security Modules

## Diagram
```mermaid
flowchart TD
    A[Key Generation Need] --> B[HSM Hardware Random Generator]
    B --> C[Key Exists Only In HSM]
    C --> D[Non Exportability]
    C --> E[Shamir Secret Sharing]
    E --> F[Five Shares Threshold Three]
    F --> G[Separate Officers Locations]
    G --> H[Audited Ceremony Records]
    D --> H
```
