---
title: "2026-11-26 - Flask - Learning Point 96"
tags:
  - learning
  - flask
created: 2026-11-26
---

# Route Decorators Are Just Registration — Understanding the Timing

## English

When you write `@app.route('/hello')` above a function, nothing about that function runs at decoration time. What happens is subtler and more useful to understand: the decorator resolves the endpoint from `view_func.__name__` and then calls `app.add_url_rule('/hello', endpoint, my_func)` (`endpoint=None` is only `add_url_rule`'s own default, which then falls back to the view function's `__name__`), which builds a Werkzeug `Rule` object and adds it to the application's `url_map`. The `endpoint` defaults to the function's `__name__`, which is why renaming a function can silently break `url_for('old_name')` calls elsewhere in your codebase. The view function itself is only stored as a reference; it is not invoked until a request actually matches the rule.

This timing matters because it means the URL map is fully constructed by the time the module finishes importing. Any code that runs after the import — `before_first_request` used to exist for this purpose but was removed in Flask 2.3 — sees a complete map. You can inspect it: `app.url_map` is a Werkzeug `Map`, and iterating over `app.url_map.iter_rules()` gives you every registered rule, its endpoint, its methods, and its arguments. This is the basis for tools that generate API documentation, sitemaps, or route-coverage reports. It is also how you can write a test that asserts every rule has an endpoint with a docstring, or that no two rules accidentally shadow each other.

A related consequence is that the order in which you register routes matters when two rules could match the same URL. Werkzeug does sort rules by specificity: static segments take priority over dynamic ones, and converters are weighted (numeric converters before string and path converters). Only when two rules have identical weight does the earlier-registered rule win. If you register `/users/<int:id>` before `/users/me`, the request to `/users/me` still matches the static rule first, because Werkzeug's matching is ordered by specificity rather than by registration order — usually fine, but occasionally surprising. The safe habit is to register more specific literal routes before parameterised ones, and to test the ambiguous cases explicitly.

Decorators also compose. You can stack `@login_required` above or below `@app.route`, and the order changes behaviour. If `@app.route` is on top, Flask sees the wrapper function (the one produced by `@login_required`), whose `__name__` may be `wrapper` — leading to an endpoint called `wrapper` and a broken `url_for`. The fix is `functools.wraps`, which copies `__name__`, `__doc__`, and other attributes onto the wrapper. This is why every well-written Flask decorator uses `@functools.wraps(func)` internally. It is a small thing that prevents a whole class of confusing bugs.

Finally, remember that `app.route` is not magic — it is a method on the `Flask` class, and you can call it directly. `app.add_url_rule('/x', 'x', x_view, methods=['GET', 'POST'])` is exactly what the decorator does under the hood, and using it explicitly is sometimes clearer when the view is defined elsewhere (for example, when registering a `MethodView` subclass with `as_view`). Understanding this makes the framework feel less like a set of incantations and more like a small, legible library.

## 中文

當你在某個函式上方寫 `@app.route('/hello')`，那個函式本身在裝飾（decoration）時完全不會執行。真正發生的事情更細膩、也更值得理解：這個裝飾器會先由 `view_func.__name__` 計出 endpoint，然後呼叫 `app.add_url_rule('/hello', endpoint, my_func)`（`endpoint=None` 只係 `add_url_rule` 自己嘅預設值，之後會 fallback 去做 view function 嘅 `__name__`），建立一個 Werkzeug 的 `Rule` 物件，並把它加進應用程式的 `url_map`。`endpoint` 預設是函式的 `__name__`，這就是為什麼改個函式名稱，可能會悄悄弄壞程式碼其他地方對 `url_for('old_name')` 的呼叫。view 函式本身只是被存成一個參考；在請求真正命中規則之前，它不會被叫用。

這個時機點很重要，因為它代表 URL map 在模組 import 結束時就已經建構完成。任何在 import 之後才跑的程式碼——`before_first_request` 以前就是為此存在，但在 Flask 2.3 已被移除——都會看到一份完整的 map。你可以檢查它：`app.url_map` 是 Werkzeug 的 `Map`，而走訪 `app.url_map.iter_rules()` 會給你每一條註冊的規則、它的 endpoint、它的 methods、以及它的 arguments。這是產生 API 文件、sitemap 或路由覆蓋率報告的工具的基礎。你也可以用它寫測試，斷言每一條規則都有帶 docstring 的 endpoint，或者沒有兩條規則意外遮蔽彼此。

相關的後果是：當兩條規則可能命中同一個 URL 時，你註冊的順序會有影響。Werkzeug 其實係按「具體程度」排序：靜態段優先過動態段，而 converter 有權重之分（數字 converter 排喺字串同 path converter 之前）。只有當兩條規則權重相同，先至係先註冊嗰條贏。即使你先註冊 `/users/<int:id>` 再註冊 `/users/me`，對 `/users/me` 嘅請求仍然會先匹配靜態嗰條規則——因為 Werkzeug 嘅匹配係按具體程度排序，而唔係按註冊次序。安全嘅習慣依然係把更具體嘅字面路由排在參數化路由前面，並且針對模稜兩可嘅情況明確寫測試。

裝飾器也可以堆疊。你可以把 `@login_required` 放在 `@app.route` 上面或下面，順序會改變行為。如果 `@app.route` 在最上層，Flask 看到的是 `@login_required` 產生的 wrapper 函式，它的 `__name__` 可能就叫 `wrapper`——於是 endpoint 變成 `wrapper`，`url_for` 也就壞了。解法是 `functools.wraps`，它會把 `__name__`、`__doc__` 等屬性複製到 wrapper 上。這就是為什麼每個寫得好的 Flask 裝飾器內部都會用 `@functools.wraps(func)`。這是個小細節，卻能避免一整類令人困惑的 bug。

最後請記得，`app.route` 不是什麼魔法——它是 `Flask` 類別上的一個方法，你可以直接呼叫。`app.add_url_rule('/x', 'x', x_view, methods=['GET', 'POST'])` 正是這個裝飾器底下做的事，而當 view 定義在別處時（例如用 `as_view` 註冊 `MethodView` 子類別），明確呼叫它有時反而更清楚。理解這一點，會讓這個框架從一堆咒語，變成一個小巧、易讀的函式庫。

## Key Takeaway

Route decorators register rules at import time; understanding this timing explains endpoint naming, url_for breakage, and route ordering surprises.

## Related Concepts
- functools.wraps and decorator stacking
- app.url_map introspection

## Diagram
```mermaid
flowchart TD
    A[Decorator applied] --> B[add_url_rule called]
    B --> C[Rule object built]
    C --> D[Added to url_map]
    D --> E[Endpoint defaults to function name]
    E --> F[View function stored as reference]
    F --> G[Request arrives]
    G --> H[Rule matched then view invoked]
```
