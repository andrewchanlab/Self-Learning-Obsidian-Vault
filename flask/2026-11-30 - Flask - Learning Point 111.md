---
title: "2026-11-30 - Flask - Learning Point 111"
tags:
  - learning
  - flask
created: 2026-11-30
---

# The Template Context Processor: Injecting Shared Variables Without Touching Every View

## English

If you have ever written `return render_template('index.html', user=g.user, nav_items=nav_items, site_name='My Site')` in twenty different views, you have felt the pain that `context_processor` exists to solve. A context processor is a function decorated with `@app.context_processor` (or the blueprint equivalent) that returns a dictionary. Flask calls every registered context processor just before rendering a template, and merges the returned dicts into the template's context. The template then sees those keys as ordinary variables — no view has to pass them explicitly. This is the idiomatic way to make `current_user`, a site-wide settings object, a CSRF token, or the current year available to every template.

The mechanics are worth understanding because they explain a lot of confusing behaviour. Context processors run inside the *template rendering* step, which means they only fire when `render_template` (or `render_template_string`) is actually called. If a view returns `jsonify(...)` or a plain string, no context processor runs. They also run *after* the view has returned, so they can read anything the view put into `g` — which is exactly why the `g.user` pattern works: a `before_request` handler loads the user into `g`, and a context processor exposes it to templates. The merge order matters too: Flask merges context processors in registration order, and the view's explicitly passed `**context` wins over processor output, so a view can always override a default.

A classic example is a navigation menu built from the database. Instead of querying the categories in every view that renders a page, you register a context processor that returns `{'nav_categories': Category.query.all()}`. Every template that extends your base layout can then loop over `nav_categories`. But this is also where the trap lives: context processors run for *every* template render, including error pages and 404s, and including renders triggered from within a request that has already done expensive work. If the processor does a database query, you have just added a query to every page in your app — including the ones that did not need it. For a small site that is fine; for a large one, cache the result or move the query into a `before_request` that only runs for certain blueprints.

Error pages deserve special mention. When Flask renders a 500 error template, the request may have failed halfway through — `g` might be half-populated, the database session might be in a bad state. A context processor that assumes `g.user` exists will itself raise, and Flask will fall back to a bare-bones error page with no styling, which is exactly the moment you least want that. The defensive pattern is to use `getattr(g, 'user', None)` inside the processor, or to check `has_request_context()` before touching request-bound state. This is the kind of detail that only shows up when production is already on fire.

Finally, note that context processors are *not* the same as `app.jinja_env.globals`. Globals are set once at startup and are available to every template regardless of whether a request is active — good for pure functions like a date formatter or a `url_for`-like helper. Context processors are per-render and can depend on the current request. Choosing between them is a small decision with large consequences: put request-dependent data in a context processor, put request-independent helpers in `jinja_env.globals`, and you will avoid a whole class of `RuntimeError: Working outside of request context` bugs.

## 中文

如果你試過喺二十個唔同 view 入面寫 `return render_template('index.html', user=g.user, nav_items=nav_items, site_name='My Site')`，你就會感受到 `context_processor` 存在就係為咗解決嘅痛楚。Context processor 係一個用 `@app.context_processor`（或者 blueprint 版本）裝飾嘅 function，回傳一個 dictionary。Flask 喺 render template 之前會呼叫每一個已註冊嘅 context processor，並將回傳嘅 dict 合併入 template 嘅 context。Template 之後就當呢啲 key 係普通變數 — 冇任何 view 需要明明白白咁傳入。呢個係令 `current_user`、全站設定物件、CSRF token、或者當前年份喺每個 template 都用得到嘅慣用做法。

佢嘅機制值得理解，因為可以解釋好多令人困惑嘅行為。Context processor 喺 *template rendering* 步驟入面執行，即係只有當 `render_template`（或者 `render_template_string`）真正被呼叫嗰陣至會觸發。如果 view 回傳 `jsonify(...)` 或者純字串，就冇 context processor 會跑。佢哋亦都喺 view 回傳 *之後* 至跑，所以可以讀到 view 擺入 `g` 嘅任何嘢 — 呢個正正就係 `g.user` 模式行得通嘅原因：一個 `before_request` handler 將 user 載入 `g`，然後 context processor 將佢暴露俾 template。合併次序都好重要：Flask 按註冊次序合併 context processor，而 view 明確傳入嘅 `**context` 會蓋過 processor 嘅輸出，所以 view 永遠可以覆寫預設值。

一個經典例子係由資料庫砌出嚟嘅導航選單。與其喺每個 render 頁面嘅 view 都查詢分類，你註冊一個 context processor 回傳 `{'nav_categories': Category.query.all()}`。每個繼承你 base layout 嘅 template 就可以 loop `nav_categories`。但陷阱都喺呢度：context processor 會為 *每一個* template render 跑，包括 error page 同 404，亦包括喺一個已經做咗昂貴工作嘅 request 入面觸發嘅 render。如果個 processor 做資料庫查詢，你就啱啱為 app 每個頁面加咗一個查詢 — 包括啲唔需要佢嘅頁面。細網站冇問題；大網站就要 cache 個結果，或者將查詢搬去一個只為某些 blueprint 跑嘅 `before_request`。

Error page 值得特別提。當 Flask render 一個 500 error template，個 request 可能已經中途失敗 — `g` 可能填到一半，資料庫 session 可能處於壞狀態。一個假設 `g.user` 存在嘅 context processor 自己會拋錯，然後 Flask 會 fallback 去一個冇樣式嘅基本 error page，而呢個正正係你最唔想見到嘅時刻。防禦性做法係喺 processor 入面用 `getattr(g, 'user', None)`，或者喺掂 request-bound 狀態之前檢查 `has_request_context()`。呢啲細節通常只會喺 production 已經起火嗰陣至浮現。

最後，留意 context processor *唔係* 同 `app.jinja_env.globals` 一樣。Globals 喺啟動時設定一次，無論有冇 active request 都對每個 template 可用 — 適合純函數好似日期格式化器或者類 `url_for` 嘅 helper。Context processor 係每次 render 計，並且可以依賴當前 request。喺兩者之間揀係一個小決定但有大後果：將依賴 request 嘅資料擺入 context processor，將唔依賴 request 嘅 helper 擺入 `jinja_env.globals`，你就可以避開一整類 `RuntimeError: Working outside of request context` bug。

## Key Takeaway

Context processors inject shared variables into every template render, but they run per-render and must be defensive because they also fire on error pages.

## Related Concepts
- Jinja2 template context
- before_request and g

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[before_request loads g.user]
    B --> C[View runs and returns]
    C --> D{render_template called}
    D -->|no| E[No context processors run]
    D -->|yes| F[Context processors run in order]
    F --> G[Merge dicts with view context]
    G --> H[Template renders with shared variables]
```
