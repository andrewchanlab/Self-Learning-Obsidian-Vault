---
title: "2026-11-22 - Certificate Signing - Learning Point 78"
tags:
  - learning
  - cert-signing
created: 2026-11-22
---

# The Certificate as a Signed Envelope: What Travels With the Signature and What Does Not

## English

When you look at a certificate file, it is tempting to think of the signature as a seal on the whole document. In reality, a certificate is a small structured record — a TBS (to-be-signed) block of fields, a signature algorithm identifier, and a signature value — packed into a wrapper so it can be parsed and transported. The signature covers only the TBS bytes. Everything else is framing: the DER length prefixes, the outer SEQUENCE, the algorithm identifier repeated outside the TBS, and the PEM armor with its BEGIN/END lines and base64 line breaks.

This distinction matters the moment you move a certificate between systems. If you re-encode a certificate from DER to PEM, or strip trailing whitespace, or re-wrap base64 lines at 64 characters, the signature still verifies because the signed bytes are unchanged. But if you accidentally reorder attributes inside the TBS, or drop an extension, or re-encode a UTF8String as a PrintableString, the signature breaks even though the certificate 'looks the same' to a human. The bytes, not the meaning, are what the signature commits to.

A concrete example: two certificates can carry the same subject name, same public key, same validity window, and yet be different certificates because one has a subjectAltName extension and the other does not. The signature is over the exact encoding, so any difference in the TBS — even a semantically irrelevant one like a different string type — produces a completely different hash and a different signature.

This is why tools like openssl x509 -in cert.pem -outform DER -out cert.der are considered safe transformations: they change the envelope, not the payload. But a tool that parses a certificate into an object model and re-serialises it can silently change the encoding. If you sign the re-serialised version, you get a different certificate. If you verify against the re-serialised version, the signature fails.

The mental model: a certificate is a signed envelope, and the signature only proves the contents of the envelope have not changed since signing. It says nothing about whether the envelope was delivered intact, whether the recipient read it correctly, or whether the same bytes were what the CA intended to sign. Those are separate questions, answered by different layers.

## 中文

當你望住一張憑證檔案，好容易會覺得簽章就係成份文件嘅火漆印。但實際上，憑證只係一個細小嘅結構化紀錄——一個 TBS（to-be-signed，待簽署）欄位區塊、一個簽章演算法識別碼，同一個簽章值——再包裝成一個外殼，方便解析同傳輸。簽章只覆蓋 TBS 嘅位元組。其他一切都係框架：DER 長度前綴、外層 SEQUENCE、喺 TBS 外面重複嘅演算法識別碼，仲有 PEM 裝甲連埋佢嘅 BEGIN/END 行同 base64 換行。

呢個區別喺你將憑證搬去第二個系統嗰陣就好重要。如果你將憑證由 DER 重新編碼做 PEM，或者剷走尾隨空白，或者將 base64 行重新摺做 64 字元，簽章依然驗證得過，因為簽署咗嘅位元組冇變。但如果你唔小心喺 TBS 入面調亂咗屬性次序、漏咗一個擴展、或者將 UTF8String 重新編碼做 PrintableString，簽章就會爆，即使張憑證喺人眼睇落「一模一樣」。簽章承諾嘅係位元組，唔係意義。

一個具體例子：兩張憑證可以有相同 subject 名、相同公鑰、相同有效期，但係依然係兩張唔同嘅憑證，因為一張有 subjectAltName 擴展，另一張冇。簽章係對住確切嘅編碼，所以 TBS 入面任何差異——即使係語意上無關嘅差異，例如唔同嘅字串類型——都會產生完全唔同嘅雜湊同完全唔同嘅簽章。

所以好似 openssl x509 -in cert.pem -outform DER -out cert.der 呢類工具被視為安全嘅轉換：佢哋改嘅係外殼，唔係內容。但一個將憑證解析做物件模型再重新序列化嘅工具，就可能靜靜雞改咗編碼。如果你簽署重新序列化嘅版本，你會得到一張唔同嘅憑證。如果你對住重新序列化嘅版本做驗證，簽章就會失敗。

心智模型係咁：憑證係一個簽署咗嘅信封，而簽章只證明信封入面嘅內容自簽署以來冇變過。佢冇講過信封有冇完整送達、收件人有冇正確解讀、又或者同一堆位元組係咪 CA 打算簽署嘅嘢。呢啲都係另一啲問題，由另一啲層次去回答。

## Key Takeaway

A certificate's signature covers only the exact TBS bytes, so any re-encoding that touches those bytes — even a semantically neutral one — breaks verification.

## Related Concepts
- DER encoding rules
- TBS certificate structure

## Diagram
```mermaid
flowchart TD
    A[Certificate File] --> B[Outer Wrapper Framing]
    A --> C[TBS Block Fields]
    A --> D[Signature Algorithm ID]
    A --> E[Signature Value]
    C --> F[Exact TBS Bytes]
    F --> G[Hash And Sign]
    G --> E
    B --> H[Envelope Only]
    H --> I[Safe Reencode PEM DER]
```
