---
title: "2026-12-02 - NestJS - Learning Point 115"
tags:
  - learning
  - nestjs
created: 2026-12-02
---

# Feature Flags and Progressive Rollout Inside a NestJS Service: Making Behaviour Switchable Without Redeploys

## English

Feature flags are a way to turn behaviour on or off at runtime without redeploying. In a NestJS app they usually start as a configuration value — an environment variable read by `ConfigService` — and quickly grow into something that needs to be per-user, per-tenant, or per-request. The naive approach is to sprinkle `if (config.get('ENABLE_NEW_CHECKOUT'))` through services, but that scatters the decision across the codebase and makes it hard to know which flags are still live. A cleaner pattern is to centralise flag evaluation in a small provider — call it `FeatureFlagService` — that exposes a typed method like `isEnabled('newCheckout', context)`. Callers ask a question; the service decides how to answer.

There are several evaluation strategies, and they have very different costs. A static flag is a boolean in config — cheap, evaluated once at boot. A percentage rollout hashes a stable identifier (user id, tenant id) and checks `hash % 100 < percent` — deterministic, so the same user always gets the same answer, which is essential for avoiding flip-flopping. A targeting rule evaluates attributes like plan, region, or cohort. The important design choice is that evaluation should be pure and fast: if a flag check needs a database round trip, you have accidentally put a network call on your hot path. Cache the rules and refresh them periodically instead.

In NestJS, the natural place to evaluate a flag per request is a guard or an interceptor, because both have access to the execution context and can read the request. A guard is right when the flag decides whether a route is available at all (return `false` or throw `ForbiddenException`). An interceptor is right when the flag decides which implementation to use while still returning a response. For flags that change which provider is injected, the request-scoped provider pattern works but is expensive; a factory provider that reads the flag at construction time is cheaper but only switches on restart. Choose based on how often the flag is expected to change.

A subtle correctness issue: flags interact badly with caching and with long-lived connections. If you cache a response computed under flag A, and later the flag flips to B, the cache may serve stale behaviour. Similarly, a WebSocket connection opened under one flag setting will keep that setting until it reconnects. The fix is to include flag state in cache keys, or to invalidate caches when flags change, and to accept that long-lived connections are eventually consistent. Documenting that trade-off is more valuable than pretending it does not exist.

The lifecycle of a flag matters as much as its evaluation. Every flag should have an owner, a creation date, and a removal plan. A flag that has been at 100% for months is dead weight — it should be deleted, and the code simplified. Teams that treat flags as permanent configuration end up with a combinatorial explosion of code paths that nobody can reason about. The discipline is: create the flag, roll it out, remove the flag, delete the dead branch. NestJS does not enforce this, but a `FeatureFlagService` with a typed enum of flag names makes it easy to grep for usages and see what can be deleted.

## 中文

Feature flag 是一種在執行時開關行為而無需重新部署的方法。在 NestJS 應用裡，它們通常由一個設定值開始——一個由 `ConfigService` 讀取的環境變數——然後很快長成需要按使用者、按租戶、或按請求來判斷的東西。天真的做法是在 service 裡四處散佈 `if (config.get('ENABLE_NEW_CHECKOUT'))`，但這樣會把決策散落在整個程式碼庫，令人難以知道哪些 flag 仍然生效。較乾淨的模式是把 flag 判斷集中到一個小 provider——姑且叫 `FeatureFlagService`——它暴露一個有型別的方法，例如 `isEnabled('newCheckout', context)`。呼叫者只問問題；由 service 決定怎樣回答。

判斷策略有幾種，成本差異很大。靜態 flag 是設定裡的一個布林值——便宜，啟動時判斷一次。百分比 rollout 會把一個穩定識別碼（使用者 id、租戶 id）做雜湊，再檢查 `hash % 100 < percent`——結果確定，同一個使用者永遠得到同一答案，這對避免反覆橫跳至關重要。定向規則則判斷方案、地區、或群組等屬性。重要的設計選擇是：判斷應該是純粹而且快速的；如果一次 flag 檢查需要資料庫往返，你就不小心在熱路徑上放了網路呼叫。應該快取規則並定期重新整理。

在 NestJS 裡，按請求判斷 flag 的自然位置是 guard 或 interceptor，因為兩者都能存取 execution context 並讀取請求。當 flag 決定一條路由是否可用時（回傳 `false` 或丟擲 `ForbiddenException`），guard 是正確選擇。當 flag 決定用哪個實作但仍要回傳回應時，interceptor 才對。對於會改變注入哪個 provider 的 flag，request-scoped provider 模式可行但昂貴；在建構時讀 flag 的 factory provider 較便宜，但只會在重啟時切換。按 flag 預期改變的頻率來選。

一個微妙的正確性問題：flag 與快取和長連線互動得很差。如果你快取了一個在 flag A 下計算的回應，之後 flag 翻到 B，快取可能仍送出舊行為。同樣，在某一 flag 設定下開啟的 WebSocket 連線，會一直保留該設定直到重連。解法是把 flag 狀態納入快取鍵，或在 flag 改變時失效快取，並接受長連線是最終一致的。把這個取捨寫下來，比假裝它不存在有價值得多。

Flag 的生命週期和它的判斷同樣重要。每個 flag 都應該有負責人、建立日期、和移除計劃。一個在 100% 停留了幾個月的 flag 是死重——應該刪掉，程式碼也應該簡化。把 flag 當成永久設定的團隊，最終會得到一個沒人能夠理解的組合爆炸式程式碼路徑。紀律是：建立 flag、推出、移除 flag、刪掉死分支。NestJS 不會強制這樣做，但一個用有型別 flag 名稱 enum 的 `FeatureFlagService`，會令你能輕易 grep 出使用位置，看清什麼可以刪。

## Key Takeaway

Feature flags are cheap to add and expensive to keep; centralise evaluation in a typed service, keep checks pure and fast, and treat every flag as temporary with an owner and a removal date.

## Related Concepts
- Deterministic percentage rollouts
- Cache invalidation and flag state

## Diagram
```mermaid
flowchart TD
    A[Request] --> B[Guard or Interceptor]
    B --> C[FeatureFlagService]
    C --> D[Static Config]
    C --> E[Percentage Hash]
    C --> F[Targeting Rules]
    D --> G[Decision]
    E --> G
    F --> G
    G --> H[Route or Implementation]
```
