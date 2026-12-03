---
title: "2026-12-02 - HSM - Learning Point 113"
tags:
  - learning
  - hsm
created: 2026-12-02
---

# The HSM as a Key-Import Problem: Why Getting a Key In Is Harder Than Getting It Out

## English

Most people assume the hard part of an HSM is protecting keys that were generated inside it. In practice, the harder engineering problem is often the reverse: importing a key that already exists in software, on a laptop, in a config file, or in a legacy system, without that key ever being visible in the clear to anyone operating the import process. An HSM will not simply accept a raw AES key or RSA private key over the wire. It accepts keys in a wrapped form — encrypted under a key-encryption key (KEK) that the HSM itself already trusts — and the wrapping algorithm, padding, and integrity check must match exactly what the device expects.

The standard mechanisms are well defined. PKCS#8 defines the private-key container format, and PKCS#12 bundles a key with its certificate and chain. PKCS#11 exposes C_CreateObject and C_UnwrapKey for bringing objects in, and the device typically requires a specific attribute set on import: CKA_EXTRACTABLE set to false, CKA_SENSITIVE set to true, and a CKA_WRAP template matching the KEK. If you import a key with CKA_EXTRACTABLE true, you have technically succeeded but defeated the point — the key can be wrapped back out later.

The awkward reality is that during import, the key exists in plaintext somewhere. Either it is in the RAM of the client process that calls C_UnwrapKey, or it is on a USB token, or it is typed into a ceremony script. This is why serious import procedures use a dedicated import HSM: a separate device that holds only the KEK, whose job is to receive the plaintext key once, wrap it, and then be zeroised. The production HSM never sees plaintext at all — it only sees the wrapped blob.

A common failure mode is a mismatch between what the source system considers a 'key' and what the target HSM considers one. A Java KeyStore may hold a key with a certificate chain and a specific alias; an HSM's PKCS#11 object model has no concept of an alias, only CKA_LABEL, CKA_ID, and CKA_CLASS. The migration script has to translate between these models, and any attribute it forgets — CKA_SIGN, CKA_DECRYPT, CKA_DERIVE — silently disables a capability the application later depends on.

So the import problem is really a data-modelling problem dressed as a cryptography problem. The cryptographic part is solved by PKCS#11 and PKCS#8. The hard part is enumerating every attribute, every certificate, every alias, and every usage flag that the source system implied, and reproducing them exactly on the target. Get one wrong and the key 'works' but the system fails in a way that is hard to trace back to the import.

## 中文

大部分人以為 HSM 最難的地方，是保護在裝置內部產生的金鑰。但實際上，更難的工程問題往往是反過來：要如何把一把已經存在於軟件、手提電腦、設定檔或舊系統裡的金鑰匯入，而整個匯入過程中，該金鑰都不會以明文形式被任何操作人員看見。HSM 不會單純在網絡上接收一條原始的 AES 金鑰或 RSA 私鑰。它接受的是「已包裝」（wrapped）形式的金鑰——用 HSM 本身已信任的金鑰加密金鑰（KEK）加密——而包裝演算法、填充方式與完整性檢查，都必須與裝置期望的完全一致。

標準機制定義得很清楚。PKCS#8 定義私鑰容器格式，PKCS#12 則把金鑰連同憑證與憑證鏈一併打包。PKCS#11 提供 C_CreateObject 與 C_UnwrapKey 讓你把物件帶進來，而裝置通常要求在匯入時設定特定屬性：CKA_EXTRACTABLE 設為 false、CKA_SENSITIVE 設為 true，以及與 KEK 相符的 CKA_WRAP 範本。如果你匯入時把 CKA_EXTRACTABLE 設成 true，技術上是成功了，但已經違背初衷——該金鑰日後可以被包裝出去。

尷尬的現實是：匯入期間，金鑰一定在某個地方以明文存在。它可能在呼叫 C_UnwrapKey 的客戶端程式的記憶體裡，或在 USB 令牌上，或被輸入到儀式腳本中。這就是為何嚴謹的匯入流程會使用一部專用的「匯入 HSM」：這部裝置只持有 KEK，職責是接收一次明文金鑰、包裝它，然後被清零（zeroise）。正式生產的 HSM 從頭到尾都不會見到明文——它只見到已包裝的 blob。

常見的失敗模式，是來源系統與目標 HSM 對「金鑰」的定義不一致。Java KeyStore 可能持有一把金鑰，連同憑證鏈與特定別名（alias）；而 HSM 的 PKCS#11 物件模型沒有別名概念，只有 CKA_LABEL、CKA_ID 與 CKA_CLASS。遷移腳本必須在兩個模型之間翻譯，而任何被遺漏的屬性——CKA_SIGN、CKA_DECRYPT、CKA_DERIVE——都會悄悄停用應用程式日後依賴的能力。

所以匯入問題本質上是資料建模問題，只是披著密碼學的外衣。密碼學部分由 PKCS#11 與 PKCS#8 解決。難的部分，是枚舉來源系統隱含的每一個屬性、每一張憑證、每一個別名、每一個用途旗標，並在目標上完全重現。錯了一個，金鑰「能用」，但系統會以一種很難追溯回匯入步驟的方式失敗。

## Key Takeaway

Importing a key into an HSM is a data-modelling problem: the cryptography is standardised, but reproducing every attribute, certificate, and usage flag exactly is where migrations break.

## Related Concepts
- PKCS#11 object attributes
- Key wrapping and KEKs

## Diagram
```mermaid
flowchart TD
    A[Plaintext Key Source] --> B[Import HSM with KEK]
    B --> C[Wrap Key Under KEK]
    C --> D[Zeroise Import HSM]
    C --> E[Wrapped Blob]
    E --> F[Production HSM]
    F --> G[Unwrap via C UnwrapKey]
    G --> H[Key Stored Non Extractable]
```
