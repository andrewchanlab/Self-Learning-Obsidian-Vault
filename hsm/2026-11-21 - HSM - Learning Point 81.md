---
title: "2026-11-21 - HSM - Learning Point 81"
tags:
  - learning
  - hsm
created: 2026-11-21
---

# When the Vault Speaks the Wrong Language: Mechanism Mismatch and Silent Incompatibility

## English

Two HSMs from different vendors can both be 'PKCS#11 compliant' and still fail to interoperate, because PKCS#11 standardises the function names and the calling convention, not the set of cryptographic mechanisms each device implements. A mechanism is the specific algorithm-and-parameter combination a key is allowed to perform: for example CKM_RSA_PKCS (RSA with PKCS#1 v1.5 padding), CKM_RSA_PKCS_PSS (RSA-PSS), CKM_SHA256_HMAC, or CKM_AES_GCM. Each HSM advertises a list of supported mechanisms (you can query it with C_GetMechanismList), and that list is a fingerprint of the device's firmware, its cryptographic module, and sometimes its licensing. A device that supports CKM_RSA_PKCS_PSS with SHA-256 may not support the SHA-384 variant, or may support it only for keys above a certain size.

The practical consequence is that 'it worked in the lab' is a weak guarantee. A signing service developed against one model may call CKM_ECDSA_SHA256 and run perfectly, then fail on a replacement appliance whose firmware only exposes CKM_ECDSA with a separate digest step. The failure is not a crash — it is usually CKR_MECHANISM_INVALID or CKR_MECHANISM_PARAM_INVALID returned from C_SignInit, which surfaces to the application as a generic 'crypto error'. Worse, some mechanisms behave subtly differently across devices in ways the spec permits: how a key is padded, whether a nonce must be supplied or is generated internally, whether a GCM tag is returned separately or appended, how many bytes of randomness a particular mode consumes.

This is why serious teams treat the mechanism list as part of the interface contract, not an implementation detail. Before committing to a device, they enumerate the exact mechanisms their application needs — including hash variants, key sizes, and padding modes — and test each one against a candidate HSM. They also record the mechanism list in configuration and check it at startup, so that a firmware update that removes or renames a mechanism fails fast and visibly rather than at 3 a.m. during a signing burst. Some organisations go further and keep a small conformance test suite: a set of known-answer tests (fixed input, fixed key, expected output) that run against every HSM in the fleet, so a mismatch is caught before it reaches production.

A related trap is key-attribute mismatch. Even when a mechanism exists, a key may not be permitted to use it. A key generated with CKA_ALLOWED_MECHANISMS restricted to CKM_SHA256_HMAC will refuse to be used for CKM_AES_GCM even if the device supports both. When migrating keys between HSMs, the wrapping format and the attribute set must both survive the trip, or the key arrives 'present but unusable'. This is one reason key migration is a ceremony rather than a copy operation: the destination must be shown, in advance, to accept the key with the attributes the source intended.

The deeper lesson is that 'standard API' does not mean 'standard behaviour'. PKCS#11 gives you a common vocabulary; it does not give you a common dialect. Treating the mechanism list and attribute set as first-class parts of your architecture — documented, tested, and monitored — turns a class of mysterious production failures into a boring, predictable compatibility check.

## 中文

兩部不同廠商的 HSM 都可以「符合 PKCS#11」，卻仍然無法互通，因為 PKCS#11 標準化的是函式名稱與呼叫慣例，而不是每部裝置實作了哪些密碼機制。機制（mechanism）是某條金鑰被允許執行的特定「演演算法加引數」組合：例如 CKM_RSA_PKCS（RSA 配 PKCS#1 v1.5 填充）、CKM_RSA_PKCS_PSS（RSA-PSS）、CKM_SHA256_HMAC，或 CKM_AES_GCM。每部 HSM 都會公佈一份支援機制清單（可用 C_GetMechanismList 查詢），那份清單就是裝置韌體、密碼模組，有時還有授權的指紋。一部支援 SHA-256 版 CKM_RSA_PKCS_PSS 的裝置，可能不支援 SHA-384 版本，或只對某個大小以上的金鑰支援。

實際後果是，「實驗室裡跑得通」是很弱的保證。針對某型號開發的簽章服務可能呼叫 CKM_ECDSA_SHA256 運作完美，換到另一部只提供 CKM_ECDSA 加獨立摘要步驟的替換裝置就失敗。失敗不是當機——通常是 C_SignInit 回傳 CKR_MECHANISM_INVALID 或 CKR_MECHANISM_PARAM_INVALID，在應用層變成一句籠統的「密碼錯誤」。更糟的是，有些機制在不同裝置上的行為有規格允許的微妙差異：金鑰如何填充、nonce 必須由外部提供還是內部產生、GCM 標籤是分開回傳還是附加在後、某個模式消耗多少位元組的隨機數。

這就是為甚麼認真的團隊會把機制清單當成介面契約的一部分，而不是實作細節。在選定裝置之前，他們會列出應用程式真正需要的機制——包括雜湊變體、金鑰大小與填充模式——並逐一對候選 HSM 測試。他們也會把機制清單寫進設定並在啟動時核對，這樣一則移除或改名某機制的韌體更新就會快速而明顯地失敗，而不是在凌晨三點的簽章高峰中才爆出來。有些組織更進一步，維持一套小型符合性測試：一組已知答案測試（固定輸入、固定金鑰、預期輸出），對機群中每部 HSM 執行，讓不相容在進入生產前就被抓到。

另一個相關陷阱是金鑰屬性不相容。即使機制存在，某條金鑰也可能不被允許使用它。一條以 CKA_ALLOWED_MECHANISMS 限制為只准 CKM_SHA256_HMAC 產生的金鑰，即使裝置兩種都支援，也會拒絕用於 CKM_AES_GCM。在 HSM 之間遷移金鑰時，包裝格式與屬性集合都必須完整抵達，否則金鑰會「存在但不可用」。這是金鑰遷移是一場儀式而非複製操作的原因之一：目的地必須事先證明它會以來源所預期的屬性接受該金鑰。

更深的教訓是：「標準 API」不等於「標準行為」。PKCS#11 給你共同詞彙，卻沒有給你共同方言。把機制清單與屬性集合當成架構的一等公民——記錄、測試、監控——就能把一整類神秘的生產故障，變成無聊而可預測的相容性檢查。

## Key Takeaway

PKCS#11 standardises the function calls, not the algorithms behind them, so the mechanism list and key attributes must be tested and monitored as part of your interface contract.

## Related Concepts
- PKCS#11 mechanisms
- Key migration ceremonies

## Diagram
```mermaid
flowchart TD
    A[App calls C SignInit] --> B[HSM A supports mechanism]
    B --> C[Signing works in lab]
    C --> D[Replacement HSM deployed]
    D --> E[Mechanism list differs]
    E --> F[C SignInit returns CKR MECHANISM INVALID]
    F --> G[App shows generic crypto error]
    G --> H[Team enumerates required mechanisms]
```
