---
title: "2026-11-22 - Certificate Signing - Learning Point 80"
tags:
  - learning
  - cert-signing
created: 2026-11-22
---

# Why a Signed Certificate Is Not a Signed Contract: The Gap Between Cryptographic Proof and Legal Intent

## English

It is tempting to describe a certificate as 'the CA vouching for you'. But a signature is a mathematical statement, not a promise about intent, liability, or behaviour. The CA's signature says: 'The holder of this signing key asserts that the public key in this TBS block belonged to the entity named in these fields at the time of signing.' Everything else — what the entity will do with the key, whether they are trustworthy, whether they will keep the key secret — is outside the cryptographic claim.

Consider a certificate issued to a company for www.example.com. The signature proves the CA checked whatever it checks (domain control for DV, or more for OV/EV) and bound that name to that key. It does not prove the company will not later sell the domain, or that the server behind the key will not be compromised, or that the content served over TLS is truthful. A valid signature on a phishing site is entirely possible if the attacker controls the domain; the certificate is doing exactly what it was designed to do.

This is why the CA/Browser Forum Baseline Requirements spend so much text on what a CA must verify and log, and why Certificate Transparency exists: the signature alone cannot distinguish a legitimate issuance from a mis-issuance. The signature is a statement about a name-to-key binding at a moment in time; the surrounding ecosystem — audits, CT logs, revocation, browser UI — is what turns that statement into something users can act on.

A useful analogy: a notarised signature on a document proves the signer appeared and signed, not that the document's contents are true. A notary does not read your contract for accuracy; they confirm identity. A CA is closer to a notary than to an insurer. The signature is evidence of a procedure, not a guarantee of outcome.

So when you read a certificate, ask two separate questions. First: does the signature verify, and does the chain build to a trusted root? That is the cryptographic question. Second: what did the CA actually check, and does that check cover the risk I care about? That is the policy question. Confusing the two is how people end up trusting a padlock icon more than they should.

## 中文

好容易會將憑證描述成「CA 為你背書」。但簽章係一個數學陳述，唔係關於意圖、責任或者行為嘅承諾。CA 嘅簽章係話：「呢個簽署金鑰嘅持有人聲稱，呢個 TBS 區塊入面嘅公鑰，喺簽署嗰刻屬於呢啲欄位所講嘅實體。」其他一切——實體會點用條鑰、佢哋可唔可信、佢哋會唔會保密條鑰——都喺密碼學聲稱之外。

想像一張發俾某公司、用於 www.example.com 嘅憑證。簽章證明 CA 查過佢會查嘅嘢（DV 就係域名控制，OV/EV 就更多），並將嗰個名綁定到嗰條鑰。佢冇證明公司日後唔會賣咗個域名、冇證明條鑰背後嘅伺服器唔會被入侵、亦冇證明經 TLS 送出嘅內容係真嘅。如果攻擊者控制咗個域名，一張釣魚網站上面嘅有效簽章完全有可能；憑證只係做緊佢設計上要做嘅嘢。

呢個就係點解 CA/Browser Forum Baseline Requirements 用咁多篇幅講 CA 必須驗證同記錄啲乜，亦係點解會有 Certificate Transparency：單靠簽章分辨唔到合法簽發同錯誤簽發。簽章係關於某一刻、某個名對某條鑰嘅綁定嘅陳述；周邊生態——審計、CT 日誌、吊銷、瀏覽器介面——先至將呢個陳述變成用戶可以據此行動嘅嘢。

一個有用嘅比喻：文件上嘅公證簽名證明簽署人出現過並簽咗，唔證明文件內容係真。公證人唔會幫你讀合約睇啱唔啱，佢只確認身份。CA 更接近公證人多過保險公司。簽章係程序嘅證據，唔係結果嘅保證。

所以當你睇一張憑證，要問兩個分開嘅問題。第一：簽章驗證得過嗎？憑證鏈建構到受信任嘅根嗎？呢個係密碼學問題。第二：CA 實際上查咗啲乜？嗰個檢查有冇覆蓋我關心嘅風險？呢個係政策問題。將兩者混淆，就係人哋過份信任掛鎖圖示嘅原因。

## Key Takeaway

A certificate signature is evidence that a CA followed a procedure at a point in time, not a guarantee about the key holder's future behaviour or the truth of what they serve.

## Related Concepts
- CA/Browser Forum Baseline Requirements
- Certificate Transparency

## Diagram
```mermaid
flowchart TD
    A[CA signing key] --> B[Signature over TBS block]
    B --> C[Name to key binding]
    C --> D[Cryptographic proof only]
    D --> E[No claim about intent]
    D --> F[No claim about behaviour]
    D --> G[No claim about content]
    E --> H[Ecosystem audits CT revocation UI]
    F --> H
    G --> H
```
