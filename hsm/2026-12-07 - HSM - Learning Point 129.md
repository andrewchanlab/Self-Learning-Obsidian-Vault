---
title: "2026-12-07 - HSM - Learning Point 129"
tags:
  - learning
  - hsm
created: 2026-12-07
---

# The HSM as a Key-Format Translator: Why the Same Key Can Arrive in Three Different Shapes

## English

A key is a number, but the way that number is stored, wrapped, and described is anything but universal. When you bring a key into an HSM, you are not just moving bytes; you are translating between representations. The first representation is the raw key material: for RSA, a pair of large primes and the derived modulus and exponents; for elliptic curve keys, a scalar and a point. The second is the container format: PKCS#8 for private keys, PKCS#1 for RSA-specific structures, SEC1 for EC keys, X.509 SubjectPublicKeyInfo for public keys, and JWK (JSON Web Key) for web-oriented systems. Each of these encodes the same mathematical object with different field names, different optional attributes, and different assumptions about what metadata travels with the key. The third representation is the HSM's internal object model: a PKCS#11 object has attributes like CKA_CLASS, CKA_KEY_TYPE, CKA_SENSITIVE, CKA_EXTRACTABLE, CKA_LABEL, and a private handle that you never see. When you import a key, the HSM is asked to construct that object from whatever you handed it, and the translation is where mistakes happen. A key imported as CKA_SENSITIVE=false is exportable in plaintext, which is almost never what you want. A key imported without the correct CKA_KEY_TYPE may be accepted but behave strangely when you try to use it with a mechanism that expects a different type. A wrapped key imported under one wrapping mechanism may fail to unwrap under another because the wrapping algorithm, IV, and integrity tag are part of the blob, not the key. The practical consequence is that key import is not a file copy; it is a schema migration with security-relevant defaults. Before importing, decide explicitly what attributes the resulting object should have, verify them after import by reading them back, and test the key with the exact mechanism you intend to use in production. The vault will happily hold a key that is technically valid but unusable, and it will not warn you until the first signature fails.

## 中文

金鑰本質上是一個數字，但這個數字如何被儲存、包裝與描述，卻絕非通用。當你把一把金鑰帶進 HSM，你不只是搬位元組，而是在不同表示法之間做翻譯。第一種表示法是原始金鑰材料：RSA 是一對大質數及推導出的模數與指數；橢圓曲線金鑰則是一個純量與一個點。第二種是容器格式：私鑰用 PKCS#8，RSA 專用結構用 PKCS#1，EC 金鑰用 SEC1，公鑰用 X.509 SubjectPublicKeyInfo，而面向 Web 的系統常用 JWK（JSON Web Key）。這些格式用不同欄位名稱、不同可選屬性、以及對「哪些中繼資料隨金鑰同行」的不同假設，來編碼同一個數學物件。第三種表示法是 HSM 內部的物件模型：一個 PKCS#11 物件有 CKA_CLASS、CKA_KEY_TYPE、CKA_SENSITIVE、CKA_EXTRACTABLE、CKA_LABEL 等屬性，以及一個你永遠看不到的私有句柄。當你匯入金鑰，HSM 被要求用你交給它的東西建構出那個物件，而錯誤往往就發生在翻譯這一步。以 CKA_SENSITIVE=false 匯入的金鑰是可明文匯出的，這幾乎永遠不是你想要的。以錯誤的 CKA_KEY_TYPE 匯入的金鑰可能被接受，但當你拿它配合期望不同型別的機制使用時，行為會很詭異。以某種包裝機制匯入的已包裝金鑰，可能無法在另一種機制下解包，因為包裝演算法、IV 與完整性標籤是資料塊的一部分，而非金鑰的一部分。實務上的結論是：金鑰匯入不是複製檔案，而是一次帶有安全相關預設值的結構描述遷移。匯入前要明確決定產出的物件該有哪些屬性，匯入後讀回驗證，並用你打算在生產環境使用的確切機制測試該金鑰。保險庫會樂意持有一把技術上有效卻無法使用的金鑰，而且直到第一次簽章失敗才會給你警告。

## Key Takeaway

Key import is a schema migration, not a file copy: decide the target attributes explicitly, verify them after import, and test the key with the exact mechanism you will use in production.

## Related Concepts
- PKCS#8 and JWK formats
- PKCS#11 object attributes

## Diagram
```mermaid
flowchart TD
    A[Raw Key Material] --> D[Container Format]
    D --> E[HSM Import Translation]
    E --> F[Internal PKCS11 Object]
    F --> G[Check Attributes]
    G --> H[Secure Key Ready]
    D --> I[PKCS8 PKCS1 SEC1 X509 JWK]
    I --> E
```
