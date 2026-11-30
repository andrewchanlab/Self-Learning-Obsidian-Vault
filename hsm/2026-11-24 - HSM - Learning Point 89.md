---
title: "2026-11-24 - HSM - Learning Point 89"
tags:
  - learning
  - hsm
created: 2026-11-24
---

# The HSM as a Key-Usage Constraint Engine: Why Capability Beats Custody

## English

Most people think an HSM's job is simply to keep a key secret. That is only half of it. The more interesting half is that the HSM decides what a key is allowed to do, and enforces that decision every single time the key is touched. In PKCS#11 terms, every key object carries attributes such as CKA_ENCRYPT, CKA_DECRYPT, CKA_SIGN, CKA_VERIFY, CKA_WRAP and CKA_UNWRAP. These are boolean flags. When you call a function like C_Sign, the HSM first checks that the key handle you passed actually has CKA_SIGN set to true, that the mechanism you requested is compatible with the key type, and that the session is in the right state. If any check fails, you get an error code such as CKR_KEY_FUNCTION_NOT_PERMITTED and nothing happens. The key never leaves the vault, and it never performs an operation it was not born to perform.

This turns the HSM into something more like a capability system than a safe deposit box. A capability, in operating-systems language, is a token that grants a specific right to a specific object. You do not get 'the key'; you get a handle that permits a narrow set of operations. A wrapping key, for example, can be marked CKA_WRAP=true but CKA_SIGN=false, so even if an attacker steals the handle and the session, they cannot use it to forge a signature. A signing key can be marked CKA_SENSITIVE=true and CKA_EXTRACTABLE=false, meaning the vault will never export it in plaintext, even to an administrator.

Consider a payment processor that holds a PIN-encryption key. That key should be usable only for the specific PIN-block mechanisms the payment network requires, and never for general-purpose encryption. If the key were a plain file, nothing would stop a developer from loading it into OpenSSL and using it for something else. Inside the HSM, the attribute set is the contract. The vault refuses, loudly, and the refusal is logged.

The subtle part is that attributes are set at key generation time and are often hard or impossible to change afterwards. If you generate a key with CKA_EXTRACTABLE=true because you were in a hurry, you cannot simply flip it to false later on many devices; you have to rotate the key. This is why key-generation templates deserve as much review as application code. The template is a security policy written in a few lines of code, and it is enforced by hardware for the life of the key.

So the mental model is: the HSM is not just a place where keys live, it is a place where keys have narrowly defined abilities. Custody protects confidentiality. Capability constrains blast radius. Both matter, and the second is what makes an HSM genuinely different from an encrypted file on disk.

## 中文

大部分人以為 HSM 的工作只是把密鑰保密。這只對了一半。更有趣的另一半，是 HSM 決定一條密鑰「可以做甚麼」，並且在密鑰每次被使用時都強制執行這個決定。用 PKCS#11 的說法，每個密鑰物件都帶有屬性，例如 CKA_ENCRYPT、CKA_DECRYPT、CKA_SIGN、CKA_VERIFY、CKA_WRAP 和 CKA_UNWRAP。這些都是布林旗標。當你呼叫 C_Sign 這類函數時，HSM 首先檢查你傳入的密鑰句柄是否真的設了 CKA_SIGN 為 true、你要求的機制是否與密鑰類型相容、以及工作階段是否處於正確狀態。任何一項檢查失敗，你就會收到類似 CKR_KEY_FUNCTION_NOT_PERMITTED 的錯誤碼，而甚麼都不會發生。密鑰從不離開金庫，也從不執行它「出生」時不被允許的操作。

這令 HSM 更像一套「能力（capability）」系統，而不是保險箱。用操作系統的術語來說，capability 是一個授予你對某個特定物件行使某項特定權利的令牌。你拿到的不是「那條密鑰」，而是一個只允許少數幾種操作的句柄。例如一條包裝密鑰（wrapping key）可以設成 CKA_WRAP=true 但 CKA_SIGN=false，那麼即使攻擊者偷到句柄和工作階段，也不能用它來偽造簽名。一條簽名密鑰可以設成 CKA_SENSITIVE=true 和 CKA_EXTRACTABLE=false，意思是金庫永遠不會以明文匯出它，連管理員也不行。

設想一間支付處理商持有一條 PIN 加密密鑰。這條密鑰應該只能用於支付網絡所要求的特定 PIN 區塊機制，絕不可用於一般加密。如果這條密鑰只是一份普通檔案，沒有東西能阻止開發者把它載入 OpenSSL 作其他用途。在金庫之內，屬性集就是契約。金庫會拒絕，而且拒絕得很大聲，並且會被記錄下來。

微妙之處在於：屬性在密鑰產生時設定，之後往往很難或無法更改。如果你因為趕時間而用 CKA_EXTRACTABLE=true 產生了一條密鑰，在許多裝置上你不能事後簡單地把它改成 false；你必須輪換這條密鑰。這就是為甚麼密鑰產生範本（template）值得與應用程式碼同等程度的審查。範本就是幾行程式碼寫成的安全政策，而它會由硬件在密鑰的整個生命週期內強制執行。

所以心智模型應該是：HSM 不單是密鑰居住的地方，而是密鑰擁有狹窄而明確能力的地方。保管（custody）保護機密性；能力（capability）限制爆炸半徑。兩者都重要，而後者才是 HSM 真正有別於磁碟上一個加密檔案的關鍵。

## Key Takeaway

An HSM's real power is not just hiding keys but constraining what each key is permitted to do, enforced by hardware attributes at every call.

## Related Concepts
- PKCS#11 attribute model
- Principle of least privilege for keys

## Diagram
```mermaid
flowchart TD
    A[Application calls C_Sign] --> B[HSM receives key handle]
    B --> C[Check CKA_SIGN attribute]
    C --> D{Attribute true}
    D -->|No| E[Return CKR_KEY_FUNCTION_NOT_PERMITTED]
    D -->|Yes| F[Check mechanism and key type]
    F --> G{Compatible}
    G -->|No| E
    G -->|Yes| H[Perform operation inside vault]
    E --> I[Nothing happens key stays secret]
```
