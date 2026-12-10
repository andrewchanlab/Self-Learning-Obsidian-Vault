---
title: "2026-12-06 - Flask - Learning Point 126"
tags:
  - learning
  - flask
created: 2026-12-06
---

# Static Analysis and Type Checking a Flask App Without Running It

## English

Flask's dynamic nature — decorators that register routes, proxy objects like request and g that only exist inside a context, and view functions that return tuples of (body, status, headers) — makes it a surprisingly awkward target for static analysis tools. Type checkers such as mypy and pyright can follow your code, but they cannot know that a function decorated with @app.route('/x') will be called with a specific request, or that request.args.get('id') returns Optional[str]. The result is that type checking a Flask app often needs a small amount of deliberate help: type annotations on your view functions, explicit casts where you know a value is present, and a willingness to accept that some errors can only be caught at runtime.

A concrete pattern: annotate view return types as ResponseReturnValue (a type alias Flask itself ships in flask.typing) rather than plain Response, because views commonly return a string, a tuple, or a Response, and the type checker needs to know all three are allowed. Flask's own type stubs, distributed with the package, describe the signatures of route, before_request, and jsonify well enough that mypy can flag obvious mistakes like passing an int where a string is expected. Installing types for third-party extensions (Flask-SQLAlchemy, Flask-WTF) separately is often necessary because not every extension ships its own stubs.

Linters catch a different class of bug. flake8 or ruff will complain about unused imports, shadowed names, and functions that are defined but never called — the last of which is a useful signal that a route decorator is missing. A view function with no decorator is dead code that looks alive; a linter is one of the few tools that notices. Similarly, a linter will flag a mutable default argument in a helper used by a view, which is a classic source of cross-request state leakage.

Static analysis cannot see the biggest Flask-specific risks: that a request-scoped proxy is used outside a request, that a background thread touches current_app after the request has ended, or that a route's URL rule conflicts with another. These are runtime facts, and the only way to catch them is tests (already covered elsewhere) or a smoke run of the app. The honest framing is that static analysis is a cheap first filter — it catches typos, wrong argument counts, and dead code in seconds — while tests catch semantics. Neither replaces the other.

A practical workflow for a Flask project: run a type checker in non-strict mode initially, fix the easy errors, and add annotations gradually to the modules that change most often. Add a linter to your editor so mistakes surface as you type. Treat type errors in view functions as a signal that the return contract is unclear, not as noise. Over time, the annotations double as documentation of what each endpoint actually returns, which is valuable to anyone reading the code later.

## 中文

Flask 嘅動態本質——用裝飾器註冊路由、request 同 g 呢類只喺 context 入面存在嘅代理物件、回傳 (body, status, headers) tuple 嘅 view 函式——令佢成為靜態分析工具眼中出奇地棘手嘅目標。mypy 同 pyright 之類嘅型別檢查器可以跟蹤你嘅程式碼，但佢哋唔會知道一個用 @app.route('/x') 裝飾嘅函式會被某個特定 request 呼叫，亦唔會知道 request.args.get('id') 回傳嘅係 Optional[str]。結果係，對 Flask 應用做型別檢查，往往需要少量刻意嘅輔助：喺 view 函式上加型別標註、喺你確定值一定存在嘅地方做明確轉型，同埋接受有啲錯誤只能喺執行時捕捉。

一個具體模式：將 view 嘅回傳型別標註為 ResponseReturnValue（Flask 自己喺 flask.typing 提供嘅型別別名），而唔係單純 Response，因為 view 經常回傳字串、tuple 或者 Response，型別檢查器需要知道三者都允許。Flask 隨套件發佈嘅型別 stub 對 route、before_request 同 jsonify 嘅簽名描述得夠好，mypy 可以指出明顯錯誤，例如喺需要字串嘅地方傳咗個 int。第三方擴充（Flask-SQLAlchemy、Flask-WTF）嘅型別通常要另外安裝，因為唔係每個擴充都自帶 stub。

Linter 捉嘅係另一類 bug。flake8 或 ruff 會投訴未使用嘅 import、被遮蔽嘅名字、同埋定義咗但從未被呼叫嘅函式——最後一項係一個有用嘅訊號，代表漏咗一個路由裝飾器。一個冇裝飾器嘅 view 函式係睇落仲活住嘅死碼；linter 係少數會注意到嘅工具之一。同樣，linter 會指出 view 所用 helper 入面嘅可變預設參數，呢個係跨請求狀態洩漏嘅經典源頭。

靜態分析睇唔到 Flask 最大嘅風險：喺 request 之外用到 request 作用域嘅代理物件、背景執行緒喺請求結束之後仲掂 current_app、或者一個路由嘅 URL 規則同另一個衝突。呢啲都係執行時嘅事實，唯一捉到嘅方法係測試（其他地方已講過）或者對應用做一次快速啟動。誠實嘅講法係：靜態分析係一個便宜嘅第一層過濾——幾秒內捉到錯字、參數數量錯誤、死碼——而測試捉嘅係語意。兩者都唔可以取代對方。

對 Flask 專案嘅實用流程：初期以非嚴格模式跑型別檢查器，修正容易嘅錯誤，然後逐步喺最常改動嘅模組加標註。將 linter 加入編輯器，令錯誤喺打字時就浮現。將 view 函式嘅型別錯誤視為「回傳契約唔清晰」嘅訊號，而唔係噪音。隨時間過去，啲標註會同時成為每個端點實際回傳乜嘢嘅文件，對日後讀程式碼嘅人有價值。

## Key Takeaway

Static analysis catches typos, dead routes, and argument mistakes cheaply, but request-context and proxy-object bugs remain runtime facts that only tests or a smoke run will reveal.

## Related Concepts
- flask.typing and ResponseReturnValue
- Runtime context errors vs static errors

## Diagram
```mermaid
flowchart TD
    A[Flask App Code] --> B[Type Annotations]
    A --> C[Linters]
    B --> D[mypy and pyright]
    D --> E[ResponseReturnValue Alias]
    D --> F[Third Party Stubs]
    C --> G[Unused and Undecorated Functions]
    E --> H[Fewer Static Errors]
    F --> H
    G --> H
```
