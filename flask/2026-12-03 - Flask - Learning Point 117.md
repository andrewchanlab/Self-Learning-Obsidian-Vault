---
title: "2026-12-03 - Flask - Learning Point 117"
tags:
  - learning
  - flask
created: 2026-12-03
---

# Context Processors and Template Globals: Injecting Data Into Every Render

## English

A context processor is a function you register with `@app.context_processor` that returns a dict; Flask merges that dict into the context of every template rendered by that app or blueprint. It is the clean answer to a recurring problem: your base template needs a value — the current user, a site name, a feature flag, the number of items in a cart — and you do not want to pass it explicitly from every single view. Without context processors you either repeat `render_template('x.html', user=user, site=site)` in fifty places or you reach for globals, which is worse because globals are invisible and untestable.

Context processors run at render time, inside the request context, so they can safely read `request`, `g`, `session`, and `current_app`. That timing matters: it means the value is computed fresh for each render rather than captured at import. A processor that looks up `g.user` set by a `before_request` hook will see the right user for that request; a processor that reads `session.get('cart_count')` will see the current cookie's value. The cost is that the function runs on every render, so it must be cheap — a database query in a context processor is a hidden N+1 that fires on every page in your site.

There is a subtlety about precedence. Context processors registered on a blueprint only apply to templates rendered from that blueprint's views, which lets you scope injection narrowly — an admin blueprint can inject admin-only navigation without leaking it into the public site. When multiple processors return the same key, the merge order decides the winner, and values passed explicitly to `render_template` generally take precedence over injected ones, which is exactly what you want: the default is a fallback, and the view can override it when it has something more specific to say.

A related mechanism is `app.jinja_env.globals`, which adds a name to the template engine itself rather than to a render context. Globals are available everywhere, including in templates rendered outside a request (for example in a CLI command or a background job), but they are set once at startup and cannot depend on the request. The rule of thumb: use `jinja_env.globals` for pure functions and constants (`url_for`-style helpers, formatting utilities), and use context processors for anything that depends on who is asking. Mixing them up is how you get a template that works in a request but explodes in a cron job.

Finally, remember that context processors are a convenience, not a contract. If a template is rendered by an extension or a library that does not share your app's processors, the injected names will be missing. Defensive templates use `{% if %}` or Jinja's `default` filter for injected values, so a missing cart count degrades to zero instead of raising `UndefinedError`. Treat injected context as a helpful default, not as a guarantee.

## 中文

Context processor 係一個你用 `@app.context_processor` 註冊嘅函數，佢回傳一個 dict；Flask 會將呢個 dict 合併入由嗰個 app 或者 blueprint 渲染嘅每一個 template 嘅 context 度。佢乾淨咁解決一個反覆出現嘅問題：你嘅 base template 需要一個值 — 當前用戶、網站名、feature flag、購物車入面有幾多件貨 — 而你又唔想喺每一個 view 都明確傳一次。冇 context processor 嘅話，你要麼喺五十個地方重複寫 `render_template('x.html', user=user, site=site)`，要麼用 global 變數，而後者更差，因為 global 係隱形又難測試嘅。

Context processor 喺 render 嗰刻、喺 request context 入面執行，所以佢可以安全咁讀 `request`、`g`、`session` 同 `current_app`。呢個時機好重要：即係話個值係每次 render 都重新計，而唔係喺 import 嗰陣捕捉。一個讀 `g.user`（由 `before_request` hook 設定）嘅 processor，會見到嗰個 request 正確嘅用戶；一個讀 `session.get('cart_count')` 嘅 processor，會見到當前 cookie 嘅值。代價係個函數每次 render 都跑，所以一定要便宜 — 喺 context processor 入面做資料庫查詢，就係一個隱藏嘅 N+1，你網站每一頁都會觸發。

有個微妙位關於優先次序。註冊喺 blueprint 上嘅 context processor 只適用於由嗰個 blueprint 嘅 view 渲染嘅 template，咁你就可以好窄咁控制注入範圍 — 一個 admin blueprint 可以注入 admin 專用嘅導覽，而唔會漏到公開網站。當多個 processor 回傳同一個 key，合併次序決定邊個贏，而明確傳俾 `render_template` 嘅值通常優先過注入嘅值，呢個正正係你想要嘅：注入嘅係預設值，view 有更具體嘅嘢講嗰陣可以覆蓋。

一個相關機制係 `app.jinja_env.globals`，佢將一個名加入 template 引擎本身，而唔係加入某個 render context。Global 喺邊度都用得，包括喺 request 以外渲染嘅 template（例如 CLI 指令或者背景任務），但佢喺啟動時設定一次，唔可以依賴 request。經驗法則：純函數同常數（`url_for` 類嘅輔助函數、格式化工具）用 `jinja_env.globals`；任何取決於「邊個喺問」嘅嘢就用 context processor。搞亂兩者，就係你得到一個喺 request 入面正常、但喺 cron job 度爆嘅 template 嘅原因。

最後，記住 context processor 係方便，唔係合約。如果一個 template 係由唔共享你 app processor 嘅 extension 或者函式庫渲染，注入嘅名就會缺失。防禦性 template 會用 `{% if %}` 或者 Jinja 嘅 `default` filter 處理注入值，咁購物車數量缺失就退化為零，而唔係拋 `UndefinedError`。將注入嘅 context 當成有用嘅預設，而唔係保證。

## Key Takeaway

Context processors inject request-aware defaults into every render so base templates stay clean, but they run on every render — keep them cheap, scope them per blueprint, and never treat injected names as guaranteed.

## Related Concepts
- Jinja2 globals vs context processors
- Template inheritance

## Diagram
```mermaid
flowchart TD
    A[View calls render template] --> B[Flask builds context]
    B --> C[Run app context processors]
    B --> D[Run blueprint context processors]
    C --> E[Merge dicts into context]
    D --> E
    E --> F[Explicit view values override]
    F --> G[Template renders with injected data]
    H[Request context available] --> C
    H --> D
```
