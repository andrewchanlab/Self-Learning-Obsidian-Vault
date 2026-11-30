---
title: "2026-11-24 - HSM - Learning Point 90"
tags:
  - learning
  - hsm
created: 2026-11-24
---

# The HSM as a Non-Exportable Identity: Keys That Cannot Be Copied

## English

There is a property of HSMs that is easy to state and hard to appreciate: a key generated inside the vault can be made genuinely non-exportable. Not 'exportable but we promise not to', not 'encrypted on disk', but mathematically and physically unable to leave the tamper boundary in usable form. This single property changes the security model of an entire system, because it means the key is not a piece of data that can be duplicated. It is closer to an identity that exists in exactly one place.

Think about what happens when a private key is just a file. Anyone who can read the file can make an unlimited number of copies. You cannot tell the original from a copy. You cannot revoke one copy without revoking all of them. You cannot prove that a signature was made by 'the real key holder' rather than by someone who copied the key last year. The whole notion of non-repudiation, where a signer cannot later deny having signed, collapses if the key could have been cloned. A signature only proves that *someone with the key* signed, and if the key is copyable, that someone is potentially anyone.

An HSM fixes this by making the key a resident of a specific physical device. The key is generated inside, marked non-extractable, and used only through the device's own cryptographic engine. If you want a second copy for redundancy, you do not copy the key; you either replicate it under a controlled ceremony into another HSM (which is itself an auditable event), or you accept the risk and design around it. The key's uniqueness is a property of the hardware, not of a policy document.

This has practical consequences that surprise people. First, you cannot 'just move' the key to a new appliance during a refresh; you need a migration ceremony with wrapping keys and explicit export permissions, or you regenerate and re-issue certificates. Second, backups are not file copies; they are wrapped exports that only a compatible HSM with the right wrapping key can reconstitute. Third, if the device is destroyed, the key is destroyed, and no amount of forensic effort will recover it. That is a feature, not a bug, but it means disaster recovery must be planned before the disaster.

The deeper point is that non-exportability converts a cryptographic secret into something with the properties of a physical object: it occupies one location, it can be accounted for, and its movements can be logged. That is what lets an HSM serve as a root of trust for identity, code signing, or payment authorisation. The security comes not from the algorithm but from the fact that the key is a singular, locatable thing.

## 中文

HSM 有一個特性，說出來很容易，體會卻很難：在金庫內產生的金鑰，可以被設定為真正不可匯出。不是「可匯出但我們承諾不會」，不是「在磁碟上加密」，而是在數學上和物理上都無法以可用的形式離開防篡改邊界。這一個特性就改變了整個系統的安全模型，因為它意味著金鑰不是一份可以被複製的資料。它更接近一個只存在於一個地方的身份。

想想當私鑰只是一份檔案時會怎樣。任何能讀取該檔案的人都可以製造無限多份副本。你分不出正本和副本。你不能只撤銷其中一份而不撤銷全部。你無法證明某個簽名是由「真正的金鑰持有人」所簽，而不是由去年複製了金鑰的人所簽。如果金鑰可能被複製，整個「不可否認性（non-repudiation）」的概念——即簽署者日後不能否認自己簽過——就會崩塌。簽名只證明「某個持有金鑰的人」簽了，而如果金鑰可複製，那個「某人」就可能是任何人。

HSM 透過讓金鑰成為某部特定實體裝置的居民來解決這個問題。金鑰在內部產生、標記為不可匯出，並且只能透過裝置自己的密碼引擎使用。如果你想要第二份作備援，你不是複製金鑰；你要麼在受控儀式下把它複製到另一部 HSM（這本身就是一個可審計的事件），要麼接受風險並在架構上繞開它。金鑰的唯一性是硬體的屬性，不是政策檔案的屬性。

這帶來一些令人意外的實際後果。第一，在裝置更新換代時你不能「直接把金鑰搬過去」；你需要一個遷移儀式，用包裝金鑰和明確的匯出許可權，或者重新產生金鑰並重新簽發憑證。第二，備份不是檔案複製，而是被包裝的匯出物，只有擁有正確包裝金鑰的相容 HSM 才能還原。第三，如果裝置被銷毀，金鑰就被銷毀，再多的鑑證工作也救不回來。這是特性而非缺陷，但意味著災難復原必須在災難之前就規劃好。

更深一層的重點是：不可匯出性把一個密碼學秘密轉化為具有物理物件特性的東西——它佔據一個位置、可以被點算、它的移動可以被記錄。這正是 HSM 能夠作為身份、程式碼簽署或支付授權之信任根的原因。安全不是來自演演算法，而是來自金鑰是一件獨一無二、可定位的事物。

## Key Takeaway

Non-exportability turns a key from copyable data into a singular, locatable identity, which is what makes non-repudiation and true trust anchors possible.

## Related Concepts
- Non-repudiation
- Key migration ceremonies

## Diagram
```mermaid
flowchart TD
    A[Private Key As File] --> B[Readable By Anyone]
    B --> C[Unlimited Copies]
    C --> D[No Non Repudiation]
    E[Key Generated In HSM] --> F[Marked Non Exportable]
    F --> G[Used Only Inside Device]
    G --> H[Single Unique Identity]
```
