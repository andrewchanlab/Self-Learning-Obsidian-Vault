---
title: "2026-11-28 - Flask - Learning Point 105"
tags:
  - learning
  - flask
created: 2026-11-28
---

# Content-Type Is a Contract: Why Mislabelled Bodies Break Parsing Silently

## English

Every request body in HTTP carries a media type in its `Content-Type` header, and Flask (via Werkzeug) uses that header to decide how — or whether — to parse the body at all. Send a JSON payload with `Content-Type: text/plain` and `request.get_json()` will refuse it with a 415 Unsupported Media Type, even though the bytes are perfectly valid JSON. Send form-encoded data with no Content-Type and `request.form` will be empty, not because the data is missing but because Flask never looked. This is one of the most common "my request is empty" mysteries, and it is entirely a header problem.

The rules are simpler than they look. `request.form` is populated only when the Content-Type is `application/x-www-form-urlencoded` or `multipart/form-data`. `request.get_json()` requires `application/json` (or a `+json` suffix like `application/vnd.api+json`). `request.files` is populated only for multipart bodies. `request.data` holds the raw bytes for anything Flask did not parse — which is why reading `request.data` after `request.form` often gives you `b''`: the stream has already been consumed. This is the same "drink once" rule that applies to any stream, and it bites people who try to log the raw body after parsing.

A frequent real-world failure is a frontend library that sends `fetch(url, {body: JSON.stringify(x)})` without setting the header. Fetch does not add `Content-Type: application/json` for you; it defaults to `text/plain;charset=UTF-8` for string bodies. The server sees a valid JSON string, refuses to parse it, and the developer spends an hour debugging the payload instead of the header. The fix is one line: `headers: {'Content-Type': 'application/json'}`. Symmetrically, a client that sends `Content-Type: application/json` but a body of `a=1&b=2` will get a 400 from the JSON parser, because the bytes really are not JSON.

There is also a charset dimension. For `application/json`, RFC 8259 specifies UTF-8 and disallows a charset parameter (though many parsers tolerate it). For form bodies, the charset matters and browsers default to UTF-8. If you accept uploads from older clients, be aware that a body declared as `text/plain; charset=iso-8859-1` will be decoded according to that charset when you read it as text. Mislabelled charsets turn accented characters into mojibake, and the bug appears only for users typing non-ASCII.

A practical habit: when a request body looks empty, print `request.content_type`, `request.content_length`, and `request.mimetype` before touching the payload. Nine times out of ten the answer is in the header, not the body.

## 中文

HTTP 中每個請求主體都會在 `Content-Type` 標頭裡帶上一個媒體型別，而 Flask（經由 Werkzeug）就是靠這個標頭決定要不要剖析主體、以及怎樣剖析。用 `Content-Type: text/plain` 送一段 JSON，`request.get_json()` 會以 415 Unsupported Media Type 拒絕，即使位元組本身是完全合法的 JSON。相反，用表單編碼送資料但不設 Content-Type，`request.form` 會是空的——不是資料不見了，而是 Flask 根本沒去看。這是「我的請求為甚麼是空的」最常見的謎團之一，而它完全是標頭問題。

規則比表面看來簡單。只有當 Content-Type 是 `application/x-www-form-urlencoded` 或 `multipart/form-data` 時，`request.form` 才會被填充。`request.get_json()` 要求 `application/json`（或帶 `+json` 後綴的型別，例如 `application/vnd.api+json`）。`request.files` 只在 multipart 主體時才有內容。至於 Flask 沒有剖析的東西，原始位元組會留在 `request.data`——這就解釋了為何在讀過 `request.form` 之後再讀 `request.data` 常常得到 `b''`：串流已被消耗。這與任何串流「只能飲一次」的規則是同一件事，也常常絆倒那些想先剖析再記錄原始主體的人。

現實中常見的失敗，是前端程式庫這樣寫：`fetch(url, {body: JSON.stringify(x)})`，卻沒有設標頭。Fetch 不會替你加 `Content-Type: application/json`；字串主體預設是 `text/plain;charset=UTF-8`。伺服器見到一段合法 JSON 字串，卻拒絕剖析，開發者便花一小時查 payload 而不是查標頭。修正只需一行：`headers: {'Content-Type': 'application/json'}`。對稱地，客戶端若聲明 `application/json` 但主體是 `a=1&b=2`，JSON 剖析器會回 400，因為那些位元組真的不是 JSON。

還有一個字元集層面。對 `application/json`，RFC 8259 規定使用 UTF-8，並且不允許 charset 參數（雖然很多剖析器容忍它）。對表單主體，charset 有影響，瀏覽器預設 UTF-8。若你要接受舊客戶端的上載，要知道聲明為 `text/plain; charset=iso-8859-1` 的主體，在你以文字讀取時會按該字元集解碼。標錯字元集會把重音字元變成亂碼，而這個 bug 只會在使用者輸入非 ASCII 時出現。

一個實用習慣：當請求主體看起來是空的，先印出 `request.content_type`、`request.content_length` 和 `request.mimetype`，再碰 payload。十次有九次，答案在標頭而不在主體。

## Key Takeaway

Flask decides whether to parse a body based on Content-Type alone, so an empty request.form or a 415 is almost always a header problem, not a payload problem.

## Related Concepts
- RFC 8259 JSON encoding
- Werkzeug request parsing

## Diagram
```mermaid
flowchart TD
    A[Request body arrives] --> B[Read Content-Type header]
    B --> C{Media type}
    C --> D[application json]
    C --> E[form urlencoded or multipart]
    C --> F[text plain or missing]
    D --> G[get_json parses body]
    E --> H[form and files populated]
    F --> I[body left raw in data]
    G --> J[stream consumed once]
```
