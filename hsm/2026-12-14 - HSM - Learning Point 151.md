---
title: "2026-12-14 - HSM - Learning Point 151"
tags:
  - learning
  - hsm
created: 2026-12-14
---

# The Vault's Paper Trail: What a Certification Report Tells You and What It Leaves Out

## English

When you buy an HSM, you receive a certificate of conformance, usually citing FIPS 140-3 or Common Criteria, and it is tempting to treat that document as a guarantee. It is better understood as a precise, narrow statement about a specific configuration tested against a specific checklist. Reading it carefully is a skill, because the gap between 'this module is validated' and 'your deployment is secure' is where most misunderstandings live. The certificate names a hardware version, a firmware version, and a set of approved algorithms; change any of those and you may be outside the validated boundary, even if the vendor ships the change as a routine update.

FIPS 140-3 in particular defines security levels and, crucially, an operational environment distinction. A module validated at a given level may only meet that level when certain services are enabled and others are disabled. Some modules are validated with specific algorithm implementations turned off, or with particular key sizes excluded. The certificate states an overall security level (1 to 4), and it also lists a set of "Security Level Exceptions" naming any area that differs from that overall level — for example "Physical security: Level 3", "Non-invasive security: N/A" or "Operational environment: N/A". The FIPS 140-2-style grid of separate implementation, software, non-invasive and physical levels no longer appears as such a grid on a 140-3 certificate; the full per-requirement table lives in the module's security policy, which is also where the operational environment type (General, Limited or Extended) is described. The physical security area is what determines the tamper evidence or tamper response the device provides. Two devices from the same vendor family can carry different certificates with different levels, and the marketing material rarely makes the distinction obvious.

The report leaves out a great deal that matters operationally. It does not tell you whether the management interface is pleasant, whether the audit log is complete, whether the clustering behaviour is sane under partition, or whether the vendor responds to vulnerability reports promptly. It does not evaluate your key ceremony, your access policies, or your backup scheme. A validated module deployed with a shared administrator PIN and keys exported in the clear is still a validated module, and still insecure. Validation is a statement about a component, not about a system.

There is also a temporal dimension. Certificates are issued for a version and remain valid for that version even after the vendor releases newer firmware. If you patch for a security fix, you may be running firmware that is not covered by the certificate you relied on, and the vendor may or may not have a new certificate in progress. Some regulated environments require you to track this precisely, and to document any period where the deployed version differs from the validated version. The practical consequence is that firmware update policy and compliance policy are the same policy, and treating them separately creates audit findings.

For an engineer, the useful habit is to read the certificate as a set of claims with boundaries, and to ask three questions: which exact versions and configurations are covered, which security levels apply to which aspects, and what is explicitly excluded from the evaluation. Then compare that to what you actually plan to deploy. The certificate is a starting point for a conversation with the vendor, not the end of one.

## 中文

當你購買 HSM，你會收到一份符合性證書，通常引用 FIPS 140-3 或 Common Criteria，而人很容易把這份文件當成保證。更準確的理解是：它是針對某一特定配置、對照某一特定清單測試後，所作的一項精確而狹窄的陳述。仔細閱讀它是一門技能，因為「這個模組已通過驗證」與「你的部署是安全的」之間的落差，正是大多數誤解的所在。證書會列明硬件版本、固件版本，以及一組獲認可的演算法；只要改動其中任何一項，你就可能已身處驗證範圍之外，即使供應商把該改動當作例行更新發布。

FIPS 140-3 尤其定義了安全等級，而關鍵是它對運行環境的區分。一個在某一等級通過驗證的模組，可能只有在某些服務開啟、另一些服務關閉時，才符合該等級。有些模組在驗證時，特定的演算法實作是關閉的，或特定金鑰長度被排除在外。證書會列明整體安全等級（1 至 4），亦會以「Security Level Exceptions」列出偏離整體等級嘅範疇，例如「Physical security: Level 3」、「Non-invasive security: N/A」或「Operational environment: N/A」。FIPS 140-2 時代嗰種把實作、軟件、非侵入式與實體等級並列嘅表格，已唔會再以表格形式出現喺 140-3 證書上；完整嘅逐項要求細節收錄於模組嘅安全政策（security policy），操作環境類型（General、Limited 或 Extended）亦喺嗰度說明。實體安全範疇決定了裝置提供的是防篡改痕跡（tamper evidence）還是防篡改反應（tamper response）。同一供應商家族的兩款裝置，可以持有不同等級的不同證書，而市場推廣材料鮮少把差別說清楚。

報告遺漏了大量在運維上要緊的東西。它不會告訴你管理介面是否好用、稽核日誌是否完整、分割（partition）情況下的叢集行為是否合理，也不會告訴你供應商是否迅速回應漏洞報告。它不評估你的金鑰儀式、你的存取政策或你的備份方案。一個通過驗證的模組，若以共用的管理員 PIN 部署、金鑰以明文匯出，它仍然是通過驗證的模組，也仍然不安全。驗證是關於一個元件的陳述，不是關於一個系統的陳述。

還有一個時間維度。證書是針對某一版本發出，並在該版本上持續有效，即使供應商已發布更新的固件。若你為了安全修正而打補丁，你可能正在運行一份不受你當初依賴的證書所涵蓋的固件，而供應商可能正在申請新證書，也可能沒有。某些受監管的環境要求你精確追蹤此事，並記錄部署版本與驗證版本不一致的每一段期間。實際後果是：固件更新政策與合規政策其實是同一套政策，把它們分開處理只會產生稽核缺失。

對工程師而言，有用的習慣是把證書讀成一組帶有邊界的聲明，並問三個問題：究竟哪些版本與配置被涵蓋？哪些安全等級適用於哪些方面？評估中明確排除了什麼？然後把它與你實際計劃部署的東西比對。證書是與供應商對話的起點，而不是終點。

## Key Takeaway

A certification report is a narrow claim about a specific version and configuration, so the real work is mapping its boundaries onto what you actually deploy.

## Related Concepts
- FIPS 140-3 security levels
- Validated vs deployed configuration drift

## Diagram
```mermaid
flowchart TD
    A[HSM Purchase] --> B[Certificate of Conformance]
    B --> C[Validated Configuration]
    C --> D[Hardware Version]
    C --> E[Firmware Version]
    C --> F[Approved Algorithms]
    D --> G[Deployment Boundary]
    E --> G
    F --> G
    G --> H[Operational Security]
```
