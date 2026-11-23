---
title: "2026-11-20 - Flask - Learning Point 78"
tags:
  - learning
  - flask
created: 2026-11-20
---

# Class-Based Views Without Extensions: MethodView and the Dispatch Contract

## English

Flask ships a small but real class-based view system in flask.views, and understanding it clarifies what a view actually is. A plain function view is just a callable that Flask turns into a response. MethodView is a class that maps HTTP verbs to methods: define get(), post(), delete() on a subclass and Flask will dispatch each verb to the matching method. You register it with as_view('name'), which returns a function you pass to add_url_rule or use in a blueprint. The name you give as_view becomes the endpoint, which matters because url_for and error handlers key off endpoint names.

The dispatch logic is worth knowing because it explains a common error. MethodView builds a dict of allowed methods from the methods you defined, and Werkzeug uses that to answer OPTIONS requests and to return 405 Method Not Allowed for verbs you did not implement. If you define only get(), a POST to that URL gets a 405 rather than a 500 — the framework is doing the right thing. If you need per-method decorators, MethodView has a decorators class attribute that applies to every method, and you can also decorate individual methods; the ordering matters and is documented, but the short version is that class-level decorators wrap outward around method-level ones.

What class-based views buy you is shared state and inheritance. If five resources all need the same authentication check, pagination helper, or serializer, you can put that in a base class and subclass it. That is genuinely nicer than five near-identical functions each starting with the same three lines. The trade-off is indirection: when a request misbehaves, you now have to reason about which method ran and which decorators wrapped it, and stack traces get one layer deeper. For a small app, a function with a decorator is often clearer.

There is a subtlety with the request context. MethodView instances are created per request — as_view returns a function that instantiates the class each time — so you cannot stash per-request data on self and expect it to persist across requests, but you can safely use self during one request. Do not put mutable class attributes on a MethodView subclass hoping to share state across requests; that is shared across all requests and all threads, and it is a race condition waiting to happen. Use the g object or the database for anything that needs to outlive a single dispatch.

Finally, remember that MethodView is not magic and not required. Flask's pluggable view system is a small contract: anything that is callable and returns a valid response works. You can write your own View subclass implementing dispatch_request, or skip classes entirely. Knowing the contract means you can choose deliberately rather than reaching for classes because they look more 'enterprise'.

## 中文

Flask 在 flask.views 裡附帶了一套小而實在的類別式視圖系統，理解它有助於釐清「視圖」究竟是什麼。純函式視圖就是一個可呼叫物件，Flask 把它變成一個回應。MethodView 是一個把 HTTP 動詞對應到方法的類別：在子類別上定義 get()、post()、delete()，Flask 就會把每個動詞派發到對應的方法。你用 as_view('name') 註冊它，它會回傳一個函式，你可以傳給 add_url_rule 或在 blueprint 中使用。你給 as_view 的名稱會成為 endpoint，這很重要，因為 url_for 和錯誤處理器都以 endpoint 名稱為鍵。

派發邏輯值得了解，因為它能解釋一個常見的錯誤。MethodView 會從你定義的方法建出一個允許方法的字典，Werkzeug 用它來回應 OPTIONS 請求，並對你沒有實作的動詞回傳 405 Method Not Allowed。如果你只定義了 get()，對該 URL 送出 POST 會得到 405 而不是 500——框架做了正確的事。如果你需要針對個別方法的裝飾器，MethodView 有一個 decorators 類別屬性會套用到每個方法上，你也可以裝飾個別方法；順序有影響而且有文件說明，但簡短版是：類別層級的裝飾器會包在方法層級裝飾器的外層。

類別式視圖帶給你的是共享狀態和繼承。如果五個資源都需要同樣的認證檢查、分頁輔助函式或序列化器，你可以把它放進基底類別再繼承。這確實比五個幾乎相同、每個開頭都是同樣三行的函式要好。代價是間接性：當請求出問題時，你現在得推理哪個方法跑了、哪些裝飾器包住它，堆疊追蹤也多了一層。對小型應用程式來說，一個加上裝飾器的函式往往更清楚。

關於請求上下文有一個微妙之處。MethodView 實例是每個請求建立一次的——as_view 回傳的函式每次都會實例化該類別——所以你不能把每個請求的資料塞在 self 上並期望它跨請求保留，但你在單一請求期間可以安全地使用 self。不要為了跨請求共享狀態而在 MethodView 子類別上放可變的類別屬性；那會在所有請求、所有執行緒之間共享，是等著發生的競爭條件。任何需要活得比單次派發更久的東西，請用 g 物件或資料庫。

最後，記住 MethodView 不是魔法，也不是必需的。Flask 的可插拔視圖系統只是一份小小的契約：任何可呼叫且回傳合法回應的東西都能用。你可以自己寫一個實作 dispatch_request 的 View 子類別，或者完全不用類別。了解這份契約，代表你可以刻意選擇，而不是因為類別看起來比較「企業級」就去用它。

## Key Takeaway

MethodView is a thin dispatch layer over the same callable contract every view obeys — useful for shared behavior via inheritance, but never required and never a place to stash cross-request state.

## Related Concepts
- dispatch_request
- g object and request-scoped state

## Diagram
```mermaid
flowchart TD
    A[HTTP Request] --> B[URL Route]
    B --> C[as_view Endpoint Function]
    C --> D[MethodView Dispatch]
    D --> E[get Method]
    D --> F[post Method]
    D --> G[delete Method]
    D --> H[405 Not Allowed]
```
