---
title: "2026-11-23 - Flask - Learning Point 87"
tags:
  - learning
  - flask
created: 2026-11-23
---

# Request Body Size Limits and the 413 You Never Expected

## English

Flask does not parse the request body until you ask for it. `request.form`, `request.json`, `request.files`, and `request.get_data()` each trigger reading from the WSGI input stream, and once read, the stream is consumed — a second access returns empty. This lazy parsing is efficient, but it also means size limits are enforced at different layers depending on which accessor you use. `MAX_CONTENT_LENGTH` is a Flask config key that, when set, makes Werkzeug reject any request whose `Content-Length` header exceeds the limit with a 413 Request Entity Too Large response before your view runs. It is the one global guardrail that applies uniformly.

Without `MAX_CONTENT_LENGTH`, Flask will happily read a multi-gigabyte upload into memory if your code calls `request.get_data()` or `request.files` without streaming. The default is `None`, meaning no limit. In production this is a denial-of-service vector: an attacker sends a large body and your worker process spends memory and time buffering it. Set a sensible limit in configuration — a few megabytes for JSON APIs, perhaps tens for file uploads — and remember it applies to the whole request, not per file. For large uploads, stream directly to disk using `request.stream` or Werkzeug's `FileStorage.save(destination)`, which copies in chunks rather than loading everything.

The error you get when the limit is exceeded is a 413, and it is easy to be surprised by it because it is raised by Werkzeug before your view function executes. If you have a custom error handler for 413, it will fire; otherwise Flask returns a generic page. A common bug is testing locally with small files and then hitting 413 in production because an upstream proxy also enforces its own limit — Nginx's `client_max_body_size` defaults to 1 MB, and if you don't raise it, requests never even reach Flask. The two limits must be coordinated: Flask's `MAX_CONTENT_LENGTH` should be less than or equal to the proxy's limit so you get a clean 413 rather than a connection reset.

Parsing order matters too. If your view accesses `request.json` first and the body is malformed, Flask raises a 400 Bad Request before you can inspect `request.form`. This is why mixing JSON and form parsing in one endpoint is fragile. Decide the expected content type early, check `request.content_type`, and parse accordingly. For endpoints that accept both, read `request.get_data()` once, then parse manually — but be aware you have now buffered the whole body in memory.

Finally, remember that chunked transfer encoding has no `Content-Length` header. Werkzeug handles chunked bodies, but `MAX_CONTENT_LENGTH` cannot reject them upfront because the size is unknown. In that case the limit is enforced as the stream is read, and you may get a 413 mid-read or a truncated body. If you accept chunked uploads, add your own byte counter and abort past a threshold. Body size is not a detail — it is a security boundary, and Flask gives you the tool but expects you to set it.

## 中文

Flask 不會主動解析 request body，直到你要求它。`request.form`、`request.json`、`request.files` 與 `request.get_data()` 都會觸發從 WSGI input stream 讀取，而一旦讀取，stream 就被消耗掉——第二次存取會回傳空的。這種延遲解析很有效率，但也意味著大小限制會依你使用哪個存取器而在不同層被執行。`MAX_CONTENT_LENGTH` 是一個 Flask 設定鍵，設定之後，Werkzeug 會在你的 view 執行之前，就以 413 Request Entity Too Large 拒絕任何 `Content-Length` 標頭超過限制的請求。它是唯一統一適用的全域護欄。

沒有 `MAX_CONTENT_LENGTH` 時，如果你的程式碼呼叫 `request.get_data()` 或 `request.files` 而沒有串流處理，Flask 會樂意把數 GB 的上傳讀進記憶體。預設值是 `None`，代表沒有限制。在生產環境這是阻斷服務的途徑：攻擊者送出一個大 body，你的 worker 行程就花記憶體和時間去緩衝它。在設定中設一個合理上限——JSON API 幾 MB，檔案上傳也許幾十 MB——並記住它適用於整個請求，而不是每個檔案。大型上傳請用 `request.stream` 或 Werkzeug 的 `FileStorage.save(destination)` 直接串流到磁碟，它會分塊複製而不是全部載入。

超過限制時得到的錯誤是 413，而且很容易讓你意外，因為它是在你的 view 函式執行之前由 Werkzeug 丟擲的。如果你有 413 的自訂錯誤處理器，它會觸發；否則 Flask 回傳一般頁面。常見的 bug 是在本機用小檔案測試，上線後卻撞到 413，因為上游代理也執行自己的限制——Nginx 的 `client_max_body_size` 預設是 1 MB，如果你不調高，請求根本到不了 Flask。兩個限制必須協調：Flask 的 `MAX_CONTENT_LENGTH` 應該小於或等於代理的限制，這樣你會得到乾淨的 413，而不是連線被重置。

解析順序也很重要。如果你的 view 先存取 `request.json` 而 body 格式錯誤，Flask 會在你還來不及檢查 `request.form` 之前就丟擲 400 Bad Request。這就是為什麼在同一個 endpoint 混用 JSON 與表單解析很脆弱。早點決定預期的 content type，檢查 `request.content_type`，再據此解析。對於兩者都接受的 endpoint，用 `request.get_data()` 讀一次，再手動解析——但要知道你已經把整個 body 緩衝在記憶體裡了。

最後，記得 chunked transfer encoding 沒有 `Content-Length` 標頭。Werkzeug 能處理 chunked body，但 `MAX_CONTENT_LENGTH` 無法事先拒絕，因為大小未知。這種情況下限制是在讀取串流時執行，你可能會在讀取中途得到 413，或得到被截斷的 body。如果你接受 chunked 上傳，請自己加一個位元組計數器，超過門檻就中止。Body 大小不是細節——它是安全邊界，Flask 給你工具，但期待你自己設定。

## Key Takeaway

MAX_CONTENT_LENGTH is the only global body-size guardrail Flask offers, it fires before your view runs, and it must be coordinated with any upstream proxy limit or large requests will fail in confusing ways.

## Related Concepts
- request.get_data and lazy parsing
- Nginx client_max_body_size

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B{MAX_CONTENT_LENGTH set}
    B -->|No| C[View runs no limit]
    B -->|Yes| D{Content-Length exceeds limit}
    D -->|Yes| E[Werkzeug returns 413]
    D -->|No| F[View runs]
    C --> G[Accessor triggers read]
    F --> G
    G --> H[Stream consumed once]
```
