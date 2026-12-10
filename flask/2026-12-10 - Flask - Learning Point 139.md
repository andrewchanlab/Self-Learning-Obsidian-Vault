---
title: "2026-12-10 - Flask - Learning Point 139"
tags:
  - learning
  - flask
created: 2026-12-10
---

# When Your View Returns Something Weird: The Return Value Contract and Its Silent Coercions

## English

Flask views can return a string, bytes, a dict, a tuple, a Response object, or a generator, and Flask quietly converts each into an HTTP response. This flexibility is convenient but hides a lot of rules. A plain string becomes a 200 response with Content-Type text/html; charset=utf-8. Bytes become a 200 response with the same default Content-Type as a plain string, text/html; charset=utf-8. A dict is serialised as JSON via jsonify and gets Content-Type application/json — a feature added in Flask 1.1, so older tutorials may not mention it. A generator becomes a streaming response, but only if it is a generator object, not a list.

The tuple form is where most confusion lives. Returning (body, status) sets the status code; returning (body, headers) sets headers; returning (body, status, headers) sets both. The status can be an int like 404 or a string like '404 Not Found'. The headers can be a dict or a list of (key, value) tuples — use the list form when you need to set the same header twice, such as multiple Set-Cookie headers. Returning a four-tuple is not supported and will raise.

A subtle trap: returning a Response object inside a tuple is legal, but returning a tuple whose first element is a Response and whose second element is an int will override the Response's own status code. That is usually what you want, but it can surprise you if you built a Response with a non-200 status and then wrapped it. Similarly, returning (some_dict, 201) serialises the dict to JSON and sets status 201 — convenient, but the dict must be JSON-serialisable: Flask's default JSON provider already handles dates, datetimes, Decimal, UUID, dataclasses and objects with `__html__`, while unsupported values such as arbitrary class instances, sets or bytes raise TypeError at response time, not at return time.

None is a special case. Returning None from a view raises a TypeError in modern Flask versions (older versions returned an empty 200). If you have a helper that may return None, guard it explicitly. Empty strings are fine and produce a 200 with an empty body. Returning a Response object directly bypasses all of these coercions and gives you full control — that is why make_response() exists: it accepts any of the above forms and returns a real Response you can then mutate (add headers, set cookies, change status).

Finally, remember that the response is not sent until the view returns and after_request hooks run. Any mutation you make to the Response object inside the view is visible to those hooks, and any mutation they make is visible to the client. If you find yourself constructing a Response, mutating it in a view, and again in an after_request hook, consider consolidating — the ordering is deterministic but easy to misread when debugging.

## 中文

Flask 檢視可以回傳字串、位元組、dict、元組、Response 物件或生成器，而 Flask 會悄悄把每一個轉成 HTTP 回應。這種彈性很方便，但隱藏了大量規則。純字串會變成 200 回應，Content-Type 為 text/html; charset=utf-8。位元組會變成 200 回應，Content-Type 與純字串相同，都是 text/html; charset=utf-8。dict 會經由 jsonify 序列化為 JSON，並得到 Content-Type application/json——這是 Flask 1.1 加入的功能，較舊的教學可能沒提到。生成器會變成串流回應，但前提是它真的是生成器物件，而不是 list。

元組形式是大多數困惑所在。回傳 (body, status) 設定狀態碼；回傳 (body, headers) 設定標頭；回傳 (body, status, headers) 兩者都設定。狀態可以是像 404 的整數，或像 '404 Not Found' 的字串。標頭可以是 dict，或 (key, value) 元組的 list——當你需要同一個標頭設定兩次（例如多個 Set-Cookie 標頭）時，請用 list 形式。回傳四元組不受支援，會丟擲錯誤。

一個微妙的陷阱：在元組中回傳 Response 物件是合法的，但若元組的第一個元素是 Response、第二個元素是整數，就會覆寫 Response 自己的狀態碼。這通常是你想要的，但如果你建了一個非 200 狀態的 Response 再包起來，可能會讓你大吃一驚。同樣地，回傳 (some_dict, 201) 會把 dict 序列化為 JSON 並設定狀態 201——很方便，但 dict 必須可 JSON 序列化：Flask 預設的 JSON provider 已處理 date、datetime、Decimal、UUID、dataclass 以及帶 `__html__` 的物件，而沒有支援表示的值（例如任意類別實例、set 或 bytes）才會在回應時（而非回傳時）丟擲 TypeError。

None 是特例。在現代 Flask 版本中，檢視回傳 None 會丟擲 TypeError（舊版會回傳空的 200）。若你有個可能回傳 None 的輔助函式，請明確防護。空字串沒問題，會產生 200 與空主體。直接回傳 Response 物件會繞過所有這些強制轉換，給你完全的控制權——這就是 make_response() 存在的原因：它接受上述任何形式，回傳一個真正的 Response，你可以接著修改（加標頭、設 cookie、改狀態）。

最後，請記住回應要等檢視回傳、after_request 鉤子執行後才會送出。你在檢視內對 Response 物件所做的任何修改，對那些鉤子都可見；它們所做的任何修改，對使用者端也可見。若你發現自己在建構 Response、在檢視中修改它、又在 after_request 鉤子中再次修改，請考慮整合——順序是確定的，但除錯時很容易誤讀。

## Key Takeaway

Flask silently coerces strings, bytes, dicts, tuples, and generators into responses — know the tuple contract, the dict-to-JSON rule, and that None is now an error.

## Related Concepts
- make_response
- Response object mutation

## Diagram
```mermaid
flowchart TD
    A[View Return Value] --> B[String or Bytes]
    A --> C[Dict]
    A --> D[Generator]
    A --> E[Tuple]
    A --> F[Response Object]
    A --> G[None]
    B --> H[Response with Body]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> I[TypeError Raised]
```
