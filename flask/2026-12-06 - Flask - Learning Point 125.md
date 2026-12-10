---
title: "2026-12-06 - Flask - Learning Point 125"
tags:
  - learning
  - flask
created: 2026-12-06
---

# Encoding and Decoding: How Flask Decides What Text Means

## English

Every string that travels over HTTP is really bytes, and Flask has to guess how to turn those bytes into Python text before your view sees them. Werkzeug, the library underneath Flask, decodes incoming URL paths and query strings using UTF-8 by default, and it decodes request bodies according to the charset declared in the Content-Type header. If a browser sends a form post with Content-Type: application/x-www-form-urlencoded and no charset parameter, the modern default is UTF-8, but old clients sometimes assume ISO-8859-1, and a single mismatched assumption turns an accented character into mojibake. The practical lesson is that you should never assume request.form values are 'just strings'; they are the product of a decoding decision someone else made.

A concrete example: a user submits the name 'Zoë' in a form. UTF-8 encodes ë as the two bytes 0xC3 0xAB. If the server decodes those bytes as Latin-1, it sees two characters: Ã and «. Your database now stores garbage, and the bug only appears for users whose names contain non-ASCII characters. The reverse also happens: if you write response text and forget to declare charset=utf-8 in the Content-Type header, the browser may guess wrong. Flask's jsonify and most template responses set UTF-8 explicitly, so JSON and HTML usually behave, but custom Response objects built from raw bytes are where problems hide.

On the outgoing side, Flask's Response object holds a string internally and encodes it to bytes when it is written down the WSGI socket. The encoding is chosen from the response's charset, defaulting to UTF-8. If you build a Response with a bytes body directly, Flask trusts you and does not re-encode. This is why mixing str and bytes carelessly in a streaming response (a generator that yields str in one place and bytes in another) can raise a TypeError at a surprising moment, often after headers have already been sent.

For files, the same logic applies but with more moving parts. send_file and send_from_directory look at the filename extension to set a Content-Type, but the charset parameter is only added for text types. Sending a CSV as text/csv without charset=utf-8 tells the browser to guess, and Excel on Windows famously guesses wrong, mangling non-ASCII data. A robust fix is to prepend a UTF-8 byte-order mark to the CSV body or to set the Content-Type explicitly with charset=utf-8 in the response.

The deeper principle is that encoding is a contract between three parties: the client that produced bytes, the server that interprets them, and the client that consumes the response. Flask gives you tools to control the contract, but it cannot enforce it for you. When a bug smells like 'the data looks fine in the database but wrong in the browser', suspect a charset mismatch in one of the three hops before you suspect your code.

## 中文

每一個經 HTTP 傳輸的字串，本質上都係位元組（bytes），而 Flask 必須先猜測點樣將嗰啲位元組轉做 Python 文字，你嘅 view 函式先至見得到。Flask 底下嘅 Werkzeug 預設用 UTF-8 解碼傳入嘅 URL 路徑同查詢字串，而 request body 就會根據 Content-Type 標頭所聲明嘅 charset 去解碼。如果瀏覽器送出一個 Content-Type 係 application/x-www-form-urlencoded 而且冇 charset 參數嘅表單 POST，現代預設係 UTF-8，但舊客戶端有時會假設係 ISO-8859-1，只要有一邊假設錯，一個帶重音嘅字元就會變成亂碼（mojibake）。實用嘅教訓係：你永遠唔應該假設 request.form 入面嘅值「只係字串」；佢哋係別人做咗一個解碼決定之後嘅產物。

具體例子：使用者喺表單提交名字「Zoë」。UTF-8 會將 ë 編碼成兩個位元組 0xC3 0xAB。如果伺服器用 Latin-1 解碼嗰兩個位元組，就會見到兩個字元：Ã 同 «。你嘅資料庫而家就儲存咗垃圾，而呢個 bug 只會喺名字含非 ASCII 字元嘅使用者身上出現。反方向亦會發生：如果你寫回應文字但忘記喺 Content-Type 標頭聲明 charset=utf-8，瀏覽器就可能猜錯。Flask 嘅 jsonify 同大部分模板回應都會明確設定 UTF-8，所以 JSON 同 HTML 通常冇事，但由原始位元組直接砌出嚟嘅自訂 Response 物件，就係問題匿藏嘅地方。

喺輸出方面，Flask 嘅 Response 物件內部儲存字串，寫落 WSGI socket 時才編碼成位元組。編碼方式由回應嘅 charset 決定，預設係 UTF-8。如果你直接用位元組 body 砌 Response，Flask 會信任你，唔會再編碼。呢個就係點解喺串流回應（一個 generator 一處 yield str、另一處 yield bytes）入面唔小心混合 str 同 bytes，會喺一個令人意外嘅時刻拋出 TypeError，而且通常係標頭已經送咗出去之後。

對於檔案，同樣邏輯適用，但涉及更多環節。send_file 同 send_from_directory 會睇檔案副檔名去設定 Content-Type，但 charset 參數只會喺文字類型先會加上。將 CSV 以 text/csv 送出而冇 charset=utf-8，就等於叫瀏覽器自己猜，而 Windows 上嘅 Excel 出名會猜錯，令非 ASCII 資料變亂碼。穩健嘅做法係喺 CSV body 前面加一個 UTF-8 byte-order mark，或者喺回應度明確設定 Content-Type 帶 charset=utf-8。

更深層嘅原則係：編碼係三方之間嘅契約——產生位元組嘅客戶端、解讀位元組嘅伺服器、消費回應嘅客戶端。Flask 提供工具俾你控制呢個契約，但佢唔會幫你強制執行。當一個 bug 嘅氣味係「資料喺資料庫睇落冇事，但喺瀏覽器就錯」，喺懷疑自己嘅程式碼之前，先懷疑三個環節之中邊一個嘅 charset 唔匹配。

## Key Takeaway

Encoding is a three-party contract between client, server, and consumer; when data looks wrong only after crossing a boundary, suspect a charset mismatch before suspecting your logic.

## Related Concepts
- Content-Type as a contract
- Mojibake and byte-order marks

## Diagram
```mermaid
flowchart TD
    A[HTTP request bytes arrive] --> B[Werkzeug reads Content Type header]
    B --> C[Decode body using declared charset]
    C --> D[Default to UTF-8 if no charset]
    D --> E[Request form values become Python text]
    E --> F[View builds response string]
    F --> G[Response encodes to bytes with charset]
    G --> H[Bytes written to WSGI socket]
```
