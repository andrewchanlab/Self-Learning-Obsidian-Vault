---
title: "2026-12-09 - Certificate Signing - Learning Point 131"
tags:
  - learning
  - cert-signing
created: 2026-12-09
---

# Re-Encoding a Signed Certificate: Why PEM, DER, and Base64 All Verify the Same

## English

A signed certificate is a byte string, and the signature is computed over a specific byte string (the DER encoding of the TBS). This raises an obvious question: if I convert the certificate from DER to PEM, or wrap it in base64, or paste it into a YAML file, does the signature break? The answer is no, and understanding why is a good way to internalise the difference between the certificate's content and its container.

PEM is just DER, base64-encoded, with a header line (`-----BEGIN CERTIFICATE-----`), a footer line, and line breaks every 64 characters. Base64 is a reversible encoding: decode it and you get back exactly the same DER bytes. The signature is over those DER bytes, so PEM and DER are two representations of the same signed object. The same is true of the various ways a certificate is embedded in other formats — inside a PKCS#7 bundle, inside a PKCS#12 file, inside a JSON document as a base64 string, or inside a Kubernetes Secret. As long as the underlying DER bytes survive intact, the signature verifies. This is why `openssl x509 -in cert.pem -outform DER -out cert.der` and the reverse conversion are lossless round trips.

Where things go wrong is when the bytes are not preserved. Text editors that 'helpfully' convert line endings (CRLF vs LF), tools that strip trailing whitespace, copy-paste into a chat application that silently normalises Unicode, or a YAML parser that reflows a multi-line string — all of these can corrupt the base64 payload and produce a certificate that fails to parse or, worse, parses but fails to verify. A common symptom is 'unable to load certificate' from OpenSSL, or a signature verification failure that disappears as soon as you re-download the original file. The signature did not change; the bytes you fed the verifier did.

There is a deeper point here about canonicalisation. X.509 uses DER (Distinguished Encoding Rules) precisely because DER is canonical: for any given abstract value, there is exactly one valid DER encoding. If certificates were allowed to use BER (Basic Encoding Rules) with its optional and indefinite-length forms, the same logical certificate could have multiple byte representations, and a signature over one would not verify against another. DER removes that ambiguity by construction. This is also why re-signing a certificate — even with the same key and the same fields — produces different bytes: the serial number, validity times, and signature itself will differ, and the signature is over those new bytes, not the old ones.

So the practical rule is: convert formats freely, but treat the DER bytes as the source of truth. When debugging a signature failure, always start by hashing the file you actually fed to the verifier and comparing it to the file the CA issued. If the hashes differ, you have an encoding problem, not a cryptographic one.

## 中文

一張已簽名的憑證是一串位元組，而簽名是對某一串特定的位元組（TBS 的 DER 編碼）計算出來的。這就引出一個顯而易見的問題：如果我把憑證從 DER 轉成 PEM，或用 base64 包起來，或貼進 YAML 檔案，簽名會不會壞掉？答案是不會，而理解原因正是內化「憑證內容」與「憑證容器」之間差異的好方法。

PEM 其實就是 DER 經過 base64 編碼，加上一行開頭（`-----BEGIN CERTIFICATE-----`）、一行結尾，以及每 64 個字元換行。Base64 是可逆編碼：解碼後你會拿回完全相同的 DER 位元組。簽名是對那些 DER 位元組計算的，所以 PEM 與 DER 只是同一個已簽物件的兩種表示法。憑證被嵌進其他格式時也一樣 —— 放進 PKCS#7 捆包、放進 PKCS#12 檔案、以 base64 字串放進 JSON 文件，或放進 Kubernetes Secret。只要底層 DER 位元組完好無損，簽名就能驗證。這就是為什麼 `openssl x509 -in cert.pem -outform DER -out cert.der` 與反向轉換都是無損的來回轉換。

出問題的地方，就是位元組沒有被保留的時候。文字編輯器「好心」轉換行尾（CRLF 對 LF）、工具砍掉尾隨空白、貼進會默默正規化 Unicode 的聊天軟體，或 YAML 解析器重新折行多行字串 —— 這些都可能破壞 base64 內容，產生一張無法解析的憑證，或更糟：能解析但驗證失敗。常見症狀是 OpenSSL 報「unable to load certificate」，或簽名驗證失敗，但一重新下載原始檔案就消失。簽名沒變；變的是你餵給驗證者的位元組。

這裡有個關於正規化的更深層重點。X.509 採用 DER（Distinguished Encoding Rules，可辨識編碼規則），正是因為 DER 是正規的：對任何給定的抽象值，只有唯一一種合法的 DER 編碼。如果憑證允許使用 BER（Basic Encoding Rules，基本編碼規則）那種帶有選用欄位與不定長形式的編碼，同一張邏輯上的憑證就可能有多種位元組表示，對其中一種的簽名就無法對另一種驗證。DER 從結構上消除了這種歧義。這也是為什麼重新簽署一張憑證 —— 即使金鑰相同、欄位相同 —— 也會產生不同的位元組：序號、有效期間與簽名本身都會不同，而簽名是對那些新位元組計算的，不是舊的。

所以實務上的原則是：格式可以自由轉換，但要把 DER 位元組當作唯一真相來源。除錯簽名失敗時，永遠先雜湊你實際餵給驗證者的那個檔案，再與 CA 簽發的檔案比對。如果雜湊不同，你遇到的是編碼問題，不是密碼學問題。

## Key Takeaway

PEM, DER, and base64 are containers for the same signed bytes — the signature survives any lossless re-encoding, but breaks the moment the underlying DER bytes are altered.

## Related Concepts
- DER canonical encoding
- PEM encoding

## Diagram
```mermaid
flowchart TD
    A[Signed Certificate DER bytes] --> B[Signature over TBS DER]
    A --> C[Encode to Base64]
    C --> D[PEM with header and footer]
    A --> E[Embed in PKCS7 PKCS12 JSON Secret]
    D --> F[Decode back to identical DER]
    E --> F
    F --> G[Signature verifies]
    A --> H[Byte corruption CRLF stripping Unicode]
    H --> I[Fails to parse or verify]
```
