---
title: "2026-12-04 - Certificate Signing - Learning Point 114"
tags:
  - learning
  - cert-signing
created: 2026-12-04
---

# Why the Certificate You Download Differs From the One the CA Signed

## English

When a CA signs a certificate, what it actually signs is a byte string called the TBS (to-be-signed) certificate: the version, serial number, issuer, validity, subject, public key, and extensions, DER-encoded in a fixed order. The signature is then computed over those exact bytes and appended to form the final Certificate structure. The critical point is that the signature covers the TBS bytes, not the file you later download. That file is almost always PEM: the DER bytes re-encoded as base64 with line breaks and BEGIN/END headers. Re-encoding does not change the underlying bytes, so the signature still verifies, but a diff of the two files will show differences everywhere.

More subtle is what happens when a certificate is re-issued or re-serialised. If a CA re-encodes a TBS with a different DER ordering (for example, a different SET OF ordering inside a distinguished name), the resulting bytes differ even though the logical fields look identical. A signature made over the original bytes will not verify against the re-encoded bytes. This is why tools like openssl asn1parse and openssl x509 -outform DER matter: they let you get back to the exact bytes the signature was computed over.

A second source of difference is the envelope. A certificate file may be a bare Certificate, a PKCS#7 bundle, or a PKCS#12 archive. The signature lives inside the Certificate structure; the envelope is just packaging. If you extract the certificate from a PKCS#12 and re-export it, you get the same TBS and the same signature, but the file around it is different.

A third source is chain assembly. The certificate the CA signed is one link; the file your server sends may include intermediates and roots. Comparing the served chain to the signed leaf is comparing apples to a fruit basket. The leaf's signature is unchanged; the extra certificates are separate signed objects.

Practically: when debugging, always reduce to the DER form of the exact certificate you care about, hash it, and compare that hash to the hash the CA published. If the hashes match, the signature is over the same bytes; if not, you are looking at a different object, not a broken signature.

## 中文

當憑證授權機構（CA）簽署憑證時，它真正簽署的是一串稱為 TBS（to-be-signed，待簽署）憑證的位元組：版本、序號、簽發者、有效期間、主體、公開金鑰與擴充欄位，按固定順序以 DER 編碼。簽章就是對這些確切位元組計算，然後附加在後面，形成最終的 Certificate 結構。關鍵在於：簽章覆蓋的是 TBS 位元組，而不是你後來下載的檔案。那個檔案幾乎總是 PEM 格式：把 DER 位元組重新以 base64 編碼，加上換行與 BEGIN/END 標頭。重新編碼不會改變底層位元組，所以簽章仍然可以驗證，但你用 diff 比對兩個檔案，會發現處處不同。

更微妙的是憑證被重新簽發或重新序列化時會發生什麼。如果 CA 用不同的 DER 排序重新編碼 TBS（例如可辨別名稱內 SET OF 的排序不同），即使邏輯欄位看起來一模一樣，產生的位元組也不同。對原始位元組做的簽章，無法在重新編碼的位元組上驗證通過。這就是為什麼 openssl asn1parse 與 openssl x509 -outform DER 這類工具很重要：它們讓你回到簽章實際計算所依據的確切位元組。

第二個差異來源是信封。憑證檔案可能是單純的 Certificate、PKCS#7 捆綁包，或 PKCS#12 封存檔。簽章存在於 Certificate 結構內；信封只是包裝。如果你從 PKCS#12 取出憑證再匯出，你會得到相同的 TBS 與相同的簽章，但外面的檔案不同。

第三個來源是鏈的組裝。CA 簽署的憑證只是鏈中的一環；你的伺服器送出的檔案可能包含中繼憑證與根憑證。把送出的鏈與已簽署的葉憑證相比，就像拿蘋果比一籃水果。葉憑證的簽章不變；額外的憑證是各自獨立的已簽署物件。

實務上：除錯時永遠先把你關心的那張憑證還原成 DER 形式、計算雜湊，再與 CA 公布的雜湊比對。若雜湊相同，簽章就是對同一批位元組；若不同，你看到的是不同的物件，而不是壞掉的簽章。

## Key Takeaway

A signature is over DER TBS bytes, not over the PEM file you download; if a hash comparison fails, suspect a different object before suspecting a broken signature.

## Related Concepts
- DER encoding
- TBS certificate

## Diagram
```mermaid
flowchart TD
    A[TBS fields DER encoded] --> B[Signature over TBS bytes]
    B --> C[Certificate structure]
    C --> D[PEM base64 re-encode]
    C --> E[PKCS7 or PKCS12 envelope]
    C --> F[Chain assembly with intermediates]
    D --> G[Downloaded file differs but verifies]
    E --> G
    F --> H[Compare leaf to full chain]
    G --> H
```
