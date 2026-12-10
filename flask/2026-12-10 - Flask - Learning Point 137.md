---
title: "2026-12-10 - Flask - Learning Point 137"
tags:
  - learning
  - flask
created: 2026-12-10
---

# Reading request.args, request.form, and request.values Without Losing Your Mind

## English

Flask gives you three separate MultiDict objects for incoming data, and beginners often grab the wrong one. request.args holds the query string — everything after the ? in the URL — and is populated for every method, including GET, POST, and DELETE. request.form holds the body of a request whose Content-Type is application/x-www-form-urlencoded or multipart/form-data, which is what an ordinary HTML form sends. request.values is a read-only merged view of args and form, with args taking priority when a key appears in both. A common bug is reading request.form in a GET handler and getting an empty dict, or reading request.args in a POST handler and wondering why the submitted fields are missing.

All three are MultiDict instances, which means a key can map to multiple values. If a URL is /search?tag=python&tag=flask, then request.args['tag'] returns only the first value ('python'), while request.args.getlist('tag') returns ['python', 'flask']. This is not a quirk — it is the correct behaviour for repeated fields like checkboxes, and it is why request.args.get('tag') is safer than request.args['tag']: the former returns None (or a default you supply) when the key is absent, while the latter raises a BadRequestKeyError, which Flask turns into a 400 response.

A subtle point: request.values is merged, not additive. If the query string has page=2 and the form body also has page=3, request.values['page'] returns '2' because args wins. That priority is documented but easy to forget, and it can silently mask a form field. When you need to know which source a value came from, read args and form separately rather than relying on values.

Everything here is text. Flask does not coerce '42' into the integer 42; you must call int() yourself, and that call can raise ValueError on bad input. A defensive pattern is to read with .get(), validate, and convert inside a try/except, then return a 400 with a clear message. For JSON bodies, none of these apply — you use request.get_json(), which parses the body only when the Content-Type is application/json (or you pass force=True). Mixing up form parsing and JSON parsing is one of the most common sources of 'my request body is empty' confusion.

Finally, remember that the body stream can only be consumed once. Once request.form or request.get_json() has read the underlying stream, reading request.data afterwards returns b''. If you need raw bytes and parsed fields, capture the raw body first via request.get_data() and parse it yourself. Treat the request object as a one-shot reader with several typed views on top.

## 中文

Flask 為傳入的資料提供三個獨立的 MultiDict 物件，初學者常常拿錯。request.args 裝的是查詢字串——即 URL 中 ? 之後的所有內容——無論 GET、POST 還是 DELETE，它都會被填充。request.form 裝的是 Content-Type 為 application/x-www-form-urlencoded 或 multipart/form-data 的請求主體，也就是普通 HTML 表單所送出的內容。request.values 是 args 與 form 的唯讀合併視圖，當同一個鍵在兩邊都出現時，args 優先。常見的錯誤是在 GET 處理函式中讀 request.form 卻拿到空字典，或在 POST 處理函式中讀 request.args 而納悶為何送出的欄位不見了。

這三者都是 MultiDict 實例，意思是同一個鍵可以對應多個值。若 URL 是 /search?tag=python&tag=flask，那麼 request.args['tag'] 只會回傳第一個值（'python'），而 request.args.getlist('tag') 會回傳 ['python', 'flask']。這不是怪癖，而是對核取方塊這類重複欄位而言正確的行為，也是為何 request.args.get('tag') 比 request.args['tag'] 安全：前者在鍵不存在時回傳 None（或你提供的預設值），後者會拋出 BadRequestKeyError，Flask 會把它變成 400 回應。

一個微妙之處：request.values 是合併而非相加。若查詢字串有 page=2，表單主體也有 page=3，request.values['page'] 會回傳 '2'，因為 args 勝出。這個優先順序有文件記載，但很容易忘記，而且可能悄悄掩蓋表單欄位。當你需要知道某個值來自哪個來源時，請分別讀 args 和 form，而不要依賴 values。

這裡的一切都是文字。Flask 不會把 '42' 轉成整數 42；你必須自己呼叫 int()，而這個呼叫在輸入不良時會拋出 ValueError。防禦性的做法是用 .get() 讀取、驗證、在 try/except 內轉換，然後回傳帶有清楚訊息的 400。對於 JSON 主體，以上皆不適用——你要用 request.get_json()，它只在 Content-Type 為 application/json 時（或你傳 force=True）才解析主體。混淆表單解析與 JSON 解析，是「我的請求主體是空的」這類困惑最常見的來源之一。

最後，請記住主體串流只能被消費一次。一旦 request.form 或 request.get_json() 讀取了底層串流，之後再讀 request.data 只會得到 b''。若你同時需要原始位元組與解析後的欄位，請先用 request.get_data() 捕捉原始主體，再自行解析。把 request 物件想成一個只能讀一次的讀取器，上面疊著幾個有型別的視圖。

## Key Takeaway

request.args, request.form, and request.values are three different MultiDict views over different data sources — pick the right one, use .get() and .getlist(), and remember the body stream is one-shot.

## Related Concepts
- MultiDict semantics
- Request body parsing order

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B{Where is data}
    B -->|query string| C[request.args]
    B -->|form body| D[request.form]
    C --> E[request.values merged]
    D --> E
    E --> F[args wins on conflict]
    C --> G[getlist for repeats]
    D --> G
    G --> H[convert text manually]
```
