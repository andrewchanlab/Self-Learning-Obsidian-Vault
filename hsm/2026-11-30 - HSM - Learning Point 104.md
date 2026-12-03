---
title: "2026-11-30 - HSM - Learning Point 104"
tags:
  - learning
  - hsm
created: 2026-11-30
---

# The HSM as a Key-Attribute Enforcer: Usage Flags, Extractability, and the Rules That Follow the Key

## English

An HSM does not just store a key; it stores a bundle of attributes that travel with the key for its entire life. In PKCS#11 terms these are things like CKA_ENCRYPT, CKA_DECRYPT, CKA_SIGN, CKA_VERIFY, CKA_WRAP, CKA_UNWRAP, CKA_EXTRACTABLE, CKA_SENSITIVE, and CKA_ALWAYS_SENSITIVE. The important idea is that these flags are consulted by the device itself on every operation, not by your application code. If you try to use a signing key for decryption, the HSM returns an error such as CKR_KEY_FUNCTION_NOT_PERMITTED rather than silently doing the wrong thing. This is a meaningful shift in where trust lives: the policy is enforced by the same hardware that holds the key, so a compromised application server cannot talk the vault into misusing a key.

Consider a concrete example. A payment HSM holds a data-encryption key (DEK) that is marked CKA_SENSITIVE=TRUE and CKA_EXTRACTABLE=FALSE. The application can call C_Encrypt and C_Decrypt with that key, but C_WrapKey with the DEK as the wrapped key will be refused. To move the DEK between appliances you must instead wrap it with a separate key-encryption key (KEK) that has CKA_WRAP=TRUE — and even then only if the DEK's own attributes allow export at all. This is how the envelope pattern stays honest: the vault, not the caller, decides what is exportable.

Attributes are also how HSMs express asymmetric intent. A key pair generated with CKA_SIGN=TRUE and CKA_DECRYPT=FALSE can sign but cannot decrypt, which matters because RSA keys are mathematically capable of both. Without attribute enforcement, a signing key on a general-purpose server could be repurposed for decryption by anyone who can call the crypto library. The HSM closes that door by refusing the operation at the boundary.

There is a subtlety worth understanding: some attributes are set at generation time and are effectively immutable afterward. CKA_ALWAYS_SENSITIVE and CKA_NEVER_EXTRACTABLE are historical flags — they record whether the key has ever been sensitive or extractable since creation, and they cannot be flipped back. This is deliberate. If an operator could clear CKA_EXTRACTABLE after the fact, the flag would be meaningless as evidence. The vault is keeping a small, tamper-evident ledger of the key's properties, and some entries are write-once.

For developers, the practical lesson is to treat attribute configuration as part of your security design, not boilerplate. A key generated without explicit usage flags may inherit permissive defaults depending on the vendor, and a key with CKA_EXTRACTABLE=TRUE is one backup mishap away from leaving the boundary. Review the attribute template for every key class you generate, and prefer the narrowest set of flags that still lets the application work. The HSM will hold you to whatever you wrote down.

## 中文

HSM 唔止係幫你「擺住條 key」，佢仲會將一串屬性（attributes）同條 key 綁埋一齊，跟住條 key 一世。用 PKCS#11 嘅講法，就係 CKA_ENCRYPT、CKA_DECRYPT、CKA_SIGN、CKA_VERIFY、CKA_WRAP、CKA_UNWRAP、CKA_EXTRACTABLE、CKA_SENSITIVE、CKA_ALWAYS_SENSITIVE 呢啲旗標。重點係：呢啲旗標係由部機自己喺每一次操作度檢查，唔係靠你嘅應用程式碼去守。你拎條簽名 key 去解密，HSM 會直接回一個錯誤（例如 CKR_KEY_FUNCTION_NOT_PERMITTED），而唔會靜靜雞做錯事。呢個係信任位置嘅轉移：政策由抱住條 key 嘅同一件硬體去執行，所以就算應用伺服器被攻陷，都冇辦法說服個夾萬去濫用條 key。

舉個具體例子。一部支付 HSM 入面有一條資料加密金鑰（DEK），標記住 CKA_SENSITIVE=TRUE 同 CKA_EXTRACTABLE=FALSE。應用可以對佢叫 C_Encrypt 同 C_Decrypt，但如果想用 C_WrapKey 將佢當成「被包裝嘅 key」包走，就會被拒絕。要將 DEK 搬去另一部機，你必須用另一條有 CKA_WRAP=TRUE 嘅金鑰加密金鑰（KEK）去包佢——而且就算咁做，都要 DEK 本身嘅屬性允許匯出先得。呢個就係信封模式（envelope pattern）唔會走樣嘅原因：決定咩可以匯出嘅係個夾萬，唔係呼叫方。

屬性亦係 HSM 表達「非對稱意圖」嘅方法。一對用 CKA_SIGN=TRUE、CKA_DECRYPT=FALSE 生成嘅金鑰對，可以簽名但唔可以解密——呢點好重要，因為 RSA 金鑰喺數學上兩樣都做得到。冇屬性強制嘅話，一條擺喺普通伺服器上面嘅簽名 key，任何叫得動加密函式庫嘅人都可以拎佢去解密。HSM 就喺邊界度閂咗呢道門，直接拒絕個操作。

有個微妙位值得留意：有啲屬性喺生成嗰刻設定之後，基本上就唔可以再改。CKA_ALWAYS_SENSITIVE 同 CKA_NEVER_EXTRACTABLE 係「歷史旗標」——佢哋記錄條 key 由出世以嚟有冇試過變成敏感或者可匯出，而且唔可以反轉。呢個係刻意設計。如果操作員可以事後清除 CKA_EXTRACTABLE，呢個旗標就冇曬作為證據嘅意義。個夾萬其實喺度記住一本細細本、防篡改嘅帳簿，記錄條 key 嘅屬性，而當中有啲專案係寫一次就鎖死。

對開發者嚟講，實際嘅教訓係：屬性設定係你安全設計嘅一部分，唔係樣板嘢。一條冇明確指定用途旗標嘅 key，視乎廠商，可能會繼承到好寬鬆嘅預設值；而一條 CKA_EXTRACTABLE=TRUE 嘅 key，只要有一次備份失誤，就會離開個邊界。為每一個金鑰類別生成 key 之前，睇清楚個屬性模板，並且盡量用最窄嘅一組旗標，只要應用仍然行得通就得。你寫低咗啲乜，HSM 就會揸到正一正。

## Key Takeaway

Key attributes are enforced by the HSM itself on every call, so usage flags and extractability settings are the real policy — not your application code.

## Related Concepts
- PKCS#11 attribute model
- Key wrapping and the envelope pattern

## Diagram
```mermaid
flowchart TD
    A[Application Calls Crypto Operation] --> B[HSM Receives Request]
    B --> C[HSM Reads Key Attributes]
    C --> D{Operation Allowed}
    D -->|Yes| E[HSM Performs Operation]
    D -->|No| F[HSM Returns Error]
    C --> G[Usage Flags Checked]
    C --> H[Extractability Checked]
    G --> D
    H --> D
```
