---
title: "2026-11-24 - Certificate Signing - Learning Point 84"
tags:
  - learning
  - cert-signing
created: 2026-11-24
---

# What Happens to the Signature When the Certificate Is Re-Encoded

## English

A signed certificate is a byte string, and its signature is computed over one specific encoding of that byte string — the DER encoding of the TBS (to-be-signed) portion. DER is a canonical binary encoding: it has exactly one legal way to express a given structure, with definite lengths and a fixed ordering of fields. PEM, by contrast, is just that DER wrapped in Base64 with BEGIN/END header lines and line breaks every 64 characters. So when you convert a certificate from DER to PEM and back, or when a tool prints it with different whitespace, the underlying DER bytes are unchanged and the signature still verifies. The signature is over the DER, not over the text file you happen to be looking at.

The interesting case is when the encoding is not canonical. Historically, some CAs produced certificates using BER (the looser, non-canonical predecessor of DER), where the same value could be encoded in more than one way — for example, a length could be expressed in short form or long form. This mattered enormously during the 2008 MD5 collision research and again during the 2012 Flame malware episode, where a forged certificate exploited the gap between how a signature was computed and how a parser interpreted the bytes. Modern certificate profiles require DER precisely to close that gap: if there is only one legal encoding, then verifying the signature over the bytes you parsed is the same as verifying it over the bytes that were signed.

Practically, this means you can strip and re-add PEM headers, change line endings, copy the Base64 into a different file, or paste it into a different tool, and nothing about the signature changes. What does break verification is any change to the DER content itself: flipping a bit in the serial number, altering a validity date, or reordering a field. The signature is a checksum with a secret, and it is a checksum over the DER structure, not over the pretty-printed output.

A useful mental model: think of the DER as the actual document and PEM as a photocopy with a decorative border. The signature is stamped on the document. The border can change freely; the ink on the document cannot. When debugging, always ask whether you are comparing DER bytes or rendered text — this is why tools like openssl asn1parse and openssl x509 -outform DER exist, and why comparing two certificates by their displayed text is a recipe for confusion.

## 中文

一張已簽署的憑證本質上是一串位元組，而它的簽名是對這串位元組的某一個特定編碼——也就是 TBS（to-be-signed，待簽署部分）的 DER 編碼——所計算出來的。DER 是一種正規化（canonical）的二進位編碼：同一個結構只有唯一一種合法表達方式，長度必須明確，欄位順序固定。相對地，PEM 只是把那段 DER 用 Base64 包起來，再加上 BEGIN/END 標頭行，並且每 64 個字元換行。所以當你把憑證從 DER 轉成 PEM 再轉回來，或者某個工具用不同的空白排版印出它，底層的 DER 位元組完全沒變，簽名依然可以驗證透過。簽名是蓋在 DER 上的，不是蓋在你眼前那個文字檔上的。

真正有趣的情況，是編碼不屬於正規形式的時候。歷史上有些 CA 用 BER（DER 較寬鬆的前身）產生憑證，同一個數值可以用多於一種方式編碼——例如長度可以用短格式或長格式表示。這在 2008 年 MD5 碰撞研究期間、以及 2012 年 Flame 惡意軟體事件中都變得極為關鍵：當時一張偽造憑證就是利用了「簽名計算時所依據的位元組」與「剖析器解讀時所依據的位元組」之間的落差。現代憑證設定檔（certificate profile）之所以強制要求 DER，正是為了堵住這個缺口：如果只有唯一一種合法編碼，那麼「對你剖析出來的位元組驗簽」就等於「對當初被簽署的位元組驗簽」。

在實務上，這代表你可以隨意拿掉再加回 PEM 標頭、改變換行字元、把 Base64 複製到另一個檔案，或貼進另一個工具，簽名都不會因此改變。真正會讓驗證失敗的，是 DER 內容本身被改動：序號翻了一個位元、有效日期被改、欄位順序被調換。簽名是一種帶有秘密的校驗碼，而它所校驗的是 DER 結構，不是排版漂亮後的輸出。

一個好用的心智模型：把 DER 想成真正的檔案，PEM 則像是加上了裝飾邊框的影印本。簽名是蓋在檔案上的。邊框可以隨便換，檔案上的墨跡不行。除錯時永遠先問自己：我現在比對的是 DER 位元組，還是渲染出來的文字？這就是為什麼會有 openssl asn1parse 和 openssl x509 -outform DER 這類工具，也是為什麼「用顯示出來的文字去比對兩張憑證」幾乎註定會讓人搞混。

## Key Takeaway

A certificate's signature covers the DER bytes of its TBS structure, not the PEM text — so re-encoding is harmless, but any change to the DER content is fatal.

## Related Concepts
- DER canonical encoding
- PEM Base64 wrapping

## Diagram
```mermaid
flowchart TD
    A[Certificate File PEM] --> B[Base64 Decode]
    B --> C[DER Bytes TBS]
    C --> D[Verify Signature Over DER]
    D --> E{Encoding Canonical}
    E --> F[DER One Legal Form]
    E --> G[BER Multiple Forms]
    F --> H[Signature Verifies]
    G --> I[Parser Gap Risk]
```
