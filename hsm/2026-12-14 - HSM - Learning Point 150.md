---
title: "2026-12-14 - HSM - Learning Point 150"
tags:
  - learning
  - hsm
created: 2026-12-14
---

# The Vault as a Custodian of Other People's Keys: Operating an HSM for Tenants You Do Not Control

## English

Most material about HSMs assumes you own the device and the keys inside it. A different discipline emerges when the HSM is operated as a service for others: a bank running a payment HSM for merchants, a cloud provider offering HSM-as-a-service, or an internal platform team running a central vault for dozens of application teams. In this model the operator is a custodian, not an owner. The operator can see that a key exists, when it was used, and by whom, but must not be able to use it, export it, or read its material. The security property shifts from 'protect my key' to 'prove to a third party that I cannot touch their key even if I wanted to'.

This changes what matters technically. Partitioning becomes the central mechanism: each tenant gets a logically separate domain with its own administrators, its own key store, and ideally its own cryptographic resources, so that one tenant's load cannot starve another and one tenant's administrator cannot see another's objects. The hard question is whether that isolation is enforced by policy (firmware decides who may call what) or by physics (separate hardware). Most multi-tenant HSMs rely on the former, and the honest answer is that policy isolation is only as strong as the firmware's correctness and the operator's honesty in applying updates and configuration.

Audit takes on a different character. When you run your own vault, logs are for your own forensics. When you are a custodian, logs are evidence you owe to your tenants. A tenant needs to be able to answer: was my key used at 03:14 last Tuesday, and by which authenticated identity? If the operator controls the logs entirely, the tenant must trust the operator's word. Some designs address this by giving tenants a read-only view of their own partition's audit stream, or by exporting signed log records the tenant can archive independently. The principle is that custody without independent verification is just a promise.

Key ceremonies become multi-party affairs across organisational boundaries. A tenant's key might be generated inside a partition the operator administers, with tenant representatives present to witness and to hold shares of the activation material. The operator must be able to demonstrate that no single employee could have generated a copy, exported it, or used it without the tenant's participation. This is where procedural design and technical design meet: the HSM enforces what it can, and the ceremony paperwork covers the rest, and the two must agree.

Finally, there is the exit problem. A tenant who leaves must be able to take their keys, or must accept that the keys die with the relationship. If keys are non-exportable by policy, the tenant's only migration path is to re-key everything, which may be infeasible for long-lived signing keys. A custodian therefore has to design the exit before signing the first tenant, including what happens to wrapped backups, who holds the wrapping keys, and how destruction is witnessed. Running an HSM for others is less about cryptography than about contracts made enforceable by hardware.

## 中文

大部分關於 HSM 的資料，都假設你同時擁有裝置與裝置內的金鑰。當 HSM 是為他人而營運的服務時，就會出現另一套學問：銀行替商戶執行支付 HSM、雲端供應商提供 HSM 即服務、又或者內部平臺團隊替數十個應用團隊執行中央保險庫。在這個模式下，營運者是保管人，而非擁有人。營運者可以看到某條金鑰存在、何時被使用、由誰使用，但絕不能使用它、匯出它或讀取其材料。安全屬性由「保護我的金鑰」轉變為「向第三方證明：即使我想，我也碰不到他們的金鑰」。

這改變了技術上什麼才要緊。分割（partitioning）成為核心機制：每個租戶得到一個邏輯上獨立的網域，有自己的管理員、自己的金鑰儲存，理想上還有自己的加密資源，這樣一個租戶的負載不會餓死另一個，一個租戶的管理員也看不到另一個的物件。難題在於這種隔離是由政策執行（韌體決定誰可以呼叫什麼），還是由物理執行（獨立硬體）。大多數多租戶 HSM 依賴前者，而誠實的答案是：政策隔離的強度，只等於韌體的正確性，加上營運者在套用更新與設定時的誠實程度。

稽核的性質也變了。當你執行自己的保險庫，日誌是給自己取證用的。當你是保管人，日誌是你欠租戶的證據。租戶需要能回答：我的金鑰上週二凌晨三時十四分有沒有被使用？由哪個已驗證的身分使用？如果營運者完全控制日誌，租戶就只能相信營運者的說法。有些設計讓租戶唯讀地檢視自己分割區的稽核串流，或匯出已簽章的日誌記錄，讓租戶獨立存檔。原則是：沒有獨立驗證的保管，只是一句承諾。

金鑰儀式變成跨越組織邊界的多方事務。租戶的金鑰可能在營運者管理的分割區內產生，並有租戶代表在場見證、持有啟動材料的份額。營運者必須能證明：沒有任何單一員工可以在租戶不參與的情況下產生副本、匯出或使用該金鑰。這就是程式設計與技術設計交會之處：HSM 執行它能執行的，儀式檔案覆蓋其餘的，而兩者必須一致。

最後是退出問題。租戶要離開時，必須能帶走金鑰，或者接受金鑰隨關係結束而死。若政策規定金鑰不可匯出，租戶唯一的遷移路徑就是全面重新產生金鑰，對於長壽命的簽章金鑰而言可能不可行。所以保管人必須在簽下第一個租戶之前就設計好退出方案，包括包裝備份（wrapped backups）何去何從、誰持有包裝金鑰、以及銷毀如何被見證。替他人執行 HSM，與其說是密碼學，不如說是由硬體強制執行的合約。

## Key Takeaway

Operating an HSM as a custodian for others turns the problem from protecting your own keys into proving, to someone else, that you cannot touch theirs.

## Related Concepts
- Partition isolation
- Tenant-visible audit evidence

## Diagram
```mermaid
flowchart TD
    A[Tenant Keys] --> B[Multi Tenant HSM]
    B --> C[Tenant Partition]
    B --> D[Tenant Partition]
    C --> E[Policy Isolation]
    D --> E
    E --> F[Firmware Enforced]
    F --> G[Audit Stream]
    G --> H[Tenant Read Only View]
```
