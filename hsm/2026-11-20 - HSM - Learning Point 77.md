---
title: "2026-11-20 - HSM - Learning Point 77"
tags:
  - learning
  - hsm
created: 2026-11-20
---

# Key Import and the Migration Ceremony: Getting an Existing Key Into the Vault

## English

Most HSM documentation describes keys that were born inside the device, but real deployments almost always begin with a key that already exists somewhere else — in a file, in a Java keystore, in a legacy software system. The act of moving that key in is called key import, and it is the single most delicate operation an HSM performs, because for a brief window the key exists in plaintext outside the boundary. HSMs handle this with a structured ceremony. The key is first wrapped (encrypted) under a transport key, and that transport key is itself exchanged with the HSM using a key agreement or key transport scheme — commonly asymmetric, so that the HSM holds a private key and the importing party uses the corresponding public key. The wrapped blob is then submitted to the HSM, which unwraps it inside the tamper boundary and immediately re-wraps it under a key that never leaves the device. From that moment the original plaintext is unrecoverable — which is exactly the point, and also exactly the risk if the ceremony goes wrong.

The reason this is a ceremony and not a command is that every step is auditable and witnessed. An operator generates the transport key pair, exports the public half, wraps the key material, submits it, and destroys the plaintext copy — each step logged, often with two people present. Many organisations split the wrapping key across multiple custodians so that no single person can reconstruct it, mirroring the M-of-N pattern used for backup. The HSM's audit log records the import as a distinct event type with the key's attributes (algorithm, size, extractable flag, usage flags) so that a later auditor can prove the key arrived once and was never imported again.

There is a subtle trap: most HSMs let you set the imported key's attributes at import time, and some of those attributes can only be tightened, never loosened. Under PKCS#11, the usage attributes can be changed later with `C_SetAttributeValue`, so a key imported as signing-only can be given decrypt or unwrap rights afterwards. What you can never undo is extractability: `CKA_EXTRACTABLE` may only be moved from true to false, so a key you import as extractable stays extractable forever, defeating the purpose of the vault. In practice, then, the mistakes you cannot repair are the permissive ones, and you should import a key as non-extractable with the narrowest possible usage set in the first place. Good practice is to import a key as non-extractable, with the narrowest possible usage set, and to test the import in a staging HSM first with a throwaway key of the same type.

A related pattern is the 'import once, then rotate' rule. Because the original plaintext copy must be destroyed after import, and because you can never be certain that destruction was complete (backups, snapshots, deleted files on disk), many security teams treat an imported key as permanently suspect and schedule its replacement with a natively generated key as soon as the dependent systems can tolerate a rotation. The HSM cannot verify that the source copy was destroyed — that is a procedural control, not a technical one, and it belongs in the ceremony script with a signed attestation.

Finally, interoperability matters here. Wrapped key formats differ: PKCS#8, PKCS#12, the HSM vendor's proprietary blob format, and the PKCS#11 `C_WrapKey` and `C_UnwrapKey` functions, which you call with a wrapping mechanism such as `CKM_AES_KEY_WRAP`. Note the asymmetry in the rules: wrapping (that is, exporting) a key requires that key to have `CKA_EXTRACTABLE` set to true, whereas unwrapping only requires the unwrapping key to carry `CKA_UNWRAP` — the recovered key is extractable by default unless its template says otherwise. So if you import using a vendor-specific format you may not be able to move that key to another vendor's HSM later without unwrapping it, which in turn means exporting a copy, which defeats the point. The safest long-term posture is to import only keys you can afford to re-issue, and to generate everything else natively inside the vault.

## 中文

大部分 HSM 文件講嘅都係「喺機入面出世」嘅金鑰，但真實部署幾乎每次都係由一把已經存在喺其他地方嘅金鑰開始 —— 可能喺檔案入面、喺 Java keystore 入面、喺舊嘅軟件系統入面。將嗰把金鑰搬入去嘅動作叫「金鑰匯入」（key import），而佢係 HSM 做過最 delicate 嘅操作，因為喺短暫嘅窗口入面，金鑰以明文形式存在喺邊界之外。HSM 用一個有結構嘅儀式去處理：首先用一把「運輸金鑰」（transport key）將金鑰包裝（wrap，即加密），而運輸金鑰本身就要同 HSM 交換 —— 通常用非對稱方式，即 HSM 揸住私鑰，匯入方用對應嘅公鑰。包裝好嘅 blob 交去 HSM，HSM 喺防篡改邊界內解包，然後即刻用一把永遠唔會離開部機嘅金鑰重新包裝。由嗰一刻開始，原本嘅明文就無法復原 —— 呢個正正係重點，但亦都係儀式出錯時嘅風險所在。

點解呢個係儀式而唔係一條指令？因為每一步都要可審計、有見證。操作員產生運輸金鑰對、匯出公鑰部分、包裝金鑰材料、提交、銷毀明文副本 —— 每一步都記錄，好多時仲要兩個人同時在場。唔少機構會將包裝金鑰拆分俾多個保管人，令任何單一人都重構唔到，同備份用嘅 M-of-N 模式一樣。HSM 嘅審計日誌會將匯入記錄成一個獨立事件類型，連同金鑰屬性（演算法、長度、extractable 旗標、用途旗標）一齊記低，令日後嘅審計員可以證明把金鑰只係匯入過一次、之後冇再匯入。

有個微妙嘅陷阱：大部分 HSM 喺匯入時讓你設定金鑰屬性，而其中部分屬性只可以收緊、唔可以放寬。喺 PKCS#11 之下，用途屬性可以用 `C_SetAttributeValue` 稍後修改，所以一把匯入時只標咗「可簽名」嘅金鑰，日後可以補返解密或解包權限。但你永遠補唔返嘅係可匯出性：`CKA_EXTRACTABLE` 只能由 true 改成 false，所以如果你將金鑰匯入成 extractable，佢就永遠 extractable，完全破壞咗 vault 嘅意義。即係話，補得返嘅係「俾得太少」，補唔返嘅係「俾得太多」——所以好嘅做法係：一開始就匯入為 non-extractable、用途集合收得越窄越好，並且先喺 staging HSM 用一把同類型嘅棄用金鑰試一次。

另一個相關模式係「匯入一次，然後輪換」嘅規則。因為匯入之後原本嘅明文副本必須銷毀，而你永遠唔能夠確定銷毀係徹底嘅（備份、快照、磁碟上被刪嘅檔案），所以好多安全團隊會視匯入嘅金鑰為「永久可疑」，並盡快安排用原生產生嘅金鑰取代佢，只要依賴佢嘅系統頂得住一次輪換。HSM 驗證唔到來源副本有冇銷毀 —— 嗰個係程序上嘅控制，唔係技術上嘅，所以佢應該寫入儀式腳本，並附上簽署嘅證明。

最後，互通性喺呢度好重要。包裝金鑰嘅格式各有不同：PKCS#8、PKCS#12、廠商專有 blob 格式，以及 PKCS#11 嘅 `C_WrapKey` 同 `C_UnwrapKey` 函數（呼叫時會傳入例如 `CKM_AES_KEY_WRAP` 之類嘅包裝機制）。如果你用廠商專有格式匯入，日後就可能冇辦法唔解包就搬去另一間廠商嘅 HSM —— 要留意規則當中的不對稱：包裝（即匯出）一把金鑰，要求該金鑰的 `CKA_EXTRACTABLE` 為 true；而解包只要求解包金鑰具備 `CKA_UNWRAP`，被還原出來嘅金鑰預設 extractable，除非 template 另有指定。長遠最穩陣嘅姿態係：只匯入你可以負擔重新簽發嘅金鑰，其餘全部喺 vault 內原生產生。

## Key Takeaway

Importing a key into an HSM is a witnessed ceremony with permanent consequences, so import only keys you can afford to re-issue and generate everything else natively.

## Related Concepts
- Key wrapping
- PKCS#11 C_UnwrapKey

## Diagram
```mermaid
flowchart TD
    A[Plaintext Key Outside] --> B[Wrap Under Transport Key]
    B --> C[Export HSM Public Key]
    C --> D[Submit Wrapped Blob]
    D --> E[Unwrap Inside HSM]
    E --> F[Rewrap Under Internal Key]
    F --> G[Destroy Plaintext Copy]
    G --> H[Audit Log Records Import]
```
