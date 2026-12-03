---
title: "2026-11-30 - Flask - Learning Point 112"
tags:
  - learning
  - flask
created: 2026-11-30
---

# Custom Jinja2 Filters and Tests: Extending the Template Language Safely

## English

Jinja2 ships with a decent library of filters — `upper`, `join`, `default`, `tojson`, `round` — but every real application eventually needs one that does not exist: a filter that formats a currency, truncates HTML without breaking tags, or converts a UTC timestamp into the user's local time. Flask exposes the Jinja environment as `app.jinja_env`, and you can register a custom filter with `@app.template_filter('name')` or by assigning to `app.jinja_env.filters['name']`. The decorated function takes the value on the left of the pipe as its first argument and any arguments after the pipe as subsequent arguments, so `{{ price | money('HKD') }}` calls `money(price, 'HKD')`. Once registered, the filter is available in every template rendered by that app, including templates rendered from blueprints.

The reason to reach for a filter rather than a macro or a context processor is composability. A filter chains: `{{ created_at | localtime | date('%Y-%m-%d') }}`. A macro is called explicitly and does not chain. A context processor injects data, not transformations. Filters are the right tool when the operation is a pure function from value to value with no side effects and no database access — currency formatting, slugifying, pluralising, masking an email address, converting Markdown to HTML. If the operation needs the request, the database, or `current_app.config`, it should probably be a context processor or a helper passed into the template explicitly, because a filter that secretly queries the database is a filter that will surprise you at 3 a.m.

Jinja2 also has *tests*, which are the boolean cousins of filters, used with the `is` keyword: `{% if user is admin %}`. You register them with `@app.template_test('admin')`, and the function returns a boolean. Tests are ideal for role checks, type checks, or domain predicates like `is_expired` or `is_paid`. The advantage over `{% if user.role == 'admin' %}` is that the logic lives in Python where it can be unit-tested, and the template reads more like English. The same caveat applies: a test that hits the database is a test that will be called once per item in a loop and quietly turn an O(1) page into an O(n) one.

There is a security dimension worth flagging. Jinja2's autoescaping applies to *output*, not to filters — if your filter returns a string containing HTML and you mark it `Markup` (or return it from a filter registered with `is_safe=True` in older Jinja versions), you have opted out of escaping. That is fine for a trusted Markdown renderer that sanitises its input; it is catastrophic for a filter that wraps user input in `<b>` tags. The safe habit is to return plain strings from filters by default, and only return `Markup` from functions whose entire job is to produce trusted HTML from already-sanitised input. Flask's `|safe` filter does the same thing explicitly, and it should be a code-review red flag whenever it appears next to a variable that came from a request.

Finally, think about where to register these extensions. Registering on `app.jinja_env` inside an application factory is clean, but if you register the same filter name twice you silently overwrite — no error, no warning, just the last one winning. In a large codebase where multiple blueprints each add a `date` filter, this is a real hazard. A common pattern is to prefix filter names by domain (`shop_money`, `blog_slugify`) or to centralise all filter registration in a single `template_filters.py` module imported once by the factory. Either way, treat the template language as part of your app's public API: the names you expose are names your template authors will depend on, and renaming one later means grepping every `.html` file in the project.

## 中文

Jinja2 本身有一堆幾好用嘅 filter — `upper`、`join`、`default`、`tojson`、`round` — 但每個真實應用最終都會需要一個唔存在嘅：格式化貨幣、截斷 HTML 而唔整爛 tag、或者將 UTC timestamp 轉做使用者當地時間。Flask 將 Jinja environment 暴露做 `app.jinja_env`，你可以用 `@app.template_filter('name')` 或者直接賦值去 `app.jinja_env.filters['name']` 嚟註冊自訂 filter。被裝飾嘅 function 會將 pipe 左邊嘅值做第一個引數，pipe 後面嘅引數做後續引數，所以 `{{ price | money('HKD') }}` 會呼叫 `money(price, 'HKD')`。註冊之後，個 filter 喺嗰個 app render 嘅每個 template 都用得到，包括由 blueprint render 嘅 template。

揀 filter 而唔係 macro 或者 context processor 嘅原因係可組合性。Filter 可以串連：`{{ created_at | localtime | date('%Y-%m-%d') }}`。Macro 要明明白白咁呼叫，唔可以串。Context processor 注入嘅係資料，唔係轉換。當操作係一個由值去值、冇副作用、冇資料庫存取嘅純函式 — 格式化貨幣、slugify、複數化、遮蔽電郵地址、將 Markdown 轉做 HTML — filter 就係啱嘅工具。如果操作需要 request、資料庫、或者 `current_app.config`，佢大概應該係 context processor 或者明明白白傳入 template 嘅 helper，因為一個偷偷查資料庫嘅 filter 係一個會喺凌晨三點嚇你一跳嘅 filter。

Jinja2 亦有 *tests*，係 filter 嘅布林表親，用 `is` 關鍵字：`{% if user is admin %}`。你用 `@app.template_test('admin')` 註冊佢哋，個 function 回傳布林值。Tests 適合角色檢查、型別檢查、或者領域謂詞好似 `is_expired` 或者 `is_paid`。比起 `{% if user.role == 'admin' %}` 嘅好處係邏輯住喺 Python 度可以單元測試，而 template 讀起上嚟更似英文。同樣嘅警告適用：一個會查資料庫嘅 test 係一個會喺 loop 入面每個 item 被呼叫一次、靜靜雞將 O(1) 頁面變成 O(n) 嘅 test。

有一個安全維度值得指出。Jinja2 嘅 autoescaping 適用於 *輸出*，唔係 filter — 如果你個 filter 回傳一個含 HTML 嘅字串而你將佢標記做 `Markup`（或者喺舊版 Jinja 用 `is_safe=True` 註冊），你就係選擇咗退出 escaping。對於一個會 sanitise 輸入嘅可信 Markdown renderer 冇問題；對於一個將使用者輸入包入 `<b>` tag 嘅 filter 就係災難。安全習慣係 filter 預設回傳純字串，只有喺個 function 嘅全部工作就係由已經 sanitise 嘅輸入產生可信 HTML 嗰陣至回傳 `Markup`。Flask 嘅 `|safe` filter 明明白白做同一件事，而佢每次出現喺一個來自 request 嘅變數隔籬，都應該係 code review 嘅紅旗。

最後，諗嚇喺邊度註冊呢啲擴充套件。喺 application factory 入面註冊喺 `app.jinja_env` 係乾淨嘅，但如果你註冊同一個 filter 名兩次，你會靜靜雞覆寫 — 冇錯誤、冇警告，只有最後一個贏。喺一個多個 blueprint 各自加一個 `date` filter 嘅大型 codebase，呢個係真實危險。常見做法係用領域字首命名 filter（`shop_money`、`blog_slugify`），或者將所有 filter 註冊集中喺一個由 factory import 一次嘅 `template_filters.py` module。無論邊種，都將 template 語言當作 app 公開 API 嘅一部分：你暴露嘅名就係 template 作者會依賴嘅名，日後改名就意味住要 grep 專案入面每個 `.html` 檔案。

## Key Takeaway

Custom Jinja2 filters and tests let you move pure formatting and predicate logic out of templates and into testable Python, but they must stay side-effect-free and must not silently opt out of autoescaping.

## Related Concepts
- Jinja2 autoescaping
- Application factory registration

## Diagram
```mermaid
flowchart TD
    A[Template uses value pipe name] --> B[Flask app jinja_env]
    B --> C[Custom filter registered]
    C --> D[Filter function runs]
    D --> E[Pure value transformation]
    E --> F[Chained filters apply]
    F --> G[Rendered output]
    B --> H[Custom test registered]
    H --> I[Boolean check with is]
```
