---
title: "2026-11-27 - Certificate Signing - Learning Point 97"
tags:
  - learning
  - cert-signing
created: 2026-11-27
---

# The Certificate as a Small Signed Database: Fields, Extensions, and What a Verifier Reads

## English

It helps to think of a signed certificate not as a document but as a small, tamper-evident database record. The record has a fixed schema (defined by X.509 v3), a set of mandatory columns (serial number, issuer, subject, validity, public key, signature algorithm), and an open-ended set of optional key-value pairs called extensions. The CA's signature covers the whole record — the TBS bytes — so any change to any field invalidates it. That single property is why a certificate is useful: a verifier can read fields it has never seen before and still trust them, because the signature protects the entire structure, not just the parts the verifier happens to understand.

The extensions are where the interesting semantics live, and they are deliberately structured as a list of OID-tagged values so that a parser can skip ones it does not recognise. Subject Alternative Name lists the names the certificate is allowed to speak for. Basic Constraints says whether this certificate is a CA (and if so, how deep a chain it may head). Key Usage restricts the key to specific operations like digitalSignature or keyEncipherment. Authority Key Identifier and Subject Key Identifier let a chain builder match a certificate to its issuer without comparing names, which matters because names are not unique. Certificate Policies carry OIDs pointing to the CA's practice statements. None of these fields is required to be understood by every client — the design assumes extensibility — but a client that ignores one it should have checked is a client with a vulnerability.

Because the schema is fixed and the signature covers it, certificates are a rare example of a data format where you can safely add fields without breaking old readers. This is the same design principle as protocol versioning: new extensions appear, old parsers skip them, and the signature still validates. The cost is that 'valid signature' and 'correct interpretation' become separate questions. A certificate can be perfectly signed and still be misinterpreted by a client that reads the wrong extension or applies an outdated policy.

A useful mental model: the signature is a checksum with authority. It tells you the record has not been altered since the CA wrote it, and that the CA vouched for the contents. It does not tell you the record is complete, current, or relevant to your connection. Reading a certificate is therefore a two-step job — verify the seal, then read the fields with the specific question you are asking in mind. Most certificate bugs in the wild are not broken signatures; they are correct signatures on records whose fields were read carelessly.

## 中文

把已簽署的憑證想像成一份檔案並不足夠，更好的想法是把它當成一筆小型、可偵測竄改的資料庫記錄。這筆記錄有固定結構（由 X.509 v3 定義）、一組必要欄位（序號、簽發者、主體、有效期、公鑰、簽章演演算法），以及一組開放式、稱為擴充欄位的可選鍵值對。CA 的簽章覆蓋整筆記錄——TBS 位元組——所以任何欄位的任何改動都會使其失效。這個單一性質正是憑證有用的原因：驗證者可以讀取它從未見過的欄位，仍然信任它們，因為簽章保護的是整個結構，而不只是驗證者剛好理解的部份。

有趣的語意住在擴充欄位裡，它們刻意設計成以 OID 標記的值列表，讓解析器可以跳過不認識的專案。主體替代名稱列出憑證可以代表的名稱。基本限制說明這張憑證是否為 CA（若是，可以帶領多深的鏈）。金鑰用途把金鑰限制在特定操作，例如 digitalSignature 或 keyEncipherment。授權金鑰識別碼與主體金鑰識別碼讓鏈建立者可以不必比較名稱就把憑證與其簽發者配對，這很重要，因為名稱並不唯一。憑證原則攜帶指向 CA 實務宣告的 OID。這些欄位沒有一個要求每個客戶端都必須理解——設計假設可擴充性——但忽略它本應檢查的欄位的客戶端，就是有漏洞的客戶端。

因為結構固定而簽章覆蓋它，憑證是少見的資料格式例子：你可以安全地新增欄位而不破壞舊讀取者。這與協定版本化的設計原則相同：新擴充欄位出現，舊解析器跳過它們，簽章仍然驗證透過。代價是「簽章有效」與「解讀正確」變成兩個分開的問題。一張憑證可以簽署得完美無瑕，卻仍被讀錯擴充欄位或套用過時原則的客戶端誤解。

一個有用的心智模型：簽章是帶有權威的校驗和。它告訴你記錄自 CA 寫入以來未被改動，並且 CA 為內容背書。它不告訴你記錄完整、最新，或與你的連線相關。因此讀取憑證是兩步工作——驗證封印，然後帶著你正在問的具體問題去讀欄位。野外大多數憑證錯誤不是壞掉的簽章，而是正確的簽章配上被粗心讀取的欄位。

## Key Takeaway

A certificate is a fixed-schema, signature-sealed record whose extensions carry the real semantics, so verifying the seal and interpreting the fields are two separate jobs.

## Related Concepts
- X.509 v3 extensions
- Basic Constraints

## Diagram
```mermaid
flowchart TD
    A[Certificate Record] --> B[Fixed Schema Fields]
    A --> C[Optional Extensions]
    A --> D[TBS Bytes]
    D --> E[CA Signature]
    E --> F[Verifier]
    B --> F
    C --> F
    F --> G[Trust Whole Structure]
    C --> H[Unknown OIDs Skipped]
```
