---
title: "2026-11-23 - Certificate Signing - Learning Point 81"
tags:
  - learning
  - cert-signing
created: 2026-11-23
---

# The Signature Is Not a Seal on the Certificate: Why Editing the File Breaks Nothing and Everything

## English

A signed certificate looks like a sealed envelope, so it is natural to assume that changing a single byte of the file would visibly break the seal. It does — but not in the way most people expect. The signature covers only the TBS (to-be-signed) portion of the certificate: the serial number, issuer, validity, subject, public key, and extensions, all encoded in DER. The signature itself and the outer algorithm identifier sit outside that blob. So if you open a PEM file in a text editor and change a character in the base64, you have not tampered with the signed data — you have corrupted the encoding, and the parser will usually refuse to load the file at all before any signature check happens.

The interesting case is when you re-encode rather than edit. Convert a PEM certificate to DER, then back to PEM, and the bytes round-trip exactly, because DER is canonical: one and only one valid encoding exists for a given structure. That is why ASN.1 DER is used for certificates rather than a looser format like JSON — the signer and the verifier must agree on bytes, not on meaning. A JSON object with keys reordered is semantically identical but byte-different; a DER structure cannot have that ambiguity.

Where this gets subtle is that the signature is computed over the DER bytes of the TBS, not over the logical fields. If you re-encode a certificate using a different ASN.1 encoder that produces a non-canonical but still parseable output — for example, using a different length encoding for a field — the signature will fail even though every field reads the same. This is why tools that 'normalise' certificates are dangerous: they can silently invalidate signatures by re-serialising.

A practical consequence: when debugging a signature failure, the first question is never 'is the data wrong?' but 'are the bytes the signer hashed the same bytes I am hashing?' Check the encoding, check whether you are hashing the TBS or the whole certificate, and check whether the outer and inner algorithm identifiers agree. A signature failure is almost always a byte-level disagreement, not a semantic one.

## 中文

一張已簽署的憑證看起來像一個封了口的信封，所以很自然會以為改動檔案裡任何一個位元組，就會像撕開封條一樣明顯地破壞簽章。確實會壞，但不是大多數人想像的那樣。簽章只覆蓋憑證的 TBS（to-be-signed，待簽署部分）：序號、簽發者、有效期、主體、公鑰、擴充欄位，全部以 DER 編碼。簽章本身和外層的演算法識別碼則在這個區塊之外。所以如果你用文字編輯器打開 PEM 檔，改掉 base64 裡的一個字元，你並沒有篡改被簽署的資料——你只是破壞了編碼，解析器通常會在進行任何簽章檢查之前就拒絕載入這個檔案。

真正有趣的情況是「重新編碼」而不是「編輯」。把 PEM 憑證轉成 DER，再轉回 PEM，位元組會完全往返一致，因為 DER 是正規化的（canonical）：同一個結構只存在唯一一種合法編碼。這就是為什麼憑證用 ASN.1 DER 而不是像 JSON 這種較寬鬆的格式——簽署者和驗證者必須對「位元組」達成一致，而不是對「意義」達成一致。一個 JSON 物件把鍵的順序調換，語意相同但位元組不同；DER 結構則不會有這種歧義。

微妙之處在於：簽章是對 TBS 的 DER 位元組計算的，不是對邏輯欄位。如果你用另一個 ASN.1 編碼器重新編碼憑證，產生了非正規化但仍可解析的輸出——例如某個欄位用了不同的長度編碼方式——即使每個欄位讀起來都一樣，簽章也會驗證失敗。這就是為什麼那些會「正規化」憑證的工具很危險：它們可能在不知不覺間因為重新序列化而使簽章失效。

實務上的推論：除錯簽章失敗時，第一個問題永遠不是「資料錯了嗎？」，而是「簽署者所雜湊的位元組，和我現在雜湊的位元組是同一個嗎？」檢查編碼、檢查你雜湊的是 TBS 還是整張憑證、檢查外層與內層演算法識別碼是否一致。簽章失敗幾乎總是位元組層面的不一致，而不是語意層面的問題。

## Key Takeaway

A certificate signature protects the DER bytes of the TBS, not the meaning of the fields — so re-encoding can break verification without changing anything you can read.

## Related Concepts
- ASN.1 DER canonical encoding
- TBS certificate structure

## Diagram
```mermaid
flowchart TD
    A[PEM certificate file] --> B[Decode base64 to DER]
    B --> C[Parse DER structure]
    C --> D[Extract TBS blob]
    D --> E[Hash TBS bytes]
    E --> F[Verify with signature and public key]
    C --> G[Edit or reencode bytes]
    G --> H[Signature check fails]
    F --> H
```
