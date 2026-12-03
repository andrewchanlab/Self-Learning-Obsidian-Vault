---
title: "2026-12-04 - NestJS - Learning Point 120"
tags:
  - learning
  - nestjs
created: 2026-12-04
---

# Route Order and Wildcards: Why `/:id` Can Swallow `/search`

## English

NestJS registers routes in the order it discovers controller methods, and the underlying HTTP router (Express by default) matches the first pattern that fits. That means a route like `@Get(':id')` declared before `@Get('search')` will happily match a request to `/search` and pass `id = 'search'` to your handler. The fix is boring but essential: declare specific routes before parameterised ones, or use a numeric constraint on the parameter. This is not a NestJS bug — it is how Express's router has always worked — but NestJS's decorator syntax hides the ordering, so it surprises people who expect the framework to be smarter.

Wildcards make this worse. A route like `@Get('*')` or `@Get('files/*path')` matches almost anything, and if it sits at the top of a controller it will shadow every route below it. NestJS does not warn you about this at boot. The only reliable defence is a test that hits each of your routes with a realistic URL and asserts the right handler fired — or a route table that you print at startup and eyeball.

There is a related subtlety with global prefixes and versioning. When you call `app.setGlobalPrefix('api')`, every route becomes `/api/...`, but middleware registered with `app.use()` is not automatically prefixed. That mismatch can cause a route to behave differently under the prefix than in a test that calls it directly. Similarly, URI versioning (`/v1/...`) is applied by the adapter, and a wildcard route can accidentally match versioned paths if you are not careful.

Fastify behaves similarly but has its own router with slightly different wildcard semantics (for example, `*` matches greedily and `:param` matches one segment). If you switch adapters, re-test your wildcard routes; the behaviour you relied on may not carry over. The safest habit is to avoid wildcards in business routes entirely and reserve them for a single catch-all handler at the end of the route table, typically for an SPA fallback or a 404 handler.

A useful mental model: the router is a list of patterns, ordered by registration, and the first match wins. NestJS builds that list from your decorators, so the order in your source file is the order in the router. Reordering methods in a controller is therefore a real behavioural change, not just cosmetic cleanup — and it deserves a test that would fail if someone moved a method above a more specific one.

## 中文

NestJS 會按照佢發現 controller 方法嘅次序去註冊路由，而底層嘅 HTTP router（預設係 Express）會配對第一個符合嘅模式。即係話，如果 `@Get(':id')` 寫喺 `@Get('search')` 之前，咁對 `/search` 嘅請求就會被佢接住，並將 `id = 'search'` 傳俾你嘅 handler。解法好悶但好重要：將具體路由寫喺有參數嘅路由之前，或者喺參數上加數字限制。呢個唔係 NestJS 嘅 bug——Express 嘅 router 一直以來都係咁——但 NestJS 嘅 decorator 語法遮住咗次序，所以�啲人會以為框架會聰明啲，結果中招。

Wildcard 會令情況更差。好似 `@Get('*')` 或者 `@Get('files/*path')` 呢類路由幾乎乜都接得住，如果佢擺喺 controller 最頂，就會遮住下面所有路由。NestJS 開機時唔會警告你。唯一可靠嘅防禦係寫個測試，用真實 URL 打每個路由，斷言正確嘅 handler 有觸發——或者喺啟動時印出一張路由表，用眼睇一次。

仲有個相關嘅微妙位，係 global prefix 同 versioning。當你呼叫 `app.setGlobalPrefix('api')`，每個路由都會變成 `/api/...`，但用 `app.use()` 註冊嘅 middleware 唔會自動加 prefix。呢個唔一致會令同一條路由喺有 prefix 同冇 prefix 嘅情況下行為唔同。同樣，URI versioning（`/v1/...`）係由 adapter 套用嘅，如果你唔小心，wildcard 路由可能會誤中 versioned 路徑。

Fastify 行為類似，但佢有自己嘅 router，wildcard 語義有少少唔同（例如 `*` 係貪婪配對，`:param` 只配對一段）。如果你轉 adapter，記得重新測試 wildcard 路由；你依賴嘅行為未必會跟住過去。最安全嘅習慣係：業務路由完全唔用 wildcard，只喺路由表最尾留一個 catch-all handler，通常用嚟做 SPA fallback 或者 404。

一個好用嘅心智模型：router 就係一張按註冊次序排列嘅模式清單，第一個配對中就贏。NestJS 從你嘅 decorator 建立呢張清單，所以原始碼檔案入面嘅次序就係 router 入面嘅次序。因此，喺 controller 入面調換方法次序係一個真實嘅行為改變，唔止係美化整理——佢值得一個測試，喺有人將某個方法移去更具體嘅方法上面時會失敗。

## Key Takeaway

Route matching is first-match-wins in registration order, so specific routes must come before parameterised and wildcard ones, and reordering methods in a controller is a behavioural change.

## Related Concepts
- Route Matching and Parameter Binding
- Serving Static Files and the Single-Page-App Fallback

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[Global prefix applied]
    B --> C[Router matches first pattern]
    C --> D{Pattern fits}
    D -->|yes| E[Handler fires]
    D -->|no| F[Try next route]
    F --> C
    E --> G[Param gets value]
    G --> H[Specific route shadowed]
    C --> I[Wildcard swallows paths]
```
