---
title: "2026-11-20 - HSM - Learning Point 78"
tags:
  - learning
  - hsm
created: 2026-11-20
---

# The HSM as a Failure Domain: Blast Radius When the Vault Itself Is Compromised

## English

Security architecture usually asks 'how do we stop an attacker getting in?' but the more useful question for an HSM deployment is 'what happens to everything else if this one device is compromised?' An HSM is not just a protector; it is a single point of trust, and single points of trust are single points of failure in the security sense. If an attacker achieves code execution inside the tamper boundary — through a firmware flaw, a supply-chain implant, or a side-channel that leaks key material — they do not merely steal one key. They inherit every key the device holds, every policy the device enforces, and the authority to sign anything those keys can sign. The blast radius is defined not by the HSM but by what the HSM has been trusted to do.

This is why mature designs partition authority deliberately. A code-signing HSM should not also hold TLS keys. A payment HSM should not share an appliance with a PKI root. The reasoning is not paranoia but arithmetic: the probability of compromise is roughly the sum of the attack surfaces, while the damage is the union of the authorities. Splitting one large HSM into several smaller ones with disjoint key sets converts a catastrophic single event into a contained one. Some organisations go further and use different vendors for different trust domains, so that a flaw in one vendor's firmware cannot cascade.

A second dimension is the direction of trust. If the HSM is the root of trust for a certificate authority, compromising it lets an attacker mint certificates for any domain — a failure that is global and effectively permanent, because revocation cannot un-sign what has already been trusted. If the HSM only signs firmware for one product line, the blast radius is that product line. The same cryptographic operation has wildly different consequences depending on what the resulting signature authorises. Mapping this out — for each key, what does a signature from it actually grant? — is one of the most valuable exercises a security team can do, and it is usually done once, badly, and never revisited.

Recovery is the other half. A compromised HSM cannot be 'cleaned' in the way a server can; the trust anchor itself is what failed. Recovery means re-issuing every key the device held, re-certifying every certificate it signed, and re-establishing trust with every party that relied on it. That process takes weeks to months and depends on records you may not have: which keys lived there, which certificates were issued, which downstream systems pinned the old public key. The HSM's audit log is the only reliable inventory, which is why log retention and off-device log shipping matter far more than they appear to.

Practically, this argues for three habits. First, keep a written inventory of every key and what its signatures authorise, maintained outside the HSM. Second, design so that a compromised HSM can be replaced without re-architecting — meaning clients should discover trust anchors rather than hard-code them, and certificate pinning should be scoped and time-limited. Third, rehearse the replacement. An HSM failure drill that nobody has run is not a recovery plan; it is a hope.

## 中文

安全架構通常問「點樣阻止攻擊者入嚟？」，但對 HSM 部署嚟講，更有用嘅問題係「如果呢一部機被攻陷，其餘所有嘢會點？」HSM 唔止係保護者，佢係一個單一信任點，而單一信任點喺安全意義上就係單一故障點。如果攻擊者喺防篡改邊界內成功執行程式碼 —— 透過韌體漏洞、供應鏈植入，或者洩漏金鑰材料嘅側通道 —— 佢唔止偷到一把金鑰。佢繼承咗部機揸住嘅每一把金鑰、部機執行嘅每一條政策，以及用嗰啲金鑰簽署任何嘢嘅許可權。爆炸半徑唔係由 HSM 定義，而係由「HSM 被信任去做啲乜」定義。

呢個就係成熟設計會刻意分割許可權嘅原因。一把做程式碼簽署嘅 HSM 唔應該同時揸 TLS 金鑰。一部支付 HSM 唔應該同一個 PKI 根共用一部機。理由唔係偏執，而係算術：被攻陷嘅機率大約係各個攻擊面之和，而損害就係各個許可權之並集。將一部大 HSM 拆成幾部細嘅、金鑰集互不相交，就將一個災難性單一事件轉化為一個受控事件。有啲機構更進一步，唔同信任域用唔同廠商，令某一間廠商嘅韌體漏洞唔會連鎖擴散。

第二個維度係信任嘅方向。如果 HSM 係憑證授權機構（CA）嘅信任根，攻陷佢就等於可以為任何網域簽發憑證 —— 呢個失敗係全球性而且實際上永久，因為吊銷（revocation）取消唔到已經被信任嘅簽署。如果 HSM 只係為一條產品線簽署韌體，爆炸半徑就係嗰條產品線。同一個密碼學操作，因為結果簽名所授權嘅嘢唔同，後果可以差天共地。將呢張圖畫出嚟 —— 對每把金鑰問：由佢簽出嘅簽名實際上授予咗啲乜？—— 係安全團隊可以做嘅最有價值練習之一，而佢通常只做過一次、做得求其，之後永遠唔再檢視。

復原係另一半。被攻陷嘅 HSM 唔可以好似伺服器咁「清洗」；失敗嘅正正就係信任錨本身。復原意味住要重新簽發部機揸過嘅每一把金鑰、重新認證佢簽過嘅每一張憑證，並同每一個依賴過佢嘅單位重新建立信任。呢個過程要幾星期到幾個月，而且依賴一啲你可能冇嘅記錄：邊啲金鑰住喺度、簽發過邊啲憑證、邊啲下游系統 pin 咗舊公鑰。HSM 嘅審計日誌係唯一可靠嘅清單，所以日誌保留同異機運送日誌比表面睇落重要得多。

實務上，呢個推匯出三個習慣。第一，喺 HSM 以外維護一份書面清單，列出每把金鑰同佢嘅簽名授權啲乜。第二，設計到一部 HSM 被攻陷都可以換走而唔需要重新架構 —— 即係客戶端應該「發現」信任錨，而唔係硬編碼，憑證 pinning 應該有範圍同有時限。第三，演練替換。一個冇人跑過嘅 HSM 故障演習唔係復原計劃，只係一個希望。

## Key Takeaway

An HSM is a single point of trust and therefore a single point of failure, so partition authority across devices and rehearse replacement before you need it.

## Related Concepts
- Blast radius
- Trust anchor rotation

## Diagram
```mermaid
flowchart TD
    A[Attacker Gains Code Execution In HSM] --> B[Inherits All Keys]
    A --> C[Inherits All Policies]
    A --> D[Inherits Signing Authority]
    B --> E[Blast Radius Equals Trusted Duties]
    C --> E
    D --> E
    E --> F[Partition Authority Across Devices]
    F --> G[Disjoint Key Sets]
    F --> H[Multiple Vendors]
    G --> I[Contained Failure]
    H --> I
```
