---
title: "2026-12-13 - Flask - Learning Point 146"
tags:
  - learning
  - flask
created: 2026-12-13
---

# MultiDict Semantics: Why request.args Returns Lists and What That Breaks

## English

When you write request.args['q'] in Flask, you get a single string back — but the underlying object is a Werkzeug MultiDict, which is designed to hold multiple values per key. This is not a quirk; it is a direct consequence of how HTML forms and query strings actually work. A URL like /search?tag=python&tag=flask&tag=web is perfectly legal, and a form containing two <input name="tag"> fields submits the same way. If Flask handed you a plain dict, all but one of those values would be silently lost. So the container keeps them all, and the square-bracket accessor just returns the first one as a convenience.

The practical rule is: request.args['key'] returns the first value or raises a 400 Bad Request if the key is missing (in Flask, a missing key on the MultiDict raises a BadRequestKeyError, which Werkzeug converts to a 400 — and because BadRequestKeyError subclasses both BadRequest and KeyError, a plain `except KeyError` catches it too). request.args.get('key') returns None or a default instead of raising. And request.args.getlist('key') returns every value as a list, which is what you actually want for checkboxes, multi-select fields, and repeated query parameters. The same three accessors exist on request.form and request.values.

Here is a concrete trap. Suppose you build a filter page with checkboxes for categories. The browser sends ?category=books&category=music. Your view does category = request.args.get('category') and then queries WHERE category = ?. The user checked two boxes but only gets books. Nothing errors, nothing logs, the page just looks wrong. This is one of the most common silent bugs in form handling, and it is invisible unless you test with more than one selection.

request.values is a combined view over args and form, and it carries an extra hazard: when a key appears in both the query string and the body, values merges them, and the ordering depends on which MultiDict is consulted first. For a POST to /items?action=view with a body containing action=delete, request.values['action'] may not be what you expect. The safe habit is to read request.args for query parameters and request.form for body parameters separately, never request.values, unless you have a specific reason.

Finally, remember that MultiDicts are immutable views in Flask's request object — you cannot mutate request.args. If you need to transform parameters (strip whitespace, coerce types, drop empties), copy them into a plain dict with request.args.to_dict() or request.args.to_dict(flat=False) to keep the lists. Do the copying once at the top of the view and work with a normal dict; that eliminates a whole class of surprises.

## 中文

當你在 Flask 裡寫 request.args['q']，你會拿回一個字串——但底層物件其實是 Werkzeug 的 MultiDict，它的設計就是讓同一個 key 可以存多個值。這不是怪癖，而是 HTML 表單與 query string 實際運作方式的直接結果。像 /search?tag=python&tag=flask&tag=web 這種 URL 完全合法，一個含有兩個 <input name="tag"> 的表單也一樣送得出去。如果 Flask 給你普通的 dict，除了其中一個值以外全部都會被默默丟掉。所以容器把它們全部保留，而方括號存取只是方便起見回傳第一個。

實務上的規則係：request.args['key'] 回傳第一個值，或者當 key 不存在時拋出 400 Bad Request（在 Flask 裡，MultiDict 上缺少 key 會拋 BadRequestKeyError，Werkzeug 會將它轉成 400——而且因為 BadRequestKeyError 同時繼承 BadRequest 同 KeyError，所以普通的 `except KeyError` 其實都接得住）。request.args.get('key') 就唔會拋錯，改為回傳 None 或預設值。而 request.args.getlist('key') 會把每一個值以 list 回傳，這才是你處理 checkbox、multi-select 欄位與重複 query 參數時真正想要的東西。同樣三個存取器在 request.form 與 request.values 上都有。

舉個具體陷阱。假設你建立一個有分類 checkbox 的篩選頁。瀏覽器送出 ?category=books&category=music。你的 view 寫 category = request.args.get('category')，然後查詢 WHERE category = ?。使用者勾了兩個格，但只拿到 books。沒有報錯、沒有 log，頁面睇落只係「唔對路」。這是表單處理中最常見的隱形 bug 之一，除非你用多於一個選項去測試，否則根本睇唔到。

request.values 是 args 與 form 的合併檢視，它額外帶來一個危險：當同一個 key 同時出現在 query string 與 body，values 會把它們合併，而排序取決於先查哪個 MultiDict。對於 POST 到 /items?action=view、body 裡又有 action=delete 的情況，request.values['action'] 可能不是你想的那個。安全的習慣是：query 參數就讀 request.args，body 參數就讀 request.form，兩者分開，除非有明確理由，否則永遠不要用 request.values。

最後要記住：在 Flask 的 request 物件裡，MultiDict 是唯讀檢視，你不能修改 request.args。如果你需要轉換參數（去空白、轉型別、丟掉空值），先複製成普通 dict，用 request.args.to_dict() 或 request.args.to_dict(flat=False) 保留 list。在 view 開頭複製一次，之後就當普通 dict 用，這樣可以消除一整類意外。

## Key Takeaway

request.args and request.form are MultiDicts, so use getlist() for repeated keys and never assume a single value.

## Related Concepts
- Werkzeug MultiDict
- HTML form encoding

## Diagram
```mermaid
flowchart TD
    A[URL query string] --> B[MultiDict holds all values]
    C[HTML form repeated names] --> B
    B --> D[Square bracket access first value]
    B --> E[get accessor default value]
    B --> F[getlist accessor all values]
    D --> G[Single value bug silent]
    F --> H[Correct multi value handling]
```
