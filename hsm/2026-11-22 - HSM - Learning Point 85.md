---
title: "2026-11-22 - HSM - Learning Point 85"
tags:
  - learning
  - hsm
created: 2026-11-22
---

# Choosing Between an HSM and a TPM: Two Vaults With Different Jobs

## English

A Trusted Platform Module (TPM) and a Hardware Security Module (HSM) are both tamper-resistant chips that hold keys, and beginners often ask which one is 'better.' The honest answer is that they solve different problems, and the difference is not about strength — it is about scope, ownership, and what the device is allowed to assume about its host. A TPM is bound to a single machine. It is soldered to a motherboard, it measures the boot process, and its whole purpose is to answer the question 'is this exact machine in this exact state?' An HSM is typically a shared appliance or a card in a server, serving many applications, and its purpose is to answer 'is this key allowed to do this operation for this caller?'

The TPM's superpower is binding. It has Platform Configuration Registers (PCRs) that hold hashes of the boot chain — firmware, bootloader, kernel, and so on. A key can be sealed to a specific PCR value, meaning it will only unseal if the machine boots in exactly that state. This is how full-disk encryption like BitLocker or LUKS with TPM support avoids asking for a passphrase at every boot: the disk key is sealed to the PCRs, and if an attacker modifies the bootloader, the PCRs change, the key refuses to unseal, and the disk stays locked. The TPM is also cheap, ubiquitous on business laptops, and requires no network. Its limitations are equally clear: it is slow (a few signatures per second at best), it has limited storage for keys, and it cannot serve multiple tenants or enforce rich per-caller policy.

The HSM's superpower is policy and throughput. It can hold thousands of keys, serve hundreds of concurrent sessions, enforce role-based access with quorum authentication, log every operation to an auditable trail, and perform thousands of signatures per second. It is not bound to a single machine's boot state — it does not care what the host is running, only who is asking and with what credentials. That makes it suitable for a certificate authority, a payment switch, or a code-signing service, where the key must outlive any individual server and be usable from a fleet. The trade-off is cost, operational complexity, and the fact that the HSM trusts its callers more than a TPM trusts its host: if an attacker can authenticate to the HSM, the HSM will do what it is told.

A useful analogy: a TPM is like a safe bolted to the floor of one house, whose lock only opens if the house is exactly as it was when the safe was installed. An HSM is like a bank vault in a branch office, where many customers come and go, each with their own credentials, and the vault's job is to check credentials and record every visit. The TPM protects against tampering with one machine's boot; the HSM protects against misuse of keys by many callers. Neither replaces the other.

In practice you often see both. A laptop might use a TPM to protect its disk encryption key and an HSM-backed smart card or USB token (which is a small HSM in a different form factor) to hold the user's signing key. A server fleet might use TPMs to attest boot integrity and an HSM to hold the TLS keys and the code-signing key. The educational point is to stop thinking of them as competing products and start thinking of them as answering different questions: the TPM answers 'is this machine trustworthy right now?', the HSM answers 'is this caller authorised to use this key?' Both questions matter, and mature systems answer both.

## 中文

Trusted Platform Module（TPM）同 Hardware Security Module（HSM）都係防篡改、揸住鑰匙嘅晶片，初學者成日問邊個「好啲」。老實答：佢哋解決唔同問題，而箇中差別唔係關於強度——係關於範圍、擁有權、同埋件設備可以對佢 host 假設啲乜。TPM 綁定單一機器。佢焊喺底板上面，量度開機過程，佢嘅全部目的就係答一條問題：「呢部機係咪喺呢個確切狀態？」HSM 通常係共享設備或者伺服器入面嘅卡，服務好多應用，佢嘅目的係答：「呢條鑰匙可唔可以為呢個 caller 做呢個操作？」

TPM 嘅超能力係 binding。佢有 Platform Configuration Register（PCR），入面存住開機鏈嘅 hash——firmware、bootloader、kernel 等等。一條鑰匙可以 sealed 到某個特定 PCR 值，即係話只有當部機以嗰個確切狀態開機，條鑰匙先會 unseal。呢個就係 BitLocker 或者支援 TPM 嘅 LUKS 點解唔使每次開機都問 passphrase：磁碟鑰匙 sealed 到 PCR，如果攻擊者改咗 bootloader，PCR 就變，條鑰匙拒絕 unseal，磁碟繼續鎖住。TPM 仲便宜、喺商用 laptop 上面好普遍、而且唔需要網絡。佢嘅限制一樣清楚：慢（頂多每秒幾次簽名）、儲存鑰匙嘅空間有限、而且佢服務唔到多個租戶或者執行豐富嘅 per-caller 政策。

HSM 嘅超能力係政策同 throughput。佢可以揸幾千條鑰匙、服務幾百個並行 session、用 quorum 認證執行基於角色嘅存取、將每個操作記錄到可審計嘅 trail、每秒做幾千次簽名。佢唔綁定單一機器嘅開機狀態——佢唔理 host 跑緊乜，只理邊個問、用乜嘢憑證問。呢個令佢適合做 certificate authority、payment switch、或者 code-signing service，喺呢啲場景鑰匙要活得比任何單一伺服器長，而且要喺成個 fleet 度用得到。代價係成本、營運複雜度、同埋一個事實：HSM 對佢嘅 caller 嘅信任，比 TPM 對佢 host 嘅信任更多——如果攻擊者可以認證到 HSM，HSM 就會照做。

一個好用嘅比喻：TPM 好似焊死喺一間屋地板上面嘅夾萬，佢嘅鎖只有當間屋同安裝夾萬嗰陣一模一樣先會開。HSM 好似分行入面嘅銀行金庫，好多客戶嚟嚟去去，各有各嘅憑證，金庫嘅工作係核對憑證同記錄每一次到訪。TPM 防嘅係單一機器開機被篡改；HSM 防嘅係眾多 caller 濫用鑰匙。兩者都取代唔到對方。

實際上你成日見到兩者並存。一部 laptop 可能用 TPM 保護佢嘅磁碟加密鑰匙，同時用 HSM-backed 嘅 smart card 或者 USB token（呢個係另一種形態嘅小型 HSM）揸住用戶嘅簽名鑰匙。一個伺服器 fleet 可能用 TPM 證明開機完整性，同時用 HSM 揸住 TLS 鑰匙同 code-signing 鑰匙。教學重點係：唔好再當佢哋係互相競爭嘅產品，而係當佢哋答緊唔同問題：TPM 答「呢部機而家信唔信得過？」，HSM 答「呢個 caller 有冇權用呢條鑰匙？」兩條問題都重要，成熟嘅系統兩條都答。

## Key Takeaway

A TPM answers 'is this machine trustworthy right now?' while an HSM answers 'is this caller authorised to use this key?', and mature systems use both because they answer different questions.

## Related Concepts
- Trusted Platform Module
- Remote attestation

## Diagram
```mermaid
flowchart TD
    A[Decide key storage need] --> B[Single machine state]
    A --> C[Many callers and keys]
    B --> D[TPM sealed to PCRs]
    D --> E[Boot state unchanged]
    E --> F[Key unseals disk opens]
    D --> G[Boot state altered]
    G --> H[Key stays sealed disk locked]
    C --> I[HSM enforces policy]
    I --> J[Signs thousands per second]
```
