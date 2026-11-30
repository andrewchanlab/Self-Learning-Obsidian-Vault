---
title: "2026-12-01 - Flask - Learning Point 99"
tags:
  - learning
  - flask
created: 2026-12-01
---

# The Request Body Is a Stream You Can Only Drink Once

## English

In Flask, request.form, request.json, and request.get_data() all look like ordinary attributes, but underneath they share a single input stream. Werkzeug reads the raw bytes from the WSGI environ's wsgi.input, optionally caches them, and then parses them into form fields or JSON. The consequence is subtle: if you call request.get_data() first, then request.form, the form parsing still works because Werkzeug caches the body by default — but if you stream the body with request.stream, you consume it and later parsers see nothing. The rule to internalize: the body is a one-shot resource, and Flask's convenience attributes are views onto it that may or may not have already been materialised.

Content-Type decides which parser runs. application/x-www-form-urlencoded and multipart/form-data feed request.form; application/json feeds request.get_json(). If a client sends JSON but forgets the header, request.json raises a 415 Unsupported Media Type (or returns None depending on how you call it), and request.form is empty. This is one of the most common silent bugs: the endpoint looks correct, the client swears it sent JSON, and the body arrives empty because the Content-Type was text/plain. When debugging, always log request.content_type and request.content_length before you log the parsed values.

Size limits are enforced by MAX_CONTENT_LENGTH, a config key measured in bytes. If the incoming body exceeds it, Werkzeug raises a 413 Request Entity Too Large before your view ever runs. This is a defence, not a convenience: without it, a malicious client can stream gigabytes into memory. But it interacts badly with streaming — if you plan to accept a large upload and process it in chunks via request.stream, a MAX_CONTENT_LENGTH that is too small will reject it up front, and one that is too large lets a bad actor exhaust memory. The correct pattern for large uploads is to set a generous limit and stream to disk or object storage yourself, never to call request.get_data() on untrusted input.

There is also an ordering question with hooks. A before_request handler that calls request.get_json() consumes and caches the body; a later view calling request.get_json() gets the cache, which is fine. But a before_request that calls request.stream.read() does not populate that cache, and the view sees an empty body. If you need raw access in a hook (say, for signature verification of a webhook), read once with get_data(cache=True) and let the view read the cached copy. Signature checks, HMAC validation, and request logging all depend on this detail.

## 中文

在 Flask 裡，request.form、request.json、request.get_data() 看起來像普通屬性，但底層它們共用同一條輸入串流。Werkzeug 從 WSGI environ 的 wsgi.input 讀取原始位元組，視情況快取，再解析成表單欄位或 JSON。後果很微妙：如果你先呼叫 request.get_data() 再呼叫 request.form，表單解析通常還是會成功，因為 Werkzeug 預設會快取 body；但如果你用 request.stream 串流讀取，就把它喝掉了，之後的解析器什麼都看不到。要內化的規則是：body 是一次性資源，Flask 那些方便的屬性只是它的「視圖」，而且不保證還沒被實體化。

Content-Type 決定哪個解析器上場。application/x-www-form-urlencoded 與 multipart/form-data 餵給 request.form；application/json 餵給 request.get_json()。若客戶端送 JSON 卻忘了帶標頭，request.json 會拋 415 Unsupported Media Type（或依你呼叫方式回傳 None），而 request.form 是空的。這是最常見的靜默 bug 之一：端點看起來正確、客戶端信誓旦旦說送了 JSON，body 卻是空的，因為 Content-Type 是 text/plain。除錯時，永遠先記錄 request.content_type 與 request.content_length，再去記錄解析後的值。

大小限制由 MAX_CONTENT_LENGTH 執行，單位是位元組。若進來的 body 超過，Werkzeug 會在你的 view 執行前就拋 413 Request Entity Too Large。這是防禦，不是便利：沒有它，惡意客戶端可以把數 GB 灌進記憶體。但它跟串流會互相拉扯——若你打算接受大檔案上傳並用 request.stream 分塊處理，MAX_CONTENT_LENGTH 設太小會直接拒絕，設太大又讓壞人耗盡記憶體。大檔案上傳的正確做法是：設一個寬鬆的上限，然後自己串流寫到磁碟或物件儲存，絕不要對不可信輸入呼叫 request.get_data()。

還有一個跟鉤子有關的順序問題。before_request 裡呼叫 request.get_json() 會消耗並快取 body，之後 view 再呼叫會拿到快取，沒問題。但 before_request 若呼叫 request.stream.read()，不會填充那份快取，view 看到的就是空 body。如果你需要在鉤子裡取得原始資料（例如驗證 webhook 簽章），用 get_data(cache=True) 讀一次，讓 view 讀快取的那份。簽章驗證、HMAC 校驗、請求日誌，全都依賴這個細節。

## Key Takeaway

Treat the request body as a one-shot stream whose interpretation depends on Content-Type, and read it once with caching if multiple layers need it.

## Related Concepts
- MAX_CONTENT_LENGTH
- request.get_json

## Diagram
```mermaid
flowchart TD
    A[Client sends request body] --> B[Werkzeug reads wsgi.input stream]
    B --> C[Cache raw bytes by default]
    C --> D[Check Content-Type header]
    D --> E[Form parser for urlencoded or multipart]
    D --> F[JSON parser for application json]
    D --> G[No parser for text plain]
    C --> H[request stream consumes one shot]
    H --> I[Later parsers see empty body]
    E --> I
    F --> I
    G --> I
```
