---
title: "2026-12-02 - HSM - Learning Point 114"
tags:
  - learning
  - hsm
created: 2026-12-02
---

# The HSM as the Last Line of Defence Against Your Own Application

## English

A recurring theme in security engineering is that the biggest threat is usually the application itself, not the attacker. An application that holds a key in memory can be tricked, memory-dumped, or have its input manipulated into using that key in a way its authors never intended. The HSM's real value is not just that it hides the key — it is that it refuses to perform operations the key's policy does not permit, regardless of what the application asks for. This is a subtle but important shift: the security property lives in the device's enforcement, not in the application's good behaviour.

Concretely, a key in an HSM carries a set of attributes that constrain its use. CKA_SIGN allows signing but not decryption. CKA_DECRYPT allows decryption but not signing. CKA_WRAP allows the key to wrap other keys, but only if CKA_EXTRACTABLE is true on the target. A mechanism list restricts which algorithms the key can be used with — an RSA key marked for PKCS#1 v1.5 signatures cannot be coaxed into producing a raw RSA operation, which is exactly the kind of primitive that enables Bleichenbacher-style padding oracles. The device enforces these rules at the API boundary, so a compromised application cannot escalate beyond what the key was created to do.

This matters most in the classic 'confused deputy' scenario. Suppose an application has a signing key for TLS certificates and also a decryption key for a database. If both keys live in software, a bug that lets an attacker control the 'which key' parameter lets them sign arbitrary certificates with the database key, or decrypt with the signing key. If both keys live in the HSM with correct attributes, the attacker can still request the wrong operation, but the HSM refuses because the key's policy does not include it. The blast radius of the bug shrinks from 'total key compromise' to 'one misused operation that the device rejects'.

The HSM also constrains the application's own mistakes. A common real-world bug is signing with the wrong key because a configuration file was edited. Inside the HSM, the key handle is opaque and tied to a session; you cannot accidentally pass the wrong key to C_Sign without also passing the wrong handle, and the handle is not a string that can be typo'd. The device's object model makes some classes of application bug structurally impossible, not just unlikely.

None of this makes the HSM a substitute for correct application design. The device cannot know whether the data you asked it to sign is the data you meant to sign. It cannot tell whether a request came from your code or from an attacker who has compromised your code. What it can do is refuse to be a general-purpose crypto oracle. That refusal is the entire value proposition, and it is why 'the HSM said no' is often the most useful log line in an incident.

## 中文

安全工程裡一個反覆出現的主題是：最大的威脅通常來自應用程式本身，而不是攻擊者。一個在記憶體裡持有金鑰的應用程式，可以被誘騙、被記憶體轉儲（memory dump），或被操縱輸入，令它以作者從未預期的方式使用該金鑰。HSM 的真正價值不只是在於隱藏金鑰——而是在於它會拒絕執行金鑰政策不允許的操作，無論應用程式要求什麼。這是一個微妙但重要的轉變：安全屬性存在於裝置的強制執行裡，而不是應用程式的良好行為裡。

具體來說，HSM 中的金鑰帶有一組約束其用途的屬性。CKA_SIGN 允許簽署但不允許解密。CKA_DECRYPT 允許解密但不允許簽署。CKA_WRAP 允許該金鑰包裝其他金鑰，但前提是目標金鑰的 CKA_EXTRACTABLE 為 true。機制清單（mechanism list）限制該金鑰可配合哪些演算法使用——一把標記為 PKCS#1 v1.5 簽署用途的 RSA 金鑰，無法被誘導去執行原始 RSA 運算，而這正是促成 Bleichenbacher 式填充預言（padding oracle）的那類原語。裝置在 API 邊界執行這些規則，所以一個被入侵的應用程式無法升級到超出金鑰被建立時所允許的範圍。

這在經典的「混淆代理」（confused deputy）情境中最為重要。假設一個應用程式同時持有用於 TLS 憑證的簽署金鑰，以及用於資料庫的解密金鑰。如果兩把金鑰都在軟件裡，一個讓攻擊者控制「用哪把金鑰」參數的漏洞，就會令他們能用資料庫金鑰簽署任意憑證，或用簽署金鑰解密。如果兩把金鑰都在 HSM 裡且屬性正確，攻擊者仍然可以請求錯誤的操作，但 HSM 會拒絕，因為該金鑰的政策不包含該操作。漏洞的爆炸半徑（blast radius）就從「金鑰完全洩露」縮小到「一次被裝置拒絕的誤用操作」。

HSM 也約束應用程式自身的錯誤。現實中常見的 bug 是因為設定檔被改動，而用錯金鑰簽署。在 HSM 內，金鑰句柄（handle）是不透明的，並與工作階段綁定；你不會在不傳錯句柄的情況下，意外把錯的金鑰傳給 C_Sign，而句柄不是可以打錯字的字串。裝置的物件模型令某些類別的應用程式 bug 在結構上不可能發生，而不只是不太可能發生。

以上種種，並不令 HSM 成為正確應用程式設計的替代品。裝置無法知道你請它簽署的資料，是否就是你打算簽署的資料。它無法分辨一個請求是來自你的程式碼，還是來自一個已入侵你程式碼的攻擊者。它能做的，是拒絕成為一個通用密碼學預言機（crypto oracle）。這個拒絕就是整個價值主張所在，也是為何「HSM 說不」往往是事故中最有用的一行日誌。

## Key Takeaway

The HSM's deepest value is refusing operations the key's policy forbids, which shrinks the blast radius of application bugs from total key compromise to a single rejected request.

## Related Concepts
- Confused deputy problem
- Key usage attributes

## Diagram
```mermaid
flowchart TD
    A[Application Request] --> B[HSM API Boundary]
    B --> C{Key Policy Check}
    C -->|Allowed| D[Key Attributes]
    C -->|Denied| E[Operation Refused]
    D --> F[Mechanism List]
    F --> G[Permitted Crypto Operation]
    E --> H[App Cannot Escalate]
```
