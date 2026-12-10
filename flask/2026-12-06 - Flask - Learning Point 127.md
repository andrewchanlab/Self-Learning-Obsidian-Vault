---
title: "2026-12-06 - Flask - Learning Point 127"
tags:
  - learning
  - flask
created: 2026-12-06
---

# Dependency Injection Without a Framework: Wiring Collaborators Through app.extensions

## English

Flask does not ship a dependency injection container, and it does not need one for small apps. But as an app grows, hardcoded calls to a database client, an email sender, or a third-party API wrapper inside view functions make testing painful and swapping implementations awkward. The idiomatic Flask answer is not a new library; it is to store long-lived collaborators on the application object (commonly on app.extensions, a dict Flask reserves for extensions but that you can use too) and to read them inside views through current_app. This gives you one place to configure each dependency and one place to swap it in tests.

A concrete example: instead of a view calling a module-level send_email() function directly, define an Emailer class with a send() method, construct an instance in your application factory, and store it as app.extensions['emailer'] = Emailer(api_key=...). Views then call current_app.extensions['emailer'].send(...). In tests, the factory can be called with a fake emailer that records calls instead of sending them, and no monkeypatching is required. The same pattern works for a database session factory, a payment client, or a clock (useful for testing time-dependent logic).

The pattern has costs. It makes the dependency invisible in the view's signature, so a reader has to know that current_app.extensions exists to follow the code. It couples the view to the app object, which is fine in Flask but means you cannot call the view function directly in a unit test without an app context. And it encourages a grab-bag of unrelated objects in one dict, which becomes hard to reason about. A lighter alternative is to define a small module with a get_emailer() function that reads current_app.extensions, so views import one function instead of indexing a dict by string key.

A middle path used by many production Flask codebases: keep pure business logic in plain Python functions and classes that take their collaborators as constructor or function arguments, and use the view only as a thin adapter that pulls dependencies from current_app and passes them in. The view becomes a translation layer — read request data, call the domain function, build a response — and the domain layer becomes testable without Flask at all. This is the same idea as the 'functional core, imperative shell' pattern, and it keeps the framework at the edge of your code rather than at the centre.

Whichever style you pick, the guiding question is the same: if I wanted to replace this database client with a fake in a test, how many files would I have to touch? If the answer is more than one, the dependency is too tightly woven into your views. Flask gives you the tools — app.extensions, current_app, application factories — to make the answer one, but it leaves the discipline to you.

## 中文

Flask 唔附帶依賴注入容器，對細應用嚟講亦唔需要。但隨住應用成長，喺 view 函式入面硬編碼呼叫資料庫客戶端、電郵發送器或者第三方 API 封裝，會令測試痛苦、替換實作尷尬。Flask 嘅慣用答案唔係引入新函式庫；而係將長壽命嘅協作者（collaborators）放喺應用物件上（通常係 app.extensions，一個 Flask 留俾擴充用但你都可以用嘅 dict），然後喺 view 入面透過 current_app 讀取。咁樣每個依賴都有一個設定嘅地方，同一個喺測試入面替換嘅地方。

具體例子：與其喺 view 直接呼叫模組層級嘅 send_email() 函式，不如定義一個有 send() 方法嘅 Emailer 類別，喺應用工廠（application factory）入面建構實例，再存為 app.extensions['emailer'] = Emailer(api_key=...)。View 之後就呼叫 current_app.extensions['emailer'].send(...)。喺測試入面，工廠可以用一個記錄呼叫而唔真係發送嘅假 emailer 去呼叫，完全唔需要 monkeypatch。同一模式適用於資料庫 session 工廠、支付客戶端、或者一個時鐘（對測試依賴時間嘅邏輯有用）。

呢個模式有代價。佢令依賴喺 view 嘅簽名入面隱形，讀者要知 current_app.extensions 存在先跟到程式碼。佢將 view 耦合到 app 物件，喺 Flask 入面冇問題，但意味住你唔可以喺單元測試入面冇 app context 就直接呼叫 view 函式。佢亦鼓勵將唔相關嘅物件塞入同一個 dict，之後好難理解。較輕量嘅替代方案係定義一個細模組，入面有 get_emailer() 函式讀 current_app.extensions，咁 view 就 import 一個函式，而唔係用字串 key 去索引 dict。

好多生產級 Flask 程式庫用嘅中間路線：將純業務邏輯放喺以建構子或函式參數接收協作者嘅普通 Python 函式同類別，view 只係一個薄適配層，從 current_app 攞依賴再傳入。View 變成翻譯層——讀 request 資料、呼叫領域函式、砌回應——而領域層完全唔需要 Flask 就可以測試。呢個同「函數式核心、命令式外殼」模式係同一個意念，令框架留喺你程式碼嘅邊緣而唔係中心。

無論揀邊種風格，引導性問題都一樣：如果我想喺測試入面用假嘅取代呢個資料庫客戶端，要改幾多個檔案？如果答案多過一個，依賴就同你嘅 view 織得太緊。Flask 俾你工具——app.extensions、current_app、應用工廠——令答案變成一個，但紀律要你自己維持。

## Key Takeaway

Store long-lived collaborators on the app object and inject them through the view, keeping business logic in plain Python so tests can swap fakes without touching the framework.

## Related Concepts
- Application factories
- Functional core, imperative shell

## Diagram
```mermaid
flowchart TD
    A[Application factory runs] --> B[Construct Emailer instance]
    B --> C[Store on app extensions]
    C --> D[View function called]
    D --> E[Read current_app extensions]
    E --> F[Call emailer send]
    G[Test factory runs] --> H[Pass fake emailer]
    H --> C
```
