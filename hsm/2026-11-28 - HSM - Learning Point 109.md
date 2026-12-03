---
title: "2026-11-28 - HSM - Learning Point 109"
tags:
  - learning
  - hsm
created: 2026-11-28
---

# Mechanism Capability Discovery: Asking the Vault What It Can Actually Do

## English

An HSM does not implement every cryptographic algorithm in every mode. What it supports is described by a set of mechanism identifiers, and PKCS#11 exposes this through functions such as C_GetMechanismList and C_GetMechanismInfo, which report the mechanisms a token supports along with flags and parameter ranges. This sounds like a minor detail, but it is the difference between a system that works on one vendor's device and one that fails at 3 a.m. on another. The set of supported mechanisms varies by vendor, by model, by firmware version, and sometimes by licence or configuration.

The classic failure is to assume a mechanism exists because the algorithm exists. RSA is universal; RSA with a particular padding scheme, a particular key size, or a particular hash combination may not be. A device may support CKM_RSA_PKCS but not a newer scheme, or may support a mechanism only for keys above a certain size, or may report a mechanism as present but with a parameter set that excludes the values you need. C_GetMechanismInfo exists precisely so you can ask before you try.

Good practice is to build a capability probe into your startup path. At boot, or at deploy time, the service queries the mechanism list and the info for each mechanism it intends to use, and refuses to start if anything is missing. This converts a runtime surprise into a deployment failure, which is far cheaper and far safer. The probe should also record the firmware version and the mechanism report into your configuration or audit log, so that when behaviour changes after an upgrade you have a baseline to compare against.

There is a second layer to this: mechanisms interact with key attributes. A key generated with one set of attributes may be usable with only a subset of mechanisms, and a key imported from elsewhere may carry attributes that silently restrict what it can do. The mechanism list tells you what the device can do in general; the key's attributes tell you what this particular key may do. Both have to line up, and neither is visible unless you ask.

Finally, treat the mechanism report as part of your contract with the device. If your application depends on a specific mechanism, that dependency belongs in your documentation, your tests, and your upgrade checklist. When you move to new firmware or a new model, the first question is not whether the HSM is faster, but whether the mechanism report still contains everything you rely on. The vault is a capable device, but it is not a general-purpose one, and the only way to know its capabilities is to interrogate it.

## 中文

HSM 並非在每一種模式下都實作所有密碼學演演算法。它支援什麼，是由一組機制識別碼（mechanism identifiers）描述的，而 PKCS#11 透過 C_GetMechanismList 與 C_GetMechanismInfo 這類函式把這一點暴露出來：它們報告某個 token 支援哪些機制，以及相關的旗標與引數範圍。這聽起來是小事，但它決定了你的系統是「在某一廠商裝置上能跑」，還是「換一臺裝置就在凌晨三點掛掉」。支援的機制集合會因廠商、型號、韌體版本而異，有時還因授權或設定而異。

典型的失敗是：因為演演算法存在，就假設機制存在。RSA 是通用的；但「RSA 加某種填充方案」、「RSA 加某種金鑰長度」、「RSA 加某種雜湊組合」未必通用。某裝置可能支援 CKM_RSA_PKCS 卻不支援較新的方案，或只對超過某個長度的金鑰支援某機制，或把某機制回報為存在、但其引數集排除了你需要的值。C_GetMechanismInfo 存在的目的，正是讓你在嘗試之前先問清楚。

良好做法是在啟動路徑中內建能力探測。在開機或部署時，服務查詢機制清單，以及它打算使用的每個機制的詳細資訊；若有任何缺失就拒絕啟動。這把執行期的意外轉換成部署期的失敗，成本低得多、也安全得多。探測還應把韌體版本與機制報告記錄到設定或稽核日誌中，這樣升級後行為改變時，你有基準可比對。

這裡還有第二層：機制與金鑰屬性會互動。以某組屬性產生的金鑰，可能只適用於機制的一個子集；從外部匯入的金鑰，可能帶有默默限制其用途的屬性。機制清單告訴你裝置一般能做什麼；金鑰屬性告訴你這把金鑰可以做什麼。兩者必須對得上，而除非你主動查詢，否則兩者都不可見。

最後，把機制報告視為你與裝置之間合約的一部分。若你的應用依賴某個特定機制，這個依賴就應寫進檔案、測試與升級檢查清單。當你換到新韌體或新型號時，第一個問題不是 HSM 是否更快，而是機制報告是否仍包含你依賴的一切。金庫是一個有能力的裝置，但不是通用裝置，而唯一知道它能力的方法，就是去問它。

## Key Takeaway

Query C_GetMechanismList and C_GetMechanismInfo at startup and treat the mechanism report as a deployment precondition, because algorithm support varies by vendor, model, firmware, and key attributes.

## Related Concepts
- Mechanism Selection: Why the Same Key Can Behave Differently
- When the Vault Speaks the Wrong Language: Mechanism Mismatch and Silent Incompatibility

## Diagram
```mermaid
flowchart TD
    A[Service Startup] --> B[Query Mechanism List]
    B --> C[Query Mechanism Info]
    C --> D{All Mechanisms Present}
    D -->|No| E[Refuse To Start]
    D -->|Yes| F[Record Firmware And Report]
    F --> G[Start Service]
    G --> H[Runtime Uses Verified Mechanisms]
```
