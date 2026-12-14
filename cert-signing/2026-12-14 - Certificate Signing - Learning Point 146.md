---
title: "2026-12-14 - Certificate Signing - Learning Point 146"
tags:
  - learning
  - cert-signing
created: 2026-12-14
---

# What Survives a Signature: Mutable Envelope, Immutable Payload

## English

A signed certificate arrives at your client wrapped in several layers of packaging, and it is easy to confuse the packaging with the thing being protected. The signature covers the DER-encoded TBS bytes and nothing else. Everything around those bytes — the PEM armour, the Base64 line breaks, the file name, the comment headers, the order of certificates in a bundle, the transport that delivered them — is editable without breaking the math. You can convert a certificate from PEM to DER and back, re-wrap it in PKCS#12, paste it into a YAML file, and the signature still verifies, because the TBS bytes are unchanged.

This distinction matters more than it first appears. Consider what an attacker can do to a certificate in transit without touching the signature. They can strip the intermediate certificates from the bundle, leaving the leaf alone — the signature on the leaf is still valid, but the chain no longer builds, and the connection fails. They can reorder the certificates in the bundle, which some clients tolerate and others do not. They can add extra certificates, remove the trailing newline, change the file permissions, or rename the file from server.crt to something else. None of these break the signature; all of them can break the deployment.

The payload itself is also not entirely immutable in a useful sense. The signature commits to a specific encoding of the TBS — a specific DER serialisation with specific tag lengths, specific ordering of extensions, specific handling of optional fields. If you re-encode the certificate by parsing it and serialising it again with a different library, you may get a byte-different result even though the semantic content is identical, and the signature will no longer verify against the re-encoded bytes. This is why tools that 'normalise' certificates are dangerous: they can silently invalidate signatures by changing the exact bytes that were signed.

A useful rule of thumb: treat the signed certificate file as an opaque blob whose bytes you must preserve exactly. Do not open it in an editor that might change line endings. Do not copy-paste it through a system that might strip whitespace. Do not let a build pipeline re-serialise it. When you need to inspect it, use a tool that reads without rewriting — openssl x509 -in cert.pem -text -noout is the canonical example, because it prints the parsed fields without touching the file. When you need to change the packaging, do so in a way that preserves the DER bytes of the certificate itself.

This is also why the 'envelope versus payload' distinction is worth internalising. The certificate is a public document; its bytes are meant to be copied and distributed. But the copy you distribute must be byte-identical to the one the CA signed, or at least must contain a byte-identical TBS. Everything else — how it is served, how it is stored, how it is labelled — is your problem, not the CA's. The signature protects the payload. The envelope is yours to manage, and yours to get wrong.

## 中文

一張已簽署的憑證送到你客戶端時，外面包了好幾層包裝，很容易把包裝與被保護的東西混淆。簽章只覆蓋 DER 編碼的 TBS 位元組，僅此而已。那些位元組之外的一切——PEM 外殼、Base64 換行、檔名、註解標頭、憑證組合中的次序、傳送它們的傳輸方式——都可以編輯而不破壞數學。你可以把憑證由 PEM 轉成 DER 再轉回、重新包進 PKCS#12、貼進 YAML 檔，簽章依然驗證通過，因為 TBS 位元組沒有改變。

這個區別比乍看之下重要得多。想想攻擊者在不碰簽章的情況下，可以在傳輸途中對憑證做甚麼。他們可以把中繼憑證從組合中剝走，只留下 leaf——leaf 上的簽章依然有效，但鏈建不起來，連線失敗。他們可以重排組合中的憑證次序，有些客戶端容忍，有些不容忍。他們可以加入額外憑證、刪掉結尾換行、改檔案權限、把 server.crt 改名。這些都不會破壞簽章，但全部都可以破壞部署。

所謂「payload」本身，在實用意義上也不是完全不可變的。簽章承諾的是一份特定的 TBS 編碼——特定的 DER 序列化、特定的 tag 長度、特定的擴展次序、特定的可選欄位處理方式。如果你用另一個函式庫解析後再序列化，即使語意內容完全相同，位元組也可能不同，簽章就無法對重新編碼後的位元組驗證通過。這就是為甚麼「正規化」憑證的工具很危險：它們可能在不知不覺間改變了被簽署的確切位元組，令簽章失效。

一個實用的經驗法則：把已簽署的憑證檔視為不透明 blob，其位元組必須原封不動。不要用可能改換行符的編輯器打開它；不要讓會剝除空白的系統複製貼上它；不要讓建置流程重新序列化它。需要檢查時，用只讀不改寫的工具——openssl x509 -in cert.pem -text -noout 就是經典例子，它印出解析後的欄位而不碰檔案。需要改包裝時，用保留憑證本身 DER 位元組的方式去做。

這也是為甚麼「信封與內容」的區分值得內化。憑證是公開文件，它的位元組本來就是要被複製和分發的。但你分發的那份副本，必須與 CA 簽署的那份位元組相同，或至少包含位元組相同的 TBS。其餘一切——如何供應、如何儲存、如何標籤——是你自己的問題，不是 CA 的。簽章保護的是內容；信封由你管理，也由你出錯。

## Key Takeaway

The signature protects the TBS bytes; the PEM armour, bundle order, file name, and delivery are an editable envelope you are responsible for.

## Related Concepts
- PEM and DER Encodings
- Certificate Bundle Assembly

## Diagram
```mermaid
flowchart TD
    A[Signed Certificate Arrives] --> B[Envelope Layers]
    A --> C[TBS Payload Bytes]
    B --> D[PEM Armour Base64 File Name Bundle Order Transport]
    C --> E[Signature Covers DER TBS Only]
    D --> F[Editable Without Breaking Math]
    E --> G[Reencoding Changes Bytes Breaks Signature]
    F --> H[Deployment Can Still Break]
    G --> H
```
