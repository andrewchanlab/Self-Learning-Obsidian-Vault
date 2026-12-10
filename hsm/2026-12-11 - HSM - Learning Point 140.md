---
title: "2026-12-11 - HSM - Learning Point 140"
tags:
  - learning
  - hsm
created: 2026-12-11
---

# The HSM as a Multi-Tenant Landlord: Why Per-Partition Isolation Is a Physical Property

## English

A single HSM appliance often hosts several logically separate partitions — one for the payments team, one for the PKI team, one for the code-signing team. Each partition has its own administrator accounts, its own PINs, its own key store, and its own policy. From the outside this looks like several small HSMs sharing a chassis, and most documentation describes it that way. The important thing to understand is that the isolation is not enforced by a hypervisor or a container runtime the way it would be on a general-purpose server. It is enforced by the same firmware that implements the cryptographic boundary, and that firmware runs on a single CPU with a single memory space, usually with no virtual memory protection between partitions. Partition boundaries are therefore a software invariant maintained by the firmware, not a hardware invariant enforced by an MMU. This matters because it changes the threat model: a bug in the partition-management code is a cross-partition escape, and there is no ring boundary to stop it.

A concrete consequence is that resource exhaustion is shared. If one partition burns through the appliance's session table, the other partitions feel it, because the session table is a global pool. If one partition triggers a firmware fault that forces a reboot, every partition reboots. If one partition's administrator PIN is locked out after too many bad attempts, the appliance may enter a global lockout state depending on the vendor's policy. This is why operators are told to treat partitions as isolation for keys, not isolation for availability. The keys in partition A cannot be read by partition B's administrator, but partition B can absolutely ruin partition A's day by filling the queue.

The isolation guarantee rests on a small number of specific mechanisms. Keys stored in one partition are encrypted under a partition-unique key derived from the appliance's master secret, so even if an attacker could read the raw flash they would see ciphertext that only decrypts inside the owning partition. Object handles are typically namespaced per partition, so a handle value that is valid in partition A is meaningless in partition B. Authentication state — whether a session is logged in, which role it holds — is tracked per session, and sessions are bound to a partition, so a session cannot be re-parented. Each of these mechanisms has to be checked on every single API call, and the whole isolation story reduces to 'did the firmware remember to check the partition on this code path'.

The practical lesson is that multi-tenancy inside an HSM is a promise about the firmware's discipline, not a promise about hardware. When you rent a partition on a shared appliance — whether on-premises or from a cloud HSM service that sells you a slice of a physical device — you are trusting the vendor's code review, their testing, and their track record on partition-escape vulnerabilities. This is not a reason to avoid shared appliances, since dedicated appliances are expensive and often underutilised at low volumes. It is a reason to know exactly what you are sharing, to keep partitions for wildly different trust levels on separate physical devices, and to watch for firmware security advisories that mention partition or role handling.

## 中文

一部 HSM 裝置通常會承載幾個邏輯上互相隔離的分割區（partition）——一個給支付團隊、一個給 PKI 團隊、一個給程式碼簽章團隊。每個分割區都有自己的管理員帳戶、自己的 PIN、自己的金鑰儲存區、自己的政策。從外面看，這就像幾部小型 HSM 共用一個機箱，大部分檔案也這樣描述。真正要理解的是：這種隔離並不是像通用伺服器那樣由 hypervisor 或容器執行時強制執行，而是由實作密碼學邊界的那份韌體強制執行；而那份韌體跑在單一 CPU、單一記憶體空間上，通常分割區之間根本沒有虛擬記憶體保護。因此，分割區邊界是韌體維護的軟體不變數，不是 MMU 強制的硬體不變數。這一點改變了威脅模型：分割區管理程式碼中的一個錯誤就是跨分割區逃逸，而且沒有 ring 邊界可以攔住它。

一個具體後果是資源耗盡是共用的。如果某個分割區把裝置的工作階段表（session table）用光，其他分割區一樣會感受到，因為工作階段表是全域共用的池。如果某個分割區觸發韌體錯誤導致重啟，所有分割區都會重啟。如果某個分割區的管理員 PIN 因為太多次錯誤嘗試而被鎖定，視乎廠商政策，裝置可能進入全域鎖定狀態。這就是為何營運人員被教導：要把分割區當作「金鑰的隔離」，而不是「可用性的隔離」。分割區 A 的金鑰，分割區 B 的管理員讀不到，但分割區 B 絕對可以透過塞滿佇列，把分割區 A 的一天搞砸。

隔離保證依賴少數幾個具體機制。儲存在某個分割區的金鑰，是以該分割區獨有的金鑰加密，而那把金鑰衍生自裝置的主秘密；所以即使攻擊者能讀取原始快閃記憶體，看到的也只是只能在所屬分割區內解密的密文。物件控制程式碼（object handle）通常按分割區名稱空間化，所以在分割區 A 有效的控制程式碼值，在分割區 B 毫無意義。認證狀態——工作階段是否已登入、持有哪個角色——是按工作階段追蹤，而工作階段繫結到分割區，所以工作階段不能被重新掛到另一個分割區。這些機制每一個都必須在每次 API 呼叫時檢查，整個隔離故事就歸結為一句：「這次的程式碼路徑，韌體有沒有記得檢查分割區？」

實務上的教訓是：HSM 內部的多租戶是關於韌體紀律的承諾，不是關於硬體的承諾。當你在共用裝置上租一個分割區——無論是本地部署，還是雲端 HSM 服務賣給你一部實體裝置的一小片——你信任的是廠商的程式碼審查、測試，以及他們在分割區逃逸漏洞上的往績。這不是要你避開共用裝置的理由，因為專用裝置昂貴，而且在低用量時往往用不盡。這是一個理由，要你清楚知道自己正在共用什麼，把信任等級截然不同的分割區放在不同的實體裝置上，並且留意那些提到分割區或角色處理的韌體安全公告。

## Key Takeaway

Partition isolation inside an HSM is a firmware invariant, not a hardware one, so shared appliances isolate keys but not availability or failure.

## Related Concepts
- Shared Tenancy and Partitioning Inside One Appliance
- Multi-Tenancy Inside the Vault: Partitions, Domains, and Why Isolation Is Hard

## Diagram
```mermaid
flowchart TD
    A[Single HSM Appliance] --> B[One Firmware On One CPU]
    B --> C[Single Memory Space]
    C --> D[Partition Payments]
    C --> E[Partition PKI]
    C --> F[Partition Code Signing]
    D --> G[Shared Session Table And Global Lockout]
    E --> G
    F --> G
```
