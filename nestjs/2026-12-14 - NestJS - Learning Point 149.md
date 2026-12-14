---
title: "2026-12-14 - NestJS - Learning Point 149"
tags:
  - learning
  - nestjs
created: 2026-12-14
---

# Sharing the Request Object Across Async Boundaries: What AsyncLocalStorage Actually Buys You

## English

When two handlers, a guard, an interceptor and a service all want to read the current user, the naive answer is to pass the request object down through every function signature. That works, but it pollutes your business logic with transport concerns. A cleaner alternative is Node's AsyncLocalStorage from the async_hooks module, which gives you a per-request storage bucket that follows the async call chain automatically. NestJS's own request scoping is not built on AsyncLocalStorage. When you register a provider with scope: Scope.REQUEST, the framework creates a context identifier, stores the request on it, and resolves request-scoped providers against that identifier through ContextIdFactory and a per-context instance cache. AsyncLocalStorage remains available to you as a user-level tool, and it is often the tidier choice when you want ambient context without paying for NestJS's request-scoped provider machinery. Understanding the difference tells you exactly what you are paying for.

The important mental model is that AsyncLocalStorage does not magically know which request you are in. It works because Node tracks async resource creation: when a promise is created inside a callback that runs within a store.run() call, the new async resource inherits the store. Any await, setTimeout, or I/O callback spawned from that chain sees the same store. What it cannot do is follow you across a boundary where the async context is broken — for example, a callback registered on an event emitter that was created outside the request, or a queue consumer that fires much later. In those places you must capture the identifier explicitly and re-enter the context with store.run().

A concrete example: an interceptor calls als.run(newContext, () => next.handle()). Downstream, a service calls an outbound HTTP client and wants to attach a correlation ID header. Because the HTTP call was initiated inside the run() callback, the AsyncLocalStorage lookup succeeds and the header is added without threading the ID through five function signatures. But if that same service pushes a job onto BullMQ and the worker later tries to read the store, it will find nothing — the worker runs in a different async context. The fix is to serialise the ID into the job payload and re-establish the store at the start of the worker.

The cost side matters too. Request-scoped providers are not free: NestJS must instantiate a fresh instance per request, which means it cannot cache the resolution, and any provider that depends on a request-scoped provider becomes request-scoped itself — the scope bubbles up the dependency graph. A single request-scoped provider deep in your tree can silently turn half your services into per-request allocations, hurting throughput. AsyncLocalStorage itself has overhead per async resource, though in modern Node it is small enough that many teams accept it. The trade-off is real, and you should measure rather than assume.

The practical guidance: prefer explicit parameters for data that crosses one or two layers; reach for AsyncLocalStorage when you need ambient context (tenant ID, correlation ID, current user) available in code that is called from many places and should not know about the request. Keep the store small and immutable, treat it as read-only inside business logic, and be deliberate about re-entering it at every boundary that leaves the request's async chain.

## 中文

當兩個 handler、一個 guard、一個 interceptor 和一個 service 都想讀取當前使用者時，最天真的做法是把 request 物件沿著每個函式簽名一路傳下去。這樣可行，但會讓你的業務邏輯被傳輸層的關注點汙染。更乾淨的替代方案是 Node 的 AsyncLocalStorage（來自 async_hooks 模組），它給你一個「按請求劃分」的儲存桶，會自動跟隨非同步呼叫鏈。NestJS 自己的 request scope 並非建基於 AsyncLocalStorage。當你註冊 scope: Scope.REQUEST 的 provider，框架會建立一個 context identifier，把 request 存在上面，並透過 ContextIdFactory 與每個 context 各自的實例快取來解析 request-scoped provider。AsyncLocalStorage 仍然可以由你自行採用，而當你想要環境脈絡、卻不想為 NestJS 的 request-scoped provider 機制付費時，它通常更俐落。理解這一點，你才知道自己到底在為什麼付費。

重要的心智模型是：AsyncLocalStorage 並不是魔法般地知道你身處哪個請求。它之所以有效，是因為 Node 會追蹤非同步資源的建立：當一個 promise 是在 store.run() 呼叫內的 callback 裡被建立時，這個新的非同步資源就繼承了該 store。任何從那條鏈誕生的 await、setTimeout 或 I/O callback 都會看到同一個 store。它做不到的是跨越非同步 context 被中斷的邊界——例如，掛在請求外部建立的 event emitter 上的 callback，或很久之後才觸發的佇列消費者。在那些地方，你必須明確捕捉 identifier，並用 store.run() 重新進入 context。

具體例子：一個 interceptor 呼叫 als.run(newContext, () => next.handle())。下游某個 service 呼叫對外 HTTP client，想附上 correlation ID header。因為這個 HTTP 呼叫是在 run() callback 內發起的，AsyncLocalStorage 查詢成功，header 就被加上，不必把 ID 穿過五層函式簽名。但如果同一個 service 把工作推上 BullMQ，而 worker 稍後嘗試讀取 store，它會什麼都找不到——worker 跑在另一個非同步 context 裡。解法是把 ID 序列化進 job payload，並在 worker 開頭重新建立 store。

成本面也很重要。Request-scoped provider 不是免費的：NestJS 必須每個請求例項化一份新例項，這意味著它無法快取解析結果，而且任何依賴 request-scoped provider 的 provider 自己也會變成 request-scoped——scope 會沿依賴圖向上蔓延。依賴樹深處一個 request-scoped provider，就可能悄悄把你一半的 service 變成逐請求分配，拖低吞吐量。AsyncLocalStorage 本身對每個非同步資源有開銷，雖然在現代 Node 中已小到許多團隊願意接受。這個取捨是真實存在的，你應該測量，而不是假設。

實務指引：對於只跨一兩層的資料，優先用明確引數；當你需要環境脈絡（tenant ID、correlation ID、當前使用者）在許多地方被呼叫、而那些程式碼又不該知道 request 的存在時，才動用 AsyncLocalStorage。讓 store 保持小且不可變，在業務邏輯中把它當唯讀，並且對每一個離開請求非同步鏈的邊界，都要刻意地重新進入它。

## Key Takeaway

AsyncLocalStorage gives you ambient per-request context for free only inside the request's async chain; every boundary that leaves that chain must re-enter the store explicitly, and request scope bubbles up the dependency graph.

## Related Concepts
- AsyncLocalStorage and async_hooks
- Request-scoped provider cost model

## Diagram
```mermaid
flowchart TD
    A[Incoming Request] --> B[Create AsyncLocalStorage Store]
    B --> C[Run Next Handle Inside Store]
    C --> D[Guard Interceptor Service Read Store]
    D --> E[Async Calls Inherit Store]
    E --> F[Correlation ID Available]
    F --> G[Outbound HTTP Header Added]
    C --> H[Broken Context Boundary]
    H --> I[Capture ID Reenter Store]
```
