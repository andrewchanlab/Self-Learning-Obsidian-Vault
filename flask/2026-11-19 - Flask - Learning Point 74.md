---
title: "2026-11-19 - Flask - Learning Point 74"
tags:
  - learning
  - flask
created: 2026-11-19
---

# Request Body Parsing Order and the Silent Empty request.form

## English

One of the most confusing bugs in Flask is reading `request.form` and getting an empty `ImmutableMultiDict` even though the browser clearly sent data. The root cause is almost always that the request body was consumed or was never parsed as form data in the first place. Werkzeug parses the body lazily: the first access to `request.form`, `request.files`, `request.json`, or `request.get_data()` triggers reading from the input stream, and depending on the content type, only one of these views will be populated. If the client sent `Content-Type: application/json`, then `request.form` stays empty and `request.json` holds the payload. If the client sent `multipart/form-data`, then `request.form` and `request.files` both get filled. If the client sent `application/x-www-form-urlencoded`, only `request.form` gets filled. Accessing the wrong one is not an error — it just returns an empty mapping, which is why this bug is so quiet.

The second trap is calling `request.get_data()` before touching `request.form`. `get_data()` reads the raw stream and caches it, but by default it does not also parse it into form fields. Calling `get_data()` first does not prevent later form parsing: Werkzeug caches the raw bytes and the form parser honours that cache, so `request.form` and `request.files` still populate. The practical difference is only that `get_data()` returns raw bytes and, by default (`parse_form_data=False`), does not itself populate the form fields. The safest habit is: decide up front which parser you want (form, JSON, or raw bytes), and touch only that one. If you genuinely need both raw bytes and parsed fields — for example to verify a webhook signature — call `request.get_data()` first, then parse the cached bytes yourself, rather than relying on Werkzeug to do both.

The third trap is size limits. Werkzeug enforces `MAX_CONTENT_LENGTH` (set via `app.config['MAX_CONTENT_LENGTH']`) by refusing to read beyond that many bytes, and raises `RequestEntityTooLarge` (HTTP 413) when the client exceeds it. If you forget to set it, an attacker can stream gigabytes into memory and your worker dies. But if you set it too aggressively, legitimate file uploads fail with a 413 that looks like a client error even though it is really a server policy. The right move is to set a sane default (a few megabytes for JSON APIs, tens of megabytes for upload endpoints) and, where a route needs more, override it per request. Flask 3.1 lets you do that through `Request.max_content_length` in addition to the `MAX_CONTENT_LENGTH` config — but note the limit is consulted when the body is read, so simply assigning `request.max_content_length` inside a `before_request` hook is not a reliable way to enforce it.

A concrete example: a login form that works in the browser but fails in curl. The browser sends `application/x-www-form-urlencoded`, so `request.form['username']` works. The curl test sends `-d '{"username":"a"}'` without `-H 'Content-Type: application/json'`, so curl defaults to form encoding and the body is the literal string `{"username":"a"}`, which parses as a single key with no value. The handler looks for `username` and finds nothing. The fix is not in the Flask code — it is in the test request. This is why debugging request bodies always starts with logging `request.content_type` and `request.get_data(as_text=True)[:200]` before anything else.

The mental model that saves you: the request body is a one-shot stream wrapped in a lazy parser. Werkzeug tries to make it feel like a dict, but it is not — it is a parser you trigger, and the trigger depends on the declared content type. Treat content type as part of the contract, validate it explicitly with `request.is_json` or by checking `request.mimetype`, and reject requests that do not match what the route expects. That one check prevents most of the silent-empty-dict bugs people spend hours on.

## 中文

Flask 裡最令人困惑的 bug 之一，就是讀 `request.form` 卻拿到空的 `ImmutableMultiDict`，明明瀏覽器送了資料過來。根本原因幾乎總是：請求 body 要麼已被消耗掉，要麼從一開始就沒被當成表單資料解析。Werkzeug 採延遲解析：第一次存取 `request.form`、`request.files`、`request.json` 或 `request.get_data()` 時，才會從輸入串流讀取；而且視 content type 而定，只有其中一種檢視會被填滿。若客戶端送的是 `Content-Type: application/json`，那 `request.form` 會保持空白，資料在 `request.json`。若送的是 `multipart/form-data`，`request.form` 與 `request.files` 都會被填。若送的是 `application/x-www-form-urlencoded`，只有 `request.form` 有內容。存取錯的那一個不會報錯——它只會回傳空 mapping，這就是這個 bug 如此安靜的原因。

第二個陷阱，是在碰 `request.form` 之前先呼叫了 `request.get_data()`。`get_data()` 會讀取原始串流並快取，但預設不會順便解析成表單欄位。先呼叫 `get_data()` 並不會妨礙之後的表單解析：Werkzeug 會快取原始位元組，而表單解析器會沿用那份快取，所以 `request.form` 與 `request.files` 仍然會被填滿。實際的差別只是 `get_data()` 回傳原始位元組，而且預設（`parse_form_data=False`）不會自己去填表單欄位。最安全的習慣是：先決定你要哪一種解析器（form、JSON 或原始位元組），然後只碰那一種。若你真的同時需要原始位元組與解析後的欄位——例如要驗證 webhook 簽章——請先呼叫 `request.get_data()`，再自己解析快取的位元組，而不是指望 Werkzeug 兩件事都幫你做。

第三個陷阱是大小限制。Werkzeug 透過 `app.config['MAX_CONTENT_LENGTH']` 強制執行上限，超過就不讀，並在客戶端超出時拋出 `RequestEntityTooLarge`（HTTP 413）。若你忘了設，攻擊者可以串流數 GB 進記憶體，你的 worker 就掛了。但若設得太緊，合法的檔案上傳會以 413 失敗，看起來像客戶端錯誤，其實是伺服器政策。正確做法是設一個合理的預設值（JSON API 幾 MB，上傳端點幾十 MB），而需要更大值的路由則逐請求覆寫。Flask 3.1 除了 `MAX_CONTENT_LENGTH` 設定之外，還提供 `Request.max_content_length` 供逐請求設定——但要注意這個上限是在讀取 body 時才被檢查，所以光是在 `before_request` hook 裡賦值 `request.max_content_length` 並不是可靠的執行方式。

具體例子：一個登入表單在瀏覽器能用，用 curl 卻失敗。瀏覽器送 `application/x-www-form-urlencoded`，所以 `request.form['username']` 拿得到。curl 測試用 `-d '{"username":"a"}'` 卻沒加 `-H 'Content-Type: application/json'`，於是 curl 預設用表單編碼，body 就是字面字串 `{"username":"a"}`，解析成一個沒有值的 key。處理器找 `username` 找不到。修法不在 Flask 程式碼，而在測試請求本身。這就是為什麼除錯請求 body 永遠從記錄 `request.content_type` 與 `request.get_data(as_text=True)[:200]` 開始。

能救你的心智模型是：請求 body 是一個被惰性解析器包住的一次性串流。Werkzeug 讓它讀起來像 dict，但它不是——它是你觸發的解析器，而觸發方式取決於宣告的 content type。把 content type 當成契約的一部分，用 `request.is_json` 或檢查 `request.mimetype` 明確驗證，並拒絕不符合路由預期的請求。這一個檢查就能擋掉大多數讓人花好幾小時的「靜默空 dict」bug。

## Key Takeaway

The request body is a lazy one-shot parser, not a dict — validate the declared content type explicitly and touch only the view you intend to use.

## Related Concepts
- Werkzeug request parsing
- MAX_CONTENT_LENGTH and 413 handling

## Diagram
```mermaid
flowchart TD
    A[Client sends request] --> B[Check Content Type]
    B -->|json| C[request.json populated]
    B -->|form urlencoded| D[request.form populated]
    B -->|multipart| E[request.form and request.files populated]
    B -->|raw| F[request.get_data reads stream]
    C --> G[Wrong view returns empty]
    D --> G
    E --> G
    F --> H[Form stays empty if parsed wrong]
    G --> I[Silent empty result]
    H --> I
```
