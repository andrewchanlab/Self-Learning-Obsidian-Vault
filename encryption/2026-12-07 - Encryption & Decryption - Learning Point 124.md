---
title: "2026-12-07 - Encryption & Decryption - Learning Point 124"
tags:
  - learning
  - encryption
created: 2026-12-07
---

# Canonicalization: Why the Same Plaintext Can Produce Different Ciphertexts Before Encryption Begins

## English

Cryptography operates on bytes, not on meaning. Before a message is encrypted, it must be serialized into an exact byte sequence — and different serializers can produce different bytes for what a human would call 'the same' data. JSON objects can have keys in any order; numbers can be written as 1, 1.0, or 1e0; Unicode text can represent the letter é as a single code point or as e followed by a combining accent. If two parties encrypt 'the same' document and get different ciphertexts, that is fine for confidentiality — but it becomes a serious problem for signatures, MACs, deduplication, and any system that compares ciphertexts or hashes to decide whether two things are equal.

This is why canonicalization matters. Canonicalization (or canonical serialization) is the process of converting data into one agreed-upon byte representation before any cryptographic operation. In XML, canonical XML (C14N) defines exactly how whitespace, attribute order, and namespace declarations must be written. In JSON, schemes like JCS (JSON Canonicalization Scheme) specify key ordering, number formatting, and string escaping. In protocol buffers, deterministic serialization is an explicit option precisely because the default is not guaranteed stable. Without such a rule, a signature over a JSON document can fail even though the document is semantically identical, because the bytes that were signed are not the bytes that were verified.

A real-world consequence: signature verification failures that look like 'the signature is broken' are often canonicalization bugs. A server signs a JSON payload with keys in insertion order; a client re-serializes it with keys sorted alphabetically and verifies the signature — it fails, not because the cryptography is wrong but because the bytes changed. Similarly, two clients uploading 'the same' file may produce different ciphertexts and defeat convergent encryption (where identical plaintext should yield identical ciphertext so the server can deduplicate). The fix is not a better cipher; it is agreeing on a byte-level representation.

Canonicalization also interacts with Unicode normalization. The string 'é' can be U+00E9 (precomposed) or U+0065 U+0301 (decomposed). Both render identically but are different byte sequences. If an application encrypts user names or email addresses without normalizing first, two visually identical accounts can exist, and a lookup by hash will miss one of them. Unicode normalization forms (NFC, NFD, NFKC, NFKD) define how to collapse these variants; choosing one and applying it consistently before encryption or hashing is a correctness requirement, not a nicety.

The lesson is that encryption does not start at the cipher. It starts at the moment you decide what bytes represent your data. Everything downstream — MACs, signatures, key derivation over structured input, deduplication, searchable encryption — inherits the consequences of that decision. A cryptosystem that is mathematically perfect but fed non-canonical bytes will still behave inconsistently, and the failure will look like a cryptographic bug when it is actually a serialization bug. Designing the byte representation is part of designing the cryptosystem.

## 中文

密碼學操作嘅係位元組，而唔係意義。訊息喺被加密之前，必須先序列化成一個精確嘅位元組序列——而不同嘅序列化器可以為人類眼中「同一份」資料產生不同嘅位元組。JSON 物件嘅鍵可以任意排序；數字可以寫成 1、1.0 或者 1e0；Unicode 文字可以將字母 é 表示成單一碼點，或者表示成 e 後面跟一個組合重音符。如果兩方加密「同一份」檔案但得到不同嘅密文，對機密性嚟講冇問題——但對簽名、MAC、去重，以及任何靠比較密文或雜湊嚟判斷兩樣嘢係咪相等嘅系統嚟講，就會變成嚴重問題。

呢個就係為何規範化（canonicalization）咁重要。規範化（或者叫規範序列化）係指喺任何密碼學操作之前，將資料轉換成一個大家同意嘅位元組表示。喺 XML 入面，規範 XML（C14N）精確定義咗空白、屬性順序同名稱空間宣告應該點寫。喺 JSON 入面，JCS（JSON Canonicalization Scheme）之類嘅方案規定咗鍵嘅排序、數字格式同字串轉義。喺 protocol buffers 入面，確定性序列化係一個明確嘅選項，正正因為預設行為唔保證穩定。冇呢條規則，對一份 JSON 檔案嘅簽名可以驗證失敗，即使檔案語義上完全相同，因為被簽署嘅位元組同被驗證嘅位元組唔一樣。

一個真實世界嘅後果：睇落似「簽名壞咗」嘅驗證失敗，好多時都係規範化嘅 bug。伺服器用插入順序嘅鍵去簽署一個 JSON 負載；客戶端用字母順序重新序列化再驗證簽名——失敗，唔係因為密碼學錯，而係因為位元組變咗。同樣地，兩個客戶端上載「同一份」檔案可能會產生不同密文，令收斂加密（convergent encryption，即係相同明文應該產生相同密文，令伺服器可以去重）失效。解決方法唔係換一個更好嘅密碼，而係就位元組級表示達成共識。

規範化亦同 Unicode 正規化互相影響。字串「é」可以係 U+00E9（預組合），或者 U+0065 U+0301（分解）。兩者顯示一模一樣，但係唔同嘅位元組序列。如果應用程式喺加密使用者名稱稱或者電郵地址之前冇先正規化，就可以存在兩個視覺上相同嘅帳戶，而用雜湊查詢會漏咗其中一個。Unicode 正規化形式（NFC、NFD、NFKC、NFKD）定義咗點樣合併呢啲變體；揀選一種並喺加密或雜湊之前一致咁應用，係正確性嘅要求，而唔係可有可無嘅細節。

教訓係：加密唔係由密碼開始。佢係由你決定咩位元組代表你嘅資料嗰一刻開始。下游所有嘢——MAC、簽名、對結構化輸入嘅金鑰派生、去重、可搜尋加密——都會繼承嗰個決定嘅後果。一個數學上完美但被餵入非規範位元組嘅密碼系統，行為仍然會唔一致，而個失敗會睇落似密碼學 bug，實際上係序列化 bug。設計位元組表示，本身就係設計密碼系統嘅一部分。

## Key Takeaway

Encryption starts before the cipher: if two parties do not agree on the exact byte representation of their data, identical plaintexts can produce different ciphertexts and break signatures, MACs, deduplication, and lookups.

## Related Concepts
- Serialization
- Unicode Normalization

## Diagram
```mermaid
flowchart TD
    A[Same Plaintext] --> B[Different Serializers]
    B --> C[Different Bytes]
    C --> D[Encrypt Or Sign]
    D --> E[Different Ciphertext Or Signature]
    E --> F[Verification Failure]
    C --> G[Canonicalization Rule]
    G --> H[One Agreed Byte Form]
    H --> D
```
