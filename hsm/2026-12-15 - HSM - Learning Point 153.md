---
title: "2026-12-15 - HSM - Learning Point 153"
tags:
  - learning
  - hsm
created: 2026-12-15
---

# The Vault's Own Firmware as an Attack Surface: Supply Chain, Signing, and Rollback

## English

Every HSM ships with firmware — the operating system, cryptographic library, and policy engine that run inside the tamper boundary. That firmware is itself software written by humans, built from third-party components, and installed through a process. The uncomfortable consequence is that the vault's security is only as good as the provenance of code you never see, running on hardware you never inspect, updated by a vendor you cannot audit. Most of the interesting attacks on HSMs in recent years have not been mathematical; they have targeted the update process, the boot chain, or the configuration that decides which firmware is allowed to load.

A sound design treats firmware as a chain rather than a file. The device holds a root verification key — typically a vendor public key fused into hardware at manufacture — and each firmware image is signed. On boot, the device verifies the image signature before executing it, and ideally verifies a chain of stages so that a compromised early stage cannot substitute a later one. The subtlety is the trust anchor: if the verification key lives in rewritable flash, an attacker who can write flash can replace the key and then the firmware. That is why the anchor is usually in ROM or one-time-programmable memory, and why the vendor's signing infrastructure becomes a high-value target — compromise it and you can sign malicious firmware that every customer's device will accept.

Rollback is the second half of the problem. Even correctly signed firmware can be dangerous if it is old: a downgrade to a version with a known vulnerability defeats the whole point of patching. Devices therefore maintain a monotonic counter or a minimum acceptable version, stored so that it cannot be reset without triggering tamper response. This is where the HSM's clock and monotonicity machinery, and its tamper battery, quietly do security work: the counter must survive power loss and cannot be rolled back by an attacker who opens the case. The same logic applies to policy and configuration files, which are often as security-relevant as the code.

Operationally, firmware updates are a change-management problem with a cryptographic core. You need a maintenance window, a rollback plan, a way to verify the update actually took effect (version reporting, self-test results), and an audit record tying the update to an approval. Updates also interact with key material: some versions change how keys are wrapped or how mechanisms behave, so a fleet update can break applications that depended on old behaviour. Staged rollouts, canary partitions, and a documented compatibility matrix are the practical mitigations.

The deeper lesson is that an HSM is a long-lived device whose trustworthiness erodes if its software is frozen. A vault that never updates accumulates vulnerabilities; a vault that updates carelessly can be downgraded or fed malicious code. The healthy posture is a signed, verified, non-rollbackable update path with a rehearsed operational procedure — and an honest recognition that your security depends on a vendor's build pipeline as much as on the tamper mesh around the chip.

## 中文

每臺 HSM 都隨附韌體——也就是在防篡改邊界內運作的作業系統、密碼學函式庫與政策引擎。這些韌體本身也是人寫的軟體，由第三方元件建構，並透過某個流程安裝。令人不安的後果是：金庫的安全性，取決於你從未見過、在你從未檢視的硬體上執行、由你無法稽核的廠商所更新的程式碼之來源。近年針對 HSM 的有趣攻擊大多不是數學層面的；它們針對的是更新流程、開機鏈，或決定哪份韌體可以載入的設定。

健全的設計把韌體視為一條鏈，而非一個檔案。裝置持有一把根驗證金鑰——通常是製造時熔入硬體的廠商公鑰——而每份韌體映像都經過簽章。開機時，裝置在執行前先驗證映像簽章，理想上還驗證一連串階段，使被攻陷的早期階段無法替換後期階段。微妙之處在於信任錨：若驗證金鑰存放在可覆寫的快閃記憶體中，能寫入快閃的攻擊者就能替換金鑰、再替換韌體。這就是為何錨通常位於 ROM 或一次性可程式化記憶體，也是為何廠商的簽章基礎設施會成為高價值目標——攻陷它，你就能簽出每臺客戶裝置都會接受的惡意韌體。

降級是問題的另一半。即使簽章正確的韌體，若版本太舊也可能危險：降級到有已知漏洞的版本，就完全抵銷了修補的意義。因此裝置會維護單調計數器或最低可接受版本，並以無法在不觸發防篡改反應的情況下重設的方式儲存。正是在此處，HSM 的時鐘與單調性機制、以及它的防篡改電池，默默發揮安全作用：計數器必須在斷電後存活，且不能被拆開機殼的攻擊者回滾。同樣的邏輯也適用於政策與設定檔，它們在安全上的相關性往往不亞於程式碼。

在營運層面，韌體更新是一個帶有密碼學核心的變更管理問題。你需要維護視窗、回滾計畫、驗證更新確實生效的方法（版本回報、自我測試結果），以及把更新與核准綁在一起的稽核紀錄。更新也會與金鑰材料互動：某些版本會改變金鑰的包裝方式或機制的行為，因此一次機群更新可能弄壞依賴舊行為的應用程式。分階段推出、金絲雀分割區與書面的相容性矩陣，是實務上的緩解手段。

更深的教訓是：HSM 是長壽命裝置，若其軟體被凍結，可信度就會侵蝕。從不更新的金庫會累積漏洞；更新不慎的金庫則可能被降級或餵入惡意程式碼。健康的姿態是：有簽章、可驗證、不可回滾的更新路徑，搭配演練過的營運程式——並誠實承認你的安全同時取決於廠商的建置管線，以及晶片周圍的防篡改網格。

## Key Takeaway

An HSM's security depends on a signed, verified, non-rollbackable firmware chain anchored in immutable memory, making the vendor's build pipeline and your update procedure as security-critical as the tamper enclosure itself.

## Related Concepts
- Secure boot and trust anchors
- Rollback protection and monotonic counters

## Diagram
```mermaid
flowchart TD
    A[Root Verification Key in ROM] --> B[Firmware Image Signed by Vendor]
    B --> C[Boot Verifies Signature Before Execute]
    C --> D[Chain of Stages Verified]
    D --> E[Monotonic Version Counter Check]
    E --> F[Anti Rollback Minimum Version]
    F --> G[Load Firmware Inside Tamper Boundary]
    G --> H[Vendor Signing Infrastructure Trust Anchor]
```
