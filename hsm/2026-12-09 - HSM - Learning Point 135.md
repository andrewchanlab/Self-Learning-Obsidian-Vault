---
title: "2026-12-09 - HSM - Learning Point 135"
tags:
  - learning
  - hsm
created: 2026-12-09
---

# The HSM as a Cryptographic Witness That Cannot Lie But Can Be Misled

## English

There is a subtle but important distinction between an HSM being trustworthy and an HSM being correct. The device is trustworthy in the sense that it will faithfully execute the operations it is permitted to perform, and it will not reveal key material even under duress. But it is not omniscient. It only knows what you tell it. If you hand it a hash of a document, it will sign that hash without ever seeing the document. If you hand it a certificate signing request, it will sign the request without verifying that the subject name inside is the one you intended. The HSM is a witness to the act of signing, not to the meaning of what was signed.

This has real consequences. Consider a signing service where a web application accepts a PDF from a user, computes its SHA-256 digest, and asks the HSM to sign the digest with the organisation's document-signing key. The HSM will happily comply. But if the application has a bug that lets an attacker submit an arbitrary digest — say, the digest of a different document, or a digest that will later be interpreted as a certificate rather than a document — the HSM will sign that too, and the resulting signature will be cryptographically valid. The vault did its job perfectly. The system failed.

This is why the boundary between 'what the HSM verifies' and 'what the calling application must verify' needs to be drawn explicitly in every design. The HSM verifies: that the key exists, that the key's attributes permit this operation, that the mechanism is supported and correctly parameterised, that the session is authenticated, and that the input is well-formed for the algorithm. The application must verify: that the request came from an authorised user, that the content being signed is the content the user intended, that the key chosen is the right key for this purpose, and that the resulting signature will be consumed by a party that understands its meaning.

A useful analogy is a notary public. A notary will witness your signature and stamp the document, but the notary does not read the contract for you. If you sign a document you did not understand, the notarisation is still valid. The notary's stamp proves that you signed, not that the contract is fair. An HSM is a cryptographic notary with the same limitation, amplified by the fact that it cannot even see the document — only its digest.

Designing well around this limitation means pushing validation as close to the HSM as possible. Some HSMs support policy that restricts which keys may be used with which mechanisms, or that requires certain attributes on the input. Some support 'wrapping' operations that only unwrap keys of a particular type. But no HSM can tell you whether the digest you just handed it corresponds to a document you actually wanted to sign. That judgment lives entirely in the application, and it is where most real-world signing vulnerabilities are found.

## 中文

「HSM 值得信賴」與「HSM 正確無誤」之間，有一個微妙但重要的分別。裝置值得信賴，意思是它會忠實執行它被允許執行的操作，即使面對脅迫也不會洩漏密鑰材料。但它並非全知。它只知道你告訴它的東西。你若交給它一份文件的雜湊值，它會簽署那個雜湊值，卻從未見過那份文件。你若交給它一份憑證簽署請求，它會簽署該請求，卻不會核實請求內的主體名稱是否就是你想要的那個。HSM 是「簽署這個動作」的見證人，而不是「所簽內容之意義」的見證人。

這有實質後果。設想一個簽署服務：網頁應用程式接收使用者上傳的 PDF，計算其 SHA-256 摘要，然後要求 HSM 用機構的文件簽署密鑰簽署該摘要。HSM 會欣然照做。但如果應用程式有漏洞，讓攻擊者可以提交任意摘要——例如另一份文件的摘要，或者一個日後會被解讀成憑證而非文件的摘要——HSM 也會照簽，而產生的簽名在密碼學上完全有效。保險庫完美地完成了它的工作。系統卻失敗了。

這就是為何在每個設計裡，都必須明確劃出「HSM 核實甚麼」與「呼叫端應用程式必須核實甚麼」之間的界線。HSM 核實的是：密鑰存在、密鑰屬性允許此操作、機制受支援且參數正確、工作階段已通過認證、輸入對該演算法而言格式正確。應用程式必須核實的是：請求來自獲授權的使用者、被簽署的內容就是使用者想要的內容、所選密鑰是為此用途而設的正確密鑰、產生的簽名會被一個理解其意義的對方所使用。

一個有用的比喻是公證人。公證人會見證你簽名並在文件上蓋章，但公證人不會替你閱讀合約。你若簽了一份自己不明白的文件，公證依然有效。公證人的印章證明的是「你簽了」，而不是「合約公平」。HSM 就是一個密碼學公證人，限制相同，而且更甚——它甚至看不到文件，只看得到摘要。

要妥善應對這個限制，就要把驗證盡量推近 HSM。有些 HSM 支援政策，限制哪些密鑰可與哪些機制配對，或要求輸入具備某些屬性。有些支援「包裝」操作，只解包某一類型的密鑰。但沒有任何 HSM 能告訴你，你剛交給它的摘要是否對應一份你真的想簽的文件。那個判斷完全存在於應用程式之中，而現實世界裡大多數簽署漏洞，正是在那裡被發現的。

## Key Takeaway

An HSM faithfully signs whatever well-formed digest you give it, so the security of a signing system depends on application-side validation, not on the vault's integrity alone.

## Related Concepts
- Non-Repudiation and the HSM as an Unimpeachable Signer
- What the Vault Cannot Know

## Diagram
```mermaid
flowchart TD
    A[User submits document] --> B[App computes digest]
    B --> C[App sends digest to HSM]
    C --> D[HSM checks key attributes]
    D --> E[HSM checks mechanism and session]
    E --> F[HSM signs digest]
    F --> G[App returns signature]
    C --> H[App must verify intent and origin]
    H --> G
```
