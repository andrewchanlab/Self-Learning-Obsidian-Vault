---
title: "2026-11-22 - Certificate Signing - Learning Point 79"
tags:
  - learning
  - cert-signing
created: 2026-11-22
---

# The Signature Algorithm Identifier Appears Twice: Why That Redundancy Exists and What It Costs

## English

Look closely at a certificate's ASN.1 structure and you will notice the signature algorithm identifier shows up in two places: once inside the TBS block, and once in the outer Certificate SEQUENCE, just before the signature BIT STRING. This is not an accident of history — it is a deliberate (and slightly awkward) design choice baked into X.509 from early on.

The outer copy tells a verifier which algorithm to use before it has parsed the TBS. This is convenient for streaming parsers and for tooling that wants to display 'signed with sha256WithRSAEncryption' without fully decoding the inner structure. The inner copy is the one that is actually covered by the signature. The idea was that the signed copy prevents an attacker from swapping the outer algorithm identifier to something weaker, since the inner one would no longer match.

In practice, this redundancy creates a small but real hazard: a verifier that trusts the outer copy without cross-checking the inner copy can be tricked. If the outer says 'sha256WithRSAEncryption' but the inner says 'sha1WithRSAEncryption', which one is authoritative? RFC 5280 addresses this by requiring the two fields to be identical, and modern verifiers enforce that. But older or sloppy implementations have historically been vulnerable to algorithm-substitution attacks where the outer identifier is rewritten to a weaker algorithm.

A related wrinkle: the parameters field of the algorithm identifier is sometimes NULL and sometimes absent, depending on the algorithm and the encoder. For RSA PKCS#1 v1.5 signatures, the parameters are conventionally NULL, but some CAs omit them entirely. A byte-exact comparison of the two algorithm identifiers can therefore fail even when the certificate is legitimate. Verifiers must compare semantically, not byte-for-byte, when checking that the inner and outer agree.

The practical lesson: when you read a certificate with openssl x509 -text, look for both 'Signature Algorithm' lines and confirm they match. When you write verification code, treat the inner identifier as authoritative and use the outer one only as a hint. The redundancy is a defence against tampering, but only if the verifier actually uses it.

## 中文

仔細睇一張憑證嘅 ASN.1 結構，你會發現簽章演算法識別碼出現喺兩個地方：一次喺 TBS 區塊入面，一次喺外層 Certificate SEQUENCE 入面，就喺簽章 BIT STRING 之前。呢個唔係歷史遺留嘅意外——而係 X.509 由早期就刻意（而且有啲尷尬）揀嘅設計。

外層嗰份話俾驗證者知喺解析 TBS 之前應該用邊個演算法。呢個對串流解析器同想顯示「用 sha256WithRSAEncryption 簽署」但唔想完全解碼內層結構嘅工具嚟講好方便。內層嗰份先係真正被簽章覆蓋嘅。原本嘅想法係：內層嘅簽署副本可以防止攻擊者將外層演算法識別碼換做弱啲嘅演算法，因為內層就會對唔上。

實際上，呢種冗餘造成一個細但真實嘅危險：一個信任外層副本而唔交叉核對內層副本嘅驗證者，可以被騙。如果外層寫「sha256WithRSAEncryption」但內層寫「sha1WithRSAEncryption」，邊個先係權威？RFC 5280 透過要求兩個欄位必須相同嚟處理呢個問題，而現代驗證者會強制執行。但舊嘅或者求其嘅實作，歷史上一直容易受到演算法替換攻擊，即係將外層識別碼改寫做弱啲嘅演算法。

一個相關嘅棘手位：演算法識別碼嘅 parameters 欄位有時係 NULL，有時完全唔出現，視乎演算法同編碼器。對 RSA PKCS#1 v1.5 簽章嚟講，parameters 慣例上係 NULL，但有啲 CA 完全省略。所以即使張憑證係合法，兩個演算法識別碼嘅位元組逐位比較都可能失敗。驗證者喺核對內外層一致嗰陣，必須做語意比較，唔係位元組逐位比較。

實用嘅教訓：當你用 openssl x509 -text 睇一張憑證，要搵齊兩行「Signature Algorithm」並確認佢哋吻合。當你寫驗證程式碼，要將內層識別碼當作權威，外層只當提示。冗餘係防篡改嘅一道防線，但前提係驗證者真係有用到佢。

## Key Takeaway

The signature algorithm identifier appears both inside and outside the TBS, and a correct verifier must treat the inner (signed) copy as authoritative while using the outer copy only as a hint.

## Related Concepts
- RFC 5280
- ASN.1 AlgorithmIdentifier

## Diagram
```mermaid
flowchart TD
    A[Certificate SEQUENCE] --> B[Outer Algorithm Identifier]
    A --> C[TBS Certificate]
    C --> D[Inner Algorithm Identifier]
    C --> E[Signature Value]
    B --> F[Verifier Reads Outer]
    D --> G[Verifier Reads Inner]
    F --> H[Compare Semantically]
    G --> H
    H --> I[Accept Or Reject]
```
