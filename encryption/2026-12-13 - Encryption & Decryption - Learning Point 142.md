---
title: "2026-12-13 - Encryption & Decryption - Learning Point 142"
tags:
  - learning
  - encryption
created: 2026-12-13
---

# Cryptographic Timestamps and Trusted Time: Proving When Something Happened

## English

Encryption and signatures can prove who made a message and that it has not changed, but on their own they say nothing about when it was made. A signature over a document is valid forever; an attacker who steals a private key today can backdate a signature to look like it was created years ago, or a legitimate signer can deny having signed at a particular moment. Cryptographic timestamping is the family of techniques that binds a piece of data to a point in time in a way that others can verify later. The simplest form is a timestamp authority (TSA): you send it a hash of your data, and it returns a signed token saying 'this hash existed at time T'. Because only the hash travels, the TSA never sees your content, and because the token is signed, anyone can later verify both the hash and the claimed time — provided they trust the TSA's clock.

The hard part is that a single TSA is a single point of trust, and its clock could be wrong or its key could be compromised. Real systems use several defences. One is to chain timestamps: each new timestamp token includes the hash of the previous one, forming a linked sequence that is hard to rewrite without detection. Another is to publish hashes in a widely witnessed place — for example, a public transparency log or even a newspaper — so that the existence of a hash at a given date becomes a matter of public record. A third is to combine multiple independent TSAs and require agreement, so that one bad clock or one stolen key does not silently corrupt the record. These techniques turn 'trust one server's clock' into 'trust that many independent parties did not collude', which is a much more defensible assumption.

Timestamps interact in subtle ways with key compromise and revocation. Suppose a document was signed in 2019 and the signing key was revoked in 2022. Without a trusted timestamp, you cannot tell whether the signature was made before or after the key was stolen. With a timestamp token from 2019, you can argue that the signature existed while the key was still believed good, and many legal and compliance frameworks accept exactly this reasoning. This is why long-term signature formats (often called long-term validation or LTV) bundle the signature, the certificate chain, revocation information, and timestamp tokens together — so that years later, a verifier can reconstruct the state of the world at signing time without needing the original certificate authorities to still be online.

A practical lesson is that time is an input to cryptography, not something cryptography produces. If your system needs to prove when something happened, you must decide where trusted time comes from, how many independent sources you require, how you store the evidence, and what happens when a source is later found to be unreliable. You should also decide what 'time' even means for your use case: the moment a hash was submitted to a TSA, the moment a transaction was included in a log, or the moment a human pressed a button are three different claims, and only some of them are cryptographically provable. Designing a timestamping scheme is therefore as much about governance and record-keeping as about algorithms.

## 中文

加密同簽名可以證明訊息係邊個造、內容有冇被改，但單靠佢哋，對於「幾時造」係完全冇講嘢。一份文件嘅簽名可以永恆有效；今日偷到私鑰嘅攻擊者，可以將簽名回溯到好似幾年前造咁；又或者合法簽署人可否認自己喺某個時刻簽過。密碼學時間戳（cryptographic timestamping）就係一系列技術，將一份資料綁定到某個時間點，而其他人日後可以驗證。最簡單嘅形式係時間戳機構（TSA）：你送個資料嘅雜湊俾佢，佢回一個簽名令牌，寫住「呢個雜湊喺時間 T 已經存在」。因為只係雜湊 travelling，TSA 永遠睇唔到你嘅內容；而因為令牌有簽名，任何人日後都可以驗證個雜湊同埋聲稱嘅時間——前提係佢哋信任 TSA 嘅時鐘。

難處在於：單一 TSA 就係單一信任點，佢個時鐘可能唔準，佢條金鑰可能被入侵。真實系統會用幾重防禦。其一係時間戳鏈：每個新令牌都包含上一個嘅雜湊，形成一條相連序列，要改寫而唔被發現好難。其二係將雜湊發佈喺廣為見證嘅地方——例如公開透明度日誌，甚至報紙——令某個雜湊喺某個日期存在成為公開紀錄。其三係結合多個獨立 TSA 並要求佢哋一致，咁樣一個壞時鐘或者一條被偷嘅金鑰就唔會靜靜雞汙染紀錄。呢啲技術將「信一個伺服器嘅時鐘」變成「信好多獨立各方冇串謀」，係一個穩陣得多嘅假設。

時間戳同金鑰洩漏、撤銷之間有微妙互動。假設一份文件喺 2019 年簽咗，簽署金鑰喺 2022 年被撤銷。冇可信時間戳嘅話，你分唔清個簽名係喺金鑰被偷之前定之後造。有咗 2019 年嘅時間戳令牌，你就可以主張個簽名喺金鑰仍然被認為良好嘅時候已經存在，而好多法律同合規框架正正接受呢種推理。所以長期簽名格式（通常叫長期驗證或 LTV）會將簽名、憑證鏈、撤銷資訊同時間戳令牌綁埋一齊——令多年之後，驗證者可以重建簽署當時嘅世界狀態，而唔需要原本嘅憑證機構仲喺線上。

一個實用教訓係：時間係密碼學嘅輸入，而唔係密碼學嘅產物。如果你嘅系統需要證明某件事幾時發生，你就要決定可信時間嚟自邊度、需要幾多個獨立來源、點樣儲存證據，以及某個來源日後被發現唔可靠時點算。你亦要決定「時間」對你嘅用途嚟講究竟係咩意思：雜湊交去 TSA 嗰刻、交易被收錄入日誌嗰刻、定係人類撳掣嗰刻，係三個唔同嘅聲稱，而只有部分係密碼學上可證明。所以設計時間戳方案，一半係治理同紀錄保存，一半先係演算法。

## Key Takeaway

Cryptography can prove what and who but not when; trusted time must be designed in explicitly, usually through timestamp authorities, chained tokens, and public witnessing.

## Related Concepts
- Digital Signatures
- Public Key Infrastructure and the Chain of Trust

## Diagram
```mermaid
flowchart TD
    A[Data] --> B[Hash]
    B --> C[Timestamp Authority]
    C --> D[Signed Token]
    D --> E[Verify Hash and Time]
    C --> F[Trust TSA Clock]
    F --> G[Chain Timestamps]
    F --> H[Multiple TSAs]
```
