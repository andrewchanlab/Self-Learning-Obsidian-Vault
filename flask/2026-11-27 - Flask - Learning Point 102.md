---
title: "2026-11-27 - Flask - Learning Point 102"
tags:
  - learning
  - flask
created: 2026-11-27
---

# Signals and Event Hooks Beyond the Request: Decoupled Side Effects Done Right

## English

Flask's request hooks (before_request, after_request) are tightly coupled to the request cycle: they run because a request is happening. But many side effects you want — sending a welcome email when a user registers, clearing a cache when a record changes, recording an audit entry — are logically about a domain event, not about an HTTP request. Flask's signals, provided by the blinker library, give you a publisher/subscriber mechanism for exactly this. A signal is a named event; code anywhere in your app can subscribe a function to it, and code elsewhere can send it. The sender and the receiver never import each other. This is the observer pattern, and it is how you keep a view function from turning into a 200-line procedure that does the actual work plus five unrelated chores.

Flask ships a handful of built-in signals you can subscribe to: request_started, request_finished, got_request_exception, appcontext_tearing_down, and template_rendered, among others. These are useful for cross-cutting concerns like timing, logging, or metrics. But the more valuable use is defining your own signals for your own domain events. You create a signal with a name, connect a receiver, and send it from wherever the event happens. The receiver runs synchronously in the same thread by default, which is an important caveat: signals are not a background job queue. If a receiver is slow, the request that sent the signal is slow. For genuinely deferred work you want a task queue, not a signal.

The subtle failure mode with signals is ordering and error handling. Receivers run in the order they were connected, and if one raises an exception the others may not run — depending on how you connected them. There is no built-in retry, no persistence, and no delivery guarantee: if the process crashes between the send and the receive, the event is gone. This makes signals appropriate for best-effort, in-process notifications (cache invalidation, metrics, audit logging that can tolerate loss) and inappropriate for anything that must happen exactly once (charging a card, sending a receipt). Knowing which category an event falls into is the whole design decision.

A common and healthy pattern is to use signals to decouple a service layer from the web layer. Your view calls a service function that does the domain work and sends a signal like user_registered. A receiver registered at app startup handles the side effect — queueing an email, updating a search index. Tests can connect a spy receiver and assert the signal fired without touching the real side effect. This is testability through decoupling: the view does not know or care who is listening, and the listener does not know or care that a view triggered it. It could just as easily be a CLI command or a background worker.

One practical warning: signals connected at import time can create surprising coupling if modules import each other to register receivers. The clean approach is to connect receivers inside the application factory, after the app is created but before it serves traffic, so registration is explicit and ordered. And be honest about the trade-off: signals make control flow less obvious because the call graph no longer shows who reacts to what. Use them for genuinely cross-cutting, optional side effects, and keep the critical path explicit. When you cannot afford to lose an event, use a durable queue with a database-backed outbox, not an in-memory signal.

## 中文

Flask 嘅請求 hook（before_request、after_request）同請求週期緊密耦合：佢哋之所以執行，係因為有請求發生。但好多你想做嘅副作用——用戶註冊時寄歡迎電郵、記錄改動時清 cache、寫審計紀錄——邏輯上係關於一個領域事件，而唔係關於一個 HTTP 請求。Flask 嘅 signal，由 blinker 函式庫提供，就係畀你一個發佈／訂閱機制處理呢件事。一個 signal 就係一個有名字嘅事件；app 任何地方嘅程式碼都可以訂閱一個函數落去，而另一個地方嘅程式碼可以發送佢。發送者同接收者永遠唔需要 import 對方。呢個就係觀察者模式，亦係點樣避免一個 view function 變成 200 行、做正事之外仲做五件無關雜務嘅程序。

Flask 內置咗幾個你可以訂閱嘅 signal：request_started、request_finished、got_request_exception、appcontext_tearing_down、template_rendered 等等。呢啲對於跨切面關注點（計時、logging、metrics）好有用。但更有價值嘅用法係為你自己嘅領域事件定義自己嘅 signal。你用一個名建立 signal、連接一個 receiver、然後喺事件發生嘅地方發送佢。Receiver 預設喺同一個執行緒同步執行，呢個係重要嘅注意點：signal 唔係背景任務佇列。如果 receiver 慢，發送 signal 嘅請求都會慢。對於真正要延後嘅工作，你要嘅係任務佇列，唔係 signal。

Signal 微妙嘅失敗模式係次序同錯誤處理。Receiver 會按連接次序執行，如果其中一個拋異常，其他可能唔會執行——視乎你點連接。冇內建重試、冇持久化、冇送達保證：如果程序喺發送同接收之間崩潰，事件就消失咗。呢個令 signal 適合盡力而為、程序內嘅通知（cache 失效、metrics、可以容忍遺失嘅審計紀錄），而唔適合任何必須恰好發生一次嘅嘢（扣款、寄收據）。知道一個事件屬於邊一類，就係整個設計決定。

一個常見而健康嘅模式係用 signal 將 service layer 同 web layer 解耦。你嘅 view 呼叫一個 service 函數做領域工作並發送一個好似 user_registered 嘅 signal。喺 app 啟動時註冊嘅 receiver 處理副作用——排隊寄電郵、更新搜尋索引。測試可以連接一個 spy receiver，斷言 signal 有發送過，而唔使掂真正嘅副作用。呢個就係透過解耦得到嘅可測試性：view 唔知亦唔理邊個喺度聽，listener 亦唔知亦唔理係 view 觸發佢。佢大可以由 CLI 指令或背景 worker 觸發。

一個實際警告：喺 import 時連接 signal，如果模組為咗註冊 receiver 而互相 import，就會造成意想不到嘅耦合。乾淨嘅做法係喺 application factory 入面連接 receiver，喺 app 建立之後但開始服務流量之前，令註冊明確同有序。同埋要老實面對取捨：signal 令控制流變得冇咁明顯，因為 call graph 唔再顯示邊個對咩有反應。將佢哋用喺真正跨切面、可選嘅副作用，並保持關鍵路徑明確。當你唔可以承受遺失事件，就用有資料庫 outbox 支撐嘅持久佇列，唔好用記憶體內嘅 signal。

## Key Takeaway

Signals decouple side effects from the code that triggers them, but because they are in-process and lossy they belong to best-effort notifications, never to work that must happen exactly once.

## Related Concepts
- The observer pattern
- Durable queues and the outbox pattern

## Diagram
```mermaid
flowchart TD
    A[Domain Event Occurs] --> B[Send Signal]
    B --> C[Receiver One]
    B --> D[Receiver Two]
    B --> E[Receiver Three]
    C --> F[Side Effect Runs]
    D --> F
    E --> F
    F --> G[Request Continues]
```
