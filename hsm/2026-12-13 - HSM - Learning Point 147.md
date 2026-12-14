---
title: "2026-12-13 - HSM - Learning Point 147"
tags:
  - learning
  - hsm
created: 2026-12-13
---

# The Vault's Silent Refusals: Reading Error Codes as a Diagnostic Language

## English

When a cryptographic call fails, the HSM does not explain itself in prose. It returns a numeric code — in PKCS#11, a CK_RV value such as CKR_KEY_HANDLE_INVALID, CKR_MECHANISM_INVALID, CKR_PIN_INCORRECT, or CKR_SESSION_HANDLE_INVALID. These codes are the vault's entire vocabulary for telling you something went wrong, and they are deliberately terse because the device must not leak information about its internal state to a caller who might be an attacker. That same terseness is what makes debugging painful for legitimate callers.

The first skill is to distinguish categories of refusal. Some codes mean 'you asked wrongly': a bad argument, a mechanism the token does not support, a key whose attributes forbid the operation. Others mean 'your session is not in the right state': not logged in, session read-only when you needed read-write, session already closed. Still others mean 'the device itself is unhappy': a general error, a device error, a function that failed for reasons the token will not disclose. Mapping a code to a category narrows the search enormously before you touch any code.

The second skill is to recognise that a refusal is often correct behaviour, not a bug. A key marked non-extractable will refuse to be wrapped and exported, and that is the vault doing exactly its job. A mechanism that requires a key of a certain length will refuse a shorter one. Before assuming the HSM is broken, check whether the request violated an attribute or policy that was set deliberately. Many 'HSM bugs' turn out to be the security model working as designed, and the fix belongs in the caller's expectations.

The third skill is to log the full context of every refusal: the operation, the mechanism, the key handle (not the key), the session state, and the exact code. A bare 'encryption failed' in a log is nearly useless six months later. Because the vault cannot tell you why in plain language, your own logging must reconstruct the story. Treat error codes as a diagnostic language you are expected to learn, not as noise to be swallowed.

## 中文

當一個密碼學呼叫失敗時，HSM 不會用文字解釋原因。它回傳一個數字代碼——在 PKCS#11 裡就是 CK_RV 值，例如 CKR_KEY_HANDLE_INVALID、CKR_MECHANISM_INVALID、CKR_PIN_INCORRECT 或 CKR_SESSION_HANDLE_INVALID。這些代碼就是保險庫用來告訴你「出了事」的全部詞彙，而且刻意簡短，因為裝置不能向可能是攻擊者的呼叫方洩漏內部狀態。這份簡短，正是令合法呼叫方難以除錯的原因。

第一項技能，是分辨拒絕的類別。有些代碼意思是「你問錯了」：參數不對、token 不支援該 mechanism、金鑰屬性禁止此操作。另一些意思是「你的 session 狀態不對」：尚未登入、需要讀寫卻開成唯讀、session 已關閉。還有一些意思是「裝置本身不高興」：一般錯誤、裝置錯誤、函式因 token 不願披露的原因而失敗。先把代碼歸類，就能在動任何程式碼之前大幅收窄搜尋範圍。

第二項技能，是認清拒絕往往是正確行為，而非程式錯誤。標記為不可匯出（non-extractable）的金鑰會拒絕被封裝匯出，這正是保險庫在履行職責。要求特定長度金鑰的 mechanism 會拒絕較短的金鑰。在假設 HSM 壞掉之前，先檢查這個請求是否違反了某個刻意設定的屬性或多政策。許多所謂「HSM 的 bug」，其實是安全模型按設計運作，要修正的是呼叫方的期望。

第三項技能，是為每一次拒絕記錄完整脈絡：操作、mechanism、金鑰 handle（不是金鑰本身）、session 狀態，以及確切的代碼。日誌裡只寫一句「加密失敗」，半年後幾乎毫無用處。既然保險庫無法用平白語言告訴你原因，你自己的日誌就必須重建整個故事。請把錯誤代碼當成一門你被期望學會的診斷語言，而不是可以忽略的雜訊。

## Key Takeaway

HSM error codes are deliberately terse to avoid leaking state, so debugging depends on classifying refusals and logging enough context to reconstruct what the vault refused and why.

## Related Concepts
- The HSM as a Cryptographic Referee: Why the Device, Not the Caller, Decides What a Key May Do
- Testing Against an HSM Without Breaking It

## Diagram
```mermaid
flowchart TD
    A[Cryptographic Call Fails] --> B[HSM Returns Numeric CK_RV Code]
    B --> C{Classify Refusal}
    C --> D[Bad Request Wrong Argument or Mechanism]
    C --> E[Session Wrong State Not Logged In or Read Only]
    C --> F[Device Unhappy General or Undisclosed Error]
    D --> G[Check Attributes and Policies]
    E --> G
    F --> G
    G --> H[Log Full Context and Fix Caller]
```
