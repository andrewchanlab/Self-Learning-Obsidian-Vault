---
title: "2026-12-13 - Flask - Learning Point 147"
tags:
  - learning
  - flask
created: 2026-12-13
---

# How Flask Serializes Your Return Value: The Response Coercion Pipeline

## English

A Flask view can return many things: a string, bytes, a dict, a tuple of (body, status), a tuple of (body, status, headers), a Response object, or even a generator for streaming. Most people learn a few of these by copying examples and never learn the actual rule. The rule lives in Flask's make_response function, and understanding it turns guesswork into intent.

When a view returns a value, Flask passes it to make_response, which inspects the type. If it is already a Response object, it is returned as-is — no extra processing. If it is a string, it becomes the body of a new Response with Content-Type text/html; charset=utf-8. If it is bytes, they go into the body with the default content type. If it is a dict or a list, modern Flask (since 1.1) serializes it to JSON automatically and sets Content-Type to application/json — this is why you can return {"ok": true} without calling jsonify, though jsonify is still clearer and handles more types. If it is a tuple, the tuple is unpacked: two elements mean (body, status), three mean (body, status, headers), and the body element is recursively coerced by the same rules.

The status element can be an integer like 404, a string like "404 Not Found", or an HTTPStatus enum. The headers element must be a dict or a list of (name, value) pairs. If you get the tuple length wrong — say you return (body, headers) thinking the second element is headers — Flask will treat your dict as a status and raise a TypeError at runtime. This is a common mistake when adapting code from other frameworks where the tuple order differs.

One subtlety: returning None from a view is an error in Flask. If a view falls through without a return statement, Flask raises a TypeError explaining that the view did not return a valid response. This is deliberate — silently returning an empty 200 would hide bugs. If you genuinely want an empty response, return "" or ("", 204).

Another subtlety: generators. If your view returns a generator, Flask wraps it in a streaming Response, but the generator runs after the view function has returned and after the request context has been torn down. Any attempt to touch request, session, or g inside the generator will fail — they are gone. To use request data in a stream, capture it into local variables before creating the generator. This is the single most common streaming bug in Flask, and it is entirely explained by the coercion pipeline: the generator is deferred, the context is not.

## 中文

一個 Flask view 可以回傳好多種東西：字串、bytes、dict、(body, status) 的 tuple、(body, status, headers) 的 tuple、Response 物件，甚至係用於串流的 generator。大部分人靠抄範例學識其中幾種，卻從未學過真正的規則。規則藏在 Flask 的 make_response 函式裡，理解它就可以把「靠猜」變成「有意圖」。

當 view 回傳一個值，Flask 會將它交給 make_response，由它檢查型別。如果已經是 Response 物件，就原樣回傳——不再加工。如果是字串，就成為新 Response 的 body，Content-Type 是 text/html; charset=utf-8。如果是 bytes，就放入 body，用預設 content type。如果是 dict 或 list，現代 Flask（1.1 起）會自動序列化成 JSON，並把 Content-Type 設為 application/json——這就是為什麼你可以直接回傳 {"ok": true} 而不用呼叫 jsonify，不過 jsonify 仍然更清晰，而且支援更多型別。如果是 tuple，就會被拆開：兩個元素代表 (body, status)，三個代表 (body, status, headers)，而 body 元素會按同一套規則遞迴轉換。

status 元素可以是整數如 404、字串如 "404 Not Found"，或 HTTPStatus enum。headers 元素必須是 dict 或 (name, value) 對的 list。如果你數錯 tuple 長度——例如你回傳 (body, headers)，以為第二個是 headers——Flask 會把你的 dict 當成 status，執行時拋出 TypeError。這是在移植其他框架程式碼時常見的錯誤，因為那些框架的 tuple 順序不同。

有個微妙之處：在 Flask 裡從 view 回傳 None 是錯誤。如果 view 沒有 return 就執行到底，Flask 會拋出 TypeError，說明該 view 沒有回傳合法的 response。這是刻意的——默默回傳空的 200 只會隱藏 bug。如果你真的想要空 response，就回傳 "" 或 ("", 204)。

另一個微妙之處：generator。如果你的 view 回傳 generator，Flask 會將它包成串流 Response，但 generator 是在 view 函式回傳之後、request context 被 teardown 之後才執行。任何在 generator 內嘗試碰 request、session 或 g 的動作都會失敗——它們已經消失。要在串流中使用 request 資料，必須在建立 generator 之前把它捕捉到區域變數。這是 Flask 串流最常見的 bug，而它完全可以用轉換管線來解釋：generator 被延後，context 卻沒有。

## Key Takeaway

Flask's make_response coerces strings, dicts, and tuples by fixed rules, and generators run after the request context is gone.

## Related Concepts
- make_response coercion
- streaming generators

## Diagram
```mermaid
flowchart TD
    A[View returns value] --> B{Already a Response}
    B -->|yes| C[Return as is]
    B -->|no| D{Is it a tuple}
    D -->|yes| E[Unpack body status headers]
    E --> F[Coerce body recursively]
    D -->|no| G[Coerce by type]
    G --> H[Build Response]
    F --> H
    H --> I[Send to client]
```
