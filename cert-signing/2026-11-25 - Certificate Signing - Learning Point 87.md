---
title: "2026-11-25 - Certificate Signing - Learning Point 87"
tags:
  - learning
  - cert-signing
created: 2026-11-25
---

# The Signature Is Over Bytes, Not Meanings: Canonicalisation and the Fragility of Byte-Exactness

## English

A certificate signature is computed over a specific sequence of bytes — the DER encoding of the TBSCertificate structure — and verification only works if the verifier reconstructs exactly those bytes. This sounds trivial until you realise that the same logical certificate can be encoded in many ways. DER (Distinguished Encoding Rules) exists precisely to remove that freedom: it mandates definite-length encodings, a single ordering for SET OF elements, and minimal-length integers. A certificate whose serial number is encoded with a leading zero byte, or whose RDN sequence orders its attributes differently, is a different byte string even though it means the same thing to a human. The signature signs the bytes, not the meaning.

This has a practical consequence that surprises people: if you decode a certificate to PEM, edit some text *outside* the `-----BEGIN CERTIFICATE-----` / `-----END CERTIFICATE-----` encapsulation boundaries, and re-encode it, the signature still verifies — the underlying DER bytes are untouched. But if you decode to DER, parse it into a structure, and re-serialise it with a library that makes even one different choice (say, emitting a BOOLEAN as `0x01` instead of the DER-required `0xFF` for true, or reordering a SET OF), the signature breaks. The certificate is semantically identical and cryptographically invalid at the same time.

A concrete example: the `subjectAltName` extension contains a SEQUENCE of GeneralName entries. Note that DER's ordering requirement applies to `SET OF` values, not to `SEQUENCE OF` — so DER does *not* require the entries to be in the order the CA emitted them, and no library is expected to reorder them. What *does* break a signature is a change of bytes: a library that deduplicates entries, drops one, or re-encodes a name differently changes the TBS bytes and the signature fails with a cryptic error like `signature verify error` or `ASN1 encoding routines`. Nothing about the certificate's claims has changed; only its serialisation has.

Another example: the `validity` field uses UTCTime for dates before 2050 and GeneralizedTime after. If a tool re-encodes a 2049 expiry as GeneralizedTime, the bytes differ and the signature fails. The rule is not aesthetic; it is load-bearing. This is why the CA/Browser Forum and RFC 5280 are so prescriptive about encoding — not because ASN.1 enthusiasts love rules, but because every degree of freedom in encoding is a degree of freedom in what gets signed.

The practical lesson for anyone building or debugging PKI tooling is: treat the DER bytes of a certificate as the source of truth, and never round-trip through a parser that might normalise. When you verify a signature, you are not checking that the certificate 'says the right thing'; you are checking that a specific byte string was signed by a specific key. If your tooling cannot preserve byte-exactness, it cannot verify signatures reliably, and the failure will look like a cryptographic problem when it is really an encoding problem.

## 中文

憑證簽章是對一串特定的位元組——也就是 TBSCertificate 結構的 DER 編碼——進行計算，驗證時必須逐位元組重建出完全相同的內容才會成功。這聽起來很瑣碎，但同一個邏輯上的憑證可以有許多種編碼方式。DER（Distinguished Encoding Rules，可辨識編碼規則）存在的目的正是消除這種自由度：它強制使用確定長度編碼、規定 SET OF 元素的唯一排序、要求整數使用最短編碼。一個序號前面多了一個前導零位元組的憑證，或是一個 RDN 序列把屬性順序排得不一樣的憑證，都是不同的位元組串，即使對人類而言意思完全相同。簽章簽的是位元組，不是意義。

這帶來一個令人意外的實際後果：如果你把憑證解碼成 PEM、改動 `-----BEGIN CERTIFICATE-----`／`-----END CERTIFICATE-----` 封裝邊界*之外*的一些文字、再重新編碼，簽章依然有效——底層的 DER 位元組根本沒動。但如果你解碼成 DER、解析成結構、再用某個函式庫重新序列化，而該函式庫做出了哪怕一個不同的選擇（例如把 BOOLEAN 的 true 寫成 `0x01` 而不是 DER 要求的 `0xFF`，或重新排序 SET OF），簽章就會壞掉。此時憑證在語意上完全相同，在密碼學上卻同時無效。

具體例子：`subjectAltName` 擴充欄位內含一個 GeneralName 項目的 SEQUENCE。注意 DER 的排序要求是針對 `SET OF` 值，而不是 `SEQUENCE OF`——所以 DER **並不**要求這些項目維持 CA 當初發出的順序，也沒有函式庫被預期去重排它們。真正會破壞簽章的是*位元組*的改變：某個函式庫若去重項目、刪掉一項，或用不同方式重新編碼某個名稱，就會改動 TBS 位元組，簽章驗證會以 `signature verify error` 或 `ASN1 encoding routines` 這類晦澀的錯誤失敗。憑證所宣稱的內容一點都沒變，變的只是它的序列化方式。

另一個例子：`validity` 欄位在 2050 年之前使用 UTCTime，之後使用 GeneralizedTime。如果某個工具把 2049 年的到期日重新編碼成 GeneralizedTime，位元組就不同了，簽章隨之失敗。這條規則不是審美偏好，而是承重結構。這就是為何 CA/Browser Forum 與 RFC 5280 對編碼如此嚴格規定——不是因為 ASN.1 愛好者喜歡規矩，而是因為編碼上每一分自由度，就是「被簽署內容」的每一分自由度。

對於任何建置或除錯 PKI 工具的人，實際的教訓是：把憑證的 DER 位元組視為唯一真相來源，絕不要讓它經過一個可能會做正規化的解析器往返。當你驗證簽章時，你不是在檢查憑證「說得對不對」，而是在檢查某個特定金鑰是否簽過某個特定位元組串。如果你的工具無法保持位元組精確，它就無法可靠地驗證簽章，而失敗會看起來像密碼學問題，實際上卻是編碼問題。

## Key Takeaway

A certificate signature covers exact DER bytes, so any re-encoding that changes serialisation — even without changing meaning — silently invalidates verification.

## Related Concepts
- DER encoding rules
- TBSCertificate structure

## Diagram
```mermaid
flowchart TD
    A[Logical Certificate] --> B[DER Encoding Choices]
    B --> C[TBSCertificate Bytes]
    C --> D[Signature Over Bytes]
    D --> E[Verifier Reconstructs Bytes]
    E --> F{Bytes Match Exactly}
    F --> G[Signature Verifies]
    F --> H[Signature Fails]
```
