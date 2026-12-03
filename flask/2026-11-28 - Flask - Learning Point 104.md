---
title: "2026-11-28 - Flask - Learning Point 104"
tags:
  - learning
  - flask
created: 2026-11-28
---

# Dependency-Free Request Validation: Reading Forms and JSON Without WTForms or Marshmallow

## English

Flask gives you parsed input but almost no opinions about whether that input makes sense. `request.form` is a MultiDict of strings, `request.get_json()` gives you whatever the client sent, and both will happily hand you `None`, an empty string, a list where you expected a scalar, or a number that arrived as the string "12". This is the gap that Flask-WTF and Marshmallow fill, but you can close it yourself with a small, explicit validation layer, and doing so once teaches you what the libraries are actually doing.

Start by separating three concerns that beginners collapse into one: presence, type, and domain. Presence means the key exists at all (`'email' in request.form`). Type means the string can be coerced into the shape you want (an int, a date, a UUID). Domain means it satisfies business rules (the email contains an @, the quantity is between 1 and 100). Each failure deserves a different message, and collapsing them produces the classic unhelpful "invalid input" error. A tiny helper that returns `(value, error)` tuples per field, collected into a dict, keeps this honest.

A subtle trap is that `request.form.get('age')` returns `None` for a missing key but `''` for a present-but-empty one, and both are falsy — so `if not request.form.get('age')` silently treats an empty submission as absent. Use `'age' in request.form` when presence matters. Also remember `request.form` is a MultiDict: `getlist('tags')` retrieves repeated checkboxes, while `get('tags')` returns only the first value. If your form has checkboxes, this is the difference between one tag and all of them.

For JSON bodies, `request.get_json()` raises a 415 if the Content-Type is not `application/json` and a 400 if the body is malformed — unless you pass `silent=True`, which returns `None` instead. That silent path is seductive and dangerous: you lose the distinction between "the client sent nothing" and "the client sent garbage". Prefer catching the exceptions explicitly, or use `request.get_json(silent=True)` and then check `if data is None` followed by an explicit 400 with a clear message. Validate that the top-level value is a dict before indexing into it, because a JSON array body will blow up on `data['name']`.

Finally, return structured errors: a dict of `{field: message}` with status 422 (Unprocessable Entity) is more useful to clients than a generic 400. Once you have this pattern, adopting WTForms later is trivial — you will recognise every piece of it.

## 中文

Flask 幫你剖析輸入，但對「輸入是否合理」幾乎不表態。`request.form` 是一個由字串組成的 MultiDict，`request.get_json()` 直接把客戶端送來的東西交給你，兩者都會若無其事地給你 `None`、空字串、本應是純量卻變成清單的值，或者以字串 "12" 形式抵達的數字。這個缺口正是 Flask-WTF 與 Marshmallow 填補的地方，但你也可以自己寫一層小而明確的驗證，而寫過一次，你就會明白那些套件到底在做甚麼。

第一步是把初學者常混為一談的三件事分開：存在、型別、領域。存在是指鍵根本有無出現（`'email' in request.form`）；型別是指字串能否轉換成你想要的形狀（整數、日期、UUID）；領域是指它是否滿足業務規則（電郵含 @、數量介乎 1 至 100）。每種失敗理應有不同訊息，全部壓成一句「輸入無效」就變成經典的無用錯誤。寫一個小輔助函式，逐欄回傳 `(value, error)` 元組再收集成字典，就能保持誠實。

一個微妙的陷阱：`request.form.get('age')` 在鍵不存在時回傳 `None`，在鍵存在但值為空時回傳 `''`，而兩者都是 falsy——所以 `if not request.form.get('age')` 會把「送出空值」與「根本沒送」混為一談。當「存在」重要時，用 `'age' in request.form`。另外，`request.form` 是 MultiDict：`getlist('tags')` 取回重複的核取方塊值，`get('tags')` 只回傳第一個。若表單有核取方塊，這就是「一個標籤」與「全部標籤」之差。

至於 JSON 主體，`request.get_json()` 在 Content-Type 不是 `application/json` 時會拋 415，在主體格式錯誤時拋 400——除非你傳 `silent=True`，那就改為回傳 `None`。這條靜默路徑很誘人也很危險：你失去「客戶端沒送東西」與「客戶端送了垃圾」之間的區別。最好明確捕捉例外，或用 `silent=True` 後檢查 `if data is None` 再回傳帶清楚訊息的 400。索引之前，先確認最頂層是 dict，否則 JSON 陣列主體會在 `data['name']` 上爆掉。

最後，回傳結構化錯誤：一個 `{欄位: 訊息}` 的字典配 422（Unprocessable Entity）狀態碼，對客戶端比籠統的 400 有用得多。有了這個模式，日後改用 WTForms 就輕而易舉——每一塊你都認得。

## Key Takeaway

Flask parses input but never validates it; separating presence, type, and domain checks into a small explicit layer teaches you what form libraries actually do.

## Related Concepts
- MultiDict semantics
- HTTP 422 Unprocessable Entity

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B{Source form or JSON}
    B --> C[Read request form MultiDict]
    B --> D[Read request get json]
    C --> E[Check presence type domain]
    D --> E
    E --> F{Field valid}
    F --> G[Collect value]
    F --> H[Collect error message]
    G --> I[Build validated data]
    H --> I
```
