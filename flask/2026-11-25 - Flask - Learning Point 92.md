---
title: "2026-11-25 - Flask - Learning Point 92"
tags:
  - learning
  - flask
created: 2026-11-25
---

# Route Variables and Defaults: Optional Segments and Multi-Value Converters

## English

A Flask route like `/post/<int:post_id>` is not just a string with holes in it — each converter (`int`, `float`, `path`, `uuid`, `any`, plus `default`, which matches any text without a slash) changes what the URL matcher will accept and what Python type your view function receives. The `int` converter, for example, only matches digits and hands you a real `int`, so `/post/abc` never reaches your function at all; it falls through to a 404 instead of raising a `ValueError` inside your handler. The `path` converter is the odd one out because it matches slashes too, which is exactly why it is the right choice for something like `/files/<path:filename>` and the wrong choice for anything where a slash should mean a new path segment.

A feature people discover late is making a URL variable **optional**. The supported way is the rule's `defaults` parameter: `app.add_url_rule("/page/<int:num>", defaults={"num": 1})` lets `/page` and `/page/2` reach the same view with `num` filled in. The tempting shortcut — registering the same view twice with two decorators, `@app.route('/page/')` plus `@app.route('/page/<int:num>')` with `def page(num=1)` — does not behave the way it looks: Werkzeug builds a separate `Rule` per decorator, and each rule passes its own converter values as keyword arguments, so the argument sets of the two endpoints differ and URL building for them becomes ambiguous rather than simply "the default fills in". Use `defaults=` when you want an optional segment.

Converters also decide *matching precedence*. Since Werkzeug 2.2 the matcher is a state machine, not a globally sorted list of rules: at each path segment it tries the static transitions first, then the dynamic transitions ordered by converter weight. So a static rule like `/about` still wins over a dynamic `/<slug>` even if the dynamic one was registered first. That is usually what you want, but it can surprise you when a catch-all route suddenly stops catching a URL you added later. If two rules are genuinely ambiguous, the outcome depends on the converters' weights and on the order rules were added, and you should not rely on it — make the patterns distinct instead.

You can also write your own converter by subclassing `werkzeug.routing.BaseConverter` and calling `app.url_map.converters['name'] = MyConverter`. A custom converter needs a `regex` attribute for matching and optionally `to_python` and `to_url` methods for translating between the URL string and the Python value. This is how you support things like a `list` converter that parses `1+2+3` into `[1, 2, 3]` or a `slug` converter that rejects anything with uppercase letters.

One practical caution: converters run before your view, so any expensive work in `to_python` happens on every matching request. Only a `werkzeug.routing.ValidationError` raised there is converted into a 404; any other exception (a `TypeError`, a `KeyError`) propagates and becomes a 500. Keep converters cheap and pure. If validation needs a database lookup, do it inside the view where you can return a meaningful error response instead of a silent 404.

## 中文

像 `/post/<int:post_id>` 這樣的 Flask 路由並不只是「有洞的字串」——每個轉換器（`int`、`float`、`path`、`uuid`、`any`，以及匹配不含斜線之任意文字的 `default`）都會改變 URL 配對器願意接受的內容，以及你的檢視函式最終收到的 Python 型別。以 `int` 轉換器為例，它只配對數字並交給你真正的 `int`，所以 `/post/abc` 根本不會到達你的函式；它會直接落到 404，而不是在你的處理器裡拋出 `ValueError`。`path` 轉換器是箇中異類，因為它連斜線也配對，這正是它適合 `/files/<path:filename>`、卻不適合任何「斜線應該代表新路徑區段」之處的原因。

很多人很晚才發現的功能是讓 URL 變數變成**選用**。官方支援的做法是規則的 `defaults` 參數：`app.add_url_rule("/page/<int:num>", defaults={"num": 1})` 讓 `/page` 與 `/page/2` 都能進到同一個檢視，並把 `num` 補上。看起來很方便的捷徑——用兩個裝飾器把同一個檢視註冊兩次，`@app.route('/page/')` 加上 `@app.route('/page/<int:num>')` 搭配 `def page(num=1)`——實際行為並不像表面那樣：Werkzeug 會為每個裝飾器建立一條獨立的 `Rule`，而每條規則各自把自己的轉換器值以關鍵字參數傳入，因此兩個 endpoint 的參數集合並不相同，URL 建構反而變得模稜兩可，而不是「預設值自然補上」。想要選用段落，請用 `defaults=`。

轉換器同時決定*配對優先順序*。自 Werkzeug 2.2 起，配對器是一個狀態機，而不是一份全域排序的規則清單：在每個路徑區段上，它先嘗試靜態轉移，再依轉換器權重嘗試動態轉移。所以像 `/about` 這種靜態規則仍會贏過動態的 `/<slug>`，即使動態規則先註冊也一樣。這通常是你要的結果，但當你後來新增了一個 URL，卻發現某條 catch-all 路由突然抓不到它時，就會覺得意外。如果兩條規則真的模稜兩可，結果取決於轉換器權重與規則加入的順序，你不該依賴它——請把樣式設計得彼此可區分。

你也可以繼承 `werkzeug.routing.BaseConverter` 並設定 `app.url_map.converters['name'] = MyConverter` 來寫自己的轉換器。自訂轉換器需要一個 `regex` 屬性用於配對，並可選擇實作 `to_python` 與 `to_url` 方法，在 URL 字串與 Python 值之間轉換。這正是支援「把 `1+2+3` 解析成 `[1, 2, 3]` 的 `list` 轉換器」或「拒絕任何大寫字母的 `slug` 轉換器」的方法。

一個實務上的警告：轉換器在你的檢視之前執行，所以 `to_python` 裡任何昂貴的工作都會在每個符合的請求上發生。在那裡拋出的例外，只有 `werkzeug.routing.ValidationError` 會被轉成 404；其他任何例外（例如 `TypeError`、`KeyError`）都會往外拋、變成 500。請讓轉換器保持便宜且純粹。如果驗證需要查資料庫，請在檢視裡做，這樣你才能回傳有意義的錯誤回應，而不是無聲的 404。

## Key Takeaway

Route converters shape both what URLs match and what Python types your view receives, and a rule's `defaults` parameter lets one handler serve several URL shapes cleanly.

## Related Concepts
- Werkzeug URL matching
- Custom route converters

## Diagram
```mermaid
flowchart TD
    A[Request URL arrives] --> B[Werkzeug state machine tries static then dynamic]
    B --> C{Converter matches}
    C -->|no| D[404 not found]
    C -->|yes| E[Convert value to Python type]
    E --> F{Rule defaults supplied}
    F -->|yes| G[Pass value to view]
    F -->|no| H[Optional segment uses rule defaults]
    H --> G
```
