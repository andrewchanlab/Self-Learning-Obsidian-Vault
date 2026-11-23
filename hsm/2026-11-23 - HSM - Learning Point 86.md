---
title: "2026-11-23 - HSM - Learning Point 86"
tags:
  - learning
  - hsm
created: 2026-11-23
---

# The HSM as a Data-Destroying Machine: Why 'Erase' Is a Cryptographic Operation

## English

Most people think of an HSM as a place where secrets are kept. Less obvious is that a huge part of an HSM's design is about making secrets disappear completely and irreversibly, on purpose, at exactly the right moment. Inside the tamper boundary, key material lives in volatile memory (RAM backed by a battery or supercapacitor) while the device is powered and unlocked, and in encrypted form in non-volatile storage otherwise. The moment a tamper sensor fires, the power rail is cut, the volatile memory loses its contents within milliseconds, and the encrypted blob on flash is useless because the wrapping key was only ever in RAM. This is called zeroisation, and it is a designed feature, not an accident. Some modules go further and physically destroy the storage die or flood the enclosure with a chemical that etches the silicon.

The tricky part is that 'erase' is not a single action. A key exists in many places at once: the persistent store, the session cache, the mechanism's internal state, the CPU registers, the DMA buffers of the crypto accelerator, and even the host's memory if the key was ever exported. A well-designed HSM treats key destruction as a protocol: it must invalidate the persistent object, mark the handle as dead so that any outstanding session gets a clear error rather than a stale pointer, scrub the memory pages, and record the destruction event in the audit log with a timestamp and the identity of whoever authorised it. If any of these steps is skipped, you get a 'ghost key' — a key that is supposed to be gone but still answers to some old handle.

The classic failure mode is not a broken HSM but a broken process around it. Imagine an engineer who deletes a key object during a rotation, but the key was also cached in a long-lived session on a load balancer. The HSM reports the object as destroyed, the audit log shows the destruction, and yet the session keeps signing for another hour because the mechanism still holds a copy in its working state. Good HSM policies therefore require that destruction be followed by session termination and a verification step: try to use the handle and confirm the HSM refuses. Some organisations go further and require a 'destruction ceremony' — two custodians, a script, and a signed record — mirroring the key generation ceremony, so that the end of a key's life is as auditable as its beginning.

There is also a subtle cryptographic point: destroying a key is only meaningful if no copy exists outside the vault. If the key was ever wrapped and exported for backup, zeroisation of the HSM does not erase the backup. This is why export policies are so tightly controlled: every export creates a parallel copy that the HSM cannot reach. The mental model is that the HSM is not a vault in the sense of a safe that holds things forever; it is closer to a furnace that can reduce a key to nothing, but only the copies it physically holds. The rest of the copies are someone else's problem, and the audit log is the only way to know they exist.

Finally, destruction has a legal and operational dimension. Some regulations require that key material be destroyed at end of life and that destruction be provable. Others require that certain keys (for legal intercept, for escrow, for long-term signature verification) not be destroyed at all, which creates tension with the security team's instinct to shred everything. The HSM's role here is to make destruction a deliberate, logged, authorised act rather than a side effect of a power failure or a firmware bug — and to make the difference between 'the HSM erased it' and 'the HSM lost it' visible in the record.

## 中文

多數人認為 HSM 是保管秘密的地方。較少人留意的是，HSM 設計中很大一部分，其實是關於如何讓秘密在正確的時刻、以完全且不可逆的方式消失。在防篡改邊界之內，金鑰材料在通電並解鎖時存放於揮發性記憶體（由電池或超級電容支撐的 RAM），其餘時間則以加密形式存放於非揮發性儲存。一旦篡改感測器觸發，電源軌被切斷，揮發性記憶體在數毫秒內失去內容，而快閃記憶體上的加密資料塊因為包裝金鑰只存在於 RAM 中而變得無用。這稱為零化（zeroisation），是刻意設計的功能，而非意外。有些模組更進一步，物理摧毀儲存晶粒，或以化學物質蝕刻矽片。

棘手之處在於，「抹除」不是單一動作。同一把金鑰同時存在於多處：持久儲存、工作階段快取、機制內部狀態、CPU 暫存器、加密加速器的 DMA 緩衝區，甚至主機記憶體（若金鑰曾被匯出）。設計良好的 HSM 把金鑰銷毀視為一套協定：必須使持久物件失效、把控制程式碼標記為死亡，令任何未完成的工作階段收到明確錯誤而非懸空指標、清洗記憶體頁，並在稽核日誌中記錄銷毀事件，附上時間戳與授權者身分。若漏掉任何一步，就會出現「幽靈金鑰」——一把理應消失、卻仍回應舊控制程式碼的金鑰。

典型的失敗模式不在 HSM 本身，而在其周邊流程。設想一位工程師在輪換期間刪除金鑰物件，但該金鑰同時快取在負載平衡器上的長期工作階段中。HSM 回報物件已銷毀，稽核日誌也顯示銷毀，然而該工作階段仍能繼續簽署一小時，因為機制的工作狀態中仍持有副本。因此良好的 HSM 政策要求：銷毀後必須終止工作階段並進行驗證——嘗試使用該控制程式碼，確認 HSM 拒絕。有些組織更進一步，要求「銷毀儀式」——兩位保管人、一支指令碼、一份簽署記錄——與金鑰生成儀式對稱，使金鑰生命的終點與起點同樣可稽核。

還有一個微妙的密碼學要點：只有當金鑰在保險庫外不存在任何副本時，銷毀才有意義。若金鑰曾被包裝並匯出作備份，HSM 的零化並不會抹除備份。這正是匯出政策如此嚴格的原因：每次匯出都會產生一份 HSM 無法觸及的平行副本。心智模型是：HSM 不是一個永久儲存物品的保險箱，而更接近一座能把金鑰化為烏有的熔爐——但只限於它物理上持有的副本。其餘副本是別人的問題，而稽核日誌是唯一能知道它們存在的方法。

最後，銷毀具有法律與營運層面。某些法規要求在生命週期結束時銷毀金鑰材料，並要求銷毀可被證明。另一些法規要求某些金鑰（合法攔截、託管、長期簽章驗證）根本不得銷毀，這與安全團隊「全部 shred」的本能相衝突。HSM 在此的角色，是讓銷毀成為刻意、有記錄、經授權的行為，而非停電或韌體錯誤的副作用——並讓「HSM 把它抹除了」與「HSM 把它弄丟了」之間的差別在記錄中清晰可見。

## Key Takeaway

A well-designed HSM treats key destruction as an auditable protocol — invalidate, scrub, verify, log — so that 'gone' is a provable state rather than a hope.

## Related Concepts
- Zeroisation
- Key lifecycle

## Diagram
```mermaid
flowchart TD
    A[Key material in HSM] --> B[Volatile RAM while unlocked]
    A --> C[Encrypted blob on flash]
    B --> D[Tamper sensor fires]
    D --> E[Power rail cut]
    E --> F[RAM loses contents]
    F --> G[Wrapping key gone]
    G --> H[Flash blob useless]
    C --> H
```
