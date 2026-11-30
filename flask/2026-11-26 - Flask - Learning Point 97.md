---
title: "2026-11-26 - Flask - Learning Point 97"
tags:
  - learning
  - flask
created: 2026-11-26
---

# Why Flask Apps Fail at the Edges: Encoding, Content-Type, and the Byte Level

## English

Most Flask tutorials live at the level of Python strings and dicts, but the framework's real boundary is bytes. Every request arrives as a stream of bytes on a socket, and every response leaves as bytes. Between those two points, Flask and Werkzeug make a series of encoding decisions on your behalf — mostly correct, occasionally surprising. Knowing where those decisions happen is the difference between a working app and one that mangles a user's name into `???` when they sign up in Japanese.

The first decision is the request body's character encoding. If the client sends `Content-Type: application/json; charset=utf-8` (or just `application/json`, which per RFC 8259 is always UTF-8), `request.get_json()` will decode the bytes as UTF-8. If the client sends `Content-Type: application/x-www-form-urlencoded` without a charset, Werkzeug historically defaulted to UTF-8, which is correct for modern browsers but not for every legacy client. If you ever see mojibake in a form field, the first thing to check is not your database but `request.headers.get('Content-Type')` on the actual incoming request.

The second decision is the response encoding. When you return a Python string from a view, Flask encodes it as UTF-8 and sets `Content-Type: text/html; charset=utf-8` by default. When you return `jsonify(...)`, Flask sets the content type to `application/json`. Note that the default JSON provider uses `ensure_ascii=True`, so non-ASCII characters are emitted as `\uXXXX` escapes rather than raw UTF-8 bytes; set `app.json.ensure_ascii = False` if you want genuine UTF-8 output. When you return `send_file(...)`, Flask inspects the filename extension to guess a MIME type via Python's `mimetypes` module, which is convenient but sometimes wrong — a `.csv` file might be served as `text/csv` (fine) or `application/octet-stream` (less fine) depending on the platform. Passing an explicit `mimetype=` argument is always safer.

The third and most overlooked decision is the filename encoding for downloads. HTTP headers are historically ASCII-only; any non-ASCII filename must be encoded per RFC 5987 using `filename*=UTF-8''...` syntax. Werkzeug handles this for you when you pass `download_name=` to `send_file`, but only if you pass it as a string and let Werkzeug do the encoding. If you manually set `Content-Disposition` with a raw non-ASCII filename, you will get a header that some browsers interpret as garbage. The same applies to custom headers you invent: stick to ASCII, or encode explicitly.

A final habit worth building is to test with non-ASCII data on purpose. Register a user whose name contains an emoji, upload a file called `résumé.pdf`, submit a form with a Chinese character in a textarea, and see what lands in your database and what comes back out. Most encoding bugs are invisible until a real user hits them, at which point they are expensive to debug. A five-minute test with a few non-ASCII strings early in development is cheaper than a production incident later.

## 中文

大多數 Flask 教學都停留在 Python 字串和字典的層次，但這個框架真正的邊界是位元組（bytes）。每個請求都是從 socket 進來的一串位元組，每個回應也是以位元組送出去。在這兩點之間，Flask 和 Werkzeug 會代替你做一連串編碼決策——大多正確，偶爾令人意外。知道這些決策發生在哪裡，就是「程式能跑」和「日本使用者註冊時名字被變成 `???`」之間的差別。

第一個決策是請求 body 的字元編碼。如果客戶端送的是 `Content-Type: application/json; charset=utf-8`（或者只寫 `application/json`，依 RFC 8259 它永遠是 UTF-8），`request.get_json()` 就會把位元組當 UTF-8 解碼。如果客戶端送的是沒有 charset 的 `Content-Type: application/x-www-form-urlencoded`，Werkzeug 歷來預設用 UTF-8——對現代瀏覽器來說正確，但不是對每個舊客戶端都正確。如果你曾在表單欄位看到亂碼（mojibake），第一件要檢查的不是你的資料庫，而是實際送進來的那個請求上的 `request.headers.get('Content-Type')`。

第二個決策是回應的編碼。當你從 view 回傳 Python 字串，Flask 會把它編成 UTF-8，並預設加上 `Content-Type: text/html; charset=utf-8`。當你回傳 `jsonify(...)`，Flask 會將 content type 設為 `application/json`。要注意預設嘅 JSON provider 用緊 `ensure_ascii=True`，所以非 ASCII 字元會以 `\uXXXX` escape 形式輸出，而唔係原始 UTF-8 位元組；如果你想要真正嘅 UTF-8 輸出，設 `app.json.ensure_ascii = False`。當你回傳 `send_file(...)`，Flask 會看檔名副檔名，透過 Python 的 `mimetypes` 模組猜一個 MIME 型別——方便，但有時會猜錯。一個 `.csv` 檔可能被當成 `text/csv`（沒問題），也可能被當成 `application/octet-stream`（比較不妙），取決於平臺。明確傳 `mimetype=` 引數永遠比較安全。

第三個、也是最常被忽略的決策，是下載檔名的編碼。HTTP header 歷史上只允許 ASCII；任何非 ASCII 的檔名都必須依 RFC 5987 用 `filename*=UTF-8''...` 語法編碼。當你把 `download_name=` 傳給 `send_file` 時，Werkzeug 會幫你處理這件事，但前提是你傳的是字串、讓 Werkzeug 去做編碼。如果你自己手動設定 `Content-Disposition`、塞了原始的非 ASCII 檔名，你會得到一個被某些瀏覽器解讀成亂碼的 header。你自己發明的自訂 header 也一樣：要嘛只用 ASCII，要嘛明確編碼。

最後一個值得養成的習慣：刻意用非 ASCII 資料測試。註冊一個名字裡有 emoji 的使用者、上傳一個叫 `résumé.pdf` 的檔案、在 textarea 裡填一個中文字送出去，看看什麼進了資料庫、什麼又跑出來。大多數編碼 bug 在真實使用者撞上之前都是隱形的，而一旦撞上就很難除錯。在開發早期花五分鐘用幾個非 ASCII 字串測一測，比之後發生生產事故便宜得多。

## Key Takeaway

Flask's real boundary is bytes; explicitly controlling Content-Type, charset, and filename encoding prevents the encoding bugs that only appear with real international users.

## Related Concepts
- RFC 5987 filename encoding
- Python mimetypes and MIME guessing

## Diagram
```mermaid
flowchart TD
    A[Client bytes on socket] --> B[Request Content-Type charset]
    B --> C[Werkzeug decodes body to Python str]
    C --> D[View returns str dict or file]
    D --> E[Flask encodes response to UTF-8]
    E --> F[Content-Type header set]
    F --> G[Filename enco decision]
    G --> H[Bytes sent to client]
```
