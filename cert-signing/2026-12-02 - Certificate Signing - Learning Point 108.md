---
title: "2026-12-02 - Certificate Signing - Learning Point 108"
tags:
  - learning
  - cert-signing
created: 2026-12-02
---

# What the CA Signs and What It Leaves Unsigned: The TBS Boundary

## English

When a CA signs a certificate, it does not sign the whole file you download. It signs a structure called the TBS certificate — 'To Be Signed' — which is the outer certificate minus the signature algorithm field and the signature value itself. Everything inside the TBS block is frozen by the signature: the version, serial number, issuer name, validity dates, subject name, subject public key, and the extensions block. Everything outside it — the outer signatureAlgorithm identifier and the BIT STRING holding the signature — is the envelope that carries the proof. This boundary is why you can re-encode a certificate from DER to PEM, add whitespace, or copy it through a dozen systems, and the signature still verifies: those are transport-layer changes to the envelope, not edits to the signed bytes.

A concrete example makes the boundary visible. Run `openssl asn1parse -in cert.pem` and you will see the outer SEQUENCE containing three children: the TBS SEQUENCE, an AlgorithmIdentifier, and a BIT STRING. If you extract just the TBS bytes and hash them, you get a digest the CA computed before signing. If you hash the whole certificate file instead, you get a different value — and that is fine, because the signature was never over the whole file. Tools like `openssl x509 -pubkey` and `openssl verify` all reason about the TBS structure internally, which is why they can accept a certificate that has been reformatted but not one that has had a single byte of the subject name changed.

The practical consequence is subtle. A certificate can be perfectly signed and yet contain fields a verifier simply ignores — for example, an unrecognised extension marked non-critical. The signature guarantees the CA put those bytes there, but it does not guarantee the verifier will act on them. Conversely, a field the verifier does care about, like the subjectAltName, is protected by the signature only in the sense that the CA chose those bytes; whether the CA was authorised to bind that name is a policy question the math cannot answer.

This is why reading a certificate means reading two things: the signed payload (what the CA attested to) and the envelope (how the proof is carried). Confusing the two leads to strange bugs — like trying to verify a signature against a re-serialised JSON dump of the certificate, which will fail even though the certificate is valid, because the bytes being hashed are not the TBS bytes the CA signed. When something breaks, ask first: am I hashing the right bytes?

## 中文

當憑證授權機構（CA）簽署憑證時，它並不是簽署你下載的整個檔案。它簽署的是一個叫 TBS 憑證（To Be Signed，待簽署）的結構，也就是外層憑證減去簽章演算法欄位和簽章值本身。TBS 區塊內的一切都被簽章凍結：版本、序號、簽發者名稱、有效期限、主體名稱、主體公鑰，以及擴充欄位區塊。區塊外的一切——外層的 signatureAlgorithm 識別碼，以及裝著簽章的 BIT STRING——則是承載證明的信封。這條界線解釋了為何你可以把憑證從 DER 重新編碼成 PEM、加上空白，或讓它穿過十幾個系統，簽章依然驗證通過：那些都是對信封的傳輸層改動，而不是對被簽署位元組的編輯。

一個具體例子可以讓這條界線現形。執行 `openssl asn1parse -in cert.pem`，你會看到外層 SEQUENCE 包含三個子項：TBS SEQUENCE、一個 AlgorithmIdentifier，以及一個 BIT STRING。如果你只抽出 TBS 位元組並雜湊，你會得到 CA 在簽署前算出的摘要。如果你改為雜湊整個憑證檔案，你會得到不同的值——這沒問題，因為簽章從來就不是針對整個檔案。`openssl x509 -pubkey` 和 `openssl verify` 這類工具在內部都是針對 TBS 結構推理，所以它們能接受被重新格式化的憑證，卻不能接受主體名稱被改了一個位元組的憑證。

實務後果相當微妙。一張憑證可以簽得完美無瑕，卻包含驗證者根本忽略的欄位——例如一個標記為非關鍵的未知擴充。簽章保證那些位元組是 CA 放進去的，但它不保證驗證者會據此行動。反過來說，驗證者真正在意的欄位（例如 subjectAltName），受到簽章保護的意思僅限於「CA 選擇了那些位元組」；CA 是否有權綁定那個名稱，是數學無法回答的政策問題。

這就是為何讀憑證要讀兩件事：被簽署的內容（CA 背書了什麼）與信封（證明如何被承載）。混淆兩者會導致奇怪的錯誤——例如試圖拿憑證的 JSON 重新序列化輸出來驗證簽章，即使憑證有效也會失敗，因為被雜湊的位元組不是 CA 簽署的 TBS 位元組。出問題時，先問：我雜湊的是正確的位元組嗎？

## Key Takeaway

The CA signs the TBS bytes, not the file you download, so re-encoding is safe but editing any signed field is not.

## Related Concepts
- ASN.1 DER encoding
- openssl asn1parse

## Diagram
```mermaid
flowchart TD
    A[Certificate File] --> B[TBS Certificate]
    A --> C[Signature Algorithm Field]
    A --> D[Signature Value]
    B --> E[Version Serial Issuer Validity Subject Public Key Extensions]
    B --> F[Hash TBS Bytes]
    F --> G[CA Signs Digest]
    G --> D
    C --> H[Verifier Checks Signature]
```
