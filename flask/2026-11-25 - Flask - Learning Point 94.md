---
title: "2026-11-25 - Flask - Learning Point 94"
tags:
  - learning
  - flask
created: 2026-11-25
---

# Route Registration Timing: Import Side Effects and the Circular Import Trap

## English

Flask's routing table is populated as a side effect of importing your module. The moment Python executes `@app.route('/x')`, Werkzeug adds a rule to the map. This is elegant for small apps and a source of genuinely confusing bugs for larger ones, because it means *when* a module is imported determines *whether* its routes exist. If a view file is never imported, its routes are never registered, and requests to them return 404 — with no error message telling you why.

This is the root of the classic circular import problem. `app.py` imports `views.py` to register routes, but `views.py` needs to import `app` to use the `@app.route` decorator, so the two modules chase each other. The usual fix is the application factory: a `create_app()` function builds the app, and blueprints are registered inside it. Views import the blueprint object, not the app, and the blueprint's routes are registered when `app.register_blueprint(bp)` runs. This breaks the cycle and makes the registration order explicit instead of implicit.

A subtler trap is the **module imported twice under different names**. If you run `python app.py` and the file is also importable as `app`, Python may load it twice under `__main__` and `app`, creating two separate module objects, two blueprints, and duplicated routes. Werkzeug will not always complain, but you will see routes firing twice or blueprints mysteriously registered. The mitigation is not to run the file as a script as well as importing it — `flask run` with default `--app` discovery still imports your module under its real name, so the double import happens exactly when the module is executed as `__main__` *and* imported under its own name.

Another consequence is that lazy route registration is no longer supported at all in current Flask. `app.add_url_rule` is a *setup method*, and once the application has handled its first request, calling it raises `AssertionError: The setup method 'add_url_rule' can no longer be called on the application. It has already handled its first request`. The same hardening applies to blueprint setup methods after registration, which has been an error rather than a warning since Flask 2.3. So the old pattern of adding routes at request time — say, from a database-driven CMS — under a lock no longer works: it fails loudly instead of quietly being expensive. On the Werkzeug side, `Map.update()` does not recompile the whole map either; the `StateMachineMatcher` is mutated incrementally by `Map.add()`, and `update()` only re-sorts the dynamic transitions per state and the per-endpoint rule lists used for URL building.

Finally, this timing explains why `url_map` inspection at import time may show fewer rules than you expect. If you print `app.url_map` right after creating the app but before registering blueprints, you will see only the routes defined directly on the app. Inspecting routes after `create_app()` returns is the reliable way to see the final table.

## 中文

Flask 的路由表是匯入你的模組時作為副作用被填充的。Python 執行 `@app.route('/x')` 的那一刻，Werkzeug 就把一條規則加進 map。這對小型應用很優雅，對較大的應用卻是真正令人困惑的 bug 來源，因為它意味著*模組何時被匯入*決定了*它的路由是否存在*。如果某個檢視檔從未被匯入，它的路由就從未註冊，對它們的請求會回傳 404——而且沒有任何錯誤訊息告訴你原因。

這就是經典循環匯入問題的根源。`app.py` 匯入 `views.py` 以註冊路由，但 `views.py` 需要匯入 `app` 才能使用 `@app.route` 裝飾器，於是兩個模組互相追逐。常見的解法是應用工廠：`create_app()` 函式建立應用，藍圖則在裡面註冊。檢視匯入藍圖物件而非應用，而藍圖的路由在 `app.register_blueprint(bp)` 執行時才註冊。這打斷了循環，並讓註冊順序變得明確而非隱含。

更微妙的陷阱是**模組以不同名稱被匯入兩次**。如果你執行 `python app.py`，而該檔案也能以 `app` 之名被匯入，Python 可能會以 `__main__` 與 `app` 兩個名稱載入它兩次，產生兩個分開的模組物件、兩個藍圖、重複的路由。Werkzeug 不一定會抱怨，但你會看到路由觸發兩次，或藍圖莫名其妙被註冊。解法不是「改用 `flask run`」——`flask run` 在預設的 `--app` 探索下仍會以模組的真實名稱匯入它；重複匯入正是發生在模組既被當作 `__main__` 執行、又被以自身名稱匯入的時候。

另一個後果是：延遲註冊路由在目前的 Flask 裡已完全不受支援。`app.add_url_rule` 是*設定方法*（setup method），一旦應用處理過第一個請求，再呼叫它就會拋出 `AssertionError: The setup method 'add_url_rule' can no longer be called on the application. It has already handled its first request`。藍圖在註冊後的設定方法也有同樣的硬化，自 Flask 2.3 起那已從警告變成錯誤。因此「在請求時新增路由」——比如來自資料庫驅動的 CMS——這種舊寫法不再可行：它會大聲失敗，而不是悄悄地昂貴。在 Werkzeug 這邊，`Map.update()` 也不會重新編譯整張 map；`StateMachineMatcher` 是由 `Map.add()` 增量修改的，而 `update()` 只會重新排序每個狀態的動態轉移，以及用於 URL 建構的各 endpoint 規則清單。

最後，這個時機也解釋了為什麼在匯入時檢視 `url_map` 可能顯示比預期更少的規則。如果你在建立應用後、註冊藍圖前就印出 `app.url_map`，你只會看到直接定義在應用上的路由。在 `create_app()` 回傳後再檢視路由，才是看到最終路由表的可靠方法。

## Key Takeaway

Routes exist only because importing a module ran the decorator, so import order, application factories, and double-imports all determine whether your URLs actually work.

## Related Concepts
- Application factory pattern
- Circular imports in Python

## Diagram
```mermaid
flowchart TD
    A[Import Module] --> B[Decorator Executes]
    B --> C[Rule Added To Map]
    C --> D[Routes Registered]
    A --> E[Missing Import]
    E --> F[Routes Never Registered]
    F --> G[Request Returns 404]
    A --> H[Circular Import Trap]
    H --> I[Use App Factory]
```
