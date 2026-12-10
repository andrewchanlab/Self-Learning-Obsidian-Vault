---
title: "2026-12-09 - Flask - Learning Point 136"
tags:
  - learning
  - flask
created: 2026-12-09
---

# Returning Tuples, Response Objects, and the Return Contract You Never Read

## English

A Flask view can return a string, bytes, a dict, a tuple, a Response, or a generator, and each is normalised into a Response by make_response. The tuple form is the one people use most without understanding: (body, status) and (body, headers) and (body, status, headers) are all valid, and Flask disambiguates by inspecting the types. That means (body, 201) sets the status, (body, {'X-Thing': 'yes'}) sets headers, and (body, 201, {'X-Thing': 'yes'}) does both. The tricky part is that a dict as the second element is interpreted as headers, not as a status or body — so if you try to return (data, 200) where data is a dict, you get a dict body with status 200, which is fine, but (data, {'error': 'x'}) becomes a body of dict plus headers of {'error': 'x'}, which is almost certainly not what you meant.

Returning a dict (Flask 1.1+) triggers jsonify automatically, which is convenient but means you cannot easily add non-JSON headers without switching to the tuple or Response form. Returning a Response object directly gives you full control: you can set status, headers, and cookies explicitly. make_response exists precisely to wrap any of these forms into a Response so extensions and middleware always see a consistent object.

One subtlety: if you return a generator, Flask treats it as a streaming response, but the status defaults to 200 and headers are minimal. If you want a specific status or Content-Type on a stream, wrap it in Response(generator, status=..., mimetype=...) instead of returning the bare generator. Otherwise you may find your SSE endpoint returning Content-Type: text/html.

Finally, remember that after_request hooks run on the final Response object, so if you mutate headers there, they apply no matter which return form the view used. That is often the cleanest place to set things like security headers or CORS headers, rather than repeating them in every view.

## 中文

一個 Flask view 可以回傳字串、bytes、dict、tuple、Response 或者 generator，每一個都會被 make_response 正規化成 Response。Tuple 形式是大家最常用但又最不明白的： (body, status) 同 (body, headers) 同 (body, status, headers) 都有效，Flask 會靠檢查型別來分辨。即是說 (body, 201) 會設定狀態碼，(body, {'X-Thing': 'yes'}) 會設定 header，而 (body, 201, {'X-Thing': 'yes'}) 就兩樣都做。棘手的地方是，第二個元素如果是 dict 會被當成 headers，而不是 status 或 body——所以如果你想回傳 (data, 200) 而 data 是 dict，你會得到一個 dict body 加 status 200，這沒問題；但 (data, {'error': 'x'}) 就會變成 dict body 加 headers {'error': 'x'}，這幾乎肯定不是你的本意。

回傳 dict（Flask 1.1+）會自動觸發 jsonify，方便是方便，但亦意味著你不容易在不轉成 tuple 或 Response 形式的情況下加非 JSON 的 header。直接回傳 Response 物件就給你完全控制：你可以明確設定 status、headers 同 cookies。make_response 存在的目的正是將以上任何形式包成 Response，令擴充同中介軟件永遠見到一致的物件。

一個微妙之處：如果你回傳 generator，Flask 會當它是串流回應，但 status 預設是 200，headers 亦很基本。如果你想在串流上加特定 status 或 Content-Type，就應該用 Response(generator, status=..., mimetype=...) 包住它，而不是回傳裸 generator。否則你可能發現你的 SSE endpoint 回傳 Content-Type: text/html。

最後，記住 after_request hook 是在最終的 Response 物件上執行，所以如果你在那裡改 header，無論 view 用哪種回傳形式都會生效。這通常是設定安全 header 或 CORS header 最乾淨的地方，而不是在每個 view 重複寫。

## Key Takeaway

Flask normalises every return value through make_response, and the tuple form is positional and type-sensitive — so prefer explicit Response objects or after_request hooks when you need precise control over status, headers, and streaming behaviour.

## Related Concepts
- make_response and the tuple contract
- after_request hooks for cross-cutting headers

## Diagram
```mermaid
flowchart TD
    A[View returns value] --> B[make_response inspects type]
    B --> C[String bytes or dict]
    B --> D[Tuple]
    B --> E[Response object]
    B --> F[Generator stream]
    C --> G[Normalised Response]
    D --> G
    E --> G
    F --> G
    G --> H[after_request hooks mutate final Response]
```
